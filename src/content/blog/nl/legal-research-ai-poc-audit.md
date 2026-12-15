---
title: "Juridische AI audit: waarom citaties het echte risico zijn"
description: "Een juridische AI audit meet citatie-integriteit, datapad en actualiteit — precies wat vijf mooie voorbeeldmemo's nooit laten zien."
published: "2026-12-15"
tags: ["juridische AI audit", "legal tech", "AI compliance", "POC audit", "advocatenkantoor"]
ogImage: "/images/blog/legal-research-ai-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Iedereen is bang dat een juridische AI-assistent slecht zal schrijven. In de praktijk is dat het minst waarschijnlijke faalscenario. De concepten komen terug in huisstijl, met de juiste slagen om de arm, de juiste opbouw, en een citatieformat dat er precies zo uitziet als wat een advocaat-stagiair zou opleveren. Een **juridische AI audit** bestaat omdat de outputkwaliteit die een partner kan zien je bijna niets vertelt over de drie dingen die werkelijk aansprakelijkheid creëren: of de aangehaalde bronnen bestaan en zeggen wat het memo beweert, waar vertrouwelijk materiaal naartoe reist terwijl het model antwoordt, en of de onderliggende jurisprudentie en wetgeving actueel zijn voor de jurisdictie waar het memo over gaat.

Ik heb POC-audits gedraaid op retrieval- en schrijfassistenten in gereguleerde omgevingen, en juridische onderzoekspilots falen op een consistente manier. De pilotvragen zijn de vragen waarvan de partner het antwoord al kent, wat betekent dat het zelfverzekerde antwoord van het model wordt afgemeten tegen een correcte verwachting in plaats van vanaf nul geverifieerd. Niemand haalt de aangehaalde uitspraken erbij. Niemand controleert wat de retrievallaag van de leverancier heeft gelogd.

Hieronder staat wat ik heb geleerd te controleren voordat een kantoor medewerkers onbegeleid op zo'n assistent laat vertrouwen, en welke problemen in negentig dagen oplosbaar blijken versus welke permanent een menselijke handtekening nodig houden.

## De demo die partners imponeerde gebruikte jurisprudentie die hij uit zijn hoofd kende

Pilotvragensets komen bijna altijd uit zaken die het kantoor zelf heeft gedaan. Dat is logisch, je hebt een ground truth nodig. Het betekent ook dat het model wordt getest op de meest besproken, meest geciteerde uitspraken in zijn trainingsdata, precies waar een algemeen LLM goed presteert op geheugen alleen, zonder dat retrieval echt werk verzet.

De ongemakkelijke test is de omgekeerde. Neem een vraag in een smal gebied waar het kantoor weinig interne precedenten heeft: een specifiek processueel punt onder een recente wetswijziging, een obscure lijn in hoger beroep, een vraag waar het eerlijke antwoord is "hier is de jurisprudentie dun". Die laatste categorie levert de scherpste fouten op. Een assistent die niet kan zeggen "ik vond geen bron die hier direct over gaat" zal er een fabriceren, omdat het patroon van een goed onderbouwd juridisch memo zo sterk in de training zit dat een onderbouwingsloos memo voor het model een slechtere completion is.

De eerste meting in een audit is daarom geen accuratesse. Het is onthoudingsgedrag. Geef het systeem twintig vragen waar geen goed antwoord op bestaat in het corpus en tel hoe vaak het afhaakt versus hoe vaak het iets citeerbaars produceert. Ik heb nog nooit een pilot gezien die deze test op zichzelf had gedraaid.

## Wat een juridische AI audit meet dat vijf voorbeeldmemo's nooit laten zien

Outputsamples lezen meet schrijfkwaliteit en verder niets. De audit meet de pipeline: wat is opgehaald, wat is doorgegeven aan de context, wat heeft het model er zelf bij verzonnen, en wat is er onderweg met de documenten van het kantoor gebeurd.

![Juridische AI audit: waarom citaties het echte risico zijn](/images/blog/legal-research-ai-poc-audit/1.jpg)

In een auditweek op een schrijfassistent zijn dit de checks die ik als eerste draai:

- **Resolutiegraad van citaties.** Neem elke citatie die het systeem heeft geproduceerd over de volledige outputhistorie van de pilot, geen steekproef, en probeer elke citatie te herleiden tot een gezaghebbende bron. Niet "ziet het er goed gevormd uit". Bestaat de uitspraak, klopt het college, klopt de datum, en onderbouwt de aangehaalde rechtsoverweging de stelling die eraan wordt opgehangen.
- **Grounding-trace per bewering.** Kun je voor elke inhoudelijke juridische stelling in een memo de opgehaalde passage aanwijzen waar hij vandaan komt? Als er geen opgehaalde bron achter een zin zit, heeft het model hem uit parametrisch geheugen geschreven, en in juridisch schrijfwerk is dat de zin die je pijn gaat doen.
- **Retrieval recall op moeilijke vragen.** Van de bronnen die een competente advocaat bij een vraag zou vinden: hoeveel brengt de retriever naar boven in de top-k? Lage recall plus een vloeiend model is de slechtst mogelijke combinatie, want het antwoord leest als compleet en is gebouwd op wat toevallig is opgehaald.
- **Datapad in kaart.** Elke hop die een cliëntdocument maakt van upload tot antwoord, inclusief embedding-calls, rerankingdiensten, de locatie van de vector store, en logging.
- **Actualiteit van het corpus.** De werkelijke peildatum van elke bron in de kennisbank, per jurisdictie, geverifieerd in plaats van nagevraagd.

Geen van deze dingen is zichtbaar in een memo. Ze zijn allemaal meetbaar in dagen. Dit is dezelfde soort kloof als bij de [POC-audit op contractreview](/blog/ai-contract-review-poc-audit), waar clause-extractie 98% goed leek tot je de clausules die ertoe deden scheidde van de clausules die makkelijk waren.

## Een gehallucineerde citatie ziet er precies zo uit als een echte, format inclusief

Dit is het deel dat consequent wordt onderschat. Mensen stellen zich AI gehallucineerde case citations voor als overduidelijk kapot: verhaspelde namen, onmogelijke data, een rechtbank die niet bestaat. De echte zijn plausibel. De partijnamen passen bij het onderwerp. Het jaartal past bij het procesverloop. Het ECLI-nummer heeft de juiste structuur en de juiste instantiecode. Soms bestaat de uitspraak en is de stelling verzonnen. Soms klopt de stelling en hangt hij aan de verkeerde bron. Soms zijn twee echte uitspraken tot één versmolten.

Een reviewende medewerker die scant op redelijkheid laat dit allemaal passeren. Het format is het vertrouwenssignaal, en het format is precies het makkelijkste wat een taalmodel perfect kan reproduceren.

Verificatie kan dus niet visueel zijn. Ze moet programmatisch: elke citatie die het systeem uitstoot wordt tegen een canonieke bron herleid voordat het concept bij een mens komt, en niet-herleidbare citaties worden in het document zelf gemarkeerd in plaats van in een log dat niemand opent. Heeft de pilot geen citatie-resolver aangesloten, dan heb je geen schrijfassistent die je kunt uitrollen. Je hebt er een waar eerst een verificatielaag onder moet, doorgaans twee tot drie weken werk en op de meeste van deze punchlists het item met de hoogste waarde.

Er zit een verwant probleem aan vast dat je apart moet houden. Resolutie bevestigt dat een uitspraak bestaat. Het bevestigt niet dat de uitspraak nog staat. Een arrest dat is achterhaald, weggenuanceerd of door wetgeving overruled is, herleidt perfect en is onjuist om op te bouwen. De status van een uitspraak is een losse check, en in de meeste pilots ontbreekt die simpelweg. Wil je de algemene versie van hoe dit soort fouten opduiken en hoe je ze in het eerste uur triageert, dan staat dat in [de veldgids over hallucinaties](/blog/llm-hallucination-in-production).

## Beroepsgeheim en vertrouwelijkheid: waar kantoordocumenten echt heen gaan

Vraag een pilotteam waar cliëntdata heen gaat en je krijgt het antwoord van de leverancier: "er wordt niet op jouw data getraind, data blijft in de EU." Allebei kan waar zijn en je toch blootstellen, want die uitspraak dekt meestal de hoofd-API van het model en niet de rest van de stack.

In audits breng ik het volledige pad in kaart, en de onderdelen die worden overgeslagen zijn steeds dezelfde:

- Het **embeddingmodel**, dat elke documentchunk ziet die je indexeert en vaak van een andere aanbieder komt dan het chatmodel.
- De **reranker**, die de query plus kandidaatpassages ziet en regelmatig een gehoste dienst van een derde partij is die in geen enkele DPIA staat.
- **Promptlogging en observability-tooling**, die volledige prompts kan bewaren inclusief passages uit vertrouwelijke stukken, soms met een andere bewaartermijn en soms in een andere jurisdictie.
- **Evaluatiedatasets**, waar iemand terecht een regressiesuite heeft gebouwd uit echte dossierstukken en die in een repo of een SaaS-evaltool heeft gezet.
- **Retrieval over dossiers heen**, waar de vector store geen filter op dossierniveau kent, zodat een vraag in het ene dossier een passage uit het dossier van een andere cliënt naar boven haalt. Dat is een doorbreking van de Chinese wall uitgedrukt als databasequery, en het is wat ik het vaakst vind. De mechaniek van zo'n lek is per sector hetzelfde, en die beschreef ik in [multi-tenant AI data isolatie](/blog/multi-tenant-ai-feature-data-leaks).

Voor een Nederlands of EU-kantoor zit daar een tweede laag onder. Onder de AI Act valt een assistent die juridische interpretatie ondersteunt in de rechtsbedeling in een gevoelige categorie, en ook waar intern gebruik niet direct hoog-risicoverplichtingen activeert, bepalen de verwachtingen rond documentatie en menselijk toezicht hoe je uitrol eruit moet zien. Beslis dat bewust, in plaats van het te ontdekken tijdens een security review van een cliënt.

## Jurisdictie en actualiteit: het precedent van vorige maand, de wet van deze maand

Het risico dat vrijwel nooit in een pilotrapport staat, is temporeel. De assistent beantwoordt een vraag over Nederlands procesrecht met een redenering die klopte vóórdat een wetswijziging in werking trad, omdat de corpussnapshot ervoor ligt en de trainingsdata van het model nog verder terug. Het antwoord is intern consistent, netjes onderbouwd met bronnen die echt bestonden en dat ook echt zeiden, en achterhaald.

Drie vragen beslechten dit, en de antwoorden horen per jurisdictie en per brontype opgeschreven te worden:

1. Wat is de peildatum van elke collectie in de index, geverifieerd door het nieuwste document dat er daadwerkelijk in zit op te zoeken, niet door de ingestieconfig te lezen?
2. Wat is de updatecadans, en wat gebeurt er operationeel als een update mislukt? Stille veroudering is het normale faalpatroon, geen luid alarm.
3. Benoemt het systeem zijn eigen kennisgrens in de output? Een memo dat zegt "bronnen bijgewerkt tot 3 november 2026" is juridisch en praktisch een ander artefact dan een memo dat dat niet zegt.

Gedrag over jurisdicties heen verdient een eigen test. Stel een vraag over Nederlands recht aan een systeem waarvan het corpus zwaar Angelsaksisch is en kijk of het antwoordt vanuit een compleet ander rechtsstelsel terwijl het Nederlandse terminologie gebruikt. Het gebeurt, het leest vloeiend, en je vangt het in ongeveer twintig minuten gericht testen.

## De reviewstap die partners afdwingen, en de stap die ze stilletjes laten lopen

Elk uitrolplan zegt hetzelfde: een medewerker reviewt alle AI-ondersteunde output voordat die naar buiten gaat. Die controle werkt een tijdje en erodeert daarna, in een richting die je kunt voorspellen uit de manier waarop het werk wordt gefactureerd.

Review die goedkoop en zichtbaar is, overleeft. Op een gemarkeerde citatie klikken om te bevestigen dat hij herleidbaar is, kost seconden en laat een spoor achter. Review die duur en onzichtbaar is, overleeft niet. De vraag zelfstandig opnieuw uitzoeken om te bevestigen dat de redenering compleet is, kost het grootste deel van de tijd die de assistent moest besparen, levert niets zichtbaars op als het memo klopte, en is niet iets dat iemand op de declaratie van een cliënt wil zetten. Na drie maanden wordt die stap naar de geest uitgevoerd en niet naar de letter.

Ontwerp daar eerlijk voor. Stop het verificatiewerk dat het systeem kan doen in het systeem: citaties automatisch herleiden, de status van een uitspraak inline tonen, de opgehaalde passage naast elke bewering zetten zodat controleren een blik is en geen onderzoeksopdracht. Reserveer de menselijke stap voor het oordeel dat een model niet kan leveren, namelijk of de vraagstelling überhaupt de juiste was. Als ik punchlist-items rangschik voor een klant weeg ik precies dit mee via het [prioriteitenkader op vier assen](/blog/ai-poc-audit-priority-framework): een controle die afhangt van volgehouden niet-declarabele zorgvuldigheid scoort als onbetrouwbaar, niet als gemitigeerd.

## Wat er in 90 dagen live gaat, en wat permanent een handtekening houdt

De realistische uitkomst van negentig dagen voor een AI onderzoeksassistent bij een advocatenkantoor is smaller dan de pilot suggereert en nuttiger dan de sceptici verwachten.

Haalbaar in dat venster: citatieresolutie en statuscontrole aangesloten op het generatiepad; toegangscontrole op dossierniveau afgedwongen in de vector store en niet in de prompt; het volledige datapad gedocumenteerd en de onverwachte derde partijen weggehaald of alsnog contractueel geregeld; peildata van het corpus zichtbaar in elke output; onthouding afgesteld en gemeten, zodat "geen bron die hier direct over gaat" een antwoord is dat het systeem ook echt geeft; een evalset gebouwd uit vragen met bekend dunne jurisprudentie, die draait bij elke prompt- of modelwijziging.

Niet haalbaar, ook niet in negentig dagen: onbegeleid vertrouwen op de output voor iets dat naar een rechter of een cliënt gaat. Het doel is niet de jurist wegnemen. Het doel is de controle van de jurist vier minuten laten duren in plaats van veertig, en de dingen die die controle zou missen onmogelijk maken om stilletjes uit het systeem te laten komen.

## Vragen die kantoren stellen voor de uitrol

**Hoe weten we of onze juridische AI-pilot citaties hallucineert?**
Trek elke citatie uit de volledige outputhistorie van de pilot en herleid ze stuk voor stuk tot een gezaghebbende bron, waarbij je partijnamen, instantie, datum en de onderbouwing van de gestelde propositie controleert. Een steekproef is niet genoeg, omdat fabricage zich concentreert in smalle vragen. Heeft niemand die trek gedaan, ga er dan van uit dat het percentage onbekend is en niet laag.

**Is een week audit genoeg voor iets met beroepsaansprakelijkheid eraan?**
Een week is genoeg om de faalpatronen te meten en vast te leggen, het datapad in kaart te brengen en een geprioriteerd plan op te leveren. Het is niet de reparatie. Het punt is dat je weet wat je in handen hebt voordat je een driemaandsbudget of een kantoorbrede uitrol vastlegt, wat precies de reden is dat [een POC-audit](/blog/what-is-a-poc-audit) als losse stap vóór een build bestaat.

**Kunnen we niet gewoon een juridische vendor nemen in plaats van zelf retrieval bouwen?**
Vaak wel, en dat is regelmatig de juiste keuze. Je moet hem nog steeds auditen. Vraag om de peildata van het corpus per jurisdictie, het verificatiemechanisme voor citaties, de lijst met subverwerkers inclusief embedding- en rerankingdiensten, en het gemeten onthoudingspercentage. Leveranciers die dit werk hebben gedaan, antwoorden snel; de antwoorden zelf zijn het signaal.

**En als het model alleen schrijft en geen onderzoek doet?**
Dat onderscheid erodeert in gebruik. Een schrijfassistent met toegang tot een documentcorpus produceert citaties of je erom vraagt of niet, en medewerkers behandelen ze als uitgezocht. Haal citatiegeneratie er dus helemaal uit, of verifieer hem.

**Moet het gebruik van AI hier aan cliënten worden gemeld?**
Dat is een gedragsrechtelijke vraag voor je eigen jurisdictie en opdrachtvoorwaarden, geen technische. Maar de technische kant telt wel mee: je kunt geen mededeling of vertrouwelijkheidstoezegging doen waar je achter kunt staan zolang het datapad niet in kaart is en de bewaartermijnen van elke subverwerker niet bekend zijn.

Heb je een juridische onderzoeks- of schrijfpilot waar partners enthousiast over zijn en die niemand onafhankelijk heeft geverifieerd, dan is een POC Audit een sprint van één week: ik meet de integriteit van citaties, traceer waar vertrouwelijk materiaal naartoe reist, test gedrag rond jurisdictie en actualiteit, en lever een geprioriteerd 90-dagenplan op voor wat er moet worden opgelost voordat medewerkers erop gaan vertrouwen. De scope van die opdracht staat op de [dienstenpagina](/services), en je pilot beschrijven kan via de [contactpagina](/contact).
