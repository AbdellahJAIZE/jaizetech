---
title: "AI build cloudaccount eigenaar: wie heeft echt root?"
description: "Wie is AI build cloudaccount eigenaar bij jouw project? Vier accounts, vier beslissingen, en één overdracht die niet in de launchweek hoort."
published: "2026-12-26"
tags: ["cloudaccount", "AI build", "IAM", "leverancierscontract", "infrastructuur"]
ogImage: "/images/blog/ai-build-cloud-account-ownership/cover.jpg"
primaryService: "ai-features"
---
Pak de SOW erbij die op je bureau ligt en zoek op het woord "account". De meeste AI-buildcontracten die ik ter review krijg bevatten een zin in de trant van "Leverancier deployt de Oplossing naar een productieomgeving en verschaft Opdrachtgever toegang", en verder niets. Die ene zin is de volledige specificatie van wie **AI build cloudaccount eigenaar** is in een project van zes tot twaalf weken, en hij zegt niets over wélk AWS-account, wie root heeft, wiens creditcard onder de factuur hangt, of wat "toegang" betekent als de samenwerking eindigt.

Het patroon dat erop volgt is consistent. Het product draait prima. Elf maanden later moet iemand een key roteren, of wil finance de cloudkosten onder het eigen commitment-kortingscontract hangen, of wordt het contract met de leverancier niet verlengd. Op dat moment is het root-accountadres `aws@leverancier.nl`, staat de Terraform-state in een private S3-bucket binnen de AWS Organization van de leverancier, hoort de OpenAI API-key bij de organisatie van de leverancier, en kunnen de engineers van de klant productie alleen aanraken via een rol die de leverancier heeft aangemaakt en kan verwijderen.

Daar zit geen kwade wil achter. Dit is wat er gebeurt als de deploy-infrastructuur op dag twee wordt opgezet door degene die het op dag drie werkend moet hebben, en niemand vastlegt wie eigenaar is van het resultaat. De oplossing is geen clausule. Het is een reeks setupbeslissingen waarvan het merendeel in de eerste week moet vallen, plus één overdracht die in een specifieke week moet plaatsvinden en die nooit de launchweek is.

## De root-accountvraag die niemand stelt in de kickoff

In de kickoff komen scope, mijlpalen, datatoegang, het model en soms een securityreview langs. Ik heb er veel bijgezeten en ik kan op één hand tellen hoe vaak iemand vroeg: in welk cloudaccount deployt dit, en wie heeft daar root?

Stel die vraag en je krijgt een van drie antwoorden. Het eerlijke is "het jouwe, jij maakt het aan vóór week één en nodigt mij uit". Het handige is "het onze, dat gaat sneller, we migreren later wel". Het vage is "dat regelen we bij oplevering", wat het handige antwoord is met vertraging erop.

"We migreren later wel" klopt technisch en is operationeel duur. Een member-account uit een AWS Organization halen vereist een eigen betaalmethode en supportplan, en het verhuist niets dat in het management-account leeft: SCP's, de geconsolideerde factuurhistorie, centrale CloudTrail, de Config-regels op organisatieniveau. Azure-subscriptions overzetten naar een andere tenant breekt elke roltoewijzing en managed identity die aan de oude tenant hing, dus elke service die met een managed identity authenticeerde moet opnieuw worden bedraad. Een GCP-project tussen organisaties migreren kan, maar IAM-bindings die naar groepen van de oude organisatie verwijzen gaan niet mee. In alle drie de gevallen doe je een ongeplande infrastructuurmigratie, met een model in productie, precies op het moment dat de relatie ongemakkelijk is geworden.

Maak dat account eerst aan. Het kost twintig minuten en het is het meest effectieve dat een oprichter kan doen voordat hij een AI-build tekent.

## Wie AI build cloudaccount eigenaar is, beslis je vier keer

"Wiens cloudaccount" klinkt als een vraag met één antwoord. Een AI-feature in productie raakt minstens vier verschillende accountachtige dingen, en voor elk daarvan moet je eigenaarschap apart beslissen, omdat de overdrachtsmechaniek per stuk anders werkt.

![AI build cloudaccount eigenaar: wie heeft echt root?](/images/blog/ai-build-cloud-account-ownership/1.jpg)

**Het cloudaccount** (AWS, Azure, GCP). Hier zitten compute, databases, vector store, object storage, netwerk en logs. Dit moet vanaf dag één van de klant zijn, aangemaakt onder de eigen organisatie van de klant, met een root-mailadres op een distributielijst die de klant beheert en niet op een persoonlijke mailbox.

**Het account bij de modelprovider** (OpenAI, Anthropic, Azure OpenAI, Mistral). Dit wordt structureel over het hoofd gezien, want het is "maar een API-key". Eraan hangen je rate limits, je usage tier, je verbruikshistorie, je verwerkersovereenkomst en, in de EU, de regio-routingafspraken die je hebt bedongen. Een key uit de organisatie van de leverancier betekent dat je doorvoerplafond en je juridische positie bij iemand anders liggen. Denk je al na over waar bedrijfsdata juridisch heen mag, dan weegt [de AVG-lezing voor Nederlandse teams](/blog/company-data-openai-gdpr-netherlands) zwaarder dan in welk account de key zit, maar het account bepaalt wel wie de overeenkomst heeft getekend.

**Het source- en CI-account** (GitHub, GitLab, Azure DevOps). De repository hoort in de organisatie van de klant te staan, niet in een leveranciersorganisatie waar de klant als collaborator is toegevoegd. CI-runners in de org van de leverancier houden de deploycredentials vast, waardoor het deploy-pad zelf leveranciersbezit is, zelfs als het cloudaccount dat niet is.

**De observability- en overige accounts.** Langfuse of LangSmith, Sentry, de log sink, de alerting tool, de managed vector database als je die gebruikt. Die stapelen zich stilletjes op en elk ervan is een stukje operationele historie dat je kwijt bent als het op een leveranciersmailadres is aangemaakt.

Vier accounts, dus vier eigenaren om schriftelijk te benoemen. De opleverclausule in de SOW zou ze moeten opsommen in plaats van te wijzen naar "toegang", wat precies het punt is in [waarom een opleverclausule niet "redelijk" mag zeggen](/blog/ai-build-handover-clause-sow).

## IAM-rollen zijn het opleverartefact, geen extraatje

Bezit de klant het cloudaccount en werkt de leverancier daarbinnen, dan is de vorm van die toegang het ding dat je werkelijk koopt en het ding dat je werkelijk teruggeeft.

Wat ik bij builds inricht, vanaf de eerste commit:
Cloudaccount klant (eigen org, eigen root, eigen billing)
├── OrganizationAccountAccessRole  → alleen admins van de klant
├── BuildEngineerRole              → leverancier, assumed via external ID,
│                                    beperkt tot de resources van het product
├── GitHubActionsDeployRole        → OIDC-trust naar de repo van de klant,
│                                    nergens langlevende keys
└── ReadOnlyAuditRole              → engineers van de klant, vanaf week één

Drie eigenschappen maken hiervan een opleverartefact in plaats van een gunst. De leveranciersrol wordt assumed en is geen user met permanente credentials, dus intrekken is één policywijziging zonder secret-rotatie. De deployrol vertrouwt via OIDC de eigen GitHub-organisatie van de klant, dus het deploy-pad overleeft het vertrek van de leverancier. En de klant heeft vanaf de eerste week een werkende read-only rol in productie, waardoor hun engineers logs, traces en kosten kunnen zien terwijl er gebouwd wordt, in plaats van het systeem voor het eerst te ontmoeten bij oplevering.

Die laatste is het praktische antwoord op IAM access vendor lock-in. Lock-in is zelden een contractprobleem. Het is de toestand waarin je geen eigen credentials hebt die het draaiende systeem bereiken, en dat kun je vandaag nog controleren door te proberen de productielogs te openen zonder iemand om toestemming te vragen.

## Waar secrets wonen tijdens de build, en waarheen ze daarna verhuizen

In elke build zit een periode waarin iemand een API-key in een lokale `.env` plakt om retrieval werkend te krijgen. Prima, een week lang. Het is niet meer prima zodra het ding echt verkeer afhandelt, en die overgang wordt meestal nooit gemaakt omdat er niets stuk gaat.

De doelsituatie is saai: elk secret in de eigen secret manager van de klant (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager), in de runtimeconfig aangeroepen via ARN of URI, geen enkele secretwaarde in de repository, in CI-variabelen of in de wachtwoordmanager van de leverancier. De toets is of het offboarden van een leveranciersengineer überhaupt key-rotatie vereist. Zo ja, dan stonden de secrets op de verkeerde plek.

Twee dingen waar ik op sta. Ten eerste: keys bij de modelprovider horen project-scoped keys te zijn, uitgegeven vanuit de providerorganisatie van de klant, zodat het intrekken van leveranciersaccess niet meteen productie meetrekt. Ten tweede: rotatie moet één keer daadwerkelijk zijn uitgevoerd vóór livegang, niet beschreven. Een rotatierunbook die niemand heeft gedraaid is een hypothese.

## Terraform-state is de kaart, en zonder kaart bezit je gebouwen die je niet kunt vinden

Dit is de faalmodus die het meeste kost en het minst opvalt. De infrastructuur is uitgerold met Terraform of Pulumi, de code staat in de repo, en het statefile ligt in een bucket in het account van de leverancier met een DynamoDB-locktabel ernaast. De klant bezit de resources en bezit de code. Wat de klant niet bezit, is de koppeling daartussen.

Zonder state kun je niets veilig wijzigen. `terraform plan` tegen een lege state stelt voor om alles aan te maken wat al bestaat, en een draaiende omgeving resource voor resource importeren is dagen precisiewerk op een live systeem. Je houdt een productieaccount over vol resources die niemand nog via code durft aan te passen, en zo glijden teams af naar klikken in de console en raken ze reproduceerbaarheid volledig kwijt.

hcl
terraform {
  backend "s3" {
    bucket         = "acme-tfstate-prod"   # account van de klant
    key            = "ai-assistant/prod.tfstate"
    region         = "eu-central-1"
    dynamodb_table = "acme-tfstate-locks"
    encrypt        = true
  }
}

Statebucket in het account van de klant, versioning aan, de leveranciersrol heeft schrijfrechten op die ene prefix. Het is een beslissing van vier regels in week één en een dure archeologieklus als je hem mist.

## Draag eigenaarschap over in week drie, niet in de launchweek

De overdracht van controle over de infrastructuur hoort een repetitie te zijn, en repetities doe je niet tijdens de première. Bij een build van tien weken leg ik het volledige infra-eigenaarschapscheckpoint rond week drie, direct na de eerste echte deployment naar een stagingomgeving binnen het account van de klant en ruim voordat er één feature af is.

Wat er die week gebeurt: een engineer van de klant deployt naar staging vanuit de eigen CI van de klant, met de eigen rollen van de klant, terwijl ik toekijk en het toetsenbord niet aanraak. Ze roteren één secret van begin tot eind. Ze draaien `terraform plan` vanaf hun eigen machine tegen de echte state en krijgen netjes "no changes" terug. Ze openen het dashboard van de modelprovider en zien het verbruik. Faalt daar iets van, dan zijn er nog zeven weken om het te repareren in plaats van één launchavond.

Het in week drie doen heeft nog een tweede effect. Alles wat erna gebouwd wordt, wordt gebouwd door iemand die weet dat de klant de sleutels heeft, en dat sluit stilletjes de shortcuts uit die lock-in überhaupt veroorzaken. De rest van de transitie, documentatie, runbooks, piket, eigenaarschap van de evalsuite, hoort thuis in een fatsoenlijk [90-dagen opleverplan](/blog/ai-build-handover-90-day-plan), maar de accountcontrole moet eerst landen, want elk ander opleverartefact gaat ervan uit dat de klant productie kan bereiken.

## Drie vragen vóór je tekent

Stel deze in de kickoff, en zorg dat de antwoorden in de SOW belanden en niet in de notulen.

1. **In welk account deployt dit, en wie staat daar als root- en factuureigenaar geregistreerd?** Het acceptabele antwoord noemt jouw bedrijf. "Wij gebruiken het onze en migreren later" is een migratieproject dat je niet hebt begroot.
2. **Op welke datum in het buildplan deployt een met naam genoemde engineer van ons naar staging met uitsluitend onze eigen credentials?** Een datum, in het plan, met een naam. Niet "bij oplevering".
3. **Wat gaat er precies stuk op de dag dat je de toegang van onze leverancier intrekt?** Loop het door: welke keys roteren, welke CI-jobs falen, welke rol verdwijnt. Is het eerlijke antwoord "productie", dan klopt de inrichting niet, en dat verdient meer aandacht dan welke IP-clausule dan ook. Code-eigendom is de beter begrepen helft van dit verhaal en [de IP-vraag bij oplevering](/blog/ai-feature-build-ip-ownership) behandelt die, maar de code bezitten terwijl iemand anders het account bezit is een vreemde plek om te eindigen.

Een Full Build bij Jaize Tech loopt zes tot twaalf weken en deployt in jouw cloudaccount, onder jouw organisatie, met jouw root en jouw billing vanaf week één, en met jouw engineers die ruim voor livegang werkende credentials in productie hebben. Hoe die opdracht gescopet is, staat op de [servicespagina](/services). Zit je midden in een build en kun je vraag drie hierboven niet beantwoorden, [stuur me de SOW](/contact), dan vertel ik je waar de accountcontrole feitelijk ligt.
