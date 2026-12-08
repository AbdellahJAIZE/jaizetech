---
title: "AI boekingspilot scopen: eigendom en status vóór de prompt"
description: "AI boekingspilot scopen betekent eerst eigendoms- en toestandsbeslissingen vastleggen, niet conversatie-ontwerp, om dubbele boekingen te voorkomen."
published: "2026-12-08"
tags: ["AI boekingspilot", "scoping", "scheduling", "race conditions", "systeemarchitectuur"]
ogImage: "/images/blog/ai-booking-assistant-build-scoping/cover.jpg"
primaryService: "ai-features"
---
De gebruikelijke verklaring voor een boekingsagent die een slot dubbel boekt, is dat taalmodellen onvoorspelbaar zijn. In scheduling is die verklaring bijna altijd onjuist, en erin geloven kost geld: het stuurt het team richting prompt engineering terwijl het defect in het datamodel zit. Vrijwel elke fout die ik in een boekingspilot vind, was op papier te beslissen, maanden voordat iemand een tool call schreef. Sta je op het punt een contract te tekenen om er een te laten bouwen, dan is het goedkoopste uur van het hele project het uur waarin je een AI boekingspilot scopen behandelt als een set eigendoms- en toestandsbeslissingen in plaats van als een conversational feature.

De vier race conditions die een werkende boekingsdemo verbergt heb ik gecatalogiseerd in [de auditversie van dit verhaal](/blog/ai-booking-pilot-poc-audit). Wat me daarna opviel: geen van die vier had code nodig om gevonden te worden. Elke bevinding valt netjes samen met een vraag die een scopedocument niet had beantwoord, en elk antwoord is een alinea lang.

Dit is dus de lijst van vóór de bouw: de beslissingen die ik schriftelijk vastgelegd wil hebben voordat week één van een volledige build begint, want ze in week vijf nog verzetten betekent het schrijfpad herschrijven en alles hertesten wat eraan raakt.

## Die race conditions zijn scope-gaten in een AI-kostuum

Dubbel boeken is geen emergent gedrag. Het gebeurt omdat twee codepaden een agenda-event mochten aanmaken zonder gedeelde lock, en niemand opschreef welk pad gezaghebbend was. Dubbele boekingen uit een herhaalde tool call gebeuren omdat de write niet idempotent was, en idempotentie is een ontwerpeigenschap, niet iets dat je een model kunt instrueren. Een annulering die met een bevestiging racet, gebeurt omdat de boeking geen expliciete toestanden had, waardoor "geannuleerd" en "wordt bevestigd" nergens afdwingbaar elkaar uitsloten.

In geen van die zinnen komt het model voor. De agent is een uitstekende natuurlijke-taalvoorkant op een reserveringssysteem. Is dat reserveringssysteem eronder een agenda-API plus optimisme, dan legt de agent dat trouw en snel bloot, met veel meer gelijktijdigheid dan een receptie ooit produceerde.

Die herkadering telt ook commercieel. Booking AI race conditions die na livegang opduiken, worden onder incidentdruk gerepareerd, meestal met een mutex op één codepad terwijl de andere drie schrijvers doorgaan. Beslist tijdens de scoping kosten ze een pagina spec.

## Bepaal wie de agenda-write bezit voordat iemand een IDE opent

De eerste regel van een scheduling-spec hoort het system of record te benoemen, en dat is niet Google Calendar of Microsoft 365. Agenda-API's zijn goed in weergave, uitnodigingen en free/busy-reads. Het zijn geen reserveringssystemen, ze geven geen enkele garantie dat een tijdsrange exclusief is, en ze accepteren vrolijk vier overlappende events voor dezelfde behandelaar.

![AI boekingspilot scopen: eigendom en status vóór de prompt](/images/blog/ai-booking-assistant-build-scoping/1.jpg)

De calendar integration architecture die ik daarom in bijna elke build verdedig, heeft één vorm: je eigen database houdt de boekingen, de externe agenda is een projectie van die database, en sync loopt in één gedeclareerde richting met een reconciliatiejob voor drift. In Postgres is de constraint die het incident daadwerkelijk voorkomt een paar regels:

sql
ALTER TABLE bookings ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (
    resource_id WITH =,
    tstzrange(starts_at, ends_at) WITH &&
  ) WHERE (state IN ('held', 'confirmed'));

Met die constraint faalt het tweede gelijktijdige verzoek bij de database, in plaats van te slagen in de agenda. De taak van de agent wordt dan het netjes afhandelen van een afwijzing, en dat is een promptprobleem, en een oplosbaar probleem.

Het scopedocument heeft hier drie antwoorden nodig. Welke store gezaghebbend is. Wie de andere schrijvers zijn, met naam: receptie in Outlook, de telefoon van de behandelaar, de oude widget die nog op de site staat, elke two-way sync. En wat er gebeurt met een boeking die buiten de agent om ontstaat, want als de receptie direct in Outlook boekt en je database dat nooit te horen krijgt, beschermt je constraint een wereldbeeld dat al onjuist is. In die laatste vraag vind ik meestal twee verborgen weken werk, en precies daarom hoort hij in de scoping en niet in een change request.

## Tijdzones zijn een opslagbeslissing die je één keer neemt

Teams schuiven tijdzones meestal onder testen. Iemand zet "DST-gedrag controleren" op een QA-checklist en beschouwt het als gedekt. DST-bugs zijn geen testfouten, het zijn opslagfouten, en een test kan je alleen vertellen welke verkeerde beslissing je al hebt uitgerold.

Drie dingen gaan in het datamodel, en ze zijn niet uitwisselbaar:

- **Momenten in de tijd** sla je op als UTC-instant (`timestamptz`), altijd.
- **De zone van de resource** sla je op als IANA-naam, `Europe/Amsterdam`, niet als offset. Een offset als `+02:00` is een feit over één moment en verrot stil zodra de klok verschuift.
- **Herhaalregels en openingstijden** sla je op als lokale wandkloktijd plus de zone, nooit platgeslagen naar UTC. "Elke dinsdag 09:00 in Amsterdam" is een andere reeks dan "elke dinsdag 08:00 UTC", en die twee lopen twee keer per jaar uiteen.

Sla de zone van de klant daarnaast apart op, want een bevestiging die 14:00 zegt tegen iemand in Londen terwijl de afspraak 14:00 in Utrecht is, is een no-show waar je voor hebt betaald. En beslis in de scoping of de agent een zone uit het gesprek mag afleiden of moet vragen. Afleiden voelt prettig en gaat vaak genoeg mis dat ik bij betaalde afspraken de voorkeur geef aan een expliciete bevestiging van de zone in het bericht dat de klant ontvangt.

## De state machine komt vóór de prompt

Ik wil de levenscyclus van een boeking getekend hebben voordat iemand een system prompt schrijft, want de prompt is daar een gevolg van. Een werkbaar minimum:

`requested → held (TTL) → confirmed → completed`, met `cancelled` bereikbaar vanuit `held` en `confirmed`, en `no_show` alleen vanuit `confirmed`.

De hold met een expiry is het stuk dat de meeste pilots overslaan, en dat overslaan produceert fantoombeschikbaarheid. Een hold haalt het slot uit de omloop terwijl de klant antwoordt "ja, dinsdag 14:00 kan", en geeft het vrij na een vastgelegd venster, dat ik meestal tussen de vijf en vijftien minuten zet, afhankelijk van hoe omstreden de resource is. Zet dat getal in de spec. Het bepaalt zowel de gebruikerservaring als de belasting op je reconciliatiejob.

Specificeer vervolgens welke transities legaal zijn, wie elke transitie mag triggeren, en wat idempotent is. Verzetten verdient een eigen regel: het is óf een atomaire move binnen één transactie, óf een cancel plus een create, en die twee keuzes leveren verschillende audit trails op, ander restitutiegedrag en andere webhook-payloads stroomafwaarts. Later kiezen betekent elke integratie aanraken. Dit is dezelfde categorie beslissing als [de vier architectuurkeuzes die vooropgaan](/blog/ai-feature-architecture-decisions), toegepast op een domein waar gelijktijdigheid de hele moeilijkheid is.

## Waar het gezag van het model stopt, zwart op wit

Het model krijgt leesrechten op veel en schrijfrechten op heel weinig. In een boekingsbuild wil ik dat het tooloppervlak er ongeveer zo uitziet: `search_availability`, `place_hold`, `confirm_booking`, `cancel_booking`, `escalate_to_human`. Betaling capturen, kosten kwijtschelden, uitzonderingen op het annuleringsbeleid en overboeken staan niet op die lijst.

Beleid blijft deterministisch. Annuleert een klant 18 uur voor een slot en rekent het beleid binnen 24 uur 50%, dan berekent een policy-functie dat, en is het de taak van het model om het in gewone taal uit te leggen. Op het moment dat een LLM kan besluiten een bedrag kwijt te schelden, heb je een probabilistisch systeem gezag over geld gegeven, en de kosten daarvan ontdek je in een supportthread en niet op een dashboard.

Betalingen krijgen dezelfde behandeling, in de omgekeerde volgorde van wat intuïtief voelt: autoriseer de kaart, maak de boeking aan, capture pas nadat de boekings-write is geslaagd. Mislukt die write, void dan de autorisatie. Die ordening is één zin in een spec en het verschil tussen een restitutieproces en een nette mislukking.

## Wat de SOW in week één vastzet, en wat open blijft

Een ai feature SOW scope die hier bruikbaar is, is specifiek over de invarianten en bewust los over het oppervlak. Zet dit vast in week één:

- het system of record en de overlap-constraint
- de volledige lijst agenda-schrijvers en de syncrichting
- het tijdzone-opslagmodel
- de state machine, inclusief hold-TTL en verzet-semantiek
- de toollijst met schrijfrechten, en wat expliciet buiten bereik van het model valt
- faalsemantiek voor elke gedeeltelijke write (hold gelukt, agenda mislukt; betaling gecaptured, boeking mislukt)
- acceptatietests met gelijktijdige verzoeken om hetzelfde slot, niet alleen load over verschillende slots

Laat open: modelkeuze, promptformulering, via welke kanalen bevestigingen gaan, hoe FAQ-content wordt opgehaald, en het grootste deel van het conversatieontwerp. Die veranderen wekelijks zonder het schrijfpad te raken, dus ze vroeg bevriezen levert niets op en kost flexibiliteit. Verzamel je offertes bij meerdere bouwers, dan is [een spec die de invarianten benoemt](/blog/ai-feature-spec-template-vendor-quotes) ook de snelste manier om te zien welke leveranciers al eens een scheduling-systeem hebben opgeleverd. Wie dat heeft, gaat met je in discussie over je hold-TTL. Wie dat niet heeft, prijst de conversatielaag en zet de rest weg als integratie, en dat is precies het gat dat [de meeste AI-offertes onbeprijsd laten](/blog/full-ai-feature-build-scope-cost).

## Een AI boekingspilot scopen zodat de audit niets meer vindt

Een boekingsassistent die zo gebouwd is, is niet moeilijker te bouwen dan een die op hoop rust. Het is ongeveer dezelfde hoeveelheid code, anders geordend, zodat gelijktijdigheid wordt afgehandeld door een databaseconstraint en een state machine in plaats van door geluk en latere patches. Het verschil blijkt in maand drie, als de receptie weer in Outlook begint te boeken en er niets omvalt.

Een Full Build loopt zes tot twaalf weken en dekt exact dit: de beslissingen hierboven, daarna het agenda-schrijfpad, het tijdzonemodel, de bevestigings-state machine en de agent erbovenop, van begin tot eind in eigendom van één senior engineer. Heb je een nog niet ondertekend scopedocument voor een AI-scheduling-assistent liggen, dan is dit de week om het door te nemen. Op de [servicespagina](/services) staat de vorm van het traject, en je kunt me je conceptscope via [contact](/contact) sturen als je de beslissingen hierboven ertegen afgezet wilt zien voordat je tekent.
