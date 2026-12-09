# M01 Brief: Introduction to Google Cloud

**Day:** 1 · **Builds on:** none (first stage)

## Objective

The trainee can navigate the assigned GCP project, identify the configured project and region, distinguish regions from zones, use basic Cloud Shell and `gcloud` commands, and apply a structured troubleshooting approach to basic project, region, zone and API errors.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Cloud computing and Google Cloud | Introduction to cloud computing and Google Cloud; cloud service models (IaaS, PaaS, SaaS) | What responsibility moves from the customer to the provider across IaaS, PaaS and SaaS, and where would a VM, a managed database and a hosted email service each sit? |
| Global infrastructure | Regions; zones; global, regional and zonal resources; region and zone selection mistakes | How do regions, zones and resource scope relate, and what scope does each of a VPC, a subnet and a VM have? |
| Resource hierarchy and projects | Organization, folders, projects, resources; project ID, project name and project number; enabling APIs and services (conceptual); API not enabled and service not available errors | How do a project's ID, name and number differ, and why does the hierarchy matter for where a setting or policy applies? |
| Console, Cloud Shell and `gcloud` | Google Cloud Console navigation; Cloud Shell; the Google Cloud CLI; basic configuration and project selection | How does `gcloud` decide which account and project a command runs against, and how can that be confirmed before anything is run? |
| Structured troubleshooting | Identify, scope, inspect, test and verify; choosing which layer to check first | How are identify, scope, inspect, test and verify applied to an error message, and which layer is looked at first when a command reports a wrong project, a wrong region or zone, or an API that is not enabled? |
| Billing and cost awareness | Billing concepts; budgets; the Free Program and Free Tier limits; cost awareness | How does Free Program eligibility depend on resource type and region, and what does that mean for resources in this sandbox? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Project and region | Project `sandbox-cloud-450205`; region Singapore (`asia-southeast1`). The environment is already configured, so the trainee confirms the active project and does not set it |
| Tools | Google Cloud Console, and Cloud Shell with the Google Cloud CLI |
| Provisioning | None. No resource is created, and no API is enabled unless explicitly authorized |
| Inputs | None from the trainer. The trainee triggers a wrong project error and a wrong region or zone error read-only in Cloud Shell, and finds a documented example of an API that is not enabled, citing the source of each. No API is enabled or disabled |
| Billing | Permission to view or modify billing settings is not assumed. The trainer supplies the sandbox usage rules. The trainee builds the cost example from public Free Program and pricing information |

## Definition of done

A screenshot is accepted as evidence for any item below, for example of the console, of Cloud Shell output, of an annotated diagram or example, or of the trainee's own notes. Screenshots are redacted. For an item that asks the trainee to explain or decide, the screenshot shows the trainee's own explanation, not the source alone.

| ID | Definition of done |
| --- | --- |
| DoD-01 | Navigates the assigned project in the console and confirms the active project ID is `sandbox-cloud-450205`. |
| DoD-02 | Identifies the configured project and region from Cloud Shell configuration output. |
| DoD-03 | Distinguishes a region from a zone, and explains the difference between a project, a region and a zone using the supplied environment. |
| DoD-04 | Uses basic Cloud Shell identity and configuration commands and reads their output. |
| DoD-05 | Explains, from a cost example the trainee builds and the sandbox usage rules, which usage drives cost and where Free Tier limits do and do not apply. |
| DoD-06 | Applies the identify, scope, inspect, test and verify approach to each sample error the trainee sourced and names the layer to check first. |

## Deliverable

- [ ] Redacted Cloud Shell output showing the authenticated identity, the configuration and the active project
- [ ] A short note on project, region and zone, using the supplied environment
- [ ] The cost example and the explanation of which usage drives cost
- [ ] The worked troubleshooting of each sample error, with its source
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
