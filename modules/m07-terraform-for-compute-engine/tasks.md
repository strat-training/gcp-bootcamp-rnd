# M07 Tasks: Infrastructure as Code and Terraform Fundamentals

**Objective:** The trainee can write and modify a basic Terraform configuration, explain the provider, resource, variable, output and state concepts, keep the state in a remote backend, provision two Compute Engine VMs in the existing public and private subnets, explain the difference between an ephemeral external IP and no external IP, connect securely to both VMs using IAP TCP forwarding and OS Login, destroy both VMs with Terraform, and troubleshoot a failed Terraform run with the structured approach.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The trainee writes the Terraform configuration. The Deliverable list, the Inputs constraint, the administrator prerequisites and the "Still open" questions stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-7.1.<step>` | One build task per step of Lab 7.1, in step order | Lab 7.1, step `<step>` |
| `V-7.1.<clause>` | One verify task per clause of the Lab 7.1 Acceptance row. `V-7.1.<n>` checks `DoD-7.1.<n>` | Lab 7.1 Acceptance row, clause `<clause>` (the `<br>`-separated sentences, in order) |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Infrastructure as Code | R-01 | none | none (no Acceptance clause covers it) |
| 2. Configuration language | R-02 | B-7.1.1, B-7.1.3, B-7.1.4 | V-7.1.1, V-7.1.2, V-7.1.6 |
| 3. Terraform state | R-03 | B-7.1.15, B-7.1.18 | V-7.1.6, V-7.1.8, V-7.1.12 |
| 4. Remote state | R-04 | B-7.1.7, B-7.1.11 | V-7.1.11 |
| 5. The Terraform workflow | R-05 | B-7.1.8, B-7.1.9, B-7.1.10, B-7.1.15, B-7.1.16, B-7.1.17 | V-7.1.1, V-7.1.7, V-7.1.12, V-7.1.13 |
| 6. Authentication | R-06 | B-7.1.1, B-7.1.2 | V-7.1.10 |
| 7. VM network interfaces | R-07 | B-7.1.4, B-7.1.5, B-7.1.12 | V-7.1.2, V-7.1.3, V-7.1.5 |
| 8. Secure access | R-08 | B-7.1.6, B-7.1.13, B-7.1.14 | V-7.1.2, V-7.1.4, V-7.1.5 |
| 9. Destroy, lifecycle and cost | R-09 | B-7.1.17, B-7.1.18 | V-7.1.7, V-7.1.8, V-7.1.9 |
| 10. Troubleshooting a Terraform run | R-10 | B-7.1.19 | V-7.1.10 |

## Research

- [ ] **R-01 Infrastructure as Code** (Scope 1). Research what problem IaC solves compared with working in the console, and how Terraform turns configuration into resources. Look in the Terraform overview for Google Cloud.
- [ ] **R-02 Configuration language** (Scope 2). Research how provider, resource, variable and output blocks fit together, and how a configuration refers to infrastructure it does not manage. Look in the Terraform language documentation and the Google provider documentation.
- [ ] **R-03 Terraform state** (Scope 3). Research what state records, what goes wrong if it is lost before a destroy, how it is protected, and what happens when a resource is changed outside Terraform.
- [ ] **R-04 Remote state** (Scope 4). Research what a remote backend changes compared with local state (where the state lives, who can read or change it, and what happens when two runs overlap), and what must exist before the workflow can use one. Look in the Terraform documentation on state and backends.
- [ ] **R-05 The Terraform workflow** (Scope 5). Research what each workflow step does (init, fmt, validate, plan, apply, destroy), what the plan must show before an apply is safe, and how a plan shows an update in place versus a replacement. Look in the Terraform CLI workflow documentation.
- [ ] **R-06 Authentication** (Scope 6). Research how Terraform obtains credentials from Application Default Credentials, and why service account keys are avoided. Look in the Terraform authentication for Google Cloud documentation.
- [ ] **R-07 VM network interfaces** (Scope 7). Research how a VM's network interface ends up with an external IP or without one, and the difference between an ephemeral and a static address. Look in the Google provider documentation for VM instances and the Compute Engine IP address documentation.
- [ ] **R-08 Secure access** (Scope 8). Research how OS Login is enabled on a VM instance, and what must be in place before an IAP tunnel to a VM's internal IP works. Look in the OS Login and IAP TCP forwarding documentation.
- [ ] **R-09 Destroy, lifecycle and cost** (Scope 9). Research what keeps costing money if the VMs are stopped instead of destroyed, and what must be checked after a destroy.
- [ ] **R-10 Troubleshooting a Terraform run** (Scope 10). Research which layer each kind of failed validate, plan or apply points to (authentication, permission, API, zone and quota errors), and what is checked first.

## Build

### Lab 7.1: Provision and securely access one public VM and one private VM

- [ ] **B-7.1.1** (Lab 7.1, step 1). Create a new Terraform working directory and write the provider configuration for the assigned project and region.
- [ ] **B-7.1.2** (Lab 7.1, step 2). Confirm the active project is the assigned project and that the selected zone is in the assigned region.
- [ ] **B-7.1.3** (Lab 7.1, step 3). Define inputs for the trainee's surname and first name, the machine type and the zone the trainee chose, and set them.
- [ ] **B-7.1.4** (Lab 7.1, step 4). Define the two VM resources so that both attach to the supplied network and each to its own supplied subnet, and add outputs for each VM's internal and external IP addresses.
- [ ] **B-7.1.5** (Lab 7.1, step 5). Configure the public VM to receive an ephemeral external IP and the private VM to have no external IP.
- [ ] **B-7.1.6** (Lab 7.1, step 6). Configure both VMs to match the rest of the brief's Target configuration table, and define the one firewall rule that the brief's Firewall rule constraint describes.
- [ ] **B-7.1.7** (Lab 7.1, step 7). (Conditional on the administrator-prepared state bucket and the trainee's access to it) Configure the working directory to keep its state remotely, as the Remote state constraint and the lab step describe.
- [ ] **B-7.1.8** (Lab 7.1, step 8). Run `terraform init`, `terraform fmt` and `terraform validate`.
- [ ] **B-7.1.9** (Lab 7.1, step 9). Run `terraform plan` and check which resources it would create, change or destroy.
- [ ] **B-7.1.10** (Lab 7.1, step 10). Run `terraform apply` to provision the two VMs, once the Apply gate in the brief's stack constraints is met.
- [ ] **B-7.1.11** (Lab 7.1, step 11). (Conditional on the administrator-prepared state bucket and the trainee's access to it) Confirm the state is stored remotely in the trainee's own state bucket and that no local state file was created.
- [ ] **B-7.1.12** (Lab 7.1, step 12). Explore both VMs in the console, compare their subnet, internal IP, external IP, zone, machine type and boot disk, and check that what the console shows matches the configuration.
- [ ] **B-7.1.13** (Lab 7.1, step 13). (Conditional on the administrator prerequisites) Connect to each VM using IAP TCP forwarding and OS Login, not by direct SSH to the public VM's external IP. Look in the IAP TCP forwarding and OS Login documentation.
- [ ] **B-7.1.14** (Lab 7.1, step 14). Compare the two access paths: why the private VM can be reached without an external IP, and why the public VM should still use IAP and OS Login rather than exposing SSH directly.
- [ ] **B-7.1.15** (Lab 7.1, step 15). Change one label on one VM in the console, run a plan and record the drift it reports, then apply the plan, once the Apply gate in the brief's stack constraints is met, so the VM matches the configuration again.
- [ ] **B-7.1.16** (Lab 7.1, step 16). Make two changes to the configuration, one that the plan shows as an update in place and one that it shows as a replacement, run a plan for each without applying it, and explain from the provider documentation why the two plans differ. Then revert both changes.
- [ ] **B-7.1.17** (Lab 7.1, step 17). Run `terraform destroy` from the same directory and state, and review its plan.
- [ ] **B-7.1.18** (Lab 7.1, step 18). Verify that both VMs, their boot disks and the firewall rule are gone and that nothing else was left behind, keeping the state until destroy and verification have finished, and then deleting the state: on the remote backend, only the trainee's own state object.
- [ ] **B-7.1.19** (Lab 7.1, step 19). Work through a failed Terraform output (a failed validate, plan or apply), produced by introducing a fault into the trainee's own configuration or taken from a documented example, applying identify, scope, inspect, test and verify and naming the layer to investigate first.

## Verify

### Lab 7.1: Provision and securely access one public VM and one private VM

- [ ] **V-7.1.1** checks **DoD-7.1.1**. Confirm the plan shows exactly two Compute Engine VM resources and one firewall rule to be created, and no VPC, subnet, route, other firewall rule, IAM binding, service account, static address or standalone disk. Validates: R-02, R-05, B-7.1.4, B-7.1.6, B-7.1.8, B-7.1.9.
- [ ] **V-7.1.2** checks **DoD-7.1.2**. Confirm both VMs and the firewall rule were provisioned to match the target configuration. Validates: R-02, R-07, R-08, B-7.1.2, B-7.1.3, B-7.1.4, B-7.1.5, B-7.1.6, B-7.1.10.
- [ ] **V-7.1.3** checks **DoD-7.1.3**. Confirm the trainee compares the two VMs' subnet, internal IP, external IP, zone, machine type and boot disk. Validates: R-07, B-7.1.12.
- [ ] **V-7.1.4** checks **DoD-7.1.4**. Confirm each VM is reached through IAP TCP forwarding and OS Login with no direct SSH to the public VM's external IP. Where the administrator prerequisites are not in place, confirm the trainee explains the intended flow from trainer-provided output instead. Validates: R-08, B-7.1.6, B-7.1.13.
- [ ] **V-7.1.5** checks **DoD-7.1.5**. Confirm the trainee explains the difference between an ephemeral external IP and no external IP, why the private VM is reachable without one, and why the public VM still uses IAP and OS Login. Validates: R-07, R-08, B-7.1.5, B-7.1.14.
- [ ] **V-7.1.6** checks **DoD-7.1.6**. Confirm the trainee explains the provider, resource, variable, output and state concepts as used in their own configuration. Validates: R-02, R-03, B-7.1.1, B-7.1.3, B-7.1.4, B-7.1.11.
- [ ] **V-7.1.7** checks **DoD-7.1.7**. Confirm the destroy plan deletes only the two trainee-created VMs and the trainee's firewall rule. Validates: R-05, R-09, B-7.1.17.
- [ ] **V-7.1.8** checks **DoD-7.1.8**. Confirm both VMs, their boot disks and the firewall rule are verified gone, with no static external IP, standalone disk or other resource left behind, and that the state was preserved until verification finished and then deleted by the trainee. Validates: R-03, R-09, B-7.1.17, B-7.1.18.
- [ ] **V-7.1.9** checks **DoD-7.1.9**. Confirm the trainee explains why destroying the VMs differs from stopping them, and which components, such as boot disks and external IP addresses, can keep incurring charges. Validates: R-09, B-7.1.17, B-7.1.18.
- [ ] **V-7.1.10** checks **DoD-7.1.10**. Confirm the identify, scope, inspect, test and verify approach was applied to a failed Terraform output the trainee sourced, and that the layer to investigate first is named. Validates: R-06, R-10, B-7.1.19.
- [ ] **V-7.1.11** checks **DoD-7.1.11**. Confirm the state is stored remotely in the trainee's own state bucket with no local state file, and that the trainee explains what a remote backend changes compared with local state, including locking and who can access it. Where the state bucket or the trainee's access to it is not in place, confirm the trainee gives that explanation from trainer-provided output instead. Validates: R-04, B-7.1.7, B-7.1.11.
- [ ] **V-7.1.12** checks **DoD-7.1.12**. Confirm the trainee reports the drift the plan showed after the console change, explains why it appeared, and shows the VM matching the configuration again after the apply. Validates: R-03, R-05, B-7.1.15.
- [ ] **V-7.1.13** checks **DoD-7.1.13**. Confirm the trainee shows one change planned as an update in place and one planned as a replacement, and explains from the provider documentation why the two plans differ. Validates: R-05, B-7.1.16.
