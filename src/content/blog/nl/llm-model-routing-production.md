---
title: "LLM model routing productie: wie verliest het zicht?"
description: "LLM model routing productie bespaart geld maar verbergt welk model antwoordde. Log de beslissing, niet enkel de response, om klachten te verklaren."
published: "2026-12-13"
tags: ["llm routing", "model routing", "productie monitoring", "ai kostenbeheersing", "llm evaluatie"]
ogImage: "/images/blog/llm-model-routing-production/cover.jpg"
primaryService: "hardening"
---
Als de volgende kwaliteitsklacht binnenkomt, kun je dan zeggen welk model die gebruiker heeft geantwoord? Niet welk model je config voorkeur geeft voor die route, maar welk model de response daadwerkelijk heeft geproduceerd waar iemand ontevreden over is, en welk signaal de router die keuze liet maken.

In vrijwel elke LLM model routing productie-opzet die ik heb bekeken wordt de response opgeslagen, worden de tokenaantallen opgeslagen, en wordt de beslissing zelf weggegooid. Het antwoord is dus nee. De router werkt, de rekening daalde met een derde, en een paar weken later loopt de supportwachtrij vol met "het was eerst beter." Niemand kan bewijzen of het goedkope model is gedegradeerd of dat de router een moeilijke request in de goedkope baan heeft gedumpt.

Dat ontbrekende veld is het hele probleem. Een router is een classifier die iemand op een middag heeft geschreven, hij staat voor de meest kwaliteitsgevoelige dependency in de stack, en hij krijgt niets van de aandacht die het model erachter wel krijgt.

## De router kocht kostenbeheersing en betaalde met je zicht

Vóór routing had een kwaliteitsklacht één verdachte. Het model antwoordde slecht, je trok de trace erbij, je las de prompt en de opgehaalde context, en je discussieerde over prompt of retrieval. Vervelend, maar behapbaar.

Na routing heeft diezelfde klacht twee onafhankelijke verdachten en geen manier om ze te scheiden. Of het model dat antwoordde is echt niet goed genoeg voor die klasse requests, of de request is verkeerd geclassificeerd en had dat model nooit mogen bereiken. Die twee hebben tegengestelde fixes. De eerste betekent dat je de ondergrens van je goedkope tier omhoog moet halen of hem helemaal moet laten vallen. De tweede betekent dat je tier-toewijzing fout zit en dat de modellen prima zijn. Gok verkeerd en je bent drie weken prompts aan het tunen voor een model dat dat verkeer nooit had moeten zien.

Teams komen hier aan nadat ze de geldvraag al hebben opgelost. Ze weten wat de feature kost, vaak tot op accountniveau, omdat een piek dat heeft afgedwongen. Zit je nog in de fase waarin je je afvraagt waar het geld heen ging, dan zijn [de vijf oorzaken achter een LLM-kostenpiek](/blog/llm-cost-spike-production) en [kostenattributie per klant](/blog/llm-cost-attribution-per-customer) de eerdere problemen. Dit probleem komt pas opzetten nadat de besparing is geland: de rekening is eindelijk onder controle en kwaliteit is stilletjes onfalsifieerbaar geworden.

## Wat je LLM model routing productie-code beslist, en op welk signaal

Kleed de router uit en hij doet één ding: hij wijst een request toe aan een tier voordat iemand weet hoe moeilijk die request is. Het antwoord zou je de moeilijkheid vertellen. Het antwoord is precies waar je niet voor wilt betalen. Dus draait de router op een proxy.

![LLM model routing productie: wie verliest het zicht?](/images/blog/llm-model-routing-production/1.jpg)

In de praktijk is die proxy één van vijf dingen, soms een gewogen mix. Inputlengte in tokens, vanuit de gedachte dat lang gelijkstaat aan complex. Keyword- of patroonmatching tegen een lijst die iemand in de eerste week heeft samengesteld. Embedding-gelijkenis met een set bekende moeilijke voorbeelden. Een klein classifier-model dat de vraag krijgt "heeft dit het grote model nodig, ja of nee." Of helemaal geen inhoudelijk signaal: routeren op endpoint, abonnementsniveau, of een flag die de aanroepende code zet, wat eerlijk is en vaak beter werkt dan de slimme opties.

Er is een zesde beslispad dat niemand routing noemt en dat het wel is. De model router fallback. Als de frontier-provider een 429 teruggeeft of een timeout gooit, bepaalt iets wat er daarna gebeurt, en in veel codebases degradeert dat iets stilletjes naar het goedkope model en levert het een response alsof er niets aan de hand is. Dat is een routingbeslissing genomen onder druk, zonder enig signaal, en hij vuurt precies tijdens de verkeerspieken die je gebruikers onthouden. Ik heb een tiered model deployment gezien waarin het echte aandeel moeilijk verkeer in de goedkope tier bijna volledig uit fallback-events tijdens twee provider-incidenten kwam, en helemaal niet uit de classifier.

## Waar de classificatie stil faalt

Korte queries zijn het eerste dat je nakijkt, want lengte als moeilijkheidsproxy staat vaker op zijn kop dan teams verwachten. "Is artikel 4.2 afdwingbaar onder Nederlands recht?" is negen woorden en heeft je beste model nodig. Een geplakte e-mail van 600 woorden die eindigt in "vat dit samen" is lang, triviaal, en krijgt de dure tier omdat de heuristiek tokens heeft geteld.

Randdomeinen zijn het tweede. Je keywordlijst en je set moeilijke voorbeelden zijn gebouwd op het verkeer dat je bij launch had. Elk nieuw klantsegment, elke nieuwe productlijn, elk onderwerp dat van 0,1% naar 4% van het volume groeit, komt binnen als vocabulaire dat de router nooit heeft gescoord. Dat faalt niet luid. Die requests worden simpelweg toegewezen aan de tier waar de default-branch naar wijst, en dat is de goedkope, want daar is een default-branch voor.

Ten derde: formulering die niet past bij de vorm waarop is afgestemd. Gebruikers die in een tweede taal schrijven, gebruikers die fragmenten plakken, gebruikers die drie vragen in één bericht stellen. Samengestelde requests zijn een specifieke zwakte: de router scoort het hele bericht, het model doet het makkelijke deel goed en het moeilijke deel slecht, en de klacht die daaruit volgt leest als een algemeen kwaliteitsprobleem in plaats van een tier-probleem.

Ten vierde, en het vaakst over het hoofd gezien: conversatiebeurten. De router scoort meestal het laatste gebruikersbericht. Bij beurt zeven is "en voor de Belgische entiteit?" vijf woorden triviaal ogende tekst waarvoor alles uit de voorgaande zes beurten nodig is plus een jurisdictieverschil. Scoor het bericht en je routeert goedkoop. Scoor het hele gesprek en al je lange sessies routeren duur. Geen van beide defaults is goed, en vrijwel niemand heeft gekeken welke van de twee hun code doet.

## De eval die telt gaat over tier-correctheid, niet over antwoordkwaliteit

Standaard eval vraagt of de output goed was. Voor een router heb je een andere vraag nodig: was dit de goedkoopste tier die een acceptabel antwoord had geproduceerd? Dat is een label over de request, niet over één response, en het kost echt werk om het te maken.

De methode die ik gebruik is weinig spannend. Neem 200 tot 400 echte requests, gesampled om de categorieën hierboven te oververtegenwoordigen (kort, nieuw domein, multi-turn, samengesteld). Draai ze allemaal door elke tier die je draait. Beoordeel elke output tegen je werkelijke acceptatiecriteria, de eerste ronde in elk geval met mensen, want dit is het label waar alles stroomafwaarts van afhangt. Nu draagt elke request een minimaal haalbare tier. Die set is je routing eval productie-asset, en hij is meer waard dan welk dashboard je ook kunt kopen.

Daarmee krijg je twee foutpercentages in plaats van één kwaliteitsgetal:

- **Onder-routing**: verstuurd naar een tier onder de minimaal haalbare. Dit is je kwaliteitsklachtpercentage, uitgedrukt als een getal waar je op kunt regresseren.
- **Over-routing**: verstuurd naar een tier boven het minimum. Pure verspilling, en het getal dat je vertelt of de besparing in je business case echt was.

Die twee fouten zijn niet symmetrisch, en dat is precies waarom je ze apart meet. Een over-route kost je het prijsverschil op één request. Een onder-route kost je het vertrouwen van een gebruiker, en mogelijk een supportticket dat meer kost dan een maand frontier-calls voor dat account. De drempel hoort dus bewust scheef te staan richting escalatie, en je moet die scheefheid kunnen uitspreken: "we accepteren ruwweg 12% over-routing om onder-routing rond 1% te houden." Die zin is de volledige LLM cost vs quality tradeoff, opgeschreven als beleid in plaats van als toeval. Zonder de gelabelde set maak je die afweging niet, je erft wat een drempelconstante toevallig impliceert. Dezelfde kloof die ik beschreef in [waarom groene evals klachten blijven missen](/blog/llm-eval-pass-rate-user-complaints-gap) geldt hier met een draai: je modelevals kunnen volledig groen zijn terwijl de routinglaag ervoor er 8% van de tijd naast zit.

## Log de beslissing, niet alleen de response

Zonder beslissingsrecord kun je hier niets van debuggen. Eén regel per request, gejoind aan de response via request id:

json
{
  "request_id": "req_8f21c0",
  "router_version": "policy-2026-11-04",
  "chosen_tier": "cheap",
  "model": "small-v3",
  "signal": { "input_tokens": 46, "classifier_score": 0.31, "turn_index": 7 },
  "threshold": 0.45,
  "margin": -0.14,
  "escalation_rule_hit": null,
  "fallback": { "fired": false, "cause": null },
  "decision_latency_ms": 38
}

Het veld dat teams vergeten is `margin`, de afstand tot de drempel. Beslissingen die zich rond de grens ophopen zijn de plek waar misclassificatie woont, en als er een klacht binnenkomt wil je meteen weten of deze request met hoge zekerheid goedkoop is gerouteerd of met 0,02 langs de streep is geschraapt. Klachten sorteren op margin vindt een verkeerde drempel binnen een uur.

Voeg daarna twee dingen aan monitoring toe die helemaal geen kwaliteitsmetrics zijn. Tier-mix over tijd, want een geleidelijke verschuiving van 70/30 naar 85/15 is óf een verandering in verkeer óf een verandering in de router, en je moet weten welke. En fallback-rate apart van die mix, zodat een provider-incident niet wordt uitgemiddeld in je routingstatistiek. Dit hoort naast de rest van je [LLM-observability in productie](/blog/llm-observability-production-monitoring), niet in een los kostendashboard, want als dit beweegt is het eerst een kwaliteitssignaal en pas daarna een factuursignaal.

## Het override-pad, en wie eraan mag trekken

Drempels mogen nooit de enige weg naar het dure model zijn. Een korte lijst deterministische escalaties doet meer voor je klachtpercentage dan weken classifier-tuning.

Escaleer onvoorwaardelijk bij: requests van accounts met een contractuele kwaliteitsafspraak, onderwerpen met regulatoire blootstelling (medisch, juridisch, financieel advies), alles waarbij de retrieval-stap resultaten met lage gelijkenis teruggaf, en alles wat een menselijke agent expliciet heeft gevlagd. Dit is beleid, geen voorspelling, en het moet leesbaar zijn voor iemand die geen engineer is.

De andere override die het bouwen waard is, is retrospectief. Draai de goedkope tier, scoor de output met een goedkope grader tegen taakspecifieke criteria, en escaleer naar het frontier-model als hij zakt. Dat kost je één verspilde goedkope call plus een gradingcall op de mislukkingen, wat op de meeste workloads een fractie is van alles duur routeren. Het maakt onder-routing bovendien zelfherstellend voor de gevallen die je classifier nooit gaat vangen. De latencykosten zijn het vermelden waard: een retrospectieve escalatie verdubbelt ruwweg de time to first token op die requests, dus het past beter bij batch- en async-paden dan bij streaming chat.

## Rol een routingbeleid uit als canary, niet als config-flip

Een drempelwijziging is een gedragsverandering voor elke gebruiker, direct toegepast, zonder geleidelijke uitrol en meestal zonder review. Teams die nooit een nieuw model zouden deployen zonder canary tillen op een donderdag een routingdrempel van 0,45 naar 0,55 in een config-PR.

Draai nieuw beleid eerst in shadow. Bereken de nieuwe beslissing, log hem, handel naar de oude. Na een paar dagen kun je tier-mix vergelijken, zien welke requestcategorieën zijn verschoven, en het kostenverschil schatten tegen echt verkeer in plaats van tegen een spreadsheet. Daarna canary op 5% van het verkeer, met onder-routing en klachtpercentage per cohort in de gaten, dezelfde discipline die ik bepleit bij [een LLM-modelmigratie](/blog/llm-model-migration-canary-test), want een routingwijziging en een modelwijziging zijn dezelfde risicoklasse in andere kleren. Houd de vorige beleidsversie live en terugdraaibaar, en houd `router_version` in de logs zodat een rollback een beslissing is die je kunt meten in plaats van een onderbuikgevoel.

Ben je de split nu aan het ontwerpen in plaats van aan het repareren, dan verdient de tier-grens hetzelfde gewicht als de andere [architectuurbeslissingen die je als eerste neemt](/blog/ai-feature-architecture-decisions), en de echte unit economics staan in [wat een productie-LLM-feature in 2026 kost](/blog/cost-of-production-llm-2026).

Een al uitgerolde router in deze staat krijgen is een paar weken werk: de gelabelde tier-correctheidsset bouwen, de beslissingsvelden en de twee monitoringmetrics toevoegen, de escalatieregels schrijven, en een shadow-dan-canary-proces om beleidswijzigingen heen zetten. Dat is een Production Hardening-traject, drie tot zes weken, en routing is een van de plekken waar het zich het snelst terugbetaalt. De scope staat op de [dienstenpagina](/services), en als je klachtpercentage omhoog ging nadat de router erin kwam, [vertel me wat je ziet](/contact) en ik vertel je welke van de twee verdachten het waarschijnlijk is.
