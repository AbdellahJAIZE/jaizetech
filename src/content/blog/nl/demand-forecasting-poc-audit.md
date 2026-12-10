---
title: "Vraagvoorspelling POC-audit: waarom backtest-accuracy niets bewijst"
description: "Een vraagvoorspelling POC-audit test je backtest op leakage, promoties en cold-start-SKU's, zodat je weet of het model een inkooporder mag sturen."
published: "2026-12-10"
tags: ["vraagvoorspelling", "POC-audit", "productie-AI", "supply chain"]
ogImage: "/images/blog/demand-forecasting-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
---
title: "Vraagvoorspelling POC-audit: waarom backtest-accuracy niets bewijst"
description: "Een vraagvoorspelling POC-audit test je backtest op leakage, promoties en cold-start-SKU's, zodat je weet of het model een inkooporder mag sturen."
published: 2026-12-10
tags: ["vraagvoorspelling", "POC-audit", "productie-AI", "supply chain"]
ogImage: "/images/blog/demand-forecasting-poc-audit/cover.jpg"
primaryService: "ai-audit"
slug: "demand-forecasting-poc-audit"
---

Een vraagvoorspellingspilot die op de data van vorig jaar beter scoort dan het Excel-bestand van de planner heeft precies één ding bewezen: hij kan vorig jaar fitten. Of hij een inkooporder mag genereren is een andere vraag, en de backtest geeft daar geen antwoord op. Een vraagvoorspelling POC-audit bestaat om dat gat te dichten, en bij een time-series pilot lijkt die audit in niets op de audit die ik op een LLM-demo doe.

De faalmodi hier zijn geen hallucinatie of prompt-injectie. Het zijn leakage in de validatiesplit, vraag die nooit is geregistreerd omdat het schap leeg stond, SKU's zonder enige historie, en een foutmetriek die te weinig inkopen en te veel inkopen als dezelfde fout behandelt. Geen daarvan maakt de gerapporteerde accuracy slechter. Twee ervan maken hem juist beter.

Alles hieronder loopt via één hypothetisch geval, omdat het patroon nuttiger is dan welke losse opdracht ook. Neem een Nederlandse technische groothandel: zo'n 11.000 actieve SKU's, drie distributiecentra, vier jaar verkoophistorie uit het ERP, een gradient boosted model gebouwd door een extern datateam, weekforecasts per SKU. Gerapporteerde backtest-MAPE: 19%, tegen 27% voor het spreadsheet van de planner. De ops lead heeft volgende maand een stuurgroep en één vraag te beantwoorden: mag dit ding bestelvoorstellen wegschrijven?

## De pilot won op de SKU's die hij al kende

Begin bij de herkomst van die 19%. In dit voorbeeld dekt de backtest de laatste twaalf maanden, gescoord over alle SKU's die in dat venster actief waren, met het model getraind op alles ervoor. Dat klinkt netjes. Dat is het meestal niet, om een saaie reden: de SKU-set is retrospectief bepaald.

Elk artikel in die evaluatie bestond het hele jaar, had genoeg volume om te scoren, en is halverwege niet uitgefaseerd. De SKU's die in- en uitstroomden, het artikel dat in maart werd geïntroduceerd met acht weken historie, de long tail die vier stuks per kwartaal verkoopt: die vielen uit de steekproef of droegen vrijwel niets bij aan een volumegewogen gemiddelde. Tegelijk wordt het spreadsheet van de planner op diezelfde comfortabele subset beoordeeld, en daar is hij toevallig het sterkst, want een planner met twintig jaar ervaring voegt zijn waarde vooral toe op de lastige artikelen die het model nooit heeft gezien.

De vergelijking is dus niet model tegen planner. Het is model tegen de makkelijke helft van het werk van de planner. Die 8% verbetering is correcte rekenkunde op een steekproef die de inkoopbeslissingen van volgend kwartaal niet representeert.

## Wat een vraagvoorspelling POC-audit test en een MAPE-score nooit laat zien

Het eerste wat ik in een auditweek herbouw is niet het model. Het is het evaluatieharnas, want elke claim over de pilot rust erop en het is vrijwel altijd de minst gereviewde code in de repository.

![Vraagvoorspelling POC-audit: waarom backtest-accuracy niets bewijst](/images/blog/demand-forecasting-poc-audit/1.jpg)

Concreet wil ik binnen een week antwoord op het volgende:

- **Is de split rolling-origin of één vast afkappunt?** Eén train/test-grens vertelt je hoe het model presteerde onder één set marktomstandigheden. Walk-forward evaluatie over zes of acht origins vertelt je of het degradeert in Q4, na een prijslijstwijziging, of wanneer een levertijd bij een leverancier opschuift.
- **Sluit de forecasthorizon aan op de bestelhorizon?** Als de backtest één week vooruit scoort en de inkooporder een levertijd van zes weken plus een weekcyclus moet dekken, heeft de gemeten accuracy niets te maken met de beslissing die het model zou nemen. Fout groeit met de horizon, en niet lineair.
- **Wordt de forecast gemaakt op het niveau waarop de order wordt geplaatst?** Landelijke maandaccuracy is een aangenaam getal. SKU, locatie, week is het getal dat telt, en dat is altijd slechter.
- **Wat is de baseline?** Niet het ruwe spreadsheet. Een seasonal naive forecast en een eenvoudig moving average, plus de output van de planner *na* zijn handmatige correcties. Ik heb pilots gezien die de spreadsheetformule verslaan en verliezen van de planner die hem bijwerkt.
- **Wordt bias apart van fout gemeten?** MAPE en WAPE zijn symmetrisch rond nul. Een model dat consequent 4% te laag zit heeft uitstekende foutscores en tapt in een kwartaal stilletjes je veiligheidsvoorraad af.

Die lijst is het time-series-equivalent van de gaten die ik per vertical blijf opschrijven in [de bevindingen die in elke POC-audit terugkomen](/blog/ai-poc-audit-recurring-findings). Andere modelklasse, hetzelfde structurele probleem: de demo is gebouwd om een getal te produceren, niet om een beslissing te overleven.

## Promoties, nee-verkopen en nieuwe artikelen: wat de pilot stilletjes oversloeg

Drie blinde vlekken verklaren het grootste deel van de schade als een forecastpilot live gaat, en alle drie zijn onzichtbaar in een geaggregeerde accuracyscore.

**Nee-verkopen.** Je ERP registreert verkopen, geen vraag. Als een artikel negen dagen niet leverbaar was, zegt de trainingsdata dat de vraag die week laag was. Train daarop en het model leert je eigen nee-verkopen voorspellen, wat de order onderdrukt, wat de volgende nee-verkoop veroorzaakt. Bij de hypothetische groothandel had ruwweg 3% van de SKU-weken nul beschikbare voorraad. Gecensureerde vraag moet worden geïdentificeerd en vervolgens uit de training gemaskeerd of gereconstrueerd, en de audit moet vaststellen wat er is gedaan. "We hebben verkoophistorie gebruikt" is het antwoord waarbij de stuurgroep moet stoppen.

**Promoties en prijswijzigingen.** In de backtest weet het model dat de actie liep, hoe diep de uiteindelijke korting was en welke vestigingen meededen. Op het moment van voorspellen, zes weken voor levering, staat dat allemaal nog niet vast. Commercie onderhandelt de folder nog. Dit is een beschikbaarheidsprobleem van features, geen modelleringsprobleem: als een feature niet bekend is op het moment dat de forecast gemaakt moet worden, mag hij niet in het model zitten, hoeveel hij de backtest ook verbeterde.

**Nieuwe en opvolgartikelen.** Cold start is waar planners hun salaris verdienen en waar het model niets heeft. Een opvolgartikel dat een uitgefaseerd artikel vervangt heeft geen historie onder zijn nieuwe code, en of je ERP die voorgangerrelatie vasthoudt is een stamdatavraag, geen data science-vraag. In de meeste Nederlandse mid-market systemen waarin ik heb gewerkt bestaat die link in iemands hoofd en in een opmerkingenveld.

## Leakage: toen de backtest een toekomst kende die hij niet mocht kennen

Leakage in een time-series pipeline is zelden één dramatische fout. Het is een handvol preprocessing-stappen die over de hele dataset zijn toegepast voordat er gesplitst werd.

Wat ik het vaakst vind, ruwweg in deze volgorde:

text
1. Scalers / normalisatie gefit op de volledige serie, daarna per fold toegepast
2. Target encodings (gemiddelde verkoop per SKU, per categorie, per vestiging)
   berekend over alle periodes, inclusief het testvenster
3. Rolling features met een window dat over de splitgrens heen loopt
   (een 4-weeks gemiddelde dat week t meeneemt bij het voorspellen van week t)
4. Stamdata gejoind op de stand van vandaag: huidige prijs, huidige
   leverancier, huidige categorie, toegepast op rijen van drie jaar oud
5. Hyperparameters getuned op hetzelfde venster als de eindscore

Nummer vier is de sluwste en de lastigste om te repareren, omdat vrijwel geen ERP een schone historie van artikelstamwijzigingen bijhoudt. Als een SKU in 2024 van categorie is gewisseld en de trainingsdata labelt alle vier jaren met de categorie van 2026, heeft het model informatie die het echte systeem nooit zal hebben.

De audittest is mechanisch: zet een afkapdatum vast, regenereer elke feature met uitsluitend data die daarvóór getimestampt is, scoor opnieuw. In dit voorbeeld is dat de oefening die 19% verandert in iets dat dichter bij 24% ligt, en daar begint de eerlijke versie van de stuurgroepslide. Dezelfde discipline geldt voor elke pilot waarvan de gerapporteerde score uit een notebook komt, een thema dat ik heb uitgewerkt voor [extractiepilots die 98% rapporteren](/blog/document-extraction-poc-audit).

## 20% te laag en 20% te hoog zijn niet dezelfde fout

Dit is het deel dat supply chain-mensen meteen snappen en dat datateams vaak overslaan. Voorspel te laag op een snellopend C-deel en je verliest een order, misschien een klant, misschien een lijnstop bij de klant. Voorspel te hoog en je draagt voorraad, legt werkkapitaal vast en schrijft uiteindelijk langzaamlopers af. Die kosten verschillen een factor vijf of meer, afhankelijk van het artikel, en ze verschillen *per artikel*.

Een puntvoorspelling die is getuned om MAPE te minimaliseren bevat daar niets van. Erger: MAPE is zelf asymmetrisch begrensd. Een voorspelling die te laag is kan op die observatie nooit boven 100% fout uitkomen, een voorspelling die te hoog is wel. Optimaliseren daarop duwt het model systematisch naar beneden, precies de richting die nee-verkopen veroorzaakt.

Wat ik in plaats daarvan wil zien, voordat een model besteladvies gaat sturen:

- Kwantielvoorspellingen in plaats van één punt. De inkoopbeslissing heeft een servicelevel nodig, dus het model moet het kwantiel uitgeven dat bij dat servicelevel hoort.
- Een expliciete kostenverhouding tussen te weinig en te veel per artikelgroep, al is het een grove schatting van de ops lead. Een critical ratio van 0,9 voor A-artikelen en 0,6 voor langzaamlopers verandert de orders meer dan twee procentpunt extra accuracy ooit zal doen.
- Backtestresultaten uitgesplitst naar ABC-klasse en naar vraagpatroon, met intermitterende artikelen apart geëvalueerd. MAPE op een artikel dat twee stuks per maand verkoopt is ruis.
- Gemeten bias over een gesimuleerd kwartaal, met minimale besteleenheden en levertijden toegepast, zodat je het cumulatieve effect ziet en niet het weekeffect.

## Wat "klaar om besteladvies te sturen" moet betekenen

Aan het eind van een auditweek wil ik een go/no-go die specifiek is over wat het model mag aanraken. De nuttige vorm is een getrapt schrijfpad, geen schakelaar.

Fase één: het model stelt voor, de planner keurt elke regel goed, en elke correctie wordt gelogd met een redencode. Die log is de evalset die je nog niet hebt. Na zes weken weet je welke artikelgroepen de planner nooit corrigeert en welke altijd.

Fase twee: automatische vrijgave binnen afgebakende condities. A-artikelen met minstens 18 maanden historie, geen lopende actie, orderwaarde onder een grens die de ops lead bepaalt, forecast binnen een tolerantieband rond het voortschrijdend gemiddelde. Al het andere gaat naar een mens. Die grenzen komen uit de data van fase één, niet uit een workshop.

Fase drie is wat het bewijs uit fase twee toestaat, en die dekt misschien nooit de long tail. Dat is een redelijke uitkomst. De planner was altijd het juiste instrument voor die 400 artikelen waar oordeel het van historie wint.

Daarnaast heeft een forecastmodel de plumbing nodig die nooit wordt gedemonstreerd: een feature pipeline die op schema tegen het live ERP draait, een hertrainingscadans met een herspeelbare backtest in CI, monitoring op forecastbias per artikelgroep in plaats van globale accuracy, en een alert wanneer de inputdistributie verschuift omdat iemand een producthiërarchie heeft omgenummerd. De eigenaarschapsvraag daarachter is dezelfde die ik beschreef in [van demo naar productie vóór het budgetgesprek](/blog/ai-demo-to-production-audit).

## Waar de override zit zodra de pilot live staat

Het 90-dagenplan dat uit de audit komt moet een persoon noemen, geen proces. Iemand is eigenaar van de beslissing om automatische vrijgave te pauzeren, en die iemand heeft een knop nodig die op vrijdagmiddag werkt zonder deployment. In de praktijk is dat een feature flag per artikelgroep, in handen van de planningslead, met de voorstellen van het model nog steeds zichtbaar, zodat de terugval "handmatig goedkeuren" is en niet "terug naar het spreadsheet".

Schrijf de drie condities op die een pauze triggeren voordat je live gaat: cumulatieve bias boven een vastgestelde drempel over vier weken, servicelevel onder target op automatisch vrijgegeven regels, of elke week waarin de datapipeline faalde en de forecast op verouderde input liep. Als niemand die in één zin kan uitspreken, is de pilot niet klaar, ongeacht de accuracy.

Een POC Audit is een sprint van één week voor precies deze beslissing: het evaluatieharnas herbouwen, de backtest testen op leakage, promoties en cold-start-artikelen, de asymmetrie quantificeren, en een 90-dagenplan teruggeven met een eigenaar voor de override. Hoe die opdracht is afgebakend staat op de [servicepagina](/services), en als je een forecastpilot richting een go/no-go hebt staan, [neem contact op](/contact) en we kijken eerst naar de backtest.
