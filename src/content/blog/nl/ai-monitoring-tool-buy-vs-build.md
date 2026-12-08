---
title: "AI monitoring tools productie: tracing, evals en alerting apart kopen"
description: "AI monitoring tools productie rekenen per span af, niet per gebruiker. Zo stel je de pricing-demo, evals en alerting goed op voor jouw volume."
published: "2026-12-08"
tags: ["AI monitoring", "LLM observability", "production AI", "tracing en evals", "AVG en AI"]
ogImage: "/images/blog/ai-monitoring-tool-buy-vs-build/cover.jpg"
primaryService: "hardening"
---
Tel het aantal spans in één request voordat je die call inplant. In de RAG- en agentsystemen die ik harden, levert één antwoord aan de gebruiker zelden één trace op: er is een retrieval-call, soms een rerank, de generatie, een guardrail of classifier, en één of twee tool calls. Zes tot tien spans per antwoord is normaal. Bij 2.000 antwoorden per dag zit je op 360.000 tot 600.000 spans per maand, en de meeste AI monitoring tools productie rekenen precies op dat getal af, niet op het aantal gebruikers dat je hebt.

Die rekensom is het nuttigste wat je kunt doen vóór een pricing demo, want het verandert een leveranciersgesprek van "ziet dit er mooi uit" in "wat kost dit bij het volume dat ik in maand zes verwacht, en welk van mijn drie echte problemen lost het op". De meeste technische leads komen die call binnen zonder beide getallen.

Het tweede wat je vooraf moet doen: bepalen wat je wilt dat de tool doet. Dat klinkt vanzelfsprekend. Het is het niet, want de drie dingen die mensen bedoelen als ze "AI observability" zeggen, zijn drie verschillende producten, en vrijwel elke leveranciers-UI zet alle drie in dezelfde linkernavigatie.

## Drie producten in één UI

**Tracing** is het onderdeel dat bijna een commodity is. Je wilt een slecht antwoord van afgelopen dinsdag 14:12 kunnen openen, de opgehaalde chunks zien, de exacte prompt na templating, de modelversie, tokenaantallen, latency per stap, en de tool calls met hun argumenten en responses. Dit is distributed tracing met LLM-vormige attributen op de spans. OpenTelemetry heeft GenAI semantic conventions, meerdere SDK's emitteren ze, en als je backend OTLP spreekt kun je die met een configwijziging op een leverancier of op je eigen collector richten. Tracing is precies het deel waarvoor je vendor lock-in moet weigeren.

**Evals** zijn een heel ander product. Een eval-platform bewaart datasets, draait scorers (LLM-as-judge, regex, exact match, retrieval-metrics zoals hit rate en faithfulness) tegen die datasets, versioneert de resultaten, en vertelt je of prompt v14 beter of slechter is dan v13 op de gevallen waar jij om geeft. Het moeilijke deel was nooit de runner. Het is de dataset: 150 tot 400 echte, gelabelde, adversariële cases uit je eigen verkeer. Een leverancier geeft je de runner in een middag. Niemand kan je de dataset geven, en daarom staat eval-tooling die zonder labelplan is gekocht na zes weken stil. Over de loop die wel werkt schreef ik in [LLM-evaluatie die productie overleeft](/blog/llm-evaluation-production-continuous-eval).

**Alerting** is de derde, en dat is degene die stil wordt onderverkocht. Je wilt een page als de refusal rate verdubbelt, als p95-latency over het getal in je SLA gaat, als de kosten per conversatie binnen een uur 40% omhoog springen, als de retrieval hit rate daalt nadat iemand heeft geherindexeerd. Dat betekent thresholds, windows, dedup, routing naar PagerDuty of Opsgenie of waar je oncall echt zit, en de mogelijkheid om te alerten op een afgeleide metric in plaats van een ruwe teller. Meerdere platformen die uitstekend zijn in tracing hebben alerting die neerkomt op een mailtje als er een error-span verschijnt.

Beoordeel een leverancier op alle drie apart. In mijn ervaring kantelt de ranglijst: de mooiste tracing-UI in je shortlist is vaak de zwakste in alerting, en het sterkste eval-platform is vaak dat met de kortste bewaartermijn voor traces.

## Wat AI monitoring tools productie-klaar maakt: de vragen voor de demo-call

Stuur deze vooraf. Een goede sales engineer antwoordt ze live, en de kwaliteit van het antwoord zegt meer dan de demo.

![AI monitoring tools productie: tracing, evals en alerting apart kopen](/images/blog/ai-monitoring-tool-buy-vs-build/1.jpg)

**Over instrumentatie.** "Emitteert jullie SDK OpenTelemetry, of een eigen formaat?" Als het proprietary is, is instrumenteren een rewrite en weggaan een tweede rewrite. Daarna: "Als ik al een OTel collector draai, kan ik dan tegelijk naar jullie en naar mijn eigen backend fan-outen?" En: "Welke frameworks hebben first-class auto-instrumentatie, en wat gebeurt er met spans uit een eigen orchestratielaag die ik zelf heb geschreven?" Veel teams zitten niet op LangChain of LlamaIndex, en auto-instrumentatiedemo's gaan er stilletjes van uit dat je dat wel doet.

**Over data.** "Wat is de retentie op ruwe traces bij mijn volume, en wat blijft er daarna over?" Veel plannen houden aggregaten een jaar en volledige payloads twee weken, wat precies omgekeerd is voor incidentwerk, want de vervelende klantklacht komt drie weken later binnen. Ook: "Kan ik velden redacten of hashen voordat ze mijn netwerk verlaten, client-side, of gebeurt redactie in jullie ingest-pipeline?" Er zit een juridisch verschil tussen die twee antwoorden.

**Over evals.** "Kan ik jullie scorers in mijn CI draaien, offline, tegen een dataset in mijn repo?" Als evals alleen in hun cloud lopen, hangt je deploy gate nu af van hun uptime. En: "Hoe krijg ik 300 productietraces in een gelabelde dataset?" Het eerlijke antwoord bevat een mens die een dag of twee labelt. Is het antwoord "onze LLM judge doet dat automatisch", dan wordt je een datasetgenerator verkocht, en een judge die zijn eigen werk nakijkt vertelt je dat alles in orde is.

**Over alerting.** "Laat me een alert zien op een afgeleide metric met een tijdvenster, en laat zien waar die in PagerDuty landt." Vraag of ze het in de demo doen. Niet beschrijven.

**Over wat niemand vrijwillig noemt.** "Wat is de ingest-latency tussen het sluiten van mijn span en het moment dat die queryable is?" Dertig seconden is prima. Vijf minuten verandert hoe je een live incident debugt. En: "Wat gebeurt er met mijn applicatie als jullie ingest-endpoint down of traag is?" Het juiste antwoord is een begrensde in-memory queue die spans weggooit en nooit het request-pad blokkeert. Ik heb een monitoring-SDK 800ms p99 zien toevoegen aan een chat-endpoint omdat de exporter synchroon was onder backpressure.

## Prijsmodellen die prima lijken in de sandbox en bijten bij 50x het tracevolume

Drie modellen voor LLM monitoring pricing domineren, en ze falen op verschillende manieren.

**Per trace of per span ingest.** De sandbox voelt gratis, want je genereert met de hand een paar honderd spans per dag. Dan ga je live, en je agent loop produceert 40 spans per conversatie in plaats van zes. Agentic verkeer is waar dit lelijk wordt: een retry storm of een tool-calling loop die bij acht iteraties had moeten stoppen levert duizenden spans op voor één ticket, en je betaalt om je eigen bug te observeren. Vraag expliciet wat er gebeurt als je over je tier gaat: harde stop, soft overage tegen een gepubliceerd tarief, of een gesprek met je account manager. Vraag daarna of sampling per route instelbaar is, want je wilt 100% van de error-traces, 100% van het verkeer van één genoemde klant, en misschien 5% van het happy path.

**Per seat.** Lijkt goedkoop bij drie engineers. De hele waarde van deze tools is dat een support lead of een product manager zelf een slecht antwoord kan openen in plaats van jou te vragen te grepen. Als read-only toegang een volledige seat kost, heb je een tool gekocht die alleen engineers gebruiken, en blijf jij het knelpunt.

**Token- of spend-gebaseerd.** Geprijsd als percentage van, of functie van, je modelkosten. Dit is het model dat je het hardst moet uitvragen, want je spend gaat bewegen. Stap je over naar een goedkoper model en beweegt je rekening voor het kijken ernaar niet mee, dan wordt de ratio snel vreemd. Reken je eigen getallen door tegen [wat een productie-LLM-feature in 2026 echt kost](/blog/cost-of-production-llm-2026) voordat je hiermee akkoord gaat.

Nog een regel die mensen vergeten: de self-hosted of enterprise tier is doorgaans waar SSO, audit logs, een verwerkersovereenkomst met redelijke voorwaarden en data residency zitten. Heb je die nodig voor compliance, dan koop je niet het plan dat je in de demo zag, en moet je in de eerste call om de echte quote vragen.

## Waar self-hosting in Nederland nog steeds wint, budget daargelaten

Voor een behoorlijk aantal Nederlandse en EU-teams wordt de build vs buy AI monitoring-vraag beslist door de data, niet door de prijs. Traces zijn de rijkst mogelijke payload: de volledige gebruikersprompt, opgehaalde documentchunks, tool-argumenten. Voor een zorgplatform, een kredietverstrekker, of wie dan ook die personeels- of patiëntdossiers verwerkt, betekent dat dat bijzondere persoonsgegevens en operationele details je perimeter verlaten naar een derde verwerker, vaak een met een Amerikaans moederbedrijf. De praktische versie van die analyse liep ik door in [de AVG-lezing over bedrijfsdata naar OpenAI sturen](/blog/company-data-openai-gdpr-netherlands), en de logica geldt sterker voor observability, want de trace store accumuleert alles wat je model ooit heeft gezien in plaats van één request per keer.

Hier is self-hosted AI observability echt redelijk geworden. Langfuse en Arize Phoenix zijn beide open source en draaien beide op je eigen infrastructuur; een OTel collector plus ClickHouse plus Grafana geeft je tracing en alerting met componenten die je platformteam al begrijpt. De kosten verschuiven van een licentie naar engineeringtijd plus storage, en bij tracevolume op schaal is storage niet triviaal: reken op retentietiers en een TTL in plaats van volledige payloads voor altijd bewaren. Draai je om dezelfde redenen al modellen binnen je eigen netwerk, dan horen de [on-prem hosting-economics](/blog/on-prem-llm-hosting-netherlands) en de observability-beslissing samen genomen te worden.

Redactie op veldniveau vóór export is de tussenweg, en die werkt beter dan mensen verwachten. Hash de user-ID, strip de documenttekst en houd chunk-ID's plus retrieval-scores, bewaar prompt templates en gooi de geïnterpoleerde waarden weg. Je verliest wat debug-detail. Je krijgt een verhaal dat je FG ondertekent.

## Kopen, bouwen of hybride: de keuze voor drie teamvormen

**Twee tot zes engineers, één AI-feature, geen platformteam.** Kopen. Een managed AI observability vendor met OTel-native ingest, en sampling configureren op dag één. Je hebt geen week over om ClickHouse te draaien, en de opportunitykosten van dit zelf bouwen zijn een feature die je niet hebt geshipt. Houd de instrumentatie vendor-neutraal zodat de beslissing omkeerbaar blijft.

**Vijftien tot vijftig engineers met een bestaande Grafana-, Prometheus- en OTel-stack.** Hybride, bijna altijd. Traces en metrics gaan naar het platform waar je al vanaf paget, want oncall over twee alertingsystemen splitsen is hoe incidenten gemist worden. Koop de eval- en prompt-versioninglaag, het deel dat je bestaande stack echt niet doet. De signalen die het waard zijn om in tooling te hangen die je al draait staan in [LLM-observability in productie](/blog/llm-observability-production-monitoring).

**Gereguleerd, EU data residency vereist, of on-prem modellen.** Self-hosten, en reken op twee tot drie weken engineering in plaats van twee dagen. Langfuse of Phoenix achter je eigen auth, retentietiers bewust ingesteld, en een redactielaag in de exporter. De licentie die je niet kocht betaalt ruwweg dat werk.

In alle drie de gevallen is de tool de makkelijke helft. De helft die bepaalt of het iets waard was, is het inregelen: welke 300 cases de eval-set vormen, wat de alert-thresholds zijn en wie ze paget, welke traces op volle fidelity worden gesampled, en hoe promptversies aan eval-runs hangen zodat een regressie een deploy blokkeert in plaats van door een klant te worden ontdekt.

Dat inregelen is het grootste deel van wat een [Production Hardening-traject](/services) doet, over drie tot zes weken: evals, monitoring, prompt versioning, latency- en kostencontroles, een gehardende deploy. Het werkt hetzelfde of je een platform hebt gekocht, zelf hebt gebouwd, of het verschil hebt gesplitst. Staat er een demo-call in je agenda en wil je de vragen hierboven eerst tegen je eigen architectuur aan houden, [neem dan contact op](/contact).
