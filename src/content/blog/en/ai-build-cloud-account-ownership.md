---
title: "AI Build Infra Ownership: Who Really Holds the Keys"
description: "AI build infra ownership is often left vague in SOWs, leaving clients locked out of their own cloud, CI, and model provider accounts. Here's the fix."
published: "2026-12-26"
tags: ["AI build infra ownership", "cloud infrastructure", "vendor lock-in", "IAM", "SOW"]
ogImage: "/images/blog/ai-build-cloud-account-ownership/cover.jpg"
primaryService: "ai-features"
---
Pull up the SOW on your desk and search it for the word "account". Most of the AI build contracts I get asked to review contain a sentence like "the Supplier shall deploy the Solution to a production environment and provide the Client with access", and nothing else. That sentence is the entire specification of AI build infra ownership in a six-to-twelve week project, and it does not say whose AWS account, who holds root, whose credit card is on the bill, or what "access" means on the day the relationship ends.

The pattern that follows is consistent. The product runs fine. Then eleven months later someone needs to rotate a key, or the finance team wants the cloud spend moved onto the company's own commitment discount, or the vendor's contract is not renewed. At that point the root account email is `aws@vendor.nl`, the Terraform state lives in a private S3 bucket inside the vendor's own AWS Organization, the OpenAI API key belongs to the vendor's org, and the only way the client's engineers can touch production is through a role the vendor created and can delete.

None of that is malice. It is what happens when deployment infrastructure gets set up on day two by whoever needs it working by day three, and nobody writes down who owns the result. The fix is not a clause. It is a sequence of setup decisions, most of which have to happen in the first week, plus one transfer that belongs in a specific week that is never launch week.

## The root account question nobody asks in the kickoff call

The kickoff call covers scope, milestones, data access, the model, sometimes security review. I have sat in a lot of them and I can count on one hand the ones where somebody asked: which cloud account does this deploy into, and who holds root on it?

Ask it, and you get one of three answers. The honest one is "yours, you create it before week one and invite me in". The convenient one is "ours, it's faster, we'll migrate later". The vague one is "we'll sort that out at handover", which is the convenient answer with a delay attached.

"We'll migrate later" is technically true and operationally expensive. Moving a member account out of an AWS Organization means attaching an independent payment method and support plan, and it moves nothing that lives in the management account: SCPs, consolidated billing history, centralised CloudTrail, organization-level Config rules. Azure subscription transfers across tenants break every role assignment and managed identity bound to the old tenant, so every service that authenticated with a managed identity needs rewiring. GCP project migration between organizations is supported, but IAM bindings that reference the old org's groups do not come along. In each case you are running an unplanned infrastructure migration, with a model serving real traffic, at the exact moment the relationship has become awkward.

Create the account first. It takes twenty minutes and it is the highest-leverage thing a founder can do before signing an AI build.

## AI build infra ownership is four accounts, not one

"Whose cloud account" sounds like a question with one answer. A production AI feature touches at least four distinct account-shaped things, and cloud account ownership has to be decided separately for each, because the transfer mechanics are different every time.

![AI Build Infra Ownership: Who Really Holds the Keys](/images/blog/ai-build-cloud-account-ownership/1.jpg)

**The cloud account** (AWS, Azure, GCP). Compute, databases, vector store, object storage, networking, logs. Client's from day one, created under the client's own organization, with a root email on a client-controlled distribution list rather than someone's personal mailbox.

**The model provider account** (OpenAI, Anthropic, Azure OpenAI, Mistral). This gets waved away constantly because it is "just an API key". It carries your rate limits, your usage tier, your spend history, your data processing agreement and, in the EU, whichever regional routing commitments you negotiated. A key issued from the vendor's organization means your throughput ceiling and your legal posture belong to someone else. If you are weighing where company data is allowed to travel at all, the [GDPR read for Dutch teams](/en/blog/company-data-openai-gdpr-netherlands) is the prior question, but the account is what records who actually signed the agreement.

**The source and CI account** (GitHub, GitLab, Azure DevOps). The repository belongs in the client's organization, not in a vendor org with the client added as a collaborator. CI runners in the vendor's org hold the deploy credentials, which makes the deploy path vendor-owned even when the cloud account is not.

**The observability and third-party accounts.** Langfuse or LangSmith, Sentry, the log sink, the alerting tool, the managed vector database if you use one. These accumulate quietly, and each is a slice of operational history that disappears if it was created on a vendor email.

Four accounts, four owners to name in writing. A handover clause should enumerate them instead of gesturing at "access", which is the whole argument in [why a handover clause can't say "reasonable"](/en/blog/ai-build-handover-clause-sow).

## IAM roles are the handover artifact, not a nice-to-have

If the client owns the cloud account and the vendor works inside it, the shape of that access is both the thing you are buying and the thing you hand back.

What I set up on builds, from the first commit:
Client AWS account (client org, client root, client billing)
├── OrganizationAccountAccessRole  → client admins only
├── BuildEngineerRole              → vendor, assumed via external ID,
│                                    scoped to the product's resources
├── GitHubActionsDeployRole        → OIDC trust to the client's repo,
│                                    no long-lived keys anywhere
└── ReadOnlyAuditRole              → client engineers from week one

Three properties turn that into a handover artifact rather than a favour. The vendor role is assumed, not a user with permanent credentials, so revoking it is one policy change and no secret rotation. The deploy role trusts the client's own GitHub organization through OIDC, so the deploy path survives the vendor leaving. And the client holds a working read-only role into production from the first week, which means their engineers watch logs, traces and spend while the build is happening instead of meeting the system for the first time at handover.

That last point is the practical answer to IAM access vendor lock-in. Lock-in is rarely a contract problem. It is the state of having no credentials of your own that reach the running system, and you can test for it this afternoon by trying to open the production logs without asking anyone for help.

## Where secrets live during the build, and where they move after

Every build has a stretch where someone pastes an API key into a local `.env` to get retrieval working. Fine for a week. It stops being fine the moment the thing handles real traffic, and the transition usually never happens, because nothing breaks when you skip it.

The target state is boring. Every secret in the client's own secret manager (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager), referenced by ARN or URI in the runtime config, with no secret values in the repository, in CI variables, or in the vendor's password manager. The test: would a vendor engineer offboarding require any key rotation at all? If yes, the secrets are in the wrong place.

Two specifics are worth insisting on. Model provider keys should be project-scoped keys issued from the client's provider organization, so revoking vendor access does not take production down with it. And rotation has to be exercised once before launch rather than documented. A rotation runbook nobody has run is a hypothesis.

## Terraform state is the map, and without it you own buildings you cannot find

Here is the failure mode that costs the most and gets noticed the least. The infrastructure was provisioned with Terraform or Pulumi, the code sits in the repo, and the state file lives in a bucket in the vendor's account with a DynamoDB lock table beside it. The client owns the resources and owns the code. They do not own the mapping between them.

Without state you cannot change anything safely. `terraform plan` against an empty state proposes to create everything that already exists, and importing a live environment resource by resource is days of careful work on a system serving users. What you get instead is a production account full of resources nobody dares modify through code, which is how a team drifts into clicking in the console and loses reproducibility for good.

hcl
terraform {
  backend "s3" {
    bucket         = "acme-tfstate-prod"   # client account
    key            = "ai-assistant/prod.tfstate"
    region         = "eu-central-1"
    dynamodb_table = "acme-tfstate-locks"
    encrypt        = true
  }
}

State bucket in the client's account, versioning on, vendor role granted write access to that one prefix. A four-line decision in week one, an archaeology project if it is missed.

## Transfer ownership in week three, not launch week

Infra handover on an AI build should be a rehearsal, and rehearsals do not happen during launch. On a ten-week build I put the full ownership checkpoint around week three, right after the first real deployment to a staging environment inside the client's account, and well before any feature is finished.

What happens that week: a client engineer deploys to staging from the client's own CI, using the client's own roles, with me watching and not touching the keyboard. They rotate one secret end to end. They run `terraform plan` from their own machine against the real state and get a clean no-changes result. They open the model provider dashboard and see the usage. If any of that fails, seven weeks remain to fix it, instead of a launch night.

Week three has a second effect that matters more than the test itself. Everything built after that point is built by someone who knows the client holds the keys, which quietly rules out the shortcuts that create lock-in. The rest of the transition, documentation, runbooks, on-call rotation, ownership of the eval suite, belongs in a proper [90-day handover plan](/en/blog/ai-build-handover-90-day-plan). Account control has to land first, because every other handover artifact assumes the client can reach production.

## Three questions before you sign

Ask these in the kickoff call and get the answers into the SOW rather than the meeting notes.

1. **Which account does this deploy into, and who is listed as root and billing owner on it?** The acceptable answer names your company. "We'll use ours and migrate later" is an AWS root account handover you have not budgeted or scheduled.
2. **On what date in the build plan does a named engineer of ours deploy to staging using only our own credentials?** A date, in the plan, with a name on it. Not "at handover".
3. **What exactly breaks on the day you revoke our vendor's access?** Walk it through: which keys rotate, which CI jobs fail, which role disappears. If the honest answer is "production", the setup is wrong, and that deserves more scrutiny than any IP clause. Code ownership is the better understood half of this and the [IP ownership question at handover](/en/blog/ai-feature-build-ip-ownership) covers it well, but owning the code while someone else owns the account is a strange place to end up.

A Full Build at Jaize Tech runs six to twelve weeks and deploys into your cloud account, under your organization, with your root and your billing from week one, and your engineers holding working credentials into production long before launch. You can see how that engagement is scoped on the [services page](/en/services). If you are mid-build and cannot answer question three, [send me the SOW](/en/contact) and I will tell you where the account control actually sits.
