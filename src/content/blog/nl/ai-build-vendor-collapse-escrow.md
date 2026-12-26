---
title: "Broncode escrow AI build dekt maar een derde van je risico"
description: "Een standaardclausule voor broncode escrow AI build dekt faillissement, maar niet overname, infratoegang, eval-sets of fine-tune-artefacten — dit mist er vaak."
published: "2026-12-26"
tags: ["broncode escrow", "AI build", "leveranciersrisico", "SOW", "continuïteit"]
ogImage: "/images/blog/ai-build-vendor-collapse-escrow/cover.jpg"
primaryService: "ai-features"
---
De meeste continuïteitsbescherming in een AI-buildcontract is geschreven voor een leverancier die nog bestaat. De opleverclausule gaat ervan uit dat er iemand is om op te leveren. De naamclausule gaat uit van een bedrijf dat die engineer nog in dienst heeft. Het zijn allebei goede clausules en ik pleit voor allebei, maar geen van beide dekt het scenario waar kopers zich werkelijk zorgen over maken als ze een paar dagen verwijderd zijn van het tekenen van een fixed-price SOW van zes tot twaalf weken met een studio van drie man: de studio houdt op een bedrijf te zijn. Dat gat moet een clausule voor **broncode escrow AI build** dichten, en in de meeste concepten die ik lees dicht hij er ongeveer een derde van.

Wat volgt is een hypothetische casus, gebouwd naar de vorm van die zorg en niet naar een echte opdracht. Een middelgroot Nederlands SaaS-bedrijf, een documentextractie-feature, een studio van drie man in Utrecht, een getekende statement of work, en een KvK-uitschrijving die in week negen wordt ingediend. Ik loop langs wat een standaard escrowclausule die dag in handen van de koper zou hebben gelegd, en wat ze zou hebben achtergelaten.

De korte versie van mijn conclusie: de repository is het goedkoopste wat je kwijtraakt.

## De clausule die iedereen tekent, en de faalmodus die hij niet dekt

Open tien SOW's van kleine AI-leveranciers en je vindt continuïteit op een van twee plekken geregeld. Of er staat een oplevering-sectie ("Leverancier levert documentatie en een kennisoverdrachtsessie bij afronding"), of er staat een staffing-sectie die de lead engineer bij naam noemt en vervanging inperkt. Ik heb eerder geschreven waarom [de formulering van een opleverclausule meer uitmaakt dan het bestaan ervan](/blog/ai-build-handover-clause-sow) en waarom [de meeste SOW's de bezettingsvraag volledig overslaan](/blog/ai-build-named-engineer-clause).

Lees die twee clausules eens als continuïteitsinstrument en het probleem springt eruit. Het zijn prestatieverplichtingen. Ze binden een wederpartij. Valt die wederpartij weg, dan is er niemand meer om ze na te komen, en een prestatieverplichting tegen een uitgeschreven BV is waard wat je zou verwachten.

De tweede faalmodus is stiller en komt vaker voor dan faillissement. Het bureau klapt niet om, het wordt overgenomen. Het contract loopt door, de facturen blijven komen, en de twee engineers die jouw retrieval-pipeline daadwerkelijk begrepen nemen hun uitkoopsom en zijn binnen het kwartaal weg. Er is niets in de SOW geschonden. De naamclausule zegt meestal dat vervanging moet gebeuren door "een vervanger van gelijkwaardige senioriteit", en de overnemende partij levert die vrolijk. Gelijkwaardige senioriteit is geen gelijkwaardige context.

## Week negen: een KvK-uitschrijving en een halfafgebouwde extractiepipeline

In de hypothetische casus is de build een documentextractiedienst voor inkomende leveranciersfacturen. Twaalf weken fixed price, vier mijlpalen, mijlpaal drie afgetekend eind week acht. In week negen krijgt de CTO van de koper een korte mail: de studio staakt haar activiteiten, de KvK-melding is gedaan, het resterende werk kan niet worden afgemaakt. Geen kwade wil, geen drama. De ene oprichter had een gezondheidsprobleem en de andere een baanaanbod.

![Broncode escrow AI build dekt maar een derde van je risico](/images/blog/ai-build-vendor-collapse-escrow/1.jpg)

Dit is wat de koper op dat moment in handen heeft. Een GitHub-organisatie die eigendom is van de studio, waarin de CTO van de koper is toegevoegd als member en niet als owner. Een staging-omgeving die draait in het eigen AWS-account van de studio, onder hun partnercredits. API-keys voor OpenAI en een Nederlandse OCR-leverancier, uitgegeven op de accounts van de studio. Een Notion-space met de architectuurnotities. Eén Loom-opname uit mijlpaal twee. Een eval-set van ruwweg 400 gelabelde facturen die de engineer van de studio met de hand heeft opgebouwd in week drie tot vijf, opgeslagen in een private bucket. En een Mistral fine-tune, getraind op een afgeleide versie van die set, geserveerd via een endpoint waar de koper nog nooit op heeft ingelogd.

De IE-clausule zegt dat alle deliverables en work product bij betaling worden overgedragen aan de koper. Die clausule klopt, is afdwingbaar, en is in week negen vrijwel nutteloos, omdat overdracht van eigendom iets anders is dan bezit van artefacten. Eigendom vertelt je waar je recht op hebt. Het vertelt je niet waar het staat of wie op de knop kan drukken.

## Broncode escrow AI build: wat het vrijgeeft en op welke trigger

Een klassieke source code escrow is een driepartijenovereenkomst: koper, leverancier en een escrow-agent. De leverancier deponeert op afgesproken momenten een build van de broncode. Bij een gedefinieerde release-gebeurtenis geeft de agent de deponering aan de koper, samen met een licentie om de code te gebruiken en te wijzigen. In Nederland worden die doorgaans zo opgezet dat de licentie vooraf wordt verleend en pas uitoefenbaar wordt bij de trigger, juist omdat een licentie waarover je na een faillissement nog met een curator moet onderhandelen geen licentie is waar je op wilt bouwen. Laat je eigen jurist de constructie nalopen; de structuur telt zwaarder dan het merk van de escrowdienst.

In deze casus zou escrow precies hebben gewerkt zoals bedoeld, en zou de koper alsnog vastzitten. Drie redenen.

**Depotfrequentie.** De meeste regelingen die ik heb gezien schrijven kwartaaldeponeringen voor, of deponering per mijlpaal. Een build van twaalf weken heeft daar hooguit vier van. Een depot bij mijlpaal drie is zes weken aan commits verouderd tegen de tijd dat iemand het opent, en in een AI-build zitten juist in die zes weken de promptiteraties en het afstellen van retrieval.

**Omvang van het depot.** Het standaardschema dekt broncode, buildscripts en documentatie. Het dekt geen datasets, geen modelgewichten, geen API-credentials en geen cloudconfiguratie, omdat de template geschreven is voor enterprisesoftware uit een tijd waarin de binary het product was. Niemand heeft Bijlage 2 bijgewerkt voor machine learning.

**Definitie van de trigger.** Insolventietriggers zijn meestal opgesteld rond faillissement en surseance van betaling. Een vrijwillige KvK-uitschrijving door een gezonde maar uitgeputte tweemansstudio past daar mogelijk op geen enkele manier in. Een overname evenmin, tenzij je een change-of-control-trigger hebt uitonderhandeld, iets waar kleine leveranciers zich tegen verzetten en wat vrijwel geen template standaard bevat.

De koper krijgt dus de repo. De repo was nooit het knelpunt. Een competente senior engineer leest 11.000 regels Python in twee dagen.

## De drie assets die meer waard zijn dan de repository

Rangschik wat je werkelijk verliest als een leverancier verdampt, en de code komt op de derde plaats.

**Infratoegang staat op één.** Draaide de build in het cloudaccount van de leverancier, dan bezit je de omgeving niet, noch de IAM-policies, de secrets manager, de queueconfiguratie of de logs die je vertellen hoe het productieverkeer eruitzag. Dat reconstrueren vanuit een repository kost weken, geen dagen, en het zijn weken gokwerk. Dit is het goedkoopste wat je vóór ondertekening kunt rechtzetten, en ik heb de hele redenering uitgeschreven in [wie er echt root heeft op je AI-buildinfrastructuur](/blog/ai-build-cloud-account-ownership). Jouw account, jouw org, de leverancier krijgt scoped rollen. Geen uitzonderingen voor "met onze credits gaat het sneller".

**De eval-set staat op twee.** Die 400 gelabelde facturen vertegenwoordigen een specifiek en duur oordeel: wat geldt als een correcte extractie voor dit bedrijf, inclusief de twijfelgevallen waar iemand een knoop over moest doorhakken. Dat werk zit niet in de code en is niet reproduceerbaar vanuit de code. Raak je het kwijt, dan kan je opvolger niet vaststellen of zijn wijzigingen iets verbeterd hebben, wat betekent dat de eerste zes weken na overname opgaan aan het herbouwen van het meetinstrument in plaats van aan shippen. Een [continuous eval loop](/blog/llm-evaluation-production-continuous-eval) is een asset op de balans van de build, en hoort incrementeel opgeleverd te worden in plaats van aan het eind.

**Fine-tune-artefacten staan op drie.** Basismodel, exact trainingsbestand, hyperparameters, het provideraccount waaronder de job draaide, en de resulterende model-identifier. Zonder het trainingsbestand kun je niet hertrainen wanneer het basismodel wordt uitgefaseerd, en basismodellen worden uitgefaseerd. Zonder toegang tot het hostingaccount kun je niet eens serveren wat je bezit. "Wij zijn eigenaar van het model" en "wij kunnen het model dinsdag serveren" zijn twee verschillende zinnen.

Geen van die drie past netjes in een standaard escrowschema, en daarom dwing ik ze liever in continue oplevering dan in een kluis.

## Afhankelijkheid van één leverancier is een risico dat je kunt beprijzen

CTO's boeken het wegvallen van een leverancier doorgaans weg onder bezettingsrisico, waar het een schouderophalen oplevert. Boek het onder continuïteitsrisico en je kunt er een bedrag aan hangen, wat het gesprek met je CFO verandert.

Dat bedrag is: hoeveel weken en hoeveel geld kost het een nieuwe senior engineer om de staat te bereiken waarin de oude leverancier zat. Noem het overnamekosten. In mijn ervaring [wordt een overname van een half gebouwde AI-feature eerder op nul dan op de helft geprijsd](/blog/ai-feature-build-takeover-stalled-project), omdat de binnenkomende engineer geen eigenaarschap neemt over code die hij niet kan meten. Mét infratoegang, een eval-set en de trainingsartefacten in handen is diezelfde overname een reële korting op een herbouw vanaf nul. Zonder die drie is de korting grotendeels denkbeeldig.

Dat betekent dat elk ontbrekend artefact zich laat vertalen naar weken blootstelling die je vóór ondertekening kunt inschatten. Diezelfde schatting is ook het eerlijke antwoord op de vraag of een fixed-price-structuur wel het risico draagt dat jij denkt, iets wat je beter vroeg uitzoekt wanneer je [kiest tussen fixed price en nacalculatie](/blog/fixed-price-vs-time-materials-ai-build).

## Escrowvoorwaarden die bij een fixed-price build passen zonder de leverancier te beledigen

Kleine leveranciers lezen een escrow-eis als wantrouwen, en soms hebben ze gelijk. De framing die werkt is continuïteit, niet argwaan, en in de goedkoopste variant komt er nauwelijks een escrow-agent aan te pas.

- Depotfrequentie gekoppeld aan commits, niet aan kwartalen. Een gespiegelde private repository in je eigen GitHub-org, wekelijks gepusht door CI, kost niets en haalt het verouderingsprobleem volledig weg.
- Bijlage 2 herschreven voor AI. Noem de datasets, de gelabelde eval-set inclusief labelrichtlijnen, trainingsbestanden, model-identifiers, promptversies en infrastructure-as-code. Staat het er niet in, ga er dan van uit dat het niet is gedeponeerd.
- Een change-of-control-trigger naast insolventie, plus een gewone staking-van-bedrijfsactiviteiten-trigger die niet afhangt van een gerechtelijke indiening om af te gaan.
- Een releasetest. Eén keer tijdens de build pakt jouw engineer het depot en zet het systeem op in een schone omgeving. Een ongetest depot is een geloof, geen beheersmaatregel.

De meeste leveranciers die ik ken doen liever de wekelijkse mirror en de assetlijst dan dat ze over een formele escrowovereenkomst gaan onderhandelen, en de koper komt er beter beschermd uit. De betaalde escrowroute verdient zichzelf terug wanneer er iets is dat je echt niet zelf in handen kunt hebben, meestal eigen leveranciers-tooling die de studio over meerdere klanten hergebruikt.

## Drie vragen om te stellen vóór de melding, niet erna

Stel ze in het leveranciersgesprek, niet in een redline-ronde.

1. **In wiens cloudaccount draait dit op dag één, en in wiens op dag negentig?** Elk antwoord waarin het account van de leverancier voorkomt voor productie is een heronderhandeling.
2. **Wanneer landt de eval-set in mijn repository?** "Bij oplevering" betekent dat je tot het eind geen instrument hebt, en helemaal geen als dat eind nooit komt.
3. **Als je volgende maand zou stoppen, wat zou ik dan nodig hebben dat niet in de repo zit?** Een leverancier die over continuïteit heeft nagedacht beantwoordt dit in dertig seconden met een concrete lijst. Eentje die dat niet heeft gedaan zegt "alles zit in de repo", wat het verkeerde antwoord is en een bruikbaar signaal. Het past goed bij de rest van de [technische vragen die het waard zijn om vóór ondertekening te stellen](/blog/vet-ai-vendor-before-you-sign).

Een Full Build met mij, zes tot twaalf weken end to end, is zo ingericht dat je hier geen kluis voor nodig hebt: jouw cloudaccounts, jouw repository vanaf commit één, de eval-set die meegroeit en wordt opgeleverd, en een engineer bij naam die het ding tot en met de oplevering bezit. Sta je op het punt met iemand anders te tekenen en wil je een tweede blik op de continuïteitsvoorwaarden, dan staat de scope op [de dienstenpagina](/services) en bereik je me direct via [contact](/contact).
