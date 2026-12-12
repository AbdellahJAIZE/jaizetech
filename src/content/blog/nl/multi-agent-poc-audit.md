---
title: "Multi-agent pilot audit: waarom de demo het echte risico verbergt"
description: "Een multi-agent pilot audit test hops, kosten en handoffs die een geslaagde demo nooit raakt — en voorkomt dure verrassingen in productie."
published: "2026-12-12"
tags: ["multi-agent systemen", "AI audit", "LLM kosten", "agent orchestration", "productie-AI"]
ogImage: "/images/blog/multi-agent-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Een pipeline van drie agents: een researcher die je kennisbank en het web afzoekt, een writer die uit die notities een concept schrijft, en een reviewer die elke bewering terugcheckt tegen de opgehaalde bronnen en het concept terugstuurt zodra iets niet klopt. Twaalf testcases in de demo, twaalf bruikbare outputs, waarvan de founder er één ongewijzigd naar een klant heeft doorgestuurd. Dat is de demo-vorm die het vaakst bij me aanklopt met de vraag om een multi-agent pilot audit, en het is de vorm die het meeste verbergt.

Ik gebruik hier bewust een hypothetisch voorbeeld, omdat het faalpatroon structureel is en niet anekdotisch. Aan die demo is namelijk niets mis. De agents doen wat ze is opgedragen, het framework (CrewAI, LangGraph, AutoGen, kies je orchestrator) draadt ze correct aan elkaar, en de outputkwaliteit is oprecht goed. Het probleem is dat twaalf runs op zorgvuldig uitgekozen inputs vrijwel niets van het echte gedrag van het systeem aanraken.

Pilots met één LLM-call falen op manieren die het team meestal ziet aankomen: een slechte retrieval, een kapotte JSON-response, een kostenregel die ongeveer requests maal prijs is. Een multi-agent orchestration pilot faalt op de randen tussen de agents, en die randen zijn onzichtbaar op de enige plek waar iedereen kijkt: de eindoutput.

## Een researcher, een writer en een reviewer die allemaal slaagden

Even concreet genoeg om te kunnen auditen. De researcher heeft twee tools: vector search over een interne documentstore, en een web search API. Hij draait een iteratieve loop en besluit na elk resultaat of hij genoeg heeft om over te dragen. De writer krijgt de notities van de researcher plus een briefing en levert een concept. De reviewer krijgt het concept én de notities, checkt de beweringen en keurt goed of stuurt terug met commentaar. Maximaal twee revisierondes, daarna keurt hij alsnog goed zodat de pipeline niet kan blijven hangen.

In de tests deed de researcher gemiddeld vier tool calls per taak. De reviewer keurde meestal in één keer goed. De gemiddelde doorlooptijd was comfortabel, de gemiddelde kosten leken verwaarloosbaar, en het interne oordeel van het team was dat CrewAI production readiness een deployment-vraag was en geen engineering-vraag.

Vier dingen in die alinea zijn metingen van de demo, niet van het systeem. "Gemiddeld vier tool calls" is een eigenschap van twaalf inputs die juist zijn gekozen omdat iemand ze begreep. "Meestal in één keer goedgekeurd" is een eigenschap van een reviewer die nog nooit een concept heeft gezien dat op dunne research is gebouwd. En die gemiddelde kosten zijn het getal dat als eerste breekt, niet met een paar procent maar met een factor.

## Wat een multi-agent pilot audit test en een single-LLM audit nooit aanraakt

Bij een audit op een feature met één LLM-call gaat het grootste deel van de week naar retrievalkwaliteit, promptstabiliteit, evals en het kosten- en latencyprofiel onder concurrency. Dat blijft hier allemaal gelden. Maar een multi-agent pilot audit besteedt het grootste deel van zijn meetbudget aan de vier naden die alleen bestaan omdát er meer dan één agent is: het aantal hops per taak, het contract bij elke overdracht, of een foute bewering een overdracht kan overleven, en hoe variantie bij hop één de uitkomstverdeling bij hop drie verschuift.

![Multi-agent pilot audit: waarom de demo het echte risico verbergt](/images/blog/multi-agent-poc-audit/1.jpg)

Het praktische verschil zit in waar ik instrumenteer. Voor een single-call feature log ik de request en de response. Voor een multi-agent systeem log ik elke agent-turn, elke tool call, elke handoff-payload en de tokenaantallen aan beide zijden daarvan, gekoppeld aan één task-ID, zodat één regel in een dashboard uitklapt naar de volledige trace. Teams hebben vrijwel altijd de eindoutput gelogd en daartussen niets. Je kunt niet auditen wat je niet kunt replayen, en een multi-agent trace die alleen het laatste bericht bewaart is een postmortem waarbij het bewijsmateriaal is weggegooid.

## Kosten vermenigvuldigen per hop, en niemand heeft de hops geteld

Dit is de rekensom die mensen verrast. Neem de loop van de researcher. Elke iteratie stuurt het opgebouwde transcript opnieuw mee, dus als elke stap er ruwweg 2.000 tokens tool-output en redeneren bij legt, stuurt stap één 2.000 input-tokens, stap twee 4.000, stap drie 6.000, en zo verder. Vier stappen is 20.000 input-tokens, niet 8.000. Acht stappen is 72.000. De looplengte verdubbelde en de input-tokens gingen maal drieënhalf.

Stapel daar de hops op. De writer leest de notities van de researcher opnieuw. De reviewer leest de notities plus het concept. Eén revisieronde betekent dat de writer alles nóg een keer leest en de reviewer een langere versie daarvan. Eén taak met twee revisierondes kan dezelfde researchnotities vijf keer door een model duwen. LLM agent cost scaling wordt gedreven door dat herlezen, en daarom landen de kosten per taak in productie regelmatig een paar keer hoger dan het demo-cijfer, met identieke prompts en identieke modellen.

Wat ik in een auditweek meet:

- **De verdeling van hops, niet het gemiddelde.** De p50-taak en de p95-taak zijn verschillende producten. Als 5% van de taken tegen het revisieplafond aanloopt, kan die 5% 60% van je rekening zijn.
- **Tokens per overdracht**, gesplitst in input en output, per agent. Hier vind je de researcher die 11.000 tokens ruwe zoekresultaten in een notitie plakt waar de writer 400 tokens van gebruikt.
- **Kosten toegerekend per taak en per klant**, niet per request. Gemiddelden over requests zeggen in een agentic systeem bijna niets, om de redenen die ik uitwerkte in [waarom het gemiddelde je bedriegt](/blog/llm-cost-attribution-per-customer).
- **Het loopplafond en wat er gebeurt als je het raakt.** Een pipeline zonder harde cap is één ambigue input verwijderd van [het ticket met 340 calls](/blog/ai-agent-loop-guardrails-production).

De fix is zelden een goedkoper model. Het is meestal samenvatten bij de overdracht, de iteraties van de researcher aftoppen met een expliciete "onvoldoende bewijs"-uitgang, en simpele taken volledig om de pipeline heen routeren.

## Bij de overdracht verdwijnt stilletjes state

De meeste frameworks laten je doorgeven wat je wil tussen agents, en de meeste pilots geven proza door. De researcher schrijft notities, de writer leest notities. Dat werkt prachtig tot de writer iets nodig heeft wat de notities niet hebben bewaard.

Agent handoff failures in de demo's die ik bekijk komen bijna altijd neer op een van drie dingen. De bronvermelding valt weg, dus de writer heeft de bewering maar niet het document waar die uit komt, en de reviewer kan vervolgens niets verifiëren en begint het concept te toetsen aan zijn eigen voorkennis. Of de zekerheid valt weg, waardoor "ik vond één forumpost die dit suggereert" en "dit staat in het ondertekende contract" er voor de writer identiek uitzien. Of het schema is impliciet, en dan interpreteert de writer stilzwijgend een kopje als een bewering zodra het outputformaat van de researcher een beetje afdrijft.

De test is simpel en ongemakkelijk: pak een echte handoff-payload uit een run, geef die aan een collega die het bronmateriaal niet heeft gezien, en vraag hem het werk van de volgende agent te doen. Alles wat die collega moet gokken, gokt de volgende agent ook, met dit verschil: de agent vertelt je niet dat hij gokte. Ik geef liever een gestructureerd object door met beweringen, bronnen en een veld voor bewijskracht dan goedgeschreven proza, ook als dat proza prettiger leest.

## De hallucinatie van de ene agent wordt het aangenomen feit van de volgende

Dit is het faalpatroon dat multi-agent systemen categorisch anders maakt dan single-call features, en het is het eerste wat ik zou auditen als ik maar één dag had.

Eén LLM die een feit verzint, levert één foute output op, en de mens die het leest heeft een kans om het te onderscheppen. In een pipeline komt het verzonnen cijfer van de researcher als gegeven informatie het contextvenster van de writer binnen. Die writer wordt niet gevraagd zijn input te betwijfelen, hij wordt gevraagd er goed over te schrijven. Hij breidt de bewering uit, geeft hem een zelfverzekerde framing en voegt soms een plausibel detail toe dat helemaal niet in de notitie stond. Op het moment dat de reviewer het ziet, is de bewering twee keer gesteld door twee verschillende componenten, en dat is precies het signaal waardoor een model hem eerder aanneemt.

De reviewer hoort dit te onderscheppen, en in de demo doet hij dat ook, omdat de research in de demo goed was en hij vergeleek met notities die het concept daadwerkelijk ondersteunden. Zet hem op een concept dat op een dunne of verzonnen notitie is gebouwd, en je komt erachter of hij tegen bronnen verifieert of alleen checkt of het concept intern consistent is. Dat zijn heel verschillende gedragingen en op geslaagde cases zien ze er hetzelfde uit.

Dus doet de audit de omgekeerde test. Ik injecteer een bekend-onware bewering in de handoff-payload, met een bronverwijzing die hem niet ondersteunt, en draai de achterste helft van de pipeline. Daarna varieer ik: een fout getal met een echte bron, een echt getal toegeschreven aan de verkeerde bron, een bewering zonder bron. De pass rate op die vier varianten zegt meer over het productierisico dan de hele originele testsuite. Het vertelt je ook waar de containment moet zitten, en dat is meestal een harde check in code tegen de opgehaalde tekst, niet nóg een agent met nóg een prompt. Dezelfde redenering geldt voor alles waar de agents naartoe kunnen schrijven, en daarom behandel ik [tool-permissies als een artefact van je deploy](/blog/ai-agent-tool-permissions-blast-radius) en niet als een instructie.

## Drie agents, drie onafhankelijke worpen

Temperature nul maakt een LLM niet deterministisch, en in een pipeline blijft die variantie niet alleen bestaan, hij verandert waar de latere agents überhaupt aan werken. Ik schreef eerder over [wat temperature niet oplost](/blog/llm-non-determinism-production). In een multi-agent systeem is het gevolg scherper: de run-tot-run variatie van de researcher levert geen iets andere zin op, maar een andere set opgehaalde documenten, wat een wezenlijk ander concept oplevert, dat de reviewer dan tegen ander bewijs beoordeelt.

Praktisch betekent dit dat je eval-suite dezelfde input vaak moet draaien en niet één keer. Twintig runs van vijf inputs is een veel betere besteding van een middag dan één run van honderd. Waar je naar zoekt is de spreiding: hoe vaak raakt de pipeline het revisieplafond, hoe vaak stapt de researcher vroeg uit met dun bewijs, hoe vaak wijkt de eindoutput genoeg af dat een klant het merkt. Een pipeline die per hop 90% goede output haalt, is end-to-end geen 90% goed, en dat samengestelde effect is het hele punt.

Hier houdt frameworkkeuze ook op een voorkeur te zijn. Expliciete state graphs maken traces replaybaar en overdrachten inspecteerbaar op een manier die impliciete rolgebaseerde delegatie niet biedt, en dat is het grootste deel van de redenering achter de [migratiehandleiding van CrewAI naar LangGraph](/blog/crewai-to-langgraph-migration-playbook). Een audit hoort je te vertellen of je die migratie nodig hebt vóór het opschalen, of dat je kunt hardenen wat er staat.

## Week één levert instrumentatie op, geen architectuur

De eerlijke prioritering voor een 90-dagenplan begint smaller dan de meeste teams verwachten. Eerst tracing: één task-ID, elke agent-turn, elke tool call, elke handoff-payload met zijn tokenaantallen, bevraagbaar. Zonder dat is elke latere beslissing een gok. Daarna de verdeling van hops en kosten op echte inputs in plaats van gecureerde, want dat getal bepaalt of de economie überhaupt werkt, en soms maakt het het project dood. Dat is een goede uitkomst in week één en een dure in maand vijf.

Harde caps en de "onvoldoende bewijs"-uitgang volgen daarna, omdat ze een paar dagen werk zijn en het staartrisico wegnemen. Handoff-contracten komen daarachter. Architectuurwijzigingen, frameworkmigraties en fijngetrainde judges wachten, want ze zijn duur en de metingen herschrijven meestal wat je anders gebouwd zou hebben. Voor een breder beeld van wat een week oplevert en wat het bewust niet dekt, is [de uitleg over de POC-audit](/blog/what-is-a-poc-audit) de betere eerste leesbeurt.

Heb je een multi-agent demo die elke case doorstaat die je hebt bedacht, dan is een POC Audit de sprint van één week waarin de overdrachten, de kosten per taak bij echte hop-aantallen en de vraag of een foute bewering de pipeline overleeft onder druk worden gezet, met als resultaat een 90-dagenplan waarop je kunt begroten. De scope staat op de [servicespagina](/services), en wil je je pipeline doorlopen voordat je zes tot twaalf weken bouwbudget vastlegt, [neem dan contact op](/contact).
