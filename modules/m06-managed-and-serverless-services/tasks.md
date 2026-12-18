# M06 Tasks: Managed and Serverless Google Cloud Services (Concepts Only)

**Objective:** Recognize common GCP services, explain their primary purpose, and identify suitable services for simple application scenarios without provisioning them.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list and the Inputs constraint stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-<lab>.<step>` | Build task per lab step. Not used here, the stage has no labs | None |
| `V-<nn>` | One verify task per definition-of-done row. `V-<nn>` checks `DoD-<nn>` | Definition of done, row `<nn>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Managed and serverless computing, and Cloud Run | R-01 | none | V-01, V-02, V-03, V-04, V-05, V-07 |
| 2. Compute choices | R-02 | none | V-01, V-03, V-05, V-06 |
| 3. Data and messaging services | R-03 | none | V-01, V-05 |
| 4. Supporting services | R-04 | none | V-01, V-02 |
| 5. Choosing a service | R-05 | none | V-05, V-06, V-07 |

## Research

- [ ] **R-01 Managed and serverless computing, and Cloud Run** (Scope 1). Research what Cloud Run takes off the operator compared with a VM, how access and identity are handled for a Cloud Run service, and when a function is used instead of a container service. Cover the concepts in that Scope row, including containers and container images, Cloud Run services and jobs, Cloud Functions and their triggers, and request-based scaling and concurrency. Source an architecture diagram and a sample Cloud Run configuration as the brief's Inputs constraint describes, and note where each came from.
- [ ] **R-02 Compute choices** (Scope 2). Research what GKE is and when teams use it, and decide which requirements point toward a VM, toward Cloud Run, toward Cloud Functions and toward GKE.
- [ ] **R-03 Data and messaging services** (Scope 3). Research what kind of workload suits each of Cloud SQL, Firestore, BigQuery and Pub/Sub.
- [ ] **R-04 Supporting services** (Scope 4). Research what problem each of Artifact Registry, Cloud Load Balancing, Secret Manager and Cloud DNS solves, and where each sits around an application's request path.
- [ ] **R-05 Choosing a service** (Scope 5). Research how, for a given requirement, a managed service is weighed against self-managed software on Compute Engine, what must be reviewed before either is used, and what error shows up when a required API is not enabled. Look in the Google Cloud documentation on enabling APIs and services. Source the business requirements as the brief's Inputs constraint describes.

## Build

No build tasks. This stage has no labs.

## Verify

- [ ] **V-01** checks **DoD-01**. Confirm the trainee explains the primary purpose of each common GCP service in the scope. Validates: R-01, R-02, R-03, R-04.
- [ ] **V-02** checks **DoD-02**. Confirm the request path to a Cloud Run service is identified on an architecture diagram the trainee sourced. Validates: R-01, R-04.
- [ ] **V-03** checks **DoD-03**. Confirm a VM-based workload is compared with a serverless workload across the scenarios the trainee sourced. Validates: R-01, R-02.
- [ ] **V-04** checks **DoD-04**. Confirm a sample Cloud Run configuration the trainee sourced is reviewed and the trainee explains what it sets. Validates: R-01.
- [ ] **V-05** checks **DoD-05**. Confirm each simple business requirement is matched to one of the services named in DoD-05, and that the trainee justifies the match. Validates: R-01, R-02, R-03, R-05.
- [ ] **V-06** checks **DoD-06**. Confirm managed services are compared with self-managed software on Compute Engine. Validates: R-02, R-05.
- [ ] **V-07** checks **DoD-07**. Confirm the trainee states which services need additional setup, APIs, permissions or cost review before use, and the error that appears when a required API is not enabled. Validates: R-01, R-05.
