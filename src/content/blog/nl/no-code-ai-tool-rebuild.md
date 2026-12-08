---
title: "Wanneer je een no-code AI-tool herbouwen echt moet overwegen"
description: "Vier signalen bepalen of je een no-code AI-tool herbouwen moet overwegen: tenant-isolatie, idempotentie, kosten en versiebeheer van prompts."
published: "2026-12-08"
tags: ["no-code", "AI-automatisering", "backend architectuur", "Zapier", "LLM productie"]
ogImage: "/images/blog/no-code-ai-tool-rebuild/cover.jpg"
primaryService: "ai-features"
---
Een supportticket landt in Zendesk. Een Zapier-trigger pakt het op, knipt het signatuurblok eraf in een Formatter-stap en post de body naar OpenAI met een prompt die in een tekstveld binnen de Zap is geplakt. Terug komen een categorie, een prioriteit en een voorgesteld antwoord, weggeschreven in een Airtable-base en als interne note op het ticket gepost. Die workflow staat vier maanden live, verwerkt een paar honderd tickets per dag over elf klantaccounts, en het team wil nu weten of een no-code AI-tool herbouwen nodig is.

Agents lezen de note, passen hem aan, versturen hem. De vraag komt meestal vermomd als drie kleinere. Waarom krijgen sommige tickets nooit een note. Waarom is de OpenAI-rekening van vorige maand bijna verdubbeld terwijl het ticketvolume gelijk bleef. En waarom kan niemand zeggen welke prompt het antwoord heeft geproduceerd dat een agent afgelopen donderdag escaleerde. Dat lijken drie losse bugs. Het is één architecturale afwezigheid die op drie plekken opduikt.

No-code heeft hier niet gefaald. Het deed precies waarvoor het gebouwd is: een event van de ene SaaS-API naar de andere verplaatsen, met branching en retries, snel, zonder engineer. Elke eigenschap die dat prettig maakt bij tien events per dag is de eigenschap die bijt bij tienduizend.

## Vier maanden na launch doet je stack iets anders dan je denkt

Loop het executiepad af zoals het platform het ziet, niet zoals het canvas het tekent. Elke stap is een onafhankelijke taak. Er is geen transactie die ze overspant, dus dat stap vier slaagt zegt je niets over stap vijf. Retries gebeuren per taak, wat betekent dat een herhaalde LLM-call een tweede, volledig losstaand request tegen je OpenAI-account is, zonder enige herinnering dat de eerste misschien wél is geland. Opslag is een spreadsheet met een API ervoor: Airtable's REST API is gedocumenteerd op vijf requests per seconde per base, en er is geen row-level locking, geen foreign key, geen unique constraint waar je op kunt leunen om te dedupliceren.

De prompt woont in een formulierveld. Toen iemand hem zes weken terug verbeterde, werd de oude versie overschreven, niet opgevolgd. Niets in de run-historie vertelt je welke tekst welke output produceerde, want de historie bewaart inputs en outputs, niet het programma. De tenant-ID reist als string in een payload, gehandhaafd door welke filterstap dan ook die toevallig in het pad zit. En het enige kostensignaal in het hele systeem is één getal op een OpenAI-factuur, toegeschreven aan niets.

Niets daarvan is een misconfiguratie. Dat is de semantiek van het platform.

## Vier gaten die no-code nooit is gebouwd om te dichten

Teams noemen er meestal één en ontdekken de andere drie tijdens de fix. Ze versterken elkaar, en daarom voelen de symptomen willekeurig.

![Wanneer je een no-code AI-tool herbouwen echt moet overwegen](/images/blog/no-code-ai-tool-rebuild/1.jpg)

**Versiebeheer.** Prompts, modelkeuze, parsingregels en drempelwaarden zijn configuratie in een no-code stack, en configuratie is daar muteerbaar en zonder versie. Je kunt het niet diffen, niet terugrollen, geen kwaliteitsregressie tegen bisecten, geen twee varianten naast elkaar draaien. Zodra outputkwaliteit iets wordt waarvoor je verantwoording aflegt, moet de prompt onder versiebeheer met een versiestempel op elk opgeslagen resultaat. Waarom dat stempel dragend is, heb ik uitgewerkt in [prompt versiebeheer in productie](/blog/prompt-versioning-regression-testing), en het is het ene gat dat no-code niet te overtuigen is om te dichten.

**Idempotentie.** LLM-calls zijn langzaam en hangen af en toe. Automatiseringsplatformen reageren op een hangende stap door hem opnieuw te proberen. Zonder een key die zegt "dit ticket, deze revisie, al verwerkt" betekent een retry twee completions, twee writes, soms twee notes naar de klant. In een agentisch pad met tool calls betekent het twee restituties. De retry van het platform doet zijn werk correct en produceert een duplicaat, omdat de deduplicatie die het nodig heeft in je datamodel hoort te zitten, en dat datamodel is een spreadsheet.

**Tenant-isolatie.** Elf accounts in één Airtable-base betekent dat isolatie een filterexpressie is. Dat houdt, tot iemand een rapportageview bouwt, een branch toevoegt, of een tweede Zap tegen dezelfde base hangt en het filter vergeet. Er is geen databasepolicy die de grens handhaaft, dus de grens is een afspraak. Dat soort lek is niet theoretisch, en de vormen die het aanneemt zijn voorspelbaar genoeg dat ik ze heb gecatalogiseerd in [waar je multi-tenant AI-stack echt lekt](/blog/multi-tenant-ai-feature-data-leaks).

**Kostentransparantie.** Tokengebruik komt terug op elke API-response. Als niets in je pijplijn dat vastlegt per request, per tenant, per promptversie, dan zit je een factuur te reconciliëren tegen een aantal runs. Dat is de reden dat een verdubbelde rekening onverklaarbaar is: de informatie die nodig was om hem te verklaren is weggegooid op het moment dat ze werd gegenereerd. Gemiddelde kosten per request redden je ook niet, zoals [kostentoerekening per klant](/blog/llm-cost-attribution-per-customer) uiteenzet.

## De ontbrekende interne note is geen bug, het is een plafond

Dit is de echte keten achter de tickets die geen note krijgen. Er komt een lange thread binnen, twintig replies diep. Meer inputtokens betekent een langere completion, wat betekent dat de LLM-stap over de steptimeout van het platform heen loopt. De taak wordt als mislukt gemarkeerd en in de wachtrij gezet voor retry. Ondertussen schrijven drie andere Zaps naar dezelfde Airtable-base, de base raakt zijn rate limit, en de write geeft een 429 terug die de stap als tijdelijke fout behandelt. De retry vuurt uiteindelijk, de tweede LLM-call slaagt, de note wordt gepost, en het ticket draagt nu een antwoord dat gegenereerd is met een promptrevisie die kan afwijken van de eerste poging. Andere keren raakt het retrybudget stil op en krijgt het ticket simpelweg nooit een note.

Daar is geen fix voor binnen het tool. Wat het systeem nodig heeft is een queue met eigen concurrency-control, backpressure als de downstream store terugduwt, een timeoutbudget dat je zelf zet in plaats van overerft, en een idempotency key zodat de retry veilig is. Die vier dingen samen zijn wat een backend is. Meer stappen toevoegen, meer filters, of een "check of er al een note bestaat"-lookup levert je een race condition met extra latency op, want de check en de write zijn nog steeds niet atomair.

Hetzelfde plafond komt terug onder providerlimieten. Als de concurrency stijgt, vragen 429's van de modelprovider om een scheduler die van token buckets weet, niet om een blinde retry. Dat is het argument in [LLM rate limits in productie](/blog/llm-api-rate-limits-production).

## Wat een no-code AI-tool herbouwen werkelijk vervangt

Hier zetten teams zich schrap voor een rewrite vanaf nul, en die framing is verkeerd. Een herbouw verplaatst de executie naar een ander platform. Het deel waar je vier maanden aan validatie in hebt gestopt, blijft.

Vier maanden productieverkeer heeft je dingen opgeleverd die oprecht duur zijn om te verwerven: een categorietaxonomie die past bij hoe je agents werkelijk triëren, een prompt die echte klanttaal heeft overleefd, drempels voor wanneer je een antwoord voorstelt versus doorzet naar een mens, de beslissing om de agent in de loop te houden in plaats van automatisch te versturen, en een dataset van enkele duizenden echte inputs met door mensen aangepaste outputs in je tickethistorie. Die laatste is je eval-set. Het is het waardevolste artefact in de stack en het is overdraagbaar.

Wat vervangen wordt, is alles onder de logica: orkestratie, opslag, retry-semantiek, secrets, deploy, observability. Je koopt executiegaranties, geen nieuwe features.

## Wat de beslissing van patchen naar migreren kantelt

Op no-code blijven is vaak de juiste keuze. Draait de workflow puur intern, één tenant, kan een mislukte run wachten tot iemand het opmerkt, en kost het een afrondingsfout: dan is migreren een dure manier om je professioneel te voelen. Patch het en besteed die weken elders.

De signalen die het echt kantelen, ongeveer in de orde waarin ik ze weeg:

- **Iemand buiten het bedrijf is afhankelijk van de output.** Een SLA, een contractclausule of een voor de klant zichtbaar artefact betekent dat je rollback en reproduceerbaarheid nodig hebt, dus versiebeheer, dus code.
- **Meer dan één tenant delen een store.** Isolatie via filterexpressie overleeft de derde persoon die de automatisering aanpast niet.
- **Je kunt een kostengetal niet verklaren.** Niet-toerekenbare spend groeit tot hij blind gesneden wordt, meestal door het model te downgraden en de kwaliteit stil te verslechteren.
- **Correctheid hangt ervan af dat een retry geen werk dupliceert.** Elk schrijfpad dat geld, berichten of externe state raakt, hoort achter een idempotency key.
- **Twee of meer mensen bewerken nu de automatisering.** Een gedeeld muteerbaar canvas zonder diff en zonder review is waar stille regressies vandaan komen.
- **De workflow is voorbij de pakweg vijftien stappen met branching gegroeid.** Op die grootte zit je te programmeren, alleen in een editor zonder tests, zonder lokale run en zonder stack traces.

Eén signaal alleen betekent meestal patchen en monitoren. Drie of meer tegelijk, en low-code AI scaling stopt incrementeel te zijn, want elke patch is een omweg om een garantie die het platform niet biedt.

## De ticketworkflow naar een echte backend verhuizen

De volgorde is belangrijker dan de stackkeuze. Wat bij mij werkt:

1. **Bevries de no-code versie en exporteer alles.** Run-historie, prompttekst, taxonomie, Airtable-rijen. De historie wordt je regressiecorpus.
2. **Bouw de eval-harness vóór de service.** Een paar honderd echte tickets met het door een mens aangepaste antwoord als referentie, gescoord op categorie-accuratesse en prioriteitsovereenkomst. Zonder dit heb je geen manier om te bewijzen dat de herbouw niet slechter is.
3. **Schrijf het ingestiepad als een queued worker,** niet als een inline request handler.
4. **Shadow run.** Beide systemen consumeren dezelfde events, alleen Zapier schrijft naar Zendesk. Vergelijk een week.
5. **Zet één tenant per keer over,** de kleinste eerst, met het no-code pad warm als fallback.

De kern van de worker is onopvallende code, en dat is precies het punt:

ts
export async function handleTicket(evt: TicketEvent) {
  const key = `triage:${evt.tenantId}:${evt.ticketId}:${evt.updatedAt}`;
  if (!(await claims.acquire(key, { ttlSeconds: 86_400 }))) return; // retry-veilig

  const prompt = await prompts.get("ticket_triage", { pin: "v7" });
  const out = await llm.complete({
    model: "gpt-4.1-mini",
    input: prompt.render(evt),
    schema: TriageSchema,        // parsefout is een getypeerde error, geen leeg veld
    timeoutMs: 20_000,
  });

  await db.tx(async (t) => {     // één unit of work, of geen
    await t.triage.insert({ ...out.data, tenantId: evt.tenantId, promptVersion: prompt.version });
    await t.usage.insert({ tenantId: evt.tenantId, inTok: out.usage.input, outTok: out.usage.output });
  });

  await zendesk.postInternalNote(evt, out.data.reply);
}

Row-level security op de triage-tabel handhaaft de tenantgrens in de database in plaats van in een filter. De usage-insert is wat de factuur van volgende maand verklaarbaar maakt. De vastgepinde promptversie is wat de escalatie van afgelopen donderdag reproduceerbaar maakt.

## Wat je houdt, en wat je betaalt om te vervangen

Je houdt de prompt, de taxonomie, de drempels, de plek van de mens in de loop en de evaluatieset. Je vervangt het substraat, plus de onderdelen die nooit bestonden: queue, transactionele store, idempotentie, promptregister, tokenboekhouding, structured logs, CI met eval-gate, gefaseerde deploy. Die lijst ligt dicht bij de volledige zevenlagen-opsomming in [wat een volledige AI-feature build echt bevat](/blog/full-ai-feature-build-scope-cost), en wat teams onderschatten is dat de modelintegratie daarin één laag is.

Over de economie moet je eerlijk zijn voordat je toezegt. Een herbouw van een werkende automatisering levert op dag één geen nieuwe capaciteit voor de gebruiker op, dus de onderbouwing leunt op voorkomen incidenten, teruggewonnen engineeringtijd en beheersbare kosten. Als die rekensom niet uitkomt, waren de signalen hierboven waarschijnlijk nog niet sterk genoeg. De aanpak in [de ROI-businesscase voor een AI-feature](/blog/ai-feature-roi-business-case) gebruik ik om dat te toetsen, en [build vs buy](/blog/build-vs-buy-ai-features) behandelt de aangrenzende vraag of je dit überhaupt zelf moet bezitten.

Valt de beslissing op migreren, dan raakt het werk backend, modelintegratie, datalaag, infrastructuur en deploy, en dat is een Full Build: zes tot twaalf weken, end to end, in eigendom van één senior engineer in plaats van verdeeld over een team. Hoe ik dat scope staat op de [servicespagina](/services), en heb je een no-code workflow die echt verkeer draagt en begint te missen, stuur me dan de run-historie en de stappenlijst via [contact](/contact), dan vertel ik je welk van de vier gaten je werkelijk pijn doet.
