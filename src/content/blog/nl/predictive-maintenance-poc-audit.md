---
title: "Predictive Maintenance Audit: Waarom Eén Vangst Niets Bewijst"
description: "Een predictive maintenance audit toont waarom elf dagen waarschuwing geen bewijs is voor vlootbrede uitrol. Lead time, censurering en capaciteit eerst."
published: "2026-12-26"
tags: ["predictive maintenance", "onderhoud", "sensor data", "POC audit", "asset management"]
ogImage: "/images/blog/predictive-maintenance-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
De pilotdeck komt binnen met één slide die iedereen onthoudt: het trillingsmodel markeerde een lager op transportband 3, onderhoud opende hem elf dagen later, en de binnenring vertoonde al pitting. Elf dagen waarschuwing. De directie leest dat als bewijs en vraagt wat het kost om de andere 240 assets van sensoren te voorzien.

Die slide is echt bewijs van iets. Alleen niet van datgene waarvoor hij wordt gebruikt. Een **predictive maintenance audit** bestaat omdat één bevestigde vangst je vertelt dat het model op één assetklasse één signaal van één ruisvloer kan scheiden, en vrijwel niets zegt over wat datzelfde model doet over een vloot met gemengde belastingsprofielen, een onderhoudskalender die storingen blijft onderbreken, en een werkvoorbereiding die misschien vier extra werkorders per week aankan.

Hieronder staat de volgorde waarin ik een predictive maintenance pilot doorloop als een klant een demo en een uitrolbudgetaanvraag in dezelfde mailthread heeft staan. Het is een reeks, geen afvinklijst, omdat elke stap verandert wat de volgende betekent.

## De slide zegt elf dagen. Begin met de vraag wat de sensor verder zag

Eerste vraag, vóór welke metric dan ook: hoeveel assets waren geïnstrumenteerd, hoe lang, en hoeveel echte storingen vielen er in dat venster? Industriële pilots komen bijna altijd tekort in de noemer. Een pilot van zes maanden op 15 pompen in een fabriek waar een pomp ruwweg eens per vier jaar faalt, levert je met geluk een handvol storingsevents, en heel goed mogelijk twee. Een model dat op twee positieve voorbeelden is geëvalueerd heeft een precision en recall die rekenkundig kloppen en praktisch niets betekenen.

Dus ik vraag de ruwe eventlijst op in plaats van de samenvatting. Bij elk gemarkeerd event wil ik de bijbehorende werkorder zien, de bevinding van de monteur, en de tijd tussen alert en ingreep. Bij elke storing in het onderhoudssysteem binnen het pilotvenster wil ik weten of het model hem markeerde, stil bleef, of hem zó ver van tevoren markeerde dat niemand er iets mee deed. Die derde categorie is waar de interessante bevindingen zitten, en pilotrapportages scheiden hem zelden van een schone hit.

De vangst van elf dagen overleeft dit meestal. Wat doorgaans niet overleeft, is de impliciete claim dat elf dagen typisch is. Lead time op één event is een steekproef van één uit een verdeling die niemand in kaart heeft gebracht.

## Wat een predictive maintenance audit meet dat pilot-precision nooit laat zien

Een pilotrapport geeft je precision, recall, soms een F1-score, af en toe een nette ROC-curve. Die vouwen allemaal een tijdreeksprobleem dicht tot een classificatieprobleem, en gooien daarmee precies de twee dimensies weg die bepalen of de uitrol werkt: wanneer het alert afging ten opzichte van de storing, en wat de operatie met die timing had kunnen doen.

![Predictive Maintenance Audit: Waarom Eén Vangst Niets Bewijst](/images/blog/predictive-maintenance-poc-audit/1.jpg)

De audit vervangt het getalletje door een lead time-verdeling. Zet voor elke true positive het interval uit tussen het eerste alert en de storing (of de ingreep die hem vóór was). Meestal krijg je iets breeds en lelijks: een cluster rond de twee tot vier dagen, een lange staart voorbij de drie weken, en een paar alerts die zes uur vóór een stilstand afgingen. Het gemiddelde van die verdeling is geen bruikbare planningsinput. Het tiende percentiel wel, want dat is de lead time die je in een slechte week daadwerkelijk krijgt.

Dezelfde herstructurering geldt voor de negatieven. "False positive" is één bak in een pilotrapport en in werkelijkheid minstens drie: het model zag echte degradatie die zichzelf herstelde, het model zag een procesverandering (ander product, andere toevoersnelheid, een reinigingscyclus) en las die als schade, of het model zag sensorruis. Die hebben verschillende oplossingen. Als je ze op één hoop gooit, is je fixlijst giswerk. Dit is dezelfde faalmodus waar ik in andere verticals over blijf schrijven, waarin de hoofdmetric van een pilot de structuur eronder verbergt, en het antwoord altijd is: eerst ontleden, dan optimaliseren.

## Lead time-economie: het gat tussen gedetecteerd en handelbaar

Een detectie is waard wat de operatie kan doen met de tijd die hij koopt. De volgende stap is dus het afzetten van lead time tegen de echte beperkingen op handelen.

Drie getallen komen van de planningskant, niet van de datasciencekant:

- **Levertijd van onderdelen.** Is het vervangingslager een voorraadartikel, dan uren. Is het een tandwielkast met twaalf weken levertijd bij een Duitse leverancier, dan moet je model een kwartaal vooruit degradatie detecteren om nog iets te veranderen, en geen enkel trillingsmodel doet dat betrouwbaar.
- **Beschikbaarheid van monteurs.** Kan het werk binnen de eerstvolgende geplande stop worden ingepland, of betekent handelen op het alert een ongeplande stilstand? Gaat de asset alleen open tijdens de augustusstop, dan zijn een detectie in maart en een detectie in juli precies evenveel waard.
- **Minimale ingreepduur.** De tijd tussen het besluit om in te grijpen en de asset weer in bedrijf, inclusief werkvergunningen, lockout en eventuele herplanning van productie.

Zet die bij elkaar en je krijgt een handelbaarheidsdrempel: de minimale lead time waaronder een alert geen enkele operationele verandering oplevert. Ik heb gevallen gezien waarin die drempel bóven het grootste deel van de modelverdeling ligt, wat betekent dat het model technisch goed en commercieel irrelevant is voor die assetklasse. Dat is op zichzelf al een week audit waard, omdat het de uitrol verlegt naar de assets waar de economie klopt in plaats van de assets waar de sensoren het makkelijkst te monteren waren.

Het herformuleert ook de modeldoelstelling. Ligt de handelbaarheidsdrempel op tien dagen, dan wil je niet het model dat de totale recall maximaliseert. Je wilt het model dat recall maximaliseert bij tien dagen lead time of meer, en slechtere prestaties accepteert op de korte-horizondetecties waar niemand iets mee kan. Dat is een ander trainingsdoel, een andere drempelwaarde, en vaak een andere featureset.

## Gecensureerde data: de storingen die je pilot nooit heeft gezien

Hier zit het structurele probleem dat industriële onderhoudsmodellen anders maakt dan het classificatiewerk dat ik audit bij [fraudedetectie](/blog/ai-fraud-detection-poc-audit) of [vraagvoorspelling](/blog/demand-forecasting-poc-audit). Je historische data bevat de storingen niet. Het bevat het onderhoud.

Preventieve onderhoudsprogramma's bestaan juist om te voorkomen dat componenten de storing bereiken. Train je dus op vijf jaar sensorhistorie en werkorders, dan eindigen de meeste degradatietrajecten in een geplande vervanging, niet in een breuk. De component zou waarschijnlijk ergens in de komende negen maanden zijn bezweken. Hij werd vervangen in maand vier. Je hebt geen label voor wat er gebeurd zou zijn.

Dat is rechtscensurering, en het doet twee dingen met een pilot. Het krimpt de positieve klasse tot de storingen die door het onderhoudsnet glipten, en dat zijn per definitie de afwijkende: de vroege-levensduurstoringen, de storingen door een procesverstoring, de storingen op assets die uit het schema waren gevallen. Een model dat vooral daarop traint, leert de signatuur van een afwijkende storing in plaats van normale slijtage. En het blaast de schijnbare false positive rate op, omdat een alert op een component die vóór falen werd vervangen als fout wordt geteld, terwijl hij vroeg en correct kan zijn geweest.

Het auditwerk hier is weinig glamoureus en bestaat vooral uit reconciliatie. Koppel het alertlog aan de werkorderhistorie en classificeer elke vervanging: was er een bevinding van daadwerkelijke degradatie, of ging het onderdeel eruit omdat het interval verlopen was? De aantekeningen van monteurs zijn de ground truth, en dat is meestal vrije tekst van wisselende kwaliteit. Waar die aantekeningen het ondersteunen, kun je vóórkomen storingen hergelabelen als gecensureerde positieven en de metrics opnieuw draaien. Het precision-getal beweegt vrijwel altijd. Soms genoeg omhoog om de business case te veranderen.

## Alarmmoeheid is eerst een bezettingsprobleem, daarna pas een modelprobleem

Neem de alertfrequentie per asset per maand uit de pilot en vermenigvuldig met de vloot. Die vermenigvuldiging is het meest voorspellende dat er in de audit gebeurt, en niemand doet hem vóór de uitrolvergadering.

Een pilot op één alert per asset per maand over 15 assets levert 15 alerts per maand, en die leest één reliability engineer met belangstelling. Diezelfde frequentie over 240 assets is acht alerts per werkdag. Elk daarvan vraagt triage: trend ophalen, procescontext checken, besluiten of er een werkorder uit volgt. Reken op een kwartier als het antwoord voor de hand ligt en een uur als dat niet zo is. Dat is ergens tussen een halve en een hele fte aan triagewerk, en die staat in geen enkel uitrolbudget dat ik heb beoordeeld.

Wat er in plaats daarvan gebeurt, is voorspelbaar. Niemand bezet het, de alerts stapelen zich op, de wachtrij wordt genegeerd, en binnen vier maanden negeert het team ook het alert dat ertoe deed. Het model ging niet achteruit. De responscapaciteit is nooit gedimensioneerd.

Dus stelt de audit de onderhoudsmanager een directe vraag: hoeveel extra werkorders per week kan je planningsproces opnemen zonder dat er iets anders uitvalt? Dat getal bepaalt het alertbudget, en het alertbudget bepaalt de drempelwaarde. Terugrekenen van bezetting naar drempel is het omgekeerde van hoe pilots worden afgesteld, en het is de juiste richting.

## Sensordrift en het herkalibratieschema dat niemand in de SOW zette

Pilotsensoren zijn nieuw, zorgvuldig geïnstalleerd, vaak door de leverancier, en soms wekelijks gecontroleerd door iemand die het kan schelen. Niets daarvan houdt stand op vlootschaal.

Versnellingsopnemers lopen los. Thermokoppels driften. Stroomtangen krijgen een tik tijdens ander onderhoud en worden op de verkeerde fase teruggezet. Waar pilots bestaande SCADA-tags gebruiken, worden die tags hernoemd tijdens een upgrade van het besturingssysteem en blijft de feature-pipeline getallen produceren die niet meer zijn wat ze beweren te zijn. Sensor data drift van dit type is geen modelprobleem, en het verschijnt in modelmetrics alleen als een geleidelijke toename van false positives waar het model de schuld van krijgt.

Twee dingen horen in het uitrolplan en ontbreken in de meeste. Ten eerste een datakwaliteitslaag die vóór de inferentie draait: bereikcontroles, detectie van vastgelopen signalen, consistentie tussen sensoren, en een regel dat een asset met falende datakwaliteit "geen dekking" rapporteert in plaats van "geen alert". Het verschil tussen die twee toestanden is enorm belangrijk voor iedereen die op het systeem vertrouwt. Ten tweede een herkalibratie-interval met een eigenaar bij naam, en een mechanisme waarmee het model weet wanneer een sensor is aangeraakt. Een lagervervanging reset de baseline. Draagt het model de oude baseline mee, dan leveren de eerste weken na elke ingreep ruis op.

## Wat "klaar voor vlootbrede uitrol" werkelijk vereist

De poort die ik zou neerzetten vóór financiering van de volledige installatie heeft vijf onderdelen, en de pilot zoals opgeleverd haalt er meestal één:

1. Een lead time-verdeling met minstens het tiende percentiel gerapporteerd, per assetklasse, niet één hoofdgetal.
2. Een vastgelegde handelbaarheidsdrempel uit onderdelen-, bezettings- en stopbeperkingen, met een modeldrempel die daarop is afgesteld.
3. Een censureringsreconciliatie: welk deel van de trainingstrajecten eindigde in preventieve vervanging, en gecorrigeerde metrics na hergelabeling waar de monteursnotities dat toelaten.
4. Een geprojecteerd vlootalertvolume afgezet tegen de door het onderhoudsteam zelf genoemde weekcapaciteit, met het triagewerk benoemd als rol.
5. Een datakwaliteits- en herkalibratieplan met eigenaren en intervallen, plus een expliciete "geen dekking"-toestand.

Niets daarvan vraagt om het herbouwen van het model. Het meeste is meten en afstemmen tegen administratie die het bedrijf al heeft, en daarom past het in een week en is het de moeite waard vóór de investeringsaanvraag in plaats van erna. Wil je een deel eerst zelf doen, dan dekt de [zelfauditchecklist](/blog/ai-poc-self-audit-checklist) de generieke onderdelen, en helpt het [prioriteitenkader](/blog/ai-poc-audit-priority-framework) om te rangschikken wat je vindt.

Een POC-audit van één week is precies voor dit beslismoment gebouwd: ik meet de lead time-verdeling van de pilot, het aandeel gecensureerde storingen en het geprojecteerde vlootalertvolume tegen jullie onderhoudscapaciteit, en lever een geprioriteerde punchlist op plus een 90-dagenplan richting productie. De scope en wat eronder valt staan op de [dienstenpagina](/services), en heb je een pilotdeck en een uitrolbedrag die nog niet met elkaar kloppen, [neem dan contact op](/contact).
