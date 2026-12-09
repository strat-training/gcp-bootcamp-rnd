# M01 Tasks: Introduction to Google Cloud

**Objective:** Install the Google Cloud CLI on a workstation and sign in to it, set its project, navigate the assigned GCP project, identify the configured project and region, distinguish regions from zones, use basic Cloud Shell and `gcloud` commands, and apply a structured troubleshooting approach to basic project, region, zone and API errors.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" question stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-1.1.<step>` | One build task per step of Lab 1.1, in step order | Lab 1.1, step `<step>` |
| `V-1.1.<clause>` | One verify task per clause of Lab 1.1's Acceptance row. `V-1.1.<n>` checks `DoD-1.1.<n>` | Lab 1.1, Acceptance clause `<clause>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Cloud computing and Google Cloud | R-01 | none | none (no Acceptance clause covers it) |
| 2. Global infrastructure | R-02 | B-1.1.5, B-1.1.6, B-1.1.8, B-1.1.10, B-1.1.11 | V-1.1.2, V-1.1.3, V-1.1.6 |
| 3. Resource hierarchy and projects | R-03 | B-1.1.3, B-1.1.4, B-1.1.7, B-1.1.8, B-1.1.10, B-1.1.11 | V-1.1.1, V-1.1.3, V-1.1.6, V-1.1.8 |
| 4. Console, Cloud Shell and `gcloud` | R-04 | B-1.1.1, B-1.1.2, B-1.1.3, B-1.1.4, B-1.1.5, B-1.1.6, B-1.1.7 | V-1.1.1, V-1.1.2, V-1.1.4, V-1.1.7, V-1.1.8 |
| 5. Structured troubleshooting | R-05 | B-1.1.10, B-1.1.11 | V-1.1.6 |
| 6. Billing and cost awareness | R-06 | B-1.1.9 | V-1.1.5 |

## Research

- [ ] **R-01 Cloud computing and Google Cloud** (Scope 1). Research how responsibility divides between customer and provider across IaaS, PaaS and SaaS, and decide where a VM, a managed database and a hosted email service each sit.
- [ ] **R-02 Global infrastructure** (Scope 2). Research how regions, zones and resource scope relate, and work out the scope of a VPC, a subnet and a VM. Include region and zone selection mistakes.
- [ ] **R-03 Resource hierarchy and projects** (Scope 3). Research how a project's ID, name and number differ, and why the hierarchy matters for where a setting or policy applies. Include enabling APIs and the "API not enabled" and "service not available" errors.
- [ ] **R-04 Console, Cloud Shell and `gcloud`** (Scope 4). Research how the Google Cloud CLI is installed on the trainee's operating system and signed in with the trainee's own account, how it decides which account and project a command runs against, and how to confirm that before running anything. Look in the CLI installation, authentication and configuration documentation.
- [ ] **R-05 Structured troubleshooting** (Scope 5). Research how identify, scope, inspect, test and verify apply to an error message, and decide which layer to look at first when a command reports a wrong project, a wrong region or zone, or an API that is not enabled. Source one example of each of these errors as the brief's Inputs constraint describes, and note where each came from.
- [ ] **R-06 Billing and cost awareness** (Scope 6). Research how Free Program eligibility depends on resource type and region, and what that means for resources in this sandbox. Look in the Free Program documentation. Build the cost example from public pricing information.

## Build

### Lab 1.1: Install the Google Cloud CLI and orient in the assigned project

- [ ] **B-1.1.1** (Lab 1.1, step 1). Install the Google Cloud CLI on the workstation by following Google's official installation instructions for its operating system, and confirm the installed version.
- [ ] **B-1.1.2** (Lab 1.1, step 2). Sign in to the Google Cloud CLI on the workstation with the trainee's own sandbox account, and confirm the account the CLI reports as signed in.
- [ ] **B-1.1.3** (Lab 1.1, step 3). Set the active project on the workstation CLI to the sandbox project the brief names, and confirm the CLI reports it.
- [ ] **B-1.1.4** (Lab 1.1, step 4). Navigate the assigned project in the console and confirm the active project ID is the sandbox project the brief names.
- [ ] **B-1.1.5** (Lab 1.1, step 5). Open Cloud Shell, run the basic identity and configuration commands, and read their output: the authenticated account, the configuration and the active project.
- [ ] **B-1.1.6** (Lab 1.1, step 6). Identify the configured project and region from the Cloud Shell configuration output, confirming them rather than setting them.
- [ ] **B-1.1.7** (Lab 1.1, step 7). Compare the workstation CLI with Cloud Shell, show that both report the same account and project, and explain any difference.
- [ ] **B-1.1.8** (Lab 1.1, step 8). Explain the difference between a project, a region and a zone using the supplied environment, and distinguish a region from a zone.
- [ ] **B-1.1.9** (Lab 1.1, step 9). Review the sandbox usage rules and build a cost example from public Free Program and pricing information, then explain which usage drives cost and where Free Tier limits do and do not apply.
- [ ] **B-1.1.10** (Lab 1.1, step 10). Trigger a wrong project error and a wrong region or zone error read-only in Cloud Shell, and find a documented example of an API that is not enabled, citing the source of each and enabling or disabling no API.
- [ ] **B-1.1.11** (Lab 1.1, step 11). Apply identify, scope, inspect, test and verify to each error and name the layer to check first.

## Verify

### Lab 1.1: Install the Google Cloud CLI and orient in the assigned project

- [ ] **V-1.1.1** checks **DoD-1.1.1**. Confirm the assigned project was navigated in the console and the active project ID confirmed as `sandbox-cloud-450205`. Validates: R-03, R-04, B-1.1.4.
- [ ] **V-1.1.2** checks **DoD-1.1.2**. Confirm the configured project and region were identified from Cloud Shell configuration output. Validates: R-02, R-04, B-1.1.5, B-1.1.6.
- [ ] **V-1.1.3** checks **DoD-1.1.3**. Confirm a region is distinguished from a zone, and that a project, a region and a zone are explained using the supplied environment. Validates: R-02, R-03, B-1.1.8.
- [ ] **V-1.1.4** checks **DoD-1.1.4**. Confirm basic Cloud Shell identity and configuration commands were used and their output read. Validates: R-04, B-1.1.5.
- [ ] **V-1.1.5** checks **DoD-1.1.5**. Confirm that, from a cost example the trainee built and the sandbox usage rules, the trainee explains which usage drives cost and where Free Tier limits do and do not apply. Validates: R-06, B-1.1.9.
- [ ] **V-1.1.6** checks **DoD-1.1.6**. Confirm the identify, scope, inspect, test and verify approach was applied to each sample error the trainee sourced, naming the layer to check first. Validates: R-02, R-03, R-05, B-1.1.10, B-1.1.11.
- [ ] **V-1.1.7** checks **DoD-1.1.7**. Confirm the Google Cloud CLI is installed on the trainee's workstation, its installed version was shown, and it is signed in with the trainee's own sandbox account. Validates: R-04, B-1.1.1, B-1.1.2.
- [ ] **V-1.1.8** checks **DoD-1.1.8**. Confirm the workstation CLI is set to the sandbox project and that the trainee shows it and Cloud Shell report the same account and project. Validates: R-03, R-04, B-1.1.3, B-1.1.7.
