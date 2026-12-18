# Google Cloud Platform (GCP) Bootcamp – Entry-Level Curriculum

**Duration:** 8 working days  
**Training hours:** 8 hours per day  
**Target audience:** Entry-level Cloud Engineers, IT professionals, and trainees with limited or no hands-on GCP experience  
**Assessment approach:** Guided learning and practice only. **No capstone, graded checkpoints, or pass/fail practical assessments.**

## Training objective

Build foundational knowledge of Google Cloud and develop the confidence to navigate a GCP project, understand IAM and core services, work with the supplied VPC and subnets, provision and manage temporary Compute Engine VM instances, create and clean up a small Cloud Storage bucket, and perform basic cloud troubleshooting. Trainees will also use Terraform to provision and destroy two Compute Engine VMs: one attached to the supplied public subnet and one attached to the supplied private subnet. They will compare the two network configurations and securely connect to both VMs using IAP TCP forwarding and OS Login. They will then provision the same VMs again from their own Terraform configuration, explore Cloud Monitoring and Cloud Logging in the console, build one dashboard and one alerting policy, and delete everything again.

This is an introductory bootcamp, not a production engineering course. Trainees may provision only **temporary Compute Engine VM instances** and **one temporary Cloud Storage bucket with a very small set of sample objects** during the designated labs, plus **one Terraform state bucket** from Day 6 to Day 8. Every VM and the training bucket must be deleted or cleaned up at the end of its lab, and the state bucket at the end of the Day 8 lab. Trainees must use the existing network and subnets and must not create or modify networking, IAM, database, serverless, or other GCP resources. The only monitoring resources allowed are one dashboard and one alerting policy per trainee, created in the Day 8 monitoring lab and deleted at the end of it.

---

# 1. Training environment and lab restrictions

All hands-on Compute Engine exercises must use the following assigned environment. The Cloud Storage exercise also uses this project and the Singapore region, but it does not attach to the VPC or subnets.

| Setting | Provided value |
|---|---|
| Project ID | `sandbox-cloud-450205` |
| Region | Singapore – `asia-southeast1` |
| VPC network | `bootcamp-vpc` |
| Public subnet | `bootcamp-public` |
| Private subnet | `bootcamp-private` |

### Resources provided before training

The trainee-provided infrastructure to be used for VM labs is limited to:

- Project: `sandbox-cloud-450205`
- VPC network: `bootcamp-vpc`
- Public subnet: `bootcamp-public`
- Private subnet: `bootcamp-private`

The VPC is a global resource. The supplied subnets are regional resources in `asia-southeast1`. Do not assume that any VM, Cloud Storage bucket, sample application, Cloud Run service, database, monitoring dashboard, alert, log entry, firewall rule, or other supporting resource has already been created. Each trainee creates their own temporary Cloud Storage bucket during the Day 5 lab; no bucket is pre-provisioned, and each trainee creates their own Terraform state bucket on Day 6. The IAP + OS Login Terraform exercise has additional **administrator-managed prerequisites** listed in the administrator preparation section below. Those prerequisites must be prepared by the sandbox administrator; trainees must not create or modify them. No diagrams, screenshots, command output, or sample logs are provided. Trainees source their own from public documentation or their own labs, and those are not additional sandbox resources.

### What trainees are allowed to provision

**Trainees may provision temporary Compute Engine VM instances and one temporary Cloud Storage bucket with sample objects during the designated Day 5 activity.** They may create temporary VMs in either `bootcamp-public` or `bootcamp-private`, using the supplied `bootcamp-vpc` network. For Cloud Storage, each trainee may create only one uniquely named, regional Standard bucket in `asia-southeast1` and upload no more than 5 MB of non-sensitive sample files. In the Day 8 monitoring lab, each trainee may also create one Cloud Monitoring dashboard and one alerting policy for their VMs, and must delete both at the end of the lab.

The VM's attached boot disk is part of the Compute Engine VM deployment. Configure it to be automatically deleted with the VM, and verify cleanup after every lab. The Cloud Storage bucket and all its objects must be removed at the end of the Day 5 lab, subject to the soft-delete behavior described below.

Trainees must not create, modify, or delete:

- VPC networks, subnets, routes, or firewall rules
- Cloud NAT, VPNs, VPC peering, load balancers, or static external IP address resources
- IAM roles, service accounts, service account keys, or project-level policies
- Additional Cloud Storage buckets or objects outside the single temporary Day 5 training bucket and the trainee's own Terraform state bucket
- Cloud Run services, Cloud Functions, databases, Pub/Sub topics or subscriptions, Artifact Registry repositories, or Kubernetes clusters
- Monitoring dashboards or alerting policies other than the one dashboard and one alerting policy of the Day 8 monitoring lab, and any notification channels, uptime checks, logging sinks, or log-based metrics
- Snapshots, standalone disks, or any other GCP resource outside the approved Compute Engine VM instance, its automatically managed boot disk, the single temporary Day 5 Cloud Storage bucket with up to 5 MB of sample objects, and the trainee's own Terraform state bucket

For the Terraform lab only (Days 6 and 7), trainees may create one ingress firewall rule on `bootcamp-vpc` that allows only IAP TCP forwarding traffic to their own two VMs. The rule targets a network tag that starts with the trainee's surname and first name, which the trainee also attaches to the two VM instances. The rule is created and destroyed with Terraform along with the VMs. This does not permit trainees to create or modify any other firewall rule, IAM bindings, or service accounts. For the drift exercise, trainees may also change one label on one of their own VMs in the console. The state exercises in the same lab change only the trainee's own state, never a VM. All other network, firewall, IAM, and project-level configuration remains administrator-managed.

For the Terraform lab only, each trainee creates one Cloud Storage bucket for their own Terraform state, named `<surname>-<first-name>-state-bucket`, with the Google Cloud CLI or the Console before `terraform init` and not with Terraform. It is regional in `asia-southeast1`, Standard class, with uniform bucket-level access, public access prevention and versioning off, labelled `projectcode: cloud-bootcamp` and `owner: <surname>-<first-name>`, and the trainee does not change its IAM or soft-delete settings. It holds only the trainee's own state object and the lock object Terraform writes itself, it is the only bucket the trainee has from Day 6 to Day 8 (the Day 5 bucket is gone by then), and the trainee deletes it at the end of the Day 8 lab. Where the bucket cannot be created, the lab runs on local state and the remote-state steps are explained from the Terraform documentation.

For the Day 8 monitoring lab only, trainees may provision one VM again from their own Terraform configuration, refactored so that the VM is created through one instance template, one managed instance group, and one autoscaler with a maximum of two VMs, and may create one Cloud Monitoring dashboard and one alerting policy in the console, using built-in VM metrics only and with no notification channel. They may stop the group's VM to trigger the alerting policy, raise the autoscaler's minimum by one for at most 20 minutes as a monitoring spike, and cause one harmless error that changes nothing. This does not permit trainees to install an agent, create notification channels, uptime checks, logging sinks, or log-based metrics, add a health check or autohealing, generate load, or change IAM, firewall, or network settings. The dashboard and the alerting policy are deleted before the group is destroyed.

### Free Tier, Singapore region, and sandbox cost expectations

Google Cloud's published Always Free Compute Engine offer covers one small non-preemptible VM per month in `us-west1`, `us-central1`, or `us-east1`, plus an allowance for standard persistent disk. Singapore (`asia-southeast1`) is not one of the eligible Compute Engine Always Free regions. Therefore, a VM deployed in the supplied Singapore subnets **must not be described as Always Free or assumed to cost nothing**. See the [Google Cloud Free Program – Free Tier details](https://docs.cloud.google.com/free/docs/free-cloud-features).

For this bootcamp, short-lived Compute Engine provisioning is permitted because it is part of the approved sandbox training activity. Treat it as **sandbox-funded / potentially billable usage**, not as guaranteed Always Free usage. Each trainee has a budget of $2 for the whole bootcamp. Each learner may run up to two VMs at once. Learners choose the smallest general-purpose machine type the zone offers, found by comparing the zone's machine types by vCPUs, memory, and hourly price, and a boot disk size based on cost and usage. The course does not name an exact machine type, and the instructor confirms the choice before the first VM is created. Do not select a larger machine type than the smallest, and do not leave a VM running beyond the scheduled lab or overnight.

Deleting a VM after the lab limits ongoing charges, but it does not erase the charges accumulated while the VM and its attached resources existed. Google Cloud notes that deleting a VM stops charges for the instance and attached resources, except for resources that are preserved or separately reserved. See [Delete a Compute Engine instance](https://docs.cloud.google.com/compute/docs/instances/deleting-instance) and [Compute Engine VM pricing](https://cloud.google.com/products/compute/pricing).

### VM provisioning guardrails

Apply these rules to every live VM lab:

- Use only the project `sandbox-cloud-450205`.
- Use only the existing VPC `bootcamp-vpc` and one of the supplied subnets.
- Use any zone in `asia-southeast1` (the default is `asia-southeast1-a`).
- Choose the smallest general-purpose machine type the zone offers, found by comparing the zone's machine types by vCPUs, memory, and hourly price; the course does not name an exact type. Do not assume any machine type is Always Free in Singapore.
- Use the smallest approved boot disk configuration and a standard disk type, unless the administrator specifies otherwise.
- Create only the number of VMs required by the current exercise. Do not leave idle VMs running between lab sessions.
- Do not add GPUs, Local SSDs, additional persistent disks, snapshots, reservations, or static external IP address resources.
- Do not configure an external IP for routine labs. The Day 6 Terraform comparison lab is the only planned exception: the `bootcamp-public` VM receives an ephemeral external IP, and the `bootcamp-private` VM must have no external IP. The sandbox administrator has approved this temporary public IP, because external IPv4 usage can incur charges. Do not reserve a static external IP address.
- Do not create or change firewall rules, routes, IAM roles, or service accounts to enable remote access, except the one IAP firewall rule that trainees create with Terraform in the Day 6 lab.
- Do not assume SSH, IAP, internet egress, or public reachability is configured. The Day 6 IAP + OS Login lab can run only after the administrator has prepared API availability and IAM access and the trainee has created the IAP firewall rule. Connect only by a method that is already in place.
- Start every resource name with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-public-vm`, so each trainee's resources are identifiable in the shared project. A name of more than one word, or with accents or apostrophes, is written in lowercase without accents or apostrophes and with its words joined by hyphens, for example `de-la-cruz-maria`. Where another trainee's resource already uses the same name, the trainee adds a numeric suffix such as `-2` to their own name prefix.
- Label every VM `projectcode: cloud-bootcamp` and `owner: <surname>-<first-name>`, where `<surname>-<first-name>` is the trainee's surname and first name in lowercase, joined by a hyphen.
- Set the VM boot disk to auto-delete with the instance.
- At the end of each lab, **delete the VM**, not merely stop it. Confirm that its boot disk is also deleted and that no standalone disk or static external IP was left behind.
- If the VM is provisioned with Terraform, run `terraform destroy`, verify that the VM and its boot disk are removed, and only then delete the trainee's own remote state object (if remote state is used) and any local state. Keep the state until verification has finished. The Terraform lab spans Days 6 and 7, so run `terraform destroy` and verify the cleanup at the end of Day 6 as well, keeping only the configuration, the state bucket, and the state, so that no VM runs overnight. Keep the configuration files and the state bucket until the Day 8 monitoring lab has finished, then delete the state bucket and remove the local lab working directory.
- Delete any monitoring dashboard or alerting policy created in the Day 8 lab before destroying the group, and confirm that none remains and that the instance template, the group, the autoscaler, and the state bucket are gone.

### Cloud Storage lab guardrails

Apply these rules only to the designated Day 5 Cloud Storage activity:

- Create no more than **one bucket per trainee**, with a globally unique name that starts with the trainee's surname and first name in lowercase, joined by a hyphen, such as `<surname>-<first-name>-bootcamp-<random-suffix>`. Do not include any other personal or sensitive information in the name.
- Label the bucket `projectcode: cloud-bootcamp` and `owner: <surname>-<first-name>`.
- Use the regional location `asia-southeast1` and the **Standard** storage class. Do not use dual-region or multi-region buckets.
- Upload no more than **5 MB total** of synthetic/sample files per trainee (for example, a small text file, JSON file, and image). Do not upload personal, confidential, production, or copyrighted customer data.
- Enable uniform bucket-level access and public access prevention. Keep the bucket private. Do not grant public access or change IAM policies.
- Keep Object Versioning, Autoclass, retention policies/locks, hierarchical namespace, and lifecycle automation disabled for this introductory exercise.
- Do not use Nearline, Coldline, or Archive storage classes. They have minimum storage durations and can create early-deletion or retrieval charges. Standard storage has no minimum storage duration.
- New buckets have a default 7-day soft-delete retention duration unless configured otherwise. Soft-deleted objects continue to incur storage charges until the retention period expires. For this short-lived training bucket, the sandbox administrator has approved disabling soft delete **on this new training bucket only** at creation time, where project policy allows it (for example, `--soft-delete-duration=0`). This makes deleted data unrecoverable. Do not change organization-wide settings or modify any existing bucket.
- If the project policy does not allow disabling soft delete, the sandbox administrator has approved the 7-day retention and its storage cost, so create the bucket with the default retention. Keep the sample data cap at 5 MB.
- At the end of the lab, delete all objects and then delete the bucket. Verify that the bucket no longer appears in the project. If soft delete was not disabled, understand that deleted objects may remain billable during the retention period.

### Important networking note: “public” and “private” subnet labels

The supplied subnet names are `bootcamp-public` and `bootcamp-private`. In Google Cloud, a subnet is not automatically public or private merely because of its name. Internet reachability depends on the VM's external IP configuration, applicable routes, and firewall rules. Do not infer that a VM in `bootcamp-public` is reachable from the internet or that a VM in `bootcamp-private` has a complete private access path without checking the actual configuration.

Trainees may inspect the supplied network and subnet information where their permissions allow, but they must not change routes or firewall rules. If a connectivity test fails because the preconfigured network policy does not permit it, the purpose of the exercise is to identify the likely dependency and explain the finding, not to change the network configuration.

---

# 2. Eight-day training schedule

| Day | Training focus | Modules | Hands-on emphasis |
|---|---|---|---|
| **Day 1** | Google Cloud fundamentals and IAM | Modules 1–2 | Install and sign in to the Google Cloud CLI, navigate the assigned project, use Cloud Shell / `gcloud`, interpret IAM examples, and understand required access. Learn the structured troubleshooting approach and apply it to sample project, region, API, and `Permission denied` errors. No resource provisioning. |
| **Day 2** | Compute Engine fundamentals, VM lifecycle, and cost | Module 3 | Create, inspect, and delete one temporary VM in `bootcamp-public`. Work through documented VM provisioning and connection errors, review what continues to incur charges, and build a cost example for the VM. |
| **Day 3** | VPC and subnet fundamentals | Module 4 (Lab 4.1) | Review the supplied network and create temporary VMs in the supplied public and private subnets to compare network interfaces. Delete both VMs. Troubleshoot a failed or blocked connection with the structured approach. |
| **Day 4** | Firewall rules, secure connectivity, and tracing connectivity | Module 4 (Lab 4.2) | Trace a connection between the two VMs and the secure SSH path to them, using what was recorded on Day 3. Read and reason about firewall examples, and inspect the existing firewall configuration read-only. No network changes. Troubleshoot a sample failed SSH connection by working through firewall rules and IAP prerequisites. |
| **Day 5** | Cloud Storage and common GCP services | Modules 5–6 | Create one small private Cloud Storage bucket, upload, replace, and download a maximum of 5 MB of sample website files, inspect metadata, delete a file, then delete the remaining objects and bucket. Work through a sample bucket error with the structured approach. Review other GCP services conceptually only. |
| **Day 6** | Basic Terraform for Compute Engine, part 1 | Module 7 | Create your own Cloud Storage state bucket, then use Terraform to provision one VM in `bootcamp-public` with an ephemeral external IP and one VM in `bootcamp-private` without an external IP, keeping the Terraform state in that bucket. Create the IAP firewall rule for the two VMs in the same configuration. Connect to both using IAP + OS Login, compare their network configurations, change a label in the console to see drift, read plans for an update in place and a replacement, then destroy both and verify cleanup at the end of the day. |
| **Day 7** | Basic Terraform for Compute Engine, part 2 | Module 7 | Apply the saved configuration again from the state in your bucket, inspect and safely change the state, meet a state lock, refactor the two VM definitions into one without recreating the VMs, remove and import a VM in state, try lifecycle rules and input validation in plans, then destroy both and verify cleanup. Work through a sample failed Terraform run. |
| **Day 8** | Monitoring, logging, and troubleshooting in practice | Module 8 | Refactor the trainee's own Terraform configuration so the VM runs in an autoscaling group, explore Cloud Monitoring and Cloud Logging in the console, build one dashboard and one alerting policy, and review the VM's own log entries. Stop the VM to open and close an incident, add one VM to the group as a short monitoring spike, cause one harmless error and find it in the logs, and use the logs and metrics to confirm which layer failed. Delete the monitoring resources, destroy the group, and delete the state bucket. |

### Troubleshooting, VM lifecycle, and cost: a progressive thread

Troubleshooting, VM lifecycle, and cost awareness are not taught as a separate module. Each day adds one layer, paired with the errors that layer produces and the cleanup and cost checks it needs. Every troubleshooting exercise uses the same approach: identify, scope, inspect, test, and verify.

| Day | Module | Troubleshooting layer added | VM lifecycle and cost added |
|---|---|---|---|
| 1 | 1 | The structured approach; wrong project, wrong region or zone, and API not enabled errors | Billing concepts, budgets, and Free Tier limits |
| 1 | 2 | IAM: `Permission denied` errors | None |
| 2 | 3 | VM provisioning errors, unavailable zones, quotas, and VM startup and connection problems | Stopping vs. deleting, components that keep incurring charges, reviewing the instance and boot disk before and after deletion, labels and naming, and a cost example the trainee builds |
| 3 | 4 | Network: routing, internal vs. external IP connectivity, and firewall dependencies | Cleanup of two VMs, with no standalone disk or static external IP left behind |
| 4 | 4 | Access: firewall rules, IAP prerequisites, IAM, and OS Login | None |
| 5 | 5 | Storage: a sample bucket operation error | Soft delete, what continues to incur charges after a delete, and cleanup verification |
| 5 | 6 | Service prerequisites: API not enabled errors | Cost review before using a service |
| 6 | 7 | A failed Terraform validate, plan, or apply | Destroying vs. stopping, and cleanup verification |
| 7 | 8 | Logs and metrics used to confirm which layer failed | Deleting the monitoring resources before the VMs, and cleanup verification |

---

# 3. Detailed training modules

## Day 1 – Google Cloud Fundamentals and Identity

### Module 1: Introduction to Google Cloud

**Topics**

- Introduction to cloud computing and Google Cloud
- Cloud service models: IaaS, PaaS, and SaaS
- Google Cloud global infrastructure:
  - Regions
  - Zones
  - Global, regional, and zonal resources
- Google Cloud resource hierarchy:
  - Organization
  - Folders
  - Projects
  - Resources
- Project ID, project name, and project number
- Enabling APIs and services (conceptual overview; trainees must not enable APIs unless explicitly authorized)
- Google Cloud Console navigation
- Cloud Shell and the Google Cloud CLI (`gcloud`)
- Installing the Google Cloud CLI on a trainee workstation and signing in with the trainee's own account
- Basic `gcloud` configuration and project selection
- Google Cloud billing concepts, budgets, Free Tier limits, and cost awareness
- A structured troubleshooting approach: identify, scope, inspect, test, and verify
- API not enabled / service not available errors
- Region and zone selection mistakes

**Guided hands-on lab: Install the Google Cloud CLI and orient yourself in the assigned project**

1. Install the Google Cloud CLI on your workstation by following Google's official installation instructions for your operating system, and confirm the installed version.
2. Sign in to the Google Cloud CLI on your workstation with your own sandbox account, and confirm the account the CLI reports as signed in.
3. Set the active project on your workstation CLI to `sandbox-cloud-450205`, for example with `gcloud config set project`, and confirm the CLI reports it.
4. Navigate the assigned project in the Google Cloud console and confirm the active project ID is `sandbox-cloud-450205`.
5. Open Cloud Shell, run basic identity and configuration commands such as `gcloud auth list`, `gcloud config list`, and `gcloud config get-value project`, and read their output.
6. Identify the configured project and region from the configuration output. Cloud Shell is already configured, so confirm the active project there rather than setting it.
7. Compare the workstation CLI with Cloud Shell, show that both report the same account and project, and explain any difference.
8. Explain the difference between a project, region, and zone using the supplied training environment.
9. Review the sandbox usage rules and build a cost example from public Free Program and pricing information. Explain which usage drives cost and where Free Tier limits do and do not apply. Do not assume you have permission to view or modify billing settings.
10. Trigger a wrong project error and a wrong region or zone error read-only in Cloud Shell, and take an example of an API that is not enabled from the documentation. Cite the source of each. Do not enable or disable any API.
11. Apply identify, scope, inspect, test, and verify to each error, and name the layer to check first.

**Expected learning outcome:** Trainees can install the Google Cloud CLI on their workstation, sign in to it, set its project, navigate their assigned GCP project, identify the configured project and region, distinguish regions from zones, and use basic Cloud Shell / `gcloud` commands. They can also apply a structured troubleshooting approach to basic project, region, zone, and API errors.

**References**

- [Google Cloud overview](https://docs.cloud.google.com/docs/overview)
- [About the Google Cloud resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
- [Google Cloud CLI authentication](https://docs.cloud.google.com/sdk/docs/authenticate)
- [Google Cloud Free Program](https://docs.cloud.google.com/free/docs/free-cloud-features)

### Module 2: Identity and Access Management (IAM)

**Topics**

- Introduction to Google Cloud IAM
- Principals: users, groups, and service accounts
- Permissions and roles
- Basic roles, predefined roles, and custom roles (conceptual comparison)
- Granting roles at the organization, folder, project, and resource levels
- IAM policy inheritance
- Principle of least privilege
- Service accounts and workload identities
- User identity vs. service account identity
- Attaching a service account to a VM (conceptual overview; trainees must not create or modify service accounts)
- Service account keys and why long-lived keys should be avoided
- Permissions commonly needed to create and delete a Compute Engine instance and use an existing subnet
- Understanding common IAM permission errors, including `Permission denied`

**Guided practice**

- Review IAM policy examples taken from the IAM documentation, or from the project's own policy where it is readable, and identify the principal, role, and scope.
- Write a comparison that distinguishes a role from an individual permission.
- Discuss the permissions required to create and delete a VM and use an existing subnet.
- Work through a documented `Permission denied` example using the identify, scope, inspect, test, and verify approach from Module 1, and identify whether the issue relates to identity, role assignment, or resource access.
- Do not create or modify IAM roles, service accounts, keys, or project-level policies.

**Expected learning outcome:** Trainees can explain how GCP IAM controls access, recognize common principal types, understand role inheritance, and identify the kinds of permissions required for VM provisioning and cleanup. They can also troubleshoot a `Permission denied` error with the structured approach.

**References**

- [IAM overview](https://docs.cloud.google.com/iam/docs/overview)
- [IAM roles overview](https://docs.cloud.google.com/iam/docs/roles-overview)
- [Using the resource hierarchy for access control](https://docs.cloud.google.com/iam/docs/resource-hierarchy-access-control)
- [Required permissions to create a VM in a specific subnet](https://docs.cloud.google.com/compute/docs/instances/create-vm-specific-subnet)

---

## Day 2 – Compute Engine Fundamentals

### Module 3: Compute Engine and Virtual Machine Management

**Topics**

- Introduction to Google Compute Engine
- Virtual machines and common use cases
- Machine families and machine types (high-level overview)
- Images and operating system selection
- Boot disks and persistent disks
- VM regions and zones
- Internal and external IP addresses
- Network interfaces
- VM metadata and startup scripts (introductory overview)
- Instance templates, Managed Instance Groups (MIGs), and autoscaling (conceptual overview; trainees do not create them in this module)
- Service accounts attached to VM instances (conceptual overview; do not create or modify service accounts)
- VM lifecycle: create, start, stop, restart, and delete
- Stopping vs. deleting a VM, and why boot disks and reserved resources must be checked
- VM-related components that can continue to incur charges
- Reviewing the instance and its attached boot disk before and after deletion
- Resource labels and naming conventions
- Connecting to Linux VMs, and common VM startup and connection problems
- Secure VM access methods, where supported and preconfigured
- VM cost considerations: machine type, disk size and type, uptime, and external IP use
- VM provisioning errors, including unavailable zones and region and zone selection mistakes
- Quotas and resource limits (introductory overview)
- Basic `gcloud` commands for Compute Engine instance management
- Building a cost example and linking charges to VM settings

**Guided hands-on lab: Create and decommission a VM in the existing public subnet**

1. Confirm the active project is `sandbox-cloud-450205`.
2. Select a zone in `asia-southeast1`. Any zone is acceptable, and the default is `asia-southeast1-a`.
3. List the machine types the chosen zone offers, compare their vCPUs, memory, and hourly price, and choose the smallest general-purpose one. Choose a boot disk size based on cost and usage, then create one temporary Compute Engine VM with them once the instructor confirms the machine type is the smallest. Name and label it as the VM provisioning guardrails require.
4. Attach the VM to the existing VPC `bootcamp-vpc` and subnet `bootcamp-public`.
5. Do not create a VPC, subnet, route, firewall rule, IAM role, service account, static IP address, instance template, instance group, or autoscaler.
6. Explore the VM in the Console, then review the same details with `gcloud compute instances describe`: zone, machine type, status, boot disk, labels, network interface, subnet, and internal IP address.
7. Research the most secure way to connect to the VM and explain why. If that method is already in place, use it to connect. Do not change firewall rules or IAM settings if access is unavailable.
8. Review the instance and its boot disk, then delete the VM before ending the lab. Delete only the VM created for this lab. Ensure the boot disk is configured to auto-delete and verify that it is removed.
9. Find documented examples of VM provisioning errors, unavailable zones, and VM connectivity problems, and work through them. Apply identify, scope, inspect, test, and verify, and name the likely layer to investigate first in each.
10. Build a cost example for the VM from public pricing information and explain which VM settings may affect cost. Explain why stopping a VM is not the same as deleting it.

**Illustrative `gcloud` command**

The following is a template. Replace the zone and machine type with the trainee's choices (any zone in `asia-southeast1`, default `asia-southeast1-a`, and a general-purpose machine type; the course does not name an exact type), and `<surname>-<first-name>` with the trainee's surname and first name in lowercase, joined by a hyphen. Do not add an external IP unless explicitly authorized.

```bash
gcloud compute instances create <surname>-<first-name>-public-vm \
  --project=sandbox-cloud-450205 \
  --zone=<CHOSEN_ZONE_IN_ASIA_SOUTHEAST1> \
  --machine-type=<CHOSEN_GENERAL_PURPOSE_MACHINE_TYPE> \
  --network=bootcamp-vpc \
  --subnet=bootcamp-public \
  --no-address \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-type=pd-standard \
  --boot-disk-size=<CHOSEN_SIZE_GB> \
  --labels=projectcode=cloud-bootcamp,owner=<surname>-<first-name>
```

Inspect the VM:

```bash
gcloud compute instances describe <surname>-<first-name>-public-vm \
  --project=sandbox-cloud-450205 \
  --zone=<CHOSEN_ZONE_IN_ASIA_SOUTHEAST1>
```

Delete the VM and its boot disk after the exercise:

```bash
gcloud compute instances delete <surname>-<first-name>-public-vm \
  --project=sandbox-cloud-450205 \
  --zone=<CHOSEN_ZONE_IN_ASIA_SOUTHEAST1> \
  --delete-disks=boot
```

**Expected learning outcome:** Trainees can create a temporary VM in the existing public subnet, identify its compute and network configuration, understand its lifecycle, troubleshoot common VM provisioning and connection errors, explain which VM-related components can continue to incur charges, and delete it with its boot disk after the lab.

**References**

- [Create and start a Compute Engine instance](https://docs.cloud.google.com/compute/docs/instances/create-start-instance)
- [Create an instance in a specific subnet](https://docs.cloud.google.com/compute/docs/instances/create-vm-specific-subnet)
- [Connect to Linux VMs using IAP](https://docs.cloud.google.com/compute/docs/connect/ssh-using-iap)
- [Delete a Compute Engine instance](https://docs.cloud.google.com/compute/docs/instances/deleting-instance)
- [Troubleshoot VM issues](https://docs.cloud.google.com/compute/docs/troubleshooting)
- [Compute Engine instance lifecycle](https://docs.cloud.google.com/compute/docs/instances/stop-start-instance)
- [Compute Engine pricing](https://cloud.google.com/products/compute/pricing)

---

## Days 3–4 – Google Cloud VPC, Firewall Rules, and Secure Connectivity

### Module 4: VPC Fundamentals, Firewall Rules, and Secure Connectivity

**Topics**

- Introduction to Google Cloud VPC
- VPC networks and network isolation
- Global VPC networks and regional subnets
- Auto mode vs. custom mode VPC networks
- IPv4 ranges and CIDR notation
- Subnet IP ranges and secondary IP ranges (conceptual overview)
- Internal and external IP addresses
- Routes and default routes
- How VM instances communicate within a VPC
- VPC network peering (conceptual overview)
- Shared VPC (conceptual overview)
- Understanding the supplied `bootcamp-vpc`, `bootcamp-public`, and `bootcamp-private`
- Understanding that Google Cloud's public/private subnet labels do not by themselves determine internet reachability
- Introduction to VPC firewall rules
- Ingress vs. egress traffic
- Firewall rule direction, priority, action, and targets
- Source and destination IP ranges
- Protocols and ports
- Network tags and service account targeting (introductory overview)
- Implied firewall rules
- Firewall rules vs. IAM permissions
- External IP addresses and exposure to the internet
- Identity-Aware Proxy (IAP) TCP forwarding
- How IAP creates an authenticated tunnel to a VM's internal IP address
- OS Login and centralized Linux account management
- IAP vs. OS Login: network access control vs. operating-system authentication
- Required IAP and OS Login IAM roles
- IAP firewall source range and SSH port requirements
- Why unrestricted SSH access from `0.0.0.0/0` should be avoided
- Tracing and troubleshooting connectivity between VMs and over SSH: internal vs. external IP connectivity, routing, firewall, IAP, and OS Login dependencies

**Key distinction: IAP and OS Login solve different parts of secure VM access**

- **IAP TCP forwarding** controls the network path used to reach the VM. It provides an authenticated tunnel and can reach a VM through its internal IP address, so the VM does not need an external IP.
- **OS Login** controls Linux SSH authentication and account access through the user's Google identity and IAM permissions. Enabling OS Login does not, by itself, make the network path reachable.
- For SSH through IAP, the network firewall must allow ingress from IAP's TCP forwarding range `35.235.240.0/20` to TCP port `22` on the target VMs. The users also need the appropriate IAP and OS Login IAM permissions.
- A public VM can still use IAP + OS Login. Having an external IP does not mean SSH should be exposed directly to the internet. Do not allow SSH from `0.0.0.0/0`.

**Guided hands-on lab 1 (Day 3): Compare VM network attachment in the existing subnets**

1. Explore the supplied `bootcamp-vpc` in the Console and record the CIDR ranges and region of `bootcamp-public` and `bootcamp-private`, where permissions allow.
2. Create one temporary VM in `bootcamp-public` and one temporary VM in `bootcamp-private`, named for example `<surname>-<first-name>-public-vm` and `<surname>-<first-name>-private-vm`. Label both VMs as the VM provisioning guardrails require. Use the smallest general-purpose machine type the zone offers, as on Day 2, and a boot disk size chosen by cost and usage.
3. For each VM, inspect in the Console the network interface, subnet, internal IP, zone, and external IP setting.
4. Compare the two VMs' network attachments and explain which subnet each internal IP belongs to.
5. Explore the available routes and firewall configuration in the Console. Do not create or modify routes, firewall rules, network tags, or IAM settings.
6. A connectivity test between the VMs may be attempted only if the existing firewall configuration permits it. A failed test is acceptable learning evidence: trainees should identify which network path or firewall dependency may be responsible, without changing the configuration. Apply identify, scope, inspect, test, and verify to the result.
7. Delete both VMs and their boot disks before ending the lab. Verify that neither instance remains and that no standalone disk or static external IP address was left behind.
8. Work through a VM connectivity scenario that contrasts internal and external IP connectivity, taken from the two VMs in this lab or from a documented example. Apply identify, scope, inspect, test, and verify, and name the likely layer to investigate first.

**Important:** The subnet labels do not guarantee that one VM is internet-accessible or that traffic between the VMs is permitted. Do not make connectivity success a pass/fail requirement for this guided exercise.

**Guided hands-on lab 2 (Day 4): Trace connectivity to the two VMs and reason about network policy; do not modify it**

1. Review firewall rule examples taken from the VPC firewall documentation, or from the project's existing rules, and identify direction, source, target, protocol, port, and action.
2. Write traffic-flow cases and decide whether each connection should be allowed or denied.
3. Compare an IAM permission failure with a network firewall failure.
4. Distinguish network reachability from SSH authentication.
5. Inspect, read-only, the existing firewall rules that apply to the temporary VMs. Do not assume that an IAP rule already exists.
6. Trace a connection between the two VMs from Day 3 layer by layer, using their recorded network attachments, the routes, and the inspected firewall rules: the addresses, the route, the firewall rule that decides it, and the verdict.
7. Trace the secure SSH path to the two VMs: trainee workstation → IAP TCP forwarding → VM internal IP:22 → OS Login authentication. Mark at each hop what must be in place and whether the inspected configuration provides it, and explain how IAP and OS Login work together.
8. Explain why a private VM without an external IP can still be reached through IAP when the required firewall and IAM prerequisites are in place.
9. Work through a failed SSH connection example taken from the documentation, using the identify, scope, inspect, test, and verify approach, and decide which of the firewall rules, IAM permissions, IAP prerequisites, or OS Login to check first.

Do not create, modify, or delete firewall rules, routes, or IAM permissions.

**Expected learning outcome:** Trainees can describe the relationship between a VPC, subnet, route, and VM network interface; distinguish the network attachment of a VM in each supplied subnet; read basic firewall rules; trace a connection through the addressing, route, firewall, IAP, and OS Login layers; distinguish network reachability from SSH authentication; explain how IAP and OS Login work together to provide secure VM access; and troubleshoot a failed connection with the structured approach.

**References**

- [VPC overview](https://docs.cloud.google.com/vpc/docs/overview)
- [VPC networks](https://docs.cloud.google.com/vpc/docs/vpc)
- [VPC subnets](https://docs.cloud.google.com/vpc/docs/subnets)
- [Routes](https://docs.cloud.google.com/vpc/docs/routes)
- [Networking overview for Compute Engine instances](https://docs.cloud.google.com/compute/docs/networking/network-overview)
- [VPC firewall rules](https://docs.cloud.google.com/firewall/docs/firewalls)
- [Connect to Linux VMs using IAP](https://docs.cloud.google.com/compute/docs/connect/ssh-using-iap)
- [Set up OS Login](https://docs.cloud.google.com/compute/docs/oslogin/set-up-oslogin)
- [About OS Login](https://docs.cloud.google.com/compute/docs/oslogin)
- [Best practices for controlling SSH network access](https://docs.cloud.google.com/compute/docs/connect/ssh-best-practices/network-access)

---

## Day 5 – Cloud Storage and Common GCP Services

### Module 5: Cloud Storage Fundamentals and Temporary Bucket Lab

**Topics**

- Introduction to Cloud Storage and object storage
- Buckets, objects, object names, and prefixes
- Bucket naming requirements and global uniqueness
- Bucket locations: regional, dual-region, and multi-region
- Storage classes and common use cases
- Standard vs. Nearline vs. Coldline vs. Archive
- Uploading, downloading, listing, and deleting objects
- Object metadata and basic organization
- Uniform bucket-level access
- Public access prevention
- Bucket IAM concepts (read-only discussion; trainees do not change IAM)
- Default encryption concepts
- Object Versioning and lifecycle management (conceptual only)
- Soft delete and its cost implications, including what continues to incur charges after a delete
- Cloud Storage vs. persistent disks

**Guided hands-on activity: Create, use, and delete a temporary Cloud Storage bucket**

**Scenario:** A developer needs a temporary place to store a few non-sensitive files for a short test. The bucket acts as the document root of a small test website, whose files are published, checked, replaced, and retired. Create a private Cloud Storage bucket, upload the website files, inspect their metadata, replace and download the page, delete a file, and remove the bucket when finished.

**Lab constraints**

- Project: `sandbox-cloud-450205`
- Bucket location: `asia-southeast1` (Singapore)
- Storage class: Standard
- Maximum: one bucket per trainee
- Maximum total object data: 5 MB per trainee
- Bucket access: uniform bucket-level access and public access prevention enabled
- Labels: `projectcode: cloud-bootcamp` and `owner: <surname>-<first-name>`
- Soft delete: disabled on this disposable training bucket only, where allowed by project policy (the sandbox administrator has approved this, and the default 7-day retention where policy does not allow it)
- No Object Versioning, Autoclass, lifecycle rules, retention locks, hierarchical namespace, public access, or customer-managed encryption keys

**Activity steps**

1. Confirm the active project is `sandbox-cloud-450205`.
2. Choose a globally unique bucket name that starts with the trainee's surname and first name in lowercase, joined by a hyphen, such as `<surname>-<first-name>-bootcamp-<random-suffix>`.
3. Create one regional bucket in `asia-southeast1`, using Standard storage, uniform bucket-level access, and public access prevention, and apply the required labels.
4. For this disposable lab only, set soft-delete duration to `0` at bucket creation, if the project policy allows it. The administrator has approved this. It disables recovery of deleted data.
5. Create three small synthetic website files named `index.html`, `config.json`, and `logo.png`, with a combined size no greater than 5 MB.
6. Upload the three objects to the bucket.
7. Explore the bucket in the Console, covering its location, storage class, access settings, and labels. Then list the objects and inspect basic object metadata such as object name, size, content type, and update time.
8. Change the page locally, upload it again under the same name, and list the objects again to see what changed in its metadata. Object Versioning is disabled, so the new copy replaces the first one.
9. Download the live copy of the page and confirm that its content matches the changed version, not the first one.
10. Delete one object individually, list the bucket to confirm it is gone, and request it once more to capture the not found error.
11. Explain why the bucket is private and why public access should not be enabled for this activity.
12. Delete the remaining objects individually, then delete the empty bucket.
13. Verify that the bucket is gone. The trainee should also verify that no bucket or live objects remain.
14. Work through a sample error from a bucket operation, taken from this lab (captured before cleanup) or from the Cloud Storage documentation, such as a permission or policy error. Apply identify, scope, inspect, test, and verify, and name the likely layer to investigate first.

**Illustrative `gcloud` commands**

Replace the bucket name with a globally unique value that starts with the trainee's surname and first name in lowercase, joined by a hyphen, and `<surname>-<first-name>` in the labels with the same name. Confirm that the current `gcloud` project is correct before running commands.

```bash
BUCKET_NAME="<surname>-<first-name>-bootcamp-<random-suffix>"

gcloud storage buckets create "gs://${BUCKET_NAME}" \
  --project=sandbox-cloud-450205 \
  --location=asia-southeast1 \
  --default-storage-class=STANDARD \
  --uniform-bucket-level-access \
  --public-access-prevention \
  --soft-delete-duration=0 \
  --labels=projectcode=cloud-bootcamp,owner=<surname>-<first-name>
```

Upload and inspect the website files (keep the combined file size at or below 5 MB):

```bash
gcloud storage cp ./index.html ./config.json ./logo.png "gs://${BUCKET_NAME}/"
gcloud storage ls "gs://${BUCKET_NAME}/"
gcloud storage objects describe "gs://${BUCKET_NAME}/index.html"
```

Replace the page, download the live copy, and retire one file:

```bash
gcloud storage cp ./index.html "gs://${BUCKET_NAME}/"
gcloud storage cp "gs://${BUCKET_NAME}/index.html" ./live-index.html
gcloud storage rm "gs://${BUCKET_NAME}/logo.png"
gcloud storage ls "gs://${BUCKET_NAME}/"
gcloud storage objects describe "gs://${BUCKET_NAME}/logo.png"
```

The last command is expected to fail with a not found error. Capture it before cleanup.

Cleanup: remove the remaining known objects individually, then remove the empty bucket. This avoids accidentally deleting unrelated objects.

```bash
gcloud storage rm \
  "gs://${BUCKET_NAME}/index.html" \
  "gs://${BUCKET_NAME}/config.json"

gcloud storage buckets delete "gs://${BUCKET_NAME}"
```

The `--soft-delete-duration=0` setting is appropriate only for disposable training data and means deleted objects cannot be recovered. If the organization enforces soft delete, leave out the soft-delete flag and create the bucket with the default 7-day retention, which the sandbox administrator has approved along with its cost.

**Cost and safety notes**

- Cloud Storage's Always Free allowance applies only to eligible US regions (`us-west1`, `us-central1`, and `us-east1`), not to `asia-southeast1`. Do not describe this Singapore bucket as Always Free.
- Standard storage has no minimum storage duration, making it suitable for this short exercise. Nearline, Coldline, and Archive have minimum durations of 30, 90, and 365 days respectively, and can incur early-deletion charges.
- Storage, operations, and applicable network transfer can be billed. Keep the object size and number of operations very small, use a regional bucket in Singapore, and delete the bucket immediately after the exercise. Google Cloud pricing is based on storage amount and duration, request operations, and applicable network usage; see the live pricing page rather than assuming a fixed free allowance.
- Soft-deleted objects continue to accrue storage charges until the retention period expires. The default soft-delete retention for new buckets is 7 days unless disabled or changed. Disabling soft delete on this disposable bucket avoids that temporary retention cost but also removes recovery protection.
- Never upload personal, confidential, production, or customer data.

**Expected learning outcome:** Trainees can create a basic private regional bucket, upload, list, replace, download and delete small objects, inspect object metadata, understand basic access controls and storage classes, and clean up the bucket while recognizing the cost implications of location, storage class, operations, and soft delete. They can also apply the structured troubleshooting approach to a sample bucket error.

**References**

- [Cloud Storage documentation](https://docs.cloud.google.com/storage/docs)
- [Create a bucket](https://docs.cloud.google.com/storage/docs/creating-buckets)
- [Uniform bucket-level access](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access)
- [Public access prevention](https://docs.cloud.google.com/storage/docs/public-access-prevention)
- [Cloud Storage pricing](https://cloud.google.com/storage/pricing)
- [Soft delete overview and billing considerations](https://docs.cloud.google.com/storage/docs/soft-delete)
- [Disable soft delete](https://docs.cloud.google.com/storage/docs/disable-soft-delete)
- [Delete buckets](https://docs.cloud.google.com/storage/docs/deleting-buckets)

### Module 6: Managed and Serverless Google Cloud Services – Concepts Only

**Topics**

- Introduction to managed services and serverless computing
- Infrastructure management vs. managed application platforms
- Containers and container images (conceptual introduction)
- Cloud Run services and HTTP endpoints
- Cloud Run jobs (overview)
- Request-based scaling and concurrency (high-level overview)
- Authentication and unauthenticated access considerations
- Cloud Run service accounts and permissions
- Cloud Functions (Cloud Run functions): event-driven code, HTTP and event triggers, and when to use a function instead of a container service
- Compute Engine vs. Cloud Run vs. Cloud Functions: when to use each
- Google Kubernetes Engine (GKE): what it is and when teams use it
- Cloud SQL: managed relational databases
- Firestore: NoSQL document database
- BigQuery: data analytics and data warehouse service
- Pub/Sub: asynchronous messaging and event distribution
- Artifact Registry: storage for container images and software packages
- Cloud Load Balancing: distributing application traffic
- Secret Manager: storing and accessing application secrets
- Cloud DNS: managed DNS service
- Choosing a service based on a basic workload requirement
- API not enabled and service not available errors for managed services

**Learning activities – no deployment or resource inspection**

- Use architecture diagrams from the Google Cloud Architecture Center to identify the request path to a Cloud Run service.
- Compare a VM-based workload with a serverless workload using scenarios taken from public case studies.
- Review a sample Cloud Run configuration (YAML or screenshots) taken from the Cloud Run documentation.
- Match simple business requirements to Cloud SQL, Firestore, BigQuery, Pub/Sub, Cloud Run, Cloud Functions, or GKE.
- Compare managed services with self-managed software on Compute Engine.
- Discuss which services require additional setup, APIs, permissions, or cost review before use. Identify the error that would appear if a required API were not enabled.
- Do not create or inspect Cloud Run services, Cloud Functions, container images, Artifact Registry repositories, databases, messaging topics, load balancers, DNS zones, secrets, or Kubernetes clusters.

**Expected learning outcome:** Trainees can recognize common GCP services, explain their primary purpose, and identify suitable services for simple application scenarios without provisioning them.

**References**

- [Google Cloud products](https://cloud.google.com/products)
- [Cloud Run documentation](https://docs.cloud.google.com/run/docs)
- [Cloud SQL documentation](https://docs.cloud.google.com/sql/docs)
- [BigQuery documentation](https://docs.cloud.google.com/bigquery/docs)
- [Pub/Sub documentation](https://docs.cloud.google.com/pubsub/docs)
- [Google Kubernetes Engine documentation](https://docs.cloud.google.com/kubernetes-engine/docs)

---

## Days 6–7 – Basic Terraform for Compute Engine

### Module 7: Infrastructure as Code and Terraform Fundamentals

**Topics**

- Introduction to Infrastructure as Code (IaC)
- Benefits of repeatable and version-controlled infrastructure
- What Terraform does and how it works with Google Cloud
- Terraform configuration files and HashiCorp Configuration Language (HCL)
- Google Cloud provider configuration
- Resources, resource arguments, variables, and outputs
- Terraform state: what it tracks and why it matters
- Remote state and remote backends: why teams use them, state locking, and who can read and change the state
- Creating the trainee's own Cloud Storage bucket for the state, and configuring a remote backend that uses it
- The basic Terraform workflow:
  - `terraform init`
  - `terraform fmt`
  - `terraform validate`
  - `terraform plan`
  - `terraform apply`
  - `terraform destroy`
- Understanding the difference between `plan` and `apply`
- Reading a plan: updates in place versus replacements
- Drift: what happens when a resource is changed outside Terraform
- Inspecting state and changing it safely: backups, removing a resource from state without destroying it, and importing an existing resource
- State locking in practice: what a second run sees while another run holds the lock
- Refactoring a configuration without recreating resources: one definition for several VMs and recording that a resource moved
- Lifecycle rules: ignoring changes, preventing a destroy, and replacement order
- Read-only lookups of existing resources, and input validation
- Plan-only, refresh-only, and targeted runs, and why the last two are the exception
- Basic authentication using the approved training environment and Application Default Credentials (ADC)
- Why long-lived service account keys should not be used
- Referencing the existing VPC and subnet names without creating network resources
- Terraform network interfaces and the difference between an ephemeral external IP and no external IP
- Enabling OS Login through instance metadata
- Connecting to both VMs through IAP TCP forwarding
- Terraform state protection, cleanup, and resource verification
- Why destroying VMs differs from stopping them, and which VM-related components can continue to incur charges
- Troubleshooting a failed Terraform run: authentication, permission, API, zone, and quota errors

### Guided Terraform lab: Provision and securely access one public VM and one private VM

**Lab objective**

Use Terraform to create exactly two temporary Compute Engine VMs in the resources already provided by the training environment. The lab demonstrates the difference between a VM with an ephemeral external IP and a VM with no external IP, while using the same secure administrative access method for both: IAP TCP forwarding and OS Login.

**Target configuration**

| Setting | Public VM | Private VM |
|---|---|---|
| VM name | `<surname>-<first-name>-public-vm` | `<surname>-<first-name>-private-vm` |
| Labels | `projectcode: cloud-bootcamp`, `owner: <surname>-<first-name>` | `projectcode: cloud-bootcamp`, `owner: <surname>-<first-name>` |
| VPC | `bootcamp-vpc` | `bootcamp-vpc` |
| Subnet | `bootcamp-public` | `bootcamp-private` |
| External IP | Ephemeral external IPv4 address | None |
| SSH access | IAP TCP forwarding only | IAP TCP forwarding only |
| Linux authentication | OS Login | OS Login |
| Firewall target tag | A network tag the trainee defines, starting with the name prefix | A network tag the trainee defines, starting with the name prefix |
| IAP firewall rule | One ingress rule the trainee creates in the same configuration; it allows only IAP TCP forwarding traffic to TCP port `22` and targets the tag above | The same rule applies |
| Boot disk | Standard approved boot disk; auto-delete enabled | Standard approved boot disk; auto-delete enabled |

**Architecture**

Both VMs receive the OS Login instance metadata setting. Trainees use IAP TCP forwarding to reach each VM on its internal IP address. The public VM also has an ephemeral external IP for comparison, but SSH must not be opened directly to the internet.

```mermaid
flowchart LR
    User["Trainee workstation"] --> IAP["IAP TCP forwarding
Authenticated tunnel"]
    IAP -->|"TCP 22 via internal IP"| Public["Public subnet VM
Ephemeral external IP
OS Login enabled"]
    IAP -->|"TCP 22 via internal IP"| Private["Private subnet VM
No external IP
OS Login enabled"]
    FW["Trainee-created firewall rule
Source: 35.235.240.0/20
Destination: TCP 22"] -.-> Public
    FW -.-> Private
```

**Critical administrator prerequisites – must be completed before the lab**

Trainees are not allowed to create or modify IAM bindings. The only firewall rule they create is the single IAP rule in their own Terraform configuration. The existing VPC and two subnets alone are not sufficient to guarantee IAP + OS Login access. Before the lab, the sandbox administrator must confirm and prepare all of the following:

1. **IAP TCP forwarding is available** for the project and the trainee identities are authorized to use it.
2. **The trainee creates the firewall rule for IAP.** The trainee's Terraform configuration defines one ingress allow rule on `bootcamp-vpc` for source range `35.235.240.0/20`, protocol TCP, port `22`, named with the trainee's name prefix and targeting a network tag that starts with the trainee's name prefix, which the configuration also assigns to the two VMs. Confirm that the trainee's role allows creating it. The trainee creates no other firewall rule.
3. **Direct internet SSH is not allowed.** Confirm that no broader ingress rule allows TCP port `22` from `0.0.0.0/0` to the public VM. The public VM's external IP is for comparing public and private addressing, not for opening SSH to the internet.
4. **OS Login is enabled on each VM.** The Terraform configuration sets instance metadata `enable-oslogin = "TRUE"` on both instances.
5. **IAM permissions are pre-granted** to the trainee identities. At minimum, confirm the appropriate permissions for VM creation/deletion and subnet use, IAP TCP forwarding (`roles/iap.tunnelResourceAccessor`), and OS Login (`roles/compute.osLogin`). If the VMs have an attached service account, grant the required `roles/iam.serviceAccountUser` permission on that service account. Use the least-privilege access approved by the sandbox administrator.
6. The administrator has approved the ephemeral external IPv4 address on the public VM and the expected sandbox cost. Do not reserve a static external IP.
7. Trainees choose the smallest general-purpose machine type the zone offers, found by comparing the zone's machine types by vCPUs, memory, and hourly price, and a boot disk size based on cost and usage, and any zone in `asia-southeast1` is acceptable (default `asia-southeast1-a`). No exact machine type is given.
8. **Each trainee creates their own state bucket.** The Storage Admin role is enough to create and delete it. In step 7 the trainee creates one bucket named `<surname>-<first-name>-state-bucket` with the Google Cloud CLI or the Console, not with Terraform, and does not change its IAM. Terraform itself writes and removes a lock object in that bucket during a run, which trainees never create, edit or delete by hand. The one-bucket limit is kept by instruction, and the administrator confirms before the lab that a trainee can create the bucket.

**If any prerequisite is missing:** do not weaken the security controls or ask trainees to create IAM bindings or any firewall rule beyond the one IAP rule. Pause the live SSH portion and explain the intended flow from the IAP TCP forwarding and OS Login documentation. The VM provisioning and Terraform plan can still be discussed, but successful IAP access must not be represented as possible until the prerequisites are in place. If a trainee cannot create the state bucket, the lab runs on local state and the remote-state steps are explained from the Terraform documentation.

**Lab steps**

1. Create a new Terraform working directory and write the provider configuration for project `sandbox-cloud-450205` and region `asia-southeast1`. No starter code is provided.
2. Confirm the active project is `sandbox-cloud-450205` and the selected zone is in `asia-southeast1`.
3. Define inputs for the trainee's name prefix (surname and first name in lowercase, joined by a hyphen), the machine type they chose (the smallest general-purpose type the zone offers), and the zone, and set them.
4. Define the two VM resources so that both attach to `bootcamp-vpc`, the public VM to `bootcamp-public` and the private VM to `bootcamp-private`, and add outputs for each VM's internal and external IP addresses.
5. Configure the public VM to receive an ephemeral external IP and the private VM to have no external IP.
6. Configure both VMs to match the rest of the target configuration: OS Login (`enable-oslogin = "TRUE"`), the required labels, the names, the boot disk, and a network tag that starts with the trainee's name prefix. Also define the one ingress firewall rule that allows only IAP TCP forwarding traffic to the VMs carrying that tag.
7. Create your own state bucket with the Google Cloud CLI or the Console, not with Terraform: name it `<surname>-<first-name>-state-bucket`, make it regional in `asia-southeast1` with the Standard class, uniform bucket-level access and public access prevention, label it `projectcode: cloud-bootcamp` and `owner: <surname>-<first-name>`, and leave versioning off. Confirm its settings in the Console or with the CLI.
8. Configure the working directory to keep its state remotely in the trainee's own state bucket.
9. Run `terraform init`, `terraform fmt`, and `terraform validate`.
10. Run `terraform plan`. The plan must show exactly two `google_compute_instance` resources and one `google_compute_firewall` resource to be created. It must not create or modify a VPC, subnet, route, other firewall rule, IAM binding, service account, static address, or standalone disk.
11. Review the plan against the target configuration. Apply only if the resource count, machine type (the one confirmed on Day 2), disk settings, external IP configuration, and firewall rule match it.
12. Run `terraform apply` to provision the two VMs.
13. Confirm that the state is stored in the trainee's own remote bucket and that no local state file was created.
14. Explore both VMs in the Console. Compare their subnet, internal IP, external IP, zone, machine type, and boot disk, and check that what the Console shows matches the configuration.
15. Connect to both VMs using IAP TCP forwarding and OS Login. Do not use direct SSH to the public VM's external IP.
16. From the trainee workstation, use the following commands, replacing the names and zone with the actual values:

```bash
gcloud compute ssh <surname>-<first-name>-public-vm \
  --project=sandbox-cloud-450205 \
  --zone=<CHOSEN_ZONE> \
  --tunnel-through-iap

gcloud compute ssh <surname>-<first-name>-private-vm \
  --project=sandbox-cloud-450205 \
  --zone=<CHOSEN_ZONE> \
  --tunnel-through-iap
```

17. Compare the access paths. Explain why the private VM can be reached without an external IP and why the public VM should still use IAP + OS Login rather than exposing SSH directly.
18. Change one label on one of your VMs in the Console, run `terraform plan`, and record the drift it reports. Apply the plan, only if it shows nothing but that label being put back, so the VM matches the configuration again.
19. Make two changes to your configuration, one that the plan shows as an update in place and one that it shows as a replacement. Run a plan for each without applying it, explain from the provider documentation why the two plans differ, and then revert both changes.
20. End Day 6: run `terraform destroy` from the same directory and state, review its plan, and verify that both VMs, their auto-delete boot disks, and the firewall rule are gone. Keep the configuration, the state bucket, and the state, so that no VM runs overnight.
21. Start Day 7: run `terraform init` and `terraform plan` from your saved configuration against the state in your bucket, check that the plan creates the same two VMs and firewall rule as the plan you applied after the review in step 11, and apply it only if the two plans match.
22. List the resources recorded in the state and show the recorded attributes of one VM. Explain what the state holds that needs protecting and who can read it on the remote backend.
23. Make a small change to the configuration so that a run has something to confirm. Start a run that stops at its confirmation prompt and, from a second terminal in the same directory, start another run on the same state and capture the error it receives. Decline the first run so that neither is applied, revert the change, and explain who held the lock and why a lock is never forced open while another run may be live. This works on local state too.
24. Back up the state. Rewrite the two VM definitions as one definition that creates both VMs, and record where each existing VM has moved to. Run a plan and confirm that it shows the two VMs moved and nothing created, changed, or destroyed. Apply it only if the plan changes only the state.
25. Remove one VM from the state without destroying it, and run a plan to see what Terraform now proposes (do not apply it). Then bring the existing VM back into the state and run a plan again, which must no longer propose to create it or replace it. Record the resource address and the VM you chose before each state change.
26. Add a rule to one VM so that Terraform ignores changes to its labels, change a label in the configuration, and run a plan to see whether it reports the change. Explain what the rule would hide in real use, then remove the rule and the label change.
27. Add a rule that makes Terraform refuse to destroy one VM. Run a destroy plan without applying it, capture the refusal, and explain when such a protection is used. Remove the rule before the real destroy.
28. Replace the written subnet name for each VM with a read-only lookup of the existing subnet, and run a plan that shows no change to the VMs and no new resource.
29. Add a rule to the zone input so that a zone outside `asia-southeast1` is rejected. Run a plan with such a zone to capture the rejection, explain how it differs from a zone or quota error that only the API can raise, and restore the right zone.
30. Run `terraform destroy` from the same directory and state. Review the plan and confirm that it deletes only the two trainee-created VMs and the trainee's firewall rule.
31. Verify that both VMs, their auto-delete boot disks, and the firewall rule are gone. Confirm that no static external IP, standalone disk, or other resource was left behind. Preserve the Terraform state until destroy and verification have completed, then delete it: on the remote backend, only the trainee's own state object, together with the state backup and any local state files. Keep the state bucket, which the Day 8 lab uses.
32. Work through a failed Terraform output (a failed `terraform validate`, `plan`, or `apply`), produced by introducing a fault into the trainee's own configuration or taken from a documented example. Apply identify, scope, inspect, test, and verify, and name the likely layer to investigate first.

**Note on the import step.** An imported VM can show differences, such as in its boot disk settings, that the trainee has to read and explain, and a plan that would replace the VM is never applied. This has not been checked against live Google Cloud.

**Terraform commands**

Run these commands from the same working directory:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

After both VMs have been inspected and accessed, destroy them:

```bash
terraform destroy
```

Review the proposed deletion and confirm it removes only the two trainee-created Compute Engine VMs. The `auto_delete = true` setting configures each boot disk to be deleted with its VM. Run it at the end of Day 6 and again at the end of the lab. Verify that both instances and disks are gone before deleting any state. Keep the state until verification has finished. At the end of the lab, the trainee deletes their own state object, or removes the local state if the local-state fallback was used. The state bucket and the configuration files are kept, because the Day 8 monitoring lab reuses the bucket, refactors the configuration to provision the VM in an autoscaling group, and deletes the bucket.

**Expected learning outcome:** Trainees can write and modify a basic Terraform configuration, understand provider/resource/variable/output/state concepts, create their own state bucket and keep Terraform state in a remote backend in it, provision two Compute Engine VMs in existing public and private subnets, explain the difference between an ephemeral external IP and no external IP, securely connect to both VMs using IAP TCP forwarding and OS Login, destroy both VMs with Terraform, explain drift and the difference between an in-place update and a replacement in a plan, inspect and safely change the state, refactor and protect a configuration without recreating its VMs, and troubleshoot a failed Terraform run with the structured approach.

**References**

- [Terraform overview for Google Cloud](https://docs.cloud.google.com/docs/terraform/overview)
- [Terraform authentication for Google Cloud](https://docs.cloud.google.com/docs/terraform/authentication)
- [Google provider documentation – `google_compute_instance`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_instance)
- [Create an instance in a specific subnet](https://docs.cloud.google.com/compute/docs/instances/create-vm-specific-subnet)
- [Connect to Linux VMs using IAP](https://docs.cloud.google.com/compute/docs/connect/ssh-using-iap)
- [Set up OS Login](https://docs.cloud.google.com/compute/docs/oslogin/set-up-oslogin)
- [Use IAP for TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
- [Terraform CLI workflow](https://developer.hashicorp.com/terraform/cli/run)
- [Terraform destroy command](https://developer.hashicorp.com/terraform/cli/commands/destroy)

---

## Day 8 – Monitoring, Logging, and Troubleshooting in Practice

### Module 8: Cloud Monitoring and Cloud Logging – Console Lab

**Topics**

- Introduction to Google Cloud Observability
- Cloud Monitoring overview
- Metrics, time series, and monitored resources
- Dashboards and charts
- Alerting policies and notification channels
- Uptime checks (conceptual overview)
- Cloud Logging overview
- Logs Explorer
- Resource and application logs
- Audit logs: Admin Activity and Data Access (conceptual overview)
- Ops Agent overview for VM metrics and logs
- Using logs and metrics together during troubleshooting
- Refactoring the Terraform configuration from Days 6 and 7 so the VM is created through an instance template, a managed instance group, and an autoscaler
- Autoscaling and its metrics: the group's size, how a size change appears in the metrics and in the logs, and the cost bounds on an autoscaler
- Applying identify, scope, inspect, test, and verify with logs and metrics to errors from earlier days

**Guided hands-on lab: Monitor an autoscaling group provisioned from your own Terraform configuration**

1. Confirm the active project is `sandbox-cloud-450205` and work out the estimated VM-hours and cost of the lab from public pricing, counting one VM for the lab and one more for the spike window.
2. Refactor your own Terraform configuration from Days 6 and 7 so that the VM is created through an instance template, a managed instance group, and an autoscaler. The group's VM is in `bootcamp-private` with no external IP, so the public VM is not created. Keep the IAP firewall rule, OS Login, the network tag, and the labels, and start every name with your surname and first name in lowercase, joined by a hyphen.
3. Provision the group from the refactored configuration, following the same workflow and apply check. The plan must create only the template, the group, the autoscaler, and the firewall rule, with the autoscaler's maximum at `2`, and your estimate must be within your VM-hour allowance before you apply.
4. Explore Cloud Monitoring in the Console and identify the built-in metrics the group's VM and the group report and what each shows about their health.
5. Build one dashboard with at least two charts of a VM's metrics, one of them showing the group's size. Start its name with your surname and first name in lowercase, joined by a hyphen.
6. Create one alerting policy on a VM metric, with a condition you choose by reasoning about what a stopped VM looks like in that metric. Name it the same way and attach no notification channel.
7. Stop the group's VM and observe the alerting policy until its incident opens. Let the group restore the VM, or restart it yourself, observe the incident close, and record when each happened, what the group did, and what the metric showed.
8. Raise the autoscaler's minimum by one in the configuration, run a plan, and apply it once the plan shows that it changes only the autoscaler. Observe the group grow to two VMs on the dashboard. After no more than 20 minutes, lower the minimum again and apply it the same way, recording when each change happened and what the metrics showed.
9. Explore Logs Explorer in the Console, find the log entries that record the creation, stop, and restart of a VM and the creation of the second VM by the group, and record each entry's timestamp, severity, resource type, and message.
10. Pick the point on a dashboard chart where the incident opened and the point where the group grew, find the log entries that explain each, and explain how the metrics and the log entries together support troubleshooting.
11. Cause one harmless error that changes nothing, such as a create request with a zone or machine type that does not exist, or a request for a VM that does not exist. Find its log entry in Logs Explorer and record the timestamp, severity, resource type, and error message. If the error leaves no log entry, explain why and cause a second one.
12. Apply identify, scope, inspect, test, and verify to the error. Use its log entry and the VM metrics together to confirm which layer failed, and state which layers the metrics rule out.
13. Delete the alerting policy and the dashboard. Then run `terraform destroy`, verify that the group, its VMs, the instance template, the autoscaler, their boot disks, and the firewall rule are gone and that no monitoring resource, standalone disk, or static external IP address was left behind, and only then delete the state (on the remote backend, only your own state object), then your own state bucket, and the local working directory.

**Important:** Use built-in VM metrics only. Do not install an agent. Do not create notification channels, uptime checks, logging sinks, log-based metrics, or any monitoring resource beyond the one dashboard and one alerting policy. Cause only the one harmless error described in step 11, and never change IAM, firewall, network, or project settings to provoke an error. Do not assume that dashboards, alerting policies, notification channels, logging sinks, or Ops Agent installations already exist. Check the current Cloud Monitoring and Cloud Logging pricing before creating a monitoring resource. Do not add a health check or autohealing, do not generate load, and never delete the group's VM by hand: the group would create it again, and the group is removed only through Terraform.

**Cost plan for the autoscaling group**

- **No extra VM at baseline.** The group's single VM replaces the two VMs of the Terraform lab, so a trainee runs one VM for most of the lab and two only during the spike. It has no external IP, so no external IPv4 address is billed. The instance template, the group, and the autoscaler cost nothing themselves.
- **Hard cap.** The autoscaler's maximum is `2`, which the trainee checks in the plan before every apply. No load is generated, so the group changes size only when the trainee changes the minimum.
- **Time box.** The spike lasts at most 20 minutes. Both size changes are planned and checked before they are applied, and the group is removed only with `terraform destroy`.
- **Estimate before the first apply.** Before the first apply, the trainee works out the lab's VM-hours from public pricing: one VM for the lab plus one more for the spike window, and checks that it fits in what remains of their $2 budget after the earlier labs. For example, a four-hour lab with a 20-minute spike is about 4.3 VM-hours, against 8 for two VMs running the whole lab.
- **Not yet checked.** It has not been checked against live Google Cloud that the instance template, the group, and the autoscaler accept the smallest machine type. A trainee whose group rejects it records the exact error, uses the next smallest general-purpose machine type the zone offers for the group only, and records the type used and why.
- **Budget and quota.** The trainee's VM-hour allowance is what remains of the $2 budget after the earlier labs, worked out from public pricing for the chosen machine type. If the spike meets a CPU quota error, the trainee lowers the minimum again and tries later.

**Expected learning outcome:** Trainees can explain what Cloud Monitoring and Cloud Logging are used for, explore them in the Console on a VM provisioned in an autoscaling group from their own refactored Terraform configuration, build a simple dashboard and an alerting policy, show a one-VM scale-out in the metrics and the logs, interpret basic metrics and logs, understand how observability supports troubleshooting, and use logs and metrics together to confirm which layer failed in an error they caused.

**References**

- [Cloud Monitoring overview](https://docs.cloud.google.com/monitoring/docs/monitoring-overview)
- [Cloud Logging overview](https://docs.cloud.google.com/logging/docs/overview)
- [View and analyze log entries with Logs Explorer](https://docs.cloud.google.com/logging/docs/view/logs-explorer-interface)
- [Instance templates](https://docs.cloud.google.com/compute/docs/instance-templates)
- [Autoscaling groups of instances](https://docs.cloud.google.com/compute/docs/autoscaler)

---

# 4. Suggested daily training allocation

Use this as a guide for an eight-hour working day. Adjust the balance based on the topic and the time required for the VM labs.

| Session | Suggested duration |
|---|---:|
| Reading the brief and researching the concepts | 2 hours |
| Worked examples from the documentation | 1 hour |
| Hands-on lab or scenario exercises | 3 hours |
| Troubleshooting practice and review | 1 hour |
| Write-up, self-checks, and cleanup verification | 1 hour |
| **Total** | **8 hours** |

For days without live provisioning, use the hands-on allocation for console navigation, command-line exploration, written comparisons, architecture diagrams, configuration reading, and examples that trainees source from documentation. Do not create additional GCP resources to fill the lab time.

---

# 5. Administrator preparation checklist

Before the first training day, confirm the following:

- Trainees can access project `sandbox-cloud-450205`.
- The VPC `bootcamp-vpc` exists.
- The subnets `bootcamp-public` and `bootcamp-private` exist in `asia-southeast1`.
- Any zone within `asia-southeast1` is acceptable, and the default is `asia-southeast1-a`.
- Each trainee may run at most two VMs at once, and trainees know that their budget is $2 for the whole bootcamp. Trainees choose the smallest general-purpose machine type the zone offers, comparing the zone's machine types by vCPUs, memory, and hourly price, and a boot disk size by cost and usage. The course does not name an exact machine type, and the instructor confirms the choice before the first VM is created.
- The only live gate is the instructor's machine type check before each trainee's first VM on Day 2. Every later apply is a self-check against the conditions the lab states, and each plan and output is kept as DoD evidence.
- Each trainee's budget is $2 for the whole bootcamp. Tell trainees before the first lab, and check each trainee's spend against it at the end of each day.
- Planning assumption, to be confirmed against current Compute Engine pricing before the first lab: a trainee uses about 30 VM-hours across Days 2 to 8, about 8 of them with an external IP. At the smallest machine type this stays well under $2, while a larger type can use most or all of the budget, which is why the smallest type is required and confirmed.
- For the Day 6 Terraform lab, IAP TCP forwarding is available and the IAP TCP forwarding API is enabled where required.
- Each trainee creates one ingress firewall rule for IAP in the Terraform lab. It allows TCP `22` from `35.235.240.0/20` to only that trainee's own VMs, through a network tag that starts with their name prefix. The role that allows creating it is granted, and each trainee checks the rule in their own plan before applying.
- No broader firewall rule exposes SSH on TCP `22` to `0.0.0.0/0` for the public VM.
- Trainees have the required IAP TCP forwarding role (`roles/iap.tunnelResourceAccessor`) and OS Login role (`roles/compute.osLogin`), plus the least-privilege Compute Engine permissions needed to create/delete VMs and use the supplied subnets. If a VM has an attached service account, the required `roles/iam.serviceAccountUser` permission is granted on that service account.
- The approved VM access method is documented. Do not assume IAP, SSH, external IP access, or internet egress is configured.
- Trainees are granted these roles before the labs: Compute Instance Admin (v1), Compute Network User, Compute OS Login, Compute Security Admin, IAP-secured Tunnel User, Service Account User, Storage Admin, and Viewer (Legacy). This gives them read access to routes, read and write access to firewall rules, and the IAP and OS Login access the labs need.
- These roles are broader than the labs need: they also allow creating, changing and deleting firewall rules, which affect every trainee's VMs on `bootcamp-vpc`, and creating extra buckets. The guardrails in section 1 are enforced by instruction, not by IAM, so check for out-of-scope resources after each lab, check that the existing firewall rules are unchanged, and do not grant further roles.
- For the Day 5 Cloud Storage activity, the sandbox administrator has approved one temporary bucket per trainee in `asia-southeast1`, with a maximum of 5 MB of sample objects per trainee and immediate end-of-lab cleanup.
- Trainees hold the Storage Admin role, which covers the permissions needed to create/list/describe/delete their training bucket and create/list/get/delete objects. Bucket creation requires `storage.buckets.create`; Console bucket creation may also require `storage.buckets.list` and `resourcemanager.projects.get`. Bucket and object cleanup requires the corresponding bucket/object delete and list permissions. Storage Admin also reaches other buckets, so the one-bucket and 5 MB limits are kept by instruction.
- The administrator has confirmed that the project policy permits `--soft-delete-duration=0` for this disposable training bucket, or has explicitly approved the storage cost of any enforced soft-delete retention. Disabling soft delete is only for this new lab bucket and makes deleted objects unrecoverable.
- The approved bucket location is `asia-southeast1`, storage class is Standard, uniform bucket-level access is enabled, public access prevention is enforced, and versioning/Autoclass/retention features remain disabled.
- The bucket naming convention (globally unique, starting with the trainee's surname and first name in lowercase, joined by a hyphen), the required `projectcode` and `owner` labels, and a cleanup verification procedure are distributed to trainees.
- Terraform CLI is installed or a supported execution environment is available.
- Google Cloud authentication for Terraform uses the approved sandbox identity and does not require trainees to create service account keys.
- The Terraform code each trainee writes creates exactly two `google_compute_instance` resources, one in `bootcamp-public` with an ephemeral external IP and one in `bootcamp-private` without an external IP, plus one `google_compute_firewall` resource. Both VMs enable OS Login and use the trainee-defined IAP SSH network tag that the firewall rule targets. It must not create any other firewall rule, or any IAM, VPC, subnet, route, static IP, Cloud Storage bucket, or service account resources. Later the same two VMs are written as one definition, with the subnet lookup and the zone validation. Before the refactor is applied, the trainee checks that its plan changes only the state. Before each state change in the remove-and-import exercise, the trainee records the resource address and the VM. Both are kept as DoD evidence. A plan that would create a VM that already exists is never applied.
- For the Terraform lab, each trainee creates their own state bucket, named `<surname>-<first-name>-state-bucket`, with the Google Cloud CLI or the Console. The Storage Admin role is enough to create and delete it, and the one-bucket limit is kept by instruction. The trainee checks its settings after creating it, and that it is gone at the end of the Day 8 lab.
- For the Day 8 monitoring lab, the sandbox administrator has approved one dashboard and one alerting policy per trainee and granted the access to create, view, and delete them and to view logs, and each trainee has kept their Terraform configuration from Days 6 and 7. The administrator has also confirmed that the Compute Instance Admin (v1) role covers instance templates, instance groups, and autoscalers, and sets each trainee's VM-hour allowance for the lab from the trainee's $2 budget.
- On the concept-only days, trainees source IAM policies, firewall rules and architecture diagrams from documentation.
- Trainees source their own troubleshooting examples from documentation or their own labs: project, region, and API errors and `Permission denied` (Day 1), VM provisioning, unavailable-zone, and connectivity errors (Days 2–3), a failed SSH connection (Day 4), a bucket operation error (Day 5), and a failed Terraform output (Day 7), a harmless error they cause themselves and find in the logs (Day 8), plus a cost example built from public pricing information.
- The VM naming convention (every resource name starts with the trainee's surname and first name in lowercase, joined by a hyphen) and the required `projectcode` and `owner` labels are distributed to trainees.
- A cleanup procedure is available to identify and remove trainee-created VMs left behind after each lab, subject to administrator approval.

---

# 6. Scope boundaries and recommendations

This eight-day bootcamp is intended to establish basic familiarity with Google Cloud, not production-level independent administration. Keep practical work focused on the existing sandbox, temporary Compute Engine instances, and the single small Cloud Storage bucket allowed for the Day 5 lab.

| Cover with guided hands-on practice | Cover conceptually / with examples only |
|---|---|
| Google Cloud Console, Cloud Shell, and basic `gcloud` commands, including installing and signing in to the Google Cloud CLI on the workstation | API enablement and project-level administration |
| Reading IAM policy examples | Creating or changing IAM roles, policies, or service accounts |
| Creating, inspecting, and deleting a temporary Compute Engine VM | Creating disks, snapshots, static IP resources, or other standalone infrastructure |
| Using the existing `bootcamp-vpc` and supplied subnets | Creating or modifying VPCs, subnets, routes, firewall rules, or network tags (other than the Day 6 IAP rule and its tag) |
| Comparing VM network interfaces in public and private subnets | Changing firewall or routing policy to force connectivity |
| Reading firewall examples and reasoning about traffic | Deploying VPN, Cloud NAT, peering, load balancing, or hybrid connectivity |
| Creating one temporary private Cloud Storage bucket in `asia-southeast1`, uploading up to 5 MB of sample objects, and deleting the bucket after the lab | Creating additional buckets (other than the trainee's own Terraform state bucket), public buckets, large object sets, or storage configurations outside the Day 5 exercise |
| Reviewing Cloud Run and managed-service architecture diagrams | Deploying Cloud Run, Cloud Functions, GKE, databases, Pub/Sub, or other managed services |
| Interpreting metrics, logs, and error output; in the Day 8 lab, exploring an autoscaling group's VM metrics and logs in the Console, building one dashboard and one alerting policy, watching a one-VM scale-out, and finding a harmless error the trainee caused in the logs | Creating further dashboards or alerts, notification channels, uptime checks, logging sinks, or log-based metrics |
| Terraform plan/apply/destroy for two Compute Engine VMs (one public-subnet VM with an ephemeral external IP and one private-subnet VM with no external IP), using IAP + OS Login, with the state kept in a bucket the trainee creates for it | Terraform provisioning of networks, IAM, firewall rules other than the one IAP rule, Cloud Storage, databases, static external IPs, or any non-VM resource other than the Day 8 instance template, managed instance group, and autoscaler |

## Final recommendation

Use the additional three days compared with the original five-day plan to slow down the most important beginner topics rather than add more services or assessments:

- Give Compute Engine a dedicated day for first-time VM provisioning and cleanup.
- Give VPC/subnet concepts a separate day with a side-by-side public/private subnet comparison.
- Give firewall rules and secure connectivity their own day so trainees can understand access dependencies without modifying shared network controls.
- Add one tightly controlled Cloud Storage activity: one private regional Standard bucket per trainee, up to 5 MB of sample files, no advanced storage features, and cleanup at the end of the lab.
- Keep other managed GCP services conceptual to respect the sandbox restrictions.
- Give Terraform two days: the first for creating the trainee's own state bucket and a first configuration, the second for changing state safely, with the VMs destroyed at the end of each day so that none runs overnight.
- Give Cloud Monitoring and Cloud Logging a dedicated day so trainees can explore the autoscaling group they provisioned with Terraform in the console, build a simple dashboard and alerting policy, and use logs and metrics to confirm which layer failed in errors they have already met.
- Teach troubleshooting, VM lifecycle, and cost awareness progressively, one layer per day, instead of in a standalone module. Each new topic is paired with the errors it produces and the cleanup and cost checks it needs.
- Give Terraform a full day so trainees can provision two VMs in the supplied subnets, compare external-IP behavior, securely connect to both through IAP + OS Login, and destroy both with Terraform.

The course remains guided and exploratory throughout. **There is no capstone and no graded checkpoint.** Every live VM must be deleted at the end of its lab, and each trainee verifies their own cleanup before leaving the training environment. The Day 5 Cloud Storage activity is limited to one private bucket per trainee and no more than 5 MB of sample objects; the bucket and objects must be deleted immediately after the exercise. The final Terraform lab provisions exactly two temporary Compute Engine VMs, one in each supplied subnet, and uses IAP TCP forwarding with OS Login for secure SSH access to both.
