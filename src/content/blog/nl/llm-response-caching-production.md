---
title: "LLM caching productie: waarom je rekening niet daalt"
description: "LLM caching productie draait vaak op hoge hit rates zonder lagere kosten of correcte antwoorden. Zo trace, meet en fix je dat echt."
published: "2026-12-08"
tags: ["LLM caching", "productie", "semantic caching", "multi-tenant", "AI observability"]
ogImage: "/images/blog/llm-response-caching-production/cover.jpg"
primaryService: "hardening"
---
Een hit rate van 61% met een rekening die 4% zakte: dat is het meest voorkomende resultaat dat ik zie bij LLM caching productie-rollouts. Het dashboard zegt dat de cache werkt. Finance zegt van niet. Beide hebben gelijk, want hit rate meet hoe vaak je een modelcall hebt vermeden, niet wat die vermeden calls waard waren, en de goedkope calls zijn vrijwel altijd degene die zich herhalen.

Het tweede resultaat is erger en duurt langer om te vinden. Twee gebruikers stellen vragen die in embedding-ruimte dicht genoeg bij elkaar liggen om te botsen, en de tweede krijgt een antwoord dat voor de eerste geschreven is. Niemand maakt er een ticket van, want een zelfverzekerd fout antwoord ziet er precies zo uit als een zelfverzekerd juist antwoord. Ik heb caches gevonden die wekenlang antwoorden uitserveerden die bij een andere tenant hoorden, pas opgemerkt omdat één klant een projectnaam zag die niet van hem was.

Dit is de werkwijze die ik gebruik als een team zegt dat caching live staat en de besparing ontbreekt: traceer het request-pad, classificeer de matchstrategie, behandel TTL als correctheid, controleer de key, en meet daarna het ene getal dat niemand heeft.

## Traceer eerst waar de cache in het request-pad hangt

Voordat je over matchstrategieën gaat discussiëren: zoek de laag. In de meeste stacks zijn er vier kandidaatposities, en ze cachen volstrekt verschillende dingen.

- **Prompt caching aan providerkant.** OpenAI, Anthropic en Google geven allemaal korting op herhaalde input-prefixen. Dit is niet jouw cache. Het werkt automatisch of met een cache-marker, het helpt alleen aan de inputkant, en het verloopt binnen minuten. Het is ook de verandering met de hoogste hefboom bij lange system prompts, omdat je de prefix één keer betaalt in plaats van bij elke turn.
- **Je eigen response cache vóór de modelcall.** Key erin, volledige completion eruit. Dit is wat de meeste mensen met caching bedoelen, en hier wonen beide faalmodi.
- **De retrieval cache in een RAG-pipeline.** Embedding-lookups en opgehaalde chunks cachen, niet het gegenereerde antwoord. Meestal de veiligste winst en bijna altijd overgeslagen, omdat het minder spannend is dan het antwoord cachen.
- **De HTTP- of CDN-laag.** Prima voor statische assets, en een valkuil voor alles wat persoonlijk is. Komt het antwoord van een ingelogde gebruiker in een gedeelde edge cache terecht, dan heb je geen kostenoptimalisatie gebouwd maar een datalek.

Schrijf op welke van deze vier je hebt. Ik laat teams het tekenen, en ongeveer de helft ontdekt dat er twee caches op verschillende lagen staan, toegevoegd door verschillende mensen, met verschillende TTL's, en zonder één plek waar je ze kunt invalideren. In die toestand wordt een cache invalidation AI feature-bug onmogelijk om over na te denken: je repareert het verouderde antwoord in Redis, de edge serveert het nog een uur gewoon door, en de engineer die de fix deployde concludeert dat de cache spookt.

De positie bepaalt ook wat je later kunt meten. Een cache in je applicatiecode kan de key loggen, het matchtype, de leeftijd van de entry en de tenant. Een cache op de edge geeft je een hit-header en verder niets. Wil je ooit correctheid debuggen, hou de cache dan op een plek waar je [observability-stack](/blog/llm-observability-production-monitoring) hem ziet.

## Exact match en semantic caching verbergen verschillende leugens

Een exact-match cache keyt op een hash van de volledige prompt, meestal genormaliseerd op witruimte en hoofdletters. De false positive rate ligt bij nul, en daarom is het een redelijke eerste bouwstap. Het probleem is dekking: natuurlijke taal herhaalt zich bijna nooit byte voor byte. Echt verkeer levert hit rates van een paar procent op bij open vragen, en veel hogere bij alles wat uit een template komt.

![LLM caching productie: waarom je rekening niet daalt](/images/blog/llm-response-caching-production/1.jpg)

Dat brengt ons bij de economie ervan. De calls die een exact-match cache raken, zijn de saaie: classificatie, tag-extractie, dezelfde twaalf FAQ-vragen letterlijk identiek geformuleerd omdat ze uit buttons in je UI komen. Die calls waren al kort, liepen al op je goedkoopste model en waren al een klein deel van je spend. Het RAG-antwoord van 8.000 tokens met veertig documenten context, degene die de rekening écht maakt, is elke keer uniek omdat de gebruiker zijn eigen zin typte. Hit rate klimt, spend beweegt nauwelijks. Heb je je spend nog niet uitgesplitst per request-type, dan is het werk rond [kostentoerekening](/blog/llm-cost-attribution-per-customer) een voorwaarde en geen luxe, want zonder dat kun je niet zien welke gecachete call het cachen waard was.

Semantic caching LLM-antwoorden is de gebruikelijke volgende stap: embed de inkomende vraag, zoek een eerdere vraag boven een cosine-similariteitsdrempel, geef dat antwoord terug. De dekking schiet omhoog. De false positive rate ook, en die false positives zijn niet willekeurig. Ze clusteren precies daar waar het belang het grootst is, omdat het onderscheidende token vaak klein en semantisch licht is:

- "Kan ik mijn jaarabonnement opzeggen?" versus "Kan ik mijn jaarabonnement na 14 dagen opzeggen?"
- "Wat is de opzegtermijn voor een zzp'er?" versus "Wat is de opzegtermijn voor een werknemer?"
- "Laat de Q3-omzet zien" versus "Laat de Q3-omzet zien exclusief intercompany"
- Alles met een ontkenning erin. Embeddings zijn notoir zwak in "niet".

Kies een drempel en je kiest een afruil die je niet kunt zien. Op 0,95 vang je parafrases en bots je nog steeds op numerieke kwalificaties. Op 0,85 serveer je meerdere keren per dag het verkeerde antwoord op een wezenlijk andere vraag. Er bestaat geen veilig universeel getal, en daarom behandel ik drempelkeuze als een eval-probleem: bouw een set vraagparen uit je echte logs, label elk paar als zelfde-antwoord of ander-antwoord, en meet de false positive rate van je drempel tegen die set. Draai je al [continuous evals](/blog/llm-evaluation-production-continuous-eval), dan ben je twintig gelabelde paren verwijderd van een echte shipgate.

Twee mitigaties verdienen hun plek. Cache nooit semantisch over intents die iets schrijven of vastleggen. En laat de cache de bronvraag teruggeven aan de applicatie, zodat je kunt loggen wat matchte en, waar het product het toelaat, de gebruiker kunt tonen welke vraag er feitelijk beantwoord is.

## TTL is een correctheidsbeslissing, geen performanceknop

De TTL die ik het vaakst zie is 3600 seconden, en de reden dat het 3600 is, is dat dit het getal in het voorbeeld in de docs was. Dat is geen beleid. De juiste TTL is een functie van hoe snel de data achter het antwoord verandert, en verschillende antwoorden binnen hetzelfde product lopen op totaal verschillende klokken.

Een vraag die volledig uit een statische beleids-PDF komt, mag een week in de cache. Een vraag die uit een prijstabel komt die marketing in een CMS bijwerkt, mag in de cache tot de volgende CMS-publicatie, en dan is het juiste mechanisme geen TTL maar een invalidatie-event. Een vraag die uit live voorraad of uit de accountstatus van een gebruiker komt, mag niet langer gecachet worden dan de veroudering die de business accepteert, en dat getal komt van de business, niet van engineering.

De praktische zet is: tag elke cache-entry met de bronnen die hem gegenereerd hebben, en invalideer per tag als een bron verandert. In een RAG-systeem zijn dat de document-ID's die zijn opgehaald. Wordt een document geherindexeerd, gooi dan elk gecachet antwoord weg dat eruit citeerde. Dat is meer werk dan een TTL, en het is het verschil tussen een stale LLM response als begrensd risico en als permanente mogelijkheid.

Nog iets dat bijt: zet het model en de promptversie in de key. Een promptrevisie die een toonprobleem oplost doet niets als 60% van het verkeer nog antwoorden krijgt die met de vorige prompt zijn gegenereerd. Hetzelfde geldt voor een modelupgrade. Zit je midden in een [migratie](/blog/llm-model-migration-canary-test), dan verbergt de cache je canary vrolijk voor precies de gebruikers op wie je test.

## De tenant hoort in de key voordat het model erin hoort

In een multi-tenant product begint de cache key met de tenant-ID. Niet de user-ID, niet de sessie, de tenant, en daaronder wat je autorisatiemodel verder aan scoping gebruikt. Opgeschreven klinkt dit voor de hand liggend, en het is een van de bevindingen die ik het vaakst rapporteer.

De fout is structureel, niet slordig. Iemand bouwt de cache als een dunne wrapper om de modelclient, want dat is de nette plek. Op die laag is de prompt al samengesteld en is de tenantcontext platgeslagen tot een string opgehaalde tekst. Hash je de prompt, dan zit je per ongeluk goed. Hash je een genormaliseerde versie van de vraag van de gebruiker, en dat is precies wat semantic caching je dwingt te doen, dan verdampt de tenantgrens.

De regel die ik aanhoud: de cache-lookup gebeurt binnen de autorisatiegrens, met tenant en rol als expliciete onderdelen van de key, nooit afgeleid uit de promptinhoud. Kunnen de rechten van een gebruiker bepalen wat het antwoord mag bevatten, dan horen die rechten ook in de key. Waar dit misgaat in retrieval heb ik uitgewerkt in het stuk over [multi-tenant data-isolatie](/blog/multi-tenant-ai-feature-data-leaks). De cache is dezelfde bug één laag later, en moeilijker te zien omdat de retrieval-code op zichzelf correct lijkt.

Test het op de botte manier. Twee tenants, identieke vraag, assert verschillende antwoorden. Zet dat in CI. Het schrijven kost tien minuten en het is de enige test die elk tenant-key-incident dat ik gezien heb, had tegengehouden.

## Meet stale-serve rate, niet hit rate

Cache hit rate monitoring vertelt je dat de cache gebruikt wordt. Het zegt niets over of dat terecht was. Het getal dat ik op het dashboard wil is de stale-serve rate: het aandeel cache hits dat een antwoord teruggaf dat wezenlijk afwijkt van wat een verse modelcall geproduceerd zou hebben.

Je meet het met shadow sampling. Neem 1% tot 5% van je cache hits, serveer het gecachete antwoord normaal aan de gebruiker, en draai op de achtergrond alsnog de live call. Vergelijk de twee met een judge of een similariteitscheck en log de divergentie. Die gesamplede calls kosten echt geld, en dat is de tegenwerping die ik altijd krijg, maar op 2% van de hits is het een afrondingsfout tegen de besparing die de cache oplevert. Levert de cache niet genoeg op om 2% schaduwverkeer te financieren, dan heb je iets belangrijkers geleerd.

Daarna stuur je op drie getallen in plaats van op één:

- **Kosten per request, gesplitst in cached en uncached**, zodat je ziet of de hits op duur verkeer landen of alleen op de goedkope staart.
- **Stale-serve rate per matchtype.** Exact match hoort rond nul te liggen. Is dat niet zo, dan is je TTL of je invalidatie fout. Semantic match vertelt je of je drempel houdt.
- **Leeftijd bij serveren, p50 en p99.** In de p99 vind je de entry die al negen dagen dezelfde vraag beantwoordt omdat een invalidatiepad stil is opgehouden met vuren.

Alarmeer op de stale-serve rate, niet op de hit rate. Een hit rate die daalt is een kostenprobleem dat je volgende maand opmerkt. Een stale-serve rate die klimt is een correctheidsprobleem dat je klanten vandaag opmerken.

## LLM caching productie-klaar maken: de volgorde die ik aanhoud

De volgorde telt, omdat de goedkope stappen hier ook de veilige stappen zijn.

1. Zet provider prompt caching aan voor je system prompt en alle vaste context. Geen correctheidsrisico, direct effect op input-tokens, ruwweg een middag werk.
2. Cache embeddings en retrieval-resultaten, gekeyd op query-hash plus indexversie. Dat snijdt latency en embedding-spend zonder het gegenereerde antwoord aan te raken.
3. Meet waar je spend echt uit bestaat voordat je completions cachet. Bestaat de duurste 10% van je requests uit unieke long-context antwoorden, dan is een response cache de verkeerde fix en zitten de [echte kostendrijvers](/blog/llm-cost-spike-production) elders.
4. Voeg exact-match response caching toe met tenant, rol, model en promptversie in de key, plus brontags voor invalidatie. Lever de twee-tenant-test er direct bij.
5. Overweeg pas daarna semantic matching, en alleen met een gelabelde paren-set en een stale-serve metric die al draait.

De meeste teams doen stap 5 eerst, want dat is de stap die de hit rate laat bewegen. Het is ook de enige stap die het antwoord van de verkeerde klant kan uitserveren. De volgorde hierboven geeft je het grootste deel van de besparing voordat je dat risico aangaat. Wil je het complete beeld van waar het geld heen gaat in een productie-LLM-feature, dan heb ik de componenten uitgesplitst in [wat zo'n feature in 2026 echt kost](/blog/cost-of-production-llm-2026).

Caching is een van de goedkoopste hefbomen in een productie-LLM-feature en een van de makkelijkste om stil fout te doen, en daarom blijft het opduiken als bevinding in plaats van als fix. Een Production Hardening-traject loopt drie tot zes weken en is waar dit netjes wordt afgehecht: tenant-scoped keys, een TTL- en invalidatiebeleid dat hangt aan hoe snel jouw data werkelijk verandert, eval-onderbouwde drempels als je semantic matching wil, en stale-serve rate op het dashboard naast kosten. De scope staat op de [servicepagina](/services), en staat je hit rate omhoog terwijl je rekening vlak blijft, [stuur me dan de cijfers](/contact).
