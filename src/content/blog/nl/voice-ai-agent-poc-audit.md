---
title: "Voice AI Agent Audit: wat je telefoonpilot écht aankan"
description: "Een voice ai agent audit test concurrency, barge-in, kosten en compliance van je telefoonpilot voordat je het gespreksvolume opschaalt."
published: "2026-12-09"
tags: ["voice AI", "telefonie", "AVG", "schaalbaarheid", "AI Act"]
ogImage: "/images/blog/voice-ai-agent-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Kan iemand in je team zonder gokken vertellen wat er gebeurt op gesprek nummer twaalf terwijl de eerste elf nog lopen? Dat is de eerste vraag die een voice ai agent audit moet beslechten, en precies de vraag die een pilot vrijwel nooit zelf beantwoordt, omdat pilots worden gedraaid door mensen die één gesprek per keer opzetten en luisteren hoe goed de agent klinkt.

Een telefoonpilot die dertig echte gesprekken per week afhandelt is serieus bewijsmateriaal. Het bewijst dat de prompt werkt, dat de stem te verdragen is, dat het happy path afrondt. Het bewijst vrijwel niets over driehonderd gesprekken per week, of over twintig gelijktijdige gesprekken op een maandag nadat er een marketingmail uit is gegaan. Zelfde codebase, ander systeem.

Hieronder staat de checklist die ik afwerk op een live telefoonpilot voordat iemand budget vrijmaakt om het gespreksvolume op te schalen. Het grootste deel kun je zelf in een week doorlopen. Het doel is geen cijfer van tien. Het doel is het onderdeel benoemen dat als eerste tegen zijn plafond loopt, want dat onderdeel bepaalt je uitrolplan, en het is zelden het model.

## Wat een voice ai agent audit meet dat een demogesprek niet kan

Een demogesprek is één mediasessie, één mens, één netwerkpad, één tester die het script kent. Productie is een mediapipeline met minstens vijf hops: de carrier of SIP-trunk, je telefonieprovider, de mediaserver, speech-to-text, het model, text-to-speech, en dan het retourpad terug. Elke hop heeft een eigen concurrency-limiet, een eigen rate limit, een eigen failure mode en een eigen latency-verdeling. Antwoordkwaliteit is één factor daartussen, en in mijn ervaring is het niet de factor die telefoonpilots sloopt.

De audit meet dus de stack onder load en onder vijandige omstandigheden, in plaats van transcripten te beoordelen. Vier dingen krijgen als eerste meetpunten:

- de p95 tussen einde-spraak en eerste audio bij één gesprek, bij vijf, bij tien en op je doel-concurrency;
- welke provider in de keten als eerste een 429 teruggeeft of een sessie weigert, en wat de beller op dat moment hoort;
- wat er speelt tijdens een langzame tool call: stilte, een vulzin, of een agent die dwars door de beller heen praat;
- waar de pipeline audio weggooit in plaats van degradeert, want weggegooide audio is onzichtbaar in de meeste dashboards.

De fouten die terugkeren zodra deze systemen echt verkeer dragen, schreef ik op in [5 voice AI-fouten die echte gesprekken laten crashen](/blog/voice-ai-production-hardening). De taak van de audit is smaller dan die post: vaststellen welke daarvan jouw pilot al heeft, met cijfers erbij, en ze op volgorde zetten. Hoe zo'n week er dag voor dag uitziet staat in [de POC-auditweek](/blog/poc-audit-week-day-by-day).

## Check 1: het concurrency-plafond, en welk onderdeel het eerst raakt

Schrijf op hoeveel gelijktijdige gesprekken je pilot overleeft. Als niemand dat getal weet, is dat al een bevinding. Meet het daarna, in plaats van het van het architectuurplaatje te lezen, want de echte limiet zit in de laag die het meest achteloos is ingericht.

![Voice AI Agent Audit: wat je telefoonpilot écht aankan](/images/blog/voice-ai-agent-poc-audit/1.jpg)

De gebruikelijke verdachten, ruwweg in de volgorde waarin ik ze vind:

- **SIP-trunk channels.** Carriers verkopen gelijktijdige kanalen. Trial-accounts zitten vaak op een plafond in de lage dubbele cijfers, en gesprekken boven dat plafond degraderen niet, ze komen niet tot stand. De beller krijgt een bezettoon en verschijnt in geen enkel dashboard dat je hebt gebouwd.
- **Sessielimieten op realtime API's.** Speech-to-speech-endpoints hebben per organisatie een concurrency-cap die ver onder de requests-per-minuut ligt waar mensen naar kijken. Halverwege een ramp ziet dat uit als willekeurige verbindingsfouten, en dat is ook de vorm van het capaciteitsprobleem dat ik beschrijf in [LLM rate limits in productie](/blog/llm-api-rate-limits-production).
- **CPU van de mediaserver.** Een zelf gehoste WebRTC- of SIP-bridge doet echt werk met mixen en resamplen van audio. De latency stijgt op alle lopende gesprekken tegelijk, dus intern leest het symptoom als "het model is langzamer geworden".
- **Je eigen tool-backends.** Twintig gelijktijdige gesprekken die een beschikbaarheidsendpoint pollen leveren load op die de CRM-sandbox nooit heeft gezien.

Draai de ramp met opgenomen audio die je in echte gesprekken speelt, van één tot voorbij je doelvolume. Je hebt de latency-verdeling per gesprek per hop nodig, geen gemiddelde. Gemiddelden verbergen de gesprekken waarin iemand drie seconden wachtte voordat de agent begon te praten, en drie seconden stilte op een telefoonlijn is precies waar bellers "hallo, hallo" gaan zeggen, de voice activity detector daarop afgaat, en de turn-taking de rest van het gesprek uit elkaar valt. De methode is dezelfde als bij een [latency-audit in productie](/blog/llm-latency-audit-production): instrumenteer elke hop, en kijk dan welke hop meebeweegt als de load beweegt.

## Check 2: barge-in, waar demo's stilletjes spieken

Barge-in is wat een telefoonagent onderscheidt van een voice-enabled IVR, en de meeste pilots hebben het half gebouwd zonder dat iemand dat weet. Test het bewust, want testers zijn hoffelijk en echte bellers niet. Vier gevallen, elk via een echte telefoon over een echte mobiele verbinding, met het verwachte gedrag opgeschreven voordat je belt.

1. **Onderbreken midden in een zin met een correctie.** "Nee, donderdag, niet dinsdag." De agent moet binnen een paar honderd milliseconden stoppen met audio en zijn eigen berichtgeschiedenis afkappen op het punt waar de beller hem niet meer hoorde. De veelvoorkomende bug: de audio stopt, maar het volledige bedoelde antwoord landt alsnog in de conversatiegeschiedenis, waardoor het model gelooft dat het dingen heeft gezegd die niemand heeft gehoord en vanaf daar verder redeneert.
2. **Achtergrondspraak.** Een tv, een collega, een kantoortuin. Als de agent zichzelf afkapt omdat de detector afgaat op geluid dat niet van de beller kwam, voelt de agent kapot terwijl elk transcript er schoon uitziet.
3. **De beller die midden in een gedachte pauzeert.** "Mijn klantnummer is, wacht even, 4471." Endpointing die is afgestemd op vlotte demo's springt in dat gat en stelt een vraag die de beller al aan het beantwoorden is.
4. **Een paar seconden waarin beide kanten praten.** Het systeem convergeert, of het loopt vast met twee kanten die op elkaar wachten. Het is nuttig om te weten welke van de twee, voordat een beller het voor je uitzoekt.

De fixes zijn hier configuratie- en state machine-werk, geen modelwerk: endpointing-drempels, vulwoorden los behandelen van echte spraak, geschiedenis afkappen op het werkelijke interruptiepunt, en één expliciete regel voor wat er speelt tijdens tool-latency. Goedkoop zodra je het weet, duur om via klachten te ontdekken.

## Check 3: de gesprekminutenrekening die niemand heeft gemodelleerd

Voice factureert per minuut, en per minuut telt op een manier waarop per request dat niet doet. Bouw het model met vier regels voordat je opschaalt: telefonie per minuut, speech-to-text per minuut, text-to-speech per karakter of per seconde gegenereerde audio, en modeltokens per turn maal het aantal turns per gesprek. Voeg dan de regel toe die niemand meeneemt: de audio die je agent synthetiseert en die de beller onderbreekt voordat hij hem hoort. Voor die spraak betaal je hoe dan ook.

Drie cijfers bepalen of opschalen hout snijdt:

- **Gemiddelde gespreksduur, met de staart.** Pilots hebben korte gesprekken omdat testers efficiënt zijn. Trek de echte verdeling uit je pilot, inclusief de uitschieters van twaalf minuten. Twintig procent langere gesprekken is twintig procent duurder op drie van je vier kostenregels.
- **Containment rate.** Het aandeel gesprekken dat de agent zonder mens afrondt. Dit is het enige cijfer dat in geld omzet, en pilots rapporteren het optimistisch door "de agent nam op" als succes te tellen in plaats van "de taak is afgerond".
- **Kosten per afgerond gesprek.** Een stack die per minuut goedkoper is maar twee keer zo lang praat, is niet goedkoper. Hetzelfde argument maakte ik over facturatie op requestniveau in [LLM-kosten per klant](/blog/llm-cost-attribution-per-customer), en voice is daar de scherpere versie van.

Concrete cijfers voor latency en kosten per minuut van specifieke stacks staan in de [vergelijking van LiveKit, OpenAI Realtime, AssemblyAI en Cartesia](/blog/voice-ai-b2b-livekit-openai-realtime-benchmarks). Wat een audit van je telefoonpilot daarbovenop legt zijn jouw cijfers tegen jouw eigen gespreksverdeling, en dat is de versie waar een finance lead echt mee in discussie gaat.

## Check 4: de overdracht die demo's nooit laten zien

Elke voice-pilot die ik heb geaudit had een pad naar een mens in de prompt staan. Misschien een derde had er een die buiten kantoortijden werkte, en nog minder namen context mee over de overdracht heen. Vijf dingen om deze week op je pilot te proberen:

- Draag over terwijl de agent midden in een zin zit en luister wat de beller krijgt: een nette overdracht, of een afgebroken lijn en een wachttoon die nooit ergens uitkomt.
- Draag over als de wachtrij vol zit en niemand opneemt. Een gesprek dat wegvalt tijdens escalatie is de slechtste uitkomst die het systeem kan produceren, en er zit vrijwel nooit monitoring op.
- Controleer wat de medewerker ontvangt. Als de agent een klantnummer heeft opgehaald en de reden van het gesprek heeft vastgelegd, en de medewerker opent alsnog met "mag ik uw klantnummer", dan heeft de beller vier minuten voor niets gepraat.
- Leg vast wie tot escalatie besluit. Een model dat op gevoel escaleert is geen beleid. Expliciete triggers (twee mislukte tool calls, herhaald misverstand, gedetecteerde irritatie, intentie buiten scope) zijn testbaar, en testbare triggers kunnen in een evalset.
- Loop het pad buiten openingstijden van begin tot eind door. Pilots draaien overdag, en het eerste weekend met echt volume is een slecht moment om te ontdekken dat het terugvalnummer nergens op uitkomt.

## Check 5: opnames, consent en het gat tussen pilot en beleid

Hier worden twee losse verplichtingen op één hoop gegooid. Onder de AVG heb je een grondslag nodig om gespreksaudio en transcripten op te nemen en te bewaren, moet je bellers informeren, en heb je een bewaartermijn nodig die iemand ook echt handhaaft, inclusief de audio bij je telefonieprovider en in de logs van je speech-to-text-leverancier. Daarnaast betekent de transparantieplicht uit de EU AI Act dat bellers te horen moeten krijgen dat ze met een AI-systeem te maken hebben, en een menselijk klinkende stem met een collega-achtige naam volstaat daar niet voor.

De gaten die ik blijf vinden in pilots: opnames die onbeperkt bewaard worden omdat retentie nooit is ingesteld, transcripten in een leveranciersdashboard waarvoor geen verwerkersovereenkomst bestaat, audio die naar een inference-endpoint in de VS gaat terwijl de privacyverklaring EU-verwerking belooft, en geen verwijderpad voor de beller die erom vraagt. De [AVG-lezing over bedrijfsdata naar OpenAI sturen](/blog/company-data-openai-gdpr-netherlands) gaat dieper in op dat doorgiftevraagstuk. Dicht dit voordat het volume groeit, want de herstelkosten schalen mee met het aantal opnames dat je al onder je hoede hebt.

## Wat er op papier moet staan voordat het volume omhoog gaat

Draai de vijf checks en je komt eruit met een opschaalchecklist die specifiek is voor jouw stack: een gemeten concurrency-plafond met het beperkende onderdeel erbij genoemd, latency per hop onder load, een barge-in-testrapport, kosten per afgerond gesprek op je doelvolume, en de escalatie- en compliancegaten op prioriteit. Met dat in handen wordt de uitrol een reeks stappen met gates in plaats van één schakelaar en een hoopvolle maandag, de aanpak waar ik voor pleit in [een uitrolplan voor je AI-feature](/blog/ai-feature-rollout-plan).

Die week meten is precies wat een [POC Audit](/services) is: één week op je werkende pilot, een geschreven rapport, een geprioriteerde punchlist en een 90-dagenplan om naar productievolume te komen. Handelt je voice-agent al echte gesprekken af en is de volgende beslissing hoe ver je de kraan opendraait, [neem dan contact op](/contact) en dan vinden we het plafond voordat je bellers dat doen.
