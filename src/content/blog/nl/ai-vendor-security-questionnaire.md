---
title: "AI leverancier due diligence: waarom je checklist een zzp'er afwijst"
description: "AI leverancier due diligence faalt bij een eenmanszaak: pass/fail-formulieren diskwalificeren juist de leverancier die de waarheid vertelt. Lees wat wel werkt."
published: "2026-12-26"
tags: ["AI leverancier due diligence", "AVG", "verwerkersovereenkomst", "SOC 2", "leveranciersselectie"]
ogImage: "/images/blog/ai-vendor-security-questionnaire/cover.jpg"
primaryService: "ai-features"
---
De meeste **AI leverancier due diligence** die bij mij op tafel komt, is geschreven voor een bedrijf met een plattegrond. Meestal zie ik het op pagina twee: er wordt gevraagd om een organogram, de naam van de persoon die verantwoordelijk is voor security governance, de gedocumenteerde offboardingprocedure voor vertrekkend personeel, en de datum van de laatste penetratietest die een onafhankelijke derde partij uitvoerde tegen onze productieomgeving. Bij een volledige build met mij is jouw cloudaccount de productieomgeving. Er is geen vertrekkend personeel. Er is één persoon, en die zit bij de kickoff.

Inkoop is hier niet dom bezig. Het risico dat ze willen beheersen is echt, en bij een AI-feature build is het aantoonbaar groter dan bij een gewoon softwareproject, want het ding dat gebouwd wordt stuurt jouw data naar externe modelproviders en produceert output waar een gebruiker naar handelt. Het probleem is dat het formulier scoort op pass/fail. Draai het zo en je krijgt een van twee uitkomsten: je diskwalificeert de meest aanspreekbare leverancier op je shortlist, of je laat het bureau door dat precies weet welke vakjes aangevinkt moeten worden en in week drie een junior op de build zet.

De bruikbare zet is om te stoppen met de vragenlijst als poort en hem te gaan gebruiken om het risico te meten dat je op het punt staat te accepteren. Sommige vragen hebben een legitieme vervanger als de leverancier één engineer is. Sommige leggen een echt gat bloot dat in het contract en in de prijs thuishoort. En een paar zouden je moeten laten stoppen, omdat een zelfverzekerd antwoord erop nergens bewijs van is behalve van oefening.

## De regel die voor een bedrijf is geschreven, niet voor een persoon

"Beschrijf uw informatiebeveiligingsorganisatie, inclusief de rol die verantwoordelijk is voor security governance en de rapportagelijn naar de directie."

Daar bestaat geen eerlijk antwoord op vanuit een zzp'er, behalve: dat ben ik, en er is geen rapportagelijn. Wat ik je wél kan vertellen is wat ik feitelijk doe, en dat is een ander soort uitspraak. Ik werk vanaf één machine met full-disk encryptie en een hardwaresleutel voor MFA. Klantcode staat in jouw repository, niet in de mijne. Credentials staan in jouw secret manager, uitgegeven aan een account dat jij beheert. Ik bewaar geen productiedata lokaal, en de testdata die ik gebruik is wat we in week één hebben afgesproken te genereren of te maskeren.

Niks daarvan past in het vakje. Alles ervan is controleerbaar. Het gat tussen die twee zinnen is waar het hier over gaat, en als jouw proces geen manier heeft om een verifieerbare praktijk te accepteren in plaats van een onverifieerbare verklaring, dan wijst het proces precies de leveranciers af die je de waarheid vertellen. De moeite waard om ernaast te leggen: [de bezettingsvraag die de meeste SOW's overslaan](/blog/ai-build-named-engineer-clause), want "wie doet het werk eigenlijk" is de beveiligingsmaatregel die het meest uitmaakt en bijna nooit op het formulier staat.

## Wat AI leverancier due diligence echt kan verifiëren, en waar het naar gist

Splits het formulier in twee kolommen voordat je het verstuurt. Kolom één is alles wat je zelfstandig kunt bevestigen. Kolom twee is alles waar je een PDF vertrouwt.

![AI leverancier due diligence: waarom je checklist een zzp'er afwijst](/images/blog/ai-vendor-security-questionnaire/1.jpg)

Je kunt verifiëren: de KvK-inschrijving en het btw-nummer, het verzekeringscertificaat met de limieten en de verlengingsdatum (vraag om het certificaat, niet om de bewering dat er dekking is), een getekende verwerkersovereenkomst, referenties die je zelf belt in plaats van leest, de commit history zodra het werk begint, en de toegangslijst in je eigen identity provider. Je kunt de architectuur verifiëren, want je kunt de engineer vragen de dataflow te tekenen en die bij de eerste mijlpaal tegen de code aan te houden.

Je kunt niet verifiëren: dat een securitybeleidsdocument beschrijft wat de leverancier doet in plaats van wat een template zei. Iedereen kan een informatiebeveiligingsbeleid van veertien pagina's kopen en er zijn logo op zetten. Ik heb ze gezien van bureaus waarvan de engineers een API-key deelden in een Slack-kanaal. Een beleidsdocument is het artefact met het laagste signaal in het hele pakket, en het is meestal het document dat inkoop het zwaarst weegt omdat het als eerste binnenkomt.

Weeg dus kolom één. Bij een build-opdracht is je sterkste beheersmaatregel geen document dat de leverancier heeft geschreven. Het is het feit dat jij het cloudaccount bezit, jij de identiteit uitgeeft, en jij die in dertig seconden kunt intrekken.

## SOC 2 is hier de verkeerde vraag, en er is een eerlijke vervanger

SOC 2 is een audit van de beheersmaatregelen van een serviceorganisatie over haar eigen systemen, over een periode, getekend door een accountantskantoor. De vraag die het beantwoordt is: "kan ik de omgeving vertrouwen die deze leverancier namens mij draait". Als ik binnen jouw AWS- of Azure-tenant bouw, is er geen omgeving die ik namens jou draai. Er valt niets te scopen voor de auditor. Een SOC 2-rapport van een eenmanszaak, mocht je dat ooit aangeboden krijgen, dekt een laptop en een wachtwoordmanager, en kost meer dan het je vertelt.

De vervanger die het risico wél verlaagt, is overerving. Je draait zelf al op een gecertificeerd platform, dus schrijf de opdracht zo dat de build jouw controls erft in plaats van ze opnieuw te verzinnen:

- Al het werk gebeurt in cloudaccounts die jij bezit, met de facturatie op jouw naam. Stelt de leverancier voor om in zijn eigen account te bouwen en later te migreren, dan is dat een apart en veel groter gesprek over [wie de sleutels echt in handen heeft](/blog/ai-build-cloud-account-ownership).
- Identiteit wordt door jou uitgegeven, via jouw IdP, met MFA afgedwongen en least privilege beperkt tot de resources in de SOW. Geen gedeelde credentials, geen persoonlijke API-keys voor modelproviders.
- Access logging blijft in jouw tenant, waar de leverancier er niet aan kan komen.
- Offboarding is één access review op de laatste dag, uitgevoerd door je eigen team.
- De deviceëisen voor de leverancier staan in de SOW: schijfencryptie, schermvergrendeling, geen klantdata at rest buiten goedgekeurde opslag.

Dat pakket is een beter SOC 2-alternatief voor een freelancer dan welk certificaat ook, omdat elke regel ervan wordt afgedwongen door jouw systemen in plaats van beloofd door de zijne. Waar de SOC 2-achtige vragen oprecht wel blijven gelden, is de keten van subverwerkers: de modelproviders, de vectordatabase, de observability-leverancier. Dat zijn echte serviceorganisaties, die hebben wel rapporten en opties voor EU-dataresidentie, en zij zijn degenen die jouw data daadwerkelijk vasthouden.

## Een verwerkersovereenkomst op maat van één opdracht

De meeste verwerkersovereenkomsten die ik toegestuurd krijg zijn het SaaS-template van de koper, dat uitgaat van een multi-tenant platform dat jarenlang continu data verwerkt. Een build-opdracht is dat niet. Het is een afgebakende periode, een afgebakende dataset en een harde stop.

Artikel 28 eist nog steeds wat het eist: onderwerp en duur, aard en doel, categorieën betrokkenen en persoonsgegevens, verwerking uitsluitend op gedocumenteerde instructie, geheimhouding, maatregelen onder artikel 32, toestemming voor subverwerkers, bijstand bij rechten van betrokkenen, en verwijdering of teruggave aan het eind. Bij een verwerkersovereenkomst voor een AI build zit de echte onderhandeling in vier van die clausules.

Subverwerkers moeten de modelproviders expliciet noemen, met endpoint en regio, niet met een generieke regel "cloudserviceproviders". Roept de feature een Amerikaanse model-API aan, zet dat dan in de verwerkersovereenkomst en regel de doorgiftegrondslag netjes, in plaats van er tijdens een klantaudit achter te komen. Ik schreef een uitgebreider praktisch stuk over [bedrijfsdata naar OpenAI sturen onder de AVG](/blog/company-data-openai-gdpr-netherlands) waarin de retentie-instellingen en de doorgiftevraag verder uitgewerkt staan.

Testdata is de clausule die mensen overslaan. Developers hebben realistische data nodig om tegenaan te bouwen, en de snelste route is een productie-export, wat ook de snelste route is naar een meldplichtig incident. Spreek de maskering of synthese af vóór week één, niet als de pipeline al draait op [een ruwe export die de AVG niet haalt](/blog/ai-feature-build-test-data-gdpr).

Verwijdering aan het einde van de opdracht moet ook lokale werkkopieën dekken, niet alleen de gedeelde schijf. En het auditrecht hoort proportioneel te zijn: een interview, een doorloop van de dataflow en toegang tot de repository is een echte audit van een eenmansleverancier. Eisen dat je ter plaatse zijn thuiskantoor mag inspecteren, is theater.

## Beroepsaansprakelijkheid: wat het dekt, en het gat dat niemand beprijst

Een beroepsaansprakelijkheidsverzekering voor een AI-consultant dekt claims tegen de leverancier voor nalatig werk, tot een limiet per claim en per jaar. Die is het hebben waard en het opvragen van het certificaat waard. Het is geen herstelplan voor jouw project, en de vragenlijst legt nooit uit waarom.

Drie dingen om te begrijpen voordat je de verzekeringsregel als vinkje behandelt. Ten eerste zit aansprakelijkheid voor datalekken vaak in een aparte cyberpolis en niet in de beroepsaansprakelijkheid, dus "wij zijn verzekerd" en "wij zijn verzekerd voor een datalek" zijn verschillende zinnen. Vraag welke polis op welke gebeurtenis reageert. Ten tweede beperkt vrijwel elke SOW die je tekent de aansprakelijkheid van de leverancier, vaak tot de onder de overeenkomst betaalde vergoeding, en die cap zit vóór de verzekeringslimiet. De polislimiet is niet wat je kunt verhalen als de cap lager ligt. Ten derde, en dat is het echte gat: jouw eigen schade als een build ontspoort, de herbouwkosten, de uitgestelde launch, de interne uren, is in de praktijk geen verzekerbare claim tegen je leverancier.

Daarmee is de verzekeringsvraag een hygiënecheck, en zit je werkelijke bescherming in de structuur. Die zit in betaling per mijlpaal, in een opleverclausule die je niet met een telefoontje kunt afdoen, en in het kiezen van een [contractvorm waarvan je het risico begrijpt](/blog/fixed-price-vs-time-materials-ai-build). Ik geef een koper liever een SOW met stage gates en werkbare acceptatiecriteria dan een hogere polislimiet.

## Een incident-SLA die niet doet alsof er een team op piket zit

"Leverancier bevestigt P1-incidenten binnen 15 minuten, 24x7x365."

Dat teken ik niet, en geen enkele eerlijke zelfstandige engineer of shop van drie man zou dat moeten doen. Eén persoon slaapt, gaat op vakantie en zit af en toe in een vliegtuig. Een leverancier die het tekent heeft het óf niet gelezen, óf is niet van plan het na te komen, en je komt er zondag om 02:40 achter welke van de twee het is.

Wat wel tekenbaar is, en wat ik wel teken:

- De meldplicht van de verwerker onder artikel 33(2): word ik bekend met een inbreuk op persoonsgegevens, dan hoor jij het zonder onredelijke vertraging, zodat je FG de 72-uursklok naar de Autoriteit Persoonsgegevens kan laten lopen. Die plicht hangt niet af van personeelsomvang.
- Een reactievenster tijdens afgebakende kantooruren, met die uren opgeschreven, plus een best-effort route buiten kantooruren zonder beloofde tijd.
- Severity-definities die iets betekenen voor een AI-feature. Een storing bij een modelprovider, een kostenpiek, een foute maar zelfverzekerde output die bij een klant terechtkomt, en datablootstelling zijn vier verschillende pagina's in het runbook.
- Een benoemde escalatie aan jouw kant die kan handelen zonder mij, want dat is het deel dat storingen echt verkort. De oplevering die dit laat werken is een geschreven runbook dat je eigen piket kan uitvoeren: kill switch, fallback-pad, hoe je de feature uitzet zonder deploy. Ik houd [een incidentrunbook](/blog/ai-incident-response-runbook) als build-deliverable om precies deze reden.
- Een vastgelegde terugvaloptie bij onbeschikbaarheid van de leverancier: wie heeft er verder toegang tot de repository, en wat doet jouw team als ik een week onbereikbaar ben.

Dat pakket levert je in de echte wereld sneller herstel op dan een clausule van 15 minuten van iemand die ligt te slapen.

## Drie vragen die een echt antwoord scheiden van een ingestudeerd antwoord

Heb je maar twintig minuten met de leverancier voor ondertekening, sla dan het formulier over en stel deze.

**"Noem elke subverwerker die onze data gaat zien, en vertel me de retentie-instelling die je bij elk van hen hebt."** Een echt antwoord noemt de modelprovider en het specifieke endpoint, zegt of zero-retention of enterprisevoorwaarden gelden, en noemt de regio. Een ingestudeerd antwoord zegt "wij werken met enterprise-grade providers met industriestandaard beveiliging".

**"Tot welke van onze systemen heb je op dag één toegang, en wie haalt die toegang weg op de laatste dag?"** Het antwoord hoort kort en specifiek te zijn, en moet het verwijderen bij jouw team beleggen. Kan de leverancier zijn eigen toegang niet opsommen, dan merkt hij ook niet dat die te ruim is.

**"Wat staat er in je aansprakelijkheidsbeperking, en wat gebeurt er feitelijk als de build te laat is of de feature de acceptatie niet haalt?"** Dit is de vraag die de securityvragenlijst nooit stelt, en het is de vraag waar het geld zit. Een leverancier die dit kort en helder beantwoordt, in termen van mijlpalen, acceptatiecriteria en wat er hoe dan ook wordt opgeleverd, heeft over falen nagedacht. Wie uitwijkt naar "dat is ons nog nooit overkomen", vertelt je dat ze dat niet hebben gedaan.

Due diligence op een AI build komt grotendeels hierop neer: uitvinden of degene die antwoordt het ding eerder heeft gebouwd en weet waar het breekt, of dat hij de vragenlijst eerder heeft ingevuld. Een uitgebreidere versie van dat proces staat in mijn stuk over [leveranciersselectie als proces in plaats van een pitchbeoordeling](/blog/ai-build-vendor-selection-process).

Een Full Build bij mij loopt zes tot twaalf weken, end to end, met één senior engineer die eigenaar is van de feature en de verwerkersovereenkomst, de opleverclausule en de incidentvoorwaarden persoonlijk tekent. De scope, inclusief waar ik wel en niet voor kan tekenen, staat op de [servicespagina](/services), en heb je nu een vragenlijst openstaan, dan kun je me de ongemakkelijke regels sturen via [contact](/contact) en krijg je per regel een recht antwoord voordat je beslist.
