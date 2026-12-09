# M01 Brief: Introduction to Google Cloud

**Day:** 1 · **Builds on:** none (first stage)

## Objective

The trainee can install the Google Cloud CLI on their workstation and sign in to it, set its project, navigate the assigned GCP project, identify the configured project and region, distinguish regions from zones, use basic Cloud Shell and `gcloud` commands, and apply a structured troubleshooting approach to basic project, region, zone and API errors.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Cloud computing and Google Cloud | Introduction to cloud computing and Google Cloud; cloud service models (IaaS, PaaS, SaaS) | What responsibility moves from the customer to the provider across IaaS, PaaS and SaaS, and where would a VM, a managed database and a hosted email service each sit? |
| Global infrastructure | Regions; zones; global, regional and zonal resources; region and zone selection mistakes | How do regions, zones and resource scope relate, and what scope does each of a VPC, a subnet and a VM have? |
| Resource hierarchy and projects | Organization, folders, projects, resources; project ID, project name and project number; enabling APIs and services (conceptual); API not enabled and service not available errors | How do a project's ID, name and number differ, and why does the hierarchy matter for where a setting or policy applies? |
| Console, Cloud Shell and `gcloud` | Google Cloud Console navigation; Cloud Shell; the Google Cloud CLI, installing it on a workstation, signing in and setting a project; basic configuration and project selection | How is the Google Cloud CLI installed on the trainee's operating system and signed in with the trainee's own account, how does `gcloud` decide which account and project a command runs against, and how can that be confirmed before anything is run? |
| Structured troubleshooting | Identify, scope, inspect, test and verify; choosing which layer to check first | How are identify, scope, inspect, test and verify applied to an error message, and which layer is looked at first when a command reports a wrong project, a wrong region or zone, or an API that is not enabled? |
| Billing and cost awareness | Billing concepts; budgets; the Free Program and Free Tier limits; cost awareness | How does Free Program eligibility depend on resource type and region, and what does that mean for resources in this sandbox? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Project and region | Project `sandbox-cloud-450205`; region Singapore (`asia-southeast1`). Cloud Shell is already configured, so the trainee confirms the active project there and does not set it. The trainee sets the project on the workstation CLI |
| Tools | Google Cloud Console, Cloud Shell with the Google Cloud CLI, and the Google Cloud CLI installed and signed in on the trainee's workstation |
| Provisioning | None. No resource is created, and no API is enabled unless explicitly authorized |
| Inputs | None from the trainer. The trainee takes the installation and sign-in steps from Google's official Google Cloud CLI documentation. The trainee triggers a wrong project error and a wrong region or zone error read-only in Cloud Shell, and finds a documented example of an API that is not enabled, citing the source of each. No API is enabled or disabled |
| Billing | Permission to view or modify billing settings is not assumed. The trainer supplies the sandbox usage rules. The trainee builds the cost example from public Free Program and pricing information |
| CLI installation, sign-in and project | The Google Cloud CLI is installed on the trainee's own workstation, its version is confirmed, the trainee signs in to it with their own sandbox account, with no service account key, and sets its active project to the sandbox project. The workstation CLI is then compared with Cloud Shell. None of these creates a cloud resource |
| Evidence | A screenshot is accepted as evidence for any Acceptance clause, for example of the console, of Cloud Shell or terminal output, or of the trainee's own notes. Screenshots are redacted. For a clause that asks the trainee to explain or decide, the screenshot shows the trainee's own explanation, not the source alone |

## Labs

### Lab 1.1: Install the Google Cloud CLI and orient in the assigned project

| Step | What the trainee does |
| --- | --- |
| 1 | Installs the Google Cloud CLI on the trainee's workstation by following Google's official installation instructions for its operating system, and confirms the installed version. |
| 2 | Signs in to the Google Cloud CLI on the workstation with the trainee's own sandbox account, and confirms the account the CLI reports as signed in. |
| 3 | Sets the active project on the workstation CLI to `sandbox-cloud-450205` and confirms the CLI reports it. |
| 4 | Navigates the assigned project in the console and confirms the active project ID is `sandbox-cloud-450205`. |
| 5 | Opens Cloud Shell, runs the basic identity and configuration commands, and reads their output: the authenticated account, the configuration and the active project. |
| 6 | Identifies the configured project and region from the Cloud Shell configuration output, confirming them rather than setting them. |
| 7 | Compares the workstation CLI with Cloud Shell, shows that both report the same account and project, and explains any difference. |
| 8 | Explains the difference between a project, a region and a zone using the supplied environment, and distinguishes a region from a zone. |
| 9 | Reviews the sandbox usage rules and builds a cost example from public Free Program and pricing information, then explains which usage drives cost and where Free Tier limits do and do not apply. |
| 10 | Triggers a wrong project error and a wrong region or zone error read-only in Cloud Shell, and finds a documented example of an API that is not enabled, citing the source of each and enabling or disabling no API. |
| 11 | Applies the identify, scope, inspect, test and verify approach to each error and names the layer to check first. |
| **Acceptance** | The trainee navigated the assigned project in the console and confirmed the active project ID is `sandbox-cloud-450205`.<br>The trainee identified the configured project and region from the Cloud Shell configuration output.<br>The trainee distinguishes a region from a zone, and explains the difference between a project, a region and a zone using the supplied environment.<br>The trainee used the basic Cloud Shell identity and configuration commands and read their output.<br>The trainee explains, from a cost example the trainee built and the sandbox usage rules, which usage drives cost and where Free Tier limits do and do not apply.<br>The identify, scope, inspect, test and verify approach was applied to each sample error the trainee sourced, and the trainee names the layer to check first.<br>The Google Cloud CLI is installed on the trainee's workstation, the installed version was shown, and it is signed in with the trainee's own sandbox account.<br>The workstation CLI is set to the sandbox project `sandbox-cloud-450205`, and the trainee shows that it and Cloud Shell report the same account and project. |

## Deliverable

- [ ] The output showing the installed Google Cloud CLI version and the account it is signed in with
- [ ] Redacted Cloud Shell output showing the authenticated identity, the configuration and the active project
- [ ] The workstation CLI output and the Cloud Shell output side by side, showing the same account and project
- [ ] A short note on project, region and zone, using the supplied environment
- [ ] The cost example and the explanation of which usage drives cost
- [ ] The worked troubleshooting of each sample error, with its source
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
