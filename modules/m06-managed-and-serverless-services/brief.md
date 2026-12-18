# M06 Brief: Managed and Serverless Google Cloud Services (Concepts Only)

**Day:** 5 · **Builds on:** M03 (Compute Engine, as the baseline for the VM-versus-serverless comparison)

## Objective

The trainee can recognize common GCP services, explain their primary purpose, and identify suitable services for simple application scenarios without provisioning them.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Managed and serverless computing, and Cloud Run | Managed services and serverless computing; infrastructure management versus managed application platforms; containers and container images (conceptual); Cloud Run services and HTTP endpoints; Cloud Run jobs; request-based scaling and concurrency; authentication and unauthenticated access; Cloud Run service accounts and permissions; Cloud Functions (Cloud Run functions): event-driven code and its HTTP and event triggers | What does Cloud Run take off the operator compared with a VM, how are access and identity handled for a Cloud Run service, and when is a function used instead of a container service? |
| Compute choices | Compute Engine versus Cloud Run versus Cloud Functions; Google Kubernetes Engine (GKE): what it is and when teams use it | Which requirements point toward a VM, toward Cloud Run, toward Cloud Functions and toward GKE? |
| Data and messaging services | Cloud SQL; Firestore; BigQuery; Pub/Sub | What kind of workload suits each of Cloud SQL, Firestore, BigQuery and Pub/Sub? |
| Supporting services | Artifact Registry; Cloud Load Balancing; Secret Manager; Cloud DNS | What problem does each of these services solve, and where does it sit around an application's request path? |
| Choosing a service | Choosing a service based on a basic workload requirement; managed services versus self-managed software on Compute Engine; setup, APIs, permissions and cost review before use; API not enabled and service not available errors | For a given requirement, how is a managed service weighed against self-managed software on Compute Engine, what must be reviewed before either is used, and what error shows up when a required API is not enabled? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Format | Concept and scenario practice. No resource is deployed, created or inspected |
| Inputs | None provided. The trainee chooses and takes architecture diagrams from the Google Cloud Architecture Center (https://docs.cloud.google.com/architecture), a sample Cloud Run configuration from the Cloud Run documentation (https://docs.cloud.google.com/run/docs), and business requirements from the customer case studies (https://cloud.google.com/customers), or writes them, citing each source |
| Not permitted | Creating or inspecting Cloud Run services, Cloud Functions, container images, Artifact Registry repositories, databases, messaging topics, load balancers, DNS zones, secrets or Kubernetes clusters |

## Definition of done

A screenshot is accepted as evidence for any item below, for example of the console, of Cloud Shell output, of an annotated diagram or example, or of the trainee's own notes. Screenshots are redacted. For an item that asks the trainee to explain or decide, the screenshot shows the trainee's own explanation, not the source alone.

| ID | Definition of done |
| --- | --- |
| DoD-01 | Explains the primary purpose of each common GCP service in the scope. |
| DoD-02 | Identifies the request path to a Cloud Run service on an architecture diagram the trainee sourced. |
| DoD-03 | Compares a VM-based workload with a serverless workload across the scenarios the trainee sourced. |
| DoD-04 | Reviews a sample Cloud Run configuration the trainee sourced and explains what it sets. |
| DoD-05 | Matches each simple business requirement to Cloud SQL, Firestore, BigQuery, Pub/Sub, Cloud Run, Cloud Functions or GKE, and justifies the match. |
| DoD-06 | Compares managed services with self-managed software on Compute Engine. |
| DoD-07 | States which services need additional setup, APIs, permissions or cost review before use, and what error appears when a required API is not enabled. |

## Deliverable

- [ ] The annotated request path for a Cloud Run service, with the diagram's source
- [ ] A comparison of the VM-based and serverless scenarios
- [ ] A table matching each business requirement to a service, with the reason
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
