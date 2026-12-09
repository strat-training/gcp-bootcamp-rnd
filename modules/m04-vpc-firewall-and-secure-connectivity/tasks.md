# M04 Tasks: VPC, Firewall Rules and Secure Connectivity

**Objective:** Describe how a VPC, a subnet, a route and a VM network interface relate, distinguish the network attachment of a VM in each supplied subnet, read basic firewall rules, trace a connection through the addressing, route, firewall, IAP and OS Login layers, distinguish network reachability from SSH authentication, explain how IAP and OS Login work together to provide secure VM access, and troubleshoot a failed connection with the structured approach.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" questions stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-<lab>.<step>` | One build task per step of Lab 4.1 and Lab 4.2, in step order | The lab and step in the task |
| `V-<lab>.<clause>` | One verify task per clause of each lab's Acceptance row. `V-<lab>.<n>` checks `DoD-<lab>.<n>` | The lab and Acceptance clause in the task |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. VPC structure | R-01 | B-4.1.1, B-4.1.2, B-4.1.3, B-4.1.5 | V-4.1.1, V-4.1.2, V-4.1.5 |
| 2. IP addressing | R-02 | B-4.1.1, B-4.1.3, B-4.1.4, B-4.1.8, B-4.2.6 | V-4.1.1, V-4.1.4, V-4.1.8, V-4.2.6 |
| 3. Routes and VM communication | R-03 | B-4.1.3, B-4.1.5, B-4.1.6, B-4.2.6 | V-4.1.5, V-4.1.6, V-4.2.6 |
| 4. Connecting networks (conceptual) | R-04 | none | none (no Acceptance clause covers it) |
| 5. The supplied network | R-05 | B-4.1.1, B-4.1.2, B-4.1.3, B-4.1.4, B-4.1.5, B-4.1.6 | V-4.1.1, V-4.1.2, V-4.1.4, V-4.1.6 |
| 6. Firewall rule anatomy | R-06 | B-4.2.1, B-4.2.2, B-4.2.5, B-4.2.6, B-4.2.9 | V-4.2.1, V-4.2.2, V-4.2.5, V-4.2.6, V-4.2.9 |
| 7. Exposure and policy layers | R-07 | B-4.2.3, B-4.2.8 | V-4.2.3, V-4.2.8 |
| 8. IAP TCP forwarding | R-08 | B-4.2.4, B-4.2.7, B-4.2.8, B-4.2.9 | V-4.2.4, V-4.2.7, V-4.2.8, V-4.2.9 |
| 9. OS Login | R-09 | B-4.2.4, B-4.2.7, B-4.2.9 | V-4.2.4, V-4.2.7, V-4.2.9 |
| 10. Tracing and troubleshooting connectivity | R-10 | B-4.1.5, B-4.1.6, B-4.1.8, B-4.2.3, B-4.2.6, B-4.2.9 | V-4.1.6, V-4.1.8, V-4.2.3, V-4.2.6, V-4.2.9 |
| Lab work tied to no Scope subject (naming, labels, cleanup) | none | B-4.1.2, B-4.1.7 | V-4.1.3, V-4.1.7 |

## Research

- [ ] **R-01 VPC structure** (Scope 1). Research how a global VPC holds regional subnets, and what differs between an auto mode and a custom mode network. Include VPC networks and network isolation. Look in the VPC networks and subnets documentation.
- [ ] **R-02 IP addressing** (Scope 2). Research how a CIDR range is read to tell which addresses belong to a subnet, and when a VM has an internal address, an external address, or both. Include subnet secondary IP ranges (conceptual).
- [ ] **R-03 Routes and VM communication** (Scope 3). Research what has to exist in the network for one VM to reach another in the same VPC, and what a default route adds. Look in the routes documentation.
- [ ] **R-04 Connecting networks (conceptual)** (Scope 4). Research what problem each of VPC network peering and Shared VPC solves, and how they differ. Conceptual only.
- [ ] **R-05 The supplied network** (Scope 5). Research what decides whether a VM in a subnet is reachable, given that the subnet's name does not. Cover the supplied `bootcamp-vpc`, `bootcamp-public` and `bootcamp-private`.
- [ ] **R-06 Firewall rule anatomy** (Scope 6). Research how a rule's direction, priority, action, source, target, protocol and port are used to decide whether a connection is allowed, and what applies when no rule matches. Cover ingress versus egress, source and destination ranges, network tags and service account targeting (introductory), and implied firewall rules. Look in the VPC firewall rules documentation. Take firewall rule examples from the sources the brief's Inputs constraint names, and write traffic-flow cases of your own.
- [ ] **R-07 Exposure and policy layers** (Scope 7). Research how a firewall failure differs from an IAM permission failure, and what makes open SSH access from `0.0.0.0/0` a risk. Cover how external IP addresses expose a VM to the internet.
- [ ] **R-08 IAP TCP forwarding** (Scope 8). Research what IAP TCP forwarding changes about the network path to a VM, and what must exist in the firewall and in IAM before it works. Cover the authenticated tunnel to a VM's internal IP address, the firewall requirements for IAP, and the IAM roles it needs. Look in the IAP TCP forwarding documentation.
- [ ] **R-09 OS Login** (Scope 9). Research which part of SSH access OS Login controls, and whether enabling it affects whether the VM can be reached over the network. Cover centralized Linux account management, the IAM roles OS Login needs, and how IAP and OS Login differ. Look in the OS Login documentation.
- [ ] **R-10 Tracing and troubleshooting connectivity** (Scope 10). Research which checks separate an addressing, a routing, a firewall, an IAM, an IAP and an OS Login problem when a connection fails, whether between two VMs or over SSH from the trainee workstation, and in what order they are made, and why. Apply identify, scope, inspect, test and verify, and include internal versus external IP connectivity. Look in the VPC routes, firewall rules and IAP TCP forwarding documentation. Source a failed SSH connection example the way the brief's Inputs constraint describes.

## Build

### Lab 4.1: Compare VM network attachment in the existing subnets

- [ ] **B-4.1.1** (Lab 4.1, step 1). Explore the supplied `bootcamp-vpc` in the console and record the CIDR ranges and region of `bootcamp-public` and `bootcamp-private`, where permissions allow.
- [ ] **B-4.1.2** (Lab 4.1, step 2). Create one temporary VM in `bootcamp-public` and one in `bootcamp-private`, using a general-purpose machine type and boot disk size chosen by cost and usage, named and labelled as the stack constraints require.
- [ ] **B-4.1.3** (Lab 4.1, step 3). For each VM, inspect in the console the network interface, subnet, internal IP, zone and external IP setting.
- [ ] **B-4.1.4** (Lab 4.1, step 4). Compare the two VMs' network attachments and explain which subnet each internal IP belongs to.
- [ ] **B-4.1.5** (Lab 4.1, step 5). Explore the available routes and firewall configuration in the console.
- [ ] **B-4.1.6** (Lab 4.1, step 6, optional, only if the existing firewall configuration permits it). Attempt a connectivity test between the VMs. If it fails, identify which dependency may be responsible, applying identify, scope, inspect, test and verify to the result.
- [ ] **B-4.1.7** (Lab 4.1, step 7). Delete both VMs and their boot disks before ending the lab, then verify that neither instance remains and that no standalone disk or static external IP address was left behind.
- [ ] **B-4.1.8** (Lab 4.1, step 8). Work through a connectivity scenario contrasting internal and external IP connectivity, taken from the two VMs or from a documented example, applying identify, scope, inspect, test and verify, and name the layer to investigate first.

### Lab 4.2: Trace connectivity to the two VMs and reason about the network policy

- [ ] **B-4.2.1** (Lab 4.2, step 1). Read each firewall rule example the trainee sourced, as the brief's Inputs constraint describes, and identify its direction, source, target, protocol, port and action.
- [ ] **B-4.2.2** (Lab 4.2, step 2). Write traffic-flow cases and decide, for each connection, whether it should be allowed or denied, and why.
- [ ] **B-4.2.3** (Lab 4.2, step 3). Compare an IAM permission failure with a network firewall failure.
- [ ] **B-4.2.4** (Lab 4.2, step 4). Distinguish network reachability from SSH authentication.
- [ ] **B-4.2.5** (Lab 4.2, step 5). Inspect, read-only, the existing firewall rules that would apply to the training VMs, as the brief's Read-only inspection constraint describes, without assuming an IAP rule exists.
- [ ] **B-4.2.6** (Lab 4.2, step 6). Trace a connection between the two Lab 4.1 VMs layer by layer, using their recorded network attachments, the routes and the inspected firewall rules, and state the verdict and the layer that decides it.
- [ ] **B-4.2.7** (Lab 4.2, step 7). Trace the secure SSH path from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication for the Lab 4.1 VMs, mark at each hop what must be in place and whether the inspected configuration provides it, and explain how IAP and OS Login work together.
- [ ] **B-4.2.8** (Lab 4.2, step 8). Explain why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place.
- [ ] **B-4.2.9** (Lab 4.2, step 9). Apply identify, scope, inspect, test and verify to a failed SSH connection example the trainee sourced, and name which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first.

## Verify

### Lab 4.1: Compare VM network attachment in the existing subnets

- [ ] **V-4.1.1** checks **DoD-4.1.1**. Confirm the CIDR range and region of `bootcamp-public` and `bootcamp-private` were recorded, where permissions allowed. Validates: R-01, R-02, R-05, B-4.1.1.
- [ ] **V-4.1.2** checks **DoD-4.1.2**. Confirm one temporary VM was created in each supplied subnet using a general-purpose machine type and boot disk size the trainee chose by cost and usage. Validates: R-01, R-05, B-4.1.2.
- [ ] **V-4.1.3** checks **DoD-4.1.3**. Confirm each VM's name and labels meet the naming and label constraints in the brief. Validates: B-4.1.2.
- [ ] **V-4.1.4** checks **DoD-4.1.4**. Confirm the trainee states each VM's subnet, internal IP, zone and external IP setting, and explains which subnet each internal IP belongs to. Validates: R-02, R-05, B-4.1.3, B-4.1.4.
- [ ] **V-4.1.5** checks **DoD-4.1.5**. Confirm the trainee describes how a VPC, a subnet, a route and a VM network interface relate. Validates: R-01, R-03, B-4.1.3, B-4.1.5.
- [ ] **V-4.1.6** checks **DoD-4.1.6**. Confirm the trainee identifies the dependencies that affect connectivity between the two VMs. A failed connectivity test is acceptable evidence when its likely dependency is explained, and connectivity success is not required. Steps 5 and 6 are optional, so the evidence may come from either of them, or from the trainee's research if neither was possible. Validates: R-03, R-05, R-10, B-4.1.5, B-4.1.6.
- [ ] **V-4.1.7** checks **DoD-4.1.7**. Confirm both VMs and their boot disks are deleted, and that the trainee verified neither instance remains and no standalone disk or static external IP address was left behind. Validates: B-4.1.7.
- [ ] **V-4.1.8** checks **DoD-4.1.8**. Confirm the identify, scope, inspect, test and verify approach was applied to a connectivity scenario the trainee sourced, and that the trainee explains how internal and external IP connectivity differ. Validates: R-02, R-10, B-4.1.8.

### Lab 4.2: Trace connectivity to the two VMs and reason about the network policy

- [ ] **V-4.2.1** checks **DoD-4.2.1**. Confirm each firewall rule example the trainee sourced was read and its direction, source, target, protocol, port and action identified. Validates: R-06, B-4.2.1.
- [ ] **V-4.2.2** checks **DoD-4.2.2**. Confirm that for each traffic-flow case the trainee wrote, the trainee decided whether it should be allowed or denied, and gave the reason. Validates: R-06, B-4.2.2.
- [ ] **V-4.2.3** checks **DoD-4.2.3**. Confirm an IAM permission failure was compared with a network firewall failure. Validates: R-07, R-10, B-4.2.3.
- [ ] **V-4.2.4** checks **DoD-4.2.4**. Confirm network reachability was distinguished from SSH authentication. Validates: R-08, R-09, B-4.2.4.
- [ ] **V-4.2.5** checks **DoD-4.2.5**. Confirm the existing firewall rules that would apply to the training VMs were inspected, without assuming an IAP rule exists. Validates: R-06, B-4.2.5.
- [ ] **V-4.2.6** checks **DoD-4.2.6**. Confirm the trainee traced a connection between the two Lab 4.1 VMs through its addresses, the route and the firewall rule that decides it, and states whether it should be allowed and which layer decides. Validates: R-02, R-03, R-06, R-10, B-4.2.6.
- [ ] **V-4.2.7** checks **DoD-4.2.7**. Confirm the secure SSH path was traced from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication, and that how IAP and OS Login work together was explained. Validates: R-08, R-09, B-4.2.7.
- [ ] **V-4.2.8** checks **DoD-4.2.8**. Confirm the trainee explains why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place. Validates: R-07, R-08, B-4.2.8.
- [ ] **V-4.2.9** checks **DoD-4.2.9**. Confirm the identify, scope, inspect, test and verify approach was applied to a failed SSH connection example the trainee sourced, naming which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first. Validates: R-06, R-08, R-09, R-10, B-4.2.9.
