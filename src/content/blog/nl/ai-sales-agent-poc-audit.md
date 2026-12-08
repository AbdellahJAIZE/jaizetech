---
title: "AI-salesagent audit: waarom effecten telt, niet transcripten"
description: "Een AI-salesagent audit test niet wat de agent zegt, maar wat hij doet in CRM, mailbox en agenda. Lees waarom dat verschil pilots redt."
published: "2026-12-08"
tags: ["AI-salesagent audit", "AI agents", "CRM automatisering", "POC audit", "tool calling"]
ogImage: "/images/blog/ai-sales-agent-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Wat zoekt een technische audit eigenlijk in een agent die naar je CRM schrijft, vergeleken met een agent die vragen over je documentatie beantwoordt? Het eerlijke antwoord: vrijwel geen enkele check loopt door. Een Q&A-assistent wordt beoordeeld op wat hij zegt. Een AI-salesagent wordt beoordeeld op wat hij heeft gedaan, en de sporen daarvan staan in Salesforce, in een mailbox, in een agenda en in de inbox van een prospect, waar niemand ze nog kan terughalen.

Dat verschil is waarom een **AI-salesagent audit** het grootste deel van de week besteedt aan effecten in plaats van aan transcripten. Het transcript is het makkelijkste om te lezen en levert het minst op, want een nette conversatie ligt bovenop een schrijfpad dat stilletjes niets gedaan kan hebben, het dubbel gedaan kan hebben, of het op het verkeerde record gedaan kan hebben.

Wat volgt is een samengestelde pilot. Hypothetisch, opgebouwd uit de vormen van actienemende agents die ik blijf tegenkomen op het moment dat een founder van een handvol warme leads naar de hele inbound-queue wil. Elke fout die ik beschrijf heb ik in echte systemen gevonden, maar het bedrijf en de cijfers hier zijn verzonnen zodat het schrijfpad te volgen blijft.

## De pilot die tien leads per dag kwalificeerde, tot er twee in dezelfde minuut antwoordden

Stel: een B2B-SaaS-bedrijf van dertig man bouwt een agent voor inbound. Er komt een formulier binnen, de agent verrijkt de lead, stelt per e-mail drie kwalificatievragen, en als de antwoorden een drempel halen boekt hij een gesprek van dertig minuten in de agenda van een AE en schrijft de kwalificatiesamenvatting in HubSpot. Zes weken pilot, ongeveer tien leads per dag, allemaal via één AE die alles nakeek uit nieuwsgierigheid en niet uit beleid. Het werkte. Het Slack-bericht van de founder kwam erop neer dat ze de agent op alle inbound wilden zetten en eerst een tweede paar ogen wilden.

Tien leads per dag bij één AE is geen loadtest. Het is een sequentiële werklast met een mens als co-piloot ernaast. Zodra inbound ongefilterd doorgaat, veranderen er drie dingen tegelijk: gelijktijdigheid, spreiding in leadkwaliteit, en de afwezigheid van die AE die stil dingen opving. De eerste echte breuk in zo'n pilot is zelden een hallucinatie. Het zijn twee prospects die binnen dezelfde minuut op hun kwalificatiemail reageren, iets wat de pilot nog nooit had meegemaakt.

Hieronder de bevindingen, in de volgorde waarin ze gewicht hadden.

## Wat een AI-salesagent audit test: effecten, niet antwoorden

De kern van de methode is dat je stopt met de conversatie lezen en begint met de side effects lezen. Voor elke tool die de agent mag aanroepen wil ik vier dingen weten: of de call daadwerkelijk state heeft veranderd, of twee keer aanroepen de state twee keer verandert, of de verandering terug te draaien is, en wie hem mag autoriseren. Dat raster, toegepast op zes of zeven tools, levert in één dag meer bruikbare bevindingen dan een week promptreview.

![AI-salesagent audit: waarom effecten telt, niet transcripten](/images/blog/ai-sales-agent-poc-audit/1.jpg)

Het tooloppervlak van deze pilot was `enrich_company`, `search_contacts`, `create_contact`, `update_deal_stage`, `send_email`, `create_calendar_event` en `log_activity`. Drie daarvan zijn reads en vooral saai. Vier zijn vanuit het perspectief van de prospect onomkeerbaar, en twee hadden geen enkel idempotentieverhaal. Die scheidslijn is de bevinding. De rest van het rapport hangt er als detail aan.

Het tweede methodeverschil is replay. Een Q&A-audit evalueer je met een goldenset vragen. Een actie-audit heeft een toollaag nodig die op een sandbox-tenant staat, zodat je dezelfde lead tien keer gelijktijdig door de agent kunt duwen zonder dat iemands echte pipeline de schade absorbeert. Heeft een pilot geen sandbox-CRM, dan is dat bouwen vaak de eerste halve dag van de week, en dat is hij waard. Je kunt het schrijfpad van een agent niet op productierecords testen en dat een test noemen.

## De tool call die succes meldde en het record dat nooit bestond

De eerste bevinding was degene die het team het moeilijkst te geloven vond. In ongeveer één op de veertig calls gaf `create_contact` een 200 terug met een body die de agent als succes las, terwijl het record nooit verscheen. De oorzaak was alledaags: HubSpot weigerde de payload op een verplichte custom property, de integratielaag ving de error, logde hem op debugniveau en gaf een generiek `ok: true`-object terug aan het model, omdat de oorspronkelijke auteur wilde dat de agent de conversatie doorzette in plaats van zich te verontschuldigen tegenover de prospect.

De agent ging dus verder. Hij schreef een kwalificatiesamenvatting tegen een contact-ID dat niet resolveerde, boekte het gesprek en vertelde de prospect dat alles geregeld was. De AE kreeg een agenda-uitnodiging zonder CRM-context erachter en nam aan dat iemand een sync was vergeten. In zes weken gebeurde dat vier of vijf keer, en het werd weggezet als een eigenaardigheid van HubSpot.

Deze klasse defecten is precies waarom ik tool calling fouten behandel als een architectuurvraag en niet als een promptvraag. Ik heb eerder geschreven over [de drie tool calling fouten die niemand dashboardt](/blog/llm-tool-calling-failures-production), en de stille-succesvariant is de duurste, omdat hij door zijn constructie onzichtbaar is. De fix is niet slim: elke write-tool geeft de identifier van de aangemaakte of gewijzigde resource terug, de wrapper leest die opnieuw, en een mismatch komt als harde fout bij de agent terecht, waar hij niet omheen mag praten.

## Eén lead, twee sessies, twee uitnodigingen en een prospect die het opmerkte

De gelijktijdigheidsbevinding was de CRM write race condition. De agent hield conversatiestate op thread-ID. Een prospect die vanaf zijn telefoon antwoordde en de thread daarna doorstuurde naar een collega, produceerde twee threads over één bedrijf, en het systeem draaide vrolijk twee sessies. Beide kwalificeerden. Beide schreven een deal. Beide boekten een slot. De prospect kreeg twee uitnodigingen met elf seconden ertussen en vroeg, redelijk genoeg, of er iemand aan het stuur zat.

Onder toezicht van de AE kwam dit nooit boven water, want bij tien leads per dag overlapte geen enkele sessie. Replay het met twaalf gelijktijdige sessies tegen vier geseede leads en het reproduceert op de eerste run. Het structurele probleem is dat de lead, niet de thread, de entiteit is die een lock nodig heeft, en niets in het systeem had ooit eigendom over een lead geclaimd. Dezelfde les duikt op in agenda-schrijvende pilots, waar ik [de race conditions die een werkende boekingsdemo verbergt](/blog/ai-booking-pilot-poc-audit) heb gecatalogiseerd. Het patroon is identiek, ook al verschilt het business object.

Een werkbare vorm is om de lead tot eenheid van exclusie te maken en elke extern zichtbare actie een deterministische key te geven:

python
with advisory_lock(f"lead:{lead_id}"):
    if active_session_exists(lead_id):
        return defer(reason="lead already in conversation")
    send_email(to=lead.email,
               idempotency_key=f"{lead_id}:qualify:v3")

Eén actieve sessie per lead, en één verzending per combinatie van lead en stap. Deterministische keys zijn wat retries veilig maakt. Zonder die keys staan "retry bij falen" en "spam de prospect niet" lijnrecht tegenover elkaar, en wint de retry.

## Waar goedkeuring moet zitten, en waar die stilletjes ontbrak

Het team dacht dat ze een mens in de loop hadden. Wat ze hadden was een AE die dingen las. Geen gate in de code, geen queue, geen toestand waarin een actie wacht. Zodra inbound openging, zou die AE stoppen met lezen, en zou de overtuiging nog weken blijven bestaan nadat het gedrag dat ze beschreef was verdwenen.

Mijn regel: een actie heeft een approval gate nodig als hij extern zichtbaar is en niet goedkoop omkeerbaar. Een e-mail naar een genoemde prospect valt daaronder. Een dealfase verzetten niet, want dat is een intern veld met een audit log en een revert in één klik. Boeken in de agenda van een AE zit ertussenin, en in deze pilot zou ik dat achter de bevestiging van die AE zelf hangen in plaats van achter een generieke reviewer, want het is zijn tijd die wordt uitgegeven.

De praktische uitvoering is een tabel met pending actions, een korte expiry en een zichtbare queue. Niet een promptinstructie die het model vertelt eerst te vragen. Modellen volgen zo'n instructie meestal op, en meestal is geen goedkeuringscontrole. Dezelfde redenering geldt voor de looplimieten die ik beschrijf in [het stuk over op hol geslagen agents](/blog/ai-agent-loop-guardrails-production): de handhaving moet buiten het model leven om iets te betekenen.

## Retry-logica die van één foute actie drie zichtbare maakt

De laatste bevinding was een retry in twee lagen. De HTTP-client deed idempotente retries op 5xx, dat is prima. Daarboven deed het agentframework de hele stap opnieuw als een tool een exception gooide, wat betekende dat een timeout op `send_email` nadat de provider het bericht al had geaccepteerd, een tweede en soms een derde verzending opleverde. Drie bijna identieke e-mails naar dezelfde prospect, minuten na elkaar, allemaal gefactureerd en allemaal zichtbaar.

Geneste retries glippen makkelijk door een review, omdat elke laag op zichzelf te verdedigen is. Onder fault injection komen ze meteen boven: laat de toolgrens falen met een timeout nadat de downstream-call is geslaagd, en tel de effecten. In deze pilot leverde één geïnjecteerde timeout drie verzendingen op. Dat is het getal waarmee een fix prioriteit krijgt, en precies het soort ding dat werk aan AI agent production readiness moet meten in plaats van beredeneren.

## Hoe week één eruitziet als de agent al echte leads heeft aangeraakt

Heeft een pilot al echte acties uitgevoerd, dan is het eerste werk forensisch in plaats van architectonisch. Ik reconcilieer wat de agent denkt gedaan te hebben tegen wat de systemen laten zien, want dat gat vertelt je hoeveel van de pipelinedata te vertrouwen is en of een prospect iets heeft ontvangen dat niemand bedoeld had. Voor deze samengestelde pilot betekende dat: elke sessie, elke tool call en elk CRM-object uit de pilotperiode ophalen en diffen. Daarna krijgt het schrijfpad het raster van vier vragen, dan gelijktijdigheid en fault injection, en dan wordt de punchlist geordend op de vraag of een fout omkeerbaar is, niet op hoe moeilijk hij te fixen is. [De algemene vorm van die week](/blog/what-is-a-poc-audit) is voor elke pilot hetzelfde; de actienemende variant zit er alleen langer in de sandbox-tenant.

Heb je een agent die naar een CRM schrijft, vanaf je domein verstuurt of in iemands agenda boekt, dan replayt een POC Audit van één week zijn echte tool calls onder gelijktijdigheid en retry-fouten, en levert een 90-dagenplan op dat benoemt welke actie een gate nodig heeft voordat de volgende lead eraan komt. Op de [servicespagina](/services) staat wat die week dekt, en via de [contactpagina](/contact) breng je me de pilot.
