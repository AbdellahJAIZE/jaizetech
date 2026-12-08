---
title: "LLM tool calling fouten: succesvolle call, mislukte actie"
description: "LLM tool calling fouten zijn vaak onzichtbaar: de call meldt succes maar wijzigt niets. Lees de drie bugs en de guardrail die ze allemaal afvangt."
published: "2026-12-08"
tags: ["LLM tool calling fouten", "AI agents", "production hardening", "tool calling", "observability"]
ogImage: "/images/blog/llm-tool-calling-failures-production/cover.jpg"
primaryService: "hardening"
---
Hoeveel tool calls doet je agent in een normale sessie, en welk percentage daarvan heeft echt iets veranderd in een achterliggend systeem? Als je het tweede deel niet uit een dashboard kunt halen, heb je geen zicht op de meest voorkomende klasse van LLM tool calling fouten: de call die een 200 teruggaf, netjes gelogd werd, en helemaal niets deed.

Ik word steeds binnengehaald bij agent-features die al live staan. Het team heeft het zware werk gedaan. De tool schemas zijn gedefinieerd, de loop stopt netjes, de JSON parseert. En toch blijven er supporttickets binnenkomen waarin de agent met volle overtuiging tegen een gebruiker zei "ik heb je abonnement omgezet naar jaarfacturatie" terwijl billing geen enkele wijziging laat zien. Niemand kan het reproduceren, want de trace ziet er goed uit. Het model vroeg om een tool, de tool werd aangeroepen, de tool antwoordde, het model vatte het antwoord samen. Elke schakel in de keten rapporteert succes.

Hieronder staat het patroon waarvan ik inmiddels aanneem dat het aanwezig is tot ik het tegendeel heb bewezen, opgesplitst in de drie afzonderlijke bugs die teams vaak in één ticket proppen, plus de ene guardrail die alle drie afvangt. Ik schreef eerder over [het stoppen van een agent die eeuwig blijft loopen](/blog/ai-agent-loop-guardrails-production) en over [kapotte gestructureerde output](/blog/llm-structured-output-failures-production). Dit is de laag ertussen: de call was goed gevormd, de loop deed precies wat hij moest doen, en de actie was nog steeds verkeerd.

## De tool call die succes meldt en niets deed

Begin hier, want dit is de fout die teams als laatste vinden. Een agent roept `update_user_preferences(user_id="u_8841", timezone="Europe/Amsterdam")` aan. Je handler valideert de payload, voert de update uit, raakt nul rijen omdat `u_8841` vorig kwartaal soft-deleted is, en retourneert `{"status": "ok"}` omdat dat is wat de update-call van de ORM teruggeeft zolang hij niet gooit. Het model leest "ok" en vertelt de gebruiker dat het geregeld is.

Ik zie dit het vaakst bij handlers die zijn geschreven als dunne wrapper om een interne HTTP-API, waarbij de wrapper `response.status_code < 400` checkt en verder niets. Een PATCH op een niet-bestaand maar geldig uitziend ID geeft vaak een 204. Een queue-publish geeft 202, of er nu een consumer bestaat of niet. Een update naar Salesforce of HubSpot met een onbekende veldnaam accepteert het verzoek regelmatig en laat het veld stil vallen. Geen van die dingen is een modelfout. Het zijn API-contractfouten die pas zichtbaar worden zodra iets non-deterministisch de argumenten kiest.

De fix zit niet in de prompt. Een tool handler moet de resulterende staat teruggeven, geen statuswoord. Laat `update_user_preferences` het preferences-object retourneren dat hij net heeft weggeschreven, teruggelezen uit de bron van waarheid. Als die read-back niet overeenkomt met wat er is gevraagd, geef dan een fout terug aan het model en geen succes. Die ene wijziging verandert een stille no-op in een luide fout waar de agent echt op kan reageren, en het geeft je iets om op te asserten in een test.

## Verkeerde tool en verkeerde argumenten zijn twee verschillende bugs

Teams melden beide als "de agent maakte een fout" en proberen daarna beide op te lossen met promptaanpassingen. Ze hebben andere oorzaken en andere fixes, en het door elkaar halen is precies waarom de prompt blijft groeien terwijl de foutratio niet beweegt.

![LLM tool calling fouten: succesvolle call, mislukte actie](/images/blog/llm-tool-calling-failures-production/1.jpg)

Een verkeerde toolkeuze is een probleem in je schema-ontwerp. Het gebeurt als twee tools overlappen in wat hun beschrijving suggereert. `search_orders` en `get_order_history` worden tot in de eeuwigheid verwisseld, want niets in die namen vertelt het model welke van de twee een datumrange aanneemt. Hetzelfde geldt voor `send_email` tegenover `notify_customer`, of `cancel_subscription` tegenover `update_subscription(status="cancelled")`. Als een competente nieuwe engineer de implementatie zou moeten lezen om de juiste te kiezen, heeft het model geen kans. De fix is de overlappende tools samenvoegen, of de beschrijvingen in één zin wederzijds uitsluitend maken ("Gebruik voor exacte lookups op order-ID. Voor alles met een datumrange of statusfilter: search_orders"). Ik heb selectiefouten harder zien dalen door een tool te verwijderen dan door hem beter te beschrijven.

Het tweede dat je moet meten: het aantal tools. Hoe meer tools in context, hoe slechter de selectie, en die degradatie is in mijn ervaring niet geleidelijk. Ergens voorbij ruwweg vijftien of twintig tools, zeker bij overlappende domeinen, zakt de selectienauwkeurigheid in. Heeft je agent veertig tools, dan is het antwoord vrijwel altijd een router die per taaktype een handvol tools exposeert, niet een langere system prompt.

Verkeerde argumenten bij de juiste tool is een validatieprobleem, en dat is degene die daadwerkelijk foute data wegschrijft.

## De parameter die je API stil accepteert

Het model kiest `cancel_subscription` correct. Daarna heeft het een `subscription_id` nodig, en dat ID heeft het nergens in het gesprek gekregen. Dus produceert het iets met de vorm van een subscription-ID. `sub_` plus twaalf plausibele tekens. Modellen zijn extreem goed in het genereren van dingen die passen bij een format dat ze uit je schema-voorbeeld hebben afgeleid.

Vervolgens gebeuren er twee dingen, afhankelijk van je stack. Of het ID bestaat niet en je krijgt een 404, wat irritant is maar zichtbaar. Of het bestaat wél en hoort bij een andere tenant, en dan heb je geen function calling error maar een [datalek tussen tenants](/blog/multi-tenant-ai-feature-data-leaks). Dat tweede geval is zeldzaam maar niet theoretisch: korte ID-ruimtes, oplopende integers en testfixtures die een namespace delen met productie maken collisions bereikbaar.

De frequentere variant is subtieler. Datumargumenten zijn de ergste. Vraag een agent om "de order van afgelopen dinsdag te crediteren" en hij rekent een datum uit. Of dat de juiste is, hangt ervan af of hij de datum van vandaag kent, in welke tijdzone het bedrijf draait, en of "afgelopen dinsdag" zes of dertien dagen terug betekent. Ik behandel elk relatief tijdsargument inmiddels als een bug tot de handler het oplost tegen een server-side klok en de absolute timestamp die hij gebruikte terugkoppelt. Hetzelfde voor valutabedragen, waar een model `€45` naar `4500` of `45.00` omzet op basis van helemaal niets, tenzij je schema expliciet is over minor units.

Enum-argumenten lijken veilig en zijn dat niet. Als `status` de waarden `active|paused|cancelled` aanneemt en het model stuurt `canceled`, dan weigert een strikte validator dat en kan de agent het opnieuw proberen. Een tolerante handler die lowercased en fuzzy matcht accepteert het, en dat gaat goed tot de dag dat hij `cancelled` op `cancel_pending` matcht. Wees strikt aan de grens en laat de retry de spelling oplossen.

## Retries maken van één foute call vijf betaalde

Hier komen de kosten vandaan. Een gehallucineerd argument is een perfecte retry-kandidaat, want de agent krijgt een zinnige foutmelding terug, redeneert erover en probeert het opnieuw met een ander plausibel argument. Elke poging ziet er lokaal redelijk uit in de trace. Niets in de loop weet dat poging vier dezelfde fout is als poging één met andere willekeurige tekens.

Drie faalmodi versterken elkaar hier. De voor de hand liggende is kosten, en die vallen hoger uit dan je denkt omdat het mislukte tool-resultaat in context blijft staan voor elke volgende turn, waardoor elke retry duurder is dan de vorige. De tweede is latency: vijf sequentiële tool calls van 400 ms plus vijf modelturns maken van een interactie van twee seconden er een van vijftien. De derde veroorzaakt de incidenten, en dat is een niet-idempotente tool die na een timeout opnieuw wordt aangeroepen. De eerste call slaagde langzaam, de client gaf op, de agent probeerde het opnieuw, en nu staan er twee creditnota's.

Caps die echt helpen, in de volgorde waarin ik ze toevoeg:

- Een harde limiet op het totaal aantal tool calls per gebruikersturn, niet per sessie. Zes is royaal voor de meeste agents.
- Een retry-limiet van twee per tool voor alles dat schrijft. De derde poging slaagt niet, die kost alleen geld.
- Detectie van herhaalde calls: wordt dezelfde tool twee keer aangeroepen met argumenten die alleen verschillen in een veld met de vorm van een ID, stop dan en vraag het de gebruiker. Die ene check vangt ID-hallucinatie schoon af.
- Idempotency keys op elke write-tool, gegenereerd door jouw code op basis van de gebruikersturn, nooit door het model. Een idempotency key die het model bedenkt is geen idempotency key.

## Valideren voor uitvoeren: één guardrail voor alle LLM tool calling fouten

De stap die alle drie de faalklassen samenbrengt in één zichtbaar event zit tussen de voorgestelde call van het model en de daadwerkelijke uitvoering. Geen schemavalidatie, die heb je al. Validatie tegen echte state.

Concreet, voordat een write-tool draait:

python
def execute_tool_call(call, session):
    spec = TOOLS[call.name]

    # 1. Elk entity-ID moet via een eerdere read in het gesprek
    #    zijn gekomen, niet door het model zijn geproduceerd.
    for field in spec.entity_id_fields:
        value = call.args.get(field)
        if value and value not in session.observed_ids:
            raise ToolCallRejected(
                f"{field}={value} is nooit door een read-tool teruggegeven. "
                f"Roep eerst de juiste zoek-tool aan."
            )

    # 2. Resolve de entity en check of die binnen scope valt.
    entity = spec.load(call.args, tenant=session.tenant_id)
    if entity is None:
        raise ToolCallRejected(f"Geen {spec.entity} matcht deze argumenten.")

    # 3. Check of de overgang legaal is voor de huidige staat.
    spec.assert_transition_allowed(entity, call.args)

    result = spec.run(call.args, entity)

    # 4. Lees terug en vergelijk. Geen statuswoorden.
    return spec.read_back(entity.id)

De eerste check doet het meeste werk. Houd elk ID bij dat je read-tools tijdens de sessie teruggeven, en weiger elk write-argument met een ID dat het model nooit heeft gezien. Die ene regel elimineert argument-hallucinatie voor identifiers, en dat is de schadelijkste variant van de bug. De derde check vangt een verkeerde toolkeuze en illegale argumenten in één keer af: roept de agent `cancel_subscription` aan op iets dat al geannuleerd is, of `apply_refund` op een onbetaalde factuur, dan vertelt de state je dat voordat de write het doet.

Dit is dezelfde reflex als modeloutput behandelen als untrusted input bij [prompt-injectie](/blog/prompt-injection-production-guardrails). Een tool call is een verzoek van een niet-vertrouwde client die toevallig heel goed is in het schrijven van overtuigende verzoeken.

## Wat je gaat dashboarden zodra de guardrail staat

Die validatielaag is ook je instrumentatie, en dat deel verkopen teams zichzelf te kort. Elke afwijzing is nu een gelabeld event met een reason code, en dat levert de panelen op die eerder onmogelijk waren:

- Tool calls per gebruikersturn, p50 en p95. In die p95 zitten je retry-stormen.
- Afwijzingsratio per reden: onbekend ID, entity buiten scope, illegale overgang, mislukte read-back. De verhouding vertelt je of je schemas of handlers moet fixen.
- Slagingspercentage van write-tools, gemeten via read-back match en niet via HTTP-status.
- Verwarringsparen in selectie: welke tool werd direct voor een afwijzing aangeroepen, en welke tool loste het op. Twee tools die daar steeds samen opduiken horen samengevoegd te worden.
- Kosten per afgeronde taak tegenover kosten per afgebroken taak. In die afgebroken taken verdwijnt meestal het geld, en ze zijn onzichtbaar in rapportage op gemiddelden, zoals ik beschreef bij [kostentoerekening per klant](/blog/llm-cost-attribution-per-customer).

Weet je niet waar te beginnen, instrumenteer dan eerst. Een week eerlijke [monitoring in productie](/blog/llm-observability-production-monitoring) op tool calls vertelt je welke van de drie faalklassen je werkelijk hebt, en dat is zelden degene die het team aannam.

Een live agent van "werkt meestal" naar "betrouwbaar genoeg dat support zijn beweringen niet meer handmatig nacheckt" krijgen is een [Production Hardening](/services)-traject van drie tot zes weken: validatielagen op elke write-tool, retry caps, evals die asserten op resulterende state in plaats van op modeltekst, en het dashboard dat de volgende regressie binnen een uur zichtbaar maakt in plaats van binnen een sprint. Heb je een agent in productie en kun je me nu niet vertellen welk deel van zijn tool calls echt iets heeft veranderd, dan is dat het gesprek om te [beginnen](/contact).
