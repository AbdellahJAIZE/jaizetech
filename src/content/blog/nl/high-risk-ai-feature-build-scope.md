---
title: "Hoogrisico AI-feature bouwen: wat Annex III echt kost"
description: "Een hoogrisico AI-feature bouwen vraagt logging, toezicht en documentatie vanaf dag één. Zo zie je of een offerte dat inprijst of verzwijgt."
published: "2026-12-26"
tags: ["AI Act", "hoogrisico AI", "compliance", "softwarearchitectuur", "AI-feature bouwen"]
ogImage: "/images/blog/high-risk-ai-feature-build-scope/cover.jpg"
primaryService: "ai-features"
---
De augustusdeadline van 2026 voor hoogrisicosystemen uit Annex III is gepasseerd, en de meeste build-offertes die ik voorbij zie komen voor cv-screeners, kredietscoring-features en biometrische checks zijn nog steeds geprijsd alsof ze in 2024 zijn geschreven. Dezelfde zeven lagen, dezelfde zes tot twaalf weken, hetzelfde architectuurplaatje. De verplichtingen worden behandeld als een werkstroom die náást de build loopt, meestal eigendom van iemand bij legal die "voor livegang nog even reviewt".

Die volgorde is de fout. Een **hoogrisico AI-feature bouwen** onder de AI Act is geen normale build plus een compliancereview. De loggingarchitectuur, de interface voor menselijk toezicht en de technische documentatie zijn dragende onderdelen van het systeem, en die kun je niet achteraf inbouwen zonder je datamodel en je UI te herschrijven. Staan ze niet op dag één in de scope, dan komen ze in maand vier terug als verbouwing.

Hieronder staat het verschil: wat de verplichtingen daadwerkelijk afdwingen in de engineering, hoe dat zich verhoudt tot een normale build van zes weken, en hoe je aan een offerte ziet of een leverancier het heeft ingeprijsd of stilzwijgend heeft aangenomen dat iemand anders het wel doet.

## De deadline viel in augustus. De scope liep niet mee

Er gebeurden twee dingen tegelijk. Per 2 augustus 2026 werden de hoogrisicoverplichtingen uit Annex III van toepassing, en de markt voor AI-feature builds bleef draaien op scopesjablonen uit de tijd vóór de verordening. Het resultaat zijn offertes waarin "EU AI Act compliance" als één regel staat, soms met een week eraan gehangen, soms weggestopt in "documentatie en overdracht".

Een week documentatie is niet wat artikel 11 vraagt. En een beleids-PDF is niet wat artikel 14 vraagt. De verplichtingen die een engineeringteam het hardst raken:

- **Registratie van logs (artikel 12):** het systeem moet gedurende zijn levensduur automatisch gebeurtenissen loggen, op een granulariteit waarmee te herleiden is hoe een bepaalde output tot stand kwam.
- **Menselijk toezicht (artikel 14):** het systeem moet zo ontworpen zijn dat een mens de output kan begrijpen, correct kan interpreteren, kan besluiten die niet te gebruiken, en kan ingrijpen of stoppen.
- **Technische documentatie (artikel 11, bijlage IV):** een vastgelegde set documentatie over ontwerp, data, prestaties en risicobeheersing, die moet bestaan vóórdat het systeem in de handel wordt gebracht.
- **Nauwkeurigheid, robuustheid en cyberbeveiliging (artikel 15):** verklaarde prestatieniveaus, gemeten en onderbouwd, niet "het leek prima in de UAT".

Lees dat als eisen aan draaiende software in plaats van als opleverstukken voor een ordner, en de build verandert van vorm. Mijn [EU AI Act-checklist voor Nederlandse softwareteams](/blog/eu-ai-act-checklist-dutch-software-teams) gaat over de vraag of je überhaupt in scope valt. Dit stuk gaat ervan uit dat je dat al weet, en dat de kickoff volgende week staat.

## Hoogrisico AI-feature bouwen verandert de architectuur, niet de papierwinkel

De concrete verschuiving zit hier. In een normale AI-feature is de output van het model het product. In een hoogrisicofeature is de output plús het reconstrueerbare verhaal van hoe die tot stand kwam het product. Die tweede helft is een architectuurbelofte, en raakt opslag, schemaontwerp, bewaartermijnen, toegangsbeheer en de UI.

![Hoogrisico AI-feature bouwen: wat Annex III echt kost](/images/blog/high-risk-ai-feature-build-scope/1.jpg)

Neem een cv-screeningfeature die kandidaten scoort tegen een functie. De normale build slaat de score op, misschien de modelrespons, en een timestamp. De Annex III-versie moet achttien maanden later voor één met naam genoemde kandidaat kunnen antwoorden: welke modelversie dit produceerde, welke promptversie, welke opgehaalde documenten of features eraan ten grondslag lagen, wat de scoredrempels die dag waren, wie de output zag, wat de mens besloot, en of die het advies volgde of oversloeg. Is een van die dingen nergens een kolom, dan kun je het achteraf niet produceren. Logs die niet geschreven zijn, ontstaan niet alsnog omdat een toezichthouder erom vraagt.

Hetzelfde geldt voor een kredietbeslissingsfeature waarvan het scorebeleid maandelijks wijzigt, of voor een biometrische verificatiestap waarbij de matchdrempel in de loop van de tijd wordt bijgesteld. Waar een toezichthouder of een klager naar vraagt is altijd de staat van het systeem op het moment van de beslissing, en vrijwel geen enkele standaardarchitectuur legt die staat vast. Ze legt de huidige staat vast.

Daarom behandel ik dit als een [architectuurbeslissing](/blog/ai-feature-architecture-decisions) en niet als een compliancetaak. Geversioneerde configuratie, onveranderlijke beslissingsrecords en een scherpe grens tussen "de output van het model" en "het besluit van de organisatie" zijn ontwerpkeuzes die je in week één maakt of in week twintig betaalt.

## Logging en traceerbaarheid ontwerp je, je schroeft ze er niet na livegang op

De meeste teams hebben al applicatielogs. Dat is geen registratielaag. Applicatielogs zijn geoptimaliseerd voor debuggen: hoog volume, korte bewaartermijn, vrije tekst, geroteerd, en meestal in een systeem waarin niemand kan aantonen dat er niets in is aangepast. Een registratielaag onder artikel 12 heeft ongeveer de omgekeerde eigenschappen.

Wat ik hiervoor in de praktijk bouw:

- **Een beslissingsrecord-tabel, append-only.** Eén rij per inferentie die meeweegt in een besluit over een persoon. Onveranderlijk, met een eigen bewaarbeleid, los van de operationele database zodat een productmigratie hem niet stilletjes kan hervormen.
- **Versieverwijzingen, geen kopieën.** Elke rij verwijst naar een modelversie, promptversie, feature-set- of retrieval-indexversie, beleids- of drempelversie. Die versies staan in eigen tabellen, zodat je de exacte configuratie kunt reconstrueren zonder een megabyte per beslissing op te slaan.
- **Input-fingerprints.** Hashes van de inputs plus een verwijzing naar waar de brondocumenten stonden, in plaats van persoonsgegevens integraal te dupliceren naar een tweede store. Dit is precies het punt waar artikel 12 en de AVG aan elkaar trekken, en het in beide richtingen fout doen is duur. Over de algemene vorm hiervan schreef ik eerder in [waarom AI audit trails geen bewijs zijn](/blog/ai-audit-trail-production-logging).
- **Gebeurtenissen van menselijk handelen.** Bekeken, overruled, geëscaleerd, bevestigd, door wie, wanneer. Zonder die events is de toezichtverplichting niet aantoonbaar, zelfs als een mens er echt naar heeft gekeken.

Begroot dit eerlijk: voor een systeem van enige reële complexiteit is dit één tot twee weken engineering, plus een herschrijving van elk write-pad dat een beslissing raakt. Die herschrijving is het deel dat je niet kunt uitstellen. Onveranderlijke beslissingsrecords toevoegen aan een live systeem na zes maanden betekent data terugvullen die je nooit hebt vastgelegd, en dat kan niet. Je houdt dus een traceerbaarheidsgat over dat begint bij livegang en eindigt op het moment dat je het opmerkte.

## Menselijk toezicht is een UI-beslissing, geen voetnoot in een beleidsstuk

De fout die ik het vaakst zie is een build die op papier aan toezicht voldoet en het in de interface om zeep helpt. Een recruiter ziet een gerangschikte lijst met een score van 82 en een groene badge. Er ligt beleid waarin staat dat een mens het eindoordeel velt. In de praktijk overruled niemand een 82, want de UI geeft hem niets om het mee oneens te zijn.

Een **human oversight AI feature** moet het oneens zijn mogelijk en goedkoop maken. Dat betekent specifieke schermen die een normale build niet heeft:

- De output naast het bewijs waaruit die is afgeleid, op veldniveau, niet als samenvattende alinea. Zegt het model dat de kandidaat het vereiste certificaat mist, dan moet de beoordelaar het stuk cv zien dat het model heeft gelezen.
- Een expliciete beslisstap die losstaat van de modeloutput, waarin de mens zijn eigen conclusie vastlegt. Is het enige artefact de score van het model, dan zet de mens een stempel en laat de log dat ook zien.
- Een zichtbare confidence- of onthoudingsstatus, met een route die cases met lage confidence naar een andere beoordelaar stuurt in plaats van naar dezelfde persoon die er die dag tweehonderd verwerkt.
- Een override die één klik kost en om een reden vraagt, met die reden opgeslagen als gestructureerde data. Overrulepercentages per beoordelaar zijn het bruikbaarste signaal om te zien of het toezicht echt is.
- Een stopknop. Iemand, met naam, moet de feature kunnen uitzetten voor een segment of helemaal, zonder deploy.

Dat zijn vier tot zes schermen met eigen statussen, validatie en rechten. In offertetermen komt dat bovenop de [UI-scope](/blog/ai-feature-build-ui-scope) die de leverancier al voor het happy path had geprijsd. Het is ook het deel dat inkopers het vaakst wegstrepen om het bedrag te drukken, omdat het niet op AI-werk lijkt. Het is de verplichting met de grootste juridische blootstelling en de minst zichtbare kostprijs.

## De technische documentatie die er móét zijn vóór je code schrijft

Documentatie onder bijlage IV wordt meestal behandeld als schrijfklus voor de laatste week. Probeer hem dan te schrijven en je ontdekt dat hij vragen stelt waarvan de antwoorden in week één bepaald hadden moeten worden: het beoogde doel en de bekende beperkingen, de databronnen en hun herkomst, de ontwerpkeuzes en het waarom, de prestatiemetrieken en de verklaarde drempels, de risicobeheersmaatregelen en hoe die getest worden, de toezichtmaatregelen zoals ze geïmplementeerd zijn.

**AI Act technische documentatie** aan het eind schrijven betekent dat je ofwel een rationale verzint voor keuzes die achteloos zijn gemaakt, ofwel ontdekt dat een keuze uit week twee onverdedigbaar is en teruggedraaid moet worden. De enige verstandige aanpak is hem incrementeel produceren als ontwerpdocument dat uitgroeit tot het technisch dossier, bijgewerkt bij elke mijlpaal, met prestatieclaims die uit het eval-harnas rollen in plaats van met de hand ingetikt.

Wat impliceert dat er een eval-harnas is, met verklaarde metrieken, gemeten op een dataset waarvan je de samenstelling kunt beschrijven, en opnieuw gedraaid bij elke model- en promptwijziging. Voor hoogrisicosystemen is dat harnas geen optionele tooling. Het is de bewijsbasis voor je nauwkeurigheidsclaims onder artikel 15, en het moet continu draaien, niet eenmalig. De [continuous eval loop](/blog/llm-evaluation-production-continuous-eval) is waar die cijfers vandaan komen.

## Een uitgewerkte scope: wat een normale build van zes weken wordt onder Annex III

Neem een hypothetische build die ik bewust klein houd: een documentgebaseerde acceptatiescreener voor een verzekeraar, één modelaanroep per aanvraag, één beoordelaarsrol, één integratie. Als normale featurebuild is zes weken redelijk: dataleidingwerk, retrieval, prompt- en evalwerk, één beoordelaarsscherm, deploy, overdracht.

Onder Annex III wordt diezelfde feature:

- Beslissingsrecordlaag en versieregisters, inclusief het herbouwen van de write-paden: **1 tot 2 weken**
- Toezichtschermen voorbij het happy path (bewijsweergave, expliciete beslisstap, override met redenen, routering van lage-confidencegevallen, kill switch): **2 tot 3 weken**
- Eval-harnas dat verklaarde nauwkeurigheids- en robuustheidscijfers oplevert, plus adversarial en subgroeptesten: **1 tot 2 weken**
- Technisch dossier dat meeloopt met de build, met risicomanagementrecords en een logging- en bewaarontwerp dat met legal is afgestemd: verspreid over de build, ruwweg **1 week** geconcentreerd werk
- Haken voor post-market monitoring: drift- en overruledashboards, incidentpad: **0,5 tot 1 week**

Zes weken wordt elf tot vijftien. Dat is geen toeslag, het is een ander systeem met een groter oppervlak. Een leverancier die jouw Annex III-feature voor dezelfde doorlooptijd offreert als een normale, heeft ofwel de verplichtingen niet gelezen, ofwel is van plan het gat bij jou te laten. Leg het naast de [zeven lagen die elke offerte verzwijgt](/blog/full-ai-feature-build-scope-cost) en je ziet welke lagen stilletjes zijn gesneuveld.

Voor wie dit in een verzekeringscontext herkent: de meetproblemen achter zo'n screener zitten dieper dan de scope, en daar ging mijn stuk over [AI-verzekeringsacceptatie en wat AUC je niet vertelt](/blog/insurance-underwriting-ai-poc-audit) over.

## Drie vragen voor je eigen team, vóór de kickoff

Voor je een leverancier ook maar iets vraagt, haal eerst intern antwoorden op. Deze drie leggen bloot of er überhaupt over een **Annex III compliance build** is nagedacht.

1. **Wat kunnen we voor een besluit van vandaag over achttien maanden precies reconstrueren, veld voor veld?** Zit in het antwoord "dan moeten we even in de logs kijken", dan heb je geen registratielaag.
2. **Wat ziet de beoordelaar, en wat kan die ermee?** Schets het scherm. Is het een score en een accepteerknop, dan faalt de toezichtverplichting, ongeacht wat het beleidsdocument zegt.
3. **Wie is eigenaar van het technisch dossier, en bestaat het als levend document?** Staat het gepland voor de laatste sprint, zet het dan naar week één of accepteer dat late bevindingen rework afdwingen.

En een vierde, voor de leverancier: vraag welke onderdelen van bijlage IV zij produceren en welke zij van jou verwachten. Dat antwoord zegt meer over de vraag of ze er ooit een hebben opgeleverd dan welke case study dan ook.

Een **Full Build** is de plek waar dit correct geprijsd wordt, omdat compliance-by-design in week één in de architectuur zit in plaats van achteraf te worden ingebouwd nadat een audit het signaleert. Zes tot twaalf weken voor een normale feature; langer wanneer Annex III van toepassing is, en dat zeg ik in de scope en niet na de kickoff. Wil je dit goed gescopet hebben voor je groen licht geeft, kijk dan bij [services](/services) of [neem contact op](/contact).
