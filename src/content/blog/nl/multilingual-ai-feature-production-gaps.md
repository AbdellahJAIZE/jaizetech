---
title: "Meertalige AI-feature productie: 5 fouten die je evals missen"
description: "Meertalige AI-feature productie faalt vaak onopgemerkt: register, evalsets en confidence-drempels per taal checken voorkomt stille regressies in productie."
published: "2026-12-17"
tags: ["meertalige AI", "LLM evaluatie", "production hardening", "prompt engineering", "SaaS Nederland"]
ogImage: "/images/blog/multilingual-ai-feature-production-gaps/cover.jpg"
primaryService: "hardening"
---
De feature was een factuurassistent voor een Nederlandse SaaS-partij. In het Engels antwoordde hij een inkoopmanager bij een verzekeraar met: "I've checked your contract. The invoice can be amended under Billing settings until the 15th." In het Nederlands, dezelfde klant, dezelfde vraag: "Hoi! Geen zorgen hoor, je kunt je factuur gewoon zelf nog even aanpassen." Feitelijk dichtbij genoeg. Qua toon had hij net een inkoopverantwoordelijke van veertig bij een verzekeraar aangesproken als een vriend die helpt met een Netflix-wachtwoord, en "gewoon nog even" liet stilletjes de deadline vallen. De evalsuite stond op groen, want elke case erin was in het Engels geschreven. Dat gat is wat meertalige AI-feature productie in de praktijk betekent, en bijna niemand begroot ervoor.

Ik zie dit elke keer op hetzelfde moment in de levenscyclus. De feature werkt, staat een paar weken of maanden live, en de eerste niet-Engelstalige markt gaat live als uitrolpunt in plaats van als bouwpunt. Support begint dingen te melden die lastig op te schrijven zijn: het antwoord was niet fout, het voelde alleen niet goed. Iemand vraagt of het een promptprobleem is of een modelbeperking. Niemand kan het beantwoorden, want er wordt nergens per taal gemeten.

Hieronder staan de vijf fouten die ik blijf vinden als ik op dat moment een stack openmaak, en hoe de fix er per geval uitziet. Geen daarvan vraagt om een herbouw. Allemaal vragen ze wel dat je toegeeft dat je kwaliteitsdata over één taal gaat.

## Meertalige AI-feature productie is hardeningwerk, geen bouwwerk

De pilot draaide in het Engels omdat je team in het Engels draait. Niet je klanten. Product schrijft specs in het Engels, engineers schrijven prompts in het Engels, de golden set van de evals is geschreven door degene die de feature bouwde, en code review gaat in het Engels. De taal waar je kwaliteitssignaal over gaat is dus de taal van je interne documentatie, niet die van je verkeer. Bij een Nederlands bedrijf dat levert aan NL, DE en BE kan dat betekenen dat 60 tot 80 procent van de echte gesprekken plaatsvindt in een taal die niemand ooit formeel heeft getest.

Het onderscheid telt vooral voor hoe je het werk financiert. De architectuur klopt. Retrieval werkt. Tool calls vuren. Wat ontbreekt is zicht op kwaliteit per locale, precies het soort ding dat nooit in de oorspronkelijke scope belandt omdat er tijdens de bouw maar één locale was en de evalset die ermee meekwam er compleet uitzag.

## Fout 1: register behandelen als een stijlvoorkeur

Het je/u-probleem is wat Nederlandse teams als eerste opvalt, en het wordt meestal afgehandeld als een tooninstelling. Iemand zet "gebruik formeel Nederlands" in de system prompt, de volgende drie testberichten komen terug met "u", ticket gesloten. En dan gaat het schuiven. Rond beurt tien begint het model te mengen: "u kunt je account" in één zin, of het formele "u" in de begroeting en informele werkwoordsvormen in de body. De fout is niet dat hij verkeerd koos, maar dat hij telkens opnieuw koos, per zin, zonder dat iets de consistentie over een sessie afdwingt.

![Meertalige AI-feature productie: 5 fouten die je evals missen](/images/blog/multilingual-ai-feature-production-gaps/1.jpg)

Duits is erger, omdat Sie/du meer sociale lading draagt en de congruentiefouten zichtbaarder zijn. Frans trekt de vous/tu-grens op een even scherpe plek. Het diepere probleem is dat register niet binair is. Nederlands zakelijk schrijven heeft een vlakke, licht botte directheid die in Amsterdam professioneel leest en onbeschoft overkomt zodra dezelfde prompt naar het Frans gaat. Een model dat op Engelse beleefdheidsconventies is geoptimaliseerd grijpt naar verzachters ("Ik hoop dat dit helpt!", "Laat gerust weten of…") die geen enkele Nederlandse supportmedewerker opschrijft.

De fix is dit niet langer als promptformulering zien, maar als een geteste eigenschap. Kies het register per locale bewust, schrijf het op als een regel die je evaluator kan controleren (consequent formele tweede persoon, geen uitroeptekens, geen verzachtende afsluiters), en test het op gespreklengte in plaats van op losse beurten. Register breekt op dezelfde manier als waarop [de toon verschuift in lange gesprekken](/blog/ai-chatbot-tone-drift-long-conversations): bij beurt drie houdt het prachtig stand en bij beurt achttien valt het stilletjes uit elkaar, precies waar single-turn evals nooit kijken.

## Fout 2: je evalset erft de blinde vlek van de pilot

Zodra teams accepteren dat ze een taalprobleem hebben, is het eerste instinct de evalset vergroten. Meer cases, bredere dekking, misschien duizend in plaats van tweehonderd. Dat voegt vooral kosten toe en nauwelijks informatie, want een grotere Engelse set is nog steeds een Engelse set.

Wat je nodig hebt is een slice. Neem de cases die je al hebt en bouw voor elke taal die je bedient een native versie. Native, niet vertaald. Als je je golden set machinaal naar het Nederlands vertaalt, krijg je Nederlands in Engelse vorm, en je model beantwoordt dat beter dan echt Nederlands verkeer, omdat echte gebruikers korte, elliptische, regionaal gekleurde berichten schrijven met typo's en productnamen in twee talen door elkaar. Haal je slice in plaats daarvan uit je logs: sample een paar honderd echte gesprekken per taal, laat een moedertaalspreker ze labelen, en gooi de lelijke er niet uit.

Draai daarna je bestaande metrics per slice. Als je al [retrieval, faithfulness en groundedness apart meet](/blog/rag-evaluation-metrics-production), heb je geen nieuwe metrics nodig. Je hebt dezelfde metrics nodig, gerapporteerd per taal, met een eigen drempel per taal. Het getal dat telt is niet de totaalscore, het is de spreiding tussen je beste en je slechtste locale. Die spreiding is in mijn ervaring de nuttigste grafiek van een hardeningtraject, omdat hij "Nederlands voelt slechter" omzet in een cijfer waar iemand eigenaar van kan zijn.

Let bij de slice op één ding in het bijzonder: retrieval. Als je corpus Engels is en je gebruikers in het Nederlands vragen, heb je bovenop een generatieprobleem ook een cross-linguaal retrievalprobleem, en van buitenaf zien die twee er identiek uit. Een slecht Nederlands antwoord dat gegrond is in correct opgehaalde Engelse documenten vraagt om een promptfix. Een vloeiend Nederlands antwoord dat nergens in gegrond is, vraagt om een retrievalfix. Log de taal van de opgehaalde chunks naast de taal van de query en het verschil ligt er binnen een middag uit.

## Fout 3: aannemen dat foutpercentages gelijk zijn over talen

Dat zijn ze niet, en daar zit het echte risico. In de stacks die ik heb gemeten produceert hetzelfde model met dezelfde prompt op identieke vragen meer ongefundeerde claims in het Nederlands en Frans dan in het Engels, en met precies dezelfde zelfverzekerde buitenkant. Vloeiendheid is geen bewijs van grounding. Een model kan perfect idiomatisch Nederlands schrijven over een retourbeleid dat niet bestaat.

Weigeringen schuiven ook, twee kanten op. Ik heb een feature een onschuldig Nederlands verzoek zien weigeren dat hij in het Engels probleemloos beantwoordde, en ik heb hem een grensgeval in het Nederlands zien beantwoorden dat hij in het Engels terecht afwees. Veiligheidsgedrag en instructievolging zijn ongelijk getraind over talen, en het gat wordt groter op de kleinere, goedkopere modeltiers waar kostendruk je naartoe duwt. Als je verkeer per tier routeert, zitten je Nederlandse gebruikers misschien achter een zwakker model dan je Engelse gebruikers, en niemand heeft dat bewust besloten.

Praktisch: voeg taal toe als dimensie aan wat je al doet voor [hallucinatietriage](/blog/llm-hallucination-in-production) en [het volgen van weigeringen](/blog/llm-over-refusal-production). Geen apart systeem. Een kolom.

## Fout 4: een vertaallaag in een meertalig pak

De architectuur waar ik het vaakst mee in discussie ga is: vertaal in, verwerk in het Engels, vertaal uit. Aantrekkelijk, want het concentreert al je kwaliteitswerk in de taal die je kunt reviewen. Het probleem is dat de keuze tussen een vertaallaag en native meertalig prompten geen neutraal implementatiedetail is, hij verandert wat de feature kan.

Naar binnen vertalen strijkt precies het signaal weg dat je nodig hebt. Formaliteitsniveau, regionale formuleringen, het beleefdheidsonderscheid, of de klant boos is, de exacte productnaam die hij intikte: dat vlakt allemaal af tot generiek Engels. De vertaling naar buiten moet vervolgens een register reconstrueren waar hij nooit iets over te horen heeft gekregen, en zo krijg je dus een openingszin als "Hoi! Geen zorgen hoor". Je hebt bovendien twee extra faalpunten en twee extra latency-hops aan elk request toegevoegd, en vertaalfouten stapelen onzichtbaar op omdat niemand het tussenliggende Engels logt.

Er zijn gevallen waarin een vertaallaag de juiste keuze is. Als je domeincorpus echt alleen in het Engels bestaat en je volume in andere talen laag is, kan het heen en weer vertalen van de retrievalquery terwijl je native genereert een redelijk compromis zijn. Wat niet redelijk is, is het bericht van de gebruiker en het eindantwoord rond te pompen en dat vervolgens meertalige ondersteuning noemen. Genereer in de doeltaal, geef het model native few-shot voorbeelden geschreven door iemand die daadwerkelijk in die taal werkt, en houd de originele tekst van de gebruiker in context.

## Fout 5: één confidence-getal voor alle locales

Als je feature gate-beslissingen neemt op een confidence-score, een similarity-drempel of het oordeel van een judge-model, controleer dan of die drempel op Engelse data is gekalibreerd. Vrijwel zeker wel. Een groundedness-score van 0,82 betekent in het Nederlands niet hetzelfde als in het Engels wanneer je judge zelf sterker is in het Engels, en een LLM-judge die Nederlandse output beoordeelt is een tweede evaluatieprobleem dat zich achter het eerste verstopt.

Twee dingen helpen. Kalibreer drempels per taal tegen menselijke labels uit je native slice, en valideer de judge door een moedertaalspreker een steekproef van zijn oordelen te laten nakijken voordat je hem iets laat beoordelen. Als judge en mens het in het Nederlands vaker oneens zijn dan in het Engels, zijn je Nederlandse dashboards decoratie. Dat grijpt onaangenaam in op [non-determinisme](/blog/llm-non-determinism-production), want variatie tussen runs plus een ongekalibreerde judge betekent dat je een regressie niet van ruis kunt onderscheiden, juist in de locale waar je dat het hardst nodig hebt.

## Wat je vraagt voordat een leverancier zegt "het ondersteunt meerdere talen"

Vier vragen, en de antwoorden zijn meestal veelzeggend:

- **Laat je evalresultaten per taal zien, met de drempel die je per taal hanteert.** Is het antwoord één geaggregeerd getal, dan is er geen kwaliteitsbewaking per taal.
- **Is je evaluatieset vertaald of native geschreven?** Vertaalde sets blazen scores op.
- **Gebeurt generatie in de doeltaal, of vertaal je in en uit?** Vraag of ze de prompt laten zien.
- **Hoe versioneer en test je promptwijzigingen per locale?** Een promptaanpassing die het Engels verbetert kan het Nederlands laten regresseren, en daarom moet [promptversiebeheer met regressietests](/blog/prompt-versioning-regression-testing) per taal draaien, anders beschermt het je niet.

Voor je eigen team is de eerste week werk kleiner dan het klinkt. Tag elk request met een gedetecteerde taal, splits je bestaande dashboards op die tag, en sample vijftig echte gesprekken per locale om door een moedertaalspreker te laten lezen. Binnen een paar dagen weet je of je naar een promptprobleem, een retrievalprobleem of een modeltierprobleem kijkt.

Die diagnose plus het reparatiewerk is een Production Hardening-traject: drie tot zes weken om de evalslices per locale te bouwen, je monitoring per taal te splitsen, de drempels te kalibreren en prompts zo te versioneren dat een wijziging in de ene taal de andere niet stil kan breken. Op de [servicepagina](/services) staat wat dat omvat, en als er al Nederlands of Duits verkeer in productie zit terwijl je evals nog Engels-only zijn, [neem contact op](/contact) en beginnen we met de slice waar je je het meest zorgen over maakt.
