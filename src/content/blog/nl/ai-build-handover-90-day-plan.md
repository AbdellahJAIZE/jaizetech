---
title: "AI-oplevering en onderhoud: zo overleeft het jouw leverancier"
description: "AI-oplevering en onderhoud vraagt een 90-dagen transitieplan met eigendomsoverdracht, eval-sets en runbooks, niet alleen een walkthrough-call."
published: "2026-12-12"
tags: ["AI-oplevering", "onderhoud", "AI-implementatie", "overdracht", "productie-AI"]
ogImage: "/images/blog/ai-build-handover-90-day-plan/cover.jpg"
primaryService: "ai-features"
---
Zo verloopt AI-oplevering en onderhoud in de praktijk bij de meeste builds. De engineer plant een call van 90 minuten, deelt zijn scherm, loopt de repo en de deploy-pipeline door, dropt een link naar een docsmap en neemt de laatste 20 minuten vragen. Iemand maakt een opname. De factuur gaat er de volgende dag uit. Ongeveer twee weken lang komt er af en toe nog een "kleine vraag" in het Slack-kanaal, daarna wordt het stil. Vier maanden later zit een interne developer die nooit bij die call was naar een retrieval-functie te kijken die niemand kan uitleggen, met een supportwachtrij die zegt dat de assistent "sinds vorige dinsdag raar doet".

Niets in die reeks is slecht gedaan. Het probleem is dat een transitie wordt samengeperst tot één gebeurtenis. Een build van zes tot twaalf weken levert een systeem op waarvan het gedrag afhangt van een prompt-registry, een eval-set, een retrieval-index, een modelversie die je niet beheert, en een reeks afwegingen die alleen in het hoofd van de bouwer bestaan. Dat draag je niet over in één call, net zoals je de bedrijfsvoering van een warehouse niet overdraagt door iemand de sleutels te geven.

Wat ik in plaats daarvan doe is een 90-dagen transitieplan met drie expliciete eigendomsoverdrachten en een vaste lijst artefacten die mij moeten overleven. Dat is het deel van het traject dat niemand in de SOW opschrijft, en het bepaalt of de build in maand zes nog draait.

## AI-oplevering en onderhoud is een capability-test, geen call

Een oplevering is klaar wanneer het ontvangende team het systeem kan bedienen zonder de persoon die het heeft geschreven. Dat is een capability-test, geen documentatietest, en het komt neer op vier dingen die hun engineer alleen moet kunnen:

- Een promptwijziging naar productie brengen en terugdraaien.
- Een slecht antwoord herleiden naar een specifieke stap: retrieval haalde de verkeerde chunk op, het model negeerde de instructie, de tool-call faalde, de context werd afgekapt.
- De kosten- en latencycijfers van gisteren ophalen en zeggen welk feature-pad ze veroorzaakte.
- Reageren op de drie waarschijnlijkste faalmodi, zonder ter plekke een proces te verzinnen.

Doe die walkthrough-call en test daarna die vier, en de meeste teams falen op minimaal twee. Niet omdat de documentatie dun is, maar omdat een deploy-script lezen niet hetzelfde is als gedeployed hebben. Over wat er op codeniveau in de [acceptatiecriteria van een AI-feature](/blog/ai-feature-definition-of-done) hoort, schreef ik eerder. De 90 dagen na die checklist gaan over het verplaatsen van de handen, niet van de bestanden.

## Dag 1 tot 30: de shadow-periode, en wie echt de pager draagt

Het woord "shadow" wordt bijna altijd omgekeerd gelezen. Teams nemen aan dat hun engineer een maand meekijkt met de bouwer. Het hoort precies andersom: hun engineer doet het werk vanaf dag één, en de bouwer kijkt mee, reviewt, en draagt nog steeds de pager als het om 23:00 misgaat. De verantwoordelijkheid blijft bij de leverancier; de handen gaan direct naar de klant.

![AI-oplevering en onderhoud: zo overleeft het jouw leverancier](/images/blog/ai-build-handover-90-day-plan/1.jpg)

Dat werkt alleen als één persoon met naam het systeem ontvangt. Geen team, geen "platform engineering". Eén engineer die aanspreekbaar is op het AI-pad, met een tweede als back-up. Builds die aan een groep worden overgedragen landen nergens, en de kennisoverdracht bij een AI-build is specifieker dan gewoon backendwerk: weten welke eval-cases dragend zijn, pik je niet op uit een Slack-kanaal.

Drie oefeningen in de eerste twee weken, uitgevoerd door hun engineer terwijl ik review in plaats van typ:

1. **Breng een promptwijziging live.** Pas een prompt aan, draai de eval-set, zie een regressie, fix die, promoveer naar staging, promoveer naar productie, draai terug. Het punt is de volledige loop inclusief de rollback, en die oefent vrijwel niemand. Staan je prompts niet onder versiebeheer met evals eraan vast, dan is [dat gat het eerste](/blog/prompt-versioning-regression-testing) dat je dicht.
2. **Sloop het doelbewust in staging.** Ik trek de credential van de vectordatabase in, of zet de embedding-config op een uitgefaseerde modelnaam, en zij diagnosticeren het uit de dashboards en de runbook. Twintig minuten echt debuggen leert meer dan de hele walkthrough.
3. **Leg één dag aan spend uit.** Open het kostenoverzicht, zoek de grootste post, vertel waarom dat de grootste post is. Teams die dit niet kunnen, ontdekken hun kostenstructuur tijdens de eerste piek.

Op dag 30 wordt de verschuiving formeel: hun engineer is eerste responder, ik ben escalatie. Zet die datum op papier. Transities zonder naam en datum gebeuren niet.

## Dag 31 tot 60: de ramp, en de bugs die alleen echt gebruik vindt

Hier komen de interessante storingen binnen, en het zijn vrijwel nooit die uit de eval-set. Echte gebruikers sturen input die je testverdeling nooit bevatte. In de Nederlandse markt betekent dat routinematig een vraag die Nederlands en Engels in één zin mengt, een geplakte mailthread met een signature en een disclaimer die langer is dan de vraag, of een foto van een document in plaats van de pdf. Sessies duren langer dan iemand getest heeft, dus het context window loopt vol en de oudste turns verdwijnen stil. Gelijktijdigheid raakt de rate limits van de provider op een tijdstip dat niemand voorspelde.

De tweede categorie is subtieler: de feature werkt, en mensen gebruiken hem op een manier die het ontwerp niet had voorzien. Een interne assistent gebouwd voor het opzoeken van beleid wordt ingezet om klantmails te concepten. De retrieval is prima. De toon is verkeerd, het hallucinatierisico ziet er volledig anders uit, en niemand heeft daar een besluit over genomen. Dat is een productgesprek, en het moet gebeuren terwijl de bouwer nog bereikbaar is.

Eigendom in dit venster: hun engineer schrijft, reviewt en merget de fixes. Ik ben beschikbaar op afgesproken uren, doorgaans twee vaste sessies per week plus async review van elke pull request die het AI-pad raakt. Geen on-call. Dat onderscheid is belangrijk, want een open Slack-kanaal zonder cadans is precies hoe post-handover support ongemerkt verandert in gratis consultancy waar niemand mee rekent.

Waar ik in dag 31 tot 60 het scherpst op let, is of fixes in de eval-set belanden. Een team dat een slecht antwoord repareert met een prompt-tweak en zonder nieuwe testcase, is begonnen aan de langzame terugval naar "het lijkt goed te gaan". Elke fix in dit venster hoort een case toe te voegen. Op dag 60 moet de eval-set gegroeid zijn uit echt verkeer, en die groei is het duidelijkste signaal dat de oplevering houdt.

## Dag 61 tot 90: steady state, en het onderhoudsbesluit dat je uitstelde

De laatste 30 dagen zijn niet technisch. Ze gaan over agenda en budget. Terugkerend werk aan een AI-feature in productie is reëel en grotendeels oninteressant: eval-onderhoud terwijl de inputverdeling schuift, dependency- en SDK-upgrades, deprecation-berichten van providers, regressies opnieuw draaien als een model [stil onder je wordt bijgewerkt](/blog/silent-model-updates-ai-feature), en zo nu en dan een [migratie van het embeddingmodel](/blog/embedding-model-deprecation-migration) die een volledige re-index forceert.

Mijn ervaring is dat één stabiele AI-feature in productie met één modelafhankelijkheid en een retrieval-laag ergens tussen een halve en twee dagen engineeringaandacht per maand vraagt, met scherpe pieken als een provider iets uitfaseert of het gebruik verdubbelt. Die marge is breed omdat het afhangt van verkeer en van hoeveel de feature aanraakt. De nuttige zet op dag 61 is je eigen getal meten over de voorgaande 60 dagen in plaats van het te schatten, en dan besluiten wie het draagt. De bezettingsopties en hun afwegingen behandel ik apart in het stuk over [wie eigenaar is in maand vier](/blog/ai-feature-maintenance-after-handover); het besluit hoort in dit venster, voordat de agenda van de bouwer dichtloopt.

Eén operationeel punt voor dezelfde week, en het raakt meer teams dan je zou willen: trek de toegang van de bouwer in en roteer elke credential die hij ooit heeft gezien, en verifieer daarna dat het systeem nog deployt en nog draait. Hier kom je erachter dat de productiepipeline authenticeert met de persoonlijke API-key van de leverancier, of dat de geplande re-index loopt vanaf een cronjob op een machine die niet van jou is.

## De vijf artefacten die het vertrek van de leverancier moeten overleven

Documentatie verrot. Deze vijf niet, omdat elk ervan uitvoerbaar is of een eigenaar met een naam heeft.

- **De eval-set, in CI, met historie.** Geen notebook. Een draaibare suite waarin elke case herleidbaar is naar de echte storing die hem veroorzaakte, zodat de volgende engineer weet welke asserties dragend zijn en welke wensdenken waren.
- **De prompt-registry met versies en goedkeuringen.** Elke productieprompt, welke eval-run hem vrijgaf, wie hem promoveerde en wanneer. Zonder dit is de eerste regressie na oplevering onverklaarbaar.
- **Een runbook per faalmodus, niet een generiek incidentdocument.** Provider-uitval, kostenpiek, retrieval die niets teruggeeft, output-schema dat breekt, latency die verdubbelt. Elk met de eerste drie dingen om te checken en de kill switch. De vorm die ik gebruik staat in [het AI-incidentrunbook](/blog/ai-incident-response-runbook).
- **Een kosten- en latencydashboard met een eigenaar en drempels.** Alerts die bij een persoon aankomen, toegerekend per feature-pad in plaats van één accounttotaal.
- **Een beslissingslog.** Waarom deze architectuur, wat is afgewezen en waarom, en wat bekend-fragiel is. Drie pagina's. Dit is het artefact dat een systeem wijzigbaar maakt in plaats van alleen draaiend, en het is het artefact dat de meeste builds volledig overslaan.

Een ontvangend team dat op dag één vier commando's kan draaien, staat er redelijk voor:

bash
make eval                      # volledige suite tegen de huidige promptversies
make eval-case ID=47           # één case, verbose, met opgehaalde chunks
make promote ENV=prod VERSION=prompt-2026-11-14
make rollback ENV=prod

## Wat "opgeleverd" moet betekenen in het contract, niet in de demo

De meeste SOW's definiëren oplevering als een deliverable van de bouwer: schone code, documentatie, een walkthrough. Aan elk daarvan kun je voldoen terwijl het ontvangende team nog volledig hulpeloos is. Schrijf de criteria in plaats daarvan als handelingen die de engineer van de klant uitvoert. Hun engineer met naam brengt zonder hulp een promptwijziging naar productie. Hun engineer lost een gesimuleerd incident op met de runbook. Hun engineer presenteert de kostenopbouw. Met datum, met iemand erbij, afgetekend.

Hang daar dan geld aan. Structureer je betaling rond [mijlpalen in plaats van de kalender](/blog/ai-feature-build-milestones-payment), dan houd je een serieuze laatste tranche vast tegen de capability-test op dag 30, niet tegen de productiedeploy. Dat verschuift de prikkel van "live zetten en weg" naar "zorgen dat zij het kunnen draaien", en dat is de enige versie van oplevering die het betalen waard is. Het dwingt het transitiewerk ook aan het begin in het scopegesprek, waar het thuishoort naast de [lagen die een volledige build echt bevat](/blog/full-ai-feature-build-scope-cost).

Een Full Build bij mij loopt zes tot twaalf weken en eindigt met schone code, documentatie en een walkthrough, plus het 90-dagen transitieplan hierboven zodat het systeem nog werkt als ik weg ben. Zit je midden in een build bij een leverancier zonder transitieplan, of ga je er net een scopen, dan beschrijft de [dienstenpagina](/services) hoe het traject is opgebouwd en kun je [contact opnemen](/contact) om door te nemen waar jouw oplevering nu staat.
