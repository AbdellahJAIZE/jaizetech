---
title: "Hoeveel POC code hergebruik overleeft de volledige build écht?"
description: "Eerlijk POC code hergebruik ligt rond 10-15% van een full build, niet 70%. Wat overdraagt, wat herbouwd wordt en wat een leverancier aftrekt."
published: "2026-12-26"
tags: ["POC code hergebruik", "AI-feature bouwen", "full build", "productie-AI", "softwareontwikkeling"]
ogImage: "/images/blog/poc-to-full-build-code-reuse/cover.jpg"
primaryService: "ai-features"
---
yaml
---
title: "Hoeveel POC code hergebruik overleeft de volledige build?"
description: "Eerlijk POC code hergebruik ligt rond 10 tot 15% van een full build, niet 70%. Wat echt overdraagt, wat opnieuw wordt gebouwd en wat een leverancier aftrekt."
published: 2026-12-26
tags: ["POC code hergebruik", "AI-feature bouwen", "full build", "productie-AI"]
ogImage: /images/blog/poc-to-full-build-code-reuse/cover.jpg
primaryService: ai-features
slug: poc-to-full-build-code-reuse
---

"We hebben al 70% werkend" is de duurste zin die bij een full-build kickoff kan vallen. Hij wordt bijna altijd te goeder trouw uitgesproken, door een oprichter die zijn demo een echte vraag heeft zien beantwoorden met echte bedrijfsdata, en hij zit bijna altijd een factor vijf naast de waarheid. Eerlijk **POC code hergebruik** op een typisch AI-prototype komt ergens tussen de 10% en 15% van de volledige build uit, niet op 70%, en dat gat komt niet doordat de demo slecht geschreven was. Het komt doordat de demo en het product twee verschillende artefacten zijn die toevallig een prompt delen.

Ik erf regelmatig POC-repo's. Sommige zijn oprecht goed: getypeerd, leesbaar, verstandig gestructureerd, geschreven door een competente engineer met haast. Het hergebruikpercentage beweegt nauwelijks als de code goed is, en dat is precies het deel dat oprichters het moeilijkst accepteren.

Dus hier is de rekensom, uitgevoerd op een hypothetische maar volstrekt alledaagse casus, plus wat een leverancier daadwerkelijk van een offerte hoort af te trekken als er echte POC-code ligt.

## Die 70% komt van het demonstreren van de output, niet van het systeem

De POC wordt op één as beoordeeld: gebeurt het ding op het scherm. Een oprichter typt een vraag, het model antwoordt met de eigen documenten, en het antwoord deugt. Van buitenaf ziet dat eruit als de feature, af, min wat poetswerk.

Wat de demo bewijst is dat het probleem oplosbaar is met de huidige modellen en jouw data. Dat is echte informatie, en de twee weken die het kostte zijn goed besteed. Het is ook de goedkoopste vraag in het hele project. Hij zegt niets over of veertig gebruikers dit tegelijk kunnen doen, of gebruiker A de documenten van gebruiker B kan zien, wat er gebeurt als de retrieval niets teruggeeft, wie om 02:00 wordt gebeld, of wat het ding per maand kost bij echt volume.

Een POC beantwoordt "kan dit". Een build beantwoordt "kan dit onbemand draaien, voor betalende gebruikers, onder iemands naam". Dat zijn niet voor 70% dezelfde projecten. De framing die ik met klanten gebruik staat in [AI demo diagnose: audit, hardening of toch een volledige build](/blog/ai-demo-diagnostic-audit-harden-rebuild): de demo is bewijsmateriaal, geen fundering.

## Echt POC code hergebruik is de prompt, niet de pipeline

De artefacten die uit vrijwel elke POC die ik heb overgenomen meegaan zijn klein, en het is bijna allemaal kennis in plaats van code.

![Hoeveel POC code hergebruik overleeft de volledige build écht?](/images/blog/poc-to-full-build-code-reuse/1.jpg)

De prompt overleeft. Niet woordelijk, maar de structurele beslissingen erin: welke context het model nodig heeft, in welk formaat de output moet, welke instructies dragend waren en welke decoratie. Als iemand twee weken heeft besteed aan de ontdekking dat het model zich alleen gedraagt wanneer de sectiekop van het brondocument in het contextblok staat, dan is die ontdekking dagen bouwtijd waard en draagt ze volledig over.

De chunking- en retrievalstrategie overleeft deels. Chunkgrootte, overlap, wel of geen headers meenemen, of hybrid search het won van pure vectorsearch op jouw corpus: dat zijn empirische bevindingen over jouw data en die blijven staan. De code die ze implementeert wordt herschreven, want de POC-versie leest uit een lokale map en de productieversie leest uit een documentstore met permissies, soft deletes en een reindex-job.

De keuze van model en provider overleeft, met een kanttekening. Weten dat het middensegmentmodel goed genoeg is voor 80% van de queries en dat je voor de rest het topmodel nodig hebt, is een bevinding. Die splitsing hardcoden in een functie is geen implementatie, zoals ik beschreef in [LLM model routing productie](/blog/llm-model-routing-production).

De evaluatievoorbeelden overleven, áls ze bestaan. Daarover meer aan het eind, want dat is het ene artefact dat ik boven alles zou beschermen.

Kijk naar wat er op dat lijstje staat: beslissingen, parameters, bevindingen, voorbeelden. Misschien 200 tot 400 regels echte code in een build die naar tienduizenden regels loopt.

## Drie lagen die hoe dan ook opnieuw gebouwd worden

**Identiteit en datatoegang.** De POC heeft geen auth, of een gedeelde API-key met een serviceaccount dat alles mag lezen. Productie heeft identiteit per gebruiker nodig, isolatie per tenant, filtering op rij- of documentniveau die tijdens de retrieval wordt toegepast en niet erna, en een antwoord op wat er gebeurt als iemands rechten midden in een sessie veranderen. Dit is geen port van de datalaag uit de POC, het is een andere datalaag. De faalmodi staan goed genoeg beschreven in [multi-tenant AI data isolatie](/blog/multi-tenant-ai-feature-data-leaks), dus ik herhaal ze niet, maar de korte versie is dat filteren ná retrieval lekt en dat vrijwel elke POC filtert ná retrieval.

**Foutafhandeling.** De demo heeft een try/except om de modelaanroep, als het meezit. Productie heeft timeouts nodig, retries met backoff die onderscheid maken tussen een 429 en een 500, idempotentie zodat een herhaalde write niet twee keer afgaat, een fallback wanneer de provider degradeert in plaats van omvalt, afhandeling van gedeeltelijke failures wanneer retrieval slaagt en generatie faalt, en validatie van gestructureerde output met een reparatiepad. Elk daarvan is nieuwe code. Bij elkaar zijn ze vaak een derde van het backendwerk.

**De applicatieschil.** De UI van de POC is Streamlit, een Gradio-blokje, of één React-pagina met een fetch-call. Het product heeft streaming met annulering nodig, gesprekspersistentie, laad- en foutstates die geen spinner zijn, feedback-capture, een adminweergave en mobiel gedrag. De styling van de demopagina is wegwerpwerk. Het interactieontwerp eronder is nooit geschreven.

## Waarom de modelaanroep altijd al de goedkoopste regel in de offerte was

Kijk waar de uren heen gaan bij een opgeleverde AI-feature en de LLM-integratie zelf is een dun plakje. De SDK van de provider is twintig regels. Streaming is misschien een dag. De dure delen zijn de delen die in elk serieus softwareproduct zitten en niets met AI te maken hebben: toegangsbeheer, persistentie, achtergrondjobs, observability, deployment, CI, migraties.

Daarom beweegt een werkende POC de AI feature build cost zo weinig. De demo optimaliseerde het ene onderdeel dat al goedkoop was. [Een volledige AI-feature build heeft zeven lagen](/blog/full-ai-feature-build-scope-cost) en de meeste POC's raken er anderhalf van aan.

Dit verklaart ook een reactie die ik vaak zie: een oprichter die zich bekocht voelt door de offerte. Dat gevoel is logisch vanuit zijn eigen ervaring. Hij ging in twee weken met één engineer van niets naar een werkend antwoord, dus twaalf weken voor "hetzelfde plus een login" leest als opgeblazen uren. Het is niet opgeblazen. Het is de eerste keer dat iemand de andere zes lagen heeft geprijsd.

## Uitgewerkte casus: een leadkwalificatie-POC, herprijsd op zijn backend

Neem een hypothetisch B2B-SaaS-bedrijf met een assistent voor leadkwalificatie. De POC leest inkomende formulierinzendingen in, verrijkt ze tegen de historische CRM-export van het bedrijf, scoort elke lead tegen een ICP-definitie en schrijft een korte kwalificatiesamenvatting. Het werkt. De oprichter heeft het aan het salesteam laten zien en twee van hen willen het volgende maand live hebben.

De POC is ongeveer 900 regels Python verdeeld over vier bestanden, plus een Streamlit-pagina. Gebouwd in drie weken door een sterke generalist. Niets eraan is slordig.

Wat overdraagt naar een POC to production build van twaalf weken: de scoringsprompt en de bijbehorende rubric, de bevinding dat het model de bedrijfsgrootte-bucket en de branche van de lead in de context nodig heeft omdat het anders enterprise-fits te hoog scoort, de keuze voor een middensegmentmodel, de CSV-veldmapping uit de CRM-export, en ruwweg 40 handmatig gelabelde leads met scores waarover overeenstemming bestaat. Noem het twee weken bespaard op promptiteratie en rubric-ontwerp, plus een paar dagen integratie-onderzoek.

Wat herbouwd wordt: live CRM-integratie met OAuth en webhooks in plaats van een CSV-export, zichtbaarheidsregels per accountmanager, idempotente writes zodat een herhaalde webhook niet twee kwalificatierecords aanmaakt, een queue omdat formulierinzendingen in pieken binnenkomen, een audit trail voor waarom een lead scoorde zoals hij scoorde, monitoring en kostenattributie, de daadwerkelijke UI binnen de bestaande app, en een evalsuite die bij elke promptwijziging draait.

Tegen een scope van twaalf weken is de eerlijke aftrek ruwweg anderhalf tot twee weken. Dat ligt ergens rond de 12% tot 15%. Niet niets, en het verdient vermelding in de SOW. Bij lange na niet de 70% waar de oprichter mee begon. Dezelfde rekensom is de reden dat [een overgenomen AI-build vanaf nul herprijst en niet vanaf de helft](/blog/ai-feature-build-takeover-stalled-project).

## Wat een leverancier eerlijk aftrekt als er echte POC-code ligt

Als ik een full AI build scope offreer en jij overhandigt me een POC-repo, zijn dit de reducties die ik daadwerkelijk toepas:

- **Prompt- en rubric-ontwikkeling:** omlaag, vaak met de helft, mits de prompt is geïtereerd tegen echte input en niet tegen drie happy-path-voorbeelden.
- **Retrieval-tuning:** omlaag als chunking en zoekstrategie zijn gemeten en niet gegokt. Vraag de POC-bouwer of hij iets heeft vergeleken. Als het antwoord "het leek te werken" is, zit er geen besparing in.
- **Discovery:** een paar dagen omlaag, omdat de POC bewijst dat datatoegang mogelijk is en de lastige velden aan het licht brengt.
- **Modelselectie:** vrijwel naar nul als kosten en latency zijn gemeten bij realistische inputgroottes.

Wat ik niet verlaag: auth, data-isolatie, foutafhandeling, observability, deployment, UI. Die schalen mee met jouw product, niet met jouw demo. Een leverancier die die regels korting geeft omdat "je al code hebt", heeft de repo niet gelezen of is van plan om op demo-fundering verder te bouwen en dat af te noemen.

Wees wantrouwig bij een offerte die bij het zien van een POC meteen 40% zakt. Meestal betekent dat dat de oorspronkelijke raming was opgeblazen, of dat de leverancier je de demo opnieuw gaat opleveren met een inlogscherm erop. Het scopinggesprek dat de moeite waard is, staat beschreven in [zo scope je een AI-pilot die productie haalt](/blog/ai-pilot-to-production-scoping), en dat voer je vóór de SOW, niet erna.

## Het POC-artefact dat je vanaf dag één moet beschermen

Als je één ding meeneemt: houd een gelabelde voorbeeldenset bij. Dertig tot vijftig echte inputs met de output die jij correct vindt, opgeschreven terwijl je de demo bouwt, bijgewerkt elke keer dat je een geval vindt waar het model de fout in gaat.

Dat bestand is het artefact met de hoogste overdrachtswaarde dat een POC kan opleveren. Het wordt je evalsuite, je acceptatiecriteria, je regressiebewaking bij elke promptwijziging, en het ding dat discussies beslecht over de vraag of een modelwissel de kwaliteit beter of slechter maakte. Het onderhouden kost tijdens de POC vrijwel niets en achteraf reconstrueren is bijna onmogelijk, omdat niemand zich nog herinnert welke twaalf inputs de moeilijke waren. De meeste POC's hebben het niet. De POC's die het wel hebben, beginnen de build echt een paar weken voor, en dat heeft niets met hun code te maken.

Een afweging van rebuild vs reuse AI code wordt een stuk makkelijker als de demo werd opgeleverd met bewijs van wat "correct" betekent.

Een Full Build loopt zes tot twaalf weken en erft vrijwel altijd een POC-repo. Ik vertel je liever in week nul welke twee weken jouw demo daadwerkelijk heeft bespaard dan dat we in week acht ontdekken dat we allebei aannamen dat de ander auth had ingeprijsd. Op de [servicespagina](/services) staat de scope, en via [contact](/contact) laat je je repo lezen voordat je iets tekent.
