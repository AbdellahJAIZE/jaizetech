---
title: "Meertalige AI-feature bouwen kost geen dagen, maar weken"
description: "Een meertalige AI-feature bouwen is geen vertaalklus maar een oordeelslaag: persona, evals en native QA verdubbelen de scope, niet de strings."
published: "2026-12-26"
tags: ["meertalige AI-feature", "AI-feature bouwen", "SaaS", "SOW", "productmanagement"]
ogImage: "/images/blog/multilingual-ai-feature-build-scope/cover.jpg"
primaryService: "ai-features"
---
"Nederlands en Engels erbij" is de goedkoopst klinkende regel in een AI-feature SOW en een van de duurste om echt op te leveren. Inkopers lezen het als een vertaalklus: de system prompt krijgt een tweede versie, de UI-strings gaan in een locale-bestand, klaar. Twee dagen werk, geplakt op een build van tien weken.

Die lezing klopt op een heel specifiek punt niet. Een **meertalige AI-feature bouwen** betekent niet dat je een vertaallaag dupliceert, maar dat je een oordeelslaag dupliceert. De prompt is één artefact van vijf die per taal werk nodig hebben, en drie van die vijf kan de engineer die de Engelse versie schreef niet zelf doen. Daar heb je iemand voor nodig die het verschil ziet tussen Nederlands dat grammaticaal klopt en Nederlands dat een Nederlandse klant accepteert van een bedrijf waar hij geld aan betaalt.

Hieronder loop ik de scope door voor een hypothetische maar volstrekt gewone casus: een Nederlands SaaS-bedrijf met zo'n 3.000 zakelijke klanten dat een support-ticketfeature laat bouwen die antwoorden opstelt in de taal van de klant. Nederlands en Engels, niets exotisch. Ik wil laten zien waar de extra weken landen, welke daarvan onderhandelbaar zijn, en wat er in de SOW hoort te staan voordat iemand tekent.

## Waarom "één taal erbij" geen enkele regel op de offerte is

De neiging om taal als een dun laagje te prijzen komt uit gewone software, waar het dat meestal ook is. In een normale webapp betekent Nederlands toevoegen: strings uit de code halen, een resource bundle aan een vertaler geven, en een locale-switch aansluiten. De logica is taal-agnostisch. De tests zijn taal-agnostisch. Misschien bijt een datumformaat je nog een keer, en daar houdt het ongeveer op.

LLM-features breken dat model, omdat de output *het product zelf* is. Er is geen stringtabel waar het antwoord in staat. Het antwoord wordt per request gegenereerd, en de kwaliteit ervan in het Nederlands erft niets van de kwaliteit in het Engels. Je kunt een feature hebben die uitstekende Engelse antwoorden schrijft en houterig, vreemd formeel, licht machinevertaald Nederlands, en niets in je testsuite vertelt je dat, want je testsuite is geschreven door mensen die Engels lazen.

Ik heb eerder beschreven [hoe dat er na livegang uitziet](/blog/multilingual-ai-feature-production-gaps), wanneer een Nederlandstalige feature degradeert op manieren die de Engelse metrics nooit tonen. Dit stuk zit aan de andere kant van de levenscyclus: dat werk prijzen voordat het bestaat, zodat het als scope in week één binnenkomt en niet als een change request in week zes met een heronderhandeling eraan vast.

## Wat een meertalige AI-feature bouwen echt prijst, in vijf delen

Als ik tweetalig werk scope, splits ik het in vijf regels, omdat ze verschillende kosten, verschillende eigenaren en verschillende risicoprofielen hebben. Ze samenvouwen tot "meertalige ondersteuning" is precies hoe de schatting misgaat.

![Meertalige AI-feature bouwen kost geen dagen, maar weken](/images/blog/multilingual-ai-feature-build-scope/1.jpg)

**1. Prompt en persona, per taal.** Niet vertaald. Geschreven. Hieronder meer.

**2. Taaldetectie en routing.** Bepalen in welke taal een request is, en wat er gebeurt als die bepaling fout of ambigu is. Een Nederlands ticket met een Engelse foutmelding erin geplakt. Een klant die Nederlands schrijft maar `en-GB` in zijn accountprofiel heeft staan. Een ticket van twee regels dat werkelijk niet te detecteren is. Dit is klein engineeringwerk, misschien twee of drie dagen, maar het vraagt een expliciete fallbackregel en die regel is een productbeslissing, geen technische.

**3. Dekking van de retrieval-content.** Als de feature uit een kennisbank ophaalt, moet je weten in welke taal die kennisbank staat. Een Nederlandse vraag beantwoord uit Engelstalige documentatie levert een antwoord op dat inhoudelijk klopt en qua register niet, omdat het model bronmateriaal aan het vertalen is terwijl het ook probeert te antwoorden. Of je accepteert dat, of je begroot het vertalen van het corpus, en dat is een contentproject met een eigen doorlooptijd die niet van de engineer is.

**4. De evalset, per taal.** Het onderdeel dat inkopers structureel te laag inschatten. Ook hieronder.

**5. Native QA vóór livegang.** Een reviewer die de taal als moedertaal spreekt, die echte gegenereerde output leest, voor beide talen, voordat er iets live gaat. Begroot hier echte uren voor en noem wie het doet.

Vijf posten, en alleen de tweede is pure engineering. Die verhouding is het hele punt. Een bilingual AI feature scope is grotendeels taalkundig en redactioneel werk met een technisch etiket erop, en precies daarom zal een leverancier die alleen engineers inzet het te laag offreren en slecht opleveren.

## Toon en persona laten zich niet vertalen

Neem de support-ticketcasus. De Engelse persona voor de conceptantwoorden is rechttoe rechtaan: warm, direct, voornaam, samentrekkingen, korte zinnen, één keer excuses en dan het probleem oplossen. Iedereen die B2B-supportteksten heeft geschreven kent dat register.

Schrijf nu de Nederlandse. Gebruik je *je* of *u*? Dat is geen stijlvoorkeur, dat is een positioneringsbeslissing over het merk, en voor een SaaS-bedrijf dat aan Nederlandse mkb'ers verkoopt kan het werkelijk beide kanten op. Kies je *u*, dan gaat de instructie "warm en met samentrekkingen" uit de Engelse prompt vechten met de formaliteit, en het model beslecht dat gevecht door Nederlands te produceren dat klinkt als een brief van de gemeente. Kies je *je*, dan moet je bepalen of dat standhoudt wanneer het ticket van de financiële afdeling van een klant komt over een factuurgeschil.

Dan de kleinere dingen, die bij elkaar niet klein zijn. Nederlandse excuusconventies zijn vlakker dan Engelse, dus een letterlijke vertaling van "I'm so sorry to hear you've been experiencing this issue" landt als onoprechte vulling. Engelse supportteksten leunen op verzachters ("it looks like", "you may want to try") die in het Nederlands eerder ontwijkend dan beleefd overkomen. Productterminologie is een beslissing per term: jouw Nederlandse klanten zeggen "dashboard" en "login", ze zeggen geen "bedieningspaneel", en een vertaler zonder productcontext zal soms behulpzaam de termen lokaliseren die je gebruikers juist herkennen.

Niets daarvan los je op door de Engelse system prompt door een vertaalstap te halen. Het is een schrijfklus met een native speaker die het product begrijpt, gevolgd door iteratie tegen echte output. In mijn ervaring is dat drie tot vijf dagen per extra taal voor een feature van deze omvang, en het komt in kleinere vorm terug elke keer dat de persona verandert.

## De evalset verdubbelt, en de slaaggrenzen zijn niet gelijk

Dit is het deel dat mensen betrouwbaar verrast. Als je Engelse evalset 120 cases heeft, dan heeft je tweetalige evalset geen 120 cases met een taalvlaggetje. Het zijn er ruwweg 240, want de Engelse cases vertalen geeft je Nederlandse tests van Engelse problemen.

Nederlandse supporttickets falen anders. Samenstellingen breken naïeve keyword-matching en soms de retrieval. Nederlandse klanten schrijven doorgaans korter en botter, dus heeft het model minder context om mee te werken. Je krijgt code-switching binnen één zin, iets wat Engelstalige tickets bijna nooit bevatten. Regionale spelling en informele afkortingen die geen enkele Engelse testcase voorziet. Een echte multilingual eval set bestaat uit cases die uit werkelijke Nederlandse tickets komen, niet uit Engelse afgeleid.

En de slaaggrenzen verschillen oprecht. Stel dat je Engelse kwaliteitsgrens is: "85% van de concepten gaat zonder aanpassing de deur uit", gemeten door supportmedewerkers. De eerlijke Nederlandse grens bij livegang ligt lager, misschien 75%, om redenen die niets met inspanning te maken hebben: minder Nederlandstalige trainingsdata in het onderliggende model, een kleiner intern corpus, minder referentievoorbeelden om tegen te itereren. Doen alsof de grenzen gelijk zijn levert een van twee slechte uitkomsten op. Of je blokkeert livegang op een Nederlands cijfer dat je nog niet kunt halen, of je middelt de twee talen stilletjes tot één metric en levert een feature die goed is in het Engels, middelmatig in het Nederlands, en groen op het dashboard. De [kloof tussen groene evals en echte klachten](/blog/llm-eval-pass-rate-user-complaints-gap) wordt snel groter als de metric een taalsplitsing verbergt.

Zet de twee grenzen apart in de acceptatiecriteria. Schrijf op waarom ze verschillen. Schrijf op waar de Nederlandse grens in maand drie moet staan, en wiens taak het is om hem daar te krijgen.

## De uitgewerkte scope: waar de weken landen

Ga voor de support-ticketfeature uit van een eentalige Engelse build van tien weken: ingest, retrieval over het helpcentrum, conceptgeneratie, een review-UI voor de supportmedewerker, evals, deploy, monitoring. Nederlands er fatsoenlijk bij doen kost ergens tussen de tweeënhalve en drie weken extra bouwtijd, ongeveer zo verdeeld:

- Persona en prompt in het Nederlands schrijven, met iteratie tegen output: **4 dagen**
- Detectie, routing en de fallbackregel voor ambigue input: **3 dagen**
- Nederlandse evalcases uit echte tickets, plus scoring en rapportage per taal: **5 dagen**
- Native Nederlandse QA-ronde op gegenereerde output, met fixcyclus erna: **3 dagen**
- Monitoring gesplitst per taal, zodat Nederlandse kwaliteit vanaf dag één apart zichtbaar is: **1 dag**

Dat is zestien dagen, zeg drie weken, en daarbij ga ik ervan uit dat je helpcentrum al in het Nederlands bestaat. Zo niet, dan loopt de contentvertaling parallel aan jouw kant en wordt die het kritieke pad, niet de engineering.

Twee dingen aan dat lijstje doen er meer toe dan de getallen. Ten eerste is het evalwerk de grootste post, en precies de post die als eerste sneuvelt wanneer de planning krap wordt, wat de verkeerde kant op is. Ten tweede kan het Nederlandse werk niet volledig parallel aan de Engelse build lopen. Het schrijven van de persona heeft een werkende Engelse versie nodig om op te reageren, en de QA-ronde heeft gegenereerde output nodig om te lezen, dus een flink deel landt laat en drukt het einde van het project samen als niemand daarop heeft gepland. De [gelaagde kijk op een volledige build](/blog/full-ai-feature-build-scope-cost) geldt hier onverkort: taal snijdt door elke laag heen in plaats van in één laag te zitten.

## Wat bewust eentalig blijft

Niet alles hoeft tweetalig, en dat expliciet opschrijven is een legitieme scoperegel en geen bezuiniging. Voor deze feature zou ik ervoor pleiten een aantal dingen in één taal te houden en dat in de SOW vast te leggen.

**De review-UI voor supportmedewerkers.** Je supportteam is intern, leest Engels, en het vertalen van de beheerinterface levert niets op wat een klant ooit ziet.

**De interne redenering en logs van het systeem.** Houd die in het Engels. Je wilt één doorzoekbaar logformaat, en engineers die om 23:00 zitten te debuggen moeten geen Nederlandstalige traceoutput lezen.

**Edge flows met laag volume.** Als 2% van de tickets een specifiek nichepad raakt, is dat pad in het Engels bedienen met een duidelijk geformuleerde overdracht naar een mens een verdedigbare launchbeslissing, en veel beter dan een half afgestemd Nederlands concept dat niemand heeft geëvalueerd.

Dit expliciet maken beschermt je twee keer. Het voorkomt dat de leverancier tweetalige dekking factureert die je niet nodig hebt, en het voorkomt dat een stakeholder in week acht een Engelstalig scherm ontdekt en dat als defect opvoert.

## Wat er in de SOW moet voordat je tekent

Drie vragen, en een vaag antwoord op een ervan betekent dat het taalwerk niet echt geprijsd is.

**Wie schrijft de niet-Engelse persona, en staat die persoon met naam genoemd?** Als het antwoord is "dat doet het model wel" of "we gebruiken een vertaaldienst", heeft niemand het schrijfwerk begroot. De persoon benoemen is hoe je daarachter komt. Dezelfde logica geldt voor [de naamclausule voor de engineer](/blog/ai-build-named-engineer-clause): werk zonder naam is werk zonder eigenaar.

**Hoeveel evalcases per taal, en zijn de slaaggrenzen apart?** Je wilt getallen en twee aparte drempels. Eén gemengd kwaliteitscijfer over talen heen is een metric die ontworpen is om een probleem te verbergen.

**Wie doet de native QA, hoeveel uur, vóór livegang?** Een echt antwoord klinkt als: "een Nederlandse moedertaalspreker, twaalf uur, 150 gegenereerde concepten lezen over de belangrijkste ticketcategorieën, in week negen, met een fixcyclus in week tien." Alles wat vager is dan dat betekent dat het gedaan wordt door wie toevallig vrij is, aan het eind, onder tijdsdruk. Als je de requirements nog aan het verzamelen bent, maakt [een gestructureerde spec](/blog/ai-feature-spec-template-vendor-quotes) deze antwoorden vergelijkbaar tussen offertes in plaats van een kwestie van vertrouwen.

Een Full Build duurt zes tot twaalf weken en dekt de AI-feature plus het product eromheen, end-to-end. Voor een tweetalige feature betekent dat dat het personawerk per taal, de gesplitste evalset en de native QA-ronde regels zijn op de planning van week één, met uren eraan, en geen ontdekkingen in week zes. Scope je er nu een, dan staat op de [dienstenpagina](/services) wat daarbij hoort, en via [contact](/contact) kun je de requirements sturen die je al hebt.
