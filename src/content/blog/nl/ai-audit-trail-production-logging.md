---
title: "AI audit trail productie: waarom logs geen bewijs zijn"
description: "Een AI audit trail productie-klaar maken draait niet om retentie, maar om vijf velden per inference en gescheiden, versleutelde opslag."
published: "2026-12-10"
tags: ["AI audit trail", "EU AI Act", "LLM observability", "AVG", "production hardening"]
ogImage: "/images/blog/ai-audit-trail-production-logging/cover.jpg"
primaryService: "hardening"
---
Artikel 19 van de EU AI Act vraagt aanbieders van hoog-risicosystemen om hun automatisch gegenereerde logs minstens zes maanden te bewaren. De meeste teams lezen dat getal, openen hun retentieconfig, zien 30 dagen staan, zetten het op 400 en beschouwen hun AI audit trail productie-klaar. Dat getal was nooit het moeilijke deel. Het moeilijke deel komt boven wanneer een security reviewer van een enterprise-klant vraagt waarom jouw model op 14 maart één specifieke aanvraag heeft afgewezen, en de 400 dagen logs die je nu bewaart die ene beslissing niet kunnen reconstrueren.

Ik heb aan beide kanten van dat gesprek gezeten. Het patroon herhaalt zich: het team heeft traces, latency-percentielen, tokenaantallen, error rates, misschien een nette gesamplede promptweergave in Langfuse of Phoenix. Dat is allemaal gebouwd om één vraag te beantwoorden: is dit nu gezond. Een auditor, een inkoop-securityteam of je eigen FG stelt een vraag met een compleet andere vorm: waarom deze output, voor deze gebruiker, onder dit model, op deze datum, en wie heeft ernaar gekeken voordat het effect kreeg.

Hieronder staat de checklist die ik aflopen als ik een beslissingsregistratie achteraf inbouw in een feature die al live staat. Hij gaat ervan uit dat je monitoring al hebt. De audit trail is een aparte laag met een eigen schema, eigen storage, eigen access policy en een eigen verwijderprobleem.

## Retentie is de goedkope beslissing

Zes maanden object storage voor gestructureerde beslissingsrecords is een afrondingsfout op vrijwel elk AI-budget. Zet het langer dan je denkt nodig te hebben. De echt lastige vragen zijn precies die waar een retentiebeleid niets aan doet.

Twee daarvan, in de volgorde waarin ze pijn gaan doen. Eerste: kun je alle records van één betrokkene vinden zonder een full table scan, op het moment dat iemand een inzageverzoek onder artikel 15 indient en juridisch een maand heeft om te antwoorden? Als je beslissingsrecords alleen gekeyed zijn op trace ID en timestamp, is het antwoord nee, en je ontdekt dat terwijl iemand van legal achter je stoel staat. Tweede: sluit je bewaartermijn aan op de bewaartermijn van het bedrijfsrecord dat de AI heeft aangeraakt? Een kredietbeslissing die zeven jaar bewaard moet blijven, onderbouwd door een inference-record dat na zes maanden verdwijnt, levert in jaar twee een onverklaarbare beslissing op. Stem je bewaartermijn voor AI-beslissingsrecords af op het onderliggende bedrijfsartefact, niet op de ondergrens uit de AI Act.

## AI audit trail productie: vijf velden per inference, niet per request

Per inference, niet per request. Eén gebruikersactie in een agent-flow kan zes modelcalls afvuren: een router, een herformulering voor retrieval, twee tool-argumentgeneraties, het antwoord en een guardrail-check. Als één van die zes de uitkomst heeft veranderd, is één record op requestniveau een samenvatting en geen bewijs.

![AI audit trail productie: waarom logs geen bewijs zijn](/images/blog/ai-audit-trail-production-logging/1.jpg)

Het schema waar ik telkens op uitkom, teruggebracht tot wat er daadwerkelijk wordt opgevraagd:

json
{
  "decision_id": "dec_01HT...",         // stabiel, wordt vanuit het bedrijfsrecord genoemd
  "request_id": "req_01HT...",          // groepeert de inferences in één gebruikersactie
  "subject_ref": "usr_8812",            // pseudonym, geïndexeerd, op één plek herleidbaar
  "occurred_at": "2026-03-14T09:22:41Z",
  "step": "eligibility_classifier",     // welke inference in de keten

  "input": {
    "resolved_prompt_hash": "sha256:9f3c...",
    "payload_ref": "vault://2026/03/14/dec_01HT...",  // versleuteld, eigen levenscyclus
    "retrieved_doc_ids": ["kb_4411@v7", "kb_0921@v3"],
    "retriever_config_id": "ret_2026_02"
  },

  "model": {
    "provider": "openai",
    "model_id": "gpt-5.1-2026-02-11",   // de gedateerde snapshot, nooit de alias
    "prompt_version": "elig-v14",
    "temperature": 0,
    "tools_enabled": ["policy_lookup"]
  },

  "output": {
    "raw_hash": "sha256:1ab8...",
    "parsed_decision": "refer_to_human",
    "confidence": 0.61,
    "guardrails_fired": ["pii_redactor", "out_of_scope"]
  },

  "disposition": {
    "shown_to": "agent_221",
    "human_action": "overruled_naar_goedkeuren",
    "acted_at": "2026-03-14T09:31:02Z"
  }
}

De vijf dingen die dat record draagt, en waarom er op geen enkele valt af te dingen:

- **Identiteit van de beslissing en van de betrokkene.** Een decision ID dat terugschrijft naar de bedrijfsrij, zodat je van uitkomst naar inference kunt lopen in plaats van gokken op timestamps.
- **De exacte resolved input, met herkomst.** Niet het prompttemplate. De gerenderde tekst die over de lijn ging, plus welke retrieved chunks op welke documentversies. Als je knowledge base in april is gewijzigd, blijft een maartbeslissing die naar `kb_4411@v7` verwijst uitlegbaar.
- **Het versiedrietal.** Gedateerde modelsnapshot, promptversie, inferenceconfig.
- **Ruwe output plus elke transformatie erna.** Vrijwel elk productiesysteem parst, clampt, filtert of herordent de modeloutput voordat er iets bij de gebruiker komt. De auditvraag gaat over het uiteindelijke effect, dus je hebt beide uiteinden nodig én de guardrails ertussen.
- **Disposition.** Wie het zag, wat die deed, wanneer. Het nuttigste veld in elk geschil, en vrijwel nooit gelogd, omdat het in de applicatie leeft en niet in de LLM-laag.

## "We hebben logs" en "we hebben een audit trail" lopen snel uit elkaar

Vier eigenschappen scheiden die twee, en je observability-stack geeft je er standaard geen enkele van.

Auditrecords zijn append-only en tamper-evident. Hash-chain ze, of schrijf ze minimaal naar object storage met versioning en een object lock, waarbij de applicatie geen delete-rechten heeft. Als een engineer een beslissingsrecord kan herschrijven met een psql-statement, is het geen bewijs.

Ze zijn opvraagbaar per betrokkene en per beslissing, niet alleen per trace. Ze zijn compleet en niet gesampled, en precies daar ontdekken de meeste teams dat hun tracing-leverancier op het huidige plan 90% van de spans weggooit. En ze staan buiten de leverancier wiens SDK je volgend kwartaal misschien vervangt. [Observability vertelt je of het systeem gezond is](/blog/llm-observability-production-monitoring); de audit trail vertelt wat er met één persoon is gebeurd. Houd ze in dezelfde codebase als je wil, maar niet in dezelfde storage met dezelfde levenscyclus.

## De twee kolommen die vrijwel elke logging-opzet vergeet

Promptversie en de gedateerde modelsnapshot. Zonder die twee levert LLM decision logging records op die compleet lijken en niets verklaren.

Ik heb dit in een echte review zien stranden. Het team kon de volledige input en output tonen van een betwiste beslissing van vier maanden eerder. Welke prompt die had voortgebracht konden ze niet tonen, want de prompt stond in een Python-string die sindsdien elf keer was aangepast. Welk model het was ook niet, want ze riepen `gpt-4o` aan als zwevende alias en de provider had de snapshot onder ze vandaan verschoven. De beslissing was niet reproduceerbaar. Niet fout, alleen onverdedigbaar, wat in een security review op hetzelfde neerkomt.

Dit oplossen is vooraf een middag werk en achteraf onmogelijk. Pin gedateerde model-ID's. Geef prompts content-addressed versies en [behandel wijzigingen erin als een deploy](/blog/prompt-versioning-regression-testing). Log beide bij elke inference.

## Access control hoort bij het ontwerp, niet bij de nazorgtickets

Een audit trail per beslissing is de rijkste verzameling persoonsgegevens die je ooit zult bouwen: echte gebruikersinput, modelredenering daarover en de zakelijke uitkomst, allemaal aan elkaar geknoopt. Drie regels waar ik niet over onderhandel.

Reads worden gelogd. Toegang tot de auditstore is zelf een auditgebeurtenis, met een naam erbij en een opgegeven reden. Ruwe payloads zitten achter een tweede autorisatiestap, los van de dashboards die engineers dagelijks gebruiken. En geen enkele rol kan tegelijk ruwe payloads lezen en records verwijderen.

Hier trekken de AVG en explainability logging in productie ook aan elkaar. Je grondslag om een beslissingsrecord te bewaren is doorgaans een wettelijke verplichting of gerechtvaardigd belang, niet toestemming, dus een verwijderverzoek wist het niet automatisch. Maar je moet precies kunnen zeggen welke records er van die persoon bestaan, en je moet de payload los van de metadata kunnen verantwoorden. Onze [EU AI Act-checklist voor Nederlandse softwareteams](/blog/eu-ai-act-checklist-dutch-software-teams) dekt de documentatiekant; dit is de engineeringhelft daarvan.

## Een beslissing reconstrueren zonder de PII te hamsteren die haar veroorzaakte

De uitweg is het record splitsen. Metadata, hashes, versiedrietallen, retrieved document-ID's, geparste uitkomst en disposition gaan naar de langlevende store. Daar staat geen vrije tekst in, en ze beantwoorden de meeste auditvragen op eigen kracht. De ruwe input en ruwe output gaan naar een aparte versleutelde vault, met een datasleutel per betrokkene.

Verwijderen wordt dan sleutelvernietiging. Vernietig de datasleutel van die persoon en de payloads zijn voorgoed onleesbaar, terwijl het metadata-record blijft bestaan om aan te tonen dat er een beslissing is genomen, door welke modelversie, met welke uitkomst. Je houdt het vermogen om te zeggen: "deze beslissing kwam uit prompt elig-v14 op de snapshot van 11 februari, en een mens heeft hem negen minuten later overruled", zonder dat je de tekst van de aanvrager nog in huis hebt.

Hash de ruwe payloads vóór je ze versleutelt. Dan kun je nog altijd bewijzen dat een bewaarde payload niet is gewijzigd, en als dezelfde input later in een geschil opduikt, kun je vaststellen dat die overeenkomt.

## Wat de retrofit echt kost

Eerlijk veldrapport, in tijd en niet in geld. Het schema definiëren en afspreken wat als beslissing geldt kost ongeveer twee dagen, waarvan het grootste deel discussie is en niet code. De schrijfpunten instrumenteren is de lange pool, want in een systeem met agent-loops liggen de inference-grenzen niet daar waar de huidige logging-calls staan, en je vindt twee of drie paden die het model bereiken zonder door je eigen wrapper te gaan. Storage, access policy en de crypto-shredding-laag zijn een paar dagen echt werk. Backfillen is het deel dat niemand wil horen: dat kan niet. De trail begint op de dag dat hij live gaat, en dat is precies het hele argument om hem te bouwen voordat een klant ernaar vraagt in plaats van tijdens hun security review.

In de praktijk valt dit binnen hetzelfde venster van drie tot zes weken als de rest van de hardening, wat handig uitkomt, want een audit trail zonder evals vertelt je wat het model besloot maar niet of het goed was, en [een incidentrunbook](/blog/ai-incident-response-runbook) zonder beslissingsrecords stuurt je een storing in zonder iets om te lezen.

## Vragen die ik hierover krijg

**Verplicht de EU AI Act dit voor elke AI-feature?**
Nee. De registratieplichten in artikel 12 en de bewaarplicht in artikel 19 gelden voor hoog-risicosystemen, en de hoog-risicoverplichtingen uit bijlage III gelden vanaf 2 augustus 2026. Genoeg B2B-copilots zijn niet hoog-risico en vallen onder transparantieplichten. Enterprise-inkoopteams vragen los van je classificatie om een beslissingsspoor, dus het is vaak niet de AI Act-deadline die dit werk forceert.

**Kan mijn observability-tool de audit trail zijn?**
Voor de capture-laag vaak wel. Als bron van waarheid meestal niet: sampling, korte retentietiers, muteerbare storage en toegang die zelf niet wordt gelogd. Gebruik het om te emitteren, en schrijf het duurzame record ergens waar jij de baas bent.

**Hoe lang moeten we AI-beslissingsrecords bewaren?**
Minstens zes maanden als je in hoog-risico-scope valt, en in de praktijk zo lang als het bedrijfsrecord dat de AI heeft beïnvloed. Pak de langste van de twee en leg vast waarom.

**We hebben hier nooit iets van gelogd en er worden nu vragen gesteld over vorig jaar. Wat nu?**
Zeg dat gewoon, reconstrueer wat je kunt uit git-historie en providerdashboards, en noem de datum waarop je audit trail begint. Een auditor kan werken met een gedocumenteerd gat en een vaste startdatum. Wat een deal wél om zeep helpt, is een zelfverzekerde reconstructie die later niet blijkt te kloppen.

Production Hardening is het traject van drie tot zes weken waarin dit gebouwd wordt: een auditschema per beslissing, ingebouwd in de live codepaden, retentie- en toegangsbeleid, de redactielaag, en de evals en monitoring die de records de moeite van het lezen waard maken. De scope staat op de [servicespagina](/services), en als je al weet welke beslissing je nu niet kunt uitleggen, [vertel het me](/contact) en dan pakken we het daar op.
