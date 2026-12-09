---
title: "AI rapportagecopilot audit: waarom demo's cijfers verbergen"
description: "Een AI rapportagecopilot audit test herkomst, rekenwerk en aftekening op het echte grootboek, niet op de schone demo-export vol foutloze cijfers."
published: "2026-12-09"
tags: ["AI rapportagecopilot audit", "financial AI", "LLM hallucinatie", "data governance", "RAG evaluatie"]
ogImage: "/images/blog/ai-finance-copilot-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Nee. Een rapportagecopilot die in een demo binnen een paar honderd euro van het juiste cijfer landt, heeft je bijna niets verteld, en precies dat gat maakt een AI rapportagecopilot audit anders dan de POC-checks die ik op tekstassistenten doe. Een supportcopilot die een zin een beetje verkeerd heeft, levert een zin op die een beetje verkeerd is. Een rapportagecopilot die een cijfer een beetje verkeerd heeft, levert een board pack op dat iemand ondertekent, rondstuurt en in een vergadering verdedigt.

Ik heb genoeg numerieke copilots doorgelicht om te weten waar de demo zijn zelfvertrouwen vandaan haalt. Die demo liep op een schone export: één entiteit, één valuta, na afsluiting, geen handmatige journaalposten in een tussenrekening, geen kostenplaats die halverwege het jaar is omgedoopt. Op die data ziet bijna elke pipeline er competent uit. De vraag die een audit beantwoordt, is of het cijfer te herleiden is naar een regel in een bronsysteem, of het de echte grootboekadministratie overleeft, en wie het hoort te onderscheppen als dat niet zo is.

Het ongemakkelijke deel is meestal dat derde. In de meeste pilots die ik zie, heeft niemand besloten wie een door AI opgesteld cijfer aftekent voordat het in een board pack landt. De analist die eerst de commentaartekst schreef, beoordeelt nu de commentaartekst, en dat is niet dezelfde controle. Niemand heeft die wijziging opgeschreven.

## Betekent "dicht genoeg" in de demo dat je de copilot kunt vertrouwen?

"Dicht genoeg" is precies het faalscenario waar je je het meest zorgen over moet maken, omdat het op leessnelheid niet te onderscheiden is van correct. Een cijfer dat volkomen de weg kwijt is, wordt opgemerkt door iedereen die het bedrijf kent. Omzet 4,1% omlaag terwijl het 3,7% was, glipt erdoor, landt op een slide, en wordt het getal dat de CFO hardop uitspreekt.

Het is nuttig om hier twee bronnen van fout te scheiden. De ene is retrieval: de copilot pakte het verkeerde cijfer, uit de verkeerde periode, de verkeerde entiteit, of een conceptversie van een rapport. De andere is generatie: het model produceerde een getal dat in geen enkele bron voorkomt, meestal omdat het gevraagd werd iets te berekenen en de rekensom in tokens deed. LLM number hallucination is zelden een dramatische verzinsel. Het is een plausibel subtotaal, een percentage met de juiste vorm, een jaar-op-jaar delta die intern consistent is met de zin eromheen en met niets in je grootboek.

Ik heb een copilot een variantietabel zien opleveren waarin elke regel herleidbaar was en het totaal niet, omdat het model het totaal schreef in plaats van de regels op te tellen. Geen enkele faithfulness-score pakt dat. De zin werd volledig gedekt door de opgehaalde context.

## Wat een AI rapportagecopilot audit checkt en een teksteval nooit ziet

Standaard LLM-evaluatie vraagt of een antwoord gegrond is in het opgehaalde materiaal en of retrieval de juiste documenten vond. Beide zijn relevant en beide zijn noodzakelijk. Ik gebruik dezelfde metrics die ik beschrijf in [RAG evaluatie metrics voor productie](/blog/rag-evaluation-metrics-production). Ze dekken alleen het deel niet waar een cijfer wordt samengesteld in plaats van geciteerd.

![AI rapportagecopilot audit: waarom demo's cijfers verbergen](/images/blog/ai-finance-copilot-poc-audit/1.jpg)

De audit legt daar dus een andere set checks bovenop:

- **Wie doet de rekensom.** Elke som, ratio, variantie en groeivoet hoort uit SQL, een tool call of de rapportagelaag te komen, waarbij het model het resultaat mag beschrijven en niet mag produceren. Als enig cijfer in de output als tekst is gegenereerd, is dat een bevinding, hoe accuraat de demo er ook uitzag.
- **Aggregatiegrenzen.** Betekent "Q3-omzet" het boekjaarkwartaal of het kalenderkwartaal, voor of na intercompany-eliminaties, alleen realisatie of realisatie plus accruals, tegen transactiekoers of tegen slotkoers? Een copilot antwoordt met evenveel overtuiging onder elk van die definities en wisselt er stilletjes tussen over vragen heen.
- **Tekenconventies.** Debet- en creditverwerking, negatieve omzet uit creditnota's, tegenrekeningen, vrijgevallen voorzieningen. Hier zie ik de meeste rekensommen die technisch kloppen en financieel omgekeerd zijn.
- **Stille gedeeltelijke data.** Als de journaalposten van één dochter nog niet geboekt zijn, zegt de copilot dan dat de consolidatie incompleet is, of rapporteert hij een lager cijfer met volle overtuiging? Weigergedrag bij incomplete input is een meetbare eigenschap, en bijna geen pilot heeft het gemeten.
- **Reproduceerbaarheid.** Stel dezelfde vraag twee keer op bevroren data en vergelijk de cijfers tot de cent.
- **Veroudering.** Een cijfer kan juist zijn, herleidbaar, en zes dagen oud omdat de index niet is herbouwd sinds de laatste periodecorrectie.

Die zes goed testen tegen een echte dataset kost een paar dagen, en ze zijn wat een audit onderscheidt van een demoreview.

## Kan de copilot aanwijzen uit welke grootboekregel een cijfer komt?

Een bronvermelding is geen herkomst. De meeste rapportagecopilots die ik openmaak citeren op documentniveau: een management-rapportage als PDF, een Power BI-export, een maandafsluitingswerkboek. Dat bewijst dat het getal ergens voorkwam. Het bewijst niet dat het getal hetzelfde is als wat je vandaag uit de bron zou halen.

Wat ik achter elk cijfer wil zien, ligt dichter bij dit:

json
{
  "figure": "opex_q3_2026",
  "value": -2184930.44,
  "computed_by": "sql",
  "query_id": "opex_by_period_entity_v4",
  "filters": {
    "entity": ["NL01", "NL02", "DE01"],
    "period": "2026-Q3",
    "ledger": "actuals",
    "include_accruals": true,
    "currency": "EUR",
    "fx_method": "period_end"
  },
  "source": "exact_online.gl_transactions",
  "row_count": 11842,
  "snapshot_at": "2026-10-04T23:11:07Z",
  "excluded": ["suspense_9999", "intercompany_elim"]
}

Zo'n trace maakt drie dingen testbaar. Een controller kan van de zin in het verhaal doorklikken naar de set regels en de filters herkennen als de filters die ze zelf gebruikt zou hebben. Ik kan één journaalpost wijzigen in een kopie van het grootboek en verifiëren dat het cijfer exact met dat bedrag meebeweegt. En als het getal over drie maanden wordt betwist, vertelt de snapshot-timestamp tegen welke versie van de waarheid het is berekend.

Kan de pilot niets vergelijkbaars produceren, dan is de eerlijke bevinding dat de copilot een heel goed schrijfhulpmiddel is dat op cijfers zit die niemand kan verdedigen.

## Daarna richt je hem op het echte grootboek

De demo-export is voorbereid door een mens die wist wat de demo nodig had. Het productiegrootboek is voor niemand voorbereid. In de auditweek vraag ik om een geanonimiseerde kopie van een echt afgesloten periode en een echte open periode, en het verschil daartussen is waar de meeste bevindingen uit komen.

Wat er doorgaans opduikt: een rekeningschema dat in mei is geherstructureerd, waardoor twaalf maanden vergelijkende cijfers via een conversietabel lopen die in de spreadsheet van één analist woont. Kostenplaatsen die na een reorganisatie zijn omgedoopt, met de oude namen nog aanwezig in regels uit voorgaande perioden. Handmatige journaalposten geparkeerd op een tussenrekening omdat de juiste verwerking nog ter discussie stond. Een correctieperiode 13 die de pipeline leest als dertiende maand en dubbel meetelt in het jaarcijfer. Een periode die na afsluiting weer is heropend, zodat het cijfer in het board pack van vorige maand niet meer overeenkomt met wat het grootboek vandaag teruggeeft, en beide verdedigbaar zijn als je weet waarom.

Niets daarvan is een modelprobleem. Het is hetzelfde gat in datagereedheid waar ik over schreef in de [data gereedheid checklist voor AI-features](/blog/ai-feature-data-readiness-checklist), behalve dat de output hier een getal met een euroteken ervoor is, wat de prijs van een fout verhoogt. Een pilot die alleen de schone export heeft gezien, is niet getest. Die is gerepeteerd.

## Wie tekent af voordat de board het cijfer ziet?

Stel die vraag rechtstreeks aan de eigenaar van de pilot en luister of je een naam hoort. In de meeste pilots is het antwoord een rol ("finance kijkt ernaar"), wat meestal betekent dat de stap die eerst auteurschap was nu review is, en review verslechtert snel zodra de concepten meestal goed zijn. Mensen stoppen met controleren wat negen keer achter elkaar klopte. Dat is het echte financial AI copilot risk in een interne rapportageworkflow: geen spectaculaire hallucinatie, maar een oplettende controle die is vervangen door een vluchtige blik.

De oplossing is niet meer menselijk toezicht in abstracte zin. Het is een specifieke reviewer, een specifiek artefact om te reviewen, en een reden om te kijken. In de praktijk betekent dat: de copilot laat zien wat er is veranderd sinds de vorige versie van dit cijfer, markeert welke regels hij niet volledig kon herleiden, en legt vast wie goedkeurde vóór export. Een reviewer die een diff en drie gemarkeerde regels krijgt, controleert die ook echt. Een reviewer die een afgerond verhaal van acht pagina's krijgt, scant het.

Voor interne managementrapportage is de bindende beperking meestal je eigen interne beheersingskader en wat je accountant onderbouwd wil zien, eerder dan een AI-specifieke regel. Het ontwerp van de aftekenstap is dus een finance-beslissing die engineering moet implementeren, en die hoort vóór de launch genomen te worden, niet na het eerste verkeerde cijfer.

## De bevinding die een pilot het snelst stopt

Pak het board pack van vorig kwartaal, de ondertekende versie. Stel de copilot de twintig vragen die dat pack beantwoordt, op het grootboek zoals het er toen stond. Vergelijk dan cijfer voor cijfer.

Ik heb deze test nog nooit gedraaid zonder iets te vinden, en het resultaat dat een pilot abrupt tot stilstand brengt, is niet een grote afwijking. Het is dat de copilot een cijfer niet kan reproduceren dat hij de dag ervoor correct opleverde. Non-determinisme in output die cijfers draagt, is geen tuningprobleem dat je later wegpoetst, om redenen die ik uitwerk in [waarom LLM-non-determinisme niet alleen temperature is](/blog/llm-non-determinism-production). Het betekent dat er geen versie van deze feature bestaat waar je je handtekening onder kunt zetten.

Wil je de goedkope variant hiervan zelf draaien voordat je iemand erbij haalt: de eerste checks uit [de AI POC zelfaudit](/blog/ai-poc-self-audit-checklist) zijn direct toepasbaar, en de hallucinatie-triage in [het veldboek voor het eerste uur](/blog/llm-hallucination-in-production) vertelt je of je naar een retrieval- of een generatieprobleem kijkt.

## Hoe "klaar" er hier uitziet

Een rapportagecopilot die ik in de buurt van een echt board pack zou laten komen, heeft een duidelijke taakverdeling: deterministische queries produceren elk cijfer, het model schrijft proza over cijfers die het niet heeft verzonnen, en elk getal draagt een trace die een controller terug kan volgen naar regels. Hij heeft een reconciliatiesuite die bij elke deploy tegen de proefbalans loopt en de build laat falen bij een verschil, geen menselijke steekproef. Hij weigert, zichtbaar, als de consolidatie incompleet is. En er is één persoon met naam die goedkeurt voor export, kijkend naar een diff in plaats van naar een afgerond document.

Daar komen is zelden een herbouw. Het is meestal rekenwerk uit het model halen, herkomst toevoegen aan de querylaag, en een aftekenstap opschrijven waarvan iemand aannam dat die al bestond.

Daar is de [POC Audit](/services) van één week voor gemaakt: een reconciliatieronde tegen je bronsystemen, hallucinatietests op cijfers met echte in plaats van demodata, en een schriftelijk rapport met een 90-dagenplan dat je kunt doorgeven aan wie het budget moet goedkeuren. Heb je een rapportagecopilot die op de schone export werkt en staat hij op het punt om op het echte grootboek te worden gericht, dan [nemen we graag contact](/contact) voordat die eerste rapportage de deur uit gaat.
