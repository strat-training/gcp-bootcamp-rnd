# M03 Tasks: Virtual Private Cloud (VPC) Fundamentals

**Objective:** Describe the relationship between a VPC, a subnet, a route and a VM network interface; distinguish the network attachment of a VM in each supplied subnet; understand the dependencies that affect connectivity; and troubleshoot a failed connection between VMs with the structured approach.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" questions stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-3.1.<step>` | One build task per step of Lab 3.1, in step order | Lab 3.1, step `<step>` |
| `V-3.1.<clause>` | One verify task per clause of Lab 3.1's Acceptance row. `V-3.1.<n>` checks `DoD-3.1.<n>`, the n-th clause | Lab 3.1, Acceptance clause `<clause>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. VPC structure | R-01 | B-3.1.1, B-3.1.2 | V-3.1.1, V-3.1.2, V-3.1.5 |
| 2. IP addressing | R-02 | B-3.1.1, B-3.1.3, B-3.1.4 | V-3.1.1, V-3.1.4, V-3.1.8 |
| 3. Routes and VM communication | R-03 | B-3.1.5 | V-3.1.5, V-3.1.6 |
| 4. Connecting networks (conceptual) | R-04 | none | none (no Acceptance clause covers it) |
| 5. The supplied network | R-05 | B-3.1.1, B-3.1.2 | V-3.1.1, V-3.1.2, V-3.1.4, V-3.1.6 |
| 6. Troubleshooting connectivity | R-06 | B-3.1.6, B-3.1.8 | V-3.1.6, V-3.1.8 |
| Lab work tied to no Scope subject (naming, labels, cleanup) | none | B-3.1.2, B-3.1.7 | V-3.1.3, V-3.1.7 |

## Research

- [ ] **R-01 VPC structure** (Scope 1). Research how a global VPC holds regional subnets, and what differs between an auto mode and a custom mode network. Include VPC networks and network isolation. Look in the VPC networks and subnets documentation.
- [ ] **R-02 IP addressing** (Scope 2). Research how a CIDR range is read to tell which addresses belong to a subnet, and when a VM has an internal address, an external address, or both. Include subnet secondary IP ranges (conceptual).
- [ ] **R-03 Routes and VM communication** (Scope 3). Research what has to exist in the network for one VM to reach another in the same VPC, and what a default route adds. Look in the routes documentation.
- [ ] **R-04 Connecting networks (conceptual)** (Scope 4). Research what problem each of VPC network peering and Shared VPC solves, and how they differ. Conceptual only.
- [ ] **R-05 The supplied network** (Scope 5). Research what decides whether a VM in a subnet is reachable, given that the subnet's name does not. Cover the supplied `bootcamp-vpc`, `bootcamp-public` and `bootcamp-private`.
- [ ] **R-06 Troubleshooting connectivity** (Scope 6). Research which checks separate a routing problem, a firewall problem and an addressing problem when a connection between two VMs fails, and in what order they are made. Apply identify, scope, inspect, test and verify, and include internal versus external IP connectivity. Look in the VPC routes and firewall rules documentation.

## Build

### Lab 3.1: Compare VM network attachment in the existing subnets

- [ ] **B-3.1.1** (Lab 3.1, step 1). Explore the supplied `bootcamp-vpc` in the console and record the CIDR ranges and region of `bootcamp-public` and `bootcamp-private`, where permissions allow.
- [ ] **B-3.1.2** (Lab 3.1, step 2). Create one temporary VM in `bootcamp-public` and one in `bootcamp-private`, using a general-purpose machine type and boot disk size chosen by cost and usage, named and labelled as the stack constraints require.
- [ ] **B-3.1.3** (Lab 3.1, step 3). For each VM, inspect in the console the network interface, subnet, internal IP, zone and external IP setting.
- [ ] **B-3.1.4** (Lab 3.1, step 4). Compare the two VMs' network attachments and explain which subnet each internal IP belongs to.
- [ ] **B-3.1.5** (Lab 3.1, step 5, optional, only with read access). Explore the available routes and firewall configuration in the console.
- [ ] **B-3.1.6** (Lab 3.1, step 6, optional, only if the existing firewall configuration permits it). Attempt a connectivity test between the VMs. If it fails, identify which dependency may be responsible, applying identify, scope, inspect, test and verify to the result.
- [ ] **B-3.1.7** (Lab 3.1, step 7). Delete both VMs and their boot disks before ending the lab, then verify that neither instance remains and that no standalone disk or static external IP address was left behind.
- [ ] **B-3.1.8** (Lab 3.1, step 8). Work through a connectivity scenario contrasting internal and external IP connectivity, taken from the two VMs or from a documented example, applying identify, scope, inspect, test and verify, and name the layer to investigate first.

## Verify

### Lab 3.1: Compare VM network attachment in the existing subnets

- [ ] **V-3.1.1** checks **DoD-3.1.1**. Confirm the CIDR range and region of `bootcamp-public` and `bootcamp-private` were recorded, where permissions allowed. Validates: R-01, R-02, R-05; B-3.1.1.
- [ ] **V-3.1.2** checks **DoD-3.1.2**. Confirm one temporary VM was created in each supplied subnet using a general-purpose machine type and boot disk size the trainee chose by cost and usage. Validates: R-01, R-05; B-3.1.2.
- [ ] **V-3.1.3** checks **DoD-3.1.3**. Confirm each VM's name and labels meet the naming and label constraints in the brief. Validates: B-3.1.2.
- [ ] **V-3.1.4** checks **DoD-3.1.4**. Confirm the trainee states each VM's subnet, internal IP, zone and external IP setting, and explains which subnet each internal IP belongs to. Validates: R-02, R-05; B-3.1.3, B-3.1.4.
- [ ] **V-3.1.5** checks **DoD-3.1.5**. Confirm the trainee describes how a VPC, a subnet, a route and a VM network interface relate. Validates: R-01, R-03; B-3.1.3, B-3.1.5.
- [ ] **V-3.1.6** checks **DoD-3.1.6**. Confirm the trainee identifies the dependencies that affect connectivity between the two VMs. A failed connectivity test is acceptable evidence when its likely dependency is explained, and connectivity success is not required. Steps 5 and 6 are optional, so the evidence may come from either of them, or from the trainee's research if neither was possible. Validates: R-03, R-05, R-06; B-3.1.5, B-3.1.6.
- [ ] **V-3.1.7** checks **DoD-3.1.7**. Confirm both VMs and their boot disks are deleted, and that the trainee verified neither instance remains and no standalone disk or static external IP address was left behind. Validates: B-3.1.7.
- [ ] **V-3.1.8** checks **DoD-3.1.8**. Confirm the identify, scope, inspect, test and verify approach was applied to a connectivity scenario the trainee sourced, and that the trainee explains how internal and external IP connectivity differ. Validates: R-02, R-06; B-3.1.8.
