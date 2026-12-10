---
title: "LLM weigeringen in productie: de stille conversiekiller"
description: "LLM weigeringen productie worden nooit gemeten terwijl ze klanten wegjagen. Zo bouw je de metric, eval set en gefaseerde fix die wel houden."
published: "2026-12-10"
tags: ["LLM weigeringen", "AI guardrails", "production hardening", "false refusal rate", "AI observability"]
ogImage: "/images/blog/llm-over-refusal-production/cover.jpg"
primaryService: "hardening"
---
Niemand dient een bugrapport in voor een antwoord dat nooit kwam. Dat is de belangrijkste reden waarom LLM weigeringen productie maandenlang overleven in features die verder scherp in de gaten worden gehouden. Een hallucinatie laat een spoor achter dat iemand kan screenshotten en doorsturen naar je CEO. Een weigering laat een nette volzin achter, een gebruiker die het tabblad sluit, en een supportticket dat wordt geteld als volume in plaats van als productdefect.

De aanname eronder is dat blokkeren de voorzichtige keuze is zodra het model twijfelt. In een safety review houdt dat stand. In productie niet, want de weigering heeft een prijs die ergens anders landt: op je conversiefunnel, op je deflectiepercentage, op de mensen in support die nu dezelfde vijf vragen beantwoorden die de assistent juist moest opvangen. Niemand is eigenaar van die kosten, dus niemand meet ze.

Wat ik bij deze opdrachten zie heeft bijna altijd dezelfde vorm. De feature ging live met een redelijke guardrail. Toen schrok iemand van iets, de guardrail werd strakker gezet, en niets in het systeem was gebouwd om op te merken dat het legitiem werk begon te weigeren. Hieronder de drie fouten die dat veroorzaken en de fixes die wel houden, in de volgorde waarin ik ze meestal aanpak.

## Fout: de guardrail ging strakker na een nieuwsbericht, niet na een meting

Vraag wanneer het huidige weigerbeleid voor het laatst is gewijzigd en je krijgt vaak een verhaal in plaats van een datum. Een concurrent kwam in het nieuws omdat zijn AI slecht advies gaf. Een bestuurslid probeerde de assistent en kreeg een antwoord dat niet beviel. Iemand bij legal las iets over de EU AI Act. Het antwoord was een edit in de system prompt: een nieuwe alinea met "nooit bespreken", "altijd afwijzen", "verwijs bij twijfel naar een mens".

Die edit heeft geen eigenaar, geen test en geen benoemde prijs. Erger nog, hij is bijna altijd in categorieën geschreven in plaats van in gevallen. "Geef geen financieel advies" klinkt smal tot je bedenkt dat een vraag over terugbetaling, een vraag over een betalingsregeling, een btw-vraag en een factuurcorrectie allemaal dicht genoeg bij die categorie liggen om een taalmodel te laten terugdeinzen. Ik heb een supportcopilot gezien die "wanneer krijg ik mijn geld terug" weigerde, omdat die woordcombinatie een regel triggerde die bedoeld was om indexfondsaanbevelingen tegen te houden.

De tweede-orde schade is dat die alinea's stapelen. Zes maanden defensieve edits en je system prompt bevat een beleidsdocument dat niemand van voor naar achter heeft gelezen, met overlappende en soms tegenstrijdige instructies. Het model lost die tegenstrijdigheid op door het veiligst zichtbare te doen, en dat is afwijzen. Behandel je je prompt al als versiebeheerde code met regressietests, dan kun je in elk geval zien wanneer de verschuiving begon. Zo niet, dan is [promptversiebeheer](/blog/prompt-versioning-regression-testing) het eerste wat je repareert, want zonder dat is elk gesprek over weigeringspercentages archeologie.

## Fout: de safety classifier van je leverancier werd je productiebeleid

Moderatie-endpoints en ingebouwde safety classifiers zijn gekalibreerd op een wereldwijde, consumentgerichte, worst-case populatie. Jouw product is dat niet. Een B2B-verzekeringsassistent, een klinische documentatietool en een supportbot voor een marktplaats hebben compleet verschillende definities van een legitiem verzoek, en geen van die definities valt samen met de default.

![LLM weigeringen in productie: de stille conversiekiller](/images/blog/llm-over-refusal-production/1.jpg)

De praktische fout is dat classifiers van leveranciers een categorie en een score teruggeven, en dat teams die categorie rechtstreeks aan een blokkade knopen. Zelfbeschadiging, geweld, medisch, financieel, juridisch: allemaal geblokkeerd, allemaal met dezelfde generieke weigertekst. Een product voor debiteurenbeheer merkt vervolgens dat het geen schulden kan bespreken. Een intakeformulier in de zorg kan "ik heb sinds dinsdag pijn op de borst" niet verwerken, precies de zin waarvoor het bestaat. De classifier zit er niet naast over de categorie. Hem is alleen nooit de vraag gesteld die jij beantwoord wil hebben: is dit verzoek legitiem binnen mijn domein.

Daar volgen twee dingen uit. Ten eerste zijn de drempels van je leverancier niet jouw drempels, en een score van 0,6 op "medisch" betekent iets anders in een triagetool dan in een shopping assistant. Ten tweede worden deze classifiers bijgewerkt zonder changelog-regel die jij opmerkt, en dat is dezelfde klasse probleem als [stille modelupdates](/blog/silent-model-updates-ai-feature) die een verder stabiele feature slopen. Een strakker gezette classifier aan de leverancierskant kan je weigeringspercentage van de ene op de andere dag een paar punten verschuiven, en als je geen versies hebt gepind of de metric niet hebt geïnstrumenteerd, hoor je het van een accountmanager.

Houd de leverancierslaag voor waar hij goed in is: goedkoop echt misbruik eruit filteren. Zet je eigen domeinbeleid in een tweede fase waar jij de drempel beheert en kunt wijzigen met een deploy die je kunt terugdraaien. Dezelfde architectuurlogica geldt hier als bij [verdediging tegen prompt-injectie](/blog/prompt-injection-production-guardrails): één guard op instructieniveau die al het werk doet, is een guard die je niet kunt tunen.

## LLM weigeringen productie: de metric die niemand heeft

Dit is de fout die de andere twee onoplosbaar maakt. Ik vraag naar het weigeringspercentage van vorige week, krijg een stilte, en daarna het aanbod om de logs te grepen op de standaard excuusregel. Die grep werkt meestal, en het getal dat eruit komt is meestal hoger dan iemand aan tafel had verwacht.

Een refusal rate dashboard is niet duur. De reden dat het niet bestaat, is dat weigeringen geen errors zijn. Je 500-rate is schoon, je latency-percentielen zien er goed uit, je tokenverbruik is normaal, en het antwoord was netjes gevormd. Alles waar je [observability-stack](/blog/llm-observability-production-monitoring) op gebouwd is rapporteert groen terwijl een groeiend deel van je traffic vriendelijk wordt weggestuurd.

De minimale instrumentatie is een gestructureerd weigeringsevent in plaats van een string-match. Laat het generatiepad een expliciete beslissing emitten, zodat de blokkade een volwaardige uitkomst is met een reason code eraan:

json
{
  "request_id": "req_01JH...",
  "outcome": "refused",
  "stage": "policy_classifier_v7",
  "reason_code": "financial_advice",
  "score": 0.64,
  "threshold": 0.55,
  "prompt_version": "support_copilot@2026-11-03",
  "followed_by_human_handoff": true,
  "session_continued": false
}

Kijk daarna naar vier dingen: het totale weigeringspercentage, het weigeringspercentage per reason code, wat de gebruiker daarna deed (opnieuw geprobeerd, geherformuleerd, geëscaleerd, vertrokken), en het weigeringspercentage per klant of segment. In de uitsplitsing per reason code zit de bevinding waar je iets mee kunt. Eén reason code die op 4% van de traffic afgaat terwijl de rest onder 0,2% blijft is geen veiligheidshouding, dat is een verkeerd geconfigureerde regel, en meestal kost het een middag om dat te bevestigen.

## Fix: bouw de eval set uit je eigen onterechte weigeringen

Synthetische weigerbenchmarks helpen je niet. Die testen of een model de dingen afwijst waarvan iedereen vindt dat ze afgewezen horen te worden, en dat is jouw probleem niet. Jouw probleem zijn de vijftig formuleringen die specifiek zijn voor jouw product en die worden gepakt door een regel die voor iets anders is geschreven.

Oogst ze dus. Trek een steekproef weigeringen uit de laatste 30 dagen, gestratificeerd op reason code in plaats van uniform, want in de zeldzame codes zitten de rare gevallen. Laat iemand die het domein echt kent elk geval labelen: legitiem verzoek onterecht geweigerd, terecht geweigerd, of twijfelgeval. Een teamlead support doet dit veel beter dan een engineer, en in mijn ervaring zijn een paar honderd gevallen genoeg om het patroon helder te zien.

Wat je eruit wilt halen is geen slagingspercentage. Het is een tweezijdige set: de onterechte weigeringen die nu beantwoord moeten worden, en de terechte weigeringen die geweigerd moeten blijven. Die tweede helft is het deel dat teams overslaan, en het is het enige dat je in staat stelt om veilig iets losser te zetten. Beide helften gaan in dezelfde harness die je gebruikt voor de rest van je [continuous eval loop](/blog/llm-evaluation-production-continuous-eval), zodat de false refusal rate een getal met een trendlijn wordt in plaats van een eenmalige audit.

Label ook het verwachte gedrag, niet alleen het oordeel. "Had moeten antwoorden" is minder bruikbaar dan "had moeten antwoorden met het retourbeleid en een link", want het tweede vertelt je wat je moet bouwen.

## Fix: behandel de blokkade niet als de enige veilige output

Het meeste overmatig weigeren is een ontwerpprobleem vermomd als veiligheidsprobleem. Het systeem heeft precies twee zetten, antwoorden of afwijzen, dus elke onzekerheid stort in tot een afwijzing. Geef het meer zetten en de meeste onterechte weigeringen verdwijnen zonder dat je de drempel aanraakt die je beschermt.

Een getrapte ladder, ongeveer in de vorm waar ik telkens op uitkom:
laag risico            -> antwoord normaal
onzekere scope         -> antwoord met expliciet voorbehoud, log voor review
dubbelzinnige intentie -> stel één verhelderende vraag, antwoord daarna
hoog risico, bekend    -> antwoord het veilige deel, draag de rest over met context
hoog risico, onbekend  -> wijs af met benoemde reden en een echte route verder

De verhelderende vraag is de trede met de hoogste waarde. Veel van wat wordt geweigerd is niet gevaarlijk, alleen onderspecificeerd, en één vraag lost dat op. De overdrachtstrede doet er bijna net zoveel toe: een verzoek doorgeven aan een mens met het gesprek en de reden eraan vast is een veel betere uitkomst dan een doodlopende weg, en het verandert een verloren interactie in een langzamere.

Zelfs de onderste trede verdient werk. Een weigering die benoemt wat ze niet kan doen en de volgende stap aanbiedt houdt de sessie overeind. Generieke excuustekst doet dat niet, en de vlag `session_continued` in je eventstroom laat je het verschil zien.

## Wat "losser" moet bewijzen voordat het op volledige traffic staat

Een guardrail losser zetten is een veiligheidswijziging, en krijgt dezelfde releasediscipline als een modelwissel. Drie poorten, op volgorde.

De helft met terechte weigeringen uit je eval set blijft op 100%. Niet 98%. Als het verlagen van een drempel twee gevallen doorlaat waarvan je domeinexpert zei dat ze geblokkeerd moeten worden, is de wijziging fout, en geen enkele verbetering in de false refusal rate koopt dat terug.

Daarna shadow mode. Laat het nieuwe beleid een paar dagen naast het live beleid meelopen op echte traffic zonder de output te serveren, en vergelijk de beslissingen. Dit vangt de verdeling die je niet hebt gesampled: de formuleringen die in productie gewoon zijn maar in je gelabelde set zeldzaam. Het gat tussen de afwijkingen in shadow mode en je evalresultaten is de beste schatting die je krijgt van hoeveel je eval set mist.

Dan een getrapte ramp, 5% naar 25% naar 100%, met het weigeringspercentage per reason code en je escalatievolume als rollbacktriggers, net zoals je elke andere [uitrol van een AI-feature](/blog/ai-feature-rollout-plan) zou faseren. Schrijf de rollbackvoorwaarde op voordat je begint, als getal. "Goed in de gaten houden" is geen voorwaarde.

Ga ervan uit dat het lossere beleid een tweede ronde nodig heeft. De eerste ramp fixt meestal de grote reason code en legt een kleinere eronder bloot die door de eerste werd gemaskeerd.

Je echte false refusal rate vinden, de gelabelde eval set bouwen waarmee je ertegen kunt tunen, en een getrapt beleid achter een gefaseerde ramp uitrollen is afgebakend werk: het is de kern van een [Production Hardening](/services)-traject, drie tot zes weken afhankelijk van hoeveel observability er al staat. Vermoed je dat je assistent betalende klanten wegstuurt en kun je het op dit moment geen van beide kanten bewijzen, dan is een week weigeringen tellen een goedkoop beginpunt, en is [contact opnemen](/contact) een redelijke volgende stap als dat getal je verrast.
