---
title: "AI-triage POC-audit: waarom 91% score levensgevaarlijk fout kan zijn"
description: "Een AI-triage POC-audit kijkt niet naar accuracy maar naar sensitiviteit per rode vlag. Zo voorkom je dat een groen pilotcijfer een gemiste noodsituatie verbergt."
published: "2026-12-26"
tags: ["AI-triage", "gezondheidszorg", "POC-audit", "AI Act", "MDR"]
ogImage: "/images/blog/clinical-ai-triage-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Een 54-jarige man typt om 22:40 in een symptoomchecker: al twee uur een drukkend gevoel op de borst, erger bij traplopen, licht kortademig, geen pijn in de arm. Hij noemt een stressvolle week. De assistent pikt "stress" op, stelt twee vervolgvragen over slaap, en antwoordt rustig en keurig geformuleerd: even uitrusten, cafeïne vermijden, morgenochtend de huisarts bellen als het aanhoudt. Dat transcript is verzonnen. De faalmodus niet, en het is het eerste waar ik naar zoek in een **AI-triage POC-audit**.

Het gesprek hierboven is coherent, empathisch en foutloos gespeld. Het is ook de slechtst denkbare output die dat systeem die avond had kunnen produceren. Een symptoomchecker die 400 interne testgesprekken verwerkte en "in 91% daarvan overeenkwam met de clinicus" kan precies deze misser bevatten en toch een groen getal afdrukken, want die 9% fout wordt gerapporteerd als één ongedifferentieerde bak in plaats van uitgesplitst naar wat er met de patiënt gebeurt als het systeem in díe richting fout zit.

Hieronder de casusanalyse: een hypothetische maar typische klinische pilot, wat de eigen metrics beweerden, en wat een week meten werkelijk had opgeleverd.

## De pilot die klaar leek: 400 gesprekken, 91% overeenkomst, nul rode vlaggen

Lees de opzet als een scopingdocument, niet als een verhaal. Een Nederlands healthtechbedrijf heeft een patiëntgerichte triage-assistent gebouwd voor een groep huisartsenposten. Het ding neemt vrije-tekstklachten aan, stelt vervolgvragen, en geeft een urgentie-advies dat ruwweg gemapt is op de NTS-urgentieklassen, plus een voorgestelde vervolgstap: zelfzorg, de huisartsenpost bellen, of 112 bellen. De pilot liep zes weken met interne testers en een panel vrijwillige clinici die vignetten schreven. Hoofdresultaat: 91% overeenkomst met de referentieclinicus op urgentieklasse, 4,6/5 op ervaren behulpzaamheid, mediane responstijd 3,2 seconden.

Er liggen nu drie beslissingen op tafel voor januari: openstellen voor een echt patiëntencohort achter een disclaimer, een Series A ophalen mede op basis van dat pilotgetal, of eerst een maand harden. De founder wil weten welke van de drie verdedigbaar is.

Die 91% is geen leugen. Het is een aggregaat over een testset waarvan niemand de samenstelling bewust heeft gekozen. Vignettenpanels schrijven wat ze snel kunnen bedenken, en dat betekent veel voorkomende presentaties en heel weinig zeldzame, tijdkritische. Als de set 280 laag-urgente casussen bevat en 11 echt spoedeisende, dan meet het aggregaat hoe goed het systeem keelpijn afhandelt. De spoedgevallen zijn daarbinnen een afrondingsfout.

## Wat een klinische AI-triage POC-audit meet en een pilotscore nooit laat zien

De auditvraag is niet "hoe vaak zit het goed". De vraag is "hoe zijn de fouten verdeeld over ernst, en wat gebeurt er stroomafwaarts van elke foutklasse". Dat zijn twee verschillende metingen, en de tweede is helemaal geen modelvraag.

![AI-triage POC-audit: waarom 91% score levensgevaarlijk fout kan zijn](/images/blog/clinical-ai-triage-poc-audit/1.jpg)

Concreet levert een week meten op deze pilot vijf dingen op die het pilotrapport niet bevat. Eén: een naar ernst gestratificeerde testset, met rode-vlagpresentaties apart per categorie (cardiaal, CVA, sepsis, EUG, meningitis bij kinderen, suïcidale ideatie) en genoeg casussen per categorie om er statistisch iets over te zeggen. Twee: sensitiviteit per categorie mét betrouwbaarheidsinterval, niet één globale accuracy. Drie: een daadwerkelijk doorlopen escalatiepad, inclusief buiten kantooruren. Vier: een eerlijke lezing of het ding een medisch hulpmiddel is onder de MDR en een hoogrisico-AI-systeem onder de AI-verordening, wat bij een triageproduct vrijwel zeker zo is. Vijf: de gatenlijst tussen wat er ligt en wat een technisch dossier nodig heeft, en bij een eerste pilot is dat meestal zo ongeveer alles.

Dit is dezelfde vorm audit die ik op andere beslissingsondersteunende pilots draai. De sector verandert de inzet en de toezichthouder, niet de methode: bij een [acceptatiepilot in verzekeringen](/blog/insurance-underwriting-ai-poc-audit) is de hoofdmetric AUC en zit de verborgen misser in subgroepprestaties, bij [juridisch onderzoek](/blog/legal-research-ai-poc-audit) in vloeiend proza over een verzonnen citatie. Bij klinische triage is de verborgen misser een valse geruststelling op een zeldzame presentatie, en de asymmetrie is bruut. Over-triage stuurt iemand naar de huisartsenpost die er niet heen had gehoeven. Onder-triage op een STEMI is een volstrekt andere categorie gebeurtenis, en geen enkele goede prestatie elders compenseert dat.

## Sensitiviteit op rode vlaggen, en waarom de demo het verkeerde getal rapporteerde

Splits de hypothetische testset en het beeld kantelt. Stel dat de 400 gesprekken 7 cardiale presentaties bevatten, en dat het systeem alle 7 goed had. De founder leest dat als 100% sensitiviteit. De rule of three zegt dat bij nul waargenomen missers in 7 pogingen de bovengrens van het 95%-interval op het misspercentage rond 3/7 ligt, ruwweg 43%. De eerlijke uitspraak op basis van dat bewijs is "de sensitiviteit op cardiale presentaties ligt ergens boven de 57%", en daar kun je geen go-live op baseren.

Om een sensitiviteit van 90% of beter te claimen op een rode-vlagcategorie zonder waargenomen missers, heb je in de orde van 30 casussen in die categorie nodig. Voor een hardere claim meer. Vermenigvuldig dat over zes of zeven rode-vlagcategorieën en de testset die je werkelijk nodig hebt bestaat uit enkele honderden klinisch beoordeelde casussen, elk met een referentie-urgentie die is vastgesteld door iemand die daartoe bevoegd is. Die set bouwen is echt werk, en het is precies het werk dat pilots overslaan omdat vignetten schrijven traag gaat en de demodeadline vorige maand lag.

Uit de gestratificeerde blik vallen nog twee dingen. Het eerste is formuleringsgevoeligheid: hetzelfde klinische beeld, opgeschreven door een 54-jarige man in rustig Nederlands, door een angstige mantelzorger in het Engels, en door iemand met beperkte gezondheidsvaardigheden, hoort niet drie verschillende urgentieklassen op te leveren. In mijn ervaring verliezen klinische pilots daar de meeste grond, en het sluit aan bij wat ik eerder schreef over [waarom het Nederlands als eerste breekt in meertalige AI-features](/blog/multilingual-ai-feature-production-gaps). Het tweede is conversatiedrift: rode vlaggen die pas bij beurt 9 genoemd worden, nadat het model zich al heeft vastgelegd op een laag-urgente hypothese, wegen veel minder zwaar dan dezelfde rode vlag bij beurt 2. Een pilot met korte gescripte gesprekken test dat nooit.

## Annex III wacht niet tot je opschaalt

De regulatoire lezing is het onderdeel dat founders het vaakst doorschuiven naar "na de pilot", en het is het onderdeel met het kortste lont. Er gelden twee regimes tegelijk.

Onder de Medical Device Regulation is software die bedoeld is om informatie te leveren waarmee beslissingen voor diagnostische of therapeutische doeleinden worden genomen een medisch hulpmiddel, en Rule 11 van Annex VIII zet die minstens in klasse IIa, hoger wanneer een verkeerde beslissing tot overlijden of onomkeerbare achteruitgang kan leiden. Een triage-assistent waarvan de output beïnvloedt of iemand 112 belt, valt recht in die redenering. Klasse IIa betekent een notified body, een technisch dossier, klinische evaluatie en post-market surveillance.

Onder de EU AI Act noemt Annex III punt 5 triagesystemen voor spoedeisende zorg expliciet bij de hoogrisicotoepassingen, naast de classificatie van noodoproepen en het uitsturen van hulpdiensten. Daarnaast maakt artikel 6, lid 1 een AI-systeem hoogrisico wanneer het een veiligheidscomponent is van een product dat onder harmonisatiewetgeving al een conformiteitsbeoordeling door een derde partij vereist, en dat doet MDR-klasse IIa. Beide routes komen op hetzelfde punt uit.

Geen van die drempels is een volumedrempel. Er bestaat geen patiëntenaantal waaronder een spoedtriagesysteem ophoudt Annex III te zijn. De classificatie hangt aan het beoogde doel, en dat betekent dat ze aanhaakte op de dag dat het product werd gespecificeerd. Wat verandert zodra je het voor echte patiënten zet is niet de juridische status maar de blootstelling. Over wat die classificatie met een build doet schreef ik eerder in [hoogrisico AI-feature bouwen: wat Annex III echt kost](/blog/high-risk-ai-feature-build-scope). Voor een pilot is het praktische gevolg dat "we doen het regulatoire werk zodra we tractie hebben" een plan is om de bewijsbasis later te reconstrueren uit logs die nooit als bewijs zijn ontworpen.

## Het escalatiepad dat niemand heeft doorlopen

Vraag het pilotteam te beschrijven wat er gebeurt als de assistent het niet zeker weet. Je krijgt meestal een antwoord over het model: een confidence-drempel, een fallback-bericht, een regel in de system prompt dat bij twijfel moet worden geadviseerd contact op te nemen met een arts. Dat is de makkelijke helft. De helft die nooit getest is, is wat er aan de andere kant van de overdracht gebeurt.

In de hypothetische pilot zegt het escalatiebericht "neem contact op met de huisartsenpost". Niemand heeft gecontroleerd of het getoonde nummer op dat uur klopt voor de regio van de patiënt, of er ooit een mens naar het gesprek kijkt dat de escalatie triggerde, of er een wachtrij is en wie daar om 22:40 op zit, of wat het systeem doet als de eigen LLM-provider midden in een gesprek een timeout geeft. Een triage-assistent die fail-open gaat naar een geruststellend standaardbericht is gevaarlijker dan één die fail-closed gaat naar "bel 112 als dit erger wordt, bel anders nu dit nummer". Interne testers brengen dit nooit aan het licht, want een interne tester die een verwarrend antwoord krijgt, vraagt een collega op Slack. Een patiënt sluit de tab.

Een audit test de overdracht als pad, niet als prompt: bewust triggeren, onder load, buiten kantooruren, met een degraded provider, en dan volgen tot een met naam aanwijsbare mens het gesprek voor zich heeft met genoeg context om te handelen. Dezelfde overdrachtsfouten zie ik in commerciële supportbots, waarover ik [de mechaniek van escalatie](/blog/ai-chatbot-escalation-human-handoff) heb uitgeschreven, alleen is het gevolg van een verloren overdracht daar een restitutie in plaats van vertraagde reperfusie.

## Wie tekent de klinische validatie

Eén bevinding komt in elke klinische pilot terug en die is organisatorisch. Degene die de referentie-urgentieklassen heeft vastgesteld, is regelmatig ook degene die het systeem bouwde of tunede, of een clinicus die het bedrijf adviseert en de vignetten beoordeelde die hij mede schreef. Daarmee is de validatie niet auditeerbaar, hoe goed de engineering ook is, omdat de ground truth en het geteste systeem dezelfde auteur delen.

Wat een notified body en een inkoopcommissie van een ziekenhuis allebei willen zien, is een klinische evaluatie ondertekend door iemand zonder belang bij de uitkomst, werkend vanuit een protocol dat geschreven is vóórdat de testset werd gebouwd, met een onafhankelijk gedefinieerde referentiestandaard. Dat opzetten kost weken doorlooptijd en bijna geen engineering. Erachter komen dat je het nodig hebt nadat de pilot al in een investeringsdeck is gebruikt, kost aanzienlijk meer, want de voor de hand liggende fix (de bestaande set opnieuw scoren) is nou net wat nu gecompromitteerd is.

Sta je op het punt waar de interne testers tevreden zijn en de volgende stap echte patiënten zijn, dan is een [POC Audit](/services) de opdracht van één week met vaste scope die voor precies deze beslissing is gemaakt: gemeten sensitiviteit op de rode-vlagcategorieën die ertoe doen, een doorlopen escalatiepad, de gatenlijst voor MDR- en Annex III-documentatie, en een 90-dagenplan waar je klinische en technische leads samen mee verder kunnen. Zit je in die week, [vertel me dan wat de pilot doet](/contact), dan vertel ik je wat ik als eerste zou meten.
