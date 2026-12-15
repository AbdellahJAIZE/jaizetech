---
title: "AI-feature succes meten: waarom stilte na livegang niets zegt"
description: "AI-feature succes meten gaat niet over uptime of klachten. Deze checklist laat zien welke metrics in 90 dagen écht iets zeggen over waarde."
published: "2026-12-15"
tags: ["AI-features", "productmetrics", "AI-adoptie", "data-analyse", "AI-implementatie"]
ogImage: "/images/blog/ai-feature-success-metrics-after-launch/cover.jpg"
primaryService: "ai-features"
---
Drie weken na de lancering staat het dashboard op groen, de error rate onder een procent, geen enkele klacht. Dat wordt aan de board gerapporteerd als succes. Dat is het niet. Bij AI-feature succes meten tellen alleen de cijfers die onderscheid maken tussen "het draaide" en "het veranderde wat iemand daarna deed". Stilte na een lancering betekent meestal dat mensen de feature hebben geprobeerd, een mening hebben gevormd en zonder iets te zeggen zijn teruggegaan naar hun oude manier van werken. Feedback geven op een AI-feature voelt namelijk als ruziemaken met een gokautomaat.

Ik bouw AI-features end to end, wat betekent dat ik meestal in de kamer zit bij de eerste review na livegang. Het patroon dat ik zie: teams instrumenteren de infrastructuur prachtig en de uitkomst nauwelijks. Er zijn p95-latencygrafieken, tokenuitgaven per dag, en error counts per provider. Er is niets dat antwoord geeft op de vraag of de twaalf supportmedewerkers die de copilot kregen hun tickets anders afsluiten dan de twaalf die hem niet kregen.

Hieronder staat de checklist die ik met een klant doorloop in de eerste negentig dagen na oplevering. De volgorde is bewust, omdat de meeste van deze metingen waardeloos zijn zolang de meting erboven niet staat.

## "Geen klachten" is geen signaal, het is de afwezigheid ervan

Begin met die aanname overboord gooien. Gebruikers van interne AI-tools klagen zelden; ze lopen er stilletjes omheen. Een accountmanager die een slechte conceptmail krijgt, opent geen ticket maar herschrijft hem. Een financieel analist die de extractie niet vertrouwt, tikt de factuur met de hand over en het systeem noteert een geslaagde extractie. Allebei zien er in je logs uit als winst.

Bij klantgerichte features werkt dezelfde vertekening de andere kant op. Een chatbot die zelfverzekerd en fout antwoordt, levert een korte, schone sessie op zonder escalatie. Een chatbot die terecht zegt "ik verbind je door met een collega", levert een escalatie op, en een naïef dashboard telt dat als mislukking. Als escalatiepercentage je enige kwaliteitsproxy is, heb je een prikkel gebouwd om [de overdracht te onderdrukken](/blog/ai-chatbot-escalation-human-handoff) in plaats van het antwoord te verbeteren.

Het eerste punt op de lijst is daarom negatief: schrijf expliciet op welke van je huidige metrics geen onderscheid kunnen maken tussen een goede uitkomst en een stille workaround. In mijn ervaring geldt dat op dag één voor de meeste.

## Adoptie zegt dat hij geopend is, niet dat hij hielp

Wekelijks actieve gebruikers op een nieuwe AI-feature volgen een voorspelbare vorm. Een nieuwsgierigheidspiek in week één als de aankondiging rondgaat, een val in week twee, en daarna een bodem. Die bodem is het echte getal. De piek aan een board rapporteren is hoe teams een halfjaar later een verlenging moeten verdedigen zonder bewijs.

![AI-feature succes meten: waarom stilte na livegang niets zegt](/images/blog/ai-feature-success-metrics-after-launch/1.jpg)

Adoptie blijft het volgen waard, maar dan wel de versie die kans maakt om met waarde te correleren. Drie verfijningen maken het verschil tussen een ijdelheidsgrafiek en een bruikbare:

- **Herhaalgebruik per gebruiker, niet het totaal aantal sessies.** Eén persoon die hem veertig keer per week gebruikt en veertig mensen die hem één keer gebruiken, leveren hetzelfde sessieaantal op en zijn compleet verschillende producten. Tel gebruikers met drie of meer sessies per week.
- **Taakafronding, niet interactiecount.** Voor een schrijffeature betekent dat: concepten die daadwerkelijk verstuurd of opgeslagen zijn, niet concepten die gegenereerd zijn. Voor retrieval: het antwoord is gebruikt, gekopieerd, of er is naar gehandeld. Kun je die vervolgactie niet observeren, instrumenteer hem dan voordat je over modelkwaliteit gaat discussiëren.
- **Waar in de workflow hij wordt aangeroepen.** Een copilot die aan het begin van een taak wordt gebruikt, vervangt werk. Eentje die aan het eind wordt gebruikt, controleert werk, en dat is een andere en meestal kleinere waardeclaim.

Dat laatste punt is waar de kloof tussen adoptie en waarde het scherpst zichtbaar wordt. Ik heb een documentassistent gezien met uitstekende adoptiecijfers die mensen uitsluitend gebruikten om conclusies te checken die ze al hadden getrokken. Nuttig, maar niet de acht uur per week besparing uit de business case.

## AI-feature succes meten in drie lagen die niet tegelijk rijp worden

Deel alles wat je meet in in drie lagen. Het punt van die indeling is geen netheid; het is dat elke laag op een ander moment betrouwbaar wordt, en dat door elkaar halen is precies hoe teams in week vier de verkeerde conclusie trekken.

**Laag één, gebruik.** Herhaalgebruik, taakafronding, aanroeppunt, welke gebruikerssegmenten hem oppakten. Betrouwbaar binnen twee tot drie weken. Deze laag beantwoordt: is hij bereikbaar en past hij in de workflow.

**Laag twee, kwaliteit.** Correctheid op echt verkeer, niet op je evalset. Weiger- en overweigerpercentages, retrievalrelevantie op echte queries, hoe vaak een mens de output bewerkt voor gebruik, hoe vaak de output halverwege de taak wordt weggegooid. Vraagt vier tot acht weken echt verkeer voordat de getallen stoppen met bewegen.

**Laag drie, businessimpact.** Afhandeltijd, conversie, kosten per verwerkt document, teruggewonnen uren, foutpercentage in het proces erna. Vraagt een nulmeting van vóór de lancering en meestal een volledig kwartaal om signaal van seizoenseffecten te scheiden.

Niemand kan doorspringen naar laag drie. Heb je geen nulmeting vóór livegang vastgelegd, en de meeste teams niet, zeg dat dan gewoon in plaats van er achteraf een schatting onder te schuiven. Een eerlijk "we zijn afhandeltijd pas in week twee gaan meten, dus we vergelijken met het gemiddelde van hetzelfde kwartaal vorig jaar" is verdedigbaar. Een verzonnen nulmeting niet, en een CFO vindt hem.

## Kwaliteitssignalen zonder eigen evalteam

Het tegenargument dat ik hier hoor: kwaliteit meten vereist een evalharnas en iemand die het beheert. Voor een laag-twee-aflezing in de eerste negentig dagen is dat niet zo. Er zitten vier bronnen van kwaliteitssignaal al in een live systeem, en ze zijn allemaal goedkoop.

1. **Edit distance tussen gegenereerde output en wat de gebruiker daadwerkelijk indiende.** Produceert je feature tekst die een mens daarna aanpast, log dan beide versies. Zwaar bewerken op een specifieke intent of documentsoort is een kwaliteitsdefect met een locatie erbij. Deze ene meting heeft me meer verteld over waar een RAG-assistent zwak was dan welke offline benchmark dan ook.
2. **Afhaakpositie.** Waar in een flow met meerdere beurten of stappen stoppen mensen. Een klif bij een bepaalde stap is bijna altijd een retrieval- of tool-callingfout, geen generatieprobleem.
3. **Hergeneratie- en herformuleerpercentage.** Een gebruiker die dezelfde vraag op een tweede manier stelt, vertelt je dat het eerste antwoord faalde, zonder feedback in te dienen. Cluster die paren wekelijks en lees er twintig met de hand.
4. **Een staande steekproefreview.** Vijftig outputs per week, gelezen door iemand die het domein kent, gescoord op een driepuntsschaal met een geschreven reden. Dertig minuten van een domeinexpert. Het vangt de faalklassen die je logs niet kunnen zien, en het bouwt de gelabelde set waar je later een echte evalsuite van maakt.

Punt vier is wat als eerste sneuvelt en wat het meest uitmaakt. De reden staat uitgebreider in mijn stuk over [waarom groene eval pass rates klachten blijven missen](/blog/llm-eval-pass-rate-user-complaints-gap): offline suites meten waar je aan dacht te testen, en productieverkeer bestaat vooral uit wat je niet bedacht.

Zet daar de technische kant naast. Heb je nog geen per-request tracing met promptversie, opgehaalde context, model en kosten op elke call, doe dat dan eerst; de [observability-opzet](/blog/llm-observability-production-monitoring) is wat elk getal hierboven herleidbaar maakt naar een oorzaak in plaats van een onderbuikgevoel.

## Wat elk ijkpunt je eerlijk kan vertellen

**Dag 30.** Alleen laag één. Is hij geadopteerd, door wie, op welk punt in de workflow, en wat brak er operationeel. Plus de eerste aflezing van kosten per actieve gebruiker, wat op dit moment je meest volatiele getal zal zijn. Presenteer op dag 30 geen kwaliteitsconclusies. Vier weken verkeer op een nieuwe feature wordt gedomineerd door verkennend en opzoekend gebruik.

**Dag 60.** Laag één gestabiliseerd, laag twee afleesbaar. Je hebt nu vier tot zes weken steekproefreviews, een edit-distance-trend, en een benoemde lijst faalklassen met ruwe frequenties. Dit is het ijkpunt waarop je besluit wat je repareert, en ook waar je erachter komt of de prompt- en retrievalwijzigingen sinds livegang echt iets verbeterden of de fouten alleen hebben verplaatst.

**Dag 90.** Eerste verdedigbare aflezing van businessimpact, met de voorbehouden erbij. Vergelijk met de nulmeting van voor de uitrol. Ging de feature gefaseerd naar buiten, en dat had gemoeten volgens een fatsoenlijk [uitrolplan](/blog/ai-feature-rollout-plan), dan heb je een natuurlijke vergelijking tussen cohorten die meer waard is dan welke voor-en-na-grafiek dan ook.

## Het getal dat een terugdraaigesprek hoort te starten

Eén cijfer, boven alle andere, hoort een serieus gesprek over terugtrekken van de feature op gang te brengen: het percentage waarin gebruikers een foute output accepteren zonder hem te corrigeren.

Niet het foutpercentage. Een foutpercentage op zichzelf is te overleven, want een feature die 8% van de tijd fout zit en zichtbaar fout zit, is een feature die mensen leren controleren. Wat niet te overleven is, is stille acceptatie van onjuiste output, want dat is de modus waarin je AI-feature actief fouten injecteert in een vervolgproces dat vroeger betrouwbaar was. In een factuurstroom betekent dat verkeerde bedragen in het grootboek. In een contractstroom een clausule die niemand heeft gelezen.

Je meet het door geaccepteerde outputs te bemonsteren, niet afgewezen. Neem vijftig outputs die de gebruiker zonder bewerking goedkeurde, laat een domeinexpert ze nalopen, en tel hoeveel er fout waren. Klimt dat getal boven een paar procent op iets dat geld, een juridische positie of een klanttoezegging raakt, dan is het juiste antwoord de scope versmallen of het achter menselijke bevestiging zetten, niet de prompt bijstellen en hopen. Al het andere op deze checklist is een prestatiegesprek. Dit is een aansprakelijkheidsgesprek.

## De scorecard die je deze maand kunt draaien, met wat je al hebt

Twaalf regels, één pagina, maandelijks besproken. Geen nieuwe leverancier nodig.

- Wekelijkse gebruikers met 3+ sessies, en de trend over vier weken
- Taakafrondingspercentage (vervolgactie genomen, niet output gegenereerd)
- Aandeel aanroepen aan het begin versus aan het eind van de taak
- Mediane edit distance tussen output en ingediende versie
- Afhaakpercentage per workflowstap
- Herformuleer- of hergeneratiepercentage per sessie
- Wekelijkse steekproefscore, 50 outputs, met de top drie faalklassen benoemd
- Foutpercentage bij stille acceptatie, uit 50 goedgekeurde outputs
- p95-latency en weigerpercentage uit je tracinglaag
- Kosten per actieve gebruiker per maand en kosten per afgeronde taak
- Businessmetric versus nulmeting, met de herkomst van die nulmeting ernaast geschreven
- Eén zin over wat er in het systeem is veranderd sinds de vorige review (promptversie, model, retrievalconfig)

Die laatste regel vergeten teams, en juist die maakt de scorecard causaal. Zonder hem kijk je naar een trend zonder enig idee welke van de elf wijzigingen die je deed ervoor verantwoordelijk is.

Niets hiervan hoort een halfjaar na oplevering alsnog bedacht te worden. Een [fatsoenlijke definition of done](/blog/ai-feature-definition-of-done) bevat de meetlaag, en een [echte overdracht](/blog/ai-build-handover-90-day-plan) legt vast wie de scorecard elke maand leest en welke drempels actie afdwingen. Geef je nu opdracht voor een AI-feature, zet de drie lagen dan in de scope.

Een Full Build loopt zes tot twaalf weken en dekt de feature plus het product eromheen, inclusief de instrumentatie waarmee je in maand drie de vraag van de board kunt beantwoorden in plaats van ernaar te gissen. De scope staat op de [dienstenpagina](/services), en wil je liever eerst doorpraten over wat er voor jouw specifieke feature gemeten moet worden voordat je je ergens aan vastlegt, [neem dan contact op](/contact).
