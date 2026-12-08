---
title: "AI-project overnemen: afmaken of weggooien die repo?"
description: "Een AI-project overnemen lijkt een kortere greenfield-build, maar is dat niet. Zo inventariseer je scope, risico en prijs voordat je verdergaat."
published: "2026-12-08"
tags: ["AI-project overnemen", "AI-implementatie", "softwareoverdracht", "RAG", "technical debt"]
ogImage: "/images/blog/ai-feature-build-takeover-stalled-project/cover.jpg"
primaryService: "ai-features"
---
Een AI-project overnemen begint meestal met drie artefacten: een GitHub-invite, een Notion-pagina waarvan de laatste edit vier maanden oud is, en een deploy die loopt vanaf een branch die niemand kan benoemen. Stel dat de oorspronkelijke pitch een supportassistent over 40.000 interne documenten was, dat het gefactureerde totaal de offerte al voorbij is, en dat de laatste drie weken nul commits hebben opgeleverd. De founder die me die repo doorstuurt wil één antwoord: afmaken, of weggooien? Dit is de enige soort volledige build waarin de eerste twee weken geen enkele nieuwe feature opleveren, en hem prijzen als een kortere greenfield-build is precies hoe de tweede poging op dezelfde manier mislukt als de eerste.

Dat komt niet doordat overgenomen code altijd slecht is. Soms is die echt goed. Het komt doordat een greenfield-build begint met nul onbekenden over zichzelf, terwijl een overname begint met enkele tientallen, en elke onbekende kost echte uren om op te lossen. Sneller lezen helpt daar niet tegen.

Wat volgt is de reeks die ik draai op een half gebouwde AI-feature, opgeschreven als de fouten die kopers bij elke stap maken, want die fouten zijn veel consistenter dan de codebases.

## De repo die je erft is niet de repo die je gepitcht kreeg

De standaardfout is de demovideo behandelen als bewijs van wat er bestaat. Het is bewijs dat één pad door het systeem werkte, op één machine, op één dag. In een vastgelopen build is dat pad meestal smaller dan iemand vermoedde: retrieval over een paar honderd handmatig geselecteerde documenten in plaats van het volledige corpus, een prompt die in een string literal is geplakt met drie uitgecommentarieerde varianten erboven, en een documentset die wordt ingeladen uit een lokale map die in geen enkele gedeployde omgeving bestaat.

Voordat ik een mening vorm, meet ik de vorm van het project. De commit-historie vertelt je of dit doorlopend werk was of vier weekendsprints met twee maanden ertussen. De verhouding tussen applicatiecode en testcode vertelt je wat de vorige bouwer als "klaar" beschouwde. Een zoekopdracht op de modelnaam door de hele repo vertelt je op hoeveel plekken LLM-calls gebeuren, en dat is vrijwel nooit één plek. Of er ergens een evalset bestaat, in welk formaat dan ook, een spreadsheet meegerekend, vertelt je of kwaliteit ooit een gemeten eigenschap was of alleen een gevoel.

De fix is om van week één een inventarisatie te maken in plaats van een diagnose. Loop [de zeven lagen die een volledige AI-feature build echt bevat](/blog/full-ai-feature-build-scope-cost) langs en markeer elke laag als aanwezig, gedeeltelijk of afwezig, met het bewijs dat je gebruikte. Dat document, niet de statusrapportage van de vorige leverancier, wordt de nullijn voor al het andere.

## "40% klaar" is een getal dat niemand kan verdedigen

Elk afgebroken AI-project waar ik naar mocht kijken kwam met een percentage voltooiing, en in alle gevallen beschreef dat getal gedemonstreerde features, niet opgeleverde lagen. De founder hoorde 40% en nam redelijkerwijs aan dat 60% van het geld en de tijd nog over was. Wat die 40% werkelijk betekende: retrieval en de chat-UI waren bijna af en de rest was nooit begonnen.

![AI-project overnemen: afmaken of weggooien die repo?](/images/blog/ai-feature-build-takeover-stalled-project/1.jpg)

De verdeling is opvallend stabiel. Happy-path retrieval, de prompt en de front-end zitten meestal tussen 70% en 90%. Per-tenant toegangsscoping, kostenbeheersing, gestructureerde foutafhandeling, retries tegen providerstoringen, observability, een reproduceerbare deploy en de refresh-job die de index actueel houdt zitten meestal op nul. Niets daarvan werd voor de koper verborgen gehouden. Het kwam simpelweg nooit in het gesprek voor, omdat demo's die lagen niet laten zien en de mijlpaalcalls rond zichtbare features waren georganiseerd.

Vervang dat percentage dus door een capabilitylijst en forceer binaire antwoorden. Kan een tweede tenant het gebruiken zonder de documenten van de eerste te zien? Weet je wat gisteren kostte? Wordt de index bijgewerkt als een brondocument verandert? Komt het woord "grotendeels" in het antwoord voor, schrijf dan nul op. Dit is dezelfde rekenfout die een vastgelopen pilot op een modelprobleem laat lijken terwijl het [een governance-gat](/blog/ai-pilot-purgatory-why-pocs-stall) is, met dit verschil: hier is al iemand betaald.

## Doe de toegangs- en credentials-audit voordat je één regel code leest

De fout zit hier in de volgorde. Technische review voelt urgent, dus die begint terwijl de toegang nog half geregeld is, en drie weken later ontdek je dat het ding dat je hebt verbeterd draait op infrastructuur die je niet beheert. Halverwege van AI-leverancier wisselen is in de eerste plaats een eigendomsprobleem, en eigendomsproblemen worden moeilijker naarmate de oude leverancier langer is doorgegaan met iets anders.

De inventarisatie die ik op dag één schriftelijk af wil hebben:

- **Cloud en hosting**: welke accounts, welke billing owner, wiens creditcard. Staat het project binnen de organisatie van de klant of in het privéaccount van de bouwer?
- **Modelprovider**: via wiens OpenAI- of Anthropic-organisatie lopen de calls, op welke rate limit tier, en wie kan het gebruik zien. Zit het account van de leverancier in het pad, dan is jouw klantdata door een contract gestroomd dat je nooit hebt getekend, en dat telt voor [de AVG-lezing van bedrijfsdata naar een modelprovider sturen](/blog/company-data-openai-gdpr-netherlands).
- **Dataopslag**: database, object storage, vector index. Door wie beheerd, waar geback-upt, vandaag door jou terug te zetten.
- **Code en CI**: eigendom van de repo, wie heeft admin, waar staan de deploy secrets, kan CI draaien zonder een token dat aan één persoonlijk account hangt.
- **Integraties**: OAuth-apps en webhooks die onder een persoonlijk developer-account staan geregistreerd zijn de meest voorkomende landmijn. De feature blijft werken tot dat account verdwijnt.
- **DNS en domeinen**: toegang bij de registrar, en wie om twee uur 's nachts een record kan wijzigen.

Roteer elke credential die je overneemt, en doe dat terwijl de vorige bouwer nog mail antwoordt. Een vriendelijk overdrachtsgesprek waarin je vraagt een OAuth-app over te zetten kost twintig minuten. Dezelfde taak nadat de relatie is bekoeld kost een maand of betekent de integratie opnieuw bouwen.

## Drie beslissingen van je voorganger die nu van jou zijn

Een overname is geen blanco pagina, en doen alsof dat wel zo is levert een build op die met zichzelf vecht. Drie beslissingen zijn genomen voordat je er was, en wie overneemt bezit ze, of hij het ermee eens is of niet.

**Het retrieval- en chunking-ontwerp.** Chunkgrootte, chunkgrenzen, metadata die bij ingest wordt meegegeven en het embeddingmodel zijn één beslissing, niet vier. Het embeddingmodel wisselen betekent het hele corpus opnieuw embedden en de index herbouwen, wat goedkoop is bij 2.000 documenten en een gepland project bij 400.000. Chunkgrenzen wijzigen maakt elke kwaliteitsmeting van vóór die wijziging ongeldig. Beslis dit in week één, want het wordt duurder met elke week die je erbovenop bouwt.

**Het orchestratieframework.** Heeft de vorige bouwer alles in een agentframework gewikkeld, dan erf je de control flow, de retry-semantiek en de debug-ergonomie daarvan. Migreren is een echt project, zoals iedereen weet die een werkende agent tussen frameworks heeft verhuisd. Het houden is vaak de juiste keuze. Het per ongeluk houden, omdat niemand het vroeg, is hoe je straks een productie-incident niet kunt uitleggen.

**De tenancy- en datagrens.** Of isolatie in het schema en de retrieval-filter is ontworpen, of later is toegevoegd als een WHERE-clausule die iemand moet onthouden, bepaalt hoeveel van het resterende werk veilig is. Isolatie achteraf inbouwen raakt ingest, retrieval, caching en logging in één keer, en het is precies [waar RAG-stacks werkelijk lekken](/blog/multi-tenant-ai-feature-data-leaks).

## Waarom een AI-project overnemen opnieuw geprijsd wordt en niet gehalveerd

Kopers verwachten dat de resterende 60% ook 60% van de oorspronkelijke offerte kost. Dat is zelden zo, om redenen die niets met opportunisme te maken hebben.

Discovery is nieuw werk. De eerste keer betaalde niemand ervoor, want er was niets te ontdekken. Ongedaan maken is ook werk: een half afgebouwde cachinglaag verwijderen duurt langer dan hem nooit schrijven, en je moet hem begrijpen voordat je hem veilig kunt weghalen. Ongeteste code staat op de balans als verplichting, niet als bezit, want elke regel die je houdt is een regel die je straks mag verdedigen als hij zich misdraagt. En het waardevolste dat de vorige bouwer produceerde was context, en die vertrok met hem en zit niet in de repo.

De eerlijke kadering: een overname is een volledige build met een andere eerste twee weken. Zes tot twaalf weken totaal, waarvan de eerste één tot twee weken naar inventarisatie, credentials en de drie beslissingen hierboven gaan. Er is wel een echt voordeel, en dat mag genoemd worden. De producteisen zijn geen gok meer. Iemand heeft de feature gezien, gebruikt en over concrete dingen geklaagd. Die feedback is duur om te kopen en jij kreeg hem gratis, en dat is ook precies de reden om nieuwe wensen die met de overname meekomen te prijzen [als wijziging en niet als inbegrepen](/blog/ai-feature-build-scope-creep).

## De test die doorgaan of herbouwen beslist

De meeste doorgaan-of-herbouwen-beslissingen worden genomen op basis van hoe de code eruitziet, en dat is een slecht signaal. Nette code kan onleverbaar zijn en lelijke code kan prima bruikbaar zijn. Wat het werkelijk beslist is reproduceerbaarheid zonder de auteur.

Drie poorten, in deze volgorde:

1. **Van schone clone naar lokaal draaiend binnen één werkdag**, terwijl je het zelf documenteert. Duurt het langer, dan herhalen die kosten zich voor elke toekomstige engineer.
2. **Een vaste inputset, twee keer gedraaid, gescoord.** Vijftig echte vragen met verwachte antwoorden is genoeg om te beginnen. Deze poort faalt op twee verschillende manieren: de kwaliteit is onacceptabel, of de code heeft geen naad waarmee je de pipeline zonder de UI kunt aanroepen.
3. **Verander één ding en kijk wat breekt.** Wissel het model of pas de prompt aan, draai de set opnieuw, en controleer of je het verschil kunt zien.

Die naad is het hele spel, en meestal is het een toevoeging van vijftig regels:

python
def answer(question: str, tenant_id: str) -> Answer:
    """De enige interface die een eval-harness nodig heeft."""
    docs = retrieve(question, tenant_id)
    return generate(question, docs)

for case in load_golden_set("eval/cases.jsonl"):
    result = answer(case.question, case.tenant_id)
    record(case.id, result, score(result, case.expected))

Kun je die functie niet tegen de overgenomen code schrijven omdat retrieval en generatie alleen binnen een request handler bestaan, dan heb je de echte bevinding van de overdrachtsaudit gevonden. Mijn regel: draait het systeem en kun je het binnen een week instrumenteren, dan ga je door. Draait het niet zonder de oorspronkelijke auteur, dan is de code geen bezit, en herbouw je de delen die je niet kunt reproduceren terwijl je het schema, de prompts, de evalcases en de duurbetaalde integratiekennis bewaart. Dat zijn doorgaans toch de dure artefacten.

## Lever een overdracht op die de volgende eigenaar kan gebruiken

De laatste fout is de build afronden zoals je voorganger het deed. Netjes afsluiten betekent accounts op naam van de klant vanaf dag één in plaats van overgezet aan het eind, een evalsuite die in CI draait, een runbook geschreven door iemand die er niet bij was toen het gebouwd werd, beslissingen vastgelegd met datum en reden, zichtbare kosten per feature, en een mens met een naam die er in maand vier eigenaar van is. Dat laatste punt is wat teams overslaan, en daarom verdient [de onderhoudsvraag een antwoord vóór de launch](/blog/ai-feature-maintenance-after-handover) en niet na het eerste incident.

Heb je een vastgelopen build in handen en twijfel je tussen afmaken en opnieuw beginnen, dan is de Full Build precies dit: zes tot twaalf weken met één senior engineer die het geheel van begin tot eind bezit, startend met de inventarisatie in plaats van met nieuwe features. De scope en onze werkwijze staan op de [servicespagina](/services), en wil je een recht-voor-de-raap oordeel over of die van jou het doorzetten waard is, [stuur hem op](/contact).
