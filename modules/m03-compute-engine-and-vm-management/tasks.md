# M03 Tasks: Compute Engine and VM Management

**Objective:** Create a temporary VM in the existing public subnet, identify its compute and network configuration, explain its lifecycle, troubleshoot common VM provisioning and connection errors, explain which VM-related components can keep incurring charges, and delete the VM with its boot disk after the lab.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" questions stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-3.1.<step>` | One build task per step of Lab 3.1, in step order | Lab 3.1, step `<step>` |
| `V-3.1.<clause>` | One verify task per clause of Lab 3.1's Acceptance row. `V-3.1.<n>` checks `DoD-3.1.<n>` | Lab 3.1, Acceptance clause `<clause>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Compute Engine and VM basics | R-01 | B-3.1.3 | V-3.1.1 |
| 2. Disks, IP addresses and network interfaces | R-02 | B-3.1.4, B-3.1.5 | V-3.1.1, V-3.1.3 |
| 3. Metadata, startup scripts and service accounts | R-03 | none | none (no Acceptance clause covers it) |
| 4. VM lifecycle and cleanup | R-04 | B-3.1.7 | V-3.1.2, V-3.1.3 |
| 5. Connecting to a VM | R-05 | B-3.1.6, B-3.1.8 | V-3.1.4, V-3.1.6 |
| 6. Provisioning errors and naming | R-06 | B-3.1.1, B-3.1.2, B-3.1.3, B-3.1.8 | V-3.1.1, V-3.1.4 |
| 7. VM cost | R-07 | B-3.1.9 | V-3.1.2, V-3.1.5 |
| 8. Instance templates, managed instance groups and autoscaling | R-08 | none | none (no Acceptance clause covers it) |

## Research

- [ ] **R-01 Compute Engine and VM basics** (Scope 1). Research what a machine family and a machine type decide about a VM, and how the choice of image affects what gets created. Include common VM use cases and operating system selection.
- [ ] **R-02 Disks, IP addresses and network interfaces** (Scope 2). Research which parts of a VM are removed with it and which can outlive it, and how a network interface gets an internal address, an external address, or both. Include boot disks and persistent disks, and VM regions and zones.
- [ ] **R-03 Metadata, startup scripts and service accounts** (Scope 3). Research what metadata and startup scripts are used for on a VM, and which identity a VM acts as. Treat service accounts attached to a VM as conceptual only.
- [ ] **R-04 VM lifecycle and cleanup** (Scope 4). Research how the lifecycle states (create, start, stop, restart, delete) differ in what is kept and what is billed, which VM-related components can keep incurring charges after a stop, and what is checked before and after a delete. Include the basic command-line tooling for instance management. Look in the Compute Engine instance lifecycle and delete-instance documentation and the Compute Engine section of the Google Cloud CLI reference.
- [ ] **R-05 Connecting to a VM** (Scope 5). Research which connection methods are available to a VM that has no external IP, which of them is the most secure and why, and what is checked first when a connection fails. Include VM startup and connection problems. Look in the Compute Engine documentation on connecting to Linux VMs.
- [ ] **R-06 Provisioning errors and naming** (Scope 6). Research how an unavailable zone, a quota limit and a wrong region or zone each show up when a VM is created, and how labels and naming conventions help identify who owns a resource.
- [ ] **R-07 VM cost** (Scope 7). Research which VM settings move the cost the most and which of them can be decided before the VM is created. Include how to build a cost example. Look in the Compute Engine pricing documentation.
- [ ] **R-08 Instance templates, managed instance groups and autoscaling** (Scope 8). Research what an instance template defines, what a Managed Instance Group adds to a set of identical VMs, and what an autoscaler decides and what bounds its decisions. Treat all three as conceptual only. Look in the Compute Engine documentation on instance templates, managed instance groups and autoscaling.

## Build

### Lab 3.1: Create and decommission a VM in the existing public subnet

- [ ] **B-3.1.1** (Lab 3.1, step 1). Confirm the active project is the one the brief names.
- [ ] **B-3.1.2** (Lab 3.1, step 2). Select a zone in the supplied region (any zone is acceptable, and the brief names the default).
- [ ] **B-3.1.3** (Lab 3.1, step 3). List the machine types the chosen zone offers, compare their vCPUs, memory and hourly price, and choose the smallest general-purpose one. Choose a boot disk size based on cost and usage, and create one temporary VM with them once the instructor confirms the machine type is the smallest, with the name and labels the brief's Naming and Labels constraints require.
- [ ] **B-3.1.4** (Lab 3.1, step 4). Attach the VM to the existing VPC and public subnet named in the lab step.
- [ ] **B-3.1.5** (Lab 3.1, step 5). Explore the VM in the console, then review the same details from the command line: zone, machine type, status, boot disk, network interface, subnet and internal IP address.
- [ ] **B-3.1.6** (Lab 3.1, step 6). Research the most secure way to connect to the VM and state the method with the reasons. Where it is already in place, connect with it, changing no firewall or IAM setting.
- [ ] **B-3.1.7** (Lab 3.1, step 7). Review the VM and its boot disk, delete the VM before ending the lab, and verify the boot disk is also removed.
- [ ] **B-3.1.8** (Lab 3.1, step 8). Find a documented example of each of a VM provisioning error, an unavailable zone and a VM connection problem, and work through each, applying identify, scope, inspect, test and verify to each and naming the layer to investigate first.
- [ ] **B-3.1.9** (Lab 3.1, step 9). Build a cost example for the VM from public pricing information and explain which VM settings may affect cost.

## Verify

### Lab 3.1: Create and decommission a VM in the existing public subnet

- [ ] **V-3.1.1** checks **DoD-3.1.1**. Confirm that the VM was created in a zone in `asia-southeast1`, attached to `bootcamp-vpc` and `bootcamp-public`, with the smallest general-purpose machine type the zone offers, shown by the trainee's comparison of the zone's machine types, and a boot disk size the trainee chose and justified by cost and usage. Its name and labels meet the naming and label constraints, and the trainee identifies its compute and network configuration from its described state: zone, machine type, status, boot disk, network interface, subnet and internal IP address. Validates: R-01, R-02, R-06; B-3.1.1, B-3.1.2, B-3.1.3, B-3.1.4, B-3.1.5.
- [ ] **V-3.1.2** checks **DoD-3.1.2**. Confirm that the trainee explains the VM lifecycle (create, start, stop, restart and delete), why stopping a VM differs from deleting it, and which VM-related components, such as boot disks or reserved resources, may still incur charges. Validates: R-04, R-07; B-3.1.3, B-3.1.7.
- [ ] **V-3.1.3** checks **DoD-3.1.3**. Confirm that the VM is deleted, its boot disk is verified removed, and no standalone disk or static external IP address remains. Validates: R-02, R-04; B-3.1.7.
- [ ] **V-3.1.4** checks **DoD-3.1.4**. Confirm that for each VM example the trainee sourced, the trainee applies the identify, scope, inspect, test and verify approach and names the layer to investigate first. Validates: R-05, R-06; B-3.1.8.
- [ ] **V-3.1.5** checks **DoD-3.1.5**. Confirm that the trainee explains from a cost example they built which VM settings may affect cost. Validates: R-07; B-3.1.9.
- [ ] **V-3.1.6** checks **DoD-3.1.6**. Confirm that the trainee names the most secure way to connect to the VM and explains why, and, where that method is already in place, connects with it without changing any firewall or IAM setting. Validates: R-05; B-3.1.6.
