---
title: "WBSO AI-feature build: wat écht telt als S&O-uren"
description: "Een WBSO AI-feature build vraagt om technische onzekerheid, eigen uren en een tijdige aanvraag vóór de SOW — geen uitbestede facturen of routinewerk."
published: "2026-12-26"
tags: ["WBSO", "AI-feature build", "subsidie", "R&D", "softwareontwikkeling"]
ogImage: "/images/blog/wbso-ai-feature-build-subsidy/cover.jpg"
primaryService: "ai-features"
---
Achter de meeste budgetten voor een **WBSO AI-feature build** zitten twee aannames, en allebei kloppen meestal niet. De eerste is dat AI-werk per definitie R&D is. De tweede, die duurder uitpakt, is dat je WBSO kunt richten op de factuur van de engineer of het bureau dat de build doet.

Geen van beide houdt stand. RVO beoordeelt niet of je project innovatief is in marketingzin, en financiert geen werk dat je uitbesteedt. Ik heb genoeg scopinggesprekken gevoerd waarin een oprichter de aftrek al in de business case had ingetekend om te weten hoe laat die ontdekking meestal landt: na ondertekening van de SOW, soms pas na de eerste mijlpaal, en op dat moment is het venster voor een geldige aanvraag over die weken definitief dicht.

Hieronder de vragen die werkelijk bepalen wat je kunt claimen, in de volgorde waarin een Nederlandse oprichter ze tegenkomt.

## Maakt "er zit AI in" het automatisch R&D?

Nee. De toets die RVO aanlegt is technische nieuwheid voor jouw organisatie, gecombineerd met technische onzekerheid die je zelf moet oplossen. Moeilijkheid is iets anders. Een build kan zwaar, lang, duur en commercieel ingrijpend zijn en tegelijk, in de lezing van RVO, de vakkundige toepassing van technieken die al gedocumenteerd en beschikbaar zijn.

Een goed gedocumenteerde LLM-API aan je product knopen met een retrieval-laag op een kant-en-klare vector store is het helderste voorbeeld. Dat vraagt echt vakmanschap, het kan twee maanden kosten, en het is routinematig engineeringwerk. De methode is gepubliceerd, de SDK is openbaar, en over de uitkomst bestaat geen twijfel. Niemand bij RVO is onder de indruk van tokenaantallen.

Wat wél kan kwalificeren is het deel waarin je oprecht niet weet of je aanpak gaat werken, en waarin die onzekerheid technisch is en niet commercieel. Een retrieval-architectuur die je moet uitvinden omdat je documentstructuur standaard chunking sloopt. Een evaluatiemethode voor output waarvoor geen ground truth bestaat. Een latency-budget dat je met geen enkele bekende configuratie haalt, zodat je er een nieuwe voor moet ontwikkelen. In al die gevallen kun je het technische knelpunt opschrijven vóórdat je begint, en kun je de uitkomst niet voorspellen.

## Wat de WBSO AI-feature build-toets echt meet: onzekerheid, niet moeilijkheid

De praktische manier om dit toe te passen is het knelpunt als één zin opschrijven en kijken of die zin overeind blijft. "We moeten een chatbot bouwen over onze productdocumentatie" is geen technisch knelpunt. "Onze documentatie bestaat voor 60% uit tabellen en schema's waarvan de betekenis afhangt van naastgelegen rijen, en we weten niet of enig chunking- en retrievalschema die relatie genoeg kan behouden om vergelijkingsvragen te beantwoorden" is dat wel.

![WBSO AI-feature build: wat écht telt als S&O-uren](/images/blog/wbso-ai-feature-build-subsidy/1.jpg)

Vraag je vervolgens af wat er gebeurt als het antwoord nee blijkt te zijn. Is het eerlijke antwoord "dan kiezen we een andere library", dan was het geen onzekerheid. Is het "dan moeten we de retrieval-laag herontwerpen rond een representatie die we nog nooit gebouwd hebben, en ook daarvan weten we niet zeker of het werkt", dan zit je in het juiste gebied. Dit sluit ook netjes aan op hoe een build in de praktijk gescopet wordt. Van [de zeven lagen die in een volledige AI-feature build zitten](/blog/full-ai-feature-build-scope-cost) zijn de lagen met echte onzekerheid zelden de lagen met de meeste uren.

Een compacte versie van het filter dat ik gebruik als een oprichter me vraagt een plan te markeren:
Per werkpakket:
  Kun je het technische knelpunt in één zin benoemen?       nee -> geen S&O
  Is de oplossing al gedocumenteerd en publiek beschikbaar?  ja -> geen S&O
  Kan de gekozen aanpak op technische gronden falen,
    en niet alleen langer duren?                            nee -> geen S&O
  Lossen je eigen medewerkers het op?                       nee -> niet claimbaar
  -> kandidaat-S&O-uren, leg het knelpunt nu vast

## Wiens uren kun je überhaupt claimen?

Hier breekt de budgetaanname. WBSO verlaagt je eigen afdracht van loonheffing en premies voor S&O-uren die je eigen medewerkers maken. Werk dat je uitbesteedt aan een derde partij telt niet mee, of die derde nu een bureau, een freelancer of een nearshore-team is. Mijn factuur is niet claimbaar. Die van welke andere leverancier dan ook evenmin.

Doe je het technische werk zelf als zzp'er of als dga, dan ligt het anders: zelfstandigen die minstens 500 uur per jaar aan kwalificerend S&O-werk besteden, kunnen in plaats daarvan een vaste aftrek claimen. Maar voor een gefinancierde startup die een build inkoopt, is de relevante vraag smaller: hoeveel uren besteden je eigen engineers aan het oplossen van technische onzekerheid, in plaats van aan het reviewen van deliverables die iemand anders maakte?

Dat is bij een goed ingerichte build niet nul. In projecten waarin het team van de klant naast mij werkt in plaats van op oplevering te wachten, zijn het hun engineers die de integratie-experimenten tegen het legacysysteem draaien, de eval-harness op hun eigen data loslaten en de retrieval-aanpak testen op corpora waar alleen zij bij kunnen. Die uren kunnen S&O-uren zijn als de inhoudelijke toets standhoudt. Aanwezig zijn bij een sprintreview niet.

## De deadlinefout die meer claims sloopt dan de inhoudelijke toets

WBSO wordt vooraf toegekend, voor een periode die in de toekomst begint. Je vraagt het aan bij RVO, je krijgt een S&O-verklaring voor een benoemd project en een aantal uren in een afgebakende periode, en alleen uren binnen die goedgekeurde periode tellen. Er zit doorlooptijd tussen aanvraag en startdatum, en de aanvraag voor een periode die in januari begint valt in december, dus controleer de actuele deadline van RVO in de week dat je begint met budgetteren en niet in de week dat je begint met bouwen.

Wat echt niet kan, in geen enkele variant, is met terugwerkende kracht aanvragen. Start je build op 12 januari en dien je in februari in, dan is het werk van januari en begin februari weg. Niet verminderd, weg. Ik heb teams zien proberen om al afgerond werk te herverpakken als een "vervolgproject", wat voor RVO doorzichtig is en een slechte indruk maakt als ze langskomen voor een controle.

Het praktische gevolg voor iedereen die deze maand een SOW afrondt: de aanvraag moet uit het plan worden geschreven, vóór ondertekening, met de voorgenomen startdatum. Dat is vervelend, want het plan is precies het onderdeel waar je vóór de kickoff het minste vertrouwen in hebt. Het betekent ook dat je projectomschrijving onzekerheid moet beschrijven die je nog niet hebt opgelost, wat inhoudelijk de goede volgorde is maar vraagt dat iemand met technische kennis het schrijft in plaats van een subsidie-intermediair die een sjabloon invult.

## Welke weken van een build plausibel S&O-uren bevatten

Neem een hypothetische build van tien weken voor een klantgerichte retrieval-assistent over een gemengd documentlandschap, waarbij twee eigen engineers van de klant meedraaien. Dit is ter illustratie, geen casus, en RVO beslist per project.

Week één en twee gaan meestal op aan datagereedheid, toegang en architectuurkeuzes. Grotendeels geen S&O. In kaart brengen waar de data staat en credentials regelen is organisatorisch werk, hoeveel budget het ook opslokt.

Week drie tot en met vijf is waar het knelpunt zit, als het project er een heeft. Retrieval-aanpakken bouwen en weer weggooien, een evaluatiemethode ontwerpen waar geen gelabelde set bestaat, meten of een representatie de lastige 15% van de documenten overleeft. De uren die klant-engineers hier aan hun eigen experimenten besteden zijn de sterkste kandidaten.

Week zes tot en met acht is doorgaans production hardening en integratie: auth, rate limits, logging, deployment, de UI. Vakkundig, noodzakelijk, en in de ogen van RVO routine. Week negen en tien, uitrol en overdracht, kwalificeren vrijwel nooit.

Op een build van tien weken kijk je dus naar een venster van ruwweg drie weken waarin überhaupt kwalificerende uren voorkomen, en daarbinnen alleen de uren van je eigen mensen. Modelleer je dit tegen een [rendementsberekening voor de feature](/blog/ai-feature-roi-business-case), behandel WBSO dan als een bescheiden verlaging van je interne kosten, niet als korting op de build. Wie het je verkoopt als manier om het project te financieren, verkoopt te hard.

## Wat RVO in de urenadministratie wil zien

Een S&O-verklaring is toestemming om te claimen, geen bewijs dat je het werk hebt gedaan. De verplichting die erachteraan komt is een administratie: uren per persoon per goedgekeurd project, tijdig vastgelegd in plaats van aan het eind van het jaar gereconstrueerd, met genoeg projectadministratie om te laten zien wat het technische knelpunt was en hoe je het hebt aangevallen. RVO verwacht dat uren binnen tien werkdagen na het werk geregistreerd zijn. Daarnaast doe je na afloop van het kalenderjaar een mededeling van de gerealiseerde uren, uiterlijk 31 maart.

Wat teams onderschatten is niet de urenstaat maar de projectkant. Bij een controlebezoek wordt gevraagd waar je onzeker over was, wat je geprobeerd hebt, wat mislukte en waarom je van aanpak veranderde. Architecture decision records, documentatie van je eval-ontwerp en een geschreven onderbouwing van afgewezen aanpakken beantwoorden die vraag direct. Levert je build die al op als [mijlpaaldeliverables](/blog/ai-feature-build-milestones-payment), dan ben je er grotendeels. Is werkende code het enige artefact, dan sta je keuzes van twee jaar geleden uit je hoofd te verdedigen.

## Wat nooit kwalificeert, ook als het als onderzoek voelde

Prompt engineering tegen een commerciële API, hoeveel iteraties het ook kostte. Leveranciers en modellen benchmarken om er een te kiezen. Markt- en gebruikersonderzoek. Mensen opleiden. Documentatie schrijven. Dashboards bouwen. Migreren van het ene framework naar het andere omdat het eerste tegenviel. Fine-tunen door het gepubliceerde recept van een provider te volgen op je eigen data. Het kan allemaal behoorlijk veeleisend zijn, en in niets ervan los je technische onzekerheid op door iets nieuws te ontwikkelen.

De schoonste manier om te weten waar je staat, is de knelpunten opschrijven en ze voorleggen aan iemand die heeft gebouwd wat jij van plan bent, vóórdat je ze voorlegt aan een adviseur die een percentage van de subsidie krijgt. In de helft van de gevallen scherpt die oefening het technische plan aan, zelfs als het antwoord op WBSO nee is, want je onzekerheid benoemen is ook precies hoe je bepaalt [hoe lang de build werkelijk duurt](/blog/how-long-to-build-an-ai-feature).

Een Full Build loopt zes tot twaalf weken van begin tot oplevering, en tijdens het scopen markeer ik welke delen van het plan echte technische onzekerheid bevatten en welke routinematige integratie zijn, zodat je aanvraag werk beschrijft dat standhoudt en je urenadministratie ergens op rust. De scope en wat je krijgt staan op de [dienstenpagina](/services), en zit je dit kwartaal te prijzen, dan is de [contactpagina](/contact) sneller dan zelf naar de verdeling gissen.
