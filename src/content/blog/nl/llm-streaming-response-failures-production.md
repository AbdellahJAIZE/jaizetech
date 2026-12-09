---
title: "LLM streaming productie: 5 manieren waarop het breekt"
description: "LLM streaming productie breekt op drie manieren achter één leeg scherm. Wat je logt, waarom retry gevaarlijk is en welk clientcontract je nodig hebt."
published: "2026-12-09"
tags: ["LLM streaming", "productie-AI", "SSE", "hardening", "idempotency"]
ogImage: "/images/blog/llm-streaming-response-failures-production/cover.jpg"
primaryService: "hardening"
---
---
title: "LLM streaming productie: 5 manieren waarop het breekt"
description: "LLM streaming productie breekt op drie manieren achter één leeg scherm. Wat je logt, waarom retry gevaarlijk is en welk contract je client nodig heeft."
published: 2026-12-09
tags: ["LLM streaming", "productie-AI", "SSE", "hardening"]
ogImage: /images/blog/llm-streaming-response-failures-production/cover.jpg
primaryService: hardening
slug: llm-streaming-response-failures-production
---

Een stream die 87% van zijn tokens heeft afgeleverd, is geen 87% succes. Het is een mislukking, en je HTTP-metrics hebben hem vrijwel zeker als een 200 gelogd. De statuscode wordt geschreven zodra de response headers wegflushen, en dat gebeurt voordat het model één token heeft geproduceerd. Elke grafiek die op statuscodes is gebouwd vertelt je dus dat het verzoek prima ging, terwijl de gebruiker naar een zin staart die stopt na "het bedrag wordt".

Dat gat is precies de reden dat LLM streaming productie een eigen bugklasse is, los van de vraag of het antwoord van het model inhoudelijk goed was. Correctheid zit in de content. Streaming zit in de aflevering: een SSE- of WebSocket-verbinding die openblijft over een load balancer, een proxy, een mobiel netwerk en een browsertab, en elk daarvan kan het gesprek beëindigen zonder de andere kant te vertellen waarom. Demo's laten dit nooit zien, want een demo is één tab op één wifi-netwerk die met localhost praat.

Hieronder staan de fouten die ik blijf vinden als een chatfeature in productie "vastloopt", en de fix per fout. Ze zijn mechanisch, en dat is goed nieuws: anders dan hallucinatie is dit allemaal engineering die je kunt afmaken.

## Drie storingen in LLM streaming productie achter één leeg scherm

Voordat je iets kunt repareren moet je deze drie uit elkaar kunnen houden, want het juiste antwoord verschilt per geval en vanaf de stoel van de gebruiker zien ze er identiek uit.

**Client disconnect.** De browsertab ging naar de achtergrond en het OS schorste de socket, de gebruiker liep van wifi naar 5G, of navigeerde weg. Jouw server trekt vrolijk verder tokens bij de provider en schrijft ze in een socket die niemand leest. De telefoon van de gebruiker toont ondertussen het laatste token dat hij binnenkreeg.

**Timeout in de infrastructuur.** Idle timeouts meten het gat tussen bytes, niet de totale duur, dus een gestaag stromende stream overleeft ze meestal. Het gevaarlijke venster ligt vóór het eerste token: retrieval, een lange system prompt, een reasoning-fase. De idle timeout van een AWS ALB staat standaard op 60 seconden, nginx `proxy_read_timeout` staat standaard op 60 seconden, en de Cloudflare-proxy geeft het na 100 seconden op met een 524. Als je time-to-first-token op een zware RAG-turn over de laagste van die drie kruipt, sloopt de hop die het dichtst bij de gebruiker zit de verbinding, en je applicatielogs tonen helemaal niets vreemds.

**Afkapping aan providerkant.** De stream eindigt netjes wat het transport betreft, maar `finish_reason` is `length` omdat je tegen `max_tokens` aanliep, of er ging een contentfilter af, of de provider stuurde halverwege een error-object nadat hij al een 200 had teruggegeven. Dit is de gemeenste van de drie, omdat de tekst binnenkomt alsof hij af is. Niemand valideert hem.

De fix is voor alle drie dezelfde en hij is saai: één outcome-record per stream, weggeschreven aan het eind van elke stream, onafhankelijk van de HTTP-status. Aantal tokens, bytecount, `finish_reason` zoals de provider die rapporteerde, of je eigen terminal event is verstuurd, of de client die heeft bevestigd, time-to-first-token, totale duur, en welke kant de verbinding heeft gesloten. Zolang dat niet bestaat ben je aan het gokken, en dat gokken is de reden dat drie bugs als één ticket binnenkomen. Dit is de streaming-variant van het gat dat ik beschrijf in [AI monitoring in productie](/blog/llm-observability-production-monitoring): de metrics die je uit je webstack hebt overgenomen meten requests, en een stream is geen request.

## De tool call die de helft van zijn argumenten als geldig uitziende JSON streamt

Providers streamen de argumenten van een tool call als token-deltas, net als tekst. Je accumuleert ze per tool-call index en parset zodra je denkt dat je het hele ding hebt. In dat "zodra je denkt" zit de bug.

![LLM streaming productie: 5 manieren waarop het breekt](/images/blog/llm-streaming-response-failures-production/1.jpg)

Stel dat er een refund-tool wordt aangeroepen en de stream sterft halverwege de argumenten. Dan heb je dit in handen:

json
{"order_id": "A-4471", "refund_amount": 24

Dat parset niet, je vangt de error, en er gebeurt niets. Neem nu dezelfde afkapping twee tokens eerder:

json
{"order_id": "A-4471"}

Geldige JSON. Parset zonder klagen. Als `refund_amount` optioneel is in je schema, of als je er een default voor hebt, heb je net een side effect gebouwd op een partial tool call JSON-fragment. Ik heb dezelfde vorm gezien met een `filters`-object dat leeg aankwam, waardoor een afgebakende query een full-table read werd.

De regel: een geslaagde parse is geen signaal dat de stream klaar is. Voer een tool call alleen uit als de stream een terminale `finish_reason` van `tool_calls` rapporteerde (of jouw WebSocket-equivalent) en de geaccumuleerde argumenten valideren tegen het volledige schema, met alle verplichte velden aanwezig. Behandel een niet-afgeronde stream als nul tool calls, niet als het aantal dat je nog net in elkaar hebt kunnen zetten. Schemavalidatie op de accumulatiebuffer is de guard, en dat is het streaming-geval van het probleem in [gestructureerde output fouten](/blog/llm-structured-output-failures-production). De uitvoeringsordening-helft overlapt met de [tool calling fouten](/blog/llm-tool-calling-failures-production) waar niemand een dashboard voor heeft.

## Een gebroken stream opnieuw proberen is soms erger dan hem laten liggen

De reflex na een afgekapte stream is retry, en voor een read-only antwoord is dat correct. Opnieuw prompten, opnieuw streamen, de gebruiker krijgt een fris antwoord, jij betaalt twee keer voor de tokens. Irritant, niet gevaarlijk.

Op een schrijfpad is het een andere situatie. Als de stream werd afgekapt nadat het model een complete tool call had uitgestuurd, en jouw executor die had uitgevoerd voordat de verbinding stierf, dan levert een retry LLM retry duplicate side effects op: twee terugbetalingen, twee agenda-uitnodigingen, twee mails naar dezelfde klant. De gebruiker zag een onvolledig antwoord en klikte nog een keer, dus van zijn kant lijkt dit één actie.

Wat het moeilijk te doorgronden maakt, is dat je vanaf de client vaak niet kunt vaststellen of het side effect is gecommit. De verbinding die die informatie draagt, is nou juist de verbinding die brak.

Scheid de twee retry-domeinen dus expliciet. Tekstgeneratie is standaard retryable. Tool-uitvoering is alleen retryable via een idempotency-ledger. Schrijf vóór uitvoering een rij weg, gesleuteld op iets dat stabiel is over retries heen, typisch `(conversation_id, turn_id, tool_call_id)`, met status `pending`, en zet die daarna met het resultaat op `committed`. Bij een retry zoek je eerst die key op: `committed` betekent dat je het opgeslagen resultaat in de nieuwe stream replayt in plaats van de tool opnieuw aan te roepen, en `pending` betekent dat een mens of een reconciliatiejob beslist, omdat je werkelijk niet weet of het externe systeem het heeft toegepast. De `tool_call_id` van de provider is meestal stabiel genoeg om dit aan te ankeren. Genereert je framework ids opnieuw bij een retry, bouw dan je eigen hash uit de turn plus de toolnaam plus de gecanoniseerde argumenten.

## De client moet weten dat "done" nooit is verstuurd

De meeste streaming clients die ik open behandelen het einde van de bytestream als het einde van het antwoord. De reader loop stopt, de typindicator gaat uit, het bericht wordt als compleet gemarkeerd en in de historie opgeslagen. Die logica kan een afgerond antwoord niet onderscheiden van een SSE stream interruption, en dat is precies hoe afgekapte tekst als een legitiem assistant-bericht wordt opgeslagen en later als context terug naar binnen gaat.

Stuur een expliciet terminal event en laat de client het verplicht stellen:
event: token
data: {"seq": 412, "text": " teruggestort"}

event: done
data: {"seq": 413, "finish_reason": "stop", "usage": {"output_tokens": 413}}

De regel aan clientkant wordt: een bericht is alleen compleet als er een `done`-event is aangekomen met een acceptabele `finish_reason`. Geen `done`, of `finish_reason: "length"`, en de deeltekst blijft op het scherm staan, gemarkeerd als onvolledig, met een retry-knop, en wordt niet als afgeronde turn in de historie geschreven. Sequencenummers kosten vrijwel niets en laten je gaten detecteren van een proxy die bufferde en iets liet vallen. Stuur meteen ook een heartbeat (een SSE-commentaarregel is genoeg) elke 15 tot 20 seconden tijdens de fase vóór het eerste token, zodat idle timeouts niet meer afgaan, en zet `X-Accel-Buffering: no` plus geen compressie op het stream-endpoint, want een bufferende proxy houdt je tokens graag vast en geeft ze in één klomp af.

## Backpressure, en betalen voor tokens die niemand leest

Het stillere kostenprobleem: als de client de verbinding verbreekt, aborteert jouw server dan het upstream providerverzoek? In veel codebases is het antwoord nee. De handler blijft de providerstream tot het eind leegtrekken, schrijft in een dode socket, en je krijgt een rekening voor elk output-token van een antwoord dat geen mens ooit zal zien. Op een feature met lange antwoorden en wankele mobiele clients is dat echt geld, en het verstopt zich in de algemene ruis waar ik over schreef in [LLM kosten productie piek](/blog/llm-cost-spike-production).

Draad cancellation van voor naar achter door: het disconnect-signaal van je framework moet de providercall cancellen, wat in de meeste SDK's betekent dat je een abort signal of cancellation token doorgeeft in plaats van op garbage collection te vertrouwen. Beslis daarna wat een langzame consument met je doet. Buffer je ongelimiteerd per verbinding zodat een trage renderer je event loop niet kan stallen, dan wordt geheugen de limiet op je concurrency. Buffer je niet, dan werkt backpressure van één trage client door tot aan de providerverbinding. Kies er bewust één, geef hem een bovengrens, en load-test met kunstmatig trage readers, niet alleen met snelle.

## Resumen, herstarten, of zichtbaar falen

Als je een AI-stream in productie opnieuw verbindt, heb je precies drie eerlijke opties, en de keuze hoort bij het type turn, niet bij een globale configvlag.

- **Resumen.** De server houdt de tot nu toe geproduceerde tokens in een buffer, gesleuteld op turn-id met een korte TTL, de client verbindt opnieuw met de laatste `seq` die hij zag, en de server replayt vanaf daar. Beste ervaring, meeste werk, en het werkt alleen als generatie serverside doorloopt nadat de client is verdwenen.
- **Herstarten.** Draai de turn helemaal opnieuw. Acceptabel voor read-only antwoorden, met de aantekening dat niet-deterministische output betekent dat de gebruiker een ander antwoord kan zien verschijnen, en je betaalt dubbel.
- **Zichtbaar falen.** Houd de deeltekst, label hem als onvolledig, bied retry aan. Dit is de juiste default voor elke turn die een schrijfpad heeft aangeraakt, en degene die de meeste teams overslaan omdat het voelt als toegeven dat je verloren hebt.

Schrijf die beslissing per turn-type op voordat je de reconnect-code aanraakt. Een stream die herstelt op een manier die de gebruiker kan zien en begrijpen, is een gelogd en herstelbaar event. Een stream die stil een side effect opnieuw afvuurt wordt een supportticket dat je niet kunt reconstrueren, en dat is dezelfde val die ik beschrijf in [AI-feature failover strategie](/blog/llm-provider-outage-failover-strategy).

Staat je chatfeature live en komen de vastloop-tickets al binnen, dan is dit het terrein dat [Production Hardening](/services) dekt: drie tot zes weken waarin de stream-outcome logging, de idempotency-ledger, het terminal-event contract en de timeout- en cancellation-controls op deployniveau erin gaan, zodat het echte netwerken overleeft. Stuur me het symptoom en je stack via [contact](/contact) en ik vertel je naar welke van de drie storingen je eigenlijk kijkt.
