# M01 Tasks: Introduction to Google Cloud

**Objective:** Navigate the assigned GCP project, identify the configured project and region, distinguish regions from zones, use basic Cloud Shell and `gcloud` commands, and apply a structured troubleshooting approach to basic project, region, zone and API errors.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" question stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-<lab>.<step>` | Build task per lab step. Not used here, the stage has no labs | None |
| `V-<nn>` | One verify task per definition-of-done row. `V-<nn>` checks `DoD-<nn>` | Definition of done, row `<nn>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Cloud computing and Google Cloud | R-01 | none | none (no DoD row covers it) |
| 2. Global infrastructure | R-02 | none | V-02, V-03, V-06 |
| 3. Resource hierarchy and projects | R-03 | none | V-01, V-03, V-06 |
| 4. Console, Cloud Shell and `gcloud` | R-04 | none | V-01, V-02, V-04 |
| 5. Structured troubleshooting | R-05 | none | V-06 |
| 6. Billing and cost awareness | R-06 | none | V-05 |

## Research

- [ ] **R-01 Cloud computing and Google Cloud** (Scope 1). Research how responsibility divides between customer and provider across IaaS, PaaS and SaaS, and decide where a VM, a managed database and a hosted email service each sit.
- [ ] **R-02 Global infrastructure** (Scope 2). Research how regions, zones and resource scope relate, and work out the scope of a VPC, a subnet and a VM. Include region and zone selection mistakes.
- [ ] **R-03 Resource hierarchy and projects** (Scope 3). Research how a project's ID, name and number differ, and why the hierarchy matters for where a setting or policy applies. Include enabling APIs and the "API not enabled" and "service not available" errors.
- [ ] **R-04 Console, Cloud Shell and `gcloud`** (Scope 4). Research how the Google Cloud CLI decides which account and project a command runs against, and how to confirm that before running anything. Look in the CLI authentication and configuration documentation.
- [ ] **R-05 Structured troubleshooting** (Scope 5). Research how identify, scope, inspect, test and verify apply to an error message, and decide which layer to look at first when a command reports a wrong project, a wrong region or zone, or an API that is not enabled. Source one example of each of these errors as the brief's Inputs constraint describes, and note where each came from.
- [ ] **R-06 Billing and cost awareness** (Scope 6). Research how Free Program eligibility depends on resource type and region, and what that means for resources in this sandbox. Look in the Free Program documentation. Build the cost example from public pricing information.

## Build

No build tasks. This stage has no labs.

## Verify

- [ ] **V-01** checks **DoD-01**. Confirm the assigned project was navigated in the console and the active project ID confirmed as `sandbox-cloud-450205`. Validates: R-03, R-04.
- [ ] **V-02** checks **DoD-02**. Confirm the configured project and region were identified from Cloud Shell configuration output. Validates: R-02, R-04.
- [ ] **V-03** checks **DoD-03**. Confirm a region is distinguished from a zone, and that a project, a region and a zone are explained using the supplied environment. Validates: R-02, R-03.
- [ ] **V-04** checks **DoD-04**. Confirm basic Cloud Shell identity and configuration commands were used and their output read. Validates: R-04.
- [ ] **V-05** checks **DoD-05**. Confirm that, from a cost example the trainee built and the sandbox usage rules, the trainee explains which usage drives cost and where Free Tier limits do and do not apply. Validates: R-06.
- [ ] **V-06** checks **DoD-06**. Confirm the identify, scope, inspect, test and verify approach was applied to each sample error the trainee sourced, naming the layer to check first. Validates: R-02, R-03, R-05.
