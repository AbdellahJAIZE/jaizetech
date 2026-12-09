---
title: "Embedding model uitfasering: waarom retrieval stilletjes breekt"
description: "Embedding model uitfasering lijkt een configwijziging, maar breekt retrieval zonder errors. Shadow index, eval diff en gefaseerde cutover voorkomen dat."
published: "2026-12-09"
tags: ["embedding model uitfasering", "RAG", "vector database", "retrieval evaluatie", "AI-migratie"]
ogImage: "/images/blog/embedding-model-deprecation-migration/cover.jpg"
primaryService: "hardening"
---
Je embedding-provider stuurt een deprecation-mail met een datum erin, misschien negen maanden vooruit, plus een migratienotitie die meldt dat het vervangende model beter scoort op elke retrieval-benchmark en toevallig hetzelfde aantal dimensies heeft. Dat leest als een configwijziging van één regel. Een embedding model uitfasering is de enige RAG-wijziging die ik ken die je retrievalkwaliteit kan verslechteren zonder dat er ook maar één request faalt, omdat niets in een normale stack controleert of de queryvector en de opgeslagen vectoren uit hetzelfde model komen.

Een migratie die het houdt, heeft drie bewegende delen: een shadow index, een retrieval eval diff en een gefaseerde cutover. Dat alle drie nodig zijn, heeft een meetkundige reden en geen operationele, dus daar begin ik.

## Je vector store merkt een embedding model uitfasering niet op

De vector store accepteert de nieuwe vectoren zonder morren. pgvector checkt of de array de juiste lengte heeft. Pinecone, Qdrant en Weaviate doen precies hetzelfde. Geen van die systemen weet of het uitmaakt welk model die floats heeft geproduceerd, dus een gemengde index geeft resultaten terug, geeft ze snel terug, en geeft ze terug met zelfverzekerd uitziende similarity-scores die niet meer betekenen wat je code denkt.

Er is hier geen typesysteem dat je beschermt. Een array van 1536 floats van de ene provider en een array van 1536 floats van de andere zijn voor je schema hetzelfde object, en vrijwel niemand slaat het producerende model op als metadata op de rij. Dat ene ontbrekende veld is waarom deze migraties later veranderen in archeologie, en het is ook waarom de faalmodus stilte is in plaats van een stack trace.

## Zelfde dimensies, andere ruimte

Twee embeddingmodellen met 1536 dimensies delen geen coördinatenstelsel. Elk model heeft tijdens training zijn eigen ordening van betekenis geleerd, en de assen van die ordening zijn een artefact van die specifieke trainingsrun. Dimensie 412 in model A codeert niets dat verband houdt met dimensie 412 in model B. Een gelijke outputgrootte is een opslagtoeval, geen compatibiliteit.

![Embedding model uitfasering: waarom retrieval stilletjes breekt](/images/blog/embedding-model-deprecation-migration/1.jpg)

Cosine similarity tussen een documentvector van het oude model en een queryvector van het nieuwe model is dus geen zwak of ruizig signaal, maar een betekenisloos signaal. In de praktijk ziet het er niet betekenisloos uit, en daar zit het hele probleem: het dot product levert nog steeds een getal tussen -1 en 1, de index rankt er nog steeds op, en de top-k komt nog steeds terug met tien chunks. Die staan alleen dichter bij willekeurig dan bij relevant. Iemand vraagt naar de opbouw van ouderschapsverlof en krijgt de chunk over het declaratiebeleid, met overtuiging geherformuleerd door het LLM erboven.

Wat dit erger maakt dan een harde fout: gedeeltelijk herembedden geeft gedeeltelijke schade. Backfill 70% van je corpus, laat 30% op het oude model staan, en je retrieval begint systematisch de subset te bevoordelen die het model van de query deelt. Documenten in die achtergebleven 30% worden in de praktijk onvindbaar. Geen enkele error rate beweegt. Je p95-latency is prima. Supportmeldingen in de stijl van "hij vond dat document eerst wel" komen drie weken later binnen, ruim nadat iemand ze nog aan de backfill-job koppelt.

### De drempelwaarden in je code betekenen niets meer

Vrijwel elke RAG-stack in productie heeft ergens in het retrievalpad getallen hardcoded staan. Een minimale similarity van 0.78 waaronder je de chunk onderdrukt. Een fallback naar "die informatie heb ik niet" als niets boven 0.72 komt. Een reranker die alleen kandidaten boven een bepaalde vloer ziet. Soms ook een cache key, een dedup-drempel, of een clusteringstap die bijna identieke chunks samenvoegt.

Die constanten zijn getuned tegen de scoreverdeling van één specifiek model. Andere modellen geven andere verdelingen. Sommige zitten in een smalle band waarin bijna alles tussen 0.7 en 0.9 scoort, waardoor 0.78 echt discrimineert. Andere spreiden hun scores veel verder, en dan laat diezelfde 0.78 alles door of helemaal niets. Ik heb een swap meegemaakt waarbij de verdeling van het nieuwe model krapper was en de bestaande vloer stilletjes correcte chunks begon te onderdrukken. Dat maakte van een retrievalwijziging een zichtbare stijging in "ik kan dat niet vinden"-antwoorden. Het model was beter. De constante was nu verkeerd.

Grep daarom als eerste je codebase op float-literals in het retrievalpad en schrijf per getal op wat het hoorde te bereiken. Als niemand kan vertellen waarom het 0.78 is, dan is dat het eerste dat de migratie opnieuw moet vaststellen in plaats van meeneemt.

## Bouw de shadow index voordat je productie aanraakt

De enige variant die ik teams laat draaien, is een tweede index, volledig gevuld met het nieuwe model, naast de productie-index. Aparte collection, aparte tabel, aparte namespace, hoe je store het ook noemt. Productie blijft de hele tijd uit de oude index serveren.

Een shadow index geeft je drie dingen die een in-place backfill niet kan geven. Je draait de backfill op het tempo dat je rate limits toestaan, zonder enig moment waarop de index gemengd is. Je kunt beide indexen met dezelfde input bevragen en vergelijken, wat de enige manier is om te kwantificeren wat er veranderde. En als het nieuwe model op jouw corpus slechter blijkt, wat bij domeinspecifieke tekst echt voorkomt, dan is rollback het verwijderen van een collection in plaats van alles terug-embedden.

Bouw hem op uit de brondocumenten, niet uit de oude index. Draai de ingestiepipeline end-to-end opnieuw, want het nieuwe model kan een andere maximale inputlengte hebben, en als je chunker op de oude limiet was gedimensioneerd, verschuiven de chunkgrenzen zelf. Dit is ook het moment om te checken of het nieuwe model dimension truncation ondersteunt: 1536 van 3072 dimensies opslaan versus alle 3072 is een beslissing met echte gevolgen voor opslag en recall, en die neem je veel goedkoper nu dan nadat de index live staat.

## De eval diff die vertelt of retrieval het hield

Gemiddelde similarity-scores over de twee indexen naast elkaar zeggen je niets, omdat de verdelingen niet vergelijkbaar zijn. Wat je nodig hebt is een gelabelde set queries met bekende correcte chunks, tegen beide indexen gedraaid en op dezelfde manier gescoord.

Drie metingen beslechten het. Recall at k: hoe vaak de correcte chunk in de top k staat, per index. Rangverschuiving voor de queries waar beide indexen de juiste chunk vinden, want van positie 2 naar positie 8 is wel degelijk belangrijk als je er maar vijf doorgeeft aan het model. En de verzameling queries waar oud hem vond en nieuw niet, want dat is je echte regressielijst en meestal de nuttigste output van de hele exercitie. Heb je het eval-harnas al staan dat ik beschreef in [RAG evaluatie metrics: retrieval en generatie apart meten](/blog/rag-evaluation-metrics-production), dan is dit één extra run tegen een andere index.

Tweehonderd gelabelde queries is genoeg om een retrieval eval regressie te pakken die iets uitmaakt. Je hebt geen duizenden nodig en geen perfecte steekproef, maar de queries moeten wel uit echt verkeer komen en niet uit iemands voorstelling van wat gebruikers vragen. Trek ze uit de logs, label de juiste chunk met de hand, en accepteer dat dit een middag ongeïnspireerd werk is. Teams slaan het over en kunnen dan de enige vraag niet beantwoorden die de deadline forceert: is retrieval beter of slechter geworden.

## Wat het herembedden van een paar miljoen chunks echt kost

De API-rekening is doorgaans het minst interessante getal. Neem een corpus van drie miljoen chunks van gemiddeld 400 tokens, dus ruw 1,2 miljard tokens. Tegen een gepubliceerd tarief van $0,02 per miljoen tokens is dat ongeveer $24 aan embedding-calls. Tegen $0,13 per miljoen zit je rond $156. Hoe dan ook niet de regel waarop iemand een besluit neemt.

Doorlooptijd is dat wel. Als de embedding rate limit op je account één miljoen tokens per minuut is, vraagt 1,2 miljard tokens 1.200 minuten pure throughput, dus zo'n 20 uur bij perfecte batch packing en nul retries. Echte runs krijgen geen van beide. Batches falen, documenten moeten opnieuw opgehaald worden, en iemand ontdekt in uur zes dat 40.000 PDF's anders extracten dan achttien maanden geleden. Reken op twee tot drie dagen wandkloktijd voor een corpus van die omvang en bouw de job zo dat hij vanaf een checkpoint hervat in plaats van opnieuw begint.

Dan is er de index zelf. Nieuwe vectoren betekenen een nieuwe HNSW- of IVF-structuur, en die bouwen is CPU- en geheugenwerk op jouw database, niet aan de kant van de provider. Twee indexen tegelijk draaien verdubbelt je vectoropslag ruwweg zolang het duurt. Op een managed vector store kan dat de grootste echte kostenpost van de hele vector store migratie zijn, en het is slim dat getal te checken voordat de shadow index je finance-collega verrast.

## Dual-write, vergelijken, uitfaseren

Zodra de shadow index bestaat en de eval diff acceptabel is, is de cutover een verkeersprobleem in plaats van een dataprobleem. Eerst dual-write: elk nieuw of gewijzigd document wordt in beide indexen geëmbed, zodat de shadow niet wegdrijft van de werkelijkheid terwijl je evalueert. Daarna routeer je een klein deel van het live verkeer naar de nieuwe index, log je beide resultsets voor dezelfde query, en laat je een mens een steekproef van de verschillen lezen. Dezelfde canary-discipline die ik voor generatiemodellen gebruik geldt hier, en [waarom een modelwissel een migratie is en geen config](/blog/llm-model-migration-canary-test) gaat dieper in op de mechaniek van traffic splitting.

Houd de oude index minstens twee weken na de volledige shadow index cutover in leven. Retrievalregressies komen via gebruikersgedrag naar boven en niet via alerts, en twee weken is ongeveer hoe lang de staart van zeldzame queries erover doet om de delen van je corpus te raken die je eval set niet dekt.

Eén documentatiestap verdient zich elke keer terug. Zet de naam en versie van het embeddingmodel als metadata op elke vector, of stempel het minimaal op de collection. Als de volgende deprecation-mail komt, mogelijk nadat de persoon die deze migratie draaide is vertrokken, is dat veld het verschil tussen een gepland project en een archeologische opgraving. Het hoort op dezelfde lijst van vector store assets die volgens mij in elk buildcontract vastgelegd moet worden, zoals ik beschrijf in [wie het model bezit bij oplevering](/blog/ai-feature-build-ip-ownership).

## De week dat de mail binnenkomt

Voordat je de datum van de provider tot jouw datum maakt, zijn er vijf dingen die het checken waard zijn:

- **Vind elke plek waar je embeddings aanroept.** Ingestie, querypad, elke rerank- of dedupstap, en de offline scripts die niemand sinds de launch heeft gedraaid. Teams vinden routinematig een vierde.
- **Tel je corpus in tokens, niet in documenten.** Dat getal drijft zowel de kostenschatting als de rate-limitrekensom, en zonder dat getal is niets in het plan geloofwaardig.
- **Maak de lijst met hardcoded drempels** en schrijf per drempel de bedoeling erachter op.
- **Controleer of de brondocumenten nog beschikbaar zijn.** Herembedden heeft de originele tekst nodig. Als je pipeline bronbestanden na ingestie weggooide, is dat een veel groter probleem dan de uitfasering, en dat ontdek je liever nu.
- **Vergelijk het dimensieaantal en de max inputlengte van het nieuwe model** met je huidige schema en je chunker.

De deadline is doorgaans ruim genoeg dat niets hiervan gehaast hoeft. Wat misgaat, is dat het werk tegen de deadline wordt ingepland in plaats van tegen de eval, waardoor de swap in de laatste week gebeurt zonder baseline om mee te vergelijken en zonder manier om te zien of er iets gebroken is.

## Veelgestelde vragen

### Kan ik oude en nieuwe embeddings in één index houden als ik op model filter?

Technisch kan het, als je store metadata-filtering ondersteunt en je elke query partitioneert. In de praktijk verdubbel je je querypad, en je hebt nog steeds een regel nodig voor welke partitie welke vraag beantwoordt. Het is eenvoudiger om de twee als aparte indexen te behandelen en in één keer over te gaan.

### Het nieuwe model heeft identieke dimensies. Moet ik echt alles herembedden?

Ja. Het dimensieaantal beschrijft de vorm van de output, niet de ruimte waarin die leeft. Queryvectoren uit het nieuwe model zijn niet vergelijkbaar met documentvectoren uit het oude, ongeacht of de grootte klopt.

### Beschermt een reranker me hiertegen?

Deels, en alleen als de reranker een losse cross-encoder is die query en tekst samen scoort in plaats van embeddings te vergelijken. Een reranker kan een slechte kandidatenset herordenen, maar hij kan geen chunk ophalen die de eerste zoekstap nooit teruggaf. Gebroken recall blijft gebroken.

### Voorkomt een zelfgehost open embeddingmodel uitfaseringen helemaal?

Het haalt het schema van de leverancier weg, wat echt iets waard is als je de inferentiecapaciteit hebt om het te serveren. De upgradebeslissing blijft uiteindelijk bij jou, want ook open modellen worden beter, en je neemt de GPU-kosten en het opswerk erbij. Het verandert wie de tijdlijn bepaalt, niet of er een migratie komt.

Staat er een deprecation-deadline in je agenda en heeft je RAG-systeem geen eval set, geen shadow-indexpatroon en geen registratie van welk model de vectoren in productie schreef, dan is dat precies wat een Production Hardening-traject dekt: drie tot zes weken om het retrieval-evalharnas te bouwen, de shadow index en de eval diff te draaien, en een gefaseerde cutover uit te voeren met monitoring die een regressie daadwerkelijk zou opmerken. Op de [servicepagina](/services) staat de scope, en via [contact](/contact) kun je je corpusgrootte en deadline schetsen als je wil weten of die datum realistisch is.
