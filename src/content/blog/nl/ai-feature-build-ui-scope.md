---
title: "AI-feature UI scope: waarom 'frontend: 1 week' je duur komt staan"
description: "De ai-feature ui scope wordt vrijwel altijd verkeerd geprijsd als 1 frontendweek. Vijf fouten die dit kost na livegang, en hoe je ze vooraf vastlegt."
published: "2026-12-26"
tags: ["AI-feature UI scope", "productontwikkeling", "UX voor AI", "softwarearchitectuur", "scoping"]
ogImage: "/images/blog/ai-feature-build-ui-scope/cover.jpg"
primaryService: "ai-features"
---
De frontend is het goedkope deel van een AI-feature build. Die aanname zit onder vrijwel elke offerte die ik mag beoordelen, en hij klopt op één specifieke, dure manier niet: de **ai-feature ui scope**, oftewel alles wat de gebruiker ziet terwijl het model nadenkt, twijfelt of fout zit, staat nergens als eigen regel in de begroting. Drie leveranciers schrijven alle drie een variant van "modelintegratie en backend: 5 weken, retrieval en evals: 3 weken, infra en deploy: 2 weken, frontend: 1 week", en die laatste regel is geen schatting. Het is een placeholder voor beslissingen die nog niemand genomen heeft.

Die beslissingen zijn productlogica in een frontendjasje. Ze bepalen of je opgeleverde feature gebruikt wordt of rond week drie stilletjes verlaten, en dat is een andere uitkomst dan "het model presteert goed". Ik heb features overgenomen die elke eval haalden die ze kregen en toch kapot aanvoelden voor de mensen die ermee moesten werken, omdat de interface het model verward liet lijken terwijl het prima ging, en zelfverzekerd terwijl het gokte.

Hieronder staat het patroon dat ik blijf corrigeren: vijf fouten in hoe interfacestates gescopet worden, en wat elke fout kost als je hem na livegang ontdekt in plaats van vóór ondertekening.

## De ai-feature ui scope die je offerte stilzwijgend overslaat

Stel je drie leveranciers één vraag: welke hiervan heb je geprijsd, en waar staat het in de offerte. Streaming- en voortgangsstates. Een confidence- of herkomstsignaal. Feedbackcapture die ergens bruikbaars landt. Fout- en fallbackgedrag per faalklasse. Werk aan ervaren snelheid. Is het antwoord "dat zit in de frontendweek", dan heb je het gat gevonden. Is het antwoord "dat doet design", dan heb je een groter gat gevonden, want design kan geen confidencesignaal specificeren zonder te weten wat het model daadwerkelijk produceert.

Dit gebeurt niet uit luiheid. Engineers die een AI-build scopen zijn oprecht bezig met de moeilijke delen: retrievalkwaliteit, chunking, tool calling, kosten per request, de deploy. De interfacestates voelen als het stuk dat aan het eind komt, na het echte werk. Maar elk van de vijf states hieronder heeft een backendcontract nodig, en dus moet het in week één of twee besloten worden, niet in week negen. Tegen de tijd dat iemand het opmerkt, staat de API-vorm er al verkeerd voor, en betaal je voor een wijziging die gratis geweest zou zijn. Over de zeven lagen die een volledige build werkelijk bevat schreef ik eerder in [dit stuk over buildscope](/blog/full-ai-feature-build-scope-cost); dit is een close-up van de laag die wordt samengeperst tot één week.

## Fout één: streaming behandelen als een presentatiekeuze

In de offerte staat "chat-UI met streaming responses" en iedereen knikt, want streaming oogt als een renderdetail. Dat is het niet. Streaming is een belofte over wat er gebeurt met een half afgemaakt antwoord.

![AI-feature UI scope: waarom 'frontend: 1 week' je duur komt staan](/images/blog/ai-feature-build-ui-scope/1.jpg)

Beslis dit vóór de API geschreven wordt. Rendert de stream als platte tekst of als gestructureerde output die pas geparsed kan worden als hij sluit? Als het model markdown streamt met een tabel of een citatieblok, toont de UI twee seconden lang kapotte syntax, tenzij je op de juiste grens buffert. Wat gebeurt er als de verbinding wegvalt bij token 400 van de 900? Houdt de gebruiker een half antwoord zonder enige aanwijzing dat het half is, of wordt het geleegd? Kan hij generatie stoppen, en blijft dat gedeeltelijke antwoord dan in de conversatiehistorie staan die met de volgende beurt weer meegaat? Dat laatste is een correctheidsvraag, geen stylingvraag, en ik heb het multi-turn gesprekken stilletjes zien vergiftigen.

Dan is er nog het geval waarin niets streamt omdat er nog niets begonnen is. Retrieval, reranking en een tool call of twee kunnen seconden draaien voordat het eerste token bestaat. Een spinner over dat hele blok vertelt de gebruiker niets en leest als een hang. De echte stappen tonen ("1.200 beleidsdocumenten doorzocht", "4 bronnen gelezen") kost je een kanaal voor voortgangsevents vanuit de backend, en dat kanaal zit in de architectuur of het zit er niet in. Het er later bij bouwen betekent de request handler, het transport en de client aanraken. Streaming UI voor AI-output heeft daarnaast drie of vier bekende faalpatronen in productie, die ik doorliep in [het stuk over bevroren chats](/blog/llm-streaming-response-failures-production).

**De fix:** scope streaming als een backend-eventcontract plus een client-state machine, met de partial-failure- en cancelpaden uitgeschreven. In een build van zes tot twaalf weken is dat een paar dagen, geen middag.

## Fout twee: een confidencegetal opleveren dat niemand ontworpen heeft

De tweede fout is subtieler en schadelijker. Iemand besluit dat de feature "confidence moet tonen", de backend geeft een getal terug, en de UI rendert het als percentage of gekleurde badge. Nu heb je een claim opgeleverd die je niet kunt verdedigen.

Een score afgeleid van tokenwaarschijnlijkheden is geen kans dat het antwoord klopt. Retrieval-similarity is ook geen confidence. Zet je "87%" naast een antwoord, dan kalibreren gebruikers daar binnen een week op, en de eerste keer dat een antwoord van 87% botweg fout is, vertrouwen ze eerst het getal niet meer en daarna de feature. In mijn ervaring is het bruikbare signaal bijna nooit een getal. Het is herkomst: uit welke documenten dit komt, hoe recent die zijn, en of het systeem überhaupt iets relevants gevonden heeft. Een gebruiker die ziet dat het antwoord leunt op een beleids-PDF uit 2021 maakt een beter oordeel dan iemand die een badge leest.

De ontwerpvraag komt dus eerst: welke beslissing moet dit signaal de gebruiker helpen nemen? Daarna pas de backendvraag: wat kunnen we werkelijk produceren dat die beslissing ondersteunt? Citaties met hoverpreviews vragen om herkomst op chunkniveau die door de hele pipeline wordt meegedragen. Een state als "lage relevantie, lees met voorzichtigheid" vraagt om een drempelwaarde op de retrievalscore die iemand tegen echte queries heeft afgesteld. Een harde weigering als er niets relevants gevonden is, vraagt om een route die generatie volledig overslaat. Elk daarvan is een andere backendvorm, en daarom hoort dit bij de [architectuurbeslissingen die je als eerste neemt](/blog/ai-feature-architecture-decisions) en niet in de frontendweek.

**De fix:** kies het zwakste eerlijke signaal dat je kunt onderbouwen, toon het als herkomst in plaats van als score, en maak "ik heb hier geen goede bron voor" een volwaardige state in zowel de API als de UI.

## Fout drie: feedbackcapture doorschuiven naar later

Elk buildplan bevat "we verzamelen gebruikersfeedback en verbeteren de prompts". Vrijwel geen enkel plan bevat de interface die het vastlegt, het schema dat het opslaat, of het pad van opgeslagen feedback naar een evalset. Dus komt feedback binnen als Slack-berichten en supporttickets, maakt iemand een screenshot van een slecht antwoord, en kan drie weken later niemand het reproduceren omdat de promptversie, de opgehaalde chunks en de modelsnapshot nooit aan de output gekoppeld zijn.

Een duimpje omlaag is op zichzelf waardeloos. Een bruikbare variant legt het trace-ID vast, de promptversie, de opgehaalde context, het model met zijn parameters, en een korte reden die de gebruiker kiest uit een lijst die jij hebt geschreven op basis van de faalpatronen die je verwacht. Daarmee heb je iets dat je kunt afspelen. In productiebuilds behandel ik dit als de pipeline die de volgende evalronde voedt, want het gat tussen een groene evalsuite en echte gebruikersklachten is waar de meeste AI-features wegrotten. Over [precies dat gat](/blog/llm-eval-pass-rate-user-complaints-gap) schreef ik eerder, en de eerlijke versie is dat je het niet dicht krijgt zonder capture in de interface.

Dit is tegelijk het goedkoopste deel van een human in the loop UI om vroeg goed te doen, en het vervelendste om achteraf in te bouwen, omdat inbouwen achteraf betekent dat je tracecorrelatie toevoegt aan codepaden die nooit geïnstrumenteerd zijn.

**De fix:** één feedbackcomponent, een gestructureerde set redenen, een opslagschema met de volledige trace, en een vastgelegd pad van gemarkeerde outputs naar de evalset. Bouw het in dezelfde sprint als het eerste werkende antwoord, niet in de laatste.

## Fout vier: één foutstate voor vijf verschillende faalgevallen

"Er is iets misgegaan, probeer het opnieuw" is wat je krijgt als de interface elk falen als hetzelfde event behandelt. In productie zijn het totaal verschillende dingen, en het juiste gedrag richting de gebruiker verschilt per geval.

- **Rate limit of capaciteit op.** Retryable, vaak binnen seconden. De UI hoort te retryen met backoff en te melden dát hij retryt, niet te falen.
- **Provideruitval.** Niet retryable op dezelfde route. Heb je een fallbackmodel, dan krijgt de gebruiker een werkend antwoord, eventueel met een kwaliteitsnotitie. Heb je dat niet, zeg het dan ronduit en geef hem het niet-AI-pad.
- **Het model gaf onbruikbare structuur terug.** Je parser faalde. Eén stille reparatiepoging, daarna een duidelijke fout. Render nooit een half geparsed object.
- **Guardrail of weigering.** Het systeem heeft bewust geweigerd. "Er is een fout opgetreden" is hier een leugen die een supportticket oplevert.
- **Geen relevante bron gevonden.** Helemaal geen fout. Het is een legitiem antwoord waar de meeste interfaces geen state voor hebben.

Elk hiervan heeft eigen copy nodig, een eigen retrybeleid, en een beslissing of het naar een mens escaleert. Heeft je feature een overdrachtspad, dan is het moment van falen precies waar dat telt, en het verschil tussen goed en slecht geregeld is het verschil tussen een herstelde en een verloren interactie. De mechaniek daarvan behandelde ik in [het stuk over chatbotescalatie](/blog/ai-chatbot-escalation-human-handoff).

**De fix:** een faaltaxonomie die je met de klant afstemt, gekoppeld aan concrete UI-states en retrygedrag, opgeschreven tijdens het scopen. Dat kost een uur in een overleg en bespaart een week patchen na livegang.

## Fout vijf: optimaliseren op de seconden die je niet weg krijgt

Teams besteden weken aan het afknabbelen van p95-latency en nul uur aan hoe het wachten voelt. Allebei telt, en maar één ervan is goedkoop.

Een deel van de latency is structureel. Een RAG-antwoord over een fatsoenlijk corpus met een reranker en een frontier model komt niet in 300 milliseconden terug, en geen enkele hoeveelheid caching verandert dat voor een koude query. Wat je wél kunt veranderen is wanneer de gebruiker het eerste teken van leven ziet. Time to first token is het getal dat ervaren snelheid bepaalt, en het is meestal los van de totale duur te verbeteren: begin de bevestiging te streamen voordat retrieval klaar is, render opgehaalde bronnen zodra ze binnenkomen, laat de lopende tool call zien. De eigen invoer van de gebruiker direct optimistisch renderen kost niets en haalt het ergste dode moment uit de interactie weg.

De andere helft is plaatsing. Vier seconden wachten binnen een flow die de gebruiker bewust gestart heeft, leest heel anders dan vier seconden die een pagina blokkeren waarvan hij verwachtte dat hij gewoon laadde. Soms is de fix om het AI-werk volledig van het kritieke pad te halen en asynchroon te leveren, wat een architectuurbeslissing is vermomd als UX-keuze. Zoek voordat je iets optimaliseert eerst uit waar de tijd heen gaat; [een fatsoenlijke latency-audit](/blog/llm-latency-audit-production) verplaatst het probleem meestal.

## Waar dit landt in een scope van zes tot twaalf weken

Bij elkaar zijn de vijf states ongeveer één tot twee weken echt werk in een volledige build, verspreid over de planning in plaats van geparkeerd aan het eind. Het streamingcontract en de confidencebeslissing landen in de eerste twee weken omdat ze de API vormgeven. Feedbackcapture landt naast de eerste werkende output. De fouttaxonomie landt voordat de eerste echte gebruiker hem aanraakt. Ervaren snelheid landt zodra je metingen hebt waar je iets mee kunt.

Overgeslagen kost het meer dan dat, en niet in een rechte lijn. Je betaalt het in een retrofit die de request handler en de client raakt, in een evalset die je niet kunt bouwen omdat er niets is vastgelegd, in supporttickets veroorzaakt door één eerlijke weigering verkleed als fout, en in adoptiecijfers die eruitzien als een modelprobleem en dat niet zijn. Dat laatste is het dure falen, want teams reageren erop door van model te wisselen, en dat helpt niets.

Als je je drie offertes vergelijkt, is de vraag niet wie het modelwerk het goedkoopst geprijsd heeft. Het is wie van hen heeft opgeschreven wat de gebruiker ziet als het model traag, onzeker of fout is. Heeft niemand dat gedaan, laat het dan alle drie prijzen en kijk hoe het verschil tussen de offertes verschuift. Het scopingstuk over [een pilot die echt live gaat](/blog/ai-pilot-to-production-scoping) en de [vergelijking tussen bureau en freelancer](/blog/ai-feature-mvp-netherlands-build-options) benaderen hetzelfde probleem van de commerciële kant.

Een Full Build is zes tot twaalf weken waarin één senior engineer de AI-feature en het product eromheen end-to-end bezit, inclusief elke state hierboven in plaats van een generieke frontendregel. Heb je offertes op tafel en wil je weten wat de stilte erin je gaat kosten, dan staat de scope op de [servicespagina](/services) en bereik je me via de [contactpagina](/contact).
