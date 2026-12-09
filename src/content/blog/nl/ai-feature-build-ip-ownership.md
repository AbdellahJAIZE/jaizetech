---
title: "Eigenaarschap AI-feature model: wie bezit het bij oplevering?"
description: "Eigenaarschap AI-feature model splitst in vijf assets: code, fine-tune, prompts, eval set en vector store. De clausule die ze alle vijf overdraagt."
published: "2026-12-09"
tags: ["AI-contracten", "volledige build", "IP en eigendom", "productie-AI"]
ogImage: "/images/blog/ai-feature-build-ip-ownership/cover.jpg"
primaryService: "ai-features"
---
---
title: "Eigenaarschap AI-feature model: wie bezit het bij oplevering?"
description: "Eigenaarschap AI-feature model splitst in vijf assets: code, fine-tune, prompts, eval set en vector store. De SOW-clausule die ze alle vijf overdraagt."
published: 2026-12-09
tags: ["AI-contracten", "volledige build", "IP en eigendom", "productie-AI"]
ogImage: "/images/blog/ai-feature-build-ip-ownership/cover.jpg"
primaryService: "ai-features"
slug: "ai-feature-build-ip-ownership"
---

Een koper tekent een build van twaalf weken voor een AI-feature. Het ding gaat live, draait een jaar prima, en dan neemt het bedrijf een eigen ML engineer aan en vraagt de leverancier om alles over te dragen. Terug komt een Git-repository en een README. Over het eigenaarschap AI-feature model, de prompts en de eval set staat niets in het contract, dus viel dat toe aan wie het op dat moment toevallig vasthield: de fine-tune staat in het OpenAI-account van de leverancier, de prompts zitten in hun prompt-tool op hun seat, en de eval set was een spreadsheet die een van hun engineers bijhield. Niets daarvan was contractbreuk. Het contract ging over code, en alleen over code.

Ik word in dit soort situaties gebeld als de engineer die het overneemt, en de eerste week gaat bijna nooit over architectuur. Die gaat over het reconstrueren van assets die ergens anders al bestaan. De code is meestal het makkelijke deel. Wat het nieuwe team een maand kost, is dat niemand kan zeggen welke promptversie live stond toen de accuracy-cijfers in het acceptatierapport werden gemeten.

Hieronder staat de checklist die ik nu met founders en CTO's doorloop vóór ze een build-SOW tekenen, asset voor asset: wat de build oplevert, wie het bezit als het contract er niets over zegt, en de precieze zin die het gat dicht. Doorlopen met een leverancier kost ongeveer twintig minuten, en een leverancier die daar ongemakkelijk van wordt vertelt je iets nuttigs.

## Eigenaarschap AI-feature model splitst in vijf assets, niet één

Een volledige build levert niet "de software" op. Het levert minstens vijf scheidbare dingen op, en die wonen op verschillende plekken onder verschillende regels:

1. **Applicatiecode**: de API, de UI, de retrieval- en orchestratielogica, de infrastructure as code.
2. **Het fine-tuned model**, als dat er is: trainingsdata, trainingsconfiguratie, en of weights of een artefact aan de providerkant.
3. **Prompts en system instructions**: inclusief de versiehistorie en de redenering achter elke wijziging.
4. **De eval set**: gelabelde voorbeelden, scoring rubrics, judge prompts, en de scores zelf.
5. **De vector store**: chunkingstrategie, embeddingmodel en -versie, de index, en de ingestiepipeline die hem actueel houdt.

Standaard work-for-hire-taal draagt de eerste netjes over en de andere vier gedeeltelijk of helemaal niet. Relevant als je in Nederland contracteert: onder de Auteurswet ligt het auteursrecht op software in opdracht bij de maker die het schreef, en een echte overdracht vereist een akte. Een clausule die zegt dat de klant "een eeuwigdurende, wereldwijde licentie op de deliverables" krijgt, is geen overdracht. Het leest voor een niet-jurist als eigendom en werkt als toestemming om iets te gebruiken dat iemand anders nog bezit. Ik ben engineer en geen advocaat, maar ik heb genoeg van deze SOW's gelezen om te weten naar welke zin het template van de leverancier grijpt.

## Bij de fine-tune gaat het minder om auteursrecht dan om wiens account hem vasthoudt

Dit is het deel dat kopers het vaakst verkeerd inschatten. Draait je fine-tune op een closed provider, dan zijn er geen weights om te bezitten. Een fine-tuned model bij OpenAI is een artefact binnen één organisatie-account; je kunt het niet downloaden, niet exporteren, en niet verplaatsen naar het account van een andere leverancier. Een prachtig geformuleerde clausule over fine-tuned model ownership die jou "alle intellectuele eigendomsrechten op het getrainde model" toekent, kan dus volledig worden nagekomen en je alsnog achterlaten met niets dat je kunt draaien.

![Eigenaarschap AI-feature model: wie bezit het bij oplevering?](/images/blog/ai-feature-build-ip-ownership/1.jpg)

Daardoor zijn de praktische knoppen andere dan de juridische. Eis dat de fine-tuning job in **jouw** provider-organisatie loopt, afgerekend op jouw betaalmethode, met de leverancier toegevoegd als member. Dan is het modelobject van jou door positie, niet door argumentatie. Eis daarnaast oplevering van de trainings- en validatiedata in een gedocumenteerd formaat, plus de exacte hyperparameters, de base model snapshot, en het script dat de job aanmaakte. Dat is de reproductiekit. Met die kit bouwt een nieuwe engineer in een dag een gelijkwaardig model. Zonder die kit zit iemand te gokken naar epochs en learning rates tegen een model dat hij niet kan inspecteren.

Is het basismodel open weight (een Llama-, Mistral- of Qwen-variant), dan is de fine-tune meestal een LoRA-adapter van een paar honderd megabyte, en kun je het bestand echt zelf vasthouden. Vraag waar die adapter wordt opgeslagen en zet hem vanaf de eerste trainingsrun in je eigen object storage, niet pas bij oplevering. De meeste builds zouden überhaupt niet moeten fine-tunen, een apart gesprek dat ik heb uitgewerkt in [de 20-minuten beslissing tussen RAG en fine-tuning](/blog/rag-vs-fine-tuning-decision-flowchart), maar als jouw build het wel doet, zijn deze twee knoppen het hele spel.

## In de prompts zit de tuning, en bijna niemand plant hun oplevering

De prompts zijn de plek waar maanden iteratie zich daadwerkelijk opstapelen. Niet de huidige tekst, die iedereen uit een log kan kopiëren, maar de historie: de edit die de refusal-loop oploste, het few-shot voorbeeld dat na een klantklacht werd toegevoegd, de constraint die willekeurig lijkt en bestaat omdat het model bleef verzinnen dat een veld anders heette.

Drie dingen om te eisen. De prompts wonen in jouw repository of jouw eigen prompt registry, niet in het tooling-abonnement van de leverancier. De versiehistorie komt mee, waarbij elke versie herleidbaar is naar de eval run die hem rechtvaardigde. En de leverancier documenteert de niet-evidente constraints in het bestand zelf in plaats van in zijn hoofd. Als je [promptversiebeheer en regressietests](/blog/prompt-versioning-regression-testing) goed hebt staan, kost deze eis de leverancier niets, want de artefacten bestaan al. Moet hij het bij de overdracht in elkaar zetten, dan werd er nooit echt geversioneerd.

Nog een clausule die het toevoegen waard is, en reken op wat weerstand: een leverancier die jouw prompts heeft gebouwd, wil redelijkerwijs algemene patronen bij andere klanten hergebruiken. Dat is prima. Wat niet prima moet zijn, is hergebruik van jouw domeinspecifieke voorbeelden, jouw gelabelde edge cases, of jouw taxonomie. Leg de grens bij je data en je businesslogica, niet bij generieke techniek.

## De eval set is de asset waar ik het hardst voor zou vechten

Mocht ik er maar één van de vijf mogen houden, dan deze. De eval set is het enige artefact waarmee een andere engineer veilig nog iets kan veranderen. Verlies je de code, dan schrijf je die opnieuw. Verlies je de eval set, dan heb je geen idee of je herschrijving beter of slechter is dan wat er live stond, en daarmee is elke volgende wijziging een muntworp in de verpakking van een release.

Het is ook de asset met de sterkste standaardaanspraak tégen jou. De labels zijn vaak gemaakt door mensen van de leverancier, soms met een LLM judge die de leverancier schreef, opgeslagen in het evalplatform van de leverancier. Onder EU-recht kan een samengestelde dataset bovendien eigen databankrechten krijgen, los van het auteursrecht op de code. Benoem het dus expliciet: de gelabelde voorbeelden, de rubric, de judge prompts, de historische scores en de harness die ze draait zijn eigendom van de klant en worden in een portable formaat opgeleverd. Hoe die harness eruitziet als hij echt werk doet, schreef ik in [de continuous eval loop die niemand draait](/blog/llm-evaluation-production-continuous-eval). Voor contracteren is vooral van belang dat het ding een naam heeft in je SOW.

## Opnieuw embedden is goedkoop, de pipeline herbouwen niet

Kopers maken zich zorgen over de vectorindex en dat is maar beperkt nodig. Embeddings zijn afgeleide data. Heb je de brondocumenten en de ingestiecode, dan genereer je de index opnieuw, en voor de meeste corpora is de embeddingkost bescheiden.

Het dure deel zit eromheen: de chunkinglogica die vier iteraties kostte om tabellen niet meer halverwege te splitsen, het metadataschema waardoor filteren werkt, de dedup-regels, de incrementele updatejob, en de vastgelegde versie van het embeddingmodel. Wissel je van embeddingmodel, dan beweegt je retrievalkwaliteit mee, dus "welk model en welke versie hebben deze index gemaakt" hoort in het overdrachtsdocument. Het echte risico op AI vendor lock-in is hier een managed index binnen een account van de leverancier zonder reproduceerbare pipeline ernaast. Dan wissel je geen leverancier, dan draai je een discoveryproject opnieuw.

## "Alle deliverables" is de clausule die alleen klinkt als eigendom

Twee zinnen naast elkaar. Die uit de meeste templates: *"Na eindbetaling verkrijgt Opdrachtgever alle rechten op de deliverables."* En die het werk doet:

> Opdrachtgever is eigenaar van alle Werkresultaten, waaronder: applicatiebroncode, infrastructuurdefinities, prompts en hun versiehistorie, trainings- en validatiedatasets, fine-tuned modelartefacten en adapterweights, trainingsconfiguraties, evaluatiedatasets, rubrics, judge prompts en scores, embedding- en chunkingconfiguraties, en ingestiepipelines. Opdrachtnemer draagt alle intellectuele eigendomsrechten op de Werkresultaten bij akte over aan Opdrachtgever op het moment van ontstaan. Waar een asset niet overdraagbaar is, levert Opdrachtnemer deze op en verleent Opdrachtgever een onbeperkte, overdraagbare licentie. Alle assets worden aangemaakt in, of geëxporteerd naar, accounts en repositories die Opdrachtgever beheert.

Het verschil zit in de opsomming. "Deliverables" betekent wat je acceptatiecriteria noemden, en als die criteria nooit een eval set noemden, is de eval set geen deliverable. Dit is dezelfde faalmodus als vage acceptatietaal, waarover ik schreef in [acceptatiecriteria die een mijlpaaldiscussie overleven](/blog/ai-feature-acceptance-criteria-contract). Hang je assetlijst aan de SOW en koppel de laatste mijlpaalbetaling aan de oplevering ervan, niet aan het live zijn van de feature. Mijlpaalstructuur doet hier mee, en [mijlpalen verslaan een kalenderplanning](/blog/ai-feature-build-milestones-payment) deels om precies deze reden.

## Vijf vragen, gesteld vóór de handtekening

- In welk provider-account komen de fine-tuning job en het modelartefact te staan, en wiens kaart betaalt dat?
- Waar wonen prompts en hun versiehistorie op dag één, en overleeft die plek het einde van het contract?
- Staat de eval set in de SOW benoemd als eigendom van de klant, inclusief de judge prompts en historische scores?
- Kan een nieuwe engineer de vectorindex herbouwen uit de brondocumenten met code die ik bezit, zonder jullie te bellen?
- Draagt het contract rechten over, of licentieert het ze?

Vergelijk je meerdere aanbieders, voeg er dan één aan toe: laat elk van hen hun laatste overdracht beschrijven aan een klant die het werk in-house haalde. De antwoorden scheiden leveranciers snel, en het sluit goed aan op de rest van [de technische vragen die je vóór ondertekening stelt](/blog/vet-ai-vendor-before-you-sign).

Een Full Build bij mij loopt zes tot twaalf weken en eindigt met een overdracht die vooraf is uitgeschreven: schone code, documentatie, de eval set, prompthistorie, en een walkthrough met wie het daarna bezit. Wil je die lijst in de SOW hebben staan vóór je je vastlegt: de scope staat op de [dienstenpagina](/services) en je mag het conceptcontract meenemen naar een [eerste gesprek](/contact).
