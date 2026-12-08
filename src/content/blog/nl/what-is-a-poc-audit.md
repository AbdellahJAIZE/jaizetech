---
title: "Wat is een POC-audit? De week die je prototype test"
description: "Wat is een POC-audit? Een betaalde week waarin een engineer je AI-prototype test op productieomstandigheden en een geprioriteerd rapport oplevert."
published: "2026-12-08"
tags: ["POC-audit", "AI-prototype", "productiegereedheid", "AI readiness audit", "technische audit"]
ogImage: "/images/blog/what-is-a-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Een POC-audit is een betaalde opdracht van één week waarin een senior engineer je werkende AI-prototype onder omstandigheden zet die het nooit heeft gezien, meet wat er gebeurt, en je een geprioriteerde schriftelijke lijst teruggeeft van wat er in productie breekt, plus een 90-dagenplan om het te repareren. Dat is de hele definitie. Als je zoekt op wat is een POC-audit omdat een leverancier de term liet vallen of een collega voorstelde er een te boeken: dat is het antwoord.

De term is niet gestandaardiseerd, en precies daarom bestaat die zoekvraag. Sommige bureaus bedoelen met "POC-audit" een salesgesprek met een slide deck aan het eind. Anderen bedoelen een code review. Weer anderen gebruiken het als label voor een AI readiness audit, wat in de meeste marketingteksten neerkomt op een strategieworkshop over use cases in plaats van iets technisch. De nuttige vraag is dus niet wat de term betekent, maar wat die persoon een week lang daadwerkelijk gaat doen, en wat je aan het eind in handen hebt. Hieronder staat wat ik doe, duidelijk genoeg opgeschreven dat je het als checklist kunt leggen naast iemand anders zijn voorstel.

## Wat is een POC-audit in de praktijk: waar het naar kijkt en waar bewust niet

Het object van de audit is een prototype dat al werkt. Iemand in je team heeft een RAG-assistent gebouwd, een pipeline voor documentextractie, een agent die drie interne API's aanroept, of een vision-model op een testopstelling, en het demonstreert goed. De vraag op tafel is niet "is dit een goed idee", maar "wat gebeurt hiermee als echte gebruikers, echte datavolumes en echt geld binnenkomen".

De audit begint daarom bij het gedrag, niet bij de repository. Ik lees code, maar code lezen is misschien een vijfde van de week. De rest is het ding draaien op input die het nooit heeft gezien: de gescande PDF van 400 pagina's, het klantrecord waar data van twee tenants naast elkaar in de index staat, hetzelfde request twintig keer gelijktijdig, de vraag waarvan het antwoord helemaal niet in de corpus zit. Prototypes worden gebouwd tegen een happy path die de bouwer zelf heeft uitgekozen. Dat is geen kritiek op de bouwer. Dat is simpelweg wat een prototype is.

## POC-audit versus pen test, code review en de gratis leveranciersscan

Deze vier worden constant door elkaar gehaald, en het verschil doet ertoe: je kunt de verkeerde kopen en denken dat je gedekt bent.

![Wat is een POC-audit? De week die je prototype test](/images/blog/what-is-a-poc-audit/1.jpg)

Een penetratietest vraagt of een aanvaller binnenkomt of data naar buiten krijgt. Die is adversarieel, afgebakend op security, en wordt doorgaans uitgevoerd door specialisten met een heel andere gereedschapskist. Een POC-audit vindt prompt-injectiepaden en bugs in tenant-isolatie omdat die zich als gedrag manifesteren, maar het is geen pen test en moet nooit als zodanig verkocht worden. Heb je een pen test nodig vanwege een regulatorische eis, dan dekt een POC-audit die niet af.

Een code review vraagt of de code goed geschreven is. Nuttig, en iets wat ik gedurende de week ook doe, maar een schone codebase en een productierijpe AI-feature zijn niet hetzelfde object. Ik heb nette, goed geteste prototypes gezien die in week één omgevallen zouden zijn omdat niemand naar retrieval-kwaliteit op de echte corpus had gekeken. Ik heb ook lelijke code gezien die twee weken van live stond.

Een gratis leveranciersscan is een salesmechanisme. Dat is geen verwijt, het is de eerlijke beschrijving: de uitkomst is begrensd door wat die leverancier verkoopt. Ik schreef eerder over [waarom gratis en betaalde reviews andere bevindingen opleveren](/blog/poc-audit-vs-free-vendor-review), omdat dat gat structureel is en niet gaat over iemands integriteit. Een betaalde audit kan concluderen "doe nog niets" of "je stack is prima, het probleem zit in je data". Een gratis scan doet dat zelden.

## Wat er die week gemeten wordt

De metingen verschillen per stack, maar de categorieën komen terug. Retrieval-kwaliteit op echte queries, niet op zorgvuldig uitgezochte. Latency op het percentiel dat uitmaakt, dus p95 en p99, niet het gemiddelde dat je demo liet zien. Kosten per request, herleid naar een echte eenheid bedrijfswaarde, want [een gemiddelde kostprijs per request verbergt de klanten die duur zijn](/blog/llm-cost-attribution-per-customer). Faalgedrag: wat de feature doet als de provider je een 429 geeft, als het model onjuiste JSON teruggeeft, als het context window stil overloopt. Data-isolatie in multi-tenant opzet. Non-determinisme, en of je team überhaupt een manier heeft om een regressie na een promptwijziging op te merken.

Het patroon is dat de meeste hiervan in een dag of twee per stuk meetbaar zijn, en bijna geen enkele meetbaar is door code te lezen. Dat is het argument om dit als een gemeten week te doen in plaats van als een mening. [De dag-voor-dag opbouw van de week](/blog/poc-audit-week-day-by-day) heb ik apart uitgeschreven als je het schema wilt zien.

## Wat je opgeleverd krijgt

Drie dingen, en die mag je van iedereen verwachten die dit verkoopt.

- **Een schriftelijk rapport.** Bevindingen, elk met hoe het gereproduceerd is, wat het je kost als het niet gefixt wordt, en wat de fix inhoudt. Geprioriteerd, want een ongesorteerde lijst van dertig issues is geen plan. [Wat er in een echt rapport staat](/blog/ai-poc-audit-report-checklist) gaat uitgebreid in op die structuur.
- **Een 90-dagenplan.** Werk in de juiste volgorde, met de afhankelijkheden benoemd, zodat je engineering lead het in sprints kan hangen of bij een leverancier kan uitvragen voor een offerte.
- **Een readout-gesprek.** Een uur met degene die de beslissing moet nemen, waarin die tegen de prioritering in kan gaan. Dat tegengas maakt de prioritering meestal beter.

Noemt het voorstel dat voor je ligt geen schriftelijk artefact dat je houdt, dan is het een consult en geen audit.

## De kosten zitten vooral in jullie tijd, niet in de factuur

De vraag over POC-audit kosten heeft twee helften, en mensen vragen er maar naar één. De factuur is een vaste opdracht van één week, en die quote ik per project in plaats van een tarief te publiceren, omdat de complexiteit van toegang harder varieert dan het werk zelf.

De helft die niemand begroot, zit aan jullie kant: een paar uur van wie het prototype gebouwd heeft, leesrechten op de repo en de data, credentials voor een niet-productieomgeving, en iemand die "waarom is dit zo gebouwd" kan antwoorden zonder drie dagen vertraging. Reken op vijf tot acht uur uit de week van je engineer. Kun je dat niet vrijmaken, dan wordt de audit zwakker en kun je beter wachten tot het wel kan.

## Waar het ophoudt

Een POC-audit vertelt je niet of je AI-feature een goed business-idee is. De use case wordt als gegeven aangenomen. Het levert geen werkende code op, het repareert niets, en het geeft je geen vaste prijs voor de volledige build, want de hele reden van bestaan is dat de scope onbekend is tot de metingen terug zijn. Ik heb [de grenzen van de scope](/blog/poc-audit-scope-limits) uitgeschreven, omdat verkeerde verwachtingen hier de belangrijkste bron van teleurstelling zijn.

Het helpt je ook niet als er nog niets draait. Geen prototype, geen audit.

## Misschien heb je eerst iets kleiners nodig

Twee gevallen waarin ik je zou afraden dit te boeken. Ten eerste: als je de voor de hand liggende dingen nog niet zelf hebt geprobeerd. Vijftien checks die je in een middag draait staan in [de zelfaudit-checklist](/blog/ai-poc-self-audit-checklist), en als er drie van ontploffen, weet je genoeg om te handelen zonder iemand te betalen. Ten tweede: als de beslissing waar de audit voor dient meer dan een kwartaal weg ligt. Bevindingen verouderen terwijl het prototype verandert, dus [de week voordat je budget vastlegt](/blog/poc-audit-timing-before-you-commit) is het juiste moment.

Dat goede moment is smal: er werkt iets, iemand staat op het punt echt geld of een launchdatum eraan te hangen, en niemand kan met bewijs zeggen wat er op schaal gebeurt.

## Veelgestelde vragen

**Is een POC-audit hetzelfde als een AI readiness audit?**
Meestal niet. "AI readiness audit" betekent doorgaans een organisatorische beoordeling: datamaturiteit, governance, keuze van use cases, soms een gap-analyse op de EU AI Act. Een POC-audit is smaller en technisch, gericht op één artefact dat al draait.

**Hoe lang duurt het van begin tot eind?**
Een week werk, plus een paar dagen om toegang te regelen ervoor en het readout-gesprek erna. Van ondertekening tot rapport in handen: reken op twee weken.

**Is productiedata nodig?**
Data die representatief is voor productie, ja. Echte productie-credentials, nee. Een snapshot of een gepseudonimiseerd extract in een niet-productieomgeving is genoeg, en dat is standaard wat ik vraag.

**Wat als de bevinding is dat we opnieuw moeten bouwen?**
Dan is dat de bevinding, en die is in week één goedkoper om te horen dan in maand vijf. [Audit, hardening of toch een volledige build](/blog/ai-demo-diagnostic-audit-harden-rebuild) beschrijft hoe die afweging gemaakt wordt.

**Kan onze eigen senior engineer dit niet doen?**
Vaak wel, als die eerder AI naar productie heeft gebracht en je hem of haar een vrije week weg van feature-werk kunt geven. Die twee voorwaarden falen meestal tegelijk, en daar bestaat deze opdracht grotendeels om.

Past die beschrijving bij waar jij nu staat, dan is de POC Audit de sprint van één week die daarvoor gemaakt is: meten, een geprioriteerd bevindingenrapport, en een 90-dagenplan om live te gaan. De scope van alle drie de engagements staat op de [servicespagina](/services), en wil je weten of je prototype in de juiste fase zit, vertel me dan via de [contactpagina](/contact) wat je gebouwd hebt, dan zeg ik eerlijk wat ik ervan vind.
