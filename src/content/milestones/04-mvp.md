---
number: 4
title: MVP
status: in-progress
start: 2026-11-04
end: 2026-12-14
summary: Build and integrate the first working version of aLinha, from registering an SME to a validated, prioritised action plan the client can follow.
canvaPresentation:
  title: MS4 presentation
  embedUrl: https://www.canva.com/design/DAHday99YGg/d37U6aDzEdAEavp4HvGRLA/view?embed
---
## Overview

Milestone 4 delivers the **MVP**: the first version of aLinha that runs end to end. An SME registers, finds out which
laws apply to it, answers the maturity questionnaire and submits it; a consultant reviews the results, validates the
action plan and follows every client from one portfolio.

## What the MVP does

### For the SME

**Registration and legal scope.** The Designated Officer creates an account (email confirmation and two-factor
authentication), registers the organisation and answers a few plain-language questions. aLinha then suggests the NIS2
classification and which of NIS2, the GDPR and the AI Act apply, with the legal basis for each.

![Legal scope result: the organisation is suggested as an important entity under NIS2, with the reasons and what it means](/images/content/m4-scope-result.png)

**Maturity assessment.** The questionnaire follows the CNCS framework (QNRCS), up to the level the classification
requires. Progress is saved, analysts can be invited to help, and the assessment is submitted for review.

**Results and action plan.** Once the consultant validates them, the client sees its compliance at a glance:
coverage per regulation, the next deadlines and the main risks, then the results by area and the ordered roadmap.

![Client home after validation: results and action plan validated, 31% NIS2 coverage and the next roadmap deadlines](/images/content/m4-client-home.png)

![Results page: current and required maturity level, measures met and the situation in each area](/images/content/m4-client-results.png)

![Roadmap validated by the consultant: the actions to close the gaps, in order, with their priority](/images/content/m4-client-roadmap.png)

### For the consultant

**Portfolio.** One page with every assigned client, the ones that need attention first.

![Portfolio work queue: the clients that need attention first](/images/content/m4-portfolio.png)

![Portfolio client list: twelve clients with their status, coverage, open gaps and date of the last assessment](/images/content/m4-portfolio-clients.png)

**Review and validation.** Nothing reaches the client before a consultant validates it. On the review page the
consultant can ask the AI for a suggested order of the roadmap actions, accept or reject each suggestion, and then
validate the plan. Only accepted suggestions reach the client, labelled as AI-generated.

![Consultant review page, with the AI suggestions section labelled "Gerado por IA" and the button to request them](/images/content/m4-consultant-review.png)

**Traceability and history.** Each legal requirement can be followed to its controls, gaps, roadmap actions and
evidence. The history lists who changed what and when, from an audit trail that cannot be changed or deleted.

![Traceability: each QNRCS requirement with its legal reference and whether it is met](/images/content/m4-traceability.png)

![Change history of a client: submissions, validations and notifications, with who did each and when](/images/content/m4-history.png)

## How it is built

- **One deployable, plugins inside.** A Spring Boot application with Spring Modulith; each feature (organisation,
  assessment, risks and assets, dashboard and reports, notifications) is a plugin in its own repository, checked at
  build time so plugins only talk through public APIs and events.
- **Compliance from rules, not from AI.** Control status, coverage and gaps come from deterministic, versioned rules
  over the published catalogues. The AI only drafts and explains, through a single gateway that redacts the context
  and records the provenance of every draft.
- **Tenant isolation and audit everywhere.** Every query is filtered by organisation, every endpoint checks a
  permission, and every change is written to the audit trail in the same transaction.
- **Quality gates in CI.** Each pull request runs the backend and frontend tests with a coverage bar, module boundary
  checks, contract compatibility, secret and dependency scanning, and a database upgrade check.

## Next steps

The post-MVP phase adds policies and evidence management, incident reporting, and more evidence providers.
