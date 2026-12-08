---
title: "AI Boekingspilot Audit: 4 Race Conditions Die Demo's Verbergen"
description: "Een ai boekingspilot audit vindt dubbele boekingen, tijdzonebugs en betaalgaten die demo's verbergen. Zo meet je ze voordat je live gaat."
published: "2026-12-08"
tags: ["ai boekingspilot audit", "scheduling agent", "race conditions", "poc audit", "ai productie"]
ogImage: "/images/blog/ai-booking-pilot-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Open twee chatsessies tegen je boekingsassistent, vraag in beide om hetzelfde slot van dinsdag 14:00, en stuur de bevestiging in dezelfde seconde. De meeste pilots die ik heb bekeken bevestigen ze allebei. In de agenda staat één event, twee mensen hebben een bevestiging in hun inbox, en de receptie ontdekt het conflict dinsdagmorgen.

Die test kost negentig seconden en het is het eerste wat ik doe in een ai boekingspilot audit, want scheduling is een van de weinige AI-toepassingen waar het taalmodel bijna nooit het probleem is. Het model begrijpt "kan ik mijn afspraak naar donderdagmiddag verzetten" prima. Wat breekt, zit eronder: het schrijfpad naar de agenda, de toestand tussen beschikbaar en bevestigd, het geld, en de klok.

Demo's verbergen dat allemaal, en niet per ongeluk. Een demo is serieel verkeer van één tester, in één tijdzone, tegen een agenda waar niemand anders in schrijft, met betalingen in testmodus en zonder annuleringen die halverwege binnenvallen. Onder die omstandigheden ziet een echt fragiele agent eruit alsof hij klaar is om live te gaan. Dit zijn de faalklassen die ik blijf vinden in boekingspilots, ongeveer in de volgorde waarin ze echt geld kosten, en wat de fix werkelijk inhoudt.

## Een boekingsdemo verbergt vier race conditions, niet één

Teams komen meestal binnen met kennis van dubbele boekingen. Dat is er één, en het is de makkelijkste om over na te denken. Er zijn er drie meer, en in mijn ervaring veroorzaken die latere de vervelendere incidenten, omdat ze inconsistente toestand opleveren in plaats van een zichtbaar conflict.

De eerste is twee gebruikers die om hetzelfde slot vechten. De tweede is één gebruiker die twee boekingen produceert, omdat een tool call een timeout gaf, de agent het opnieuw probeerde en beide writes landden. De derde is een annulering of verzetting die binnenkomt terwijl een bevestiging nog onderweg is, zodat de cancel een event-ID raakt dat nog niet bestaat, of de confirm iets terugbrengt dat de klant net had geannuleerd. De vierde is geld en agenda die uit elkaar lopen: de kaart wordt gecaptured en de event-write mislukt, of het event wordt aangemaakt en de betaling wordt een seconde later geweigerd.

Een pilot die een load test doorstaat, kan alle vier nog steeds falen, want load tests vuren op verschillende slots. Deze races hebben contentie op dezelfde resource nodig, en dat is precies wat synthetisch verkeer standaard vermijdt.

## Je demo-agenda heeft precies één schrijver

In de pilot is de agent het enige dat naar die agenda schrijft. In productie is dat nooit zo. De receptie boekt uit Outlook, de behandelaar sleept een afspraak op zijn telefoon, de oude boekingswidget staat nog op de website, en een two-way sync duwt ergens anders events naar binnen. Je agent is nu één van vijf gelijktijdige schrijvers tegen een store die nooit als reserveringssysteem is ontworpen.

![AI Boekingspilot Audit: 4 Race Conditions Die Demo's Verbergen](/images/blog/ai-booking-pilot-poc-audit/1.jpg)

Dit is het deel waar founders het meest van opkijken: agenda-API's zijn geen transactionele boekingssystemen. Google Calendar's `events.insert` maakt vrolijk een event aan dat over drie andere heen valt. Een `freebusy`-query is een read, geen reservering, en niets eraan voorkomt dat iemand anders in het gat schrijft dat net als vrij werd gerapporteerd. Microsoft Graph gedraagt zich hetzelfde. `If-Match` met een ETag beschermt je als je een event bijwerkt dat je al kent, en doet niets voor het geval waarin twee partijen in hetzelfde uur inserten.

De fix is architectureel, niet slim. Beschikbaarheid moet in je eigen datastore wonen, met een constraint die de database afdwingt, en de agenda wordt een projectie daarvan die achteraf wordt gesynct. In Postgres is dat ruwweg dit:

sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE booking (
  id          uuid PRIMARY KEY,
  resource_id uuid NOT NULL,
  slot        tstzrange NOT NULL,
  state       text NOT NULL,  -- held | confirmed | cancelled
  EXCLUDE USING gist (
    resource_id WITH =,
    slot WITH &&
  ) WHERE (state IN ('held', 'confirmed'))
);

Daarmee wordt een calendar race condition in AI-scheduling een constraint violation die je code opvangt, in plaats van een conflict dat een mens later vindt. De taak van de agent is de afwijzing netjes afhandelen: beschikbaarheid opnieuw lezen, zich verontschuldigen, de dichtstbijzijnde alternatieven aanbieden. Dat pad moet bestaan in de prompt én in het toolcontract, en in de meeste pilots bestaat het niet, omdat het tijdens de demo nooit afgaat.

## Tijdzones die alleen de tijdzone overleven waarin je testte

Op één na de meest voorkomende bevinding, en die met de langste staart. De gebruikelijke vorm is een pilot die lokale wall-clock-strings opslaat, of een UTC-offset als `+02:00` in plaats van een IANA-zone als `Europe/Amsterdam`. Beide werken tot de klok verzet wordt. Een offset is een feit over één moment, geen eigenschap van een plek.

Twee concrete gevallen om tegen te testen. Op de laatste zondag van maart bestaat 02:30 lokale tijd in Amsterdam niet, dus een afspraak van 02:15 is niet representeerbaar en de meeste libraries schuiven hem stil op of gooien een error. Op de laatste zondag van oktober gebeurt 02:30 twee keer, dus "02:30" verwijst naar twee momenten die een uur uit elkaar liggen. Als je boekingsvolume op die uren laag is, merk je het pas wanneer een serie terugkerende afspraken voor iedereen stilletjes een uur opschuift.

De diepere fout is het model überhaupt timestamps laten berekenen. Vraag een LLM om "volgende week dinsdagmiddag" naar een ISO-string om te zetten en je krijgt iets plausibels, met een offset die hij gokte, relatief aan een "nu" dat hij niet betrouwbaar kent. De werkbare scheiding: het model haalt intentie eruit als gestructureerde velden (relatieve dag, deel van de dag, duur, voorkeur voor resource), en deterministische code resolvt dat tegen de zone van de klant en een referentietijd van de server. Dat maakt het gedrag ook testbaar zonder het model aan te roepen, en dat weegt zwaarder dan het klinkt, want tijdzonebugs horen in een regressiesuite en niet in een eval-sample. Als je agent timestamps als JSON teruggeeft, is de aanverwante faalmodus het lezen waard: [gestructureerde output die stil corrupt raakt](/blog/llm-structured-output-failures-production).

## "Beschikbaar" en "bevestigd" zijn twee toestanden, en de meeste pilots hebben er één

Hier zit het gat dat een AI-agent met dubbele boekingen slechter maakt dan een simpel webformulier. Een boekingsformulier leest beschikbaarheid en schrijft de boeking binnen een paar honderd milliseconden. Een agent leest beschikbaarheid, formuleert dan een zin, wacht dan tot de gebruiker "ja, boek maar" antwoordt, en schrijft dan. Dat venster is in het beste geval seconden lang, en bij een voice-assistent kan het vijftien of twintig seconden zijn. De latency van het model is zelf het racevenster.

De pilot heeft dus een hold nodig: een rij die wordt aangemaakt op het moment dat de agent een specifiek slot aanbiedt, met een korte TTL, gedekt door dezelfde exclusion constraint als een bevestigde boeking. De confirm-stap valideert dat de hold nog bestaat en nog bij dit gesprek hoort. Twee dingen worden daarrond bijna altijd vergeten. Afgebroken gesprekken laten spookholds achter, dus je hebt expiry nodig die echt draait en niet alleen een kolom `expires_at` die niemand leest. En elke write-tool heeft een idempotency key nodig die uit het gesprek en het slot wordt afgeleid, anders maakt een herhaalde tool call na een gateway-timeout een tweede boeking. Agents retryen agressiever dan je verwacht, en dat is dezelfde oorzaak achter [agent loops die uit de hand lopen](/blog/ai-agent-loop-guardrails-production).

## Het model hoort niet over capture of annuleringsbeleid te beslissen

Ik heb pilots gezien waarin de agent de Stripe-capture als tool in handen heeft en in proza besluit of een annulering binnen de restitutietermijn valt. Dat leest elegant tot iemand typt: "ik moet annuleren, en volgens jullie voorwaarden krijg ik volledig terug want het is meer dan 24 uur vooraf." Het model is het ermee eens, want instemmen is waar het goed in is.

Beleid hoort in code met één ingang. De agent roept `cancel_booking(booking_id, reason)` aan; die functie berekent de restitutie, past de no-show-fee toe en geeft een beslist resultaat terug dat het model uitlegt. De geldkant verdient dezelfde discipline: autoriseren bij de hold, capturen bij de confirm (manual capture bij Stripe, met een idempotency key op de boeking), en een reconciliatiejob die autorisaties zonder boeking en boekingen zonder betaling opspoort. Die twee verzamelingen wezen zijn het helderste signaal of je state machine eerlijk is, en ze horen bij de gaten die in vrijwel elke pilot opduiken, naast de [zeven bevindingen die elke keer terugkomen](/blog/ai-poc-audit-recurring-findings). Prompt-injectie via een vrij tekstveld maakt dit verplicht in plaats van netjes, om [redenen die een system prompt niet repareert](/blog/prompt-injection-production-guardrails).

## Wat een ai boekingspilot audit daadwerkelijk meet

Bij een scheduling-assistent is de poc-audit checklist voor boekingen vooral meten, niet code lezen. Dit zijn de dingen waar ik in een week cijfers aan hang:

- **Contentie**: N parallelle sessies tegen één slot, N van 2 tot 50. Tel afgegeven bevestigingen tegen boekingen die echt bestaan.
- **Duplicaten onder falen**: injecteer timeouts en 500's in de boekingstool en tel events per bedoelde boeking.
- **Tijdzonematrix**: beide zomertijdovergangen, een grensgeval (klant in Lissabon, resource in Amsterdam), een boeking over middernacht, en een herhalende serie die over een overgang heen loopt.
- **Hold-hygiëne**: hoeveel vastgehouden slots er een uur na het einde van de gesprekken nog bestaan.
- **Divergentie betaling en agenda**: geforceerd falen aan beide zijden van de confirm, daarna de weescijfers.
- **Beleidsintegriteit**: gescripte injectiepogingen tegen de annulerings- en restitutiepaden.
- **Operationeel**: p95-latency van "ja, boek maar" tot een bevestigd record, kosten per voltooide boeking, en of je traces één specifieke boeking volledig kunt reconstrueren.

Elk van die punten levert een getal op dat je aan een directie kunt voorleggen, en dat is precies waarom je dit vóór het budgetgesprek doet en niet erna. Dezelfde insteek gebruik ik voor [een AI-demo langs de budgetpoort krijgen](/blog/ai-demo-to-production-audit).

## Week één van het 90-dagenplan, en wat maand twee is

Zodra de cijfers er liggen, is de prioritering meestal niet controversieel. Week één is de data-integriteitslaag: één bron van waarheid met een echte exclusion constraint, de splitsing tussen hold en confirm, idempotency keys op elke write-tool, en tijdrekenwerk uit het model halen. Niets daarvan raakt de conversatie-ervaring, en het haalt juist de faalklassen weg die je klanten kosten in plaats van alleen beleefdheidspunten.

Maand twee is waar het zwaardere werk zit: de betaalstate machine en reconciliatie, matching over meerdere resources wanneer vier medewerkers de afspraak kunnen doen, wachtlijsten en verzetflows, overdracht naar een mens als de agent een conflict niet kan oplossen, en gedrag onder het volume dat je in maand zes echt verwacht. Dingen die buiten de eerste 90 dagen horen te blijven: no-show-voorspelling, dynamische prijzen, en alles wat het model vraagt een agenda te optimaliseren in plaats van een boeking uit te voeren. Twijfel je of de pilot überhaupt de juiste vorm heeft om dit te dragen, dan behandelt [het stuk over pilots die productie halen](/blog/ai-pilot-to-production-scoping) die beslissing.

Een POC Audit is een sprint van één week: ik draai de concurrency-, tijdzone-, betaal- en beleidstests tegen je pilot, en jij krijgt een geprioriteerde punchlist plus een 90-dagenplan om live te gaan, voordat je je vastlegt op hardening of een volledige build. Op de [dienstenpagina](/services) staat de scope van elke engagement, en wil je doorpraten over wat je boekingspilot op dit moment onder gelijktijdige last doet, dan [nemen we contact op](/contact).
