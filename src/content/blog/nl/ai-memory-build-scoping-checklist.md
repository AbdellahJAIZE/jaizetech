---
title: "AI geheugen bouwen voor kantoren: toegang vóór techniek"
description: "AI geheugen bouwen draait niet om retrieval, maar om clearance, dossierisolatie en bewaartermijnen. De scopingchecklist voor professionele dienstverleners."
published: "2026-12-15"
tags: ["ai geheugen bouwen", "data isolatie", "AVG", "RAG", "professionele dienstverlening"]
ogImage: "/images/blog/ai-memory-build-scoping-checklist/cover.jpg"
primaryService: "ai-features"
---
De vraag komt meestal binnen als één regel in een featurelijst: "de assistent moet onthouden wat we vorig jaar voor deze klant hebben gedaan." Iedereen in de kamer leest dat als een modelcapaciteit, iets wat je oplost met een groter context window, een vector store en een retrieval-stap. Precies die lezing maakt deze projecten later duur. Bij een advocaten-, accountants- of adviesorganisatie gaat ai geheugen bouwen niet over retrievalkwaliteit. Het gaat over wie welk geheugen mag zien, onder welke clearance, hoe lang, en wat je daar achteraf over kunt bewijzen.

Ik heb er genoeg gebouwd en beoordeeld om te weten waar het herstelwerk landt. Het landt in het datamodel. Een geheugenlaag die gescopet is als "RAG over onze dossierhistorie" en daarna alsnog per-dossierisolatie, clearance-niveaus, bewaartermijnen en een audit trail moet krijgen, komt in de buurt van een herbouw. Elk van die randvoorwaarden raakt het ingestiepad, het indexschema, het retrievalfilter en de logging. Geen van alle is een promptprobleem.

Dus voordat je een budget goedkeurt of een prompt schrijft: dit is de checklist die ik in een scopingweek bij een professionele dienstverlener aflopen, in de volgorde waarin de beslissingen echt van elkaar afhangen.

## Wat je scopet is een toegangssysteem met een chatinterface

Een conventionele assistent is stateless en daarmee grotendeels ongevaarlijk. Elke vraag staat op zichzelf, het model ziet alleen wat de huidige gebruiker heeft geplakt of wat de huidige retrieval teruggaf, en de blast radius van een fout antwoord is één gesprek. Voeg geheugen toe en je hebt een systeem gebouwd dat vertrouwelijk materiaal uit veel losse opdrachten samenbrengt op één doorzoekbaar oppervlak, en dat vervolgens ontsluit via een natuurlijketaalinterface die uitzonderlijk goed is in samenvatten over grenzen heen.

Dat verandert wat je inkoopt. Het dure engineeringwerk zit in de poort, niet in de generatie. Concreet:

- **Ingestie** moet elk opgeslagen feit op schrijfmoment taggen met klant, dossier, brondocument, clearance en datum. Die kun je later niet afleiden.
- **Retrieval** moet op die tags filteren in de query zelf, niet de resultaten achteraf nafilteren.
- **Generatie** mag alleen krijgen wat het filter heeft overleefd, zonder "behulpzame" terugval op de algemene index als de gescopete zoekopdracht leeg terugkomt.
- **Logging** moet vastleggen welke geheugens per antwoord zijn opgehaald, niet alleen de prompt en het antwoord.

Mijn stuk over [hoe AI-geheugen lekt bij professionele dienstverleners](/blog/ai-memory-professional-services-firms) gaat over wat er misgaat als zo'n systeem al live staat. Dit stuk zit daarvoor: de beslissingen die die faalmodi onmogelijk maken.

## Trek de muren voordat je het embeddingmodel kiest

Elk kantoor waar ik kom heeft al informatiebarrières. Ze zitten in het praktijkmanagementsysteem, in de dossiernummering, in wie aan welke map wordt toegevoegd, en in de conflictcheck die draait voordat een opdracht wordt aangenomen. Die barrières worden meestal afgedwongen door gewoonte en door bestandsrechten. Dat volstaat zolang een mens ergens naar moet zoeken, en het is zwak zodra een retrievallaag namens hem gaat zoeken.

![AI geheugen bouwen voor kantoren: toegang vóór techniek](/images/blog/ai-memory-build-scoping-checklist/1.jpg)

Het eerste tastbare resultaat van een scopingweek is daarom geen architectuurplaat. Het is een uitgeschreven toegangsmatrix. Wie mag wat zien, geformuleerd als regels die een query planner kan uitvoeren:

- Mag een partner in corporate geheugen zien uit een procesdossier van dezelfde klant? Bij de meeste kantoren is het eerlijke antwoord "alleen de delen die al gedeeld waren", en niemand heeft opgeschreven welke delen dat zijn.
- Mag een medewerker geheugen zien uit een dossier waar hij op stond nadat hij eraf is gerold?
- Wat gebeurt er met geheugen uit een dossier waar nu een ethische afscherming op ligt omdat het kantoor de andere kant heeft aangenomen?
- Mag de assistent een feit uit de opdracht van klant A naar boven halen bij een vraag over klant B, ook geanonimiseerd of geaggregeerd? Bij benchmarkvragen is dat verleidelijk, en het is precies de plek waar client data isolatie in AI-systemen stukgaat.

Schrijf de antwoorden op als regels met benoemde rollen, niet als principes. "Need to know" is niet implementeerbaar. "Een gebruiker mag geheugen voor dossier M ophalen als hij in het dossierteam van M zit, M niet is afgeschermd tegen zijn huidige dossiers, en het clearance-niveau van het geheugen op of onder zijn rol ligt" is dat wel.

## Isolatie per klant is een schemabeslissing, geen promptinstructie

Ik zie nog steeds ontwerpen waar isolatie een zin in de system prompt is: "gebruik alleen informatie die relevant is voor de besproken klant." Dat houdt stand tot iemand een vraag stelt die over klanten heen loopt, tot de retrieval-stap een chunk teruggeeft waarvan de metadata-header tijdens het chunken is weggevallen, of tot het model een naburig document parafraseert omdat het thematisch relevant leek.

Isolatie die het contact met echte gebruikers overleeft, wordt afgedwongen in de query, voordat het model ooit een kandidaat ziet:
retrieve(
  query_embedding,
  filter = {
    tenant_id:   user.firm_id,
    client_id:   session.client_id,
    matter_id:   IN user.permitted_matters(session.client_id),
    clearance:   <= user.clearance,
    screened:    false,
    deleted_at:  NULL
  },
  top_k = 20
)

Drie dingen in dat fragment zijn het hele argument. Het filter is onderdeel van de vector search, dus uitgesloten materiaal wordt nooit gescoord en nooit gerankt. `permitted_matters` wordt per request opgelost vanuit het autorisatiesysteem en niet in de sessie gecachet, omdat bemensing en afschermingen midden in een opdracht veranderen. En er is geen codepad waar een lege resultaatset terugvalt op een ongefilterde zoekopdracht. Een leeg antwoord is een correct antwoord.

Waar dit in de praktijk breekt, beschrijf ik uitgebreid in [waar multi-tenant RAG echt lekt](/blog/multi-tenant-ai-feature-data-leaks). Voor scoping telt vooral dit: het zijn backend- en infrastructuurbeslissingen met reële engineeringkosten, en ze horen in de offerte.

## Wat een scope voor ai geheugen bouwen je in week één kost

Een scopingweek op zo'n build bestaat grotendeels uit interviews en inventarisatie, en levert vier dingen op waar betalen voor te rechtvaardigen is: de toegangsmatrix hierboven, een data-inventaris van wat er geïngest zou worden en in welke staat dat nu verkeert, een conceptschema voor geheugenobjecten met hun metadata, en een lijst beslissingen die het kantoor moet nemen voordat engineering begint.

De data-inventaris is het deel dat kantoren onderschatten. Opdrachtbevestigingen, dossiernotities, urenregels, mailthreads, DMS-mappen en het praktijkmanagementsysteem bevatten allemaal fragmenten van wat de partner bedoelt met "onthouden". Ze hebben verschillende bewaarregels, verschillende eigenaren en sterk uiteenlopende datakwaliteit. Mijn [checklist voor datagereedheid](/blog/ai-feature-data-readiness-checklist) is de versie die ik bij elke build draai, en bij professionele dienstverlening is de specifieke blokkade bijna altijd dossiermetadata: documenten die in de juiste map staan maar geen machineleesbaar dossiernummer dragen.

Reken erop dat de scopingweek minstens één beslissing naar boven haalt die bij de bestuursvoorzitter of de compliance officer hoort, niet bij IT. Of geanonimiseerd klantoverstijgend geheugen gebruikt mag worden voor interne benchmarking is de gebruikelijke kandidaat. Die beslissing bepaalt het schema, dus leg hem liever in week één op tafel dan in week vijf.

## De bewaar- en wisvraag die niemand in de opdrachtbevestiging zet

Onder de AVG kan een klant je vragen zijn persoonsgegevens te wissen, en een afgeleide geheugenopslag telt mee. Partners gaan ervan uit dat dit neerkomt op rijen verwijderen. Het betekent rijen verwijderen, de vector store herindexeren, de embeddings opschonen die de gewiste tekst coderen, gecachete samenvattingen die erop gebouwd zijn leegmaken, de gesprekslogs afhandelen die eruit citeerden, en kunnen aantonen dat dat allemaal is gebeurd.

De scopingvragen zijn dus:

- Wat is de bewaartermijn voor geheugen afgeleid uit een gesloten dossier, en komt die overeen met het bestaande bewaarbeleid voor het onderliggende dossier? Discrepanties hier zijn de bevinding die ik het vaakst opschrijf.
- Worden geheugens soft- of hard-deleted, en respecteert het retrievalfilter soft deletes op élk pad, inclusief analytics en de evaluatieharnas?
- Kun je verwijderen op de granulariteit waarop een verzoek daadwerkelijk binnenkomt: één persoon binnen één dossier, niet alleen het hele dossier?
- Wat gebeurt er met afgeleide artefacten? Een samenvatting van zes maanden geleden die een gewist feit noemt, is nog steeds een kopie van dat feit.

Beslis de verwijdergranulariteit voordat de eerste embedding is geschreven. Verwijdering per persoon achteraf inbouwen in een store die alleen dossiernummers bijhoudt, betekent het hele corpus opnieuw verwerken.

## De audit trail waar iemands general counsel om gaat vragen

Op enig moment stelt de bedrijfsjurist van een klant, een verzekeraar of de eigen compliance officer een variant van deze vraag: laat me elke keer zien dat de assistent informatie uit onze dossiers heeft gebruikt, en wie het vroeg. Als het antwoord "we loggen prompts en responses" is, heb je een gat. Prompttekst vertelt je niet welke geheugens zijn opgehaald, welke zijn weggefilterd, of wiens clearance gold.

Wat per antwoord in het log moet staan: gebruiker, timestamp, klant- en dossiercontext, de identifiers van elk opgehaald geheugenobject, het toegepaste filter, de model- en promptversie, en het antwoord. Bewaar retrievallogs voor een periode die je echt met compliance hebt afgesproken, en bewaar ze ergens met een ander toegangsmodel dan de geheugenopslag zelf. Over wat een security review overleeft schreef ik meer in [het stuk over audit trails in productie](/blog/ai-audit-trail-production-logging). De sectorspecifieke kink is dat je log zelf vertrouwelijk materiaal is en dus eigen muren nodig heeft.

Nog één scopingpunt dat eigen is aan deze sector: beslis of de assistent meedoet aan conflictchecks of er volledig buiten blijft. Een AI-geheugenlaag die over klanten heen kan kijken is technisch goed gepositioneerd om een mogelijk conflict te signaleren, en het is tegelijk de snelste manier om er zelf een te veroorzaken als hij de verkeerde naam bij de verkeerde persoon neerlegt. Mijn standaardadvies is dat het geheugensysteem rapporteert áán het conflictcheckproces in plaats van conflictvragen in de chat te beantwoorden.

## Dit beslis je in week één, dit laat je aan echt gebruik over

Beslissingen voor week één, omdat het schema ervan afhangt: de toegangsmatrix, de metadata die elk geheugenobject draagt, verwijdergranulariteit, bewaartermijnen, wat er in het retrievallog gaat, en of klantoverstijgende aggregatie überhaupt is toegestaan.

Beslissingen die kunnen wachten, omdat gebruik je meer vertelt dan een workshop: welke geheugens automatisch worden weggeschreven versus door een gebruiker bevestigd, hoe agressief je ouder materiaal samenvat, waar de ranking op moet sturen als een dossier honderden geheugens heeft, en of een bepaalde praktijkgroep eigen retrieval-tuning nodig heeft. Die vooraf gokken levert een spec op die je in maand twee toch herschrijft. Wil je het volledige laag-voor-laagbeeld van wat een build van deze vorm bevat, dan zet [de zeven lagen van een volledige AI-feature build](/blog/full-ai-feature-build-scope-cost) uiteen wat de meeste offertes weglaten.

## Vragen die langskomen voordat de opdracht getekend is

**Kunnen we starten met een pilot in één praktijkgroep en isolatie later toevoegen?**
Starten in één praktijkgroep kan, en is een goed idee. Isolatie later toevoegen is de dure variant, omdat het toegangsmodel het ingestieschema bepaalt. Bouw de muren voor één groep en verbreed daarna.

**Valt een AI-assistent voor een advocatenkantoor in Nederland onder de EU AI Act?**
Een interne kennisassistent is op zichzelf niet hoogrisico onder de AI Act, maar de transparantie- en documentatieverplichtingen gelden wel, en je AVG-plichten als verwerkingsverantwoordelijke doen hier hoe dan ook het meeste werk. Behandel de AI Act-toets als scopingtaak, niet als sluitstuk.

**Kunnen we een commercieel assistentproduct gebruiken in plaats van dit te bouwen?**
Soms. De vraag die je elke leverancier moet stellen: filtert retrieval op jouw rechten op dossierniveau, op querymoment, per request opgelost vanuit jouw eigen autorisatiesysteem? Is het antwoord een system prompt of scheiding per workspace, dan sluit het niet aan op hoe een kantoor dossiers werkelijk partitioneert.

**Hoe lang duurt het voor het kantoor iets bruikbaars ziet?**
Een scopingweek, en daarna binnen enkele weken een eerste werkende slice op de echte data van één praktijkgroep. De slice die vroeg telt is niet de chatkwaliteit. Het is een retrievalpad dat aantoonbaar niets teruggeeft wanneer het niets hoort terug te geven.

Sta je op het punt een AI-geheugenlaag te scopen en wil je dat iemand die end-to-end bezit, dan is dat een Full Build: zes tot twaalf weken over backend, toegangsmodel, infrastructuur, deploy en een schone oplevering, met de isolatie- en auditlaag ingebouwd in plaats van aangeplakt. De [servicespagina](/services) zet uiteen wat daar in zit, en je kunt het toegangsmatrixvraagstuk direct bij me neerleggen via [contact](/contact).
