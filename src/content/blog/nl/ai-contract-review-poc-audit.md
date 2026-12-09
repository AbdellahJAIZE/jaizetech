---
title: "AI-contractreview POC-audit: waarom je pilot niets bewijst"
description: "Een AI-contractreview POC-audit test blast radius, niet accuracy. Lees waarom je pilot op schone contracten de uitrol niet dekt."
published: "2026-12-09"
tags: ["AI-contractreview", "POC-audit", "legal tech", "contractmanagement", "AVG compliance"]
ogImage: "/images/blog/ai-contract-review-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
De aanname die eerst gesloopt moet worden: dat een geslaagde pilot op twintig contracten je iets vertelt over het eenentwintigste. Een AI-contractreview POC-audit bestaat omdat dat meestal niet zo is. De pilot meette of de tool een clausule kan lezen. Een uitrol over de hele praktijk stelt een andere vraag: of je de tool kunt vertrouwen met materiaal dat onder je geheimhoudingsplicht valt, op documenten die binnenkomen als gescande markups met drie bijlagen via verwijzing, terwijl de advocaat die de output nakijkt vier uur heeft en geen tijd om te controleren waar het model stil over bleef.

Dat zijn niet dezelfde test, en juridische teams blijven de eerste draaien en het resultaat rapporteren alsof het de tweede beantwoordde. Ik zie hetzelfde gat bij pilots in finance, recruitment en documentextractie, dus dit is geen tekortkoming van de advocatuur. Het is wat er gebeurt als degene die een tool evalueert ook degene is die wil dat het werkt.

Wat volgt is een vergelijking: wat de pilot van de leverancier daadwerkelijk aantoont, naast wat vastgesteld moet zijn voordat echte deal flow door een contract review AI tool gaat.

## De demo beantwoordt een capability-vraag, de audit een blast-radius-vraag

Een leverancierspilot is ontworpen om kunnen te laten zien. Vindt hij de aansprakelijkheidsbeperking, markeert hij een non-standaard vrijwaring, stelt hij een redline voor die klopt met je playbook. Op een schone MSA doen moderne modellen dat goed, en het eerlijke antwoord is dat die capability grotendeels echt is.

De audit vraagt wat er gebeurt als hij fout zit, want dat gaat gebeuren, en niemand heeft besloten wie dat opvangt. Die twee vragen leveren volkomen ander bewijs op. Capability-bewijs is een score. Blast-radius-bewijs is een lijst: op welke documenttypes de tool stilletjes degradeert, welke clausulecategorieën hij onder-flagt in plaats van verkeerd flagt, waar de output daarna naartoe gekopieerd wordt, en wat de praktijk heeft vastgelegd over wie het nakijkt. Tijdens een pilot leest de partner die de tool binnenhaalde elke output persoonlijk na. Die reviewer verdwijnt bij schaal, en niets in de pilot meette wat er zonder hem gebeurt.

Het praktische gevolg: een legal AI pilot audit hoort meer tijd aan het faalpad te besteden dan aan accuracy. Accuracy op je eigen corpus is het meten waard, maar het is de goedkoopste bevinding in het rapport.

## Benchmarksets zijn schoon, en de documenten die je geld kosten niet

Vraag waar de pilot op gedraaid heeft. Het gebruikelijke antwoord is een map met NDA's, een paar MSA's, een verwerkersovereenkomst, misschien een huurcontract. Native PDF's of Word-bestanden. Definitieve, ondertekende versies. Losse, zelfstandige documenten.

![AI-contractreview POC-audit: waarom je pilot niets bewijst](/images/blog/ai-contract-review-poc-audit/1.jpg)

Beschrijf nu het volgende contract dat echt op je bureau landt. Een overeenkomst van zestig pagina's in het template van de tegenpartij, aangeleverd als PDF-print van een Word-document waarin de tracked changes nog zichtbaar zijn als gekleurde doorhalingen. Bijlage 2 definieert de serviceniveaus en kwam los mee. De definitie van "Groepsmaatschappij" is acht maanden eerder aangepast in een side letter. De helft van het commerciële risico zit in dat addendum, niet in de hoofdtekst.

De faalmodus is hier bijna nooit een verkeerd antwoord. Het is een zelfverzekerd antwoord over de verkeerde tekst. OCR van een print met tracked changes kan verwijderde tekst samenvoegen met de levende clausule, waardoor het model een zin beoordeelt die niet meer in de overeenkomst staat. Ik heb extractiepipelines prachtig gestructureerde output zien produceren uit documenten die ze deels verkeerd hadden gelezen, precies het probleem waar ik over schreef in [waarom 98% niets bewijst bij documentextractie](/blog/document-extraction-poc-audit): het getal was gemeten op de documenten die netjes parseerden, en de documenten die niet parseerden zaten nooit in de noemer.

De audit bouwt de testset dus opnieuw op uit jouw echte flow, niet uit die van de leverancier. In de praktijk betekent dat vijftien tot vijfentwintig documenten trekken die de rommel representeren: de gescande, die met bijlagen, die ene in het Duits, de stapel addenda, de drie waarin de tegenpartij een bizarre nummering gebruikte. Daarna meet je AI redline accuracy op die set, clausulecategorie per clausulecategorie, in plaats van als één samengesteld percentage. Geaggregeerde accuracy over gemengde documenttypes is een getal dat precies verbergt wat je moet vinden.

## Waar de tekst heen gaat telt zwaarder dan wat het model concludeert

Vragen over confidentiality AI contract review worden in de verkeerde volgorde gesteld. Teams vragen "is de leverancier AVG-compliant" en nemen een ja aan. De vraag die telt is smaller: traceer voor één vertrouwelijk document dat op dinsdagmiddag geüpload wordt elk systeem dat het aanraakt en elke partij die het kan lezen.

Die trace heeft meestal meer hops dan de pilotdeelnemers aannemen. De applicatielaag zit bij de leverancier. Inference zit misschien bij een modelprovider onder het account van de leverancier. Retrieval loopt mogelijk via een aparte embeddingprovider. Logging en observability is vaak een derde SaaS-partij, en promptlogs bevatten de contracttekst letterlijk. Supportaccess is een eigen vraag: kan een engineer van de leverancier een ticket openen en de documenttekst zien. Voor een Nederlands advocatenkantoor is de relevante beperking niet alleen de AVG maar de geheimhoudingsplicht uit de Verordening op de advocatuur, die niet verdampt omdat een subverwerker technisch compliant is. Ik ben engineer en geen advocaat, en je eigen compliance officer hoort die lezing te bezitten, maar de technische feiten die hij daarvoor nodig heeft zijn de bovenstaande, en niemand verzamelt ze tijdens een pilot.

Concreet, wat je zwart op wit wilt hebben voor de uitrol: de verwerkingsregio en of die contractueel is of best-effort, de volledige subverwerkerslijst inclusief observability en error tracking, de retentie op prompt- en completionlogs, of zero-retention daadwerkelijk aanstaat op jouw account of alleen op de prijslijst van de provider staat, en of toegang door personeel van de leverancier goedkeuring van de klant vereist. De [praktische AVG-lezing over bedrijfsdata naar OpenAI](/blog/company-data-openai-gdpr-netherlands) gaat dieper op de mechaniek van die keten in. Voor juridisch werk komt er één complicatie bij: isolatie op dossierniveau. Als de tool een of andere kantoorbrede index of memory opbouwt, kunnen twee dossiers aan weerszijden van dezelfde deal uit elkaars context opvraagbaar worden.

## De clausule die een AI-contractreview POC-audit vindt en een demoset nooit bevat

Demosets bestaan uit zelfstandige contracten, wat betekent dat elke clausule die het model nodig heeft in de aangeleverde tekst staat. Echte overeenkomsten nemen stukken op via verwijzing, en daar zit de structurele misser.

Drie patronen die het bewust testen waard zijn:

- **Verwijzende verplichtingen.** De aansprakelijkheidscap in artikel 14 is uitgedrukt als een veelvoud van "de Vergoedingen", gedefinieerd in Bijlage 3, die als los bestand is geüpload of helemaal niet. De tool rapporteert een cap. Hij kan je niet vertellen dat de cap in de praktijk ongelimiteerd is door de manier waarop Vergoedingen is gedefinieerd.
- **Addenda en side letters.** De ondertekende basisovereenkomst zegt het één, het tweede addendum heeft het veranderd. Beoordeelt de tool documenten één voor één, dan beschrijft hij met volle overtuiging een bepaling die is vervangen.
- **Stille afwezigheid.** Geen verwerkersbepaling, nergens. De meeste reviewtools zijn gebouwd om clausules te beoordelen die bestaan en zijn aanzienlijk zwakker in het signaleren van de clausule die er had moeten staan en er niet staat. Afwezigheidsdetectie is de capability die je het hardst moet testen, omdat het de enige is waarbij een schoon rapport er identiek uitziet als een correct rapport.

Op die laatste zou ik mijn geld zetten bij elke audit van een juridische pilot. Teams meten of gemarkeerde clausules correct gemarkeerd zijn. Vrijwel niemand meet recall tegen een beoordeelde ground truth, omdat het bouwen van die ground truth betekent dat een senior jurist met twintig contracten gaat zitten en aanstreept wat gevonden had moeten worden. Dat kost een dag of twee aan dure tijd, en het is de enige manier om te weten wat de tool mist.

## Zelfverzekerd en fout heeft een eigenaar met naam nodig, geen disclaimer

Elke tool in deze categorie komt met een disclaimer dat de output beoordeling door een advocaat vereist. Prima. De auditvraag is of die beoordeling bestaat als stap met een naam eraan, of als zin in de algemene voorwaarden.

Vraag waar de output landt. Schrijft de tool redlines direct in het Word-document dat de advocaat vervolgens verstuurt, dan is de reviewstap impliciet en wordt hij onder deadlinedruk overgeslagen. Landt output in een reviewqueue waar iemand elke flag accepteert of afwijst, dan heb je een audit trail en een trainingssignaal. Het verschil is workflowontwerp, niet modelkwaliteit, en het wordt tijdens de uitrol bepaald door wie de integratie configureert. Meestal niemand met senioriteit.

Stel daarna de ongemakkelijke vraag: als een gemiste clausule bij een cliënt terechtkomt, wat laat het dossier dan zien over wie de AI-output heeft nagekeken en wanneer. Is het antwoord niets, dan heeft de tool risico stil verplaatst van een advocaat met een naam naar een systeem zonder aanspreekbare reviewer. Dat is een governance-gat en geen technisch gat, en het is de meest voorkomende reden dat pilots juist in deze hoek blijven hangen, zoals in [waarom je AI pilot purgatorium geen technisch probleem is](/blog/ai-pilot-purgatory-why-pocs-stall).

## Wat "klaar voor kantoorbrede uitrol" moet betekenen

Niet "de pilot ging goed." Voordat de volgende echte deal erdoorheen gaat, wil ik vijf dingen op papier: gemeten recall en precisie per clausulecategorie op je eigen rommelige documenten, een gedocumenteerd datapad met de subverwerkerslijst en de retentie-instellingen bevestigd op jouw account, isolatie op dossierniveau geverifieerd in plaats van aangenomen, een reviewstap met een eigenaar met naam en een audit trail, en een vastgelegde lijst documenttypes waarvoor de tool nog niet is goedgekeurd. Dat laatste doet meer voor veiligheid dan welke accuracy-verbetering ook.

Een POC Audit van een week is precies daarop gebouwd: de pilot stresstesten tegen echte contracten, het vertrouwelijkheidspad end-to-end traceren, en een schriftelijk 90-dagenplan opleveren met een readout-gesprek over wat er vóór go-live gefixt moet worden. Zit een juridisch team weken voor het vastleggen van budget voor kantoorbrede uitrol, dan is dat de week om te besteden. De [servicepagina](/services) bevat de scope, en via [contact](/contact) vraag je het snelst of jouw pilot al op dat punt staat.
