# M05 Tasks: Cloud Network Security and VM Connectivity

**Objective:** Read basic firewall rules, distinguish network reachability from SSH authentication, explain how IAP and OS Login work together to provide secure VM access, and troubleshoot a failed SSH connection with the structured approach.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" question stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-<lab>.<step>` | Build task per lab step. Not used here, the stage has no labs | None |
| `V-<nn>` | One verify task per definition-of-done row. `V-<nn>` checks `DoD-<nn>` | Definition of done, row `<nn>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Firewall rule anatomy | R-01 | none | V-01, V-02, V-07, V-08 |
| 2. Exposure and policy layers | R-02 | none | V-03, V-06 |
| 3. IAP TCP forwarding | R-03 | none | V-04, V-05, V-06, V-08 |
| 4. OS Login | R-04 | none | V-04, V-05, V-08 |
| 5. Connectivity troubleshooting | R-05 | none | V-03, V-08 |

## Research

- [ ] **R-01 Firewall rule anatomy** (Scope 1). Research how a rule's direction, priority, action, source, target, protocol and port are used to decide whether a connection is allowed, and what applies when no rule matches. Cover ingress versus egress, source and destination ranges, network tags and service account targeting (introductory), and implied firewall rules. Look in the VPC firewall rules documentation. Take firewall rule examples from the sources the brief's Inputs constraint names, and write traffic-flow cases of your own.
- [ ] **R-02 Exposure and policy layers** (Scope 2). Research how a firewall failure differs from an IAM permission failure, and what makes open SSH access from `0.0.0.0/0` a risk. Cover how external IP addresses expose a VM to the internet.
- [ ] **R-03 IAP TCP forwarding** (Scope 3). Research what IAP TCP forwarding changes about the network path to a VM, and what must exist in the firewall and in IAM before it works. Cover the authenticated tunnel to a VM's internal IP address, the firewall requirements for IAP, and the IAM roles it needs. Look in the IAP TCP forwarding documentation.
- [ ] **R-04 OS Login** (Scope 4). Research which part of SSH access OS Login controls, and whether enabling it affects whether the VM can be reached over the network. Cover centralized Linux account management, the IAM roles OS Login needs, and how IAP and OS Login differ. Look in the OS Login documentation.
- [ ] **R-05 Connectivity troubleshooting** (Scope 5). Research, for a failed SSH connection, in what order the checks on the firewall, IAM, the IAP prerequisites, the network path and operating-system authentication would be made, and why. Cover applying identify, scope, inspect, test and verify to a failed connection. Source a failed SSH connection example the way the brief's Inputs constraint describes.

## Build

No build tasks. This stage has no labs.

## Verify

- [ ] **V-01** checks **DoD-01**. Confirm each firewall rule example the trainee sourced was read and its direction, source, target, protocol, port and action identified. Validates: R-01.
- [ ] **V-02** checks **DoD-02**. Confirm that for each traffic-flow case the trainee wrote, the trainee decided whether it should be allowed or denied, and gave the reason. Validates: R-01.
- [ ] **V-03** checks **DoD-03**. Confirm an IAM permission failure was compared with a network firewall failure. Validates: R-02, R-05.
- [ ] **V-04** checks **DoD-04**. Confirm network reachability was distinguished from SSH authentication. Validates: R-03, R-04.
- [ ] **V-05** checks **DoD-05**. Confirm the secure SSH path was traced from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication, and that how IAP and OS Login work together was explained. Validates: R-03, R-04.
- [ ] **V-06** checks **DoD-06**. Confirm the trainee explains why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place. Validates: R-02, R-03.
- [ ] **V-07** checks **DoD-07**. Conditional: only where read access is available. Confirm the existing firewall rules that would apply to the training VMs were inspected, without assuming an IAP rule exists. Validates: R-01.
- [ ] **V-08** checks **DoD-08**. Confirm the identify, scope, inspect, test and verify approach was applied to a failed SSH connection example the trainee sourced, naming which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first. Validates: R-01, R-03, R-04, R-05.
