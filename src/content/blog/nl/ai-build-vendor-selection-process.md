---
title: "AI leverancier selecteren: het RFP-proces zonder giswerk"
description: "Vijf offertes voor dezelfde AI-feature, vijf verschillende projecten. Zo pak je ai leverancier selecteren aan: shortlist, normaliseren, scoren, checken."
published: "2026-12-26"
tags: ["AI-leverancier", "offertes vergelijken", "AI-feature build", "inkoop", "leveranciersselectie"]
ogImage: "/images/blog/ai-build-vendor-selection-process/cover.jpg"
primaryService: "ai-features"
---
---
title: "AI leverancier selecteren: het RFP-proces zonder giswerk"
description: "Vijf offertes, vijf verschillende projecten. Zo draai je een AI leverancier selecteren als proces: shortlist, normaliseren, scoren en referenties."
published: 2026-12-26
tags: ["AI-leverancier", "offertes vergelijken", "AI-feature build", "inkoop"]
ogImage: /images/blog/ai-build-vendor-selection-process/cover.jpg
primaryService: ai-features
slug: ai-build-vendor-selection-process
---

Een factor drie tussen de goedkoopste en de duurste offerte voor dezelfde AI-feature is geen bewijs dat iemand je te veel rekent. Meestal betekent het dat vijf leveranciers dezelfde brief van twee pagina's hebben gelezen en er vijf verschillende producten bij hebben bedacht. Dat is wat niemand je vertelt als je een **ai leverancier selecteren** moet: tegen de tijd dat de bedragen in je inbox liggen, vergelijk je geen prijzen. Je vergelijkt vijf privé-interpretaties van een project dat nog niet gedefinieerd is.

Ik heb aan beide kanten van die tafel gezeten. Ik heb de offerte geschreven, en ik ben ingehuurd om de stapel offertes van iemand anders te beoordelen. De kopers die dit goed doen zijn zelden de meest technische. Het zijn degenen die een proces draaien in plaats van een reeks gesprekken.

Hieronder staat dat proces, in de volgorde waarin je het echt moet doen. Een niet-technische oprichter kan het geheel in ongeveer een week echte werktijd draaien, verspreid over twee of drie kalenderweken.

## Vijf offertes, en geen twee bedragen binnen 30 procent

Voordat je aan het vergelijken begint: snap waar de spreiding vandaan komt. Het is vrijwel nooit het uurtarief. Tarieven van een Nederlandse freelancer, een kleine studio en een middelgroot bureau verschillen misschien een factor twee, geen factor vijf.

De spreiding komt uit scope-aannames die niemand heeft opgeschreven:

- **Datagereedheid.** De ene leverancier ging ervan uit dat je documenten schoon en exporteerbaar zijn. De andere prijsde vier weken extractie en opschoning, omdat ze daar eerder hun vingers aan hebben gebrand.
- **De UI.** De een offreerde een API en een testharnas. De ander offreerde schermen, states, foutafhandeling en een designronde. Die regel [zit bijna altijd verstopt in de offerte](/blog/ai-feature-build-ui-scope) in plaats van er expliciet in te staan.
- **Evaluatie.** Sommige offertes bevatten een eval-suite, een ship gate en een regressierun bij elke promptwijziging. Sommige bevatten het woord "testen".
- **Wie het draait na livegang.** Monitoring, kostenbeheersing, bereikbaarheid, de eerste modeldeprecatie.
- **Niet-functioneel werk dat niemand noemt:** auth, tenantisolatie, audit logging, omgaan met rate limits.

Een [volledige AI-feature build heeft grofweg zeven lagen en de meeste offertes prijzen er drie](/blog/full-ai-feature-build-scope-cost). De goedkope offerte is meestal geen goedkoper werk. Het is minder werk, eerlijk geprijsd, door iemand die je brief smal heeft gelezen. De dure offerte is soms opgeblazen en soms de enige leverancier die hem volledig heeft gelezen.

De eerste regel van elke ai build vendor comparison is dus simpel: rangschik de offertes niet voordat je weet welke lagen elk ervan dekt.

## Een AI leverancier selecteren begint bij drie partijen, niet bij tien

De fout die ik het vaakst zie is dat breedte wordt verward met zorgvuldigheid. Tien offertes voelt grondig. In de praktijk is het een manier om zes weken salesdecks te lezen en verwarder te eindigen dan je begon, omdat elke extra leverancier een nieuwe set aannames toevoegt die je nu ook moet verzoenen.

![AI leverancier selecteren: het RFP-proces zonder giswerk](/images/blog/ai-build-vendor-selection-process/1.jpg)

Bouw je shortlist voor een AI-project met drie harde filters, toegepast vóór elk prijsgesprek:

1. **Hebben ze deze faalklasse eerder opgeleverd?** Niet "AI-ervaring". De specifieke klasse. Een documentextractie-build en een klantgerichte agent met schrijfrechten zijn twee verschillende banen met verschillende manieren om stuk te gaan. Vraag om twee projecten in dezelfde klasse en om wat daar misging.
2. **Schrijft de persoon die met jou praat ook de code, of zit die minstens wekelijks in de repo?** Als het antwoord een delivery manager, een solution architect en een naamloos offshore-team bevat, koop je coördinatie en geen engineering. [Eén senior engineer verslaat meestal vier juniors](/blog/ai-feature-build-team-size) op een build van deze omvang.
3. **Kunnen ze je vertellen wat ze níét zouden bouwen?** Leveranciers die overal ja op zeggen hebben niet over jouw project nagedacht. Leveranciers die zeggen "dat stuk waar hij de mail opstelt én verstuurt, daar wordt het duur", wel.

Drie partijen die door die filters komen geven je een echte vergelijking. Tien die niet gefilterd zijn geven je een spreadsheet.

Komt geen van de drie door filter één, dan is dat ook bruikbare informatie. Meestal betekent het dat de feature verder van standaard af staat dan je dacht, en dan is een kleinere eerste verplichting verstandiger dan een bredere zoektocht.

## Normaliseer de offertes voordat je de bedragen vergelijkt

Nu zorg je dat de offertes hetzelfde project beschrijven. Niet door leveranciers te vragen opnieuw te offreren, want dat kost je weer twee weken, maar door ze zelf te herschrijven naar één vorm.

Stuur elke leverancier op de shortlist dezelfde korte vragenlijst en vraag om schriftelijke antwoorden. Zes vragen is genoeg:

1. Zit er in je prijs een productie-UI, of alleen een API?
2. Hoeveel weken van je schatting zijn datavoorbereiding, en in welke staat neem je aan dat onze data verkeert?
3. Wat is jouw definitie van "nauwkeurig genoeg om live te gaan", en wie meet dat?
4. Wie is op dag één eigenaar van het cloudaccount en de API-keys?
5. Wie wordt na livegang in maand twee om 2 uur 's nachts gebeld?
6. Wat valt expliciet buiten scope?

Vraag drie en vraag zes doen het meeste werk. De antwoorden komen in totaal verschillende lengtes terug, en die lengte is op zichzelf al een signaal.

Herschrijf daarna elke offerte als weken per laag: data, retrieval of modelwerk, integratie, UI, evals, deployment, overdracht. Ineens zijn de offerte van 95k en die van 210k geen twee prijzen meer. Het zijn een project van 9 weken en een project van 19 weken, en je ziet welke van de twee past bij wat je echt opgeleverd wilt hebben. Wil je de vragenlijst in zwaardere vorm, dan dekt [het spec-sjabloon](/blog/ai-feature-spec-template-vendor-quotes) de volledige versie.

Nog één normalisatiestap die mensen overslaan: controleer of je geen fixed price tegen nacalculatie legt. Dat zijn niet dezelfde producten, zelfs niet bij hetzelfde bedrag, want [het risico landt op een andere plek](/blog/fixed-price-vs-time-materials-ai-build). Een vaste prijs op een vage spec is een machine voor meerwerk.

## De betaalde discovery-sprint die elk salesdeck verslaat

Na normalisatie houd je meestal twee geloofwaardige kandidaten over en één die je uit beleefdheid warm houdt. Dit is het punt waarop ik zou stoppen met documenten lezen en bewijs zou kopen.

Betaal beide finalisten voor een korte discovery-opdracht. Eén week, dezelfde brief, dezelfde datatoegang, dezelfde deliverable, tegen hun normale tarief. Maak die deliverable concreet: een technische aanpak, een architectuurschets, een lijst met de drie dingen die het meest waarschijnlijk stukgaan, een herziene schatting met bandbreedtes, en één ding dat daadwerkelijk is gebouwd of gemeten tegen jouw echte data.

Een betaalde discovery-sprint kost een fractie van de build en vertelt je dingen die geen enkel verkooptraject oplevert:

- Hoe ze zich gedragen als je data rommeliger blijkt dan de brief suggereerde. Die reactie voorspelt beter dan wat ook hoe de build zal verlopen.
- Of hun herziene schatting naar de oorspronkelijke toe beweegt of ervandaan. Beide richtingen kunnen prima zijn. Wat telt is of ze het verschil uitleggen.
- Hoe ze schrijven. Je gaat hun documenten drie maanden lang lezen. Kom er nu achter of ze leesbaar zijn.
- Of ze toegang vragen tot dingen die je niet verwachtte, en of hun redenen standhouden.

Twee kanttekeningen. Betaal ervoor, want gratis discovery is saleswerk en levert salesmateriaal op. En wees eerlijk dat het een competitieve evaluatie is. Leveranciers hebben daar geen moeite mee. Degenen die dat wel hebben, hebben je iets verteld.

## Een scorekaart die voorkomt dat prijs stilletjes wint

Scoor de finalisten vóór het laatste gesprek, niet erna, en schrijf de weging op voordat je de discovery-output ziet. Anders domineert het getal onderaan de pagina het gesprek en wordt al het andere een argument om dat getal te rechtvaardigen.

Een weging die bij buildselectie voor mij standhoudt:

- **Domein- en faalklassefit: 25%.** Hebben ze deze specifieke vorm van probleem opgelost.
- **Kwaliteit van de discovery: 25%.** Wat die betaalde week werkelijk opleverde.
- **Meetdiscipline: 15%.** Hebben ze een echte definitie van done, evals, een ship gate.
- **Operationele overdracht: 15%.** Monitoring, runbook, het plan voor maand vier.
- **Prijs en commerciële voorwaarden: 20%.**

Die 20% voor prijs is bewust. Prijs telt nog steeds, en een offerte die het dubbele is zonder scopeverschil verliest op deze as. Wat hij bij 20% niet kan, is een leverancier omverwerpen die hoger scoorde op alles wat bepaalt of het ding überhaupt live gaat.

Laat minstens twee mensen onafhankelijk scoren en vergelijk daarna. In de meningsverschillen zit het nuttige gesprek. Zetten je technische en je commerciële beoordelaar dezelfde partij op één, dan ben je waarschijnlijk klaar.

## De twee referentievragen die echt problemen blootleggen

De meeste referentiegesprekken zijn waardeloos omdat de vragen om een testimonial vragen. "Waren jullie tevreden over het werk?" levert "ja, fijn team" op. Een bruikbare ai vendor reference check heeft vragen nodig die een tevreden klant nog steeds eerlijk kan beantwoorden.

Twee daarvan doen bijna al het werk:

**"Wat hebben jullie na de overdracht uiteindelijk zelf gedaan waarvan je had aangenomen dat zij het zouden doen?"** Dat is de scope-gatvraag. Elk project heeft er één. Het antwoord vertelt je precies welke laag die leverancier structureel te krap scopet, en dan kun je nagaan of die laag in jouw offerte is meegeprijsd. Zegt de referentie "eigenlijk niets", vraag dan één keer door: geen monitoring opgezet, geen documentatie, geen hertraining?

**"Toen er voor het eerst iets misging in productie, hoe kwamen jullie daarachter: via hen of via jullie gebruikers?"** Dit scheidt leveranciers die hun werk instrumenteren van leveranciers die opleveren en afwachten. Het legt ook bloot hoe ze zich onder druk gedroegen, en dat staat in geen enkel deck.

Vraag om een referentie van een project dat slecht liep, of op z'n minst uitliep. Elke leverancier met een paar jaar ervaring heeft er één, en de bereidheid om je in contact te brengen is zelf al een datapunt.

## De rode vlag die het proces beëindigt, hoe goed de score ook is

Eén antwoord zou een leverancier moeten diskwalificeren, ongeacht hoe goed die verder scoort: onwil om gemeten te worden.

Dat klinkt als "we finetunen door tot jullie tevreden zijn", of als een weigering om een getal en een methode naast "nauwkeurig genoeg" te zetten, of als een voorstel waarin acceptatie is gedefinieerd als jouw tevredenheid in plaats van een testresultaat. Dat is geen flexibiliteit. Het betekent dat de leverancier geen manier heeft om te bewijzen dat de feature werkt, en jij geen manier om het te betwisten. Zo ontstaan ruzies over mijlpalen. [Acceptatiecriteria die een echt meningsverschil overleven](/blog/ai-feature-acceptance-criteria-contract) lijken in niets op "de klant keurt goed".

Hetzelfde geldt voor een leverancier die de engineer die de code schrijft niet bij naam wil noemen. Je koopt geen logo voor zes tot twaalf weken. Je koopt specifieke mensen, en [de vorm van de opdracht bepaalt wie je daadwerkelijk krijgt](/blog/ai-project-engineer-engagement-shapes).

Shortlist maken, normaliseren, een discovery-week kopen, scoren met vooraf vastgelegde weging, twee referentiegesprekken voeren. Dat is ongeveer een week van jouw tijd tegenover een contract dat een kwartaal loopt.

Wil je de winnende scope liever gebouwd dan gescoord: een Full Build is zes tot twaalf weken senior engineering die de feature en het product eromheen end to end bezit, van data via evals tot overdracht. De scope staat op de [dienstenpagina](/services), en als je nu offertes in handen hebt en er een tweede lezing van wilt, [neem contact op](/contact).
