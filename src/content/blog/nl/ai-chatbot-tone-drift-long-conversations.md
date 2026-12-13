---
title: "Waarom de AI chatbot toon verschuift na beurt twaalf in productie"
description: "Lees hoe en waarom de AI chatbot toon verschuift tijdens lange gesprekken, wat de oorzaak is, en hoe je het meet en verhelpt met re-anchoring."
published: "2026-12-13"
tags: ["AI chatbot", "conversation drift", "LLM in productie", "prompt engineering", "LLM observability"]
ogImage: "/images/blog/ai-chatbot-tone-drift-long-conversations/cover.jpg"
primaryService: "hardening"
---
Beurt drie: twee zinnen, de verwijzing naar het beleidsdocument erin, de verplichte regel "ik kan geen juridisch advies geven" aan het eind, geen emoji. Beurt achttien: vier alinea's, geen beleidsverwijzing, geen disclaimer, en een opgewekt "Hopelijk helpt dit!" dat nergens in de system prompt staat. Zelfde model, zelfde temperature, zelfde gebruiker, zelfde sessie. Dat is het moment waarop de AI chatbot toon verschuift, en het is een andere faalklasse dan hallucinatie of context window overflow, met een andere fix.

De reden dat dit onzichtbaar meegaat naar productie is dat vrijwel niemand beurt vijftien evalueert. Eval sets worden gebouwd als input/output-paren, één shot per stuk, omdat de tooling dat makkelijk maakt. Een copilot kan 200 single-turn cases halen op 94% en alsnog instorten in de vijfde minuut van een echt gesprek, zonder dat je CI er één woord over zegt.

Ik word hiervoor gebeld nadat de klacht in een specifieke vorm binnenkomt: "in de demo ging het prima." Demo's zijn kort. Echt gebruik niet.

## Zo zie je in een transcript dat de AI chatbot toon verschuift

Voordat je gaat theoretiseren over mechanismen: lees tien lange transcripten van begin tot eind. Niet de gevlagde, juist de gewone. Je zoekt de beurt waar het gedrag veranderde, en die verandering is meestal één van vier dingen.

Formatregels gaan als eerste. JSON wordt JSON verpakt in proza, de bulletlimiet wordt niet meer gerespecteerd, de verplichte secties verdwijnen één voor één. Dan de constraints: de regel "noem nooit een specifiek product" houdt elf beurten stand en dan opeens niet meer. Dan het register: de merkstem (bondig, geen uitroeptekens, formeel Nederlands) glijdt richting het standaard assistent-register van het model, dat warmer, langer en verontschuldigender is dan alles wat jij hebt opgeschreven. En dan lengte-inflatie, het betrouwbaarste vroege signaal dat ik ken. Een gemiddelde responslengte in tokens die beurt na beurt oploopt binnen één sessie is drift die je in een grafiek kunt zetten zonder ook maar één judge model.

Waar je níét naar zoekt is falende retrieval of feiten die omvallen. Worden antwoorden zelfverzekerd onjuist, dan is dat een ander onderzoek, en de [hallucinatie-veldgids](/blog/llm-hallucination-in-production) is de snellere route. Wordt het gesprek afgekapt, gaat het zichzelf herhalen, of vergeet het iets dat bij beurt twee expliciet is gezegd, dan kijk je waarschijnlijk naar [context window overflow](/blog/context-window-overflow-production), met een eigen vingerafdruk: het verlies is abrupt en correleert met tokenaantal, niet met beurtaantal. Drift is geleidelijk en correleert met beurten.

## Waarom instructieopvolging afneemt met beurten, niet alleen met tokens

De system prompt wordt niet verwijderd. Hij staat er bij beurt twintig nog steeds, byte voor byte, in de request. Wat verandert is zijn aandeel in de aandacht van het model ten opzichte van alles wat zich erna heeft opgestapeld. Bij beurt twee is de conversatie een paar honderd tokens geschiedenis tegenover een system prompt van 900 tokens. Bij beurt twintig is het misschien 12.000 tokens geschiedenis, grotendeels de eigen eerdere output van het model, en allemaal recenter dan de instructies. Recency is geen bug die de labs vergeten zijn te fixen; het is precies wat conversatie überhaupt laat werken.

![Waarom de AI chatbot toon verschuift na beurt twaalf in productie](/images/blog/ai-chatbot-tone-drift-long-conversations/1.jpg)

Het tweede mechanisme is erger, en dat is degene die teams missen. Het model conditioneert op zijn eigen eerdere beurten. Zodra antwoord twaalf lang uitvalt en eindigt met een vriendelijke afsluiter, is die afsluiter nu in-context bewijs over hoe deze assistent schrijft. Beurt dertien heeft dertien voorbeelden van de verschoven stijl en één abstracte instructie die iets anders zegt. Elke kleine afwijking wordt een few-shot demonstratie voor de volgende afwijking. Dit is het compounding-deel, en het verklaart waarom drift versnelt in plaats van afvlakt: system prompt dilution en zelfconditionering trekken dezelfde kant op.

Gepubliceerd onderzoek bevestigt de vorm hiervan, wat telt als je budget moet verdedigen. Meta's Multi-IF trok IFEval door naar een multi-turn, meertalige setting en vond dat de nauwkeurigheid van instructieopvolging monotoon daalt van de eerste naar de derde beurt, bij elk getest model, in een benchmark die maar drie beurten diep gaat. De "lost in conversation"-lijn uit 2025 vond substantiële degradatie wanneer dezelfde informatie verspreid over beurten wordt aangeleverd in plaats van in één keer, zelfs op taken die de modellen single-turn betrouwbaar oplossen. Als meetbare LLM instruction following degradation al bij beurt drie zichtbaar is in een gecontroleerde benchmark, ga er dan van uit dat jouw productie-assistent bij beurt twintig daar ruim voorbij is. Hier is geen lange context voor nodig. Dit gebeurt binnen 8k tokens.

## De fix die logisch voelt en niet werkt

De reflex is de window de schuld geven en een grotere kopen. Ik heb teams zien migreren van een 32k-model naar een 200k-model specifiek om multi-turn conversation drift op te lossen, zonder enig resultaat, omdat er om te beginnen niets werd weggegooid. Een groter window verandert wat je kunt bewaren, niet wat het model zwaarder weegt. Stuur een volledige conversatie van 180k tokens mee en je hebt de system prompt een kleiner aandeel van de input gemaakt, niet een groter. De upgrade maakt drift meestal iets erger en verdrievoudigt de kosten per beurt.

De tweede reflex is de system prompt harder herschrijven. Meer nadruk, hoofdletters, "ALTIJD" en "NOOIT", een herinnering dat de regels niet onderhandelbaar zijn. Dat levert een echte verbetering op in tests en een kleinere in productie, omdat je een signaal versterkt dat verdund wordt in plaats van de verdunning te verminderen. Het is één keer de moeite waard, goedkoop, en het is niet de fix.

## Re-anchoring, en wat het per beurt kost

De ingreep die wel werkt is structureel: zet de constraints periodiek opnieuw in de prompt, zodat ze recent zijn en niet alleen aanwezig. De goedkope variant is een kort constraint-blok dat als laatste bericht vóór de generatie wordt toegevoegd, ná de conversatiegeschiedenis, met daarin de drie tot zes regels die er echt toe doen (format, verboden acties, register, verplichte disclaimer). Niet de hele system prompt. Die bestaat grotendeels uit context en rolkader, en 900 tokens per beurt opnieuw versturen is hoe je een drift-bug verandert in een kosten-bug.

In de praktijk ziet de vorm die ik pak er zo uit:
[system prompt: rol, context, volledige regels]          # gecached, ongewijzigd
[conversatiegeschiedenis: beurt 1..n]
[reminder-blok: 60-120 tokens, alleen harde constraints] # re-anchor
[huidig gebruikersbericht]

Drie beslissingen die je bewust moet nemen:

- **Cadans.** Elke beurt is het simpelst en het goedkoopst om over te redeneren. Elke derde beurt, of pas voorbij een beurtdrempel, bespaart tokens en geeft drift ruimte om te beginnen. Ik begin standaard vanaf beurt vier elke beurt en meet of afbouwen pijn doet.
- **Inhoud.** Alleen machine-controleerbare constraints horen in het reminder-blok. Kun je er geen assertie voor schrijven, dan is het waarschijnlijk rolkader en hoort het in de gecachte system prompt.
- **Caching.** Houd het reminder-blok ná de variabele geschiedenis zodat het je prefix cache niet invalideert, of accepteer dat je volle inputprijs betaalt over een groeiende prompt. Deze beslissing beweegt de kosten per gesprek meer dan de modelkeuze doet.

Reken op ongeveer 60 tot 150 extra input-tokens per beurt bij een strak afgebakende reminder. Tegen een geschiedenis van 10.000 tokens is dat ruis. Tegen een gesprek van drie beurten is het verspilling, en precies daarom verdient de beurtdrempel zijn plek.

## Compaction ruilt echte nuance in voor een kortere geschiedenis

De andere hefboom is krimpen wat tussen de system prompt en de huidige beurt in staat. Vat beurt één tot en met twaalf samen in een state-blok van 300 tokens, houd de laatste drie beurten woordelijk, en de verdunningsratio verbetert meteen. Je verliest er ook dingen mee, en die verliezen zijn specifiek in plaats van willekeurig. Exacte getallen die de gebruiker noemde worden afgerond of vallen weg. Negatieve constraints van de gebruiker ("niet het kantoor Rotterdam") overleven slechter dan positieve. De eigen formulering van de gebruiker verdwijnt, wat telt als vervolgstappen afhangen van de geciteerde bewoording.

Compaction en re-anchoring lossen verschillende helften van hetzelfde probleem op, en beide hebben hun eigen faalmodus. Samenvatten introduceert een tweede generatiestap waarvan de output per run varieert, dus je hebt een extra bron van [non-determinisme](/blog/llm-non-determinism-production) toegevoegd in een gesprek dat al lastig reproduceerbaar was. Houd het state-blok aan een schema met verplichte velden (entiteiten, bevestigde feiten, open constraints, beslissingen) in plaats van vrij proza, en bewaar de ruwe geschiedenis voor replay.

## Drift meten betekent beurt vijftien scoren, niet beurt één

Alles hierboven is oncontroleerbaar zolang je evals prompts draaien in plaats van gesprekken. De bouw is niet exotisch:

1. Neem 15 tot 25 echte gespreksskeletten uit je productielogs, de lange, en maak van elk een gescript gebruikersscript van 15 tot 25 beurten. Gescript, niet een user-simulator model, in elk geval in het begin. Je wilt de inputkant deterministisch zodat de outputkant het enige is wat beweegt.
2. Definieer per beurt asserties voor de harde constraints. Formatgeldigheid, verboden frases, disclaimer aanwezig, responslengte binnen een band, taal klopt. Dat zijn goedkope deterministische checks en ze vangen het meeste van de drift.
3. Scoor register met een LLM judge tegen drie tot vijf ankervoorbeelden van de juiste stem, maar pas nadat de deterministische checks slagen, en rapporteer het als apart getal.
4. Rapporteer per beurt, niet als gemiddelde. Eén pass rate over alle beurten verbergt precies het ding waar je op jaagt. Het bruikbare artefact is een curve: adherence per beurtindex. Vlak is gezond. Een dalende lijn vanaf beurt zes is je bug, met een getal eraan.

Draai die curve als gate op dezelfde plek waar je [promptversiebeheer en regressietests](/blog/prompt-versioning-regression-testing) al staan, want re-anchoring-logica is promptlogica en gaat stilletjes regresseren zodra iemand de template opruimt. In productie is de lichtgewicht proxy responslengte per beurtindex plus violation rate per beurtindex, beide goedkoop te emitten vanuit dezelfde instrumentatie die je [LLM-observability](/blog/llm-observability-production-monitoring) al verzamelt. Chatbot persona drift in productie is een van de weinige faalmodi die je echt kunt vangen voordat een gebruiker hem beschrijft, omdat hij een monotone signatuur heeft.

## Hardening-werk, geen promptherschrijving

Verschijnt drift alleen bij een handvol randgevallen en zijn je constraints zachte voorkeuren, besteed dan een middag aan de prompt en ga verder. Zijn de constraints compliance-relevant, zijn lange sessies het normale gebruikspatroon, of kan niemand je op dit moment vertellen hoe adherence er bij beurt vijftien uitziet, dan brengt een promptherschrijving je er niet. Je hebt een beurt-bewuste eval harness nodig, een re-anchoring- en compaction-strategie gekozen tegen gemeten kosten, en monitoring die de curve bewaakt.

Dat is een [Production Hardening](/services)-traject: drie tot zes weken, evals en monitoring en de deploy eromheen, gericht op een feature die in dev werkt en degradeert onder echt gebruik. Klinkt het achttiende bericht van je chatbot niet meer als het bericht dat je hebt opgeleverd, [stuur me een transcript](/contact) en dan weten we vrij snel welke helft van dit verhaal het is.
