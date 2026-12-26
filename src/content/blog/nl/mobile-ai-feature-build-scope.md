---
title: "Mobiele AI-feature bouwen: 5 fouten die het budget verdubbelen"
description: "Wie mobiele ai-feature bouwen prijst als een webproject mist review, streaming, offline-gedrag en een testmatrix. Dit kost het echt."
published: "2026-12-26"
tags: ["mobiele AI-feature", "app-ontwikkeling", "on-device AI", "appreview", "productengineering"]
ogImage: "/images/blog/mobile-ai-feature-build-scope/cover.jpg"
primaryService: "ai-features"
---
Een web-AI-feature draai je terug in de tijd die een revert plus deploy kost. Een mobiele feature draai je helemaal niet terug. Die wordt gefixt, opnieuw ingediend, opnieuw beoordeeld, en daarna geïnstalleerd door gebruikers die hun apps updaten wanneer het ze toevallig uitkomt. Dat verschil in release-fysica is precies de reden dat **mobiele ai-feature bouwen** zelden kost wat de web-vormige offerte in je inbox beweert.

De meeste offertes die ik mag natrekken prijzen een inference-endpoint, een promptlaag, wat retrieval en een chatpaneel. Alle vier echt werk. Geen van vier is het werk dat een mobiele build anders maakt. De vijf beslissingen die het getal werkelijk bewegen zijn onzichtbaar in een demo, want een demo draait op één toestel, op kantoorwifi, in een build die niemand ergens heeft ingediend.

Hieronder de vijf fouten die ik blijf vinden in mobiele AI-scopes, en wat er in plaats daarvan in de scope hoort.

## Fout één: appreview behandelen als een deploystap

Teams scopen review als formaliteit aan het eind. Indiendatum prikken, paar dagen buffer, door. Dan komt de feature die elke eval haalde afgewezen terug, en de reden heeft niets met antwoordkwaliteit te maken.

De twee patronen die ik het vaakst zie zijn allebei structureel. Apple's regels voor user-generated content (richtlijn 1.2) verwachten een filtermechanisme, een manier voor gebruikers om aanstootgevende inhoud te melden, een manier om misbruikers te blokkeren, en een gepubliceerd contactpad. Een open AI-chatoppervlak in jouw app is een UGC-oppervlak, of je het zo ziet of niet. Het generative AI-beleid van Google Play vraagt om in-app melden van aanstootgevende AI-output plus bewijs dat je het ding safety-getest hebt. Het derde patroon is metadata: een leeftijdsclassificatie ingevuld alsof de app geen chat bevat, of marketingtekst die meer belooft dan het model waarmaakt.

De fix is goedkoop in week één en duur in week zes. Zet een meldknop, een blokkeerpad, een gelogde moderatiewachtrij en een herziene leeftijdsclassificatie als benoemde deliverables in de scope, niet als afwerking. Reken ook minimaal één afwijzing in de planning, want de kosten van een afwijzing zijn niet de fix. Het is de tweede reviewcyclus plus het gat voordat gebruikers de update daadwerkelijk installeren.

## Mobiele ai-feature bouwen voegt vijf posten toe die een webofferte niet kent

Een webofferte prijst de serverkant plus één client. Een mobiele offerte prijst de serverkant plus twee clients die het onderling oneens zijn, plus een releaseproces dat je niet beheerst, plus een toestelpopulatie die vijf jaar hardware beslaat.

![Mobiele AI-feature bouwen: 5 fouten die het budget verdubbelen](/images/blog/mobile-ai-feature-build-scope/1.jpg)

Concreet bestaan deze regels in een mobiele scope en hebben ze geen webequivalent: een beslissing over inference-plaatsing met een gemeten benchmark eronder, een native streaming-implementatie per platform, offline- en reconnectgedrag, compliance-oppervlakken voor storereview, en een testmatrix van toestellen maal OS-versies maal netwerkcondities. Staat er in jouw offerte één UI-getal zonder uitsplitsing, dan heb je hetzelfde gat in handen als beschreven in [AI-feature UI scope](/blog/ai-feature-build-ui-scope), maal twee platformen.

## Fout twee: on-device of API kiezen op basis van een slide in plaats van een meting

Het on-device-gesprek wordt meestal op de verkeerde hoogte gevoerd. Iemand heeft iets gelezen over Apple's Foundation Models-framework of Gemini Nano via ML Kit, iemand anders zegt privacy, en de beslissing valt op gevoel voordat er één token door een echt toestel is gegaan.

On-device inference is oprecht aantrekkelijk voor de juiste taak: classificatie, extractie, korte herschrijvingen, intentrouting, alles waar een model van grofweg 3B parameters volstaat en de winst zit in geen netwerkronde en geen kosten per request. Het stopt met aantrekkelijk zijn zodra je actuele data nodig hebt, lange context, of redeneerkwaliteit die je gebruikers gaan vergelijken met welke chatbot ze vanochtend ook gebruikten. Batterij is het deel dat niemand controleert. Aanhoudende on-device generatie belast de neural engine en het scherm tegelijk, en de eerlijke manier om te weten wat dat kost is meten: draai een paar honderd inferences op een middenklassetoestel dat je echt ondersteunt, met de energy gauge van Xcode of Battery Historian van Android eraan, en kijk naar thermal throttling na het tiende opeenvolgende request in plaats van het eerste.

Mijn standaard voor een consumentenfeature is hybride, en de verdeling moet vóór week één vastliggen: on-device voor het goedkope, private, altijd beschikbare pad, API voor het pad waar kwaliteit het product is. Die verdeling bepaalt vervolgens je caching, je kostenmodel en je offlineverhaal, en dat is precies waarom je in week zes alles stroomafwaarts opnieuw aan het prijzen bent. Specifiek over **on-device ai latency mobile**: neem het cijfer van een leverancier niet aan. Vraag welk toestel, welke OS-versie, welke promptlengte, en of het de eerste inference was of de vijftigste.

## Fout drie: de webcomponent voor streaming overzetten

Streaming is waar ik de meest zelfverzekerde onderschattingen zie. De webapp heeft al tokenstreaming over server-sent events, dus de mobiele regel wordt geprijsd als een port. Het is geen port, want er zijn drie dingen anders op een telefoon.

Het transport is anders. `EventSource` bestaat op geen van beide platformen native, dus je implementeert SSE over `URLSession.bytes` op iOS en OkHttp op Android, inclusief je eigen reconnect- en resume-semantiek. De renderloop is anders: token voor token appenden aan een SwiftUI `Text` of een Compose-tekstnode triggert een volledige re-layout per update, en bij een lang antwoord met markdown is dat zichtbare jank op alles behalve een vlaggenschip. Tokens batchen in frames van ongeveer 50 milliseconden lost het grotendeels op, en niemand begroot het ontdekken daarvan. De lifecycle is anders, en dat is degene die echt weken kost: zodra de gebruiker de app naar de achtergrond stuurt of midden in een antwoord wordt gebeld, sterft de verbinding, en jij beslist of het deelantwoord verloren gaat, hervat wordt, of serverside wordt afgemaakt en bij terugkeer opgehaald.

Die laatste keuze is architectuur, geen UI. Een **streaming ui mobile ai**-implementatie die backgrounding overleeft betekent meestal dat de server de generatie bezit, persisteert, en dat de client erop abonneert. Veel van de faalmodi die ik beschreef in [LLM streaming productie](/blog/llm-streaming-response-failures-production) komen op mobiel twee keer zo vaak voor, simpelweg omdat een telefoon continu van netwerk en procestoestand wisselt.

## Fout vier: uitgaan van het netwerk

Een webdemo heeft nooit een lift, een trein door Zeeland of een hotelportal hoeven overleven. Een telefoon woont daar. De scopevraag is niet "ondersteunen we offline" maar "wat doet elk oppervlak op elk degradatieniveau".

Schrijf de niveaus uit. Volledige connectiviteit. Traag maar werkend, waar je p95 van 8 seconden een annuleerknop nodig heeft en een voortgangsstatus die niet liegt. Wisselend, waar een request onderweg is als de radio wegvalt. Volledig offline, waar de feature verdwijnt, degradeert naar gecachete inhoud, of in de wachtrij gaat. Een **offline ai feature mobile app** die requests queuet heeft idempotentiesleutels nodig, anders stuurt de retry bij reconnect dezelfde prompt twee keer en handelt hij, als je feature iets mag uitvoeren, twee keer. Dat is dezelfde bugklasse die ik uitpluisde in [AI-agent idempotentie](/blog/ai-agent-retry-idempotency), alleen genereert mobiel hem standaard in plaats van per ongeluk.

En test het dan ook. Network Link Conditioner op iOS en throttlingprofielen op Android zijn een dag opzetwerk en vangen fouten die geen hoeveelheid evalwerk ooit vindt.

## Fout vijf: één testmatrix scopen terwijl je er drie nodig hebt

Web-QA is browsers. Mobiele QA is toestellen maal OS-versies maal netwerkcondities, en voor een AI-feature komt daar een vierde as bij: modelgedrag. Een prompt die in test een net antwoord van 200 woorden geeft, produceert op sommige input 800 woorden met een geneste lijst, en dat antwoord moet correct renderen op een klein scherm, in Dynamic Type op de grootste toegankelijkheidsinstelling, in dark mode, en in beide talen als je Nederlands en Engels uitlevert.

Mijn minimum voor een consumenten-app: twee actuele iPhones plus één model van drie jaar oud, twee Android-toestellen van verschillende fabrikanten plus één toestel met weinig geheugen, op elk de huidige en de vorige major OS-versie, en al die combinaties gedraaid tegen de vier netwerkniveaus hierboven. Dat is geen vergulding. Daar zitten de crashes, want on-device inference op een Android-toestel met 3GB RAM faalt op manieren die een simulator je nooit laat zien.

## Een uitgewerkte scope: een AI-concierge in een bestaande loyaltyapp

Stel, een retailer heeft een loyaltyapp in beide stores, een puntensaldo, een winkelzoeker en een aanbiedingenfeed. Ze willen een concierge die antwoord geeft op "wat kan ik krijgen met mijn punten", "ligt dit in voorraad bij mij in de buurt" en "waarom zijn mijn punten vervallen". De web-vormige offerte zegt acht weken. Dit zit er in de mobiele versie werkelijk in.

Retrieval over aanbiedingen en beleidsinhoud, plus een leespad naar het puntengrootboek, is het deel dat de webofferte goed had. Daarbovenop: een benchmark voor inference-plaatsing in week één (intentrouting on-device, antwoorden via API), een native streaminglaag met background resume op twee platformen, vier connectiviteitsstanden voor drie oppervlakken, meld- en blokkeerflows plus een moderatiewachtrij en een herziene leeftijdsclassificatie, de toestelmatrix hierboven, en een releaseplan dat uitgaat van één afwijzing en een gefaseerde uitrol die op 10% begint, zodat een slechte promptversie niet iedereen bereikt voordat je een fix kunt uitbrengen.

Realistisch landt dat in de bovenste helft van een build van zes tot twaalf weken in plaats van de onderste, en het verschil zit vrijwel volledig in de vier posten die een webofferte geen reden heeft te bevatten. Voor de algemene vorm van waar buildweken heen gaan dekken [de zeven lagen van een volledige build](/blog/full-ai-feature-build-scope-cost) en [AI-feature MVP bouwen in Nederland](/blog/ai-feature-mvp-netherlands-build-options) het terrein dat web en mobiel gemeen hebben.

Een Full Build is zes tot twaalf weken waarin een senior engineer de AI-feature en het product eromheen end-to-end bezit, wat op mobiel betekent dat de plaatsingsbenchmark, de streaminglaag, de offlinestanden en de indiening binnen één aanspreekbare scope vallen in plaats van op volgorde ontdekt te worden. Wat dat omvat staat op de [servicespagina](/services). Heb je een web-vormige offerte voor een mobiel product en wil je die vijf posten nagelopen hebben voor je tekent, [neem dan contact op](/contact).
