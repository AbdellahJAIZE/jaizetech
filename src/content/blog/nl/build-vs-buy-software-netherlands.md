---
title: "Build vs buy software bij AI: wie bezit de integratie?"
description: "Build vs buy software bij AI-features is geen prijsvraag maar een eigendomsvraag: wie bouwt de pipeline, rechten en workflow die de leverancier overslaat?"
published: "2026-12-09"
tags: ["build vs buy software", "AI-features", "softwareontwikkeling", "systeemintegratie", "vendor management"]
ogImage: "/images/blog/build-vs-buy-software-netherlands/cover.jpg"
primaryService: "ai-features"
---
De meeste build vs buy software-beslissingen worden genomen in een spreadsheet met twee kolommen: drie jaar licentiekosten aan de ene kant, engineer-weken maal een dagtarief aan de andere. De spreadsheet zegt bijna altijd kopen. Vervolgens blijkt het ding dat het budget echt beschadigt in geen van beide kolommen te staan, want het integratiewerk zit in een backlog die niemand prijst tot na het ondertekenen.

Bij AI-features herhaalt dat patroon zich opvallend trouw. Een bedrijf tekent een jaarlicentie in de overtuiging dat het een capability heeft gekocht. Vijf weken later schrijven twee engineers een syncservice, een auth-bridge, een reconciliatiejob en een eigen beoordelingsscherm, omdat de workflow van de leverancier niet past op de manier waarop het bedrijf de beslissing feitelijk neemt. Op dat moment is er betaald voor een licentie én een ongeplande build gefinancierd, en is noch de modellaag noch de glue eigendom.

De bruikbare beslissing is dus niet kopen versus bouwen. Het is: welke van de twee doe ik, en weet ik dat vóór ik teken.

## Build vs buy software is een eigendomsvraag, geen prijsvergelijking

Kopen betekent dat je iemand anders zijn datamodel en iemand anders zijn workflow accepteert in ruil voor het niet onderhouden ervan. Dat is een goede ruil zodra jouw workflow dicht bij generiek zit. Salarisadministratie, mail, error tracking, transactionele e-mail. Niemand moet die bouwen.

AI-features breken die ruil om een specifieke reden: de leverancier verkoopt juist het deel dat inmiddels het goedkoopst te assembleren is. Een volledige AI-feature heeft ruwweg zeven lagen (ingestie, opslag en retrieval, modelorkestratie, evaluatie, applicatielaag, rechten, operations), en ik heb eerder beschreven hoe [de meeste offertes er maar drie van beprijzen](/blog/full-ai-feature-build-scope-cost). Een leverancier bezit doorgaans laag drie en een stuk van vier. Alles wat jouw data, jouw gebruikers en jouw beslisregels raakt, blijft bij jou. De licentie verkleint dat werk niet, hij verstopt het achter een demo.

De kostenrekening is daarmee pas de tweede vraag. De [kostenvergelijking voor build vs buy bij AI-features](/blog/build-vs-buy-ai-features) is het waard om te maken, en ik heb hem gemaakt met CTO's die terecht concludeerden dat kopen won. Maar reken met de volledige kosten, inclusief de integratie die je nog niet hebt gescope, anders is de uitkomst decoratie.

## Drie plekken waar "kopen" stiekem bouwen wordt

Alle drie duiken ze op vóór week drie van de implementatie, en geen enkele komt voorbij in het verkoopgesprek. Als je ze voor jouw eigen situatie kunt voorspellen, weet je wat je tekent.

![Build vs buy software bij AI: wie bezit de integratie?](/images/blog/build-vs-buy-software-netherlands/1.jpg)

**De datapipeline.** De leverancier heeft jouw documenten, tickets, orders of productdata nodig in hun vorm, in hun tenant, continu. Iemand moet de extractie schrijven, de veldnormalisatie, de deduplicatie, de incrementele sync, de backfill van historie, en de redactiestap als er persoonsgegevens in zitten. Leveranciers weigeren hier zelden te helpen. Ze bezitten het ook zelden, want dat kan niet: het rare deel zit altijd aan jouw kant. Als jouw records in een twaalf jaar oud ERP met een stored-procedure-interface leven, is dat jouw engineering, en het lijkt sterk op [het legacy-integratiewerk dat ik steeds terugvind bij AI-builds](/blog/ai-feature-legacy-system-integration).

**Het rechtenmodel.** Dit is het meest betrouwbaar onderschatte onderdeel. Leverancierproducten drukken rechten uit in workspaces, rollen en seats. Echte bedrijven drukken ze uit per klant, per vestiging, per dossier, per contract, vaak met uitzonderingen die in een tabel staan die iemand handmatig bijhoudt. Als die twee modellen niet op elkaar passen, bouw je een proxyservice vóór de leverancier-API die elk verzoek opnieuw toetst aan je eigen autorisatielogica, plus een provisioningjob om seats en groepen in sync te houden met je identity provider. Dat zijn weken, en het zijn security-gevoelige weken.

**De workflowlogica.** Het product van de leverancier produceert een output. Jouw bedrijf heeft een beslissing nodig, met een reviewwachtrij voor gevallen met lage confidence, een escalatiepad, een audit trail, en een write-back naar het systeem van vastlegging zodat het resultaat daadwerkelijk iets verandert. Leveranciers stoppen bij de output, omdat precies daar elke klant anders is. Het gat tussen "het model heeft het factuurtotaal eruit gehaald" en "de factuur is goedgekeurd en geboekt" is waar het grootste deel van die tien weken verdwijnt.

## Waarom de demo de integratiestaart nooit laat zien

De demo is niet oneerlijk. Hij is accuraat over het product en stil over de naad, en dat is iets anders. Een goede demo gebruikt de sampledataset van de leverancier, een single-tenant sandbox, schone input, geen rate limits, en geen vraag over wat er bij de derde retry gebeurt.

De staart bestaat uit de saaie dingen die alleen onder jouw eigen data verschijnen: foutsemantiek als hun API een gedeeltelijk resultaat teruggeeft, idempotentie wanneer je syncjob twee keer loopt omdat een worker is herstart, wat hun sandbox niet deelt met productie, hoe ver terug ze een backfill accepteren, en of hun outputkwaliteit overeind blijft op jouw documenten in plaats van hun voorbeelden. Voor dat laatste heb je nog steeds je eigen evaluatieharnas nodig. Een nauwkeurigheidsclaim van een leverancier is gemeten op een corpus dat jij nooit hebt gezien, en daarom [liegt 98% nauwkeurigheid op extractie meestal](/blog/document-extraction-poc-audit) zodra het jouw echte instroom tegenkomt.

Vóór het tekenen zijn de [technische vragen die je een AI-leverancier stelt](/blog/vet-ai-vendor-before-you-sign) meer waard dan nog een referentiegesprek. De korte versie: vraag ze om op schrift te zetten uit welke systemen hun product in jouw omgeving moet lezen en naar welke het moet schrijven, en wie die code schrijft.

## Een uitgewerkt voorbeeld: een licentie plus tien weken

Dit is een geconstrueerd voorbeeld, geen klant. De cijfers zijn verzonnen om de vorm te laten zien, en die vorm is wat ik herhaaldelijk tegenkom.

Een Nederlands logistiek bedrijf met rond de veertig planners wil stoppen met het handmatig intikken van transportorders. Orders komen binnen als mailbijlagen: pdf's, gescande vrachtbrieven, af en toe een foto van een papieren document. Een leverancier verkoopt document-naar-order-extractie met een overtuigende pilot op vijftig voorbeeldbestanden. Jaarlicentie, pilot in drie weken, geen engineers nodig. De business case is makkelijk goedgekeurd.

Wat de implementatie dan blijkt te vragen: een mailintakeservice, want de leverancier neemt data op via API en niet via een gedeelde mailbox met twintig jaar doorstuurregels. Een mappinglaag, want de leverancier geeft zijn eigen orderschema terug en het TMS wil referentienummers in een formaat dat het TMS streng valideert. Zichtbaarheid per vestiging, want een planner in Venlo mag de klanttarieven van Rotterdam niet zien en het product kent één workspace. Een reviewwachtrij, want een verkeerd gewicht of incoterm kost echt geld en de planners willen alles onder een confidence-grens zelf goedkeuren. Een reconciliatiejob, want de leverancier verwerkt een document soms opnieuw en het TMS mag geen dubbele order krijgen.

Dat zijn twee engineers voor ongeveer tien weken, bovenop een licentie. Er is niets misgegaan. De leverancier deed precies wat hij beloofde. Het bedrijf besloot alleen te bouwen zonder ooit te besluiten te bouwen, en het deel dat het nu voor altijd onderhoudt is het deel dat niemand heeft ontworpen.

## Wat een volledige build naar voren haalt en kopen alleen uitstelt

Een volledige build is niet automatisch het goede antwoord. Het is het antwoord dat de kosten aan het begin zichtbaar maakt in plaats van ze in sprintplanning te ontdekken. Als je het geheel laat bouwen, beprijs je de pipeline, het rechtenmodel en de beslisworkflow vooraf, omdat ze in het scopedocument staan. De vendor integration cost in het andere pad is net zo reëel, hij komt alleen binnen als ongeplande werklast bij een team dat al een roadmap had.

Het tweede dat je naar voren haalt is eigendom. Één codebase in plaats van een naad tussen twee. Jouw schema, jouw prompts, jouw evals, jouw logs, jouw deploy. Als het model dat je gebruikt wordt uitgefaseerd of opnieuw beprijsd, pas je een provider-adapter aan in plaats van een contractonderhandeling te openen. En je kunt acceptatiecriteria op de hele feature leggen in plaats van op de schijf van de leverancier.

Het eerlijke tegengewicht: bij een volledige build bezit je het onderhoud vanaf dag één, en dat is een verplichting die veel teams in de andere richting onderschatten. Als jouw workflow echt generiek is: koop, en accepteer de kleine integratie. Waar ik tegen argumenteer is het middengeval, waarin een bedrijf de makkelijke 30% koopt en de moeilijke 70% stil bouwt. Dat is ook de vorm achter de meeste [no-code AI-stacks die uiteindelijk herbouwd worden](/blog/no-code-ai-tool-rebuild).

## Drie vragen voordat je iets ondertekent

Stel ze aan de leverancier en aan je eigen team, en schrijf de antwoorden op.

1. **Uit welke systemen moet dit lezen en naar welke moet het schrijven, en wie schrijft die code?** Maak er een lijst van met namen van systemen en namen van mensen. Als jouw engineers meer dan twee keer voorkomen, koop je een component voor een build.
2. **Welke van onze rechtenregels kan jullie product native uitdrukken?** Pak je drie meest ongemakkelijke toegangsregels, inclusief de uitzonderingen, en vraag de leverancier ze in hun model te laten zien. Niet beschrijven. Laten zien.
3. **Waar stopt de output en begint de beslissing?** Alles tussen die twee punten bouw en onderhoud jij, voor altijd. Schat het in vóór je tekent, al is het grof.

Een beslisflow die voor mij blijft werken:
Bezit de leverancier de datapipeline end-to-end?          nee -> je bouwt
Kan hun rechtenmodel onze echte regels uitdrukken?        nee -> je bouwt
Landt hun output in ons systeem van vastlegging,
  met review en audit, zonder eigen code?                 nee -> je bouwt

0x "je bouwt" -> kopen, schoon
1x            -> kopen, en de integratie expliciet begroten
2x of 3x      -> een volledige build laten prijzen en eerlijk vergelijken

## Vragen die kopers echt stellen

**Is kopen altijd goedkoper voor een AI-feature?**
Nee, en de vergelijking wordt meestal op de verkeerde grondslag gemaakt. Licentie plus integratie plus doorlopend onderhoud van je eigen glue is het getal dat je tegen een build moet zetten. Zodra de integratie meer dan een paar weken custom AI-integratiewerk is, sluit het gat snel, en blijf je zitten zonder eigendom van de kern.

**Hoe schat ik vendor integration cost in vóór het tekenen?**
Noteer elk systeem dat data moet aanleveren of resultaten moet terugkrijgen, en noteer daarnaast je autorisatieregels en je uitzonderingsafhandeling. Laat een engineer per regel een weekinschatting zetten. Die is onvolmaakt en nog steeds tien keer beter dan nul aannemen. Dit is ook het moment waarop een korte technische review zichzelf terugbetaalt: vóór het contract, niet erna.

**Kunnen we met een leverancier beginnen en later bouwen?**
Soms, en het is een verdedigbare strategie zolang je je datapipeline en je evals vanaf het begin aan jouw kant van de lijn houdt. Wat de migratie doodt, is de leverancier het systeem van vastlegging laten worden. Houd vanaf dag één je eigen kopie van input en output.

**Wie moet de integratiecode bezitten, wij of de leverancier?**
Jij, met je eigen engineers of een externe die het overdraagt. Integraties die de leverancier schrijft zijn vaak ongedocumenteerd, niet geversioneerd in jouw repo, en stil afhankelijk van een interne API die verandert. Als je ervoor betaalt, hoort het in jouw codebase met tests.

Als het eerlijke antwoord "kopen betekent hier al bouwen" is, past een **AI feature full build**: zes tot twaalf weken, backend, frontend, modelintegratie, infrastructuur en deploy end-to-end in handen van één senior engineer, met een schone overdracht aan je team. Hoe wij dat scopen staat op de [servicespagina](/services), en als je een nog niet ondertekend leveranciercontract op je bureau hebt en een tweede lezing wil op de integratiestaart, [neem contact op](/contact).
