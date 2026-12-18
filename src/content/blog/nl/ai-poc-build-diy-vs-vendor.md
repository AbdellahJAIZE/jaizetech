---
title: "AI POC Laten Maken? Doe Dit Eerst Zelf, Betaal Later Pas"
description: "Een AI POC laten maken via een bureau kost zes weken en vijf cijfers. Leer wat je zelf in dagen kunt testen en waar betalen écht loont."
published: "2026-12-18"
tags: ["AI POC laten maken", "proof of concept", "AI prototype", "no-code AI", "AI strategie"]
ogImage: "/images/blog/ai-poc-build-diy-vs-vendor/cover.jpg"
primaryService: "ai-audit"
---
Als je zoekt naar iemand die jouw AI-prototype bouwt, is het eerlijke antwoord: voor dát deel hoef je waarschijnlijk niemand in te huren. Een proof of concept is de goedkoopste week van het hele traject. Het is ook de week waarin een AI POC laten maken je het minst oplevert, omdat de waarde van een POC niet in codekwaliteit zit, maar in het antwoord op een vraag die je al in je hoofd hebt.

Het dure deel komt later. Een werkende demo hardenen zodat hij echte gebruikers overleeft, of het product eromheen bouwen, dáár gaan de weken en het echte budget in zitten. Dan commit je je aan een architectuur, een datatoegangspatroon, een modelkeuze en een kostencurve. Dat is de beslissing waar het geld aan besteden wél loont.

De vraag is dus niet "wie bouwt het". De vraag is wat je precies koopt, en wanneer.

## Een AI POC laten maken is het verkeerde eerste ding om voor te betalen

Dit is wat er gebeurt als een founder een bureau briefing geeft voor een POC. Twee weken intake- en scopinggesprekken. Een voorstel. Een kickoff. Drie à vier weken bouwen met een wekelijkse demo. Aan het eind krijg je een gelikt prototype, een deck, en het advies om met dezelfde leverancier door te gaan naar fase twee. Doorlooptijd: zes tot acht weken. Wat je over je eigen probleem geleerd hebt: ongeveer wat je in vier dagen zelf prutsen ook had geleerd.

Het structurele probleem is dat niemand die jouw POC tegen betaling bouwt een prikkel heeft om te zeggen dat het idee niet werkt. Dat is geen beschuldiging van oneerlijkheid. Een leverancier die vier weken aan jouw prototype heeft gewerkt, hééft iets gebouwd, en de natuurlijke uitkomst van iets gebouwd hebben is een voorstel om er meer van te bouwen. De POC houdt op een experiment te zijn en wordt een verkoopartefact.

Een POC moet mogen falen. Dat is zijn hele functie. Als je nul euro en vier dagen kwijt bent en de retrievalkwaliteit over je eigen documenten is hopeloos, dan is dat een uitstekende uitkomst en je hebt hem snel gevonden. Als je zes weken en een factuur met vijf cijfers kwijt bent, voelt dezelfde bevinding als verlies dat iemand moet uitleggen, en "het model moet gewoon nog wat getuned worden" is de uitleg waar iedereen dan naar grijpt.

## Wat een POC moet bewijzen, en het korte lijstje dat niet hoeft

Een proof of concept heeft precies één taak: vaststellen dat het moeilijke deel van je idee mogelijk is met de huidige modellen op jouw echte data. Niet schone data. Niet het voorbeeldcorpus van een leverancier. Die van jou, met de inconsistente veldnamen, de gescande pdf's uit 2014, het Nederlands en Engels door elkaar in dezelfde kennisbank.

![AI POC Laten Maken? Doe Dit Eerst Zelf, Betaal Later Pas](/images/blog/ai-poc-build-diy-vs-vendor/1.jpg)

Bij een documentextractie-idee is het moeilijke deel of het model je slechtste facturen leest, niet je mooiste. Bij een supportassistent is het de vraag of je helpcentrum überhaupt de antwoorden bevat op je twintig meestgestelde tickets, en dat is een contentprobleem vermomd als AI-probleem. Bij een agent die een boekingssysteem aanraakt is het moeilijke deel of het model betrouwbaar de juiste tool-call met de juiste argumenten produceert, niet of de chat-UI er mooi uitziet. Benoem je ene moeilijke ding en richt de hele POC daarop.

Het lijstje van wat een POC níet hoeft te bewijzen is langer en bevrijdender:

- **Authenticatie.** Hardcode een gebruiker. Het bewijst niets over de AI.
- **Latency.** Een antwoord van twaalf seconden dat klopt zegt je meer dan een van twee seconden dat fout is.
- **Kosten.** Ja, je POC verbrandt tokens inefficiënt. Kostenoptimalisatie is een productieprobleem met bekende knoppen (caching, routing, prompts inkorten) en dat nu oplossen is voorbarig.
- **Schaal.** Eén gelijktijdige gebruiker is in dit stadium een geldige testpopulatie.
- **Foutafhandeling.** Laat het crashen. Je leest de output toch met de hand.
- **Infrastructuur.** Een Python-script op je laptop is een legitieme POC. Een notebook ook.

Elk uur in dat tweede lijstje is een uur niet besteed aan het eerste. Ik heb prototypes beoordeeld met prachtige Docker-setups, CI-pipelines en een React-frontend, waar nog niemand had gecontroleerd of de retrievalstap het juiste document ophaalde voor de twintig vragen die er het meest toe deden.

## Waar een leverancier zijn geld waard is, en waar het opslag is

Er zijn echte gevallen waarin een AI prototype laten bouwen door een externe partij wel verstandig is, en ik benoem ze liever eerlijk dan dat ik doe alsof ze niet bestaan.

Het eerste is wanneer het moeilijke deel een vaardigheid vraagt die je niet in een week opdoet. Een computer vision-model trainen of fine-tunen voor een specifiek defect aan een productielijn is geen weekendklus. Je hebt gelabelde beelden nodig, begrip van class imbalance, en iemand die een model dat goed scoorde in validatie heeft zien instorten onder de werkelijke verlichting in de fabriek. Hetzelfde geldt voor alles met realtime audio, on-prem GPU-deployment, of een model dat op een edge-device met een vast geheugenbudget moet draaien.

Het tweede is wanneer de data zelf achter een systeem zit waar je niet bij komt. Als de documenten die je nodig hebt in een oud on-prem DMS zonder fatsoenlijke API leven, dan is de integratie het moeilijke deel van de POC, en dat is engineeringwerk, geen promptwerk.

Het derde is simpelweg capaciteit. Soms heeft de CTO de vaardigheid wel en absoluut geen week om hem in te zetten.

Wat opslag is: een model-API aan een vectordatabase knopen over documenten die je al in een SharePoint-map hebt staan, en daar een chatvenster voor zetten. Dat is commodity-werk sinds 2023. De frameworks zijn gratis, de patronen staan gedocumenteerd, en het dure deel van het werk was nooit de bedrading. Het dure deel is weten wat je daarna moet meten.

## Het no-code pad dat de meeste teams overslaan

Voordat je een regel code schrijft: check of een no-code AI prototype je vraag al beantwoordt. Bij een verrassend groot deel van de ideeën doet het dat.

Een Custom GPT of een Claude Project met twintig van je echte documenten erin vertelt je binnen een uur of een model de vragen uit jouw domein überhaupt kan beantwoorden. Dat is een retrieval- en redeneertest met een opzettijd van één uur. Faalt het daar, dan faalt een custom RAG-pipeline meestal ook, en heb je het belangrijkste gratis geleerd.

Voor ideeën met de vorm van een workflow bewijzen n8n of Make met een LLM-node een end-to-end flow: trigger vuurt, document komt binnen, model haalt velden eruit, resultaat landt in een spreadsheet. Je haalt daar in een middag vijftig echte documenten doorheen en leest de output zelf na. Voor agentische ideeën vertellen de gehoste agent builders van de grote labs je of toolselectie betrouwbaar is, en dat is de vraag die de haalbaarheid echt bepaalt.

Deze tools hebben een hard plafond en je knalt er tegenaan. De kosten per run worden belachelijk bij volume, je hebt geen grip op chunking of retrievalstrategie, data residency is wat de leverancier zegt dat het is, en debuggen is gokken. Ik schreef eerder over [wanneer een no-code AI-tool echt herbouwd moet worden](/blog/no-code-ai-tool-rebuild) en wat die herbouw inhoudt. Niets daarvan pleit tegen daar beginnen. Tegen het plafond van een no-code tool aanlopen is zelf een bevinding: het zegt dat het idee werkt en dat de volgende vraag engineering is, en dat is een veel betere positie dan zes weken custom build om hetzelfde te leren.

## Wat het zelf bouwen echt kost aan uren en keuzes

Als jij of iemand in je team code schrijft, is een POC in RAG-vorm grofweg drie tot vijf dagen geconcentreerd werk. Een halve dag om documenten uit hun bronsysteem in een parseerbare vorm te krijgen, een dag chunking en embedding, een halve dag voor de retrieval- en generatieloop, en dan het deel dat het langst duurt en het meest telt: vijftig tot honderd echte vragen verzamelen waarvan je het juiste antwoord kent, ze draaien, en de output lezen.

Op die laatste stap bezuinigen de meeste zelfgebouwde POC's. Teams draaien acht vragen, zien vier goede antwoorden, en verklaren het een succes. De nuttige versie is een spreadsheet met je vraag, het verwachte antwoord, het antwoord van het model, en een handmatig oordeel. Het is saai werk en het is het enige deel dat een verdedigbare conclusie oplevert. Mijn [zelfaudit-checklist](/blog/ai-poc-self-audit-checklist) loopt de concrete checks langs die het waard zijn voordat je iets besluit.

De keuzes die je in dit stadium moet maken zijn er minder dan je denkt. Pak een frontier model, pak de vectorstore die je stack toch al aanraakt, chunk op een paar honderd tokens met overlap en ga door. Dat zijn allemaal omkeerbare keuzes. De beslissingen die duur zijn om terug te draaien, zoals hoe tenantisolatie werkt of waar PII mag komen, hoeven tijdens een POC niet beantwoord te worden en moet je nu zeker niet gokken.

## Het ene gat dat een zelfgebouwde POC overhoudt

Een zelfgebouwde POC bewijst haalbaarheid. Hij vertelt je niet wat hij verbergt, en dat is een heel andere vraag.

Het patroon dat ik steeds terugzie: het prototype werkt, de founder is overtuigd, en een offerte voor hardening of een volledige build staat op het punt getekend te worden. Wat niemand heeft gecontroleerd is of die honderd testvragen lijken op wat echte gebruikers gaan vragen, of retrieval degradeert voorbij de honderd documenten in de testset, of de faalmodus "ik weet het niet" is of juist een zelfverzekerd fout antwoord, of een gebruiker zich naar de data van een andere klant kan prompten, en wat het ding per gebruiker per maand kost bij tien keer het huidige volume. Een werkende demo zwijgt over dat alles.

Daar is een [POC-audit](/blog/what-is-a-poc-audit) voor, en dat is de reden dat hij hier thuishoort en niet eerder: hij is pas het geld waard wanneer er echt budget gaat bewegen. Eén week, leveranciersneutraal, zonder belang bij "ja" als antwoord. Voor de doe-het-zelver is het vaak de eerste blik van buiten op eigen werk. Voor iemand met een offerte van een leverancier in handen is het een second opinion van een partij die niets te winnen heeft bij de volgende fase. Hoe dan ook: [de route van pilot naar productie scopen](/blog/ai-pilot-to-production-scoping) gaat een stuk beter als je weet wat het prototype werkelijk heeft vastgesteld.

## Drie vragen die zeggen op welk pad je zit

**Kun je het ene moeilijke ding benoemen dat je POC moet bewijzen?** Zo niet, dan ben je niet klaar om te bouwen en ook niet om te kopen. Besteed een dag aan specifiek worden.

**Kan een no-code tool dat moeilijke ding deze week testen?** Zo ja, doe dat eerst, ongeacht wat je daarna besluit.

**Vraagt dat moeilijke ding een vaardigheid die intern niemand heeft?** Zo ja, betaal ervoor. Zo nee, bouw het zelf en besteed het bespaarde budget aan een onafhankelijke blik voordat je je aan iets groters bindt.

## Veelgestelde vragen

**Hoe lang mag een AI-POC duren?**
Drie tot vijf dagen geconcentreerd werk voor een retrieval- of extractieprototype. Twee tot drie weken als het moeilijke deel custom vision-modellen, realtime audio of een lastige legacy-integratie betreft. Als een offerte zes weken rekent voor een documentchatbot, vraag dan waar die extra vijf weken voor zijn.

**Moet ik een POC met no-code tools bouwen of code schrijven?**
Begin no-code als je harde vraag is "kan een model dit überhaupt op mijn data". Schrijf code als je grip nodig hebt op chunking, retrievalstrategie, data residency of kosten, of als je tegen een no-code plafond aanloopt dat je helder kunt benoemen.

**Wat als mijn team helemaal geen engineers heeft?**
Gebruik het no-code pad om haalbaarheid vast te stellen en huur daarna in voor de build, niet voor de POC. Een founder die binnenkomt met vijftig echte testcases en een gedocumenteerde slagingskans krijgt een veel scherpere offerte dan iemand die binnenkomt met een idee.

**Is een POC die faalt weggegooid geld?**
Een POC die in vier dagen faalt is de goedkoopst mogelijke uitkomst. Een die faalt na zes weken betaald werk wordt meestal omgedoopt tot "heeft meer tuning nodig" in plaats van dat hij een nee mag zijn.

**Heb ik een audit nodig als ik de POC zelf gebouwd heb?**
Alleen wanneer er echt budget gaat bewegen. Een prototype waar je nog mee aan het experimenteren bent heeft geen blik van buiten nodig. Een prototype dat op het punt staat een getekend buildcontract te worden wel.

Bouw het ding zelf, goedkoop, en richt het op je ene moeilijke vraag. Werkt het prototype en staat de beslissing over hardening of bouwen voor de deur, dan is een POC Audit een technische realiteitscheck van één week die je vertelt wat het bewijst en wat het verbergt, met een geprioriteerde fixlijst en een 90-dagenplan om live te gaan. Op de [servicespagina](/services) staat de scope, en via [contact](/contact) kun je je prototype beschrijven als je wilt weten of een audit nu al zin heeft.
