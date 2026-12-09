---
title: "AI geheugen professionele dienstverlening: het nieuwe leaklek"
description: "AI geheugen professionele dienstverlening schrijft, niet leest, en breekt ethical walls. Zo bouw je scope keys, TTL's en een audit log die het dicht."
published: "2026-12-09"
tags: ["AI geheugen", "professionele dienstverlening", "GDPR verwijdering", "ethical wall", "RAG beveiliging"]
ogImage: "/images/blog/ai-memory-professional-services-firms/cover.jpg"
primaryService: "hardening"
---
Het AI geheugen dat professionele dienstverlening nu pilot, is niet hetzelfde systeem als de RAG-retrieval waar al een review op gedaan is, en het faalt op andere plekken. Retrieval leest. Geheugen schrijft. De security review die je documentindex goedkeurde, zei vrijwel zeker niets over de doorlopende gesprekssamenvatting die je assistent na elke sessie wegschrijft, of over het "cliëntprofiel" dat uit die samenvattingen wordt opgebouwd, of over het feit dat beide in een tabel staan die op gebruiker is gesleuteld, niet op dossier.

Dat verschil is precies waar de vraag landt als een partner hem eindelijk hardop stelt: kan dit ding mij iets vertellen over het dossier van een andere cliënt, en als een cliënt verwijdering eist, kunnen we dan aantonen dat het weg is. Beide vragen gaan over persistentie, niet over retrieval. En persistentie is het onderdeel dat de meeste pilots als laatste hebben toegevoegd, meestal omdat iemand klaagde dat de assistent context tussen sessies bleef vergeten.

Ik heb er genoeg bekeken om de vorm van het antwoord vooraf te kennen. Retrieval is doorgaans redelijk afgebakend, omdat het documentmanagementsysteem al rechten had en iemand die heeft doorgetrokken. Geheugen is afgebakend op wat handig was op het moment dat de feature live ging.

## Twee risico's onder één naam

RAG confidentiality risk is een probleem op het leespad: gegeven een vraag, welke chunks komen terug, en had de vragende gebruiker recht op elk daarvan. Dat is testbaar. Je kunt gebruikers opsommen, documenten opsommen, queries afvuren en vaststellen dat geen chunk een grens oversteekt. De algemene versie van die test beschrijf ik in [multi-tenant AI data isolatie](/blog/multi-tenant-ai-feature-data-leaks), en de fix is bijna altijd een filter binnen de vectorquery in plaats van erna.

Geheugen is een probleem op het schrijfpad, en dat maakt het op twee manieren erger. Ten eerste is de data afgeleid. Een samenvatting is geen document met een eigenaar en een ACL, het is nieuwe tekst die je systeem zelf heeft gemaakt, en niemand heeft er een classificatie aan gehangen. Ten tweede wordt geheugen één keer geschreven en vaak gelezen, in contexten die de schrijver nooit heeft gezien. De partner die vroeg naar een overnamekandidaat in dossier 2024-118 produceerde een geheugenrecord. Drie weken later brengt dezelfde assistent dat naar boven terwijl die partner stukken opstelt voor een andere cliënt die toevallig op hetzelfde object biedt.

Daar heeft geen model zich misdragen. Het retrievalfilter werkte. Het systeem deed exact waar geheugen voor is.

## Het AI geheugen dat professionele dienstverlening al draait

In de praktijk zit geheugen in drie of vier lagen, en kantoren kennen er meestal maar één van. Het is de moeite om het schema open te trekken en te kijken, want het antwoord is zelden wat het architectuurplaatje beweert.

![AI geheugen professionele dienstverlening: het nieuwe leaklek](/images/blog/ai-memory-professional-services-firms/1.jpg)

**Sessiesamenvattingen.** Een doorlopende samenvatting van het gesprek, gecomprimeerd als het context window volloopt en daarna in de volgende system prompt geïnjecteerd. Vaak opgeslagen als vrije tekst in de applicatiedatabase tegen een `conversation_id` en een `user_id`. Als sessies niet aan één dossier zijn vastgepind, en in de meeste pilots zijn ze dat niet omdat gebruikers halverwege een chat van onderwerp wisselen, kan één samenvatting feiten uit drie dossiers bevatten.

**Langetermijn-vectorgeheugen.** Geëxtraheerde feiten ("deze cliënt kiest liever een schikking dan een procedure", "de herstructurering van 2023 leverde een verliesverrekening op") die worden geëmbed en naar een vectorcollectie geschreven, zodat latere sessies ze semantisch kunnen ophalen. Dit is de laag die in misschien de helft van de systemen die ik heb bekeken helemaal geen ACL heeft. De embedding is afgeleid persoonsgegeven, met het oog niet leesbaar, en geïndexeerd op gelijkenis, wat betekent dat iemand die nooit toegang had tot de bron hem alsnog kan ophalen.

**Cliënt- en entiteitsprofielen.** Gestructureerde of half-gestructureerde records die in de tijd worden opgebouwd over een cliënt, een tegenpartij, een accountant, een toezichthouder. Die zijn vaak dossieroverstijgend by design, want dat is juist wat ze nuttig maakt. Voor een adviesbureau is dat een feature. Voor een kantoor met een geheimhoudingsplicht tussen tegengestelde cliënten is het een kanaal dat niemand heeft geregistreerd.

**Alles stroomafwaarts.** Traces in je observability-tool, prompt caches, de evalset die iemand uit echte transcripten heeft samengesteld, fine-tuning data en logs aan providerzijde. Elk daarvan is een kopie van vertrouwelijke cliënttekst die buiten het DMS leeft. Gebruik je een in de VS gehoste API, dan raakt die vraag aan wat ik uitwerkte in [mag je bedrijfsdata naar OpenAI sturen](/blog/company-data-openai-gdpr-netherlands): controleer of zero data retention daadwerkelijk aanstaat op jouw account, niet of het in theorie beschikbaar is.

## De Chinese wall waar een vectorstore nooit van heeft gehoord

Je DMS handhaaft need-to-know. iManage en NetDocuments doen dat goed: een afgeschermd dossier is onzichtbaar voor afgeschermde gebruikers, en de audit log bewijst het. Een ethical wall AI assistant is lastiger te bouwen, omdat de muur moet houden op data die de assistent zelf heeft verzonnen.

Neem het gewone verloop. Een senior medewerker werkt zes maanden aan dossier A. Het kantoor neemt dossier B aan, tegengesteld aan de cliënt van A, en schermt die medewerker af van A. Het DMS zet een vlag om en de documenten verdwijnen. Het geheugen van de assistent zet niets om. De geëxtraheerde feiten, de profielregels, de samenvattingen, ze resolven allemaal nog tegen die gebruiker. Is de geheugenstore gesleuteld op `user_id`, dan heeft de afscherming de assistent tot de meest betrouwbare manier gemaakt om materiaal op te halen dat de gebruiker niet meer mag zien.

Omgekeerd is het erger. Een partner met brede rechten genereert geheugenrecords uit dossiers door het hele kantoor. Is geheugen gedeeld op kantoor- of teamniveau (en teams willen dit vaak, daarom wordt de feature aangevraagd), dan leest een junior met smalle DMS-rechten een samenvatting die is geschreven uit documenten die hij nooit had kunnen openen. Retrieval was afgebakend. Geheugen heeft die afbakening weggewassen.

De fix is niet slim. Elk geheugenrecord draagt het dossier waarin het is geschreven en de identifiers van de brondocumenten waaruit het is afgeleid, leesacties worden gefilterd door dezelfde autorisatiecall die het DMS gebruikt, en er wordt nooit iets geschreven op een breder bereik dan de smalste bron waar het uit komt:
memory_record {
  id
  matter_id            # verplicht, geen nulls, geen "algemeen" bak
  source_doc_ids[]     # herkomst voor cascade delete
  written_by_user_id
  min_access_level     # overgenomen van het smalste brondocument
  content
  content_embedding
  expires_at           # verplicht, niet nullable
}

Dat `expires_at` niet nullable is, is het punt waar teams over gaan discussiëren. Het is ook het punt dat de volgende sectie overleefbaar maakt.

## Wat een verwijderverzoek doet met een systeem dat is gebouwd om te onthouden

Bij AI memory GDPR erasure stopt dit theoretisch te zijn. Een cliënt stapt op, beroept zich op artikel 17, of vraagt simpelweg om bevestiging dat zijn gegevens aan het eind van de opdracht zijn vernietigd. Je moet nu een vraag over afgeleide tekst beantwoorden.

De moeilijke gevallen, ongeveer in de volgorde waarin ze pijn gaan doen:

- **Samenvattingen zonder herkomst.** De samenvatting zegt dat de CFO van de cliënt in maart is vertrokken. Het brondocument is verwijderd. Het feit blijft bestaan, niet toe te wijzen, in een blob vrije tekst waarop je niet kunt filteren omdat niemand heeft vastgelegd waar het vandaan kwam.
- **Embeddings.** Je kunt de platte tekst verwijderen en de vector laten staan. Die is nog steeds een representatie van de data, en inversion-aanvallen op embeddings zijn goed genoeg dat ik ze niet als anoniem zou willen verdedigen tegenover de AP.
- **Soft deletes in de index.** De meeste ANN-indexen markeren vectoren als verwijderd en filteren ze op querytijd, in plaats van ze uit de graaf te halen. Operationeel is dat prima en als bewijs van verwijdering onvoldoende. Vector store data retention betekent dat je het compactiegedrag van je engine kent, weet of een rebuild nodig is, en weet wat je backups bewaren. Een snapshotbeleid van 30 dagen is 30 dagen vertraging op verwijdering die je moet documenteren.
- **Kopieën waarvan je vergat dat ze kopieën waren.** Traces, evalfixtures, prompt caches, de CSV die iemand exporteerde voor een kwaliteitsreview.

Er is ook een echt conflict dat benoemd moet worden. Een bewaarplicht uit de Wwft, of een beroepsplicht om het dossier te bewaren, strekt zich niet uit tot afgeleid assistentgeheugen. Het dossier bewaren is verplicht. De mening van de assistent over de cliënt bewaren is een keuze die je hebt gemaakt, en het is de keuze die moeilijk te verantwoorden valt als iemand vraagt waarom die er nog is. Mijn default is korte TTL's op geheugen, en het DMS het systeem van vastlegging laten zijn. Heeft de assistent een feit nodig, laat hem het feit dan uit het dossier ophalen.

## De conflictcheck die geheugen stilletjes overslaat

Conflictcontrole bij intake werkt omdat informatiestromen door dossierrecords worden geleid. Partijen worden ingevoerd, de database wordt gecheckt, en een partner beslist. De hele beheersmaatregel leunt erop dat er geen ongeregistreerd kanaal bestaat waarlangs de vertrouwelijke informatie van de ene cliënt bij iemand komt die tegen hem optreedt.

Geheugen is zo'n ongeregistreerd kanaal. Het verplaatst informatie tussen dossiers zonder dossierrecord, zonder intakeformulier, en zonder enig moment waarop een partner gevraagd wordt ernaar te kijken. De assistent treedt tegen niemand op, en dat is precies waarom niemand bedacht om er de check op te draaien.

Praktisch betekent dat: je hebt een audit log nodig die bij elke geheugenlees vastlegt welk record is gelezen, bij welk dossier de sessie hoorde, en welke gebruiker het vroeg. Niet voor monitoring. Voor de dag waarop een klacht binnenkomt en iemand moet reconstrueren wat de assistent tegen wie heeft gezegd. Kun je die log niet produceren, dan is je antwoord aan een deken of een tuchtcollege "wij denken dat het niet is gebeurd", en dat is geen antwoord.

## Vragen die dit naar boven halen voordat een cliënt het doet

Leg deze vragen in één sessie aan je team voor. Elke vraag heeft een feitelijk antwoord dat iemand vandaag kan opleveren.

- Welke tabellen en collecties bevatten door de assistent gegenereerde tekst, en wat is de scope key op elk daarvan?
- Zijn sessiesamenvattingen vastgepind op één dossier, en wat gebeurt er als een gebruiker halverwege van onderwerp wisselt?
- Als ik een document uit het DMS verwijder, wat verdwijnt dan stroomafwaarts, en hoe lang duurt dat?
- Kun je een query draaien die aantoont dat er geen enkel geheugenrecord voor cliënt X bestaat, over alle stores, inclusief backups en traces?
- Als een gebruiker van een dossier wordt afgeschermd, welk geheugen wordt dan onbereikbaar, en wie heeft dat geverifieerd?
- Staat er een maximale leeftijd op geheugenrecords, of leeft alles standaard eeuwig?
- Wat bewaart de provider, en hoe lang, onder het contract dat je daadwerkelijk hebt getekend?

## Wat je bouwt voordat geheugen een tweede cliënt raakt

Eerst scope keys, dan verwijdering, dan de tests die beide eerlijk houden. Canary-feiten zijn de goedkoopste maatregel met hoge waarde: plant een uniek, synthetisch feit in het geheugen van elke tenant en vuur daarna adversariële prompts af vanuit elke andere tenant die ernaar vragen. Die suite hoort naast je retrieval-evals, gemeten zoals de rest van je [RAG evaluatie metrics](/blog/rag-evaluation-metrics-production), en hij moet deploys blokkeren in plaats van in een notebook te leven dat iemand per kwartaal draait.

Dan de saaie artefacten die van een technische maatregel een verdedigbare maken: een regel in het verwerkingsregister voor elke geheugenstore, een DPIA die de afgeleide data daadwerkelijk beschrijft en niet alleen de documentindex, en bewaartermijnen die ergens staan waar een auditor ze kan lezen. Beïnvloedt de assistent professioneel advies, dan heb je ook transparantie- en logging-verplichtingen uit de EU AI Act in kaart te brengen, en de [checklist voor Nederlandse softwareteams](/blog/eu-ai-act-checklist-dutch-software-teams) laat zien in welke categorie je valt.

De volgorde telt zwaarder dan de volledigheid. Geheugen zonder TTL en zonder dossiersleutel, draaiend over twee cliënten, is een incident dat wacht tot iemand het opmerkt. Geheugen met een scope key, een cascade delete, een audit log en een leaksuite kun je op een normale roadmap verbeteren.

## Als geheugen al live staat

Het hardenen van een live geheugen- en retrievalsysteem is een traject van drie tot zes weken: evals inclusief leaksuites over dossiers heen, scope keys en toegangscontrole gekoppeld aan je DMS, bewaartermijnen en cascade delete met verificatie, audit logging, plus monitoring en prompt versioning zodat niets hiervan stil regresseert. Dat is het [Production Hardening](/services)-werk, en het is aanzienlijk goedkoper dan het gat ontdekken via een klacht over geheimhouding. Draait geheugen al over meer dan één cliëntdossier, [neem dan contact op](/contact) en we beginnen met wat jouw stores werkelijk bevatten.
