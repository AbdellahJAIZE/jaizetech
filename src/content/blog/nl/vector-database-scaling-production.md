---
title: "Vector database schalen: wat breekt als corpus en tenants groeien"
description: "Vector database schalen gaat niet over tooling, maar over filtering, geheugen en tenancy. Een mentaal model om te bepalen of je moet tunen of migreren."
published: "2026-12-26"
tags: ["vector database", "pgvector", "RAG", "multi-tenant", "database performance"]
ogImage: "/images/blog/vector-database-scaling-production/cover.jpg"
primaryService: "hardening"
---
De vraag die ertoe doet is niet welke vector database je had moeten kiezen. Hij is smaller en beter te beantwoorden: als je corpus groeit van 80.000 chunks naar 4 miljoen en je tenantaantal van 3 naar 300, wat degradeert dan als eerste, en is dat met een parameter te repareren of alleen met een andere opslaglayout?

De meeste teams die ik in deze fase tegenkom hebben een RAG-feature die prachtig draaide op pgvector tegen een kleine tabel en nu traag en duur aanvoelt. Het interne debat is ingeklapt tot drie opties: de index tunen, er een cache voor zetten, of migreren naar een dedicated store. **Vector database schalen** wordt dan besproken alsof het een infrastructuurwissel is. Dat is het niet. Het indextype, de filterstrategie en de tenantlayout zitten ingebakken in hoe de data fysiek is opgeslagen, en geen daarvan is config die je om twee uur 's nachts tijdens een incident omzet.

Hieronder staat het mentale model dat ik gebruik als ik zo'n stack doorlicht: welke laag de latency werkelijk produceert, welke faalmodus pgvector slecht afhandelt by design in plaats van door misconfiguratie, en de beslisregel voor de vraag of een migratie de weken waard is die hij kost.

## Niet welke store, maar wat als eerste breekt

Een vector store doet vier dingen, en die schalen onafhankelijk van elkaar. Hij slaat vectoren op. Hij bouwt en onderhoudt een approximate nearest neighbour index daarover. Hij past metadatafilters toe naast de similarity search. En hij houdt tenants uit elkaar. Teams benchmarken taak één en twee in de POC, constateren dat beide prima zijn, en gaan live.

Taak drie en vier zijn de dingen die bijten, want die worden pas duur zodra de data heterogeen wordt. In dev is je filter `WHERE tenant_id = 1` tegen een tabel waarin tenant 1 goed is voor 90% van de rijen, wat het makkelijkst denkbare geval is voor elke index ter wereld. In productie draait exact dezelfde querystructuur tegen een tabel waarin tenant 1 nog 0,3% van de rijen is, en de index heeft geen idee dat wat je vraagt zeldzaam is.

Het eerste wat je dus vaststelt is geen vendor shortlist. Het is een profiel: welk deel van je retrieval-requests gefilterd is, hoe selectief die filters zijn, hoeveel vectoren er in de hot set zitten, of de index in geheugen past, en hoe vaak je embeddings herschrijft. Vijf getallen. Zonder die getallen is elke migratiebeslissing een gok in architectuurkleding.

## Latency zakt eerder weg dan accuracy, en de meeste dashboards kijken naar de verkeerde

Retrievalkwaliteit is opmerkelijk koppig. Met een verstandige HNSW-configuratie ligt recall@10 op een corpus van 4 miljoen vectoren meestal dicht genoeg bij wat het was bij 80.000 dat je evalsuite er niet op afgaat. Latency is wat beweegt, en het beweegt niet-lineair, precies de vorm die het makkelijk maakt om te negeren tot het niet meer kan.

![Vector database schalen: wat breekt als corpus en tenants groeien](/images/blog/vector-database-scaling-production/1.jpg)

Het mechanisme is saai. Een HNSW-index is een graaf, en bevragen betekent hoppen tussen nodes. Die hops zijn random access. Zolang de index en de vectoren in page cache leven, kost een hop vrijwel niets. Zodra de index groter wordt dan het geheugen dat Postgres er daadwerkelijk aan kan geven, wordt een deel van die hops een diskread, en omdat het toegangspatroon random is in plaats van sequentieel degradeer je niet netjes. p50 ziet er vaak nog weken prima uit nadat p95 is verdubbeld, en dat is exact waarom een team verrast kan worden door zijn eigen grafieken.

Voor een embedding van 1536 dimensies in float32 is elke vector ongeveer 6 KB, nog voor enige indexoverhead. Een miljoen daarvan is 6 GB aan ruwe vectordata die vecht om dezelfde buffer cache als je OLTP-workload. Dat sommetje alleen al verklaart het merendeel van de "pgvector is traag geworden"-meldingen die ik heb bekeken, en het is ook de reden dat de eerste fix meestal geen migratie is: retrieval naar een read replica verplaatsen, of overstappen op `halfvec`, of allebei, koopt echte ruimte terug zonder dat je applicatiecode aanraakt.

Meet alleen eerst waar de tijd heen gaat. Ik heb features geprofileerd waarin retrieval 40 ms was van een respons van 4 seconden terwijl het team een migratie van zes weken aan het plannen was. De reranker en de generatiecall hadden de rest. Dezelfde discipline die ik beschrijf in [de echte bottleneck vinden in LLM-latency](/blog/llm-latency-audit-production) geldt hier: instrumenteer de retrieval-span los van het embedden van de query, los van reranking, los van de completion. RAG retrieval latency is een specifiek getal, geen gevoel.

## Metadatafiltering is waar generieke SQL-extensies het snelst terrein verliezen

Dit is het werkelijke architectuurverschil, en het is de moeite waard om het goed te begrijpen in plaats van als benchmarkkop.

Een approximate index geeft de nearest neighbours terug die hij kan vinden door zijn graaf te doorlopen. Een filter zegt: "maar alleen rijen die aan dit predicaat voldoen". Er zijn twee manieren om die te combineren. Eerst filteren en dan de overgebleven set exact doorzoeken, wat snel is bij een smal predicaat en rampzalig bij een breed predicaat. Of de index doorzoeken en daarna de niet-matchende resultaten weggooien, wat snel is bij een breed predicaat en bijna niets teruggeeft bij een smal predicaat.

Postgres moet via de planner een van beide kiezen, op basis van statistieken die rijaantallen kennen maar niets weten van vectorbuurten. De klassieke faalmodus is het tweede pad: HNSW loopt `ef_search` kandidaten af, het filter gooit het grootste deel weg, en je vroeg om 10 resultaten en kreeg er 3. pgvector 0.8 heeft iterative index scans toegevoegd om precies dit aan te pakken, en die helpen, maar de manier waarop ze helpen is door door te scannen tot er genoeg matchende rijen gevonden zijn. Daarmee wordt een stil recall-probleem een zichtbaar tail-latency-probleem. Beter, oprecht. Nog steeds een prijs die je op querytijd betaalt, en hij schaalt mee met hoe ongelukkig het filter uitvalt.

Purpose-built stores pakken dit aan in de opslaglayout. Qdrant bouwt payload-indexen en legt extra graaflinks aan zodat gefilterde subgrafen verbonden blijven. Milvus heeft partition keys. Pinecone heeft namespaces. Het gemeenschappelijke idee is dat het filter bekend is bij de indexstructuur in plaats van er bovenop te worden gelegd. Dat kun je in pgvector niet natunen, al kun je het voor een klein aantal bekende predicaten benaderen met partiële indexen, en dat is een onderbenutte optie.

Praktische test: zet p95 retrieval latency uit tegen filterselectiviteit. Stijgt de latency naarmate het filter smaller wordt, dan is filtering je bottleneck en verschuift tunen alleen de klif, het haalt hem niet weg. Volgt de latency juist de corpusgrootte, dan heb je een geheugenprobleem, en geheugenproblemen hebben goedkopere oplossingen.

## Wat herindexeren echt kost voorbij een paar miljoen vectoren

In de POC is documenten toevoegen gratis. Je insert rijen, de index werkt incrementeel bij, niemand merkt iets. Voor inserts blijft dat nog heel lang waar. Wat ophoudt gratis te zijn is de volledige rebuild.

HNSW-builds zijn memory-bound. Past de graaf tijdens de bouw in `maintenance_work_mem`, dan is de build redelijk vlot en parallelliseert hij over workers. Past hij niet, dan spilt de build en wordt de wall-clock tijd veel slechter, vaak met een ordegrootte in plaats van een percentage. De kostencurve voor een rebuild heeft dus een knik, en die knik is een functie van je RAM, niet van je geduld.

Dat telt zwaarder dan het klinkt, want rebuilds zijn geen zeldzame gebeurtenissen in een volwassen wordend RAG-systeem. Je herbouwt als je `m` of `ef_construction` wijzigt. Je herbouwt als je van float32 naar halfvec gaat. En je herbouwt alles als je van embeddingmodel wisselt, wat gebeurt op het schema van de provider en niet op dat van jou. Ik schreef eerder over hoe [embeddingmodel-uitfasering retrieval stilletjes sloopt](/blog/embedding-model-deprecation-migration); het opslaggevolg is dat een re-embed een volledige backfill plus een volledige indexbuild is, waarbij je de oude index verkeer moet laten serveren terwijl de nieuwe wordt geschreven. Is er in je huidige setup geen ruimte voor twee kopieën van de index, dan heb je geen zero-downtime pad, en die beperking ontdek je liever vóór de deprecation-mail dan erna.

## Multi-tenant isolatie verandert de vorm van de index, niet alleen de query

Teams modelleren tenancy meestal als een kolom, omdat de rest van de applicatie dat ook doet. Voor vector search is het een opslagbeslissing.

Eén gedeelde index met een `tenant_id`-filter geeft je de slechtste versie van het filterprobleem hierboven, en het betekent bovendien dat de vectoren van een luidruchtige tenant in dezelfde graaf zitten als die van alle anderen. Eén index per tenant geeft schone isolatie en voorspelbare latency, maar Postgres is niet dol op duizenden partiële indexen en de geheugenoverhead per index houdt op een afrondingsfout te zijn. Dedicated stores splitsen het verschil met tenant-aware payload indexing, waarbij de engine de structuur per tenant intern bijhoudt zonder dat jij duizenden objecten beheert.

De correctheidskant weegt hier even zwaar als de performancekant. Multi-tenant vector search is een plek waar een ontbrekend predicaat geen error gooit, maar gewoon een plausibele chunk van de verkeerde klant teruggeeft, met een nette similarity score erbij. Dat is de lekklasse die ik behandelde in [waar je RAG-stack echt lekt tussen tenants](/blog/multi-tenant-ai-feature-data-leaks), en die hoort in je testsuite als expliciete cross-tenant retrieval-asserties, niet in een checklist bij de code review.

## Wat een migratie opnieuw draait, en wat je alleen hoeft om te hangen

De optimistische versie van een vector database migratie luidt: schrijf een adapter, backfill, wijzig een environment variable. Een deel daarvan klopt ook echt. Je chunkingstrategie, je embeddingmodel, je prompttemplate en je reranker zitten allemaal bovenstrooms van de store en gaan ongemoeid mee.

Wat wel opnieuw moet:

- **De indexbuild**, inclusief het opnieuw tunen van `m`, `ef_construction` en hun equivalenten. Parameters dragen niet over tussen engines, zelfs niet als de namen overeenkomen.
- **Filtersemantiek.** Pre-filter en post-filter stores geven verschillende resultaatsets voor dezelfde query. Je top-k is niet stabiel over de verhuizing heen.
- **Scoresemantiek.** Afstandsmaten, normalisatie en scoreranges verschillen. Elke drempel in je code (`if score > 0.78`) is nu fout, en stil fout.
- **Tenant-isolatietests**, herschreven tegen het nieuwe isolatieprimitief.
- **Verwijder- en bewaarpaden.** AVG-deletes, soft deletes en tombstone-gedrag werken allemaal anders, en dit is het stuk dat vergeten wordt tot een FG ernaar vraagt.
- **De evalsuite, end to end opnieuw.** Niet als formaliteit. Een storewissel verschuift retrievalresultaten, dat verschuift faithfulness, en dat verschuift antwoordkwaliteit. Heb je geen [retrieval- en faithfulness-metrics met een ship gate](/blog/rag-evaluation-metrics-production), dan kun je een geslaagde migratie niet onderscheiden van een regressie.

Reken op drie tot zes weken voor een echte migratie op een productiesysteem met live verkeer, waarvan het meeste opgaat aan dual-write, verificatie en cutover, niet aan de adapter.

## Vector database schalen: drie signalen om te verhuizen, twee om te blijven

Verhuis als p95 retrieval latency correleert met filterselectiviteit in plaats van met corpusgrootte, en je partiële indexen al hebt geprobeerd. Dat is een structurele mismatch en tunen lost die niet op.

Verhuis als de index zelfs op een dedicated read replica niet in geheugen past en quantisatie je recall kost die je niet kunt missen. Op dat punt wil je een engine die is ontworpen om vanaf disk te serveren met mmap en gequantiseerde vectoren, niet een die dat als randgeval behandelt.

Verhuis als je continu opnieuw embedt (frequente modelwissels, per tenant fine-tuned embeddings, of live documentchurn op volume) en je versioned collections met een atomische alias-swap nodig hebt. Dat met de hand doen in Postgres kan, maar het is onaangenaam werk.

Blijf als de retrieval-span een kleine fractie van je totale responstijd is. Fix eerst de reranker, het aantal chunks of de generatiecall; een snellere store wordt niet zichtbaar in je gebruikersgerichte cijfers.

En blijf als je onder een paar miljoen vectoren zit met grove filters. Op die omvang is pgvector production performance meestal terug te winnen met een dedicated replica, `halfvec`, een fatsoenlijk gedimensioneerde `maintenance_work_mem`, een getunede `ef_search` en partiële indexen op je twee of drie echte predicaten. Dat werk kost dagen, geen weken, en het houdt de migratie beschikbaar voor later met betere informatie. De meeste gevallen van "pgvector volstaat niet meer" die ik doorlicht blijken een van de andere storingen uit [waarom RAG in productie breekt](/blog/rag-breaks-in-production) te zijn, verkleed als opslagprobleem.

Uitzoeken in welke van die vijf situaties je daadwerkelijk zit is de eerste week van een Production Hardening-traject: het retrievalpad instrumenteren, latency meten tegen filterselectiviteit en index-residency, en dan óf de bestaande store tunen óf de migratie fatsoenlijk scopen, over drie tot zes weken evals, monitoring en een geharde cutover. Zit je naar deze beslissing te staren met een groeiend corpus en geen profiel, dan staat de scope op de [dienstenpagina](/services) en kun je je setup beschrijven via [contact](/contact).
