---
title: "De AI eval klachten kloof: waarom groene evals support niet geloven"
description: "Groene AI evals maar vol klachtenwachtrij? Lees hoe je de AI eval klachten kloof meet, diagnosticeert en dicht in één hardening-sprint."
published: "2026-12-13"
tags: ["AI evaluatie", "LLM observability", "productiekwaliteit", "klantfeedback", "eval sets"]
ogImage: "/images/blog/llm-eval-pass-rate-user-complaints-gap/cover.jpg"
primaryService: "hardening"
---
Begin met een vraag die je vanmiddag kunt beantwoorden, zonder iets te kopen: van de laatste twintig klachten over je AI-feature, hoeveel hebben een bijpassende case in je eval set? Bijpassend, niet alleen vergelijkbaar: dezelfde vorm van input, dezelfde gebruikersintentie, dezelfde verwachte uitkomst. Is het antwoord nul, of kan niemand het je vertellen, dan is de AI eval klachten kloof al meetbaar en kun je hem zelf beschrijven aan de budgetcommissie voordat zij hem aan jou beschrijven.

Een groen dashboard naast een volle klachtenwachtrij vertelt je iets vrij precies over wat je hebt gekozen te meten, en daarom behandel ik het als een diagnose in plaats van als een tegenspraak. Ergens tussen de eval set, de metriekdefinities en het productoppervlak zijn wat je scoort en waar gebruikers op reageren uit elkaar gegroeid. Die drift heeft een beperkt aantal waarschijnlijke oorzaken, en ze zijn goedkoop uit elkaar te houden.

Ik draai deze diagnose aan het begin van de meeste hardening-trajecten waar het team het zware werk van evals bouwen al heeft gedaan. Niemand heeft iets fout gedaan. Ze hebben een loop gebouwd die één vraag goed beantwoordt, en krijgen nu een andere vraag gesteld.

## Als de evals groen zijn, waarom zit de supportwachtrij dan vol?

Er zijn vier verklaringen, en in mijn ervaring komen ze ongeveer in deze volgorde van frequentie voor.

De eval set bemonstert ander verkeer dan productie ziet. De gescoorde metriek ligt op een andere dimensie dan die waar gebruikers zich aan storen. Het model heeft gelijk en het product eromheen niet. Of klachten leven in een tool die de eval set nooit raakt, waardoor niets van wat gebruikers zeggen ooit een testcase is geworden.

Voor je gaat theoretiseren: doe de join. Haal de laatste 50 tickets en Slack-klachten over de feature op, en noteer per stuk de echte gebruikersinput als je die kunt terughalen, het antwoord, en in één korte zin waar die persoon zich aan stoorde. Leg dat lijstje vervolgens naast je eval set. De meeste teams ontdekken binnen een uur dat de twee documenten over verschillende producten gaan. Die oefening kost een halve dag en herformuleert het hele gesprek, want de vraag verschuift van "zijn onze evals kapot" naar "welke van deze vier is het".

## Beschrijft je eval set nog het verkeer van vandaag, of dat van vorig kwartaal?

Eval sets worden gecureerd geboren. Iemand is tijdens de pilot gaan zitten, heeft 120 representatieve vragen met gouden antwoorden geschreven, en dat bestand werd de ship gate. Het was representatief voor de pilot. Daarna deed productie wat productie doet: echte gebruikers kwamen binnen, plakten complete mailthreads in een veld dat voor één zin was ontworpen, stelden vervolgvragen die afhangen van beurt drie, wisselden halverwege het gesprek tussen Nederlands en Engels, uploadden een scan in plaats van te typen, en vroegen dingen waar de pilotgebruikers nooit aan hadden gedacht.

![De AI eval klachten kloof: waarom groene evals support niet geloven](/images/blog/llm-eval-pass-rate-user-complaints-gap/1.jpg)

AI eval set drift is meetbaar zonder veel machinerie. Embed een week aan productie-inputs en embed je eval-inputs, zoek dan voor elke productiequery de dichtstbijzijnde eval-buur en noteer de afstand. Het getal dat je wilt weten is het aandeel productieverkeer zonder enige nabije buur. Als ik dit doe op een feature die zes maanden live staat tegen een eval set die bij launch is bevroren, heeft ergens tussen een derde en de helft van het echte verkeer doorgaans geen vertegenwoordiger in het eval-bestand. Die requests zijn nooit gezakt voor je evals, want ze kwamen er nooit voor in aanmerking.

Twee specifieke blinde vlekken zijn het handmatig nalopen waard, want afstandsmetrieken verbergen ze:

- **Multi-turn.** Eval-cases van één beurt kunnen een assistent niet betrappen die beurt één goed beantwoordt en bij beurt vier de draad kwijtraakt. Als productie een chat is en je evals een overhoring zijn, test je het product niet.
- **Inputlengte en -formaat.** Een geplakt contract van 4.000 tokens gedraagt zich totaal anders dan een vraag van twaalf woorden, en als elke eval-case kort is, verschijnt [context window overflow](/blog/context-window-overflow-production) nooit in je resultaten.

## Scoor je wat het model goed deed, of wat de gebruiker wilde?

De tweede oorzaak is metriek-mismatch, en die accepteren teams het moeilijkst omdat de metrieken oprecht goed zijn. Faithfulness, retrieval recall en answer correctness zijn de juiste plek om te beginnen, en ik schreef een heel stuk over [welke retrieval- en generatiecijfers je apart moet meten](/blog/rag-evaluation-metrics-production). Het probleem is dat gebruikersklachten zelden in die termen worden geformuleerd.

Pak je lijst van 50 er weer bij en classificeer wat mensen echt zeiden. De categorieën die blijven terugkomen zijn weigering ("hij beantwoordt een redelijke vraag niet"), toon en register ("hij praat tegen onze klanten als een helpdesk"), breedsprakigheid ("ik vroeg om een datum en kreeg vijf alinea's"), opmaak ("de output breekt als ik het in het CRM plak") en snelheid ("ik ben gestopt met wachten"). Feitelijke juistheid staat ook op die lijst, maar is zelden de hoogste post zodra een RAG-pipeline een correctness-ronde heeft gehad.

Weigering verdient aparte behandeling, want die is onzichtbaar van constructie. Correctness-scoring laat hem door, omdat er in een weigering niets onwaar is. Faithfulness laat hem ook door, want een afgeslagen antwoord kan zijn bronnen niet tegenspreken. Ondertussen leest de gebruiker een beleefde alinea die weigert te helpen met precies datgene waarvoor jouw product bestaat, en maakt een ticket aan. Ik beschreef eerder hoe je dit instrumenteert in [de stille conversiekiller](/blog/llm-over-refusal-production); de korte versie is dat je een held-out set legitieme-maar-gevoelige verzoeken nodig hebt, gescoord op of het systeem überhaupt antwoordde.

Je LLM evaluation metrics in productie horen gewogen te zijn naar wat gebruikers escaleren, niet naar wat het makkelijkst te scoren is. Als 40% van de klachten over toon gaat en nul procent van je eval-suite toon scoort, kan een pass rate van 97% volkomen accuraat zijn en je toch niets vertellen wat je nodig hebt.

## Kan het model kloppen en het product toch fout zijn?

Ja, en hier gaat meer hardening-tijd in zitten dan mensen verwachten. Het model genereert een juist, goed onderbouwd, qua toon passend antwoord, en de gebruiker heeft alsnog een slechte ervaring:

- Het eerste token arriveert na negen seconden, dus de gebruiker drukt nog eens op verzenden en nu lopen er twee requests. Een [latency-audit](/blog/llm-latency-audit-production) laat meestal zien dat het model niet het trage deel is.
- De stream sterft op 80% en de UI toont een halve zin zonder foutstatus, wat leest als een kapot product in plaats van een netwerkincident. De [manieren waarop streaming breekt](/blog/llm-streaming-response-failures-production) zitten allemaal aan jouw kant van de lijn.
- De bronverwijzing rendert, maar wijst naar een document dat de rol van de gebruiker niet mag openen.
- Het antwoord klopt en de gebruiker mag er niets mee doen, dus de hele interactie was een omweg.

Een eval harness die de API direct aanroept en de teruggekomen string scoort, ziet hier niets van. De fout valt op een grens die je evals niet oversteken, en je repareert hem dus door te evalueren via hetzelfde pad dat de gebruiker loopt: op zijn minst een kleine smoke-suite, inclusief het frontendcontract en de auth-context.

## Waar gaat een klacht heen nadat iemand hem gelezen heeft?

In de meeste teams: een supportmedewerker leest hem, past een macro toe, sluit het ticket en zegt in Slack tegen een collega dat "de AI weer raar doet". Engineering hoort een geaggregeerd sentiment en krijgt geen cases. Die gebroken user feedback loop draagt van de vier oorzaken de hoogste samengestelde kosten, want hij houdt alle andere oorzaken maandenlang onzichtbaar.

Wat een werkende loop nodig heeft is saai en specifiek:

1. **Een trace-ID in de UI.** Elk AI-antwoord draagt een identifier die de gebruiker of medewerker kan citeren. Zonder dat kun je niet reconstrueren wat er werkelijk gebeurde, en dat is precies waar [observability in productie](/blog/llm-observability-production-monitoring) voor bedoeld is.
2. **Een klachtentaxonomie met zes tot acht tags**, afgeleid uit je echte tickets in plaats van verzonnen in een vergadering. Support kiest er één bij het sluiten van het ticket. Zo worden klachten over AI monitoring van anekdote tot een wekelijkse verdeling die je kunt volgen.
3. **Een triage-slot.** Een half uur per week waarin iemand naar de getagde cases kijkt, de cases uitkiest die een klasse vertegenwoordigen in plaats van een individu, en ze promoveert naar de eval set met een opgeschreven verwachte uitkomst.
4. **Regressiebescherming.** Gepromoveerde cases worden permanent. Ze draaien tegen elke promptwijziging, wat alleen kan als je [promptversiebeheer met regressietesten](/blog/prompt-versioning-regression-testing) hebt ingericht.

De loop is het deel dat de [continuous eval pipeline](/blog/llm-evaluation-production-continuous-eval) altijd had moeten voeden. Genoeg teams bouwen die pipeline en verbinden de inputkant nooit met de mensen die van gebruikers horen.

## De AI eval klachten kloof dichten in een hardening-sprint, niet in een herbouw

Niets hiervan vraagt om een nieuw model, een nieuwe leverancier of een nieuwe architectuur, en daarom past dit werk in weken in plaats van kwartalen. De volgorde die ik aanhoud: bemonster een week echt productieverkeer en bouw de eval set daaruit opnieuw op, waarbij de oude gecureerde cases een deelverzameling worden in plaats van het geheel; herweeg de gescoorde dimensies tegen de werkelijke klachtenverdeling, wat meestal betekent dat refusal rate, antwoordlengte en een toonrubriek erbij komen; trek een klein deel van de suite door het echte productpad zodat latency- en streamingfouten binnen scope vallen; en richt daarna het trace-ID, de tags en de wekelijkse triage in zodat de set zichzelf blijft verversen nadat ik weg ben.

Hoe "klaar" eruitziet is concreet. De pass rate zakt, vaak hard, bij de eerste run tegen verse data. Die daling is de kloof die eindelijk zichtbaar wordt, en het is het nuttigste getal dat je mee de budgetronde in neemt, omdat het aankomt met een geprioriteerde lijst van wat je moet repareren en een eval-suite die bewijst wanneer elk punt gerepareerd is.

Slagen je evals terwijl je gebruikers het er niet mee eens zijn, dan is dat waar een Production Hardening-traject van drie tot zes weken voor bestaat: de eval set verversen uit echt verkeer, metrieken herwegen naar wat mensen daadwerkelijk escaleren, en klachten terugkoppelen in de loop. De scope staat op de [servicespagina](/services), en wil je doorpraten over welke van de vier oorzaken bij jou speelt, [neem dan contact op](/contact).
