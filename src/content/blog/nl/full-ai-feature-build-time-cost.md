---
title: "AI-feature build tijdsinvestering: wie betaalt de interne uren?"
description: "De AI-feature build tijdsinvestering van je eigen team wordt nooit geoffreerd. Deze gids rekent per fase voor hoeveel interne uren je echt kwijt bent."
published: "2026-12-10"
tags: ["AI-feature build", "projectplanning", "interne uren", "software development", "AI implementatie"]
ogImage: "/images/blog/full-ai-feature-build-time-cost/cover.jpg"
primaryService: "ai-features"
---
Het eerste wat een volledige AI-feature build van jou vraagt is geen kickoff. Het is een service account op het CRM, een read-only replica van de productiedatabase, een sandbox-tenant bij de betaalprovider, SSO-toegang tot het ticketsysteem, en veertig minuten met degene die weet waarom het statusveld zeven toegestane waardes heeft terwijl er maar vier gebruikt worden. Die AI-feature build tijdsinvestering ligt op dag één bijna volledig bij jou en niet in mijn wachtrij.

Elke offerte die je vergelijkt prijst de uren van de engineer. De drie die nu op je bureau liggen schelen vermoedelijk een paar duizend euro en een paar weken. Geen enkele vertelt je het tweede getal dat je gaat uitgeven: de interne uren van je eigen team, verspreid over zes tot twaalf weken, aan toegang, context, review, evals en afname. Dat getal is kleiner dan mensen vrezen en veel minder flexibel dan ze hopen. Het is ook de reden dat builds vaker uitlopen om agenda-redenen dan om technische.

Dus hier is de build, fase voor fase, van de kant van de klant.

## De offerte prijst mijn uren, de AI-feature build tijdsinvestering is van jou

Een fixed-scope build verschuift uitvoeringsrisico naar de leverancier. Hij verschuift niet de reactietijd van jouw organisatie. Als ik een beslissing nodig heb over de vraag of de assistent naar het CRM mag schrijven of alleen een concept mag voorstellen, en die beslissing je sales-lead plus iemand van legal vereist, dan pauzeert de build niet netjes op de achtergrond. Hij wacht, of ik bouw beide paden en je betaalt ook voor het pad dat je weggooit.

Daarom heb ik het over klanturen tijdens het scopen, vóór de opdrachtbevestiging, in hetzelfde gesprek als [de zeven lagen die elke offerte verzwijgt](/blog/full-ai-feature-build-scope-cost). Niet als disclaimer. Als planningsinput, net zoals ik naar piekbelasting vraag. Als je team geen twee tot drie uur per week kan vrijmaken in week twee tot vier, dan is de twaalfwekenplanning de eerlijke en is de achtwekenversie een fictie waar jullie allebei mee instemmen.

Het nuttige mentale model: ik ben eigenaar van het werk, jij van het deblokkeren.

## Week één: toegang, en de beslissingen die niemand heeft gedelegeerd

Week één is de zwaarste week voor jouw team en de lichtste voor mij, en die asymmetrie verrast mensen. Ik lees code, map data, schrijf wegwerp-probes. Jij staat tickets in te dienen bij je eigen IT-afdeling.

![AI-feature build tijdsinvestering: wie betaalt de interne uren?](/images/blog/full-ai-feature-build-time-cost/1.jpg)

Concreet moet er in week één aan jouw kant doorgaans dit gebeuren: accounts en API-credentials aanmaken in drie tot zes systemen, een niet-productiedataset regelen die genoeg op productie lijkt om zinvol te zijn, één of twee mensen uit hun lopende werk trekken voor een contextsessie van een uur, en de vragen beantwoorden die achteraf niet delegeerbaar blijken. Het inrichten van toegang ziet eruit als een formaliteit en kost standaard vijf werkdagen, omdat degene die een databasereplica mag goedkeuren op vakantie is en de vervanger een change request wil zien.

De beslissingen zijn de andere helft. Elke build legt er in de eerste week vier of vijf bloot, en ze zijn zelden technisch: welke databronnen de feature mag aanraken, of een mens output goedkeurt voordat die effect krijgt, wat er gebeurt als het model geen goed antwoord heeft, voor wie de feature in versie één eigenlijk bedoeld is. Ik kan adviseren. Beslissen kan ik niet. Een build waar een founder in de kamer zit, heeft deze vragen in twee uur beantwoord. Een build waar het antwoord langs een stuurgroep moet, verliest een week, en geen enkele technische keuze van mij haalt die week terug.

Mijn ruwe schatting voor week één, verdeeld over twee tot vier mensen: acht tot veertien uur in totaal. Wil je het comprimeren, doe het toegangswerk dan de week vóór de build begint. Het is het hoogste rendement dat een opdrachtgever kan pakken, en het kost niets extra. De [checks op datagereedheid](/blog/ai-feature-data-readiness-checklist) zijn hetzelfde idee, toegepast op de datakant.

## Week twee tot vier: een reviewcadans, geen fulltime aandacht

Hier begroten opdrachtgevers te ruim. Ze zien dagelijkse standups voor zich, een Slack-kanaal dat gevolgd moet worden, en een projectmanager die er de hele periode op zit. In de praktijk vragen de middenweken van een build een reviewcadans en bijzonder weinig meer.

Wat werkt: één geplande sessie van 45 minuten per week waarin ik werkende software laat zien, geen slides, en jij vertelt waar het niet klopt. Plus asynchrone antwoorden op vragen binnen een werkdag. Noem het twee tot drie uur per week van één bij naam genoemd persoon, en die persoon moet iemand zijn die met gezag kan zeggen: "nee, zo gaan onze verlengingen niet".

Wat niet werkt is een wekelijks overleg met zes deelnemers waarvan er vier alleen geïnformeerd worden. Dat soort overleggen kost je organisatie meer dan het de build kost, en ze vervangen scherpe feedback door hoffelijke instemming. Eén reviewer met echt domeingezag verslaat een commissie, om dezelfde reden dat aan de uitvoeringskant [één senior engineer vaak genoeg is](/blog/ai-feature-build-team-size).

Nog iets over wát je reviewt. In de middenweken beoordeel je geen architectuur, je beoordeelt gedrag: pakt de extractie de clausule die in jullie contracten daadwerkelijk staat, weigert de assistent wat hij moet weigeren, komt de output in een vorm waarmee je team verder kan zonder alles over te typen. Verandert je wekelijkse sessie in een statusupdate, dan is er iets mis met de build, en daarvoor bestaat een aparte set signalen om te [checken of een build op schema ligt](/blog/ai-feature-build-progress-check).

## Eval- en UAT-weken vragen je domeinexperts, niet je projectmanager

Rond week vier of vijf, afhankelijk van de scope, komt de build op het deel dat niet zonder jouw mensen kan. Niet je managers. De persoon die achthonderd van die facturen heeft nagekeken, of de escalaties heeft afgehandeld, of weet dat de Belgische entiteit het anders aanlevert.

Een evalset bouwen betekent naast die persoon zitten en echte voorbeelden labelen. Dertig tot honderd cases, afhankelijk van de feature, inclusief de vervelende die ze zich van vorig jaar nog herinneren. Ik kan de harness opzetten, de graders schrijven en de pipeline draaien. Ik kan niet bepalen dat output B acceptabel is en output C een compliance-probleem. Dat oordeel zit in hun hoofd, en het eruit halen is langzaam, interactief werk dat zich slecht laat comprimeren.

Reken op vier tot zes uur per week, twee weken lang, van één of twee domeinexperts, plus een blok van hun tijd voor de acceptatietest aan het eind. De faalmodus is voorspelbaar: de expert is je beste medewerker, die zit vol, en de manager biedt je iemand junior aan. Accepteer die ruil en je krijgt een evalsuite die slaagt terwijl de feature stil faalt op precies de gevallen die ertoe doen. [Evaluatie die productie overleeft](/blog/llm-evaluation-production-continuous-eval) staat of valt met het zuurverdiende oordeel van één persoon, en er is geen omweg om hun agenda heen.

## Opleverweek: de walkthrough waar iemand echt bij moet zijn

De laatste week van een volledige build is documentatie, runbooks, deployment en een overdrachtssessie. Die oplevering werkt alleen als de mensen die het ding gaan beheren in de kamer zitten, wakker, met hun laptop open.

Dat betekent twee tot vier uur van wie dienst gaat draaien, wie de deploy-pipeline bezit, en wie de eerste gebruikersklacht gaat opvangen. Zij draaien de deploy zelf terwijl ik toekijk, niet andersom. Zij forceren een storing en volgen het runbook. Zij weten waar de promptversies staan en hoe je er één terugdraait.

Dit overslaan is het duurste uur dat je team kan uitsparen. Een overdracht per e-mail betekent dat het eerste incident over drie maanden een telefoontje naar mij wordt, tegen dagtarief, voor een systeem dat jullie zouden bezitten. Wat "eigenaar" in de praktijk betekent is iets om vooraf vast te leggen, en dat is precies wat een echte [definition of done](/blog/ai-feature-definition-of-done) dekt.

## Wat de interne uren omlaag brengt, en wat nooit

Een deel van deze belasting is echt terug te brengen. Toegang vooraf inrichten, vóór dag één, haalt de piek uit week één volledig weg. Eén beslissingseigenaar met echt mandaat aanwijzen, in plaats van alles langs een commissie leiden, maakt van wachttijden van een week antwoorden van een middag. En als een eerdere pilot je gelabelde data of een bestaande evalset heeft nagelaten, kunnen de evalweken ruwweg halveren.

Andere delen bewegen niet, hoe senior de leverancier ook is. Iemand moet de productbeslissingen nemen. Iemand met domeinkennis moet definiëren hoe correcte output eruitziet. Iemand moet aan het eind operationeel eigenaarschap accepteren. Een leverancier die zegt dat dat alle drie zonder jouw mensen kan, biedt een demo aan en geen productiefeature.

## Een ruwe urenbegroting voor een build van zes tot twaalf weken

Getallen om een leverancierstijdlijn te toetsen aan je eigen agenda, niet alleen aan de factuur. Dit zijn mijn schattingen uit builds van deze vorm, geen branchebenchmark, en ze schalen sterker mee met het aantal integraties dan met de complexiteit van de feature.

- **Toegang en setup (week één):** 8 tot 14 uur, verdeeld over IT, data en één product owner
- **Beslissingen in de eerste twee weken:** 3 tot 6 uur daadwerkelijke beslistijd van iemand met mandaat
- **Wekelijkse review (week twee tot vijf):** 2 tot 3 uur per week van één vaste reviewer
- **Evalset en labelen:** 8 tot 12 uur totaal van één of twee domeinexperts
- **Acceptatietest:** 6 tot 10 uur verdeeld over twee of drie eindgebruikers
- **Oplevering:** 2 tot 4 uur van de mensen die het gaan beheren, plus een paar uur documentatie lezen

Dat komt ruwweg uit op 45 tot 75 uur interne tijd bij een build van acht weken, geconcentreerd aan het begin en het eind, verdeeld over vier tot zes mensen. Bij een build van twaalf weken met meer integraties: ga uit van de bovenkant van elke range en een iets langere middenfase. Het is geen tweede fulltime aanname. Het is ook niet nul, en een offerte die nul suggereert laat of werk weg, of is van plan aannames voor je te maken. De [vier realistische doorlooptijden](/blog/how-long-to-build-an-ai-feature) gaan allemaal uit van deze deelname; de builds die uitlopen zijn meestal die waar het nooit is ingepland.

Een Full Build bij mij loopt zes tot twaalf weken, van begin tot eind, met één senior engineer die de feature en het product eromheen bezit tot aan een schone oplevering. Wil je de interne-urenkant naast de werkelijke beschikbaarheid van je team leggen voordat je iets ondertekent, dan hoort dat gesprek bij [hoe ik het werk scope](/services) en kun je het starten via de [contactpagina](/contact).
