---
title: "Waarom ai-model wisselen tijdens build je validatie ongeldig maakt"
description: "Ai-model wisselen tijdens build lijkt een configwijziging, maar reset je evalbaseline, prompts en kostenmodel. Zo reken je de echte wisselkosten uit."
published: "2026-12-26"
tags: ["AI-ontwikkeling", "LLM", "softwarebouw", "productmanagement", "scope"]
ogImage: "/images/blog/ai-model-switch-mid-build/cover.jpg"
primaryService: "ai-features"
---
Er is deze maand weer een model uitgekomen, en ergens vraagt een founder zijn engineer of dat model nog even in een build moet die al halverwege is. De aanname onder die vraag: een model is een uitwisselbaar onderdeel. Eén string in de config aanpassen, opnieuw deployen, sprint gaat door. Precies door die aanname wordt de beslissing over een **ai-model wisselen tijdens build** steevast in het verkeerde gesprek genomen, meestal een Slack-thread op donderdagmiddag, meestal door de persoon die de release notes heeft gelezen in plaats van degene die de evals heeft geschreven.

Een model is geen onderdeel in je build. Het is datgene waar elk ander artefact in die build op is afgestemd. De prompts, de output-parsing, de retry-drempels, de chunkgroottes, het latencybudget, het bedrag per request in je business case en de acceptatiecriteria in de SOW bevatten allemaal aannames over één specifieke modelversie. Het model vervangen verandert niet één component. Het maakt je validatiestatus ongeldig.

De echte vraag is dus nooit "is het nieuwe model beter". De vraag is "is het genoeg beter om het opnieuw doen van ons validatiewerk te betalen". Dat is een herscoping, en die verdient rekenwerk.

## De illusie van de configwijziging

Ik heb de post-launch variant van dit probleem vaak genoeg gezien om de build-variant vroeg te herkennen. Een live feature naar een nieuw model migreren heeft tenminste het fatsoen om moeilijk te lijken: je plant canary-verkeer, je schaduwt requests, je vergelijkt outputs op echt volume. Wie het één keer heeft gedaan weet dat [een modelmigratie nooit alleen een configwijziging is](/blog/llm-model-migration-canary-test).

Halverwege een build ziet hetzelfde werk er makkelijk uit, want er staat nog niets in productie en er zijn geen gebruikers om te beschermen. Juist dat maakt het gevaarlijk. Het ontbreken van productieverkeer verhult dat je drie weken lang kalibratie hebt opgebouwd: promptformuleringen die één specifieke fout oplosten, een JSON-reparatiestap die erbij kwam omdat het model bij lange inputs een veld liet vallen, een temperature die iemand tegen de golden set heeft afgesteld, een top-k in retrieval die zo gekozen is omdat de antwoorden daarboven slechter werden. Niets daarvan staat gedocumenteerd als "modelafhankelijk". Alles daarvan is het wel.

## Alles wat achter die modelstring hangt

Dit is de lijst die ik regel voor regel doorloop voordat ik iemand antwoord geef over een **new llm release during build**. Hij is niet uitputtend, maar in mijn ervaring vangt hij het grootste deel van de verrassing af.

![Waarom ai-model wisselen tijdens build je validatie ongeldig maakt](/images/blog/ai-model-switch-mid-build/1.jpg)

- **Promptgedrag.** Instructievolging verschilt tussen modelfamilies en tussen versies binnen dezelfde familie. Prompts die zijn aangescherpt om het ene model te laten stoppen met uitweiden, maken het andere zo bondig dat het onbruikbaar wordt.
- **Gestructureerde output.** Schema-naleving, hoe het model met optionele velden omgaat, of het JSON in proza verpakt, hoe vaak het fallback-pad van je parser afgaat.
- **Weigeringen.** Safety-kalibratie verschuift per release. Een model dat beter scoort op redeneerbenchmarks kan merkbaar voorzichtiger zijn in jouw domein, en over-refusal komt binnen als supporttickets, niet als gefaalde evals.
- **Tool calling.** Argumentformattering, gedrag bij parallelle calls, hoe vaak het een tool verzint die niet bestaat, hoe het herstelt van een toolfout.
- **Contextgedrag.** Effectief contextgebruik bij lange inputs, en daarmee of je chunking- en rerankingstrategie nog ergens op slaat.
- **Latencyprofiel.** Time to first token en totale completion-tijd, allebei onder concurrency, niet op je laptop met één request.
- **Kostenmodel.** Andere prijs per token, andere tokenizer, ander gedrag rond reasoning-tokens of caching. Je sheet met kosten per request klopt nu niet meer, en je weet niet eens in welke richting.
- **Rate limits.** Nieuw uitgebrachte modellen starten vaak op lagere quotatiers dan volwassen modellen. Een build die ruime headroom aannam, loopt tijdens load testing tegen het plafond.

Elk van die punten los is een middag werk. De combinatie is waarom een modelwissel botst met de [architectuurbeslissingen](/blog/ai-feature-architecture-decisions) die in week één zijn genomen en daarna als vaststaand zijn behandeld.

## Hervalidatie is de rekening die niemand offreert

De evalsuite is het stuk dat men vergeet te prijzen. Als je build een echt evaluatieharnas heeft, en dat hoort zo, dan is elk getal daarin geproduceerd tegen het oude model. De pass rates, de drempels waar je over hebt gediscussieerd, de specifieke cases die je als acceptabele fout hebt gemarkeerd: het wordt allemaal historische data op het moment dat je het model wisselt.

Fatsoenlijk hervalideren betekent: de golden set draaien, de diffs met de hand lezen (niet alleen de totaalscore, want totaalscores verbergen juist de interessante regressies), de prompts bijstellen die verschoven zijn, p95-latency opnieuw meten onder realistische concurrency, kosten opnieuw meten op je werkelijke verkeersmix in plaats van een steekproef, en weigeringspercentages opnieuw checken op de ongemakkelijke randen van je domein. Daarna doe je een tweede ronde, want de eerste ronde promptfixes breekt meestal iets anders.

Voor een niet-triviale feature met een serieuze evalset ben je daar meerdere engineeringdagen mee kwijt, en veel parallelliseren kan niet, omdat degene die dit doet dezelfde persoon is die de prompts heeft gebouwd. Zijn je prompts niet per model geversioneerd, tel dan de kosten van dat ontwarren erbij op. Dit is de hoofdmoot van de **mid-build model migration cost**, en die staat vrijwel nooit in de schatting die het team in de eerste tien minuten van de discussie geeft.

## Het rekensommetje dat ik echt maak

Beide kanten hiervan hebben getallen uit jouw build nodig, niet uit een leaderboard. Benchmarks van leveranciers zeggen niets over de vraag of een model Nederlandse aanbestedingsdocumenten correct leest, en [tussen een groen evaldashboard en echte klachten](/blog/llm-eval-pass-rate-user-complaints-gap) zit al een gat voordat je er een nieuwe variabele in gooit.

De goedkope manier om aan echte cijfers te komen is een afgebakende spike. Een halve dag: richt het bestaande harnas op het nieuwe model met de bestaande prompts, verander verder niets, draai de golden set en kijk naar de delta. Dat is bewust een oneerlijke test, want de prompts zijn afgestemd op de zittende kampioen, en precies daarom is het een bruikbare ondergrens. Loopt het nieuwe model nu al voor op jouw eigen metrics met prompts die voor iets anders geschreven zijn, dan is dat een echt signaal. Loopt het achter, dan weet je dat de winst volledige promptherziening vereist voordat je je ergens aan hebt vastgelegd.

Dan de kostenkant. Stel je zit in week vijf van een build van tien weken, de spike plus hervalidatie plus promptherziening ziet eruit als zes werkdagen, en je mijlpaal staat op week zeven. Dat is een week uitloop, een heronderhandelde mijlpaal en een acceptatiecriterium dat opnieuw gebaselined moet worden. Daar tegenover: stel dat het nieuwe model noemenswaardig goedkoper is per miljoen tokens en de feature is geprognosticeerd op 200.000 requests per maand. Reken de maandbesparing uit, deel die zes engineeringdagen erdoor en je hebt een terugverdientijd in maanden. Is die terugverdientijd korter dan een kwartaal en is het kwaliteitsverschil neutraal of positief, dan betaalt de wissel zich waarschijnlijk terug. Is het een jaar, dan geef je buildweken uit om een afrondingsverschil in operationele kosten te winnen, en dat verschil pak je later beter aan met caching en routing dan nu met een pivot midden in de build.

## Wanneer een ai-model wisselen tijdens build wél klopt

Er zijn gevallen waarin ik juist vóór de wissel pleit, en die hebben een gemeenschappelijke vorm: het nieuwe model verwijdert werk in plaats van werk toe te voegen.

- **Het haalt een workaround weg die je zelf gebouwd hebt.** Je schreef een JSON-reparatielaag, een twee-modellenrouter om kosten te drukken, of een omslachtig chunkingschema om een klein contextvenster te overleven, en het nieuwe model maakt die code overbodig. Je ruilt hervalidatiedagen in voor verwijderde code en een simpeler systeem bij oplevering.
- **Het ontgrendelt iets dat je uit scope had gehaald.** Een capability die in week één uit de spec is geschrapt omdat het model het niet kon, zit er nu gratis in. Dat is een productbeslissing, geen engineeringvoorkeur, en de founder hoort hem te nemen.
- **Je huidige model heeft een uitfaseerdatum.** Dan is het geen keuze maar een planning, en het nu binnen de build doen is goedkoper dan in maand vier met gebruikers erop.
- **Je bent nog vroeg.** In week één of twee, voordat prompts zijn afgesteld en de evalbaseline is afgetekend, zijn de wisselkosten werkelijk laag. Wissel dan gerust. Dat venster sluit snel.

De gevallen waar ik tegen pleit zien er anders uit. Het nieuwe model loopt voor op publieke benchmarks maar staat gelijk op jouw golden set. Iemand heeft het in een chatvenster geprobeerd en het "voelde slimmer". Het huidige model haalt al elke drempel in de acceptatiecriteria. In die situaties koopt de wissel niets meetbaars en kost hij een week van de schaarste bron in de build, en dat is geen geld maar de aandacht van de senior engineer.

## Schrijf de wisselclausule vóór week één

De structurele oplossing is een **model swap clause sow** die bij de kickoff is afgesproken, zodat de discussie in week vijf een procedure heeft in plaats van een commissie. Vier dingen horen erin.

Ten eerste een aanpak van **model version lock ai build**: pin het exacte gedateerde model-id vast in config én in de acceptatiecriteria, nooit een zwevende alias zoals `latest`. Zwevende aliassen zijn precies hoe [stille modelupdates features breken waar niemand aan heeft gezeten](/blog/silent-model-updates-ai-feature), en in een build maken ze je evalbaseline bovendien betekenisloos.

yaml
llm:
  provider: anthropic
  model: claude-sonnet-4-5-20250929   # gepind; wissels lopen via het change-request-pad
  eval_baseline: golden-set-v3        # gekoppeld aan exact dit model-id

Ten tweede: benoem de baseline. Acceptatiecriteria horen te luiden "voldoet aan of overtreft de resultaten van golden-set-v3, behaald tegen model X", zodat iedereen weet wat een wissel precies reset. Dat is dezelfde discipline die ervoor zorgt dat [acceptatiecriteria een mijlpaaldiscussie overleven](/blog/ai-feature-acceptance-criteria-contract).

Ten derde: leg de wisselprocedure vast. Een halve dag spike, een schriftelijke delta, een vast aantal hervalidatiedagen en één beslisser. Ten vierde: verdeel het risico. Een door de leverancier afgedwongen uitfasering tijdens de build ligt bij de bouwer. Een optionele upgrade die de klant onderweg wil, is een change request met eigen dagen eraan vast, en dat is de eerlijke versie van hoe [een volledige build werkelijk gescopet wordt](/blog/full-ai-feature-build-scope-cost).

## Wat je je team vertelt

"We pakken gewoon het nieuwe" is geen plan, maar "nee" ook niet. Het bruikbare antwoord is: leg het vast, spike het tegen ons eigen harnas zodra er een natuurlijk gat valt, en plan de beslissing in het overdrachtsvenster in plaats van midden in een mijlpaal. Bouw zo dat de wissel later goedkoop is: houd het model achter één adapter, versioneer prompts per model, draai het evalharnas in CI en houd de golden set actueel. Dan is de volgende release, en die komt er voordat je live gaat, een meting van twintig minuten in plaats van een discussie van vijf dagen.

Sta je aan het begin van een build en wil je dat dit wordt opgevangen in plaats van uitgediscussieerd, dan is dat waar een Full Build voor bedoeld is: zes tot twaalf weken, één senior engineer die de feature en het product eromheen bezit, met de modellock, de evalbaseline en de wisselprocedure in de scope vastgelegd voordat de eerste prompt wordt bijgesteld. De [dienstenpagina](/services) legt uit hoe zo'n traject loopt, en is er al een release midden in je project geland en wil je een tweede mening of die de weken waard is, [neem dan contact op](/contact) met je huidige model-id en je evalcijfers erbij.
