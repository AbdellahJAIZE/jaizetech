---
title: "PII-lekken AI output: waarom isolatietests ze nooit vangen"
description: "PII-lekken AI output ontstaan niet door cross-tenant bugs maar via context, geheugen, prompts en generatie. Zo filter en meld je ze onder de AVG."
published: "2026-12-12"
tags: ["PII-lekken", "AVG", "RAG", "datalekken", "AI-privacy"]
ogImage: "/images/blog/llm-output-pii-leakage-production/cover.jpg"
primaryService: "hardening"
---
Tenant-isolatietests bewijzen precies één ding: klant A kan de documenten van klant B niet ophalen. Ze zeggen niets over de vraag of het antwoord aan klant A een echte naam, een mobiel nummer of een woonadres bevatte dat niets op dat scherm te zoeken had. PII-lekken in AI output zijn een ander faalpatroon met andere ingangen, en ik blijf het vinden in systemen waarvan de isolatietestsuite volledig groen staat.

Het telefoontje komt meestal uit dezelfde hoek. Een gebruiker stuurt een screenshot door, of de FG draait tijdens een interne review haar eigen prompt, en een antwoord bevat persoonsgegevens over iemand met wie die gebruiker geen enkele relatie heeft. De eerste reflex van engineering is zoeken naar een cross-tenant bug, want dat is het lek waar iedereen een test voor heeft. Vier uur later blijken de tenant-filters te kloppen, was de vector-query correct gescoped, en kan niemand de output uitleggen.

Hieronder staat de pipeline-walk die ik in die situatie doe, in de volgorde waarin ik hem doe, plus wat de AVG daadwerkelijk van je vraagt zodra je weet wat er gebeurd is.

## Isolatie en PII-veiligheid zijn twee verschillende garanties

Multi-tenant isolatie beantwoordt een routeringsvraag. Gegeven een request van tenant X, komt elke byte context uit de partitie van tenant X. Je test dat met adversariële prompts, vervalste tenant-ID's, ontbrekende metadata-filters en een query die niets zou mogen opleveren. Ik heb eerder opgeschreven [waar je RAG-stack echt lekt over tenantgrenzen](/blog/multi-tenant-ai-feature-data-leaks), en dat werk is noodzakelijk.

PII-veiligheid beantwoordt een inhoudsvraag. Gegeven dat elke byte uit de juiste tenant kwam, zijn déze persoonsgegevens passend voor déze aanvrager, in dít antwoord. Een supportmedewerker bij tenant X die vraagt "wat hebben we deze klant beloofd" kan perfect geïsoleerd zijn en nog steeds een antwoord krijgen waarin de mailadressen van drie andere klanten staan, uit een ticketthread die nu eenmaal semantisch dichtbij lag. Juiste rijbaan, verkeerde passagier.

Het onderscheid doet ertoe omdat de fixes niet overlappen. Isolatie los je op met harde metadata-filters en een deny-by-default query-pad. PII die opduikt binnen de juiste grens los je op binnen de tenant, met redactie op contextniveau en rolbewuste retrieval. Teams die het eerste hebben opgeleverd gaan er vaak van uit dat het tweede er gratis bij zat.

## Waar PII-lekken in AI output daadwerkelijk beginnen

Er zijn vier ingangen, en ik check ze in deze volgorde, omdat dat ruwweg de frequentie is in mijn eigen incidentaantekeningen.

![PII-lekken AI output: waarom isolatietests ze nooit vangen](/images/blog/llm-output-pii-leakage-production/1.jpg)

**Opgehaalde context.** De dominante bron. Je knowledge base is gebouwd uit ticketexports, CRM-notities, contract-PDF's, Slack-archieven of mailthreads, en niemand heeft tijdens ingestie persoonsgegevens weggehaald omdat het plan was "het is toch intern". Dan doet de retriever gewoon zijn werk: hij vindt de drie semantisch dichtstbijzijnde chunks, en chunk twee is een e-mailsignature uit 2024 met een doorkiesnummer en een privéadres. Dit is klassieke RAG data leakage, en het is een ingestieprobleem dat zich voordoet als een outputprobleem.

**Gespreksgeheugen.** Een gebruiker plakt in turn drie een klantenlijst in om die te laten samenvatten. In turn negen, nadat een samenvattingsstap de historie heeft gecomprimeerd, zit er nog een residu van die namen in de context en plakt het model er één aan een volstrekt ander antwoord. Sessiegeheugen dat over gebruikers heen blijft bestaan (een gedeelde agent, een teamworkspace, een gecachete "assistant state") maakt hiervan een echte openbaarmaking tussen personen. Het is de moeite waard om te checken of de memory store werkelijk per gebruiker gekeyed is, of per workspace. Ik heb dat onderscheid in een refactor zien verdwijnen.

**De prompt zelf.** Few-shot voorbeelden zijn de plek waar echte PII zich in het volle licht verstopt, omdat iemand ze heeft gemaakt door een goede, echte uitwisseling uit productie te kopiëren. Het werkt prachtig, dus niemand komt er ooit nog aan. Nu wordt élk antwoord gegenereerd met de naam en het rekeningnummer van een echt persoon in de context, en het model zal dat af en toe herhalen, meestal als de vraag van de gebruiker zo vaag is dat het voorbeeld het sterkste signaal in de context is. Hetzelfde geldt voor system prompts met het mobiele nummer van een escalatiecontact. De verwante val zijn testfixtures: als je evalset een ruwe productie-export is, staat die data nu in CI-logs, in trace storage en in wat je eval-leverancier bewaart. Dat is een eigen compliance-probleem, en precies waarom ik pleit voor [synthetische testdata die je met opzet bouwt](/blog/ai-feature-build-test-data-gdpr) in plaats van een geschoonde export.

**Generatie.** Het model verzint een naam, een IBAN-achtige string of een mailadres dat exact op echte PII lijkt. Soms is het pure fabricatie. Soms is het gememoriseerd uit pretraining. Voor de datalek-beoordeling is dat verschil bij eerste blik niet zichtbaar voor je FG, en "het was gehallucineerd" is een bewering die je met de trace moet kunnen onderbouwen. Een antwoord dat een gebruiker met overtuiging iemands verzonnen telefoonnummer geeft, is tegelijk een hallucinatieprobleem en een gegevensbeschermingsprobleem.

## Het regex-filter pakt de PII die je al had bedacht

Vrijwel elk team komt uit op dezelfde eerste fix: een postprocessing-stap over het antwoord met patronen voor mailadressen, telefoonnummers, BSN, IBAN, postcodes. Deployen, ticket sluiten.

Patroonherkenning is echt goed in gestructureerde identificatoren. Een IBAN heeft een checksum. Een BSN heeft de 11-proef. Een Nederlandse postcode heeft een vaste vorm. Valideer die netjes en je pakt er bijna allemaal, met een heel lage false-positive rate. Houd die laag.

Wat regex niet kan, zijn namen, en namen zijn het grootste deel van je exposure. "Gesproken met de facilitair manager op de locatie Eindhoven, Jeroen, over de factuur" bevat persoonsgegevens en matcht geen enkel patroon dat je gaat schrijven. Een vrij-tekstadres als "boven de bakker op de Kerkstraat" ook niet. Functietitel plus werkgever plus plaats ook niet, en die combinatie is onder de AVG uitstekend in staat één persoon te identificeren. Effectieve PII redaction in een LLM-pipeline heeft een NER-laag nodig (een klein transformermodel getraind op Nederlandse en Engelse entiteiten, of de detectie-API van een provider) die naast de deterministische patronen loopt, en je moet de recall daarvan meten op je eigen corpus in plaats van een model card te vertrouwen. In mijn ervaring is het gat tussen de gerapporteerde recall van een leverancier en wat je haalt op echte Nederlandse bedrijfsdocumenten groot genoeg om je architectuur te veranderen.

Twee dingen om op te letten. Entiteitsdetectie die hoofdzakelijk op Engels is getraind presteert slechter op Nederlandse naamsmorfologie en op getranslitereerde namen, waardoor je missers juist terechtkomen bij de groep die er het meest reden toe heeft om te klagen. En een redactor die op hoge recall is afgesteld sloopt legitieme antwoorden, dus je over-redactie-rate hoort ook in je evals, naast [de weigeringsmetric die niemand bijhoudt](/blog/llm-over-refusal-production).

## Filter de context, niet het antwoord

Dit is het architectuurpunt dat de uitkomst echt verandert. Outputfiltering draait nadat de persoonsgegevens al naar de modelprovider zijn gestuurd, al naar je trace store zijn geschreven, en in een streaming UI al token voor token op het scherm van de gebruiker zijn gerenderd. Je schoont een kopie terwijl het origineel op vier andere plekken staat.

Draai detectie op de opgehaalde context voordat die de prompt in gaat:
query -> retrieve (tenant-scoped) -> PII-detectie + pseudonimiseer chunks
      -> rolgebaseerde policy-check -> prompt assembleren -> genereren
      -> output-check (regex + NER, alleen als assertie) -> stream

Pseudonimiseer consistent binnen het request: vervang "Jeroen de Wit" overal in de context door `[PERSON_1]`, zodat het model nog kan redeneren over wie wat deed, en laat daarna de placeholder in het antwoord staan of hydrateer hem alleen terug voor aanvragers wiens rol dat veld mag zien. Het model krijgt de echte waarde die het niet nodig heeft nooit binnen. De provider logt hem nooit. Of je hem überhaupt mág versturen is een aparte vraag, die ik heb uitgewerkt in [de praktische AVG-lezing over bedrijfsdata naar OpenAI](/blog/company-data-openai-gdpr-netherlands).

De check na generatie blijft, maar zijn rol verandert. Hij is niet langer de control. Hij is de assertie dat de control werkte, en elke keer dat hij afgaat heb je een gat stroomopwaarts gevonden. Alert erop, tel het, behandel elke hit als een incident met een root cause in plaats van als een geslaagde blokkade. Output filtering in productie-AI is een rookmelder, geen sprinkler.

## Wanneer het meldplichtig is, en wie dat om 02:00 beslist

Onder artikel 33 van de AVG heb je 72 uur vanaf het moment dat je bekend bent geworden met een inbreuk op persoonsgegevens om te melden bij de Autoriteit Persoonsgegevens, tenzij het onwaarschijnlijk is dat de inbreuk een risico oplevert voor de rechten en vrijheden van de betrokkenen. Artikel 34 voegt daar melding aan de betrokkenen zelf aan toe wanneer dat risico hoog is. Artikel 33 lid 5 verplicht je elke inbreuk intern te documenteren, inclusief degene waarvan je besluit dat ze niet meldplichtig zijn.

Het woord dat bijt is "bekend". Bekendheid is organisatorisch, niet individueel. De klok wacht niet tot het incidentkanaal het eens is over een severity-label. Een onverklaarde PII-response die een gebruiker op vrijdagavond meldt, is een kandidaat-datalek vanaf het moment dat iemand in je organisatie hem leest.

Dat betekent dat de beslissingen die uitmaken vóór het incident worden genomen:

- Wie classificeert een AI-outputopenbaarmaking, en wat is het escalatiepad buiten kantooruren. De engineer die dienst heeft moet meldplichtigheid nooit alleen beslissen.
- Kun je voor dat ene antwoord reconstrueren welke chunks zijn opgehaald, welke promptversie actief was, wat de detector teruggaf en welk model het heeft bediend. Zonder dat is het eerlijke antwoord op "wiens data is blootgesteld en hoe vaak" gewoon "dat weten we niet", en dat antwoord verandert een afweging doorgaans in een melding. De [laag met beslissingsrecords](/blog/ai-audit-trail-production-logging) is wat die beoordeling überhaupt mogelijk maakt.
- Kun je terugwaarts bevragen. Eén gelekt antwoord is een incident. De echte vraag is hoeveel andere gebruikers de afgelopen 90 dagen een vergelijkbaar antwoord kregen, en dat vraagt om het opnieuw doorspelen van historische queries langs je huidige detector.

Een gehallucineerde identificator die bij geen enkel echt persoon hoort is doorgaans geen datalek, maar je hebt de trace nodig om dat aan te tonen. "Het model heeft het verzonnen" is alleen een verdedigbaar standpunt als het onderbouwd is.

## Een week aan fixes, en wat een sprint vraagt

Wat een competent team in een week kan doen, ruwweg in deze volgorde:

1. Grep elke prompttemplate, few-shot blok en system message in de repo op echte persoonsgegevens en vervang die door synthetische equivalenten. Dit levert verrassend vaak iets op.
2. Voeg gevalideerde detectoren toe voor de gestructureerde identificatoren die in jouw domein meedoen (BSN met 11-proef, IBAN, e-mail, telefoon) en log elke hit zonder te blokkeren, zodat je je werkelijke base rate kent voordat je gedrag verandert.
3. Bevestig dat je gespreksgeheugen en elke response-cache per gebruiker gekeyed zijn, niet per workspace of per tenant.
4. Trek een sample van 200 echte productie-antwoorden en laat een mens de PII markeren. Je kunt dit niet prioriteren zonder te weten of je rate 0,2% of 6% is.
5. Schrijf het escalatiepad uit: wie wordt gebeld, wie classificeert, waar wordt het vastgelegd onder artikel 33 lid 5.

Wat niet in een week past: pseudonimisering op ingestiemoment over een bestaand corpus met consistente entiteitsmapping, een rolbewust retrieval-beleid, een op Nederlands afgestemde NER-laag met gemeten recall en over-redactie, een evalsuite met adversariële extractieprompts die in CI draait, en het traceschema waarmee je de vragen van de toezichthouder in uren beantwoordt in plaats van dagen. Dat is drie tot zes weken werk, en het meeste daarvan is leidingwerk, geen modellering.

Een Production Hardening-traject is waar ik die tweede lijst oppak: elk pad in kaart brengen dat persoonsgegevens naar het context window neemt, het filter vóór generatie en de assertie erna bouwen, en de evals en monitoring inrichten die de volgende vangen voordat een gebruiker dat doet. De vorm van dat werk staat op de [servicespagina](/services); heb je een output die je nog niet kunt uitleggen, [stuur me de trace en de vraag](/contact) en we beginnen daar.

## FAQ

**Is een LLM-antwoord met persoonsgegevens van een andere klant automatisch een datalek onder de AVG?**
Niet automatisch, maar het is een kandidaat-inbreuk die je moet beoordelen en documenteren. De toets in artikel 33 is of de ongeoorloofde openbaarmaking waarschijnlijk een risico oplevert voor de rechten en vrijheden van de betrokkenen. Eén interne gebruiker die het werkmailadres van een collega ziet weegt anders dan een klantgerichte assistent die gezondheids- of financiële gegevens prijsgeeft. In beide gevallen vraagt artikel 33 lid 5 om een interne registratie, en de 72-uursklok start wanneer je organisatie bekend wordt, niet wanneer de beoordeling klaar is.

**Kan ik niet simpelweg vertrouwen op de contentfilters van mijn LLM-provider?**
Nee. Safety-filters van providers richten zich op categorieën schadelijke content, niet op jouw definitie van persoonsgegevens in jouw jurisdictie. Ze weten niet dat de combinatie van werkgever, functietitel en plaats in jouw dataset één persoon identificeert, en ze hebben geen enkel zicht op welke velden jouw aanvrager mag zien. Rolbewust beleid moet je zelf implementeren.

**Verslechtert het pseudonimiseren van opgehaalde context de antwoordkwaliteit?**
Minder dan teams verwachten, mits de mapping binnen een request consistent is en de placeholders getypeerd zijn (`[PERSON_1]`, `[ORG_2]`, `[IBAN_1]`). Modellen gaan goed om met referentieel redeneren over placeholders. De kwaliteit zakt wanneer de redactor inconsistent is, zodat dezelfde persoon twee verschillende tokens wordt, of wanneer hij context wegstrijkt die het antwoord echt nodig had. Beide zijn meetbaar met een evalset voor en na.

**Hoe stel ik vast of PII in een output is opgehaald of gehallucineerd?**
Vergelijk de opgehaalde chunks van dat request met de outputstring, en zoek de waarde in je corpus. Komt hij in geen van beide voor, dan is hij gegenereerd. Dat vereist dat je per inference de document-ID's en chunk-hashes van de retrieval opslaat. Log je dat vandaag niet, dan is dat het nuttigste dat je vóór het volgende incident toevoegt, want zonder die gegevens kun je onder tijdsdruk een fabricatie niet van een openbaarmaking onderscheiden.
