---
title: "Fixed Price AI Build Contract: Welk Risico Draag Jij Echt?"
description: "Een fixed price AI build contract lijkt veilig, maar verschuift alleen onzekerheid. Lees welk risico jij draagt en wanneer regie slimmer is."
published: "2026-12-26"
tags: ["fixed price AI build contract", "AI build contract", "scope definitie", "time and materials", "SOW"]
ogImage: "/images/blog/fixed-price-vs-time-materials-ai-build/cover.jpg"
primaryService: "ai-features"
---
Twee offertes voor dezelfde AI-feature komen in dezelfde week binnen. Leverancier A noemt één vast bedrag voor tien weken, met de scope beschreven in vier alinea's. Leverancier B offreert een dagtarief tegen een geschatte 45 tot 60 engineeringdagen, plus een wekelijkse burn-rapportage. Het vaste bedrag zit ongeveer in het midden van de range van B. Dit zijn fictieve cijfers, maar de vorm klopt, en die vorm ís de beslissing: de ene kolom ziet eruit als zekerheid, de andere als blootstelling. Dus neigen de meeste kopers uit reflex naar het fixed price AI build contract.

Die reflex leest de verkeerde kolom. Geen van beide modellen maakt een build goedkoper, sneller of beter. Elk model verplaatst een specifiek risico naar een specifieke partij, en de enige vraag die twintig minuten van je tijd waard is: welk van die risico's kun jij dragen als het landt. Ik heb builds van zes tot twaalf weken onder beide modellen geprijsd en gedraaid, en het patroon is consistent. Het contractmodel doet er veel minder toe dan hoe goed de scope was gedefinieerd voordat een van beide getallen werd opgeschreven.

Hieronder dezelfde build, op beide manieren geoffreerd, met wat elk model werkelijk beschermt en waar het je stilletjes laat vallen.

## Twee offertes, twee getallen, dezelfde tien weken

Neem een supportassistent voor een B2B SaaS-bedrijf. De scope leest in beide voorstellen ongeveer zo: retrieval over zo'n 40.000 historische tickets en een productdocumentatiesite, een antwoordvlak in de bestaande agentconsole, escalatie naar een mens bij lage confidence, Nederlands en Engels, uitgerold in de cloudomgeving van de klant.

Vier alinea's. Beide leveranciers lezen dezelfde vier alinea's. Tel nu op wat die alinea's niet zeggen.

- Wat "correct antwoord" betekent, en wie dat scoort
- Of de ticketexport schoon is, ontdubbeld, en juridisch bruikbaar als retrieval- of trainingsdata
- Of de agentconsole een gedocumenteerde extensie-API heeft of dat iemand een React-bundle gaat reverse-engineeren
- Waar de escalatiedrempel ligt, en wie die na livegang bijstelt
- Of Nederlandse antwoorden de Engelse kwaliteit moeten evenaren of alleen acceptabel hoeven zijn

Elk van die punten is dagen waard. Een paar ervan zijn weken waard. Leverancier A moet ze allemaal blind prijzen en toch één getal noemen. Leverancier B hoeft ze helemaal niet te prijzen, wat tegelijk het eerlijke en het makkelijke antwoord is.

## Wat een fixed price AI build contract echt vastzet

Een fixed price zet precies één ding vast: het bedrag dat je betaalt voor de scope zoals beschreven, áls de scope zoals beschreven blijkt te zijn wat er gebouwd wordt. Dat is een oprecht waardevolle garantie en ik ga niet doen alsof dat niets is. Heb je een toezegging aan je board, een harde budgetregel of een launch die aan een beurs hangt, dan is een getal dat je intern kunt verdedigen geld waard.

![Fixed Price AI Build Contract: Welk Risico Draag Jij Echt?](/images/blog/fixed-price-vs-time-materials-ai-build/1.jpg)

Wat het niet vastzet is alles wat stroomafwaarts van de onduidelijkheid ligt. Er gebeuren drie dingen met een vaste prijs als de scope zacht is.

Ten eerste worden de onbekenden als opslag geprijsd. Een leverancier die jouw data, jouw legacy-API en jouw kwaliteitslat niet kan zien, rekent contingency. In mijn ervaring ligt dat bij een AI-build ergens tussen de 20 en 30 procent, en je betaalt het of het risico zich nu materialiseert of niet. Blijkt de ticketexport schoon te zijn, dan houdt de leverancier de marge. Dat is niet oneerlijk, het is de juiste reactie op de vraag om variantie te absorberen.

Ten tweede gaat onduidelijkheid zich in het voordeel van de leverancier oplossen, want dat moet wel. Onder een vaste prijs gaat elk uur aan iets dat niet duidelijk in die vier alinea's staat van de marge af. Dus wordt "escalatie bij lage confidence" een hardcoded drempel in plaats van een afgestelde, en beland je in een meerwerkgesprek over iets waarvan je aannam dat het erbij zat. Dit is het mechanisme achter de meeste ruzies over [scope creep in een AI-build](/blog/ai-feature-build-scope-creep), en het is structureel, niet een teken van een slechte leverancier.

Ten derde landt de tijdsdruk op het onzichtbare werk. Als week acht aanbreekt en de retrieval-kwaliteit nog niet is waar die moet zijn, dan sneuvelen de eval-suite, de monitoring, het promptversiebeheer en de opleverdocumentatie, want daar laat de demo niets van zien. Je merkt het een kwartaal lang niet. Daarna merk je het in één keer.

## Wat een regiecontract beschermt, en hoe het misbruikt wordt

Een time and materials contract haalt de contingency-opslag weg en haalt de prikkel weg om jouw scope zo smal mogelijk uit te leggen. Bij een build waar de eerste drie weken echt veranderen wat de juiste architectuur is, is die gelijkgerichtheid serieus geld waard. Het geeft je bovendien iets wat een vaste prijs niet kan: de optie om in week vijf van gedachten te veranderen zonder dat er een heronderhandeling start. Bij AI-werk gebeurt dat vaker dan iemand inplant.

De misbruikpatronen zijn bekend en allemaal te voorkomen in de SOW.

- **De schatting die geen schatting is.** "45 tot 60 dagen" zonder enige verplichting om te melden dat dag 50 nadert. Eis een schriftelijke afwijkingsmelding bij 75 procent van de schatting, vóór de overschrijding, niet samen met de factuur.
- **Vervanging van mensen.** Je sprak een senior engineer in het salesgesprek en krijgt twee medior engineers die jouw domein op jouw budget leren. Noem de personen bij naam en eis schriftelijke toestemming voor vervanging.
- **Open-einde discovery.** Drie weken "alignment workshops" die een document opleveren dat je zelf had kunnen schrijven. Zet een plafond op discovery als eigen fase, met een deliverable eraan vast.
- **Geen zicht op de burn.** Je hoort pas in maand twee van de overschrijding. Wekelijks uren per persoon, afgezet tegen de schatting, als contractuele verplichting.
- **Geen eindconditie.** Dit is de echte. Regie zonder acceptatiecriteria eindigt niet, het wordt alleen op enig moment niet meer gefinancierd. Meetbare [acceptatiecriteria voor een AI-feature](/blog/ai-feature-acceptance-criteria-contract) wegen onder regie zwaarder dan onder fixed price, niet lichter.

## De hybride vorm waar goed gerunde builds in de praktijk op uitkomen

Vrijwel elke goed gerunde full build waar ik bij zat landt ergens in het midden, en niet als compromis. Het is simpelweg een betere beschrijving van de werkelijkheid, omdat de twee helften van een AI-build echt verschillende hoeveelheden onzekerheid dragen.

Zet vast wat kenbaar is:

- Week één datagereedheid en het opzetten van de omgevingen
- Integratiewerk tegen een gedocumenteerde, stabiele API
- Infrastructuur, deployment, CI, secrets
- Het opleverpakket: repository, eval-suite, runbook, documentatie

Draai regie, of een gemaximeerd budget, op wat dat niet is:

- Het bijstellen van retrieval-kwaliteit tot de eval-drempel gehaald wordt
- Integratie tegen ongedocumenteerde of legacy-systemen
- De staart na de pilot, waar echte gebruikers het gat tussen je eval-set en de werkelijkheid blootleggen

De schoonste variant hiervan werkt met fasepoorten. Fase één is vast en kort, meestal de week voor datagereedheid en architectuur. Bij de poort prijst de leverancier fase twee vast, want tegen die tijd zijn de onbekenden weg die het eerste getal een gok maakten. Jij krijgt een hard bedrag op het dure deel, en de leverancier prijst iets waar hij daadwerkelijk naar gekeken heeft. Koppel elke fase aan [betalingen op mijlpalen in plaats van op kalenderweken](/blog/ai-feature-build-milestones-payment) en je hebt er meteen een schone uitstap bij elke poort bij.

## Drie scopevragen die bepalen welk model jou beschermt

Beantwoord deze voordat je de bedragen vergelijkt. Meestal is het daarna duidelijk.

**1. Kun je de acceptatietest vandaag opschrijven?** Niet de featurebeschrijving. De slaagconditie: deze eval-set, deze drempel, zo gemeten. Kun je dat, dan is een vaste prijs een eerlijk instrument en moet je hem nemen. Kun je het niet, dan is elke vaste prijs die je krijgt een gok met een opslag eraan, en betaal jij voor de onzekerheid van de leverancier over jouw eigen data.

**2. Wie bezit de afhankelijkheden waar de planning doorheen loopt?** Wacht de leverancier op jouw dateam, jouw security review of die ene persoon die het legacy-ERP begrijpt, dan laat een vaste prijs hem jouw interne vertraging prijzen. Dat doet hij, en terecht. Onder regie betaal je je eigen vertraging rechtstreeks, wat ongemakkelijk is maar in elk geval klopt.

**3. Kun je een overschrijding van 30 procent dragen, in cash én in kalender?** Is het antwoord op een van beide assen nee, koop dan zekerheid op het kritieke pad en accepteer de opslag. Heb je op beide ruimte, dan kost regie met een not-to-exceed en wekelijkse burn-rapportage je meestal minder en levert het een beter product op, omdat niemand marge aan het verdedigen is tegen jouw wijzigingsverzoeken.

## Wat in de SOW hoort, welk model je ook tekent

Het contractmodel is de tweede beslissing. Deze bepalingen doen meer voor je dan welk model dan ook, en ze zijn in beide gevallen identiek:

- Acceptatiecriteria als meetbare drempels op een benoemde dataset die jij in handen hebt
- Mijlpaalbetalingen gekoppeld aan geaccepteerde deliverables, niet aan verstreken weken
- Een meerwerkmechanisme met vastgelegd tarief en reactietijd, zodat wijzigingen in dagen geprijsd worden en niet in weken onderhandeld
- Engineers bij naam, met een vervangingsclausule
- Wekelijkse artefacten: burn tegen schatting, eval pass rate, openstaande risico's
- Opzegging voor het gemak op elke fasegrens, met overdracht van het onderhanden werk
- Overdracht van IP en repository bij betaling, inclusief volledige git-historie

Een leverancier die zich aan alle zeven wil committeren is onder beide prijsmodellen meestal veilig. Een leverancier die zich aan geen enkele wil committeren wordt niet veilig van een vast getal op pagina één. Weet je nog niet precies welke lagen van de build de offertes überhaupt dekken, begin dan bij [wat een volledige build eigenlijk bevat](/blog/full-ai-feature-build-scope-cost) voordat je prijzen vergelijkt.

Een Full Build bij mij loopt zes tot twaalf weken, meestal met fasepoorten om precies de reden hierboven: de eerste fase haalt de onbekenden eruit, de rest wordt geprijsd tegen iets echts in plaats van tegen vier alinea's. Op de [servicespagina](/services) staat wat dat omvat. Heb je nu twee voorstellen op je bureau liggen, stuur ze dan via [contact](/contact) door, dan vertel ik je welke risico's elk voorstel feitelijk naar jou verschuift.
