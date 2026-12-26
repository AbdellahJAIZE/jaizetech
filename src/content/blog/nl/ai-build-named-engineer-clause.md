---
title: "Waarom een AI build naamclausule voorkomt dat je team wordt gewisseld"
description: "Zonder AI build naamclausule bepaalt een vage bemensingszin wie jouw SOW oplevert. Dit stuk legt uit wat erin moet en waarom."
published: "2026-12-26"
tags: ["AI build naamclausule", "SOW", "key personnel", "softwareontwikkeling", "contractonderhandeling"]
ogImage: "/images/blog/ai-build-named-engineer-clause/cover.jpg"
primaryService: "ai-features"
---
De handtekeningpagina van een SOW voor een AI-build van zes tot twaalf weken noemt een bedrijf, een scope, een bedrag en een datum. Een persoon noemt hij vrijwel nooit. Inkopers zien dat als een formaliteit: de senior engineer die twee calls lang hun retrieval-pipeline uit elkaar trok en ongemakkelijke vragen stelde over hun Postgres-schema is natuurlijk degene die de code gaat schrijven. Een **AI build naamclausule** is het enige mechanisme dat "natuurlijk" omzet in iets waar je iemand aan kunt houden, en de meeste SOW's die ik ter review krijg hebben er geen.

Wat ze wel hebben is een zin in de trant van "Leverancier wijst passend gekwalificeerd personeel toe." Lees die zin op wat hij doet: hij behoudt de leverancier het recht voor om jouw build te bemensen met wie er toevallig vrij is op de maandag dat het project start, waarbij "passend gekwalificeerd" wordt beoordeeld door de partij die toewijst. Ik heb die ene zin de uitkomst zien bepalen van builds die competent waren gescopet en slecht werden opgeleverd. Hij blijft onzichtbaar tot ergens in week drie, wanneer de architectuurbeslissingen uit het verkooptraject stilletjes opnieuw worden genomen door iemand die niet in die kamer zat.

De meeste contractreviews slaan dit over, omdat ernaar vragen voelt als wantrouwen in plaats van zorgvuldigheid. Het hoort in dezelfde categorie als de vraag wie het cloudaccount bezit of wat "oplevering" juridisch betekent, en het verdient hetzelfde uur werk.

## De verkoopcall en de bouwweken zijn twee aparte bemensingsbesluiten

Bureaus liegen niet wanneer ze een sterke engineer op een pitch zetten. Ze zetten hun schaarste in waar die converteert. Een senior engineer die live je codebase kan lezen, de drie dingen kan benoemen die je RAG bij 200 gelijktijdige gebruikers slopen, en op een call een eval harness kan schetsen, is in een verkoopgesprek meer waard dan in een sprint. Elk bureau met meer dan vier engineers weet dat. De persoon is echt, de expertise is echt, en de offerte die eruit kwam is waarschijnlijk goed. Niets daarvan vertelt je hoeveel uur van die week het project na ondertekening krijgt.

De gebruikelijke vorm is een technisch lead met een percentage allocatie (vaak 10 tot 20 procent, soms omschreven als "oversight" of "architectuurondersteuning") en één of twee implementatie-engineers die de daadwerkelijke commits doen. Dat kan werken. Ik heb het zien werken. Het houdt op te werken zodra de implementatie-engineer nog nooit een LLM-feature naar productie heeft gebracht, want de faalmodi in dit domein zijn niet die welke een competente generalistische backend-engineer heeft geïnternaliseerd. Retry-semantiek die een gebruiker dubbel belast, streaming-responses die breken op manieren die het happy path nooit toont, promptwijzigingen zonder versiebeheer, kosten die meeschalen met een klant die je niet hebt gemodelleerd: die dingen leer je, je redeneert ze niet af vanaf nul. Een goede generalist leert ze ook. Op jouw budget, tijdens jouw build, en je betaalt twee keer voor dat leerproces, omdat de eerste versie live gaat en daarna wordt herschreven.

Goed om vast te stellen voordat je gaat onderhandelen: een leverancier die zo bemenst draait misschien gewoon een normaal dienstverleningsbedrijf en geen **bait and switch agency build**. Je hoeft niet uit te zoeken met welke van de twee je te maken hebt. Je moet de bemensing gedetailleerd genoeg vastgelegd hebben om hem te kunnen beprijzen.

## Wat een AI build naamclausule moet vastleggen

Een bruikbare clausule legt vier dingen vast, en elk daarvan hangt aan een vraag die anders pas antwoord krijgt nadat je de eerste factuur hebt betaald: wie, op welk senioriteitsniveau, voor welk deel van hun tijd, en wat er gebeurt als dat verandert.

![Waarom een AI build naamclausule voorkomt dat je team wordt gewisseld](/images/blog/ai-build-named-engineer-clause/1.jpg)

De persoon bij naam noemen is de sterkste variant en degene waar leveranciers het hardst op terugduwen. Een werkbaar midden noemt de persoon als Key Personnel, legt een minimale tijdsbesteding vast als percentage of dagen, en definieert de senioriteitslat die een vervanger moet halen in termen die jij kunt verifiëren, niet in bijvoeglijke naamwoorden die de leverancier zelf toekent. Iets in deze richting:
Key Personnel: [Naam], Senior AI Engineer, minimaal 24 uur per
week aan werkzaamheden voor Opdrachtgever gedurende de Bouwfase.

Vervanging van Key Personnel vereist: (a) 10 werkdagen
schriftelijke aankondiging, behoudens ziekte, opzegging of
beëindiging van het dienstverband; (b) een voorgestelde
vervanger met aantoonbare productie-ervaring op minimaal twee
LLM- of computer-vision-features onder live gebruikersbelasting,
onderbouwd met een technische referentie of een code walkthrough;
en (c) het recht van Opdrachtgever op een technisch gesprek van
60 minuten met de voorgestelde vervanger vóór diens eerste
declarabele dag.

Opdrachtgever mag per opdracht eenmaal een voorgestelde
vervanger afwijzen zonder opgaaf van reden.

De woorden die daar het werk doen zijn "productie-ervaring onder live gebruikersbelasting". Jaren op een cv zijn daar een slechte proxy voor. Genoeg engineers met acht jaar backendwerk hebben nooit een LLM-feature zich slecht zien gedragen met echte gebruikers erop, en genoeg engineers met twee jaar wel, omdat ze er in 2024 één live zetten en daarna een half jaar aan het repareren waren. Schrijf de lat als iets wat de persoon al gedaan heeft.

De tijdsallocatie telt zwaarder dan inkopers verwachten. Een genoemde engineer op 10 procent is een adviseur met een titel, en de clausule geeft je dan een prettig gevoel zonder enige consequentie voor de oplevering. Als de SOW zegt dat de genoemde persoon de build bezit, horen hun uren eruit te zien als die van iemand die de build bezit.

## Welke weerstand eerlijk is, en welke een signaal

Duw op deze clausule en je krijgt bezwaren. Sommige daarvan kloppen.

Begin bij het legitieme bezwaar: een bureau kan echt geen specifieke mens garanderen voor twaalf weken, omdat mensen ziek worden, opzeggen, of worden weggetrokken naar een incident op een ander account dat contractueel urgenter is dan het jouwe. Een leverancier die een absolute garantie tekent zonder vervangingspad leest de clausule niet of is van plan hem te schenden. Zegt iemand "ik noem hem bij naam en commit aan een vervangingsproces, maar ik beloof niet dat er geen menselijke gebeurtenis plaatsvindt", dan is diegene eerlijk tegen je. Neem die deal.

Het tweede eerlijke bezwaar is dat jouw clausule, te strak geschreven, hen blokkeert om hulp toe te voegen. Als de genoemde engineer in week zeven en acht een tweede paar handen wil voor het frontendwerk, dan werkt een clausule die iedereen anders verbiedt de repo aan te raken tegen je opleverdatum in. Scope de clausule op het AI-engineeringwerk, niet op elke commit.

Het signaal heeft een andere textuur. Het klinkt als "wij werken als team, dus we wijzen geen individuen toe", of "onze werkwijze levert de kwaliteit, niet één persoon", of een aanbod om een rol te noemen in plaats van een mens. Die antwoorden zijn redelijk bij een grote systeemintegratie. Bij een AI-build van zes tot twaalf weken betekenen ze meestal dat de senior engineer die je sprak vier accounts draait en dat jouw sprints naar de bench gaan. De snelste manier om dat te bevestigen: vraag wie de genoemde persoon is, en vraag daarna waar die persoon nog meer op staat tijdens jouw bouwweken. Een leverancier die eerlijk bemenst beantwoordt dat in één zin. Een leverancier die dat niet doet, herformuleert de vraag.

## Inwerken kost weken, ook als de vervanger uitstekend is

Ga ervan uit dat de wissel legitiem is en de vervanger echt sterk. Je verliest nog steeds tijd, en de SOW zegt vrijwel nooit wie daarvoor betaalt.

Een engineer die in week vijf instapt op een lopende AI-build erft een promptstructuur met ongedocumenteerde redenering erachter, een evalset waarvan de edge cases beslissingen coderen die zijn genomen in een gesprek waar diegene niet bij was, een architectuurkeuze die fout oogt zonder de randvoorwaarde die hem veroorzaakte, en een retrieval-configuratie die is getuned tegen een corpus dat die persoon nooit heeft gelezen. In mijn ervaring is de eerlijke inwerktijd bij een build van deze omvang één tot twee weken voordat de nieuwe persoon commit op de oude snelheid, en een deel van die dagen gaat op aan het heropenen van beslissingen die al genomen waren.

Bij fixed price landt die kost bij de leverancier, en dat is een van de betere argumenten voor [fixed price boven nacalculatie bij dit type build](/blog/fixed-price-vs-time-materials-ai-build). Bij T&M landt hij bij jou, onzichtbaar, als uren die op voortgang lijken in een burn-down. Teken je nacalculatie, voeg dan één regel toe: inwerktijd van een vervanger is niet declarabel tot een afgesproken maximum. Kijk hoe snel over die regel wordt onderhandeld, want de reactie vertelt je hoe vaak ze verwachten het vervangingspad te gebruiken.

## Waar de clausule ophoudt uit te maken

Er is een structurele versie van dit probleem en een structureel antwoord erop. Het risico bestaat doordat de leverancier een bench heeft. **AI build team continuity** wordt pas een vraag die je moet stellen zodra er meer dan één persoon is die het werk plausibel zou kunnen doen.

Huur één senior engineer in voor een volledige build en er is niemand om naar toe te wisselen. Degene die het scopete schrijft het, de architectuurbeslissingen en de implementatie wonen in één hoofd, en de inwerkkost valt weg omdat er binnen de build geen overdracht plaatsvindt. De ruil is reëel en hoort benoemd: je draagt concentratierisico (ziekte, een bus, een concurrerend aanbod) en je kunt niet parallelliseren zoals een team van vier dat kan. Ik heb eerder beargumenteerd dat [één senior engineer bij een feature van deze omvang vaak meer levert dan vier](/blog/ai-feature-build-team-size), en bemensingscontinuïteit is een deel van het waarom. Niemand kan weggewisseld worden uit een teamstructuur die er nooit was.

Vergelijk je beide vormen, stel de bemensingsvraag dan binnen je [leveranciersselectie](/blog/ai-build-vendor-selection-process) en niet bij ondertekening, en behandel hem zoals je de [opleverclausule](/blog/ai-build-handover-clause-sow) behandelt: een voorwaarde die in week nul niets kost om te onderhandelen en daarna niet meer terug te halen is. Dezelfde logica geldt voor een **staff aug AI feature build**, waar de persoon nominaal het hele product is dat je koopt en de SOW toch op de een of andere manier een resourcecategorie beschrijft.

## Drie vragen vóór je tekent

Stel deze in een call, niet per mail, en luister meer naar de vorm van het antwoord dan naar de inhoud.

**"Wie schrijft de eerste commit, en hoe heet diegene?"** Een ontwijking klinkt als een rolbenaming of een teamomschrijving. Er is geen goede reden om in week nul van een build die over twee weken start een naam achter te houden.

**"Waar staat die persoon nog meer op tijdens onze build?"** Het bruikbare antwoord is een getal. Krijg je een bijvoeglijk naamwoord, vraag dan door.

**"Als diegene in week vier vertrekt, wat gebeurt er dan contractueel?"** Luister of er al een proces bestaat. Een leverancier die eerder aan **substitution clause SOW**-taal is gehouden, beschrijft opzegtermijnen en kwalificatie-eisen zonder dat je erom hoeft te vragen. Een leverancier die het antwoord ter plekke verzint, is nergens aan gehouden geweest.

Hier hoeft geen jurist aan te pas te komen. Eén alinea in de SOW, en de bereidheid om tien minuten lang een beetje lastig te klinken voordat je drie maanden budget vastlegt.

Een Full Build bij mij is zes tot twaalf weken en één senior engineer die de hele scope end to end bezit, waarmee deze faalmodus constructief verdwijnt: wie het scopet, is wie het oplevert. Op de [dienstenpagina](/services) staat de vorm van die opdracht, en zit je op een SOW van iemand anders en wil je een tweede lezing op de bemensingstaal, [neem dan contact op](/contact).
