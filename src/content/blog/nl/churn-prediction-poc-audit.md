---
title: "Churn predictie audit: waarom 3,2x lift niets bewijst"
description: "Een churn predictie audit toont vaak dat lift geen causaliteit is. Zo voorkom je dat retentiebudget naar een onbewezen score gaat."
published: "2026-12-26"
tags: ["churn predictie audit", "customer retention", "causal inference", "SaaS", "machine learning"]
ogImage: "/images/blog/churn-prediction-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Een churn model pilot landt op je bureau met één getal eraan vast: 3,2x lift in het topdeciel. Tien procent van het klantenbestand, drie keer zo vaak opzeggend als het gemiddelde account, AUC ergens rond de 0,81. De backtest houdt stand over twee kwartalen held-out data. Het advies in de deck: stuur het retentiebudget vanaf volgende maand naar dat topdeciel.

Dat getal klopt meestal gewoon. Alleen meet het iets anders dan waar het budget op wordt uitgegeven. De meest voorkomende bevinding in een **churn predictie audit** gaat niet over te rooskleurig opgeschreven accuracy, maar over iets dat daar nog voor ligt: niemand heeft gecontroleerd of een interventie die op die score afgaat ook maar iets verandert, en de pilot is nooit zo opgezet dat hij dat zou kunnen aantonen.

Hieronder het patroon zoals ik het blijf tegenkomen bij klassieke-ML pilots bij Nederlandse SaaS- en abonnementsbedrijven, plus de handvol checks die een score die financiering verdient scheiden van een score die je beter even parkeert.

## Een lift van 3,2x, en een save rate die niemand mat

Lift beantwoordt één vraag: als ik klanten rangschik op deze score, hoe geconcentreerd zit opzegging dan aan de bovenkant? Dat is een rangschikkingsmetriek over een vaste uitkomst, en daarmee draagt hij geen enkele informatie over de vraag of die uitkomst te bewegen valt. Het retentiebudget wordt ondertussen volledig toegezegd op de aanname dat hij dat is.

De uplift-modelling literatuur knipt het klantenbestand al twintig jaar in vier groepen, en de namen zijn onelegant maar precies. Persuadables blijven als je ingrijpt en vertrekken als je niets doet. Sure things blijven hoe dan ook. Lost causes vertrekken hoe dan ook. Sleeping dogs blijven als je ze met rust laat en vertrekken zodra je ze eraan herinnert dat opzeggen bestaat. Een churn-classifier rangschikt op kans op vertrek, en die rangschikking kiepert lost causes en persuadables in hetzelfde deciel. Erger: hij beloont je stilletjes voor het vinden van lost causes, want dat is verreweg de makkelijkst voorspelbare groep. Hun gedrag is ondubbelzinnig. Ze loggen al zes weken niet meer in.

De eerlijke vertaling van 3,2x lift luidt dus: dit model is goed in het aanwijzen van mensen die vertrekken. Of het ook goed is in het aanwijzen van mensen die je kunt houden, is een andere vraag met een andere metriek, en in de meeste pilots die ik zie bestaat die metriek nergens in de repository.

## Twee labels die één score dragen

Het label in de trainingsdata heet meestal iets als `churned_within_90d`. De beslissing die de business wil nemen is "wie krijgt een retentieaanbod". Dat zijn verschillende targets, en het door elkaar halen daarvan vormt de structurele fout onder vrijwel elke teleurstellende uitrol van retention campaign AI.

![Churn predictie audit: waarom 3,2x lift niets bewijst](/images/blog/churn-prediction-poc-audit/1.jpg)

Om dat tweede target fatsoenlijk te modelleren heb je naast de uitkomst ook een behandelindicator nodig. De estimand is een conditional average treatment effect: wat is voor déze klant het verschil in opzegkans tussen wel en niet benaderd worden? Een causal inference churn model schat dat verschil rechtstreeks, meestal met een twee-modellen- of T-learner-opzet, geëvalueerd op een Qini-curve in plaats van een ROC. Daarvoor is data nodig waarin sommige risicoklanten zijn behandeld en vergelijkbare andere niet, bij voorkeur op basis van randomisatie en niet op het onderbuikgevoel van een CSM.

De meeste pilots hebben daar niets van. Het data science team kreeg een export met klantfeatures en een churn-vlag, en bouwde de beste classifier die de data toeliet. Gegeven die opdracht was dat een verstandige keuze. Het retentieteam leeft intussen in de overtuiging iets anders te hebben besteld. Dezelfde kloof duikt om andere redenen op in andere voorspelpilots, en ik schreef eerder over [waarom een vraagvoorspelling POC-audit verder gaat dan de MAPE-score](/blog/demand-forecasting-poc-audit). Churn is het ene geval waarin het gat in het label zelf zit en niet in de metriek.

## De campagne van vorig kwartaal zit al in het label van dit kwartaal

Dit is het deel dat mensen verrast. Je historische churn-label is niet alleen door de natuur gegenereerd. Je eigen retentiebeleid heeft meegeschreven, en dat beleid was nooit willekeurig.

Als je customer success team accounts belt waarvan het gebruik terugloopt, en korting aanbiedt aan accounts die een facturatieticket openen, dan is elk account in je trainingsvenster behandeld volgens een beleid dat correleert met je features. Accounts met de sterkste churn-signalen kregen de meeste aandacht. Een deel daarvan is gered. Die staan in de data als `churned = 0` met alarmerende features, wat het model leert dat alarmerende features retentie voorspellen. Accounts waar niemand aan toe kwam staan als `churned = 1`. Je model leert voor een deel de bezetting van je CS-team.

Dat snijdt twee kanten op, afhankelijk van hoe effectief het oude beleid was. Effectief beleid dempt het signaal: het model lijkt zwakker dan het onderliggende risico en de lift wordt onderschat. Ineffectief beleid dat juist op de slechtste accounts werd losgelaten blaast de schijnbare voorspelkracht van distress-features op, want de behandeling deed niets en de opzegging kwam toch. In beide gevallen speelt de backtest exact hetzelfde beleid opnieuw af dat de labels heeft voortgebracht, dus het getal houdt stand. Zodra je dat beleid verandert, en dat is precies de reden dat je het model uitrolt, beschrijft de relatie die je hebt gefit niet langer de wereld waarin je handelt.

De praktische check is goedkoop en vrijwel niemand voert hem uit. Je joint het retentie-touchlog aan het labelvenster en kijkt hoeveel van het label door een touch is gevormd:

sql
-- per account in het trainingsvenster:
--   was er een retentie-touch (belletje, aanbod, korting, CSM-escalatie)
--   tussen feature_cutoff en label_horizon?
-- vergelijk daarna modelgedrag op touched vs untouched cohort
SELECT touched, COUNT(*), AVG(churned), AVG(score)
FROM pilot_scores s
LEFT JOIN retention_touches t
  ON t.account_id = s.account_id
 AND t.touched_at BETWEEN s.feature_cutoff AND s.label_horizon
GROUP BY touched;

Laten de twee cohorten een wezenlijk andere score-naar-uitkomstrelatie zien, dan modelleert je pilot voor een deel de agenda van je CSM-team. Komt de join leeg terug omdat retentie-touches nooit met timestamp zijn gelogd, dan is dát de bevinding, en een veelvoorkomende. Op een CRM dat wel vastlegt dát er korting bestaat, maar niet wanneer die is aangeboden, aan wie, en of hij is afgeslagen, valt niets causaals te bouwen en al helemaal niets te valideren.

## De meeste topdeciel-signalen beschrijven een al genomen besluit

Kijk naar de feature importances in een doorsnee customer churn POC en bovenaan de lijst staan dingen als: dagen sinds laatste login, opgezegde seats, supporttickets in de afgelopen 30 dagen, een bezoek aan de prijzenpagina, een verzoek om een data-export, een ticket met het woord "opzeggen" erin.

Verschillende daarvan meten geen risico maar gevolg, omdat het besluit al is gevallen in een overleg waar jij niet bij zat. Een account dat om een volledige data-export vraagt weegt geen opties meer af en is aan het inpakken. Een ticket met de vraag hoe je tussentijds downgradet ligt stroomafwaarts van een budgetgesprek dat drie weken geleden is afgerond. Het model scoort deze accounts zelfverzekerd en correct, en precies daarom ziet de lift er goed uit. Datzelfde mechanisme zorgt ervoor dat een campagne gericht op die groep tegen bijna nul converteert.

Formeel is er geen sprake van leakage: de signalen treden echt op vóór het label. Wat lekt is handelingsruimte. De voorspelkracht komt uit het waarnemen van een toestand die al is uitgekristalliseerd, dus de voorspelling arriveert zonder dat er nog een beslissing aan vastzit. Diezelfde bril houd ik op bij scoringpilots in het algemeen, en de redenering ligt dicht bij wat ik eerder betoogde over [recommendatie-pilots en de kloof tussen offline ranking en gedrag na uitrol](/blog/recommendation-engine-poc-audit).

## Het reddingsvenster sluit eerder dan de score

Vraag wanneer de score de drempel passeert, afgezet tegen het moment waarop de klant nog te overtuigen was. In B2B-abonnementen valt het besluit meestal in een budgetronde, zes tot tien weken voor de verlengdatum, en het teruglopende gebruik volgt op dat besluit in plaats van eraan vooraf te gaan. Bij consumentenabonnementen kan dat venster een paar dagen zijn.

Een churn-model dat twee weken voor de opzegging afgaat rangschikt netjes en komt te laat. Ligt het bruikbare interventiemoment bij week min acht, dan moet het model scoren op features die in week min acht beschikbaar zijn, en dat betekent meestal dat je de distress-features moet laten vallen die de lift droegen. Teams willen dat experiment zelden draaien, want hertrainen met langere doorlooptijd en zonder late signalen brengt de topdeciel-lift doorgaans van zoiets als 3,2x naar een aanzienlijk minder indrukwekkend getal. Dat lagere getal is wel het getal waarop je kunt handelen.

## Wat een churn predictie audit test en een backtest nooit kan

Vijf dagen volstaan hiervoor, omdat de vragen structureel zijn en niet algoritmisch. In een week wil ik de labeldefinitie en zijn exacte tijdsgrenzen zien, de feature-timestamps ten opzichte van die grenzen, het retentie-touchlog gejoined aan allebei, en de economie van het überhaupt handelen op de score.

Dat laatste beslist meestal over het project. Neem een basis van 40.000 abonnees, een topdeciel van 4.000, een kwartaalopzegging van 19% in dat deciel, en een campagne waarvan je hoopt dat hij dat naar 16% brengt. Een absoluut verschil van 3 procentpunt aantonen bij gangbaar onderscheidend vermogen vraagt ruwweg 2.500 accounts per arm. Je hebt er 4.000 in het deciel. Het experiment dat zou bewijzen dat het model werkt verbruikt dus zo ongeveer de hele adresseerbare populatie voor een kwartaal, en alles wat kleiner is kan een werkende campagne niet van ruis onderscheiden. Dat vóór de lancering weten verandert wat je bouwt: je richt je op een smaller segment met een hogere basiskans waar het effect groter is, of je accepteert dat de eerste campagne het experiment ís en ontwerpt hem ook zo, met een echte onbehandelde holdout in plaats van een dashboard.

## Drie vragen voordat er budget aan de score hangt

Vraag het team dat de pilot bouwde: welk deel van de trainingslabels valt in accounts die tijdens het labelvenster een retentie-touch kregen, en gedraagt de score zich in beide cohorten hetzelfde? Twee: welke features in de top tien beschrijven een toestand die de klant nog kan terugdraaien, en hoe ziet de lift eruit als je de onomkeerbare eruit haalt? Drie: wat is de onbehandelde holdout in de eerste campagne, hoe groot is die, en welk effect kan hij werkelijk detecteren?

Komen de antwoorden terug als "we loggen touches niet", "dat hebben we niet gecheckt" en "een holdout stond niet in de planning", dan heb je geen fout model. Je hebt een onfalsifieerbaar model, en dat is voor budgetdoeleinden de slechtere van de twee posities.

Een [POC Audit](/services) van een week is waar ik deze draden uit elkaar trek: labelcontaminatie, feature-timing, behandellogs, en of de lift overeind blijft tegen een holdout die is ontworpen om een echte save rate te meten, voordat er verlengbudget aan de score wordt gekoppeld. Wil je eerst het bredere plaatje van wat die week dekt, dan loopt [de uitleg over de POC-audit](/blog/what-is-a-poc-audit) het format door, en de snelste start is [een kort gesprek over je pilot](/contact) en wat de backtest wel en niet heeft getest.
