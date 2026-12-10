---
title: "Interne AI-assistent audit: waarom de pilot niets bewijst"
description: "Een interne AI-assistent audit test rechten, conflicterende bronnen en eigenaarschap vóór uitrol, niet de accuracy die de pilot al toonde."
published: "2026-12-10"
tags: ["interne AI-assistent audit", "RAG permissiebeheer", "AI governance", "POC audit", "enterprise AI uitrol"]
ogImage: "/images/blog/internal-ai-assistant-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Het getal dat vlak voor een bedrijfsbrede uitrol op tafel komt, is bijna altijd een accuracy-cijfer. Twaalf mensen bij Legal of Operations hebben zes weken een assistent in Slack gebruikt, 87% van de antwoorden als nuttig gemarkeerd, en de directie leest dat als groen licht. Een interne AI-assistent audit op dat moment besteedt vrijwel geen tijd aan accuracy. De pilot heeft al bewezen dat het model vragen kan beantwoorden over documenten die het heeft aangereikt gekregen. Hij heeft niets bewezen over de vraag of het bedrijf datzelfde ding kan uitdelen aan 800 mensen wier documenttoegang per persoon verschilt op manieren die nergens staan opgeschreven.

Dat gat is structureel, niet slordig. Pilotgroepen worden gekozen omdat ze enthousiast zijn en omdat ze aan dezelfde dingen werken, wat betekent dat ze al een Confluence-space, een SharePoint-site of een Drive-map delen. Retrieval over dat corpus kan niet tussen hen lekken, omdat er niets te lekken valt. De dag dat HR, Sales, een OR-stuk en een externe op een gastaccount in dezelfde index landen, verlopen alle aannames die de pilot heeft gevalideerd, zonder dat iets in de pilotcijfers je vertelt dat het gebeurd is.

De nuttige audit vóór uitrol zoekt dus naar de faalgevallen die een pilot binnen één afdeling structureel niet kan produceren. In mijn ervaring komen er drie steeds terug.

## Tien gebruikers in één afdeling bewijzen dat de demo werkt, niet dat het bedrijf hem kan gebruiken

Een afdelingspilot beantwoordt één vraag goed: halen mensen waarde uit vragen stellen in natuurlijke taal in plaats van zoeken. Dat is het weten waard, en het is het goedkoopste om uit te vinden. Het is ook het enige dat een smalle pilot met enige zekerheid kan vaststellen.

Wat ongetest blijft is alles dat pas op bedrijfsschaal bestaat. Identity mapping tussen je IdP en de documentstores. Rechtenwijzigingen die ná ingestie gebeuren. Documenten die twee teams los van elkaar onderhouden. Vragen geformuleerd door iemand buiten het domein, die de interne term voor het ding niet kent en zal accepteren wat eruit komt, omdat hij geen enkele manier heeft om het te beoordelen. De pilotgroep zag een fout antwoord onmiddellijk, omdat zij het brondocument zelf hadden geschreven. Een accountmanager die naar ouderschapsverlof vraagt, kan dat niet.

Dit is dezelfde faalvorm die ik bij klantgerichte copilots zie, waar [een supportcopilot-pilot de launchrisico's eerder verbergt dan blootlegt](/blog/ai-support-copilot-poc-audit). Bij interne tools wordt het erger, omdat interne lezers interne systemen standaard vertrouwen.

## Wat een interne AI-assistent audit test en een afdelingspilot nooit

De audit draait de vraag van de pilot om. Niet "antwoordt hij goed", maar "onder welke omstandigheden antwoordt hij iets dat hij had moeten weigeren, en hoe zou iemand daar ooit achter komen". Dat wordt concreet werk: traceren hoe de identiteit van een gebruiker bij het retrieval-filter aankomt, de rechtenbehandeling van de ingestie-job lezen, een weigerset bouwen, en het corpus steekproeven op dubbele en ongedateerde bronnen.

![Interne AI-assistent audit: waarom de pilot niets bewijst](/images/blog/internal-ai-assistant-poc-audit/1.jpg)

Daar is geen uitrol voor nodig. Er is wel iemand nodig die de codepaden leest in plaats van het pilotrapport. Een week is meestal genoeg, want de bevindingen zijn zelden exotisch. Het zijn dezelfde zes gaten in een andere stack, en daarom zijn [de terugkerende POC-audit bevindingen](/blog/ai-poc-audit-recurring-findings) de moeite waard voordat je überhaupt iets boekt.

## In de pilot gingen rechten nooit stuk, want er was niets om stuk te gaan

RAG permission leakage heeft twee gangbare oorzaken, en beide zien er in een afdelingspilot prima uit.

De eerste is een serviceaccount met brede leesrechten. Iemand had de ingestie-job nodig over heel SharePoint, dus draait die onder een account dat alles kan lezen, en de index bevat nu de spreadsheet met salarisbanden naast de onboardinggids. De pilot merkte het niet, omdat de pilotgroep hun eigen documenten toch al mocht zien. De mitigatie die op het whiteboard belandt is doorgaans een regel in de system prompt waarin het model wordt verteld geen HR-inhoud te delen. Dat is geen access control. Instructies op promptniveau zijn adviserend, en [een system prompt houdt geen grens](/blog/prompt-injection-production-guardrails) tegen een gebruiker die zijn vraag twee keer herformuleert.

De tweede is een ACL-snapshot op indextijd. Rechten worden tijdens ingestie meegekopieerd naar de metadata in de vector store en gaan daarna driften. Iemand gaat van een project af, zijn groepslidmaatschap verandert in Entra ID, de documentstore respecteert dat direct, en de index blijft hem nog elf dagen chunks serveren tot de volgende volledige re-crawl. De assistent wordt het ene systeem in het bedrijf waar offboarding niet geldt.

Wat ik in plaats daarvan wil zien: een filter dat is opgebouwd uit de live identiteit van de vragende gebruiker en dat wordt toegepast binnen de retrieval-query, niet nadat het model al een antwoord heeft geschreven. En daarna wil ik het behoorlijk testen, wat een weigerset betekent: 15 tot 20 combinaties van gebruiker en document waar toegang geweigerd moet worden, elk op meerdere manieren geprobeerd, inclusief indirecte vragen die het document nooit noemen ("hoe ziet de bonusstructuur voor de commerciële afdeling er dit jaar uit"). De pass rate op die set is het getal dat ik meeneem naar een uitrolvergadering. De mechaniek van waar dit breekt is vrijwel identiek aan [multi-tenant isolatie in klantgerichte RAG](/blog/multi-tenant-ai-feature-data-leaks). Interne deployments slaan alleen de security review over die een betalende klant had afgedwongen.

Nog één ding dat de controle waard is: gespreksgeschiedenis en elke vorm van memory-laag. Als de assistent eerdere threads samenvat naar een gedeelde store, heb je een tweede retrieval-pad gebouwd zonder enig rechtenmodel. [Memory-features lekken anders dan documenten](/blog/ai-memory-professional-services-firms), en ze lekken stil.

## Twee versies van het declaratiebeleid, twee zelfverzekerde antwoorden

Pak je reis- of declaratiebeleid en tel hoeveel gezaghebbende kopieën er bestaan. Bij de meeste bedrijven waar ik heb meegekeken is het antwoord minstens twee: een PDF in de financemap, een wikipagina die iemand leesbaarder heeft herschreven, en vaak nog een Slack canvas uit een reorganisatie van twee jaar terug. Mensen lossen dat op door een collega te vragen die weet welke telt. De assistent lost het op met embedding-similarity, en die heeft geen mening over actualiteit.

Wat eruit komt is erger dan een fout antwoord. Het is een zelfverzekerd antwoord met een bronvermelding, precies de vorm output waarbij mensen stoppen met controleren. Twee medewerkers stellen in dezelfde week dezelfde vraag en krijgen verschillende vergoedingsdrempels, beide netjes onderbouwd.

Dit oplossen is grotendeels geen modelprobleem. Het vraagt ingangsdatums en een eigenaar in de documentmetadata, een voorrangsregel als bronnen elkaar tegenspreken (het HR-systeem van record gaat altijd voor de wiki), deduplicatie bij ingestie, en gedrag waarbij de assistent het conflict benoemt in plaats van een winnaar te kiezen. "Twee documenten spreken elkaar hier tegen, hier zijn ze beide met hun datum" is een oprecht nuttig antwoord. Stil kiezen is dat niet. Dat gedrag moet vóór de uitrol gespecificeerd en getest zijn, want tegenstrijdig intern beleid is op bedrijfsschaal geen randgeval. Het is de normale toestand van een corpus dat tien jaar door niemand is bijgehouden.

## Wie is eigenaar van "dit antwoord was fout" als het tool één team verlaat

Tijdens de pilot is de eigenaar evident. Dat is degene die het bouwde, zit in hetzelfde kanaal, en herstelt donderdagmiddag de chunking als iemand klaagt. Die regeling overleeft een employee AI assistant rollout naar het hele bedrijf niet, en vrijwel niemand vervangt hem voordat de knop om gaat.

Stel dus de onsexy vragen vroeg. Waar wordt een fout antwoord gemeld, en komt die route uit bij iemand in wiens functiebeschrijving dat staat? Wie kan vandaag een document uit de index trekken, zonder ticketwachtrij? Als Finance het beleid bijwerkt, wat zorgt er dan voor dat de assistent dat weerspiegelt, en welke vertraging is acceptabel? Wie bekijkt maandelijks de steekproef antwoorden, en wie tekent af dat er niets is gedrift? Dit is de governance-helft van waarom [pilots blijven hangen op weg naar productie](/blog/ai-pilot-purgatory-why-pocs-stall), en het is goedkoper te beantwoorden in een vergadering dan te ontdekken na het eerste lek.

## De uitrolpoort

Vraag is geen gereedheid. Vóór een company-wide AI assistant rollout wil ik dat dit waar is en opgeschreven staat:

- Retrieval-filters worden afgeleid uit het live groepslidmaatschap van de vragende gebruiker, per query geëvalueerd.
- Er bestaat een weigerset, die draait in CI en op 100% staat. Niet 95%.
- Het intrekken van rechten bereikt de index binnen een genoemd tijdvenster, en dat venster is gemeten, niet aangenomen.
- Tegenstrijdige bronnen leveren een benoemd conflict op, en de 50 meest bevraagde beleidsstukken hebben één eigenaar en een ingangsdatum.
- Foute antwoorden hebben een meldroute en een eigenaar met naam en toegewezen tijd.
- Antwoordsteekproeven worden volgens schema beoordeeld, met retrieval en faithfulness bijgehouden over tijd.

Alles wat daar niet is afgevinkt is een bevinding, en bevindingen staan beter in een rapport dan in een incident.

Een POC Audit van één week is precies voor dit moment gebouwd: ik traceer het rechtenpad, bouw en draai de weigerset, neem steekproeven uit het corpus op verouderde en tegenstrijdige bronnen, en lever een schriftelijk rapport met een geprioriteerd 90-dagenplan plus een readout van 60 minuten met de mensen die de uitrol bezitten. Zit je in die week, dan beschrijft de [servicespagina](/services) de scope, en kun je [contact opnemen](/contact) met wat er vandaag bij je draait.
