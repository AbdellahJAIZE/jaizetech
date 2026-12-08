---
title: "LLM kosten per klant: waarom het gemiddelde je bedriegt"
description: "Een gemiddelde verbergt wie wat kost. Zo bouw je attributie voor llm kosten per klant, per feature en per workflow in een paar dagen."
published: "2026-12-08"
tags: ["llm kosten per klant", "ai cost monitoring", "token cost tracking", "llm observability", "ai finops"]
ogImage: "/images/blog/llm-cost-attribution-per-customer/cover.jpg"
primaryService: "hardening"
---
Veel teams die ik spreek over LLM-spend kunnen me hun gemiddelde kosten per request noemen. Bijna niemand kan me vertellen wat hun duurste klant kost. Dat eerste getal voelt als controle en is vooral decoratie: het beweegt langzaam, het verbergt alles wat interessant is, en het beantwoordt de vraag niet die uiteindelijk van finance komt, namelijk van wie dit verbruik is. Dat gat dicht je met attributie: llm kosten per klant, per feature en per workflow.

Dit wordt pas urgent nadat je de voor de hand liggende lekken hebt gedicht. Teams die een piek onder controle krijgen met caching, model routing en loop caps stoppen daar meestal, want de grafiek ging omlaag. Daarna willen ze een prijs op de AI-feature zetten, een trial-account afknijpen of beslissen of die enterprise-pilot winstgevend is, en dan blijkt de factuur van de provider één regel te zijn voor het hele product.

Wat volgt is de instrumentatie die ik bouw als dat moment aanbreekt. Het is een paar dagen werk als je al requests logt, en het verdient zich terug zodra iemand je vraagt een prijs te verdedigen.

## Gemiddelde kosten per call is het meest geruststellende getal dat je hebt

Een gemiddelde slaat een verdeling plat die bijna nooit plat is. In elke productie-AI-feature die ik heb gemeten volgt verbruik een long tail: een klein aantal tenants, gebruikers of workflows genereert een disproportioneel deel van de tokens. Het gemiddelde zit comfortabel in het midden, ver weg van zowel de accounts die je niets kosten als van die ene die meer kost dan zijn abonnement opbrengt.

Drie dingen verdwijnen in dat gemiddelde:

- **Variatie per klant.** De een uploadt contracten van 400 pagina's, de ander plakt twee alinea's. Zelfde feature, zelfde prompt, een ordegrootte verschil in input tokens.
- **Variatie per feature.** De samenvatter is goedkoop en draait continu. De agentic research-flow draait zelden en kost per aanroep vijftig keer zoveel.
- **Verkeer dat geen gebruiker is.** Retries, cronjobs, backfills, eval runs en je eigen staging-omgeving gaan allemaal door dezelfde API-key heen. Bij meer dan één audit bleek de grootste kostenpost een interne job te zijn waar niemand als "gebruiker" aan had gedacht.

Je kunt daar niets van prijzen, afknijpen of heronderhandelen op basis van een gemiddelde. Het bruikbare artefact is een ledger per tenant en per feature, en de enige manier om die te krijgen is de attributie vastleggen op het moment van de call, want de provider gaat het je nooit toesturen.

## Waar het geld binnen één request echt heen gaat

Voordat je de ledger bouwt, moet je kostenmodel kloppen, anders attribueer je met veel zelfvertrouwen verkeerde getallen. Completion tokens zijn het deel waar iedereen aan denkt en vaak de kleinere helft van de rekening.

![LLM kosten per klant: waarom het gemiddelde je bedriegt](/images/blog/llm-cost-attribution-per-customer/1.jpg)

Op de huidige Anthropic-tarieven is output vijf keer zo duur als input (Opus 5 op $5 per miljoen input en $25 per miljoen output). Cached input reads rekenen ongeveer een tiende van het basistarief, terwijl het schrijven naar de cache rond een factor 1,25 boven basis-input zit. Extended thinking wordt als output gefactureerd, of je de reasoning laat zien of niet. Eén logische "request" kan dus vier verschillende eenheidsprijzen bevatten, en je ledger heeft alle vier de velden nodig, anders lopen je cijfers per klant binnen een week uit de pas met de factuur.

Daarnaast is er de structurele kost die niets met het model te maken heeft. Een RAG-antwoord is geen enkele call: het is een embedding-call, misschien een rerank, de generatie zelf, en soms een tweede generatie omdat de eerste output door de schemavalidatie viel. Een agent-turn kan tien calls zijn met een groeiende message history, waarbij elke stap het volledige transcript opnieuw verstuurt. Tool results, opgehaalde chunks en system prompts domineren de input tokens in de meeste systemen die ik heb bekeken. Als je per "AI-actie" factureert, meet dan de hele workflow en niet de laatste call erin. Waar die spend zich concentreert heb ik uitgewerkt in [wat een productie-LLM-feature in 2026 echt kost](/blog/cost-of-production-llm-2026); de attributielaag hier ligt bovenop dat kostenmodel, niet in plaats daarvan.

## Tag bij de call, niet in een spreadsheet achteraf

Attributie is goedkoop als je het doet op het punt van de model-call en vrijwel onmogelijk als je het uit facturen probeert te reconstrueren. De regel die ik toepas: niets roept de provider-SDK direct aan. Alles gaat door één dunne wrapper die de tags als argumenten eist, zodat een ongetagde call een type-fout is in plaats van een gat dat je drie weken later ontdekt.

python
def complete(*, tenant_id, feature, trigger, workflow_id, **kwargs):
    resp = client.messages.create(**kwargs)
    u = resp.usage
    usage_log.write({
        "ts": utcnow(),
        "tenant_id": tenant_id,      # het factureerbare account, niet de gebruiker
        "user_id": kwargs.pop("user_id", None),
        "feature": feature,          # "support-reply", "contract-summary"
        "trigger": trigger,          # user | cron | retry | eval | internal
        "workflow_id": workflow_id,  # één id over alle calls in een keten
        "model": resp.model,
        "input_tokens": u.input_tokens,
        "cache_read_tokens": u.cache_read_input_tokens,
        "cache_write_tokens": u.cache_creation_input_tokens,
        "output_tokens": u.output_tokens,
        "cost_eur": price(resp.model, u),
    })
    return resp

Vijf velden dragen vrijwel alle waarde. `tenant_id` is het account dat je factureert, en dat is niet altijd de gebruiker die klikte. `feature` moet de naam zijn die de business gebruikt, niet de functienaam, anders is je ledger onleesbaar zodra iemand refactort. `trigger` scheidt echte vraag van retries en je eigen jobs. `workflow_id` is het veld dat mensen overslaan en later missen: zonder dat veld kun je de kosten van een agent-run optellen maar nooit uitleggen, omdat je niet ziet dat stap vier negen keer heeft gelopen.

Bereken `cost_eur` bij het schrijven, uit een prijstabel die je in code versioneert, en bewaar de ruwe tokenaantallen ernaast. Prijzen veranderen, en een ledger die alleen geld opslaat kun je niet herrekenen. Je kosten per call schuiven ook stil in de andere richting wanneer een provider het modelgedrag onder een stabiele alias verwisselt, een apart probleem dat ik heb beschreven in [stille modelupdates](/blog/silent-model-updates-ai-feature).

Eén waarschuwing als je multi-tenant bent: de `tenant_id` in je kostenlog is dezelfde identifier die je op het retrieval-pad moet afdwingen, en het goed krijgen voor facturatie terwijl het losjes blijft in de vector store is een bekend patroon. [Waar je multi-tenant RAG-stack echt lekt](/blog/multi-tenant-ai-feature-data-leaks) dekt die kant.

## Zo haal je llm kosten per klant uit logs die je al hebt

Log je al requests, dan ben je er bijna. De ledger is een tabel met één rij per model-call en een handvol rollups erbovenop. Token cost tracking heeft geen vendorplatform nodig om te beginnen; het heeft een tabel en een dagelijkse aggregatie nodig.

sql
select tenant_id, feature,
       sum(cost_eur)                     as cost_eur,
       sum(cost_eur) filter (where trigger in ('retry','cron')) as non_user_cost,
       count(*)                          as calls,
       count(distinct workflow_id)       as workflows,
       sum(cost_eur) / nullif(count(distinct user_id), 0) as cost_per_active_user
from llm_usage
where ts >= date_trunc('month', now())
group by 1, 2
order by cost_eur desc;

Twee kolommen doen hier het echte werk. `non_user_cost` vertelt je hoeveel van de rekening van een klant jouw eigen machinerie is in plaats van hun gedrag, en dat cijfer is vaak pijnlijk. `cost_per_active_user` is het getal dat je daadwerkelijk kunt vergelijken met wat dat account je per seat betaalt.

Reconcilieer de ledger één keer per maand tegen de factuur van de provider. Zit je totaal binnen een paar procent, dan kun je erop bouwen. Zo niet, dan heb je ergens ongetagd verkeer, meestal een script, een notebook of een tweede API-key die niemand aan de wrapper heeft gehangen. Dat gat vinden is het werk al waard. De meeste van deze data hoort op dezelfde plek als je latency- en faaltelemetrie en niet in een losse kostentool, en daarom behandel ik llm cost allocation als onderdeel van [LLM-observability in productie](/blog/llm-observability-production-monitoring) in plaats van als een finance-project.

## Budgetten die afgaan voordat de factuur dat doet

Zodra spend geattribueerd is, kan alerting specifiek genoeg worden om nuttig te zijn. Drempels op je totale maandverbruik gaan te laat af en zeggen te weinig. Drempels per klant en per feature gaan af terwijl je er nog iets aan kunt doen.

De drie alerts die ik daadwerkelijk inregel:

1. **Maand-tot-nu per klant tegen verwachting.** Geen vast eurobedrag, maar een factor op de eigen trailing mediaan van die klant. Een afwijking van 3x op een rustig account is een beter signaal dan 20% stijging op je grootste.
2. **Kostenplafond per workflow, afgedwongen in code.** Gaat één agent-run over zijn budget, stop de loop en geef gedeeltelijke resultaten terug in plaats van hem tot de tokenlimiet te laten draaien. Dit is de guardrail die de lelijkste incidenten voorkomt, van het type dat ik beschreef in [AI-agent loops beheersen](/blog/ai-agent-loop-guardrails-production).
3. **Kosten per eenheid output, per feature.** Per opgeloste ticket, per verwerkt document, per gegenereerde concepttekst. Als een promptwijziging dit met 40% verhoogt, wil je dat weten op de dag van de deploy en niet in de factuur.

Ai feature cost monitoring werkt alleen met een dagelijkse cadans. Maandelijkse reconciliatie vindt de fout nadat je ervoor betaald hebt; een dagelijkse rollup met delta's per klant vindt een ontspoorde promptwijziging binnen een dag na het uitrollen. De oorzaken achter die delta's zijn meestal dezelfde vijf die ik opsomde in [de post over LLM-kostenpieken](/blog/llm-cost-spike-production), en de ledger vertelt je welke van de vijf je deze keer te pakken hebt.

## De klant die je anders moet prijzen, en de klant die je moet laten gaan

Attributie maakt van een vaag onderbuikgevoel een korte lijst, en die lijst is op een nuttige manier ongemakkelijk. Een vaste prijs per seat over een werklast die twee ordegroottes varieert betekent dat sommige accounts andere subsidiëren. Dat is prima tot de zware accounts gaan groeien.

Wat ik de ledger herhaaldelijk heb zien onderbouwen: een verbruikscomponent bovenop een vast tarief voor de bovenste paar procent van de accounts, een harde cap vastgelegd in het lagere pakket, en in één patroon een bewuste keuze om een dure vlaggenschipklant verliesgevend te houden op de AI-feature omdat de rest van het contract het betaalde. Dat laatste is alleen een beslissing als je het getal kent. Zonder ledger is het een ongeluk.

Er is ook een technische uitkomst. Data per klant laat meestal zien dat één of twee workflows het grootste deel van de spend genereren, en dat vertelt je precies waar caching, een kleiner model of een promptherziening het meeste opleveren. Gelijkmatig optimaliseren over een hele feature is vrijwel altijd verspilde moeite.

## Wat het je oplevert aan de onderhandelingstafel

Ga je een gesprek in over volumekorting bij een provider, of een prijsreview met je eigen bestuur, dan is het verschil tussen "we besteden ongeveer €9k per maand aan LLM-calls" en een ledger met spend per klant, per feature en per trigger, met een gereconcilieerd totaal en een trend, het verschil tussen een prijs krijgen en onderhandelen. Diezelfde tabel beantwoordt de investeerdersvraag over brutomarge per klant, die anders een week gokwerk wordt.

Dit bouwen valt binnen de standaard scope van een **Production Hardening**-traject van drie tot zes weken, naast het eval-, prompt-versioning- en latencywerk: de wrapper op de call site, de ledger en de reconciliatie, de budgetten per klant en de alerts die op delta's afgaan in plaats van op totalen. Staat je AI-feature live en kun je je drie duurste accounts niet noemen, dan is dat het gat om eerst te dichten. Op de [servicepagina](/services) staat de scope in detail, en via de [contactpagina](/contact) kijken we het snelst naar je huidige cijfers.
