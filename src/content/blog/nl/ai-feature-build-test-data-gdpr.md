---
title: "AI-feature build testdata: een ruwe export is nooit de juiste keuze"
description: "Voor AI-feature build testdata kies je tussen synthetische data, format-preserving redactie en een sandbox — een ruwe export is zelden de juiste optie."
published: "2026-12-10"
tags: ["AI-feature build testdata", "AVG", "dataprivacy", "synthetische data", "AI-contractor"]
ogImage: "/images/blog/ai-feature-build-test-data-gdpr/cover.jpg"
primaryService: "ai-features"
---
Welk deel van je productiedata moet je AI-feature build testdata eigenlijk reproduceren: de vorm van de records, of de rommel die erin zit? Dat antwoord bepaalt of een contractor überhaupt een slice van je live database nodig heeft, en vrijwel niemand stelt die vraag voordat de kickoff-checklist de deur uit gaat.

Op die checklist staat meestal "representatieve data". Het team leest dat als "een dump van de klantentabel met de voor de hand liggende kolommen eruit", iemand zet een CSV in een gedeelde dev-bucket, en drie weken later komt de FG erachter. Soms was die export echt nodig. Vaker was het op een dinsdagmiddag simpelweg het snelste, en bovendien het verkeerde gereedschap, want een sample dat opgeschoond lijkt verliest precies de pathologieën die de build moest overleven.

Mijn standaard bij een volledige build: synthetische data voor alles wat je op structuur kunt valideren, format-preserving redactie voor de artefacten waar de rommel juist het punt is, en een smalle sandbox met echte records alleen waar geen van die twee de vraag beantwoordt. Drie verschillende instrumenten, drie verschillende kosten, en die vergelijking is het waard voordat iemand een login krijgt.

## Een productie-slice naar dev kopiëren voelt onschuldig. De AVG leest het anders

Persoonsgegevens die je verzamelde om een dienst aan klanten te leveren, zijn voor dat doel verzameld. Ze gebruiken om een development build te testen is een nieuw doel, en dat betekent onder de AVG óf een verenigbaarheidstoets op grond van artikel 6 lid 4, óf een aparte grondslag. Dat deel wordt overgeslagen, omdat data verplaatsen tussen twee systemen die je al bezit niet voelt als een nieuwe vorm van verwerking.

Het praktische gat is groter dan het juridische. Een dev-omgeving heeft doorgaans geen verwerkersovereenkomst die de contractor dekt (artikel 28), geen access logging, geen bewaartermijn, geen inbreukdetectie, en geen regel in je artikel 30-register waar "development" staat. Hij lekt ook op manieren waarop productie dat niet doet: dev-databases worden naar laptops gekloond, bevroren in testfixtures, als seed-file gecommit, en om 23:00 tijdens een debugsessie in een model-API geplakt. Dat laatste maakt van een interne blootstelling een doorgifte aan een derde partij, wat een apart vraagstuk is dat ik uitwerkte in [mag je bedrijfsdata naar OpenAI sturen](/blog/company-data-openai-gdpr-netherlands).

Dit betekent niet dat echte data verboden is. Het betekent dat een ruwe export naar een gedeelde dev-omgeving de minst verdedigbare variant is van een beslissing die verdedigbare varianten heeft.

## Wat een "geanonimiseerde" export nog steeds reconstrueerbaar laat

De gebruikelijke opschoonronde haalt namen, e-mailadressen en telefoonnummers weg, hasht het klant-ID en verklaart het bestand anoniem. De lijn van de EDPB (overgenomen uit Opinie 05/2014) is strenger en nuttiger: data is pas anoniem als je een individu niet kunt isoleren, records van dezelfde persoon niet aan elkaar kunt koppelen, en geen eigenschappen over die persoon kunt afleiden. Een gehasht klant-ID faalt direct op de tweede test. Het is een pseudonym, consistent over alle rijen, en het valt nog steeds binnen de verordening.

![AI-feature build testdata: een ruwe export is nooit de juiste keuze](/images/blog/ai-feature-build-test-data-gdpr/1.jpg)

Wat een naïeve ronde overleeft, ongeveer in de volgorde waarin ik het tegenkom:

- **Vrije tekst.** De body van het supportticket, de kolom `notes`, de interne commentaarthread. Daar staan namen, adressen, IBAN's, medische details en af en toe een wachtwoord in. Redactie op kolomniveau raakt die velden nooit.
- **Timestamps plus bedragen.** Een order van € 1.847,20 geplaatst op 3 april om 02:14 zit dicht bij een primary key. Join dat tegen iets anders en het pseudonym valt uiteen.
- **Zeldzame combinaties.** Het veelgeciteerde Amerikaanse werk van Latanya Sweeney vond dat postcode, geboortedatum en geslacht het grootste deel van de bevolking uniek identificeren. Nederlandse zescijferige postcodes zijn smaller dan Amerikaanse ZIP-codes, niet breder.
- **Bijlagen en hun metadata.** PDF's dragen auteursvelden, het scannermodel, en soms het volledige origineel in een eerdere revisie.
- **De categorie met één rij.** Eén klant in "Energie, 500+ FTE, Groningen" wordt geïdentificeerd door de rij zelf.

Overleeft een van die dingen, dan geef je geanonimiseerde data aan een AI-leverancier alleen in naam, en gelden alle verplichtingen die bij persoonsgegevens horen nog gewoon.

## Synthetische testdata: sterk op vorm, blind voor wat builds breekt

Synthetic test data voor AI-werk is echt goed in een specifieke set taken, en ik pak het als eerste. Het valideert schema en pipeline-plumbing, de happy path van een extractieprompt, tenant-isolatie (de faalmodus die ik beschreef in [waar je multi-tenant RAG echt lekt](/blog/multi-tenant-ai-feature-data-leaks)), throughput en de vorm van je latency, en het kan eeuwig in CI blijven staan omdat er niets te verwijderen is.

Wat het stilletjes niet kan, is de staart reproduceren. Synthetische documenten die uit een prompt komen zijn te schoon: netjes gevormd, consistent geformuleerd, correct geëncodeerd, één document per bestand. Echte corpora bevatten een scan die drie graden gedraaid staat met een nietschaduw over het totaalbedrag, twee ongerelateerde facturen in één PDF, een alinea die halverwege van Nederlands naar Engels overgaat, `03-04-2026` getypt door een leverancier die Amerikaanse ordering gebruikt, OCR die `B` als `8` leest in precies het veld dat je als getal parst, en een klant die zijn IBAN in het naamveld heeft gezet. Een pipeline die goed scoort op synthetische documenten en dan in week één van echt verkeer omvalt, is de meest voorkomende oorzaak van een build die klaar leek en dat niet was.

Er is een scherpere versie van dit probleem. Synthetische data die je genereert uit je eigen beschrijving van het domein erft je aannames, dus je eval-set test de wereld die jij je voorstelde. De gevallen die je een mijlpaal kosten, zijn juist die waar niemand aan dacht om ze te beschrijven.

## Format-preserving redactie, de optie die de meeste teams voorbijlopen

Tussen "ruwe export" en "alles synthetisch" zit de optie die het grootste deel hiervan oplost: houd het echte artefact, en vervang de identificatoren door waarden met hetzelfde formaat en dezelfde cardinaliteit. Je behoudt layout, scankwaliteit, encoding-fouten, veldordening en lengteverdelingen. Je vervangt de delen die iemand identificeren.

yaml
policy: sanitization   (per sample toegepast, met een naam eronder)

preserve:              (NIET normaliseren, dit is juist de test)
  - scan_artifacts     (rotatie, ruis, nietschaduwen)
  - encoding_errors    (mojibake, gemengde line endings)
  - whitespace         (rafelige indentatie in OCR-output)
  - multi_doc_pdfs     (twee documenten in één bestand)

replace:
  person_name:  consistent_fake            (zelfde input -> zelfde pseudonym)
  iban:         valid_checksum_fake
  bsn:          format_valid_unissued
  birth_date:   shift(per_record_offset)   (behoudt intervallen, breekt de join)
  free_text:    manual_review              (NER alleen mist te veel)
  postcode:     truncate_to_pc4

Twee dingen maken dit werkbaar. Ten eerste consistentie binnen de sample: als dezelfde persoon naar hetzelfde pseudonym mapt, betekenen je joins, dedupe-logica en retrieval-gedrag nog iets. Ten tweede menselijke review van vrije tekst. Geautomatiseerde NER over 50.000 records mist namen en laat je achter met een vals gevoel van GDPR data sanitization. Driehonderd goed gekozen records met de hand nalopen is langzamer per record en een stuk veiliger in totaal, en kleine samples zijn meestal genoeg. Bij documentextractie weegt de lange staart zwaarder dan volume, een punt dat ik uitgebreider maak in het [stuk over documentextractie-audits](/blog/document-extraction-poc-audit).

## De sandbox die echte data verdedigbaar maakt

Sommige builds hebben het echte werk nodig: een scoringsmodel waarvan de hele taak de werkelijke verdeling is, of een RAG-corpus waarvan de retrieval-kwaliteit afhangt van echte near-duplicates en verouderde versies. Daarvoor moet een data sandbox voor een AI-contractor er zo uitzien voordat er toegang wordt gegeven.

- Verwerkersovereenkomst rond, met een subverwerkerslijst waarop de modelleverancier staat, de regio, en of zero-retention voorwaarden gelden.
- Een apart project of account, niet je dev-VPC. Geen netwerkpad terug naar iets anders.
- Geen lokale kopieën. Toegang via een jump host of een browserbased workspace, met downloads geblokkeerd.
- Egress allowlist voor modelendpoints. Dit is de control die voorkomt dat een snelle debugcall een doorgifte wordt.
- Access logging, en benoemde personen in plaats van een bedrijf. "Abdellah Jaize", niet "de contractor".
- Een einddatum gekoppeld aan de mijlpaal, niet aan het contract, plus verwijderbewijs bij afsluiting.
- De kleinste sample die de vraag beantwoordt. Volume is zelden de beperking bij een AI-build; dekking van edge cases wel.

Is de feature zelf waarschijnlijk hoog-risico, dan doe je toch al een DPIA, en het sandboxontwerp past daar netjes in. De [EU AI Act-checklist voor Nederlandse softwareteams](/blog/eu-ai-act-checklist-dutch-software-teams) beschrijft waar die twee beoordelingen overlappen.

## AI-feature build testdata, gekoppeld aan wat je bouwt

Het juiste antwoord hangt volledig af van de feature. Wat ik in week één vraag, per buildtype:

**RAG-assistent over interne documenten.** Echte documenten, omdat retrieval-kwaliteit een eigenschap van het corpus is en synthetische corpora geen redundantieprobleem hebben. Vaak kun je persoonsgegevens helemaal omzeilen: beleidsstukken, handleidingen, productdocumentatie en procesbeschrijvingen zijn meestal geen persoonsgegevens. Voeg 100 tot 200 echte vragen toe uit support of sales, licht geschoond.

**Documentextractie.** Echte scans, format-preserving geredigeerd, 200 tot 400 bestanden gekozen om de staart te dekken in plaats van het gemiddelde. Met labels, gemaakt door wie het werk nu doet.

**Agent met schrijfpaden naar CRM of ERP.** Synthetische tenant, echt schema, echt API-gedrag inclusief rate limits. Het risico zit hier in side effects en race conditions, niet in datarealisme.

**Classificatie of scoring op klantrecords.** Echte verdelingen, en dus de sandbox. Dit is het geval waarin de controls hierboven hun kosten daadwerkelijk terugverdienen.

**Computer vision.** Echte beelden. Gezichten en kentekens blurren verandert de input die het model ziet, dus houd een kleine ongeblurde validatieset binnen de sandbox en train op de bewerkte set.

Wat ik in week één hoe dan ook wil hebben, is het antwoord op "wie tekent af dat een sample vrijgegeven mag worden", en dat moet een persoon zijn. De [checklist voor datagereedheid](/blog/ai-feature-data-readiness-checklist) dekt de toegangs- en schemakant van dezelfde week.

## De toegangsclausule die er moet staan vóór de contractor een login krijgt

De meeste buildcontracten regelen IE en betaling zorgvuldig en laten data-toegang over aan een mailthread. Vier regels lossen het op: doel beperkt tot deze build en niets anders, geen training of fine-tuning op je data zonder schriftelijke goedkeuring, subverwerkers en regio's bij naam genoemd, verwijdering plus schriftelijke bevestiging bij afsluiting van de mijlpaal. Zet er een meldtermijn bij inbreuk bij, gemeten in uren, gericht op je eigen team en niet op een algemene inbox.

Eén clausule die mensen vergeten: de synthetische set, de redactiescripts en de gelabelde eval-data zijn assets, en die wil je bij oplevering hebben. Ze zijn wat je team in maand vijf een regressie laat betrappen. Dat hoort op dezelfde plek als de rest van de [afspraken over eigenaarschap](/blog/ai-feature-build-ip-ownership).

## Regel het dataplan vóór de kickoff

Een Full Build loopt zes tot twaalf weken, en week één is waar deze keuze valt: waar de engineer precies toegang tot krijgt, in welke vorm, onder welke overeenkomst, en wat er aan het eind verwijderd wordt. Een plan van synthetisch plus sandbox scopen in plaats van standaard een export doen, hoort bij wat een senior engineer bezit voordat de eerste prompt geschreven is, en het verschuift het [beeld van doorlooptijd en interne uren](/blog/full-ai-feature-build-time-cost) minder dan de meeste mensen denken. Sta je op dat punt: op de [servicespagina](/services) staat de scope, en je bereikt me via [contact](/contact).
