---
title: "AI-incidentrunbook: wie belt wie als het model faalt"
description: "Een werkend AI incidentrunbook in één pagina: severity tiers met getallen, één naam met rollbackbevoegdheid en een postmortemveld voor variantie."
published: "2026-12-09"
tags: ["AI incidentrunbook", "productie-AI", "incident response", "LLM", "hardening"]
ogImage: "/images/blog/ai-incident-response-runbook/cover.jpg"
primaryService: "hardening"
---
---
title: "AI-incidentrunbook: wie wordt opgeroepen als het faalt"
description: "Een AI incidentrunbook in één pagina: severity tiers met getallen, één naam met rollbackbevoegdheid en een postmortemveld voor normale variantie."
published: 2026-12-09
tags: ["productie-AI", "incident response", "LLM", "hardening"]
ogImage: "/images/blog/ai-incident-response-runbook/cover.jpg"
primaryService: "hardening"
slug: "ai-incident-response-runbook"
---

Wie mag jouw AI-feature terugdraaien zonder eerst iemand te vragen? Als het antwoord langer dan een paar seconden duurt, heb je nog geen AI incidentrunbook. Je hebt een groepschat en wat goede bedoelingen.

Ik heb op zo'n call gezeten. De engineering lead wil fiat van product, want de feature staat bij klanten in beeld. Product wil eerst weten hoe erg het is voordat er iets wordt goedgekeurd. Degene die die ochtend de promptwijziging heeft gedaan, typt mee in de thread, heeft een goed vermoeden, en mag er niets mee. Vijfendertig minuten later raakt pas iemand een flag aan. Geen seconde van die vertraging was technisch.

Hieronder staat het minimale runbook dat ik met teams opschrijf tijdens hardeningwerk, in de volgorde waarin je het onder druk echt gebruikt: severity, bevoegdheid, triage, postmortem. Het is maximaal vier pagina's, en de waarde zit er bijna volledig in dat je het eens bent geworden vóór het alert afgaat in plaats van erna.

## Je severityladder gaat ervan uit dat een bug één oorzaak heeft

Klassieke incidentladders zijn gebouwd voor deterministische systemen. Sev1 betekent dat de dienst down is, Sev2 dat een belangrijke functie stuk is, en rollback betekent dat je de vorige container image uitrolt. Daaronder liggen twee aannames: het defect heeft één oorzaak, en het terugdraaien van de laatste deploy maakt het ongedaan.

AI-features breken beide. Hetzelfde symptoom, bijvoorbeeld supportantwoorden die met overtuiging verwijzen naar een beleidsregel die niet meer bestaat, kan komen van een promptwijziging, van een retrieval-index die opnieuw is opgebouwd tegen verouderde brondocumenten, van een provider die stil het model achter een alias verwisselt, of van gewone sampling-variantie die er altijd al zat en die je alleen nu opmerkt omdat een klant er een screenshot van maakte. Vier verschillende oorzaken, vier verschillende fixes, één identiek symptoom voor de gebruiker. Over de diagnosekant daarvan schreef ik eerder in [het eerste uur bij hallucinatie in productie](/blog/llm-hallucination-in-production). De runbooklaag ligt daarboven en bepaalt wie de diagnose doet en wat die persoon ondertussen mag veranderen.

Rollback is net zo meerduidig. Bij een LLM-feature kan "draai het terug" betekenen: terug naar de vorige promptversie, het model pinnen op een specifieke snapshot in plaats van de meebewegende alias, de index van gisteren terugzetten, de feature voor iedereen uitzetten, of terugvallen op een degraded pad dat het model volledig overslaat. Die hebben compleet verschillende blast radius. Een modelversie pinnen raakt de outputkwaliteit voor iedereen en kost niets aan beschikbaarheid. De feature flag omzetten raakt beschikbaarheid en kost niets aan kwaliteit. Als je runbook "rollback" zegt zonder te benoemen welke van deze vijf, pakt de on-call engineer de grootste hamer, want om 02:00 voelt dat het veiligst.

## Drie tiers voor een systeem dat soms bewust ongelijk heeft

De nuttige herformulering van ai incident severity levels is: tier op gevolg en omkeerbaarheid, niet op hoe fout het model zat. Een model dat ernaast zit, is een normale bedrijfstoestand. Een model dat ernaast zit op een plek waar die fout een onomkeerbaar neveneffect veroorzaakt, is het incident.

![AI-incidentrunbook: wie belt wie als het model faalt](/images/blog/ai-incident-response-runbook/1.jpg)

**Sev1, belt direct een mens, ook om 03:00.** Drie triggers, niet meer: de feature heeft een actie uitgevoerd die niet terug te draaien is (verzonden, afgeschreven, weggeschreven, verwijderd, ingediend), data stak een tenant- of gebruikersgrens over, of de feature is hard down voor iedereen zonder degraded pad. Let op dat slechte tekst op zichzelf nooit Sev1 is. Slechte tekst die naar een klant is gemaild wel.

**Sev2, binnen een uur opgepakt tijdens werktijd, geen nachtelijke oproep.** Kwaliteit onder een grens die je vooraf hebt gemeten. Kosten per request verdubbeld. P95-latency boven het getal in je contract. De feature is stuk voor één segment, één taal, één documenttype of één tenant. Hier leven de meeste echte AI-incidenten, en dit is ook de tier waar teams het vaakst geen alert voor hebben, omdat het signaal een online eval vraagt en niet een HTTP-statuscode.

**Sev3, een ticket, wekelijks in batch bekeken.** Losse slechte outputs. Eén gebruikersklacht. Een vermoeden van drift waar nog geen meting onder ligt. Sev3 bestaat zodat mensen stoppen met losse screenshots tot incident verheffen, want dat is de faalmodus die een on-call AI feature-rotatie sneller opbrandt dan welke echte outage ook.

De trigger per tier moet een getal zijn dat je van een dashboard afleest, geen bijvoeglijk naamwoord. "Kwaliteit is gedaald" is niet uitvoerbaar. "Parse failure rate op gestructureerde output boven 4% over een venster van vijftien minuten" veroorzaakt een oproep en vertelt je waar je moet kijken. Kun je je Sev2-triggers niet uitdrukken als drempels op signalen die je al verzamelt, dan zit het gat in je instrumentatie, en is [observability](/blog/llm-observability-production-monitoring) de voorwaarde voor de rest van dit document.

## Eén naam naast rollback, deze maand vastgelegd

Dit is het deel waar teams tegen in gaan en het deel dat de meeste tijd scheelt: llm rollback authority ligt bij één genoemde persoon per shift, met staande toestemming om een vooraf goedgekeurde lijst acties uit te voeren zonder iemand te raadplegen.

Schrijf die lijst expliciet op. Bij mij ziet hij er meestal ongeveer zo uit:

- Prompt terug naar de laatste versie die de evalsuite haalde. Geen goedkeuring nodig.
- Model pinnen op de laatste known-good snapshot-ID. Geen goedkeuring nodig.
- Vorige snapshot van de retrieval-index terugzetten. Geen goedkeuring nodig.
- Tools met schrijfrechten uitzetten en de leespaden live laten. Geen goedkeuring nodig.
- De hele feature uitzetten of naar het degraded pad routeren. Bij Sev1 geen goedkeuring nodig, meld het binnen vijftien minuten aan de escalatie-eigenaar.

Alles wat niet op die lijst staat, bijvoorbeeld een retrievaldrempel aanpassen, overstappen naar een andere provider, of een prompt vooruit bijwerken in plaats van terugdraaien, wacht op de escalatie-eigenaar. De grens zit er niet voor niets: de vooraf goedgekeurde acties zijn allemaal omkeerbaar en verkleinen allemaal de blast radius in plaats van die te vergroten. Een promptversie terugdraaien brengt je naar een toestand waarvan je evalcijfers hebt. Een prompt tijdens een incident met de hand bijschaven brengt je ergens waar nog nooit iemand heeft gemeten, en zo wordt een Sev2 om 03:40 een Sev1.

Twee praktische eisen maken dit echt. De rollbackacties moeten door één persoon binnen vijf minuten uit te voeren zijn, wat in de praktijk betekent dat prompts geversioneerde artifacts zijn in plaats van strings in een codebestand, dat modellen op snapshot gepind staan in plaats van op alias, en dat de feature flag al bestaat voor de launch. En de genoemde persoon heeft een genoemde back-up nodig, met de uren erbij. Staat je [promptversiebeheer](/blog/prompt-versioning-regression-testing) nog niet, dan is "draai de prompt terug" geen runbookstap maar een onderzoeksproject.

## De eerste tien minuten: model, data, prompt, infra

De triagechecklist stelt vier vragen in afnemende waarschijnlijkheid, en bestaat zodat de on-call engineer niet begint met de output van het model lezen en daarover theorieën vormen.

**Hebben wij iets gewijzigd?** Check de deploylog, de promptversielog en de index-buildlog over de laatste 24 uur. De meeste incidenten correleren met een wijziging van je eigen team binnen een dag. Valt er een wijziging in dat venster, draai eerst terug en onderzoek daarna.

**Heeft de provider iets gewijzigd?** Vergelijk de modelversie-string in je gelogde responses met die van vorige week. Resolve je een meebewegende alias, dan kun je zonder bericht gemigreerd zijn. [Stille modelupdates](/blog/silent-model-updates-ai-feature) leveren precies deze vorm van incident op. Kijk ook op de statuspagina, al staat die bij kwaliteitsverlies vrijwel altijd op groen.

**Is de inputverdeling veranderd?** Een nieuwe tenant onboard, een bulkimport van een documenttype dat niemand heeft getest, verkeer uit een locale waar de prompt nooit voor geschreven is, of een seizoensverschuiving in wat gebruikers vragen. Dit is de oorzaak waar mensen als laatste naar grijpen en als derde naar zouden moeten grijpen.

**Is het infrastructuur?** Afgewezen requests door rate limits, timeouts, queuediepte, een cache die een verouderde vorm begon te serveren. Is het symptoom latency of gedeeltelijk falen in plaats van onjuistheid, begin dan hier, en is je antwoord op een providerstoring nog steeds een retry loop, repareer dan [het failoverpad](/blog/llm-provider-outage-failover-strategy) los van dit runbook.

Dan één concrete stap die meer oplevert dan de rest samen: verzamel twintig echte falende inputs en speel ze terug tegen huidige productie, tegen de vorige promptversie en tegen het gepinde vorige model. Het patroon in die drie resultaatsets vertelt je aan welke knop je moet draaien. Falen alle drie identiek, dan kijk je helemaal niet naar een regressie en leef je dit gedrag vermoedelijk al sinds de launch.

## Het postmortemveld dat andere templates niet hebben

Een standaardtemplate vraagt om tijdlijn, impact, root cause en actiepunten. Een ai production postmortem heeft er één veld bij nodig, vóór root cause, met vier toegestane waarden:

- **Deterministisch defect.** Reproduceerbaar met een vaste input. Een parsingbug, een kapot filter, een afgekapte context.
- **Verschoven verdeling.** Het systeem gedraagt zich zoals ontworpen, maar de inputs zijn verschoven.
- **Wijziging bij de leverancier.** Het model of de API eronder is veranderd.
- **Binnen bekende variantie.** De output zat binnen het gedrag dat je evals al hadden vastgelegd. Er is niets stuk. Een gebruiker merkte iets op dat altijd al waar was.

Die laatste waarde is de ongemakkelijke, en precies daarom doet het veld ertoe. Zonder die optie krijgt elke slechte output een root cause die erbij verzonnen wordt, worden actiepunten op ruis geschreven, en besteedt het team een sprint aan het oplossen van iets dat nooit een defect was. Mét die optie sluit je af en toe een incident af met "verwachte variantie, geen codewijziging, we scherpen de communicatie naar klanten aan over wat deze feature garandeert", wat een legitieme uitkomst is en vaak de eerlijke.

Je kunt dat veld alleen gebruiken als je een gedocumenteerde variantieband uit een evalsuite hebt: op deze dataset, met deze prompt, met dit model zien we deze pass rate met deze spreiding. Zonder die baseline is elk antwoord een gok. "We kunnen niet vaststellen of dit een defect was of normale variantie" is zelf een bevinding en hoort bij de actiepunten. Het bijbehorende gesprek met klanten, over wat je durft te beloven voor een probabilistisch systeem, staat in [waarom 95% nauwkeurigheid onhoudbaar is](/blog/ai-feature-sla-clause).

## Eén incident, van alert tot postmortem

Een hypothetisch maar representatief verloop, om te laten zien hoe de stukken op elkaar passen. Stel dat een supportcopilot antwoorden opstelt en via een tool call restituties onder €50 mag uitvoeren.

09:20, een alert gaat af: het aantal aanroepen van de restitutietool over de laatste 30 minuten ligt ongeveer drie keer boven het weekgemiddelde. De feature voert een onomkeerbare actie uit, dus dit classificeert als Sev1 en belt de on-call engineer direct.

09:23, triage. De deploylog is 24 uur leeg. Promptversie negen dagen onveranderd. De modelversie-string in gelogde responses wijkt af van die van vorige donderdag. De index is vannacht opnieuw gebouwd, zoals elke nacht.

09:26, de vooraf goedgekeurde actie die de schade begrenst: zet de restitutietool met schrijfrechten uit, laat het opstellen live. Klanten krijgen nu een antwoord waarin een restitutie wordt voorgesteld en een agent klikt op de knop. Degraded, niet down. Geen overleg nodig, want het stond op de lijst.

09:40, replay. Twintig echte gesprekken van die ochtend, gedraaid tegen de gepinde vorige modelsnapshot, leveren twee restitutie-calls op. Tegen het huidige model elf. Zelfde prompt, zelfde opgehaalde context.

09:55, pin op de vorige snapshot, zet de tool weer aan achter een flag op 10%, kijk een uur mee, dan opschalen.

De postmortem schrijft zich vanzelf: wijziging bij de leverancier, geen deterministisch defect. Root cause is een providerupdate die het gewicht van een zachte instructie over restitutierecht heeft verschoven. Actiepunten: overal snapshots pinnen in plaats van aliassen, cases over restitutierecht toevoegen aan de evalsuite, en een harde check in code op bedrag en recht zodat het model voorstelt en de code beslist. Totale handen-aan-het-werk-tijd onder twee uur, bijna volledig doordat niemand over toestemming hoefde te onderhandelen.

## Het AI incidentrunbook dat je deze week opschrijft

Eén pagina, voor het volgende alert. Severitydefinities met numerieke triggers per tier, plus de expliciete regel dat slechte output alleen nooit Sev1 is. De genoemde persoon die deze maand rollbackbevoegdheid heeft, de back-up, en de uren. De lijst vooraf goedgekeurde acties, met per actie de blast radius in een paar woorden. De vier triagevragen in volgorde. Een link naar het replayscript, dat gecommit en door iedereen in de rotatie uitvoerbaar hoort te zijn. En de postmortemtemplate met het variantieveld erin.

Test het daarna één keer, bewust, op een rustige middag. Draai een promptversie in productie terug en klok hoe lang dat duurt. Kan de persoon in de rotatie niet elke vooraf goedgekeurde actie alleen binnen vijf minuten uitvoeren, dan is het runbook fictie, en is de fix engineeringwerk en geen documentatiewerk. Op dit punt ontdekken de meeste teams dat pinnen, versioneren en flaggen half af zijn, en dat is precies dezelfde punchlist die [een uitrolplan voor je AI-feature](/blog/ai-feature-rollout-plan) vanaf de andere kant oplevert.

Een opgeschreven runbook met severity tiers, benoemde bevoegdheid en een getest rollbackpad is een van de concrete artifacts die een Production Hardening-traject achterlaat, naast evals, monitoring, promptversiebeheer en de kosten- en latencycontroles die de drempels überhaupt meetbaar maken. Dat werk loopt drie tot zes weken, afhankelijk van hoeveel van het leidingwerk al staat. De scope staat op de [dienstenpagina](/services). Kwam uit jullie postmortem dat niemand wist wie "draai het terug" mocht zeggen, [neem dan contact op](/contact) en we kijken wat het kost om dat te sluiten voor het volgende incident.
