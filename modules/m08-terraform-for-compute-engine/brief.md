# M08 Brief: Infrastructure as Code and Terraform Fundamentals

**Day:** 6 · **Builds on:** M04 (VM lifecycle and cleanup verification), M03 and M05 (the supplied subnets, IAP and OS Login concepts) and M06 (buckets and objects, the home of remote state)

## Objective

The trainee can write and modify a basic Terraform configuration, explain the provider, resource, variable, output and state concepts, keep the state in a remote backend, provision two Compute Engine VMs in the existing public and private subnets, explain the difference between an ephemeral external IP and no external IP, connect securely to both VMs using IAP TCP forwarding and OS Login, destroy both VMs with Terraform, and troubleshoot a failed Terraform run with the structured approach.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Infrastructure as Code | Introduction to IaC; benefits of repeatable and version-controlled infrastructure; what Terraform does and how it works with Google Cloud | What problem does IaC solve compared with working in the console, and how does Terraform turn configuration into resources? |
| Configuration language | Configuration files and HashiCorp Configuration Language (HCL); Google Cloud provider configuration; resources, resource arguments, variables and outputs; referencing the existing VPC and subnet names without creating network resources | How do provider, resource, variable and output blocks fit together, and how does a configuration refer to infrastructure it does not manage? |
| Terraform state | What state tracks and why it matters; state protection, cleanup and resource verification; drift when a resource is changed outside Terraform | What does state record, what goes wrong if it is lost before a destroy, how is it protected, and what happens when a resource is changed outside Terraform? |
| Remote state | Remote backends and why teams use them; state locking; who can read and change remote state; sensitive values in state | What does a remote backend change compared with local state (where the state lives, who can read or change it, and what happens when two runs overlap), and what must exist before the workflow can use one? |
| The Terraform workflow | `terraform init`, `terraform fmt`, `terraform validate`, `terraform plan`, `terraform apply`, `terraform destroy`; the difference between plan and apply; reading a plan: updates in place versus replacements | What does each workflow step do, what must the plan show before an apply is safe, and how does a plan show an update in place versus a replacement? |
| Authentication | Basic authentication using the approved training environment and Application Default Credentials (ADC); why long-lived service account keys should not be used | How does Terraform obtain credentials from ADC, and why are service account keys avoided? |
| VM network interfaces | Terraform network interfaces; the difference between an ephemeral external IP and no external IP | How does a VM's network interface end up with an external IP or without one, and what is the difference between an ephemeral and a static address? |
| Secure access | Enabling OS Login through instance metadata; connecting to both VMs through IAP TCP forwarding | How is OS Login enabled on a VM instance, and what must be in place before an IAP tunnel to a VM's internal IP works? |
| Destroy, lifecycle and cost | Why destroying differs from stopping; VM-related components that can continue to incur charges, such as boot disks and external IP addresses; verifying after a destroy | What keeps costing money if the VMs are stopped instead of destroyed, and what must be checked after a destroy? |
| Troubleshooting a Terraform run | A failed validate, plan or apply: authentication, permission, API, zone and quota errors; the identify, scope, inspect, test and verify approach | Which layer does each kind of failed validate, plan or apply point to, and what is checked first? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Project and region | Project `sandbox-cloud-450205`; region Singapore (`asia-southeast1`); any zone in that region (the default is `asia-southeast1-a`); a general-purpose machine type and a boot disk size the trainee chooses by cost and usage |
| Tooling | Terraform CLI with the Google provider (`hashicorp/google`, version `>= 6.0, < 8.0`) |
| Authentication | The approved sandbox identity through ADC. No service account keys are created or used |
| Naming | Every resource name starts with the trainee's surname and first name in lowercase, joined by a hyphen. A name of more than one word, or with accents or apostrophes, is written in lowercase without accents or apostrophes and with its words joined by hyphens, for example `de-la-cruz-maria`. Where two trainees would share an identifier, the trainer assigns a numeric suffix such as `-2` |
| Starter code | None. The trainee writes the configuration |
| Configuration scope | Exactly two Compute Engine VM instances and one firewall rule. No VPC, subnet, route, other firewall rule, IAM binding, service account, static address, standalone disk or Cloud Storage bucket |
| Firewall rule | The trainee creates exactly one ingress firewall rule on `bootcamp-vpc`, named with the trainee's name prefix, as part of the configuration. It allows only the IAP TCP forwarding traffic that SSH needs and targets only the trainee's own two VMs through a network tag the trainee defines, starting with the trainee's name prefix. The rule is destroyed with the VMs. No other firewall rule is created or changed |
| Remote state | The state is kept in a Cloud Storage bucket the administrator prepares for each trainee, named with the trainee's name prefix followed by `-state-bucket`, for example `tumnog-toni-state-bucket`. Trainees write and delete only the state object in their own bucket and do not create or modify the bucket, its settings or its IAM. If the bucket or the trainee's access to it is not in place, the lab runs on local state, steps 7 and 11 pause, and the trainer supplies sample output of the remote backend for the trainee to explain |
| Apply gate | Apply only after the instructor confirms the resource count, machine type, disk settings, external IP configuration and firewall rule shown in the plan, including the plan that resolves the drift in step 15 |
| Drift exercise | In the console the trainee changes only one label on one of their own VMs. The two configuration changes in step 16 are planned only, never applied, and are reverted before the destroy. No other change is made outside Terraform |
| SSH | Through IAP TCP forwarding and OS Login only. No direct SSH to the public VM's external IP, and no rule allowing `0.0.0.0/0` on TCP port 22 |
| Administrator prerequisites | Before live access, the administrator has made IAP TCP forwarding available, pre-granted the trainee's IAP, OS Login, VM and firewall rule permissions, prepared a state bucket for each trainee and granted the trainee access to it, and approved the ephemeral external IP and its cost. Trainees create or modify none of these |
| If a prerequisite is missing | Security controls are not weakened and trainees do not create IAM bindings or any firewall rule beyond the one in the Firewall rule constraint. The live SSH portion pauses and the trainer supplies screenshots or command output. Provisioning and the plan can still proceed. The fallback for a missing state bucket is under Remote state |
| Inputs | None from the trainer. The trainee produces a failed validate or plan by introducing a fault into their own configuration (such as an undefined variable or an invalid zone), or takes a documented failed Terraform output, citing the source |
| Cost | VMs in Singapore are sandbox-funded, potentially billable usage and are not Always Free. No static external IP is reserved. The sandbox budget is $5 per month, shared by all trainees. No VM is left running beyond the lab |
| Cleanup | `terraform destroy` removes both VMs. Verification finishes first. Only then does the trainee delete their own state object and any local state files. The configuration files are kept, because M09 provisions the VMs again from them |

### Target configuration

| Setting | Public VM | Private VM |
| --- | --- | --- |
| VM name | Starts with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-public-vm` | Starts with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-private-vm` |
| Labels | `projectcode: cloud-bootcamp`; `owner:` the trainee's surname and first name in lowercase, joined by a hyphen | `projectcode: cloud-bootcamp`; `owner:` the trainee's surname and first name in lowercase, joined by a hyphen |
| VPC | `bootcamp-vpc` | `bootcamp-vpc` |
| Subnet | `bootcamp-public` | `bootcamp-private` |
| External IP | Ephemeral external IPv4 address | None |
| SSH access | IAP TCP forwarding only | IAP TCP forwarding only |
| Linux authentication | OS Login | OS Login |
| Network tag | A tag the trainee defines, starting with the trainee's name prefix, which the trainee's firewall rule targets | The same tag |
| Linux image | Debian 12 | Debian 12 |
| Boot disk | Standard boot disk, size chosen by the trainee; auto-delete enabled | Standard boot disk, size chosen by the trainee; auto-delete enabled |

## Labs

### Lab 8.1: Provision and securely access one public VM and one private VM

| Step | What the trainee does |
| --- | --- |
| 1 | Creates a new Terraform working directory and writes the provider configuration for project `sandbox-cloud-450205` and region `asia-southeast1`. |
| 2 | Confirms the active project is `sandbox-cloud-450205` and the selected zone is in `asia-southeast1`. |
| 3 | Defines inputs for the trainee's surname and first name, the machine type and the zone the trainee chose, and sets them. |
| 4 | Defines the two VM resources so that both attach to `bootcamp-vpc`, the public VM to `bootcamp-public` and the private VM to `bootcamp-private`, and adds outputs for each VM's internal and external IP addresses. |
| 5 | Configures the public VM to receive an ephemeral external IP and the private VM to have no external IP. |
| 6 | Configures both VMs to match the rest of the target configuration: OS Login, network tag, boot disk, names and labels. Also defines the one firewall rule described in the stack constraints. |
| 7 | (Conditional on the administrator-prepared state bucket and the trainee's access to it) Configures the working directory to keep its state remotely in the trainee's own state bucket. |
| 8 | Runs `terraform init`, `terraform fmt` and `terraform validate`. |
| 9 | Runs `terraform plan` and checks which resources it would create, change or destroy. |
| 10 | Runs `terraform apply` to provision the two VMs, once the apply gate in the stack constraints is met. |
| 11 | (Conditional on the administrator-prepared state bucket and the trainee's access to it) Confirms the state is stored remotely in the trainee's own state bucket and that no local state file was created. |
| 12 | Explores both VMs in the console, compares their subnet, internal IP, external IP, zone, machine type and boot disk, and checks that what the console shows matches the configuration. |
| 13 | (Conditional on the administrator prerequisites) Connects to each VM using IAP TCP forwarding and OS Login, not by direct SSH to the public VM's external IP. |
| 14 | Compares the two access paths: why the private VM can be reached without an external IP, and why the public VM should still use IAP and OS Login rather than exposing SSH directly. |
| 15 | Changes one label on one VM in the console, runs `terraform plan` and records the drift it reports, then applies the plan, once the instructor confirms what it changes, so the VM matches the configuration again. |
| 16 | Makes two changes to the configuration, one that the plan shows as an update in place and one that it shows as a replacement, runs a plan for each without applying it, and explains from the provider documentation why the two plans differ. The trainee then reverts both changes. |
| 17 | Runs `terraform destroy` from the same directory and state, and reviews its plan. |
| 18 | Verifies that both VMs, their boot disks and the firewall rule are gone and that nothing else was left behind, keeping the state until destroy and verification have finished, and then deletes the state: on the remote backend, only the trainee's own state object. |
| 19 | Works through a failed Terraform output (a failed validate, plan or apply), produced by introducing a fault into the trainee's own configuration or taken from a documented example, applying identify, scope, inspect, test and verify and naming the layer to investigate first. |
| **Acceptance** | The plan shows exactly two Compute Engine VM resources and one firewall rule to be created, and no VPC, subnet, route, other firewall rule, IAM binding, service account, static address or standalone disk.<br>Both VMs and the firewall rule were provisioned to match the target configuration.<br>The trainee compares the two VMs' subnet, internal IP, external IP, zone, machine type and boot disk.<br>Each VM is reached through IAP TCP forwarding and OS Login with no direct SSH to the public VM's external IP. Where the administrator prerequisites are not in place, the trainee explains the intended flow from trainer-provided output instead.<br>The trainee explains the difference between an ephemeral external IP and no external IP, why the private VM is reachable without one, and why the public VM still uses IAP and OS Login.<br>The trainee explains the provider, resource, variable, output and state concepts as used in the configuration.<br>The destroy plan deletes only the two trainee-created VMs and the trainee's firewall rule.<br>Both VMs, their boot disks and the firewall rule are verified gone, with no static external IP, standalone disk or other resource left behind, and the state was preserved until verification finished and then deleted by the trainee.<br>The trainee explains why destroying the VMs differs from stopping them, and which components, such as boot disks and external IP addresses, can keep incurring charges.<br>The trainee applies the identify, scope, inspect, test and verify approach to a failed Terraform output the trainee sourced and names the layer to investigate first.<br>The state is stored remotely in the trainee's own state bucket with no local state file, and the trainee explains what a remote backend changes compared with local state, including locking and who can access it. Where the state bucket or the trainee's access to it is not in place, the trainee works on local state and gives the explanation from trainer-provided output instead.<br>The trainee reports the drift the plan showed after the console change, explains why it appeared, and shows the VM matching the configuration again after the apply.<br>The trainee shows one change planned as an update in place and one planned as a replacement, and explains from the provider documentation why the two plans differ. |

## Deliverable

- [ ] The Terraform configuration the trainee wrote (no state files or credentials)
- [ ] The plan output showing the resources to be created
- [ ] The description output of both VMs
- [ ] Evidence that the state is stored remotely in the trainee's own state bucket with no local state file, or, where the bucket was not in place, the trainee's explanation from trainer-provided output
- [ ] Redacted evidence of the IAP and OS Login connection to each VM, or the trainee's explanation of the intended flow where the prerequisites were missing
- [ ] The plan output showing the drift, the two plan outputs (an update in place and a replacement), and the trainee's explanation of why they differ
- [ ] The destroy plan and the cleanup verification output
- [ ] The worked troubleshooting of the failed Terraform output, with its source
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
