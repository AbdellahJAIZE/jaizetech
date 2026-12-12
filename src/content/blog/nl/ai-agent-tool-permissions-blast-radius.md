---
title: "AI-agent permissies: ontwerp ze in code, niet in de prompt"
description: "AI-agent permissies horen in code, niet in een system prompt. Drie poorten, omkeerbaarheid en logging voor agents met echte schrijfrechten."
published: "2026-12-12"
tags: ["AI-agent permissies", "agent security", "tool scoping", "production hardening", "AI-agents"]
ogImage: "/images/blog/ai-agent-tool-permissions-blast-radius/cover.jpg"
primaryService: "hardening"
---
Het antwoord is een lijst die je schrijft voordat de agent ooit draait. Eén regel per tool die de agent kan aanroepen, met wat die tool raakt, of het effect terug te draaien is, en door welke van drie poorten de call gaat: automatisch uitvoeren, als dry-run uitvoeren, of stoppen en op een mens wachten. AI-agent permissies zijn een artefact van je deploy, eigendom van je code, niet iets wat het model op inference-moment uitonderhandelt.

Dat klinkt vanzelfsprekend tot je kijkt hoe agents met echte schrijfrechten in de praktijk live gaan. De grenzen staan in de system prompt ("geef nooit een refund boven €50 zonder eerst te checken"), de tool hangt aan een API-key met dezelfde scope als de rest van de backend, en de bevestigingsstap is een zin die het model zelf schrijft over wat het gaat doen, voordat het het doet. Drie zachte lagen op één harde capability.

Hieronder staat de workflow die ik doorloop als een team me vertelt dat hun agent al mail kan versturen, refunds kan uitgeven of naar een productietabel kan schrijven. Het kost een paar dagen, geen kwartaal, en het is bijna altijd het eerste wat ik doe in een hardening-traject op een agentic systeem.

## AI-agent permissies zijn een grens in code, geen instructie in tekst

Een prompt is een verzoek. Het model kan er 998 van de 1.000 keer aan gehoorzamen en die twee overige keren gebeuren alsnog voor de ogen van een klant. Erger: de prompt is bereikbaar voor alles wat in het context window komt, en dat zijn opgehaalde documenten, ticketteksten en de output van de vorige tool-call van de agent zelf. Als een grens alleen bestaat als tekst naast niet-vertrouwde tekst, is het geen grens. Ik heb eerder opgeschreven [waarom je system prompt geen slot is](/blog/prompt-injection-production-guardrails), en tool-autorisatie is precies waar dat argument geld gaat kosten.

Het helpt om scherp te zijn over welk faalpatroon je nu eigenlijk repareert, want in postmortems lopen deze vier door elkaar:

- **Prompt-injectie** is manipulatie van input. De tekst van iemand anders verandert wat de agent besluit te doen.
- **Tool calling fouten** zijn uitvoeringsbugs: verkeerd schema, verkeerd argument, gehallucineerde toolnaam, stille retry. Daarover schreef ik in [succesvolle call, mislukte actie](/blog/llm-tool-calling-failures-production).
- **Agent loops** zijn op hol geslagen iteratie, het [ticket met 340 calls](/blog/ai-agent-loop-guardrails-production) dat €40 kost en elf keer hetzelfde record aanraakt.
- **Autorisatie** is geen van die drie. Het is de vraag wat de agent mág doen op het moment dat hij zich perfect gedraagt en de juiste tool met de juiste argumenten aanroept, om de verkeerde reden.

Je kunt die eerste drie allemaal oplossen en nog steeds een agent hebben die één zelfverzekerd correcte tool-call verwijderd is van een mailing naar 400 klanten. Dat gat wil je dichthebben voor de launch, niet erna.

## Inventariseer wat de agent kan, niet wat de demo aanraakte

Begin in de code, niet in het architectuurplaatje. Open het tool-register en tel de entries. Open daarna elke MCP-server waar de agent aan hangt en tel de tools die elke server blootgeeft, want de agent ziet ze allemaal, of je demo-pad ze ooit heeft geraakt of niet. Het verschil is meestal groot: een pilot die zes tools gebruikt tegen een register van drieëntwintig is volstrekt normaal.

![AI-agent permissies: ontwerp ze in code, niet in de prompt](/images/blog/ai-agent-tool-permissions-blast-radius/1.jpg)

Drie dingen worden in die telling structureel gemist.

**De scope van de credential, niet van de functie.** Je tool `update_crm_contact` neemt een contact-ID en drie velden. Prima. De token waarmee die tool authenticeert kan ook pipelines verwijderen en de volledige contactendatabase exporteren, omdat hij uit hetzelfde service-account komt als de nachtelijke sync. De functiesignatuur is niet de grens; de token is de grens. Schrijf op wat de key kan, en versmal hem dan. Een gescopete key per tool is vervelend om in te richten en voorkomt meer incidenten dan welke promptwijziging ook.

**Generieke tools.** Eén `execute_sql`, `http_request` of `run_shell` laat je hele inventarisatie inklappen tot één regel waarop staat "alles". Heeft de agent een algemene SQL-tool op een read-write connectie, dan is het eerlijke antwoord in de omkeerbaarheidskolom "nee". Vervang hem door benoemde, geparameteriseerde operaties, of route hem via een read-only replica en accepteer dat het schrijfpad expliciet gemaakt moet worden.

**Indirecte acties.** Een tool die alleen een rij in `outbound_messages` schrijft lijkt onschuldig tot je ziet dat een worker die tabel elke 60 seconden leegtrekt naar SendGrid. De echte capability van de agent is "mail versturen", één stap verderop. Volg elke schrijfactie naar wat hem consumeert. Dit is agent tool scoping in de letterlijke zin: de scope is het effect, niet de call.

## Sorteer op omkeerbaarheid en kosten, niet op onderbuikgevoel

Intuïtie rangschikt tools slecht. `delete_draft` klinkt alarmerend en is triviaal te herstellen uit een soft-delete kolom. `send_email` klinkt routineus en is permanent onomkeerbaar op het moment dat het in een menselijke inbox landt. Rangschik op twee assen die je daadwerkelijk kunt beoordelen.

Omkeerbaarheid heeft drie eerlijke niveaus:

1. **Terug te draaien door code.** Soft deletes, geversioneerde records, een statusveld dat je terug kunt zetten, alles wat in een queue staat die jij beheert met een vertraging erop.
2. **Terug te draaien door een mens, met moeite.** Een refund die je opnieuw kunt afschrijven, een agenda-uitnodiging die je kunt annuleren, een Slack-bericht dat je binnen een paar minuten kunt aanpassen. Herstelbaar, maar iemand betaalt in tijd en geloofwaardigheid.
3. **Niet terug te draaien.** Afgeleverde mail en sms. Betalingen die zijn vastgelegd en afgewikkeld. Webhooks die een derde partij al heeft verwerkt. Alles dat een klant al gelezen heeft. Alles dat een systeem heeft getriggerd dat niet van jou is.

Kosten vragen om twee getallen, niet één. Eerst de ergste losse call: de hoogste refund die de tool kan uitgeven, de grootste ontvangerslijst die de mailtool accepteert. Daarna, en dit is het getal dat teams overslaan, de ergste tien minuten. Als de tool twee keer per seconde aangeroepen kan worden en niets dat stopt, dan is je blast radius ruwweg 1.200 acties, niet één. Die twee getallen zijn de hele businesscase voor de poorten, en het zijn de getallen die ik aan een CTO laat zien, omdat ze de vertaling uit engineering overleven.

Een nuttige dwangvraag per regel: als dit 50 keer verkeerd afgaat op zondagnacht om 03:00, wie merkt het, hoe lang duurt dat, en hoe ziet de opruiming er maandag uit?

## Drie poorten, en wat promotie verdient

Elke regel landt in precies één van drie poorten. De poort wordt geëvalueerd door jouw code op de call site, vóór de tool uitvoert, zonder dat het model eraan meedoet.

**Auto-run.** Omkeerbaar, idempotent, begrensd in kosten, en gedekt door evals. Reads, zoekacties, concepten aanmaken, statusopvragingen. Het grootste deel van je register hoort hier te eindigen, anders is je agent een heel langzaam formulier.

**Dry-run.** De tool bouwt zijn exacte payload, valideert die tegen schema en policy, en geeft de payload plus een voorspeld effect terug in plaats van uit te voeren. Dry-run agent actions zijn de poort die ik het minst geïmplementeerd zie en het meest mis, want hiermee kun je twee weken meekijken met wat een agent wíl schrijven op echt productieverkeer, voordat je er één van laat landen. Eén detail dat ertoe doet: geef het dry-run resultaat terug aan het model als een eerlijk gelabelde simulatie. Geef je het een nep-success, dan rapporteert het voltooid werk aan de gebruiker en wordt je transcript fictie.

**Human-approve.** Onomkeerbaar, of boven een drempel op de kostenas, of rakend aan een segment met named accounts waar één verkeerde actie een commercieel probleem is in plaats van een supportticket.

python
TOOLS = {
  "search_orders":   Tool(gate=AUTO,    reversible=True),
  "draft_reply":     Tool(gate=AUTO,    reversible=True),
  "update_crm":      Tool(gate=DRY_RUN, reversible="code"),
  "issue_refund":    Tool(gate=APPROVE, reversible="human",
                          auto_below=Money("25.00")),
  "send_email":      Tool(gate=APPROVE, reversible=False,
                          max_recipients=1),
}

Promotie wordt verdiend, niet bepleit. Een actie schuift van approve naar dry-run, of van dry-run naar auto, als twee dingen waar zijn: je hebt een paar honderd gelogde beslissingen waarin de menselijke beoordelaar het eens was met de voorgestelde payload van de agent, en je hebt een technisch herstelpad toegevoegd (een vertraging, een soft delete, een conceptstatus) zodat het ergste geval opruimen werd in plaats van schade. Omkeerbaarheid in een tool engineeren is vaak goedkoper dan het oordeel bouwen om correct te beslissen, en het is de zet waar ik als eerste op aandring.

## Vraag het model niet om het model goed te keuren

Het patroon dat ik blijf weghalen: de agent genereert een zin die beschrijft wat hij gaat doen, de gebruiker zegt ja, en de agent roept daarna de tool aan. Daar zijn twee dingen stuk. De beschrijving is gegenereerde tekst die niet gebonden is aan de argumenten, dus die kan afwijken (goedgekeurd: "refund €25 op order 8812"; uitgevoerd: `amount=250`, omdat de serialisatiestap en de prozastap twee losse generaties zijn). En alles wat in de context kan injecteren kan ook de bevestiging produceren, want die bevestiging is gewoon meer tokens.

LLM action authorization moet buiten het model gebeuren, op de geserialiseerde payload:

- Jouw code onderschept de tool-call en rendert de goedkeuringsinterface uit de **daadwerkelijke argumenten**, niet uit een samenvatting van het model.
- Goedkeuring geeft een single-use token uit, gebonden aan een hash van exact die payload, met een korte geldigheid.
- De tool weigert uit te voeren zonder passend token. Een opnieuw gegenereerde call met één gewijzigd veld faalt dicht.

Dit repareert ook het stillere probleem waarbij een gebruiker stap vier van een plan goedkeurt en de agent dat behandelt als instemming met stap vijf tot negen.

## Log de poging, niet alleen het antwoord

De meeste agent-logging legt het gesprek vast: prompts, completions, misschien tokencounts. Dat vertelt je wat de agent zei. Na een incident moet je binnen minuten kunnen aantonen wat hij déed, en bij wie.

Log één record per poging tot tool-call, los van de trace: toolnaam, geredacteerde argumenten, welke poort geraakt werd en waarom, de identiteit van de goedkeurder als die er was, de beslissing, het ID dat het achterliggende systeem teruggaf, en de latency. Dat teruggegeven ID is het deel dat mensen vergeten, en het is precies wat je in staat stelt finance een lijst van 37 refund-ID's te geven in plaats van de belofte dat het "vermoedelijk maar een paar" waren. De vraag "welke sessies hebben tussen 14:10 en 14:50 een refund uitgegeven, en welke daarvan zijn geland" in één query kunnen beantwoorden is het verschil tussen een beheerst incident en een week archeologie. Dezelfde eis duikt op in security reviews, en daarom reken ik het tot [het audit trail werk](/blog/ai-audit-trail-production-logging) en niet tot nice-to-have observability.

## De kill switch moet midden in een gesprek werken

"We kunnen opnieuw deployen met die tool eruit" is geen kill switch. Een rollout kost minuten die je niet hebt, en sessies die al lopen houden hun oude register.

Evalueer toolbeschikbaarheid per call tegen een flag store, niet eenmalig bij het starten van de sessie. Dan werkt het intrekken van `issue_refund` bij de volgende call in elke levende sessie. Wordt een ingetrokken tool aangeroepen, geef dan een gestructureerde tool-error terug die zegt: niet beschikbaar, niet opnieuw proberen, meld het aan de gebruiker. Geef je niets bruikbaars terug, dan blijft de agent het proberen tot hij je loop-limiet raakt, en daarmee verander je een schone intrekking in een ander incident.

Twee dingen maken een AI agent kill switch echt. Een vertraging op onomkeerbare acties (zestig seconden in een outbox voor mail, langer voor alles wat gebatcht wordt) betekent dat intrekken ook kan terughalen wat nog niet weg is. En credential-revocatie als tweede laag, want een flag die afhankelijk is van de gezondheid van je eigen service helpt weinig als je eigen service het probleem is. Test beide volgens een schema, met de drill vastgelegd in [het incidentrunbook](/blog/ai-incident-response-runbook), of je ontdekt op de dag zelf dat de flag vijftien minuten gecached stond.

## Waar dit in een hardening-sprint landt

Permissietiers, dry-run modes, approvals die aan de payload gebonden zijn, logging op actieniveau en een kill switch die je ook echt een keer in paniek hebt overgehaald: dat is de kern van een Production Hardening traject, drie tot zes weken op een agent die in dev al werkt, met guardrails en een gehardende deploy als resultaat in plaats van een bijna-ongeluk als anekdote. Heeft jouw agent vandaag schrijfrechten en kost de inventarisatiestap hierboven je meer dan een uur omdat niemand zeker weet wat hij kan bereiken, dan is dat het signaal. De scope staat op de [servicespagina](/services), en via [contact](/contact) kun je je setup beschrijven als je wilt weten in welke poort elk van je tools hoort.
