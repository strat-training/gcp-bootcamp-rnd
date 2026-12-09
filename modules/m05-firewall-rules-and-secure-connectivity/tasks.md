# M05 Tasks: Cloud Network Security and VM Connectivity

**Objective:** Read basic firewall rules, distinguish network reachability from SSH authentication, explain how IAP and OS Login work together to provide secure VM access, and troubleshoot a failed SSH connection with the structured approach.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" question stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-5.1.<step>` | One build task per step of Lab 5.1, in step order | Lab 5.1, step `<step>` |
| `V-5.1.<clause>` | One verify task per clause of Lab 5.1's Acceptance row. `V-5.1.<n>` checks `DoD-5.1.<n>` | Lab 5.1, Acceptance clause `<clause>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Firewall rule anatomy | R-01 | B-5.1.1, B-5.1.2, B-5.1.7, B-5.1.8 | V-5.1.1, V-5.1.2, V-5.1.7, V-5.1.8 |
| 2. Exposure and policy layers | R-02 | B-5.1.3, B-5.1.6 | V-5.1.3, V-5.1.6 |
| 3. IAP TCP forwarding | R-03 | B-5.1.4, B-5.1.5, B-5.1.6, B-5.1.8 | V-5.1.4, V-5.1.5, V-5.1.6, V-5.1.8 |
| 4. OS Login | R-04 | B-5.1.4, B-5.1.5, B-5.1.8 | V-5.1.4, V-5.1.5, V-5.1.8 |
| 5. Connectivity troubleshooting | R-05 | B-5.1.3, B-5.1.8 | V-5.1.3, V-5.1.8 |

## Research

- [ ] **R-01 Firewall rule anatomy** (Scope 1). Research how a rule's direction, priority, action, source, target, protocol and port are used to decide whether a connection is allowed, and what applies when no rule matches. Cover ingress versus egress, source and destination ranges, network tags and service account targeting (introductory), and implied firewall rules. Look in the VPC firewall rules documentation. Take firewall rule examples from the sources the brief's Inputs constraint names, and write traffic-flow cases of your own.
- [ ] **R-02 Exposure and policy layers** (Scope 2). Research how a firewall failure differs from an IAM permission failure, and what makes open SSH access from `0.0.0.0/0` a risk. Cover how external IP addresses expose a VM to the internet.
- [ ] **R-03 IAP TCP forwarding** (Scope 3). Research what IAP TCP forwarding changes about the network path to a VM, and what must exist in the firewall and in IAM before it works. Cover the authenticated tunnel to a VM's internal IP address, the firewall requirements for IAP, and the IAM roles it needs. Look in the IAP TCP forwarding documentation.
- [ ] **R-04 OS Login** (Scope 4). Research which part of SSH access OS Login controls, and whether enabling it affects whether the VM can be reached over the network. Cover centralized Linux account management, the IAM roles OS Login needs, and how IAP and OS Login differ. Look in the OS Login documentation.
- [ ] **R-05 Connectivity troubleshooting** (Scope 5). Research, for a failed SSH connection, in what order the checks on the firewall, IAM, the IAP prerequisites, the network path and operating-system authentication would be made, and why. Cover applying identify, scope, inspect, test and verify to a failed connection. Source a failed SSH connection example the way the brief's Inputs constraint describes.

## Build

### Lab 5.1: Read and reason about the network policy for the training VMs

- [ ] **B-5.1.1** (Lab 5.1, step 1). Read each firewall rule example the trainee sourced, as the brief's Inputs constraint describes, and identify its direction, source, target, protocol, port and action.
- [ ] **B-5.1.2** (Lab 5.1, step 2). Write traffic-flow cases and decide, for each connection, whether it should be allowed or denied, and why.
- [ ] **B-5.1.3** (Lab 5.1, step 3). Compare an IAM permission failure with a network firewall failure.
- [ ] **B-5.1.4** (Lab 5.1, step 4). Distinguish network reachability from SSH authentication.
- [ ] **B-5.1.5** (Lab 5.1, step 5). Trace the secure SSH path from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication, and explain how IAP and OS Login work together.
- [ ] **B-5.1.6** (Lab 5.1, step 6). Explain why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place.
- [ ] **B-5.1.7** (Lab 5.1, step 7). Inspect, read-only, the existing firewall rules that would apply to the training VMs, as the brief's Read-only inspection constraint describes, without assuming an IAP rule exists.
- [ ] **B-5.1.8** (Lab 5.1, step 8). Apply identify, scope, inspect, test and verify to a failed SSH connection example the trainee sourced, and name which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first.

## Verify

### Lab 5.1: Read and reason about the network policy for the training VMs

- [ ] **V-5.1.1** checks **DoD-5.1.1**. Confirm each firewall rule example the trainee sourced was read and its direction, source, target, protocol, port and action identified. Validates: R-01, B-5.1.1.
- [ ] **V-5.1.2** checks **DoD-5.1.2**. Confirm that for each traffic-flow case the trainee wrote, the trainee decided whether it should be allowed or denied, and gave the reason. Validates: R-01, B-5.1.2.
- [ ] **V-5.1.3** checks **DoD-5.1.3**. Confirm an IAM permission failure was compared with a network firewall failure. Validates: R-02, R-05, B-5.1.3.
- [ ] **V-5.1.4** checks **DoD-5.1.4**. Confirm network reachability was distinguished from SSH authentication. Validates: R-03, R-04, B-5.1.4.
- [ ] **V-5.1.5** checks **DoD-5.1.5**. Confirm the secure SSH path was traced from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication, and that how IAP and OS Login work together was explained. Validates: R-03, R-04, B-5.1.5.
- [ ] **V-5.1.6** checks **DoD-5.1.6**. Confirm the trainee explains why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place. Validates: R-02, R-03, B-5.1.6.
- [ ] **V-5.1.7** checks **DoD-5.1.7**. Confirm the existing firewall rules that would apply to the training VMs were inspected, without assuming an IAP rule exists. Validates: R-01, B-5.1.7.
- [ ] **V-5.1.8** checks **DoD-5.1.8**. Confirm the identify, scope, inspect, test and verify approach was applied to a failed SSH connection example the trainee sourced, naming which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first. Validates: R-01, R-03, R-04, R-05, B-5.1.8.
