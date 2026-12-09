---
title: "Projectengineer AI opdracht: detachering, platform of fixed scope"
description: "Een projectengineer AI opdracht wordt op drie manieren verkocht. Zie waar elke vorm zich écht aan verbindt voordat je tarieven vergelijkt."
published: "2026-12-09"
tags: ["projectengineer AI opdracht", "AI engineer inhuren", "fixed scope project", "detachering Nederland", "freelance AI engineer"]
ogImage: "/images/blog/ai-project-engineer-engagement-shapes/cover.jpg"
primaryService: "ai-features"
---
De aanvraag gaat meestal in drie richtingen tegelijk de deur uit. Iemand schrijft twee alinea's over de AI-feature, stuurt die door naar het detacheringsbureau waar al een raamcontract mee ligt, zet een ingekorte versie op een freelanceplatform, en mailt twee of drie zelfstandige engineers wier site eruitziet alsof ze iets hebben opgeleverd. Binnen een week komen de reacties. Het bureau stuurt een cv en een uurtarief. Op het platform stapelen de voorstellen zich op met een vast aantal uren. De zelfstandige engineer stuurt eerst vragen terug, daarna een scopedocument met data erin.

Alle drie antwoorden op dezelfde woorden. Een projectengineer AI opdracht ziet er van buiten uit als één ding dat je op tarief kunt vergelijken. Het zijn drie verschillende contracten, en waar elke leverancier zich aan verbindt zit niet eens in dezelfde categorie. De één verbindt een agenda, de ander een beschreven output, de derde een werkende feature. De offerte die per dag het goedkoopst lijkt, belooft meestal het minst.

Ik heb in Nederland aan de leverancierskant van alle drie de vormen gezeten, en de verwarring is voorspelbaar genoeg om in kaart te brengen vóór je naar getallen kijkt.

## De opdracht die je beschreef is niet de opdracht die geboekt wordt

Kijk wat er met je spec van twee alinea's gebeurt binnen elke leverancier. De recruiter van het detacheringsbureau scopet hem niet. Die zet hem om in een rolprofiel: senioriteit, stackwoorden, startdatum, duur in maanden, uren per week. Op het moment dat het bij een kandidaat belandt, is "bouw een RAG-assistent over ons contractarchief" veranderd in "senior Python/LLM engineer, 32 uur, 6 maanden, start januari". De scope is verdwenen, want scope is niet wat het bureau verkoopt.

Het platform doet iets anders en net zo lossy. Je spec wordt een listing, en voorstellen komen terug geprijsd tegen wat elke freelancer aannam dat je bedoelde. Niemand vraagt of het contractarchief 400 of 40.000 PDF's bevat, of de helft gescand is, of wie de Azure-tenant beheert. De spreiding tussen het goedkoopste en het duurste voorstel is doorgaans geen kwaliteitssignaal. Het is een maat voor hoe verschillend er is gegokt.

De zelfstandige projectengineer móet scopen, want de offerte is een verplichting. Daarom is dat antwoord langzaam en vol vragen over data, toegang, bestaande code en wie aftekent. Die wrijving is het product. Als niemand je in week nul ongemakkelijke vragen stelt, heeft niemand het risico genomen om het mis te hebben.

## Drie vormen van een projectengineer AI opdracht, en waar elk zich aan bindt

Haal de verkooptaal eraf en elke vorm verplicht zich tot precies één ding.

![Projectengineer AI opdracht: detachering, platform of fixed scope](/images/blog/ai-project-engineer-engagement-shapes/1.jpg)

- **Detachering.** De verplichting is beschikbaarheid. Een engineer is een afgesproken aantal uren per week aanwezig, werkt onder jouw leiding, en jouw team bepaalt per sprint wat hij doet. De verplichting van de leverancier eindigt bij het leveren van een gekwalificeerd persoon. Als de feature nooit live gaat, waren de facturen nog steeds correct.
- **Platformklus.** De verplichting is een beschreven output. Een promptpipeline, een gefinetunede classifier, een API-endpoint, opgeleverd "zoals beschreven" en beoordeeld tegen de tekst van de listing. Escrow en geschillenbeslechting bestaan, en beide zijn gebouwd om te beantwoorden "is het beschreven ding geleverd", niet "werkt het in productie met echte gebruikers".
- **Fixed-scope projectopdracht.** De verplichting is een gedefinieerde feature die in jouw omgeving draait, tegen acceptatiecriteria die vóór de start zijn opgeschreven, met overdracht. De engineer draagt het risico van een verkeerde schatting.

Geen van deze drie is oneerlijk. Het zijn instrumenten voor verschillende problemen. Het gaat mis als je de ene koopt terwijl je denkt de andere te kopen, en dat gebeurt constant omdat elke AI engineer opdracht met hetzelfde woord wordt verkocht en alle drie een tarief noemen.

## Fixed scope, uitgeschreven in weken en deliverables

Een echte projectopdracht ziet er op papier saai uit. Zes tot twaalf weken voor een volledige AI-feature, opgedeeld in mijlpalen die elk iets opleveren dat je kunt inspecteren. Week één en twee zijn de realiteit van data en toegang: kan de engineer de bronsystemen daadwerkelijk bereiken, in welke staat is de data, hoe ziet de huidige baseline eruit. Daarna een dun end-to-end pad, dan de evaluatieharnas, dan de productieoppervlakken die niemand prijst (auth, rate limits, logging, kostentoerekening, foutafhandeling, het beheerscherm dat iemand in maand twee nodig heeft).

Het nuttige detail is dat deliverables per mijlpaal benoemd zijn en betaling die volgt, niet de kalender. Ik heb eerder opgeschreven waarom [betaling op mijlpalen beter werkt dan een SOW op kalenderweken](/blog/ai-feature-build-milestones-payment) en wat er met een build gebeurt als die twee uit elkaar lopen. De andere helft daarvan is de acceptatiedefinitie: een getal op een bevroren evalset, een p95-latency-doel, een plafond voor kosten per request, een gedocumenteerde overdracht. Zonder die dingen is "fixed scope" een slogan.

Deze vorm prijst ook de lagen die offertes gewoonlijk overslaan. Als ik voorstellen voor dezelfde feature naast elkaar leg, prijzen de goedkope er vrijwel altijd drie van de [zeven lagen die een volledige AI-feature build bevat](/blog/full-ai-feature-build-scope-cost). De modelcall, de prompt en een UI. In de vier ontbrekende lagen verdwijnen de weken.

## Wat detachering op dagtarief goed doet, en wat het nooit gaat doen

Detachering is vaker het juiste antwoord dan leveranciers zoals ik toegeven. Heb je al twee of drie engineers die je stack kennen en heb je een vierde paar handen met LLM-ervaring nodig, dan is uren inkopen schoon, flexibel en snel te starten. Het is ook de juiste vorm als het werk echt verkennend is: een maand retrieval-strategieën uitproberen op rommelige data, waarbij scope vooraf vastleggen betekent dat je de verkeerde scope vastlegt.

Wat het nooit gaat doen is een uitkomst bezitten. Er zit niemand aan de andere kant van de tafel die heeft afgesproken dat de feature werkt. De regie is van jou, dus de fouten in de volgorde zijn van jou, en in de praktijk zijn fouten in de volgorde precies wat AI-builds sloopt. De gedetacheerde engineer bouwt wat de backlog zegt. Staat er zes weken "prompt verbeteren" in de backlog terwijl het echte probleem is dat je chunking de documentstructuur heeft vernield, dan blijven de facturen komen en blijft de feature niet werken.

Er zit een Nederlandse kant aan die het benoemen waard is. Sinds de handhaving op schijnzelfstandigheid per begin 2025 weer is opgepakt, heeft het verschil tussen een echte opdracht en verkapt dienstverband gevolgen voor de opdrachtgever, niet alleen voor de opdrachtnemer. Een langlopende constructie op dagtarief waarbij jouw lead het werk bepaalt, ingebed in je team, op jouw tooling, onder jouw leiding, lijkt structureel op een dienstverband. Een fixed-scope opdracht met eigen deliverables, eigen werkwijze en eigen risico doet dat niet. Huur je toch al in voor een afgebakend project, dan is de schonere contractvorm ook de schonere fiscale positie.

## De platformfreelancer, en waar het plafond zit

Voor afgebakende, verifieerbare taken werken platforms prima. Een OCR-pipeline voor één bekend documenttype, een scraper, een met de hand gebouwde evaluatieset, een Streamlit-prototype om aan een investeerder te laten zien. De output is in een middag te inspecteren en niemand hoeft je architectuur te begrijpen.

Het plafond verschijnt zodra het werk je productieoppervlak raakt. Er ontbreken structureel drie dingen. Er is geen verplichting om iets over te dragen buiten het artefact, dus je krijgt code zonder de afweging, geen runbook en geen evalset. Er is geen continuïteitsafspraak, dus degene die de retrievallaag bouwde is in maand drie onbereikbaar als een modelupdate het gedrag verandert. En het geschillenmechanisme belont letterlijke levering, wat een freelance AI project engineer stilletjes duwt richting bouwen wat de listing zei in plaats van melden dat de listing fout was.

Ik heb er genoeg overgenomen om het handschrift te herkennen. Het werk is vaak niet slecht. Het is onbeheerd, en dat is een ander probleem: [een vastgelopen build overnemen herprijst vanaf nul in plaats van vanaf de helft](/blog/ai-feature-build-takeover-stalled-project) precies omdat onbeheerde code geen geverifieerd gedrag heeft om op verder te bouwen.

## Dezelfde opdracht op drie manieren geprijsd

Neem één concrete deliverable: een interne assistent over zo'n 8.000 contracten, met bronverwijzingen, rechten per team, een evalset, kostenregistratie en een deploy in je eigen Azure-tenant. Noem het een scope van twaalf weken voor één senior engineer. De ranges hieronder zijn wat ik eind 2026 in de Nederlandse markt geofferteerd zie, exclusief btw. Behandel ze als oriëntatie, niet als prijslijst.

**Detachering.** Senior AI engineers komen via bureaus op ruwweg €110 tot €150 per uur bij de klant binnen, marge inbegrepen. Bij 40 uur per week gedurende twaalf weken is dat ongeveer €53.000 tot €72.000. Je hebt 480 uur beschikbaarheid gekocht. Of de assistent aan het eind live staat, hangt af van jouw volgorde, jouw productbeslissingen en hoeveel van je eigen engineeringtijd in het sturen van het werk ging zitten. Begroot die tijd: meestal een dag per week van iemand senior.

**Platform.** Voorstellen voor "RAG-assistent over contracten" landen ergens tussen €4.000 en €35.000, en die spreiding vertelt je dat de scope elke keer anders is uitgelegd. De onderkant is een prototype op een steekproef documenten. De bovenkant is meestal een kleine studio die iets prijst dat in de buurt van een echte build komt. Wat bijna niemand prijst, zijn rechten per team, de evalharnas, of wat er gebeurt als de eerste 500 echte vragen binnenkomen.

**Fixed-scope build.** Geprijsd tegen de twaalfweekse scope en de mijlpalen daarin, wat in een vergelijkbare band uitkomt als het detacheringsgetal, soms erboven. Het verschil is niet het totaal. Het verschil is dat de schatting het risico van de leverancier is, dat acceptatiecriteria vóór de eerste commit zijn opgeschreven, en dat de weken waarin blijkt dat 2.000 van de contracten gescande faxen zijn, niet als verrassing bij jou op de factuur komen.

Day rate vs fixed scope voor een AI build alleen op tarief vergelijken is de fout. Vergelijk waar elk getal je leverancier aan verplicht.

## De clausule die verraadt wat je echt hebt ondertekend

Blader naar het einde van het contract en zoek het acceptatiemechanisme. Dat beslecht de vraag in ongeveer negentig seconden.

Wordt betaling getriggerd door goedgekeurde urenbriefjes, dan heb je uren gekocht. Het woord "project" in de titel verandert daar niets aan. Wordt betaling getriggerd door "oplevering van de overeengekomen werkzaamheden zoals beschreven in Bijlage A", zonder meetbare criteria in Bijlage A, dan heb je een platformklus gekocht met mooier briefpapier. Wordt betaling getriggerd door mijlpalen waarvan de acceptatie is vastgelegd in getallen die je zelf kunt reproduceren, met een herstelverplichting als ze niet worden gehaald, dan heb je een projectopdracht gekocht.

Drie bijclausules bevestigen die lezing. Wie betaalt het herstelwerk als een mijlpaal de acceptatie niet haalt. Of overdrachtsartefacten (evalset, runbook, architectuurnotities, deploypipeline) benoemde deliverables zijn of goodwill. En hoe de opzegtermijn eruitziet: twee weken opzegtermijn op een "project" is een detacheringsafspraak met een ander label. Criteria schrijven die deze test overleven is een vak apart, en [acceptatiecriteria die een discussie over een mijlpaal overleven](/blog/ai-feature-acceptance-criteria-contract) zijn specifiek, gemeten op een bevroren dataset en afgesproken voordat iemand een prompt schrijft.

## Welke vorm past bij een afgebakende AI-feature

Is de scope echt ongedefinieerd, koop dan uren en houd de verbintenis kort. Is de taak klein en verifieerbaar, dan is het platform goed genoeg. Heb je een bestaand team dat capaciteit nodig heeft en geen eigenaarschap, dan is detachering eerlijk en efficiënt. De bredere afweging tussen bureaus, freelancers en één eigenaar staat in [bureau, freelancer of senior engineer voor een Nederlandse AI-MVP](/blog/ai-feature-mvp-netherlands-build-options) en in [een AI engineer aannemen in Nederland](/blog/hire-ai-engineer-netherlands).

Voor een afgebakende AI-feature die met echte gebruikers moet werken, is een fixed-scope opdracht de enige vorm waarin iemand anders dan jij verantwoordelijk is voor dat het werkt. Dat is wat een Full Build is: zes tot twaalf weken, één senior engineer die de feature en het product eromheen end-to-end bezit, mijlpalen met acceptatiecriteria, overdracht inbegrepen. Op de [servicepagina](/services) staat de scope in detail, en heb je een spec en twee offertes die je niet kunt vergelijken, stuur ze dan via [contact](/contact) op, dan vertel ik je welke vorm elk van de twee werkelijk is.
