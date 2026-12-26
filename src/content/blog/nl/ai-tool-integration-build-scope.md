---
title: "Buy and build integratie: de verzwegen zes weken na signing"
description: "Een buy-beslissing lost geen engineeringwerk op. Dit artikel laat zien wat een buy and build integratie werkelijk kost aan auth, sync en monitoring."
published: "2026-12-26"
tags: ["buy and build integratie", "build vs buy", "AI-integratie", "multi-tenant SaaS", "enterprise software"]
ogImage: "/images/blog/ai-tool-integration-build-scope/cover.jpg"
primaryService: "ai-features"
---
Je tekende het contract om een build te vermijden. De build begint toch, en niemand aan beide kanten heeft er een getal op geplakt.

Dat is de terugkerende vorm van een buy-beslissing voor een AI-capability. De demo van de leverancier was goed, de prijs per seat won het van een intern project met zes cijfers, inkoop is blij, en de kickoff staat dinsdag in de agenda. Wat niemand heeft gescopet is de **buy and build integratie**: de vier tot acht weken eigen engineering tussen "we hebben het gekocht" en "het werkt binnen ons product, met onze auth, onze data, onze piketdienst". De README van de SDK laat dat lijken op een middagje. Het is geen middagje.

Ik ga de beslissing hier niet overdoen. [Build vs buy wordt stilletjes een build](/blog/build-vs-buy-software-netherlands) behandelt dat argument, en de eigendomsvraag is inmiddels genoeg doorgekauwd. Dit is het uitvoeringsplan: wat de zes weken na ondertekening werkelijk bevatten, wie ze moet bemensen, en welke delen van de integratie de documentatie van de leverancier stilzwijgend bij jou neerlegt.

## Het contract is getekend, en het integratieproject is net begonnen

Neem een concrete vorm om over na te denken. Een B2B SaaS-bedrijf met ongeveer 300 enterprise-klanten koopt een support-AI-product: het leest een binnenkomend ticket, stelt een antwoord op uit de kennisbank van die klant, suggereert een categorie en prioriteit, en geeft alles waar twijfel over bestaat terug aan een menselijke agent. Het bedrijf draait al een ticketingstack (Zendesk of een self-hosted equivalent), een klantendatabase, en een kennisbank die half Confluence is en half markdown in een repo.

De onboardingdoc van de leverancier zegt: maak een API-key aan, POST een ticketpayload naar `/v1/draft`, render de response. Drie endpoints. Een TypeScript-SDK met types. Een voorbeeldapp die binnen tien minuten werkt.

Alles in die alinea klopt, en niets ervan is het project. Het project is dat jouw tickets er niet uitzien als hun voorbeeldpayload, dat jouw kennisbank niet één corpus is, dat jouw klantidentiteiten in een ander systeem leven dan je ticketidentiteiten, en dat op het moment dat een conceptantwoord met de contractvoorwaarden van de verkeerde klant in een echte inbox belandt, dat jouw incident is en niet dat van de leverancier.

## Auth en datamapping vreten de eerste twee weken van de buy and build integratie

In elke integratie van deze vorm die ik heb gezien is de SDK-call de kleinste post. De eerste twee weken gaan op aan identiteit en vorm.

![Buy and build integratie: de verzwegen zes weken na signing](/images/blog/ai-tool-integration-build-scope/1.jpg)

Eerst identiteit. De leverancier moet weten bij welke van jouw 300 klanten een ticket hoort, want het opstellen moet ophalen uit de kennisbank van díe klant en van niemand anders. Dus jij bent nu eigenaar van een tenant-mapping: jouw interne `account_id` naar hun `workspace_id`, aangemaakt en in sync gehouden, met gedefinieerd gedrag voor een klant die opzegt en een klant die na een overname wordt samengevoegd met een andere. Biedt de leverancier één workspace per tenant, dan provision je er 300 en schrijf je het script dat dat doet. Bieden ze een `tenant_id`-veld op de request en beloven ze isolatie binnen hun systeem, dan heb je een vertrouwensaanname geërfd die je niet kunt verifiëren, en die lees je het best zoals [multi-tenant AI data-isolatie](/blog/multi-tenant-ai-feature-data-leaks) beschrijft voordat je hem accepteert.

Dan de machine-to-machine auth. Het SDK-voorbeeld gebruikt een langlevende API-key in een env-var. Je security review accepteert geen gedeelde key voor alle tenants, want een gelekte key leest dan de kennisbank van iedere klant. Je hebt dus per-tenant credentials nodig of een signed-request-schema, een rotatiepad, en een plek voor secrets die niet de repo is. Geeft de leverancier alleen een key op org-niveau uit, dan landt de mitigatie in jouw code: een proxyservice die de key vasthoudt, je eigen callers authenticeert, en de tenantgrens afdwingt voordat de request de leverancier ooit bereikt. Die proxy staat in niemands schatting en is een echte service met een deploy, een health check en een eigenaar.

Datamapping is de andere helft. Jouw ticketobject heeft een `subject`, een threaded `comments`-array waarin interne notities door klantzichtbare antwoorden heen lopen, bijlagen, een custom field voor contracttier, en een `requester` die soms een e-mailadres is zonder account erachter. De leverancier wil een platte `{ticket_text, customer_context}`. Besluiten wat er in `ticket_text` gaat is een productbeslissing vermomd als veldmapping: neem je interne notities mee, dan lekt agentgeklets door in klantconcepten; laat je ze weg, dan verliest het model de context die het concept goed maakt. Iemand moet die knoop doorhakken, hem testen tegen echte tickets, en hem opschrijven. Die iemand zit in jouw team.

## De syncjob die de docs van de leverancier nooit noemen

De demo indexeerde één kennisbank, één keer. Productie vereist dat die index waar blijft, en continue sync wordt vrijwel altijd volledig bij de koper gelaten.

Concreet, voor het supportvoorbeeld:

- **Initiële load.** 300 klanten, elk een paar honderd artikelen. Rate limits op het ingest-endpoint van de leverancier maken dit een gebatchte job met hervatbaarheid, geen loop. Reken erop dat hij uren draait en de eerste keer halverwege faalt.
- **Incrementele updates.** Als een klant een artikel aanpast, moet de index volgen. Confluence-webhooks zijn wispelturig en de markdown-repo heeft helemaal geen webhook, dus je eindigt met een geplande diff-job plus een webhookpad, en allebei hebben idempotentie nodig zodat een dubbele trigger geen dubbele documenten oplevert.
- **Verwijderingen.** Het geval dat wordt overgeslagen. Een klant verwijdert een prijsartikel omdat de prijzen zijn veranderd. Doet je sync alleen upserts, dan blijft het oude artikel maandenlang vragen beantwoorden. Soft-delete-semantiek, tombstones, of een periodieke volledige reconcile: kies er bewust één.
- **Backfill na een wijziging aan leverancierskant.** Als de leverancier naar een ander embedding-model migreert of de chunking aanpast, moet je hele corpus mogelijk opnieuw geïndexeerd worden. Kan je syncjob niet on demand volledig replayen, dan wordt die week improviseren. Ik schreef eerder waarom [uitfasering van een embedding-model retrieval stilletjes breekt](/blog/embedding-model-deprecation-migration), en een gekochte tool vrijwaart je daar niet van, het haalt alleen je zicht weg op wanneer het gebeurt.

Een reconciliatiecheck hoort hier ook thuis: een nachtelijke job die per tenant documenten telt aan jouw kant en aan hun kant, en alarmeert bij drift. Hij kost misschien een dag bouwen en is het enige dat een stille syncfout vangt voordat een klant dat doet.

## Monitoring en kosten worden jouw verplichting op de dag van livegang

Het dashboard van de leverancier toont leveranciersmetrics: requests, gemiddelde latency, misschien een tevredenheidsscore. Je supportleads stellen andere vragen. Welke klanten krijgen concepten die agents weggooien? Is de suggestiekwaliteit sinds dinsdag gezakt? Waarom sprong de factuur van vorige maand 40% omhoog?

Niets daarvan is te beantwoorden vanuit het leveranciersdashboard, want het weggooi-signaal leeft in jouw ticketsysteem en de attributie in jouw requestlogs. De integratie bevat dus je eigen telemetrie: log elke call naar de leverancier met tenant, ticket-id, latency, token- of unitaantal als de API dat teruggeeft, en de uitkomst die je stroomafwaarts kunt waarnemen (concept ongewijzigd verstuurd, concept bewerkt, concept weggegooid, geëscaleerd). Die join tussen leveranciers-call en menselijke uitkomst is het enige dat je vertelt of de tool werkt, en het is hetzelfde attributieprobleem per klant als bij [LLM-kosten per klant](/blog/llm-cost-attribution-per-customer), alleen is de verbruiksmeter nu de black box van iemand anders.

Foutafhandeling is ook van jou. Als de API van de leverancier elf minuten lang 503 teruggeeft, wat ziet een agent dan? Een spinner, een verouderd concept, of een nette melding "opstellen tijdelijk niet beschikbaar, ga handmatig verder"? Timeouts, circuit breaking en een degraded pad zijn integratiewerk, en ze bestaan alleen als iemand ze schrijft.

## Een uitgewerkt zesweeksplan voor de support-AI die erin valt

Dit is de vorm die ik in een plan zou zetten voor dat voorbeeld, uitgaande van één senior engineer die het bezit, met parttime hulp van iemand die de ticketingstack kent. Het is een realistische schets voor dit scenario, geen gemeten gemiddelde.

**Week 1.** Tenant-mappingmodel en provisioningscript. Auth-ontwerp, skelet van de proxyservice als de leverancier alleen org-keys uitgeeft. 500 echte tickets in een fixtureset trekken.

**Week 2.** Mapping van de ticketpayload, inclusief de beslissing over interne notities, getest tegen de fixtures. Eerste end-to-end concept op staging voor drie pilot-tenants.

**Week 3.** Ingest van de kennisbank: initiële load met batching en resume, plus het Confluence-webhookpad. Reconciliatieteller.

**Week 4.** Verwijderingen en incrementele sync voor de markdown-repo. Telemetrieschema en de join naar ticketuitkomsten. Degraded pad en timeouts.

**Week 5.** Pilot met twee of drie klanten die intern dichtbij staan. Weggegooide concepten doornemen met de supportlead, de mappingproblemen oplossen die bovenkomen, afstellen wat er escaleert. Deze week vindt altijd iets.

**Week 6.** Uitroltooling: enablement-vlag per tenant, runbook voor "de concepten kloppen niet voor één klant", kostendashboard, overdracht naar piket.

Zes weken, één senior engineer, voor een tool die je hebt gekocht. Dat is het getal dat ontbrak in de business case, en het is de eerlijke timeline voor elke leveranciersintegratie die tenantdata en een systeem van registratie raakt.

## Drie vragen om te stellen vóór je tekent, niet erna

Zit je nog vóór ondertekening, dan verplaatsen deze drie het meeste risico:

1. **"Laat me een klant zien die in een multi-tenant product integreerde, en wat die heeft moeten bouwen."** Geen logoslide. Vraag wat de engineers van de koper hebben geschreven. Kan de leverancier dat niet beantwoorden, dan is jouw team het eerste dat erachter komt.
2. **"Hoe werkt sync, inclusief verwijderingen en volledige herindexering?"** De kwaliteit van dit antwoord voorspelt je week drie en vier vrijwel exact.
3. **"Wat krijg ik in mijn eigen logs?"** Is het antwoord "gebruik ons dashboard", begroot dan het zelf bouwen van de telemetrie-join.

Zet de integratie daarna als regel met een getal in de business case. Een buy die zes weken senior engineering kost is nog steeds vaak de juiste keuze. Een buy die is doorgerekend met nul weken engineering is gewoon een build met slechtere planning, en de vergelijking met [de echte lagen van een volledige featurebuild](/blog/full-ai-feature-build-scope-cost) betekent pas iets als beide kanten geprijsd zijn.

Blijkt de integratie het echte engineeringrisico te dragen, auth-grenzen, syncbetrouwbaarheid, tenant-isolatie, observability, dan heeft dat werk dezelfde vorm als een Full Build: zes tot twaalf weken met een senior engineer die de feature en het product eromheen end-to-end bezit, alleen gericht op de API van een leverancier in plaats van op een model. Dat is de opdracht die ik draai voor teams in precies deze positie, en de [servicespagina](/services) beschrijft wat die dekt. Heb je een getekend contract en een ongescopete integratie, [neem dan contact op](/contact) vóór week één in plaats van na week vijf.
