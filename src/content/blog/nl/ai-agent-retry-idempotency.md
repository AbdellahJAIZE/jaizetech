---
title: "AI-agent idempotentie: waarom je agent twee keer betaalt"
description: "AI-agent idempotentie voorkomt dubbele writes bij retries. Vijf checks voor idempotency keys, verificatie, retry-budgetten en escalatie."
published: "2026-12-19"
tags: ["AI-agents", "idempotentie", "production hardening", "betalingen", "retry-logica"]
ogImage: "/images/blog/ai-agent-retry-idempotency/cover.jpg"
primaryService: "hardening"
---
Een betaling die twee keer afgaat is bijna nooit een modelfout. De agent koos de juiste tool, vulde de juiste argumenten in, en de call slaagde. Daarna besloot een laag erboven dat het misgegaan was, en stuurde hem opnieuw. AI-agent idempotentie is de eigenschap die die tweede verzending onschadelijk maakt, en in de meeste agent-stacks die ik bekijk zit die nergens, behalve daar waar een leverancier-API hem toevallig gratis meelevert.

Dit is een andere storing dan de twee die alle aandacht krijgen. Het is niet de agent die de verkeerde tool aanroept of een argument verzint, waar ik over schreef in [de tool calling fouten die niemand dashboardt](/blog/llm-tool-calling-failures-production). Het is ook niet de agent die in een lus belandt en 340 calls op één ticket verbrandt, waarvoor je [loop guardrails](/blog/ai-agent-loop-guardrails-production) nodig hebt. Het is één correcte beslissing, meer dan één keer uitgevoerd, omdat de laag tussen de beslissing en het neveneffect "dit liep in een timeout" niet kon onderscheiden van "dit is nooit gebeurd".

Hieronder staat de checklist die ik doorloop als een team op het punt staat een agent schrijfrechten te geven op iets dat geld of reputatie kost. Vijf checks, plus de vragen die ik stel voor ik akkoord geef.

## Waar AI-agent idempotentie echt breekt: in de retry, niet in het model

Trace één tool call van begin tot eind en tel de plekken waar een retry kan ontstaan. De HTTP-client heeft een retry policy. De SDK van de leverancier heeft er zelf ook een, meestal op connectiefouten en 429's. Het agent-framework wikkelt de tool in een try-block en voert de error terug aan het model, dat vrolijk opnieuw probeert. De hele run hangt aan een queue met at-least-once delivery, dus als de worker omvalt komt het bericht terug. In zo'n stack denken vier onafhankelijke lagen dat zij de retries bezitten, en geen van vieren weet of de write geland is.

Het dubbelzinnige geval is het geval dat telt. Een 400 is veilig: er is niets gebeurd. Een 429 is meestal veilig: de provider weigerde voor verwerking. Een read timeout, een connection reset, een pod die midden in een request wordt geëvicteerd, een 502 van een proxy die voor de echte API staat: die zeggen je helemaal niets. Het request kan volledig verwerkt zijn, met de response verloren op de weg terug. Elke dubbele afschrijving die ik heb teruggetraceerd begon in die categorie, en elke stack die er een produceerde behandelde het dubbelzinnige geval standaard als een mislukking.

Het model is hier niet de variabele. Overstappen op een beter model verandert niets aan een duplicate tool call, want het model had het de eerste keer al goed. Dat is ook precies waarom "zet in de system prompt dat hij niet twee keer mag boeken" geen oplossing is. De tweede poging komt meestal niet eens van het model.

## 1. Genereer de sleutel zelf, vóór de call, vanuit de intentie

De sleutel moet bestaan voor de eerste poging en elke volgende poging overleven. De bug die ik het vaakst vind is een UUID die binnen de tool-functie wordt gegenereerd, waardoor poging twee een verse sleutel krijgt en de provider het als een gloednieuw request behandelt. Technisch is er een idempotency key. Functioneel is er geen.

![AI-agent idempotentie: waarom je agent twee keer betaalt](/images/blog/ai-agent-retry-idempotency/1.jpg)

Maak de sleutel op het moment dat de agent de actie besluit, sla hem op bij die stap van de run, en geef dezelfde waarde mee aan elke poging, inclusief de pogingen die na een procesherstart gebeuren. Leid hem niet af door de argumenten van het model te hashen. Agent-output varieert tussen pogingen op manieren die cosmetisch lijken en een hash veranderen: een punt achter een notitieveld, "19 dec" in plaats van "2026-12-19", een opnieuw geplande stap die hetzelfde bedoelt. Gebruik een stabiele identifier die jij beheert, iets als `{run_id}:{step_index}:{tool_name}`.

Controleer daarna wat elk systeem stroomafwaarts er werkelijk mee doet:

- **Betalingen.** Stripe accepteert een `Idempotency-Key` header en speelt de originele response 24 uur lang terug. Dat venster is belangrijk: een retry uit een vastgelopen queue-bericht de volgende ochtend is een nieuwe afschrijving. Check of je PSP überhaupt zo'n mechanisme heeft voor je ervan uitgaat.
- **Agenda's.** Bij `events.insert` van Google Calendar mag je het event-ID zelf aanleveren. Doe dat, en een tweede insert geeft een conflict terug in plaats van een tweede afspraak. Teams laten de API vrijwel altijd het ID genereren, en precies dat maakt dubbele boekingen mogelijk. De [race conditions die een boekingspilot verbergt](/blog/ai-booking-pilot-poc-audit) beginnen hier.
- **E-mail en messaging.** De meeste transactionele providers hebben niets. Je dwingt uniciteit aan jouw kant af, vóór de verzending, in je eigen opslag.
- **CRM en interne API's.** Meestal een `external_id` of iets vergelijkbaars, met een unique constraint als je eraan gedacht hebt. Vaak niet, en dan landt de tweede write als een tweede record.

Waar de provider niets biedt, heeft de sleutel nog steeds waarde: hij wordt het handvat waarmee je de volgende vraag beantwoordt.

## 2. "Is het gelukt" moet beantwoordbaar zijn nadat je proces is omgevallen

Een timeout geeft je code tenminste nog de kans om te reageren. Een crash niet. Als de worker wordt gekilled nadat de API 200 teruggaf maar voordat je het resultaat hebt weggeschreven, zegt jouw database dat er niets gebeurd is en de buitenwereld dat het wel gebeurd is.

De verificatiestap mag dus niet je eigen lokale record lezen. Hij moet het systeem bevragen dat het neveneffect bezit, met iets dat jij voor de call hebt gekozen. Met een zelfgezet calendar-event-ID haal je het event op. Bij een betaling zoek je op je sleutel of op een referentie die je in de metadata hebt gestempeld. Bij een CRM zoek je op `external_id`. Als je de write niet kunt opzoeken op een identifier die jij hebt gemunt, kun je hem niet verifiëren, en hoor je hem niet opnieuw te proberen.

Dat is de praktische test die ik op elke schrijvende tool loslaat: kan ik, voordat ik hem aanroep, precies beschrijven hoe ik vanaf een koude start zou achterhalen of dit al gebeurd is? Als het antwoord neerkomt op fuzzy matchen op een ontvanger en een timestamp, is de tool niet klaar voor een autonome retry.

## 3. Geef retries een deadline en een budget, geen while-loop

Begrens drie dingen expliciet. Pogingen per stap (drie is ruim voldoende voor de meeste tool calls). Een wall-clock deadline voor de hele stap, want dat is wat de gebruiker aan de andere kant daadwerkelijk beschermt. En backoff met jitter, omdat gesynchroniseerde retries van een stuk of twaalf gelijktijdige agent-runs de manier zijn waarop je een hikje bij de provider omzet in een rate limit-muur.

Doe daarna de saaie audit waar niemand zin in heeft: zoek elke retry-laag in het pad en zet alles uit op één na. Vermenigvuldiging is waar mensen op stuklopen. Drie SDK-retries binnen drie framework-retries binnen een queue die twee keer herbezorgt zijn achttien pogingen op een neveneffect, en dat getal heeft niemand ergens opgeschreven.

Behandel de dubbelzinnige klasse anders dan de rest. Bij een 429 of een duidelijke 503: opnieuw proberen. Bij een timeout of een reset tegen een write-endpoint: eerst verifiëren, dan beslissen. Als verifiëren niet kan, niet opnieuw proberen, en door naar check vijf. Voor lange runs met veel stappen, waar deze boekhouding zwaar wordt, is een durable execution engine zoals Temporal een redelijk antwoord, omdat je deterministische replay en een echte activity history krijgt in plaats van zelfgebreide state. Het is wel een serieuze architectuurkeuze, en heel veel agents hebben niets meer nodig dan een begrensd retry-beleid en het grootboek hieronder.

## 4. Leg de poging vast vóór hij gebeurt, niet de uitkomst erna

Agentic side effects achteraf loggen helpt niet bij dit probleem, want de storing is nu juist dat je nooit aan die logregel bent toegekomen. Je hebt een write-ahead record nodig.

Eén tabel, geschreven voor de call, bijgewerkt erna:
agent_writes
  key            text primary key   -- run_id:step:tool
  tool           text
  args_digest    text
  state          text   -- intended | in_flight | confirmed | failed | unknown
  provider_ref   text   -- charge id, event id, message id
  attempts       int
  first_seen_at  timestamptz
  settled_at     timestamptz

De state die zijn bestaan rechtvaardigt is `unknown`. De meeste teams modelleren succes en mislukking en schuiven dubbelzinnigheid stilletjes onder mislukking, en precies die aanname produceert het duplicaat. Een `unknown`-rij is de bewering dat er mogelijk iets bestaat in een systeem van een derde partij dat jij niet hebt bevestigd, en hij hoort opgepakt te worden door een reconciler die op een schema draait, de write opzoekt op `provider_ref` of sleutel, en hem afhandelt.

Dezelfde tabel beantwoordt de vraag die je de ochtend na een incident krijgt: wat heeft de agent tussen 02:10 en 02:40 precies gedaan. Als je dit toch bouwt, bouw het dan zo dat het meteen voldoet aan [de eisen aan een audit trail](/blog/ai-audit-trail-production-logging), in plaats van twee keer.

## 5. Stop met opnieuw proberen en vraag een mens

Sommige pogingen horen in een wachtrij te eindigen in plaats van in nog een request. Mijn standaardregels: twee dubbelzinnige uitkomsten op dezelfde sleutel, stoppen. Elke write boven een geldbedrag dat de business vaststelt, stoppen na de eerste dubbelzinnige uitkomst. Verificatie-endpoint zelf onbereikbaar, stoppen. Een onomkeerbaar of extern zichtbaar effect (geld dat beweegt, een e-mail naar een klant, een juridische kennisgeving): sterk neigen naar stoppen.

Escalatie moet een echt pad zijn, geen Slack-bericht in een kanaal zonder eigenaar. Het heeft de sleutel nodig, de intentie in gewone taal, wat er geprobeerd is, wat verificatie teruggaf, en een manier om in één klik te bevestigen of te annuleren. De agent beslist niet zelf of hij escaleert, en die beslissing hoort niet in de prompt; de executielaag dwingt hem af, om dezelfde reden waarom [chatbot-overdrachten](/blog/ai-chatbot-escalation-human-handoff) falen als je het model zijn eigen competentie laat beoordelen.

Het helpt ook om naast de technische check een botte check op bedrijfsniveau te zetten. Zelfde klant, zelfde bedrag, zelfde betaalmethode, binnen tien minuten: tegenhouden en navragen, ook als elke sleutel klopte. Sleutels beschermen tegen retries van één logische actie. Ze doen niets tegen een agent die echt twee keer heeft besloten.

## De vragen die ik stel voor een agent aan billing, agenda's of een CRM komt

- Welke tools in de toolset van deze agent veroorzaken een onomkeerbaar extern effect? Noem ze bij naam. Als het antwoord "dat moet ik even nakijken" is, is dat de eerste bevinding.
- Per tool: is er een idempotency key, wie genereert hem, en overleeft hij een procesherstart?
- Hoe achterhalen we vanaf een koude start of een bepaalde write geland is?
- Hoeveel lagen in het pad gaan opnieuw proberen, en wat is het worst-case totaal?
- Wat kost het duurste duplicaat dat deze agent vandaag kan produceren, in geld en in reputatie?
- Wie wordt gebeld, en wat ziet diegene?

De eerste twee kunnen de meeste teams in een middag beantwoorden. Het gat valt meestal bij de derde, en daar zit het werk: het verificatiepad, het grootboek, de classificatie van retries, de escalatiewachtrij. Niets daarvan is exotisch, en niets daarvan ontstaat door het model te upgraden. Het is dezelfde soort klus als het hardenen van de schrijfpaden in [een AI-salesagent](/blog/ai-sales-agent-poc-audit), waar "het werkt in de demo" en "het is veilig om opnieuw te proberen" twee heel verschillende beweringen blijken.

Werkt jouw agent al en is het eerlijke antwoord op "is elke write veilig om twee keer te draaien" nee, dan is dat een Production Hardening-traject: drie tot zes weken om idempotency keys, een write-grootboek, retry-budgetten en een escalatiepad om de tools te zetten die geld of klanten raken, met evals en monitoring om het zo te houden. Hoe we dat scopen zie je op de [services-pagina](/services), of beschrijf je huidige setup via [contact](/contact) en ik vertel je welke van de vijf checks hierboven bij jou ontbreekt.
