# M05 Brief: Cloud Network Security and VM Connectivity

**Day:** 4 · **Builds on:** M03 (VM network attachment, routes and the supplied subnets)

## Objective

The trainee can read basic firewall rules, distinguish network reachability from SSH authentication, explain how IAP and OS Login work together to provide secure VM access, and troubleshoot a failed SSH connection with the structured approach.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Firewall rule anatomy | Introduction to VPC firewall rules; ingress versus egress; direction, priority, action and targets; source and destination IP ranges; protocols and ports; network tags and service account targeting (introductory); implied firewall rules | Given a rule's direction, priority, action, source, target, protocol and port, how is it decided whether a connection is allowed, and what applies when no rule matches? |
| Exposure and policy layers | Firewall rules versus IAM permissions; external IP addresses and exposure to the internet; why unrestricted SSH access from `0.0.0.0/0` should be avoided | How does a firewall failure differ from an IAM permission failure, and what makes open SSH from `0.0.0.0/0` a risk? |
| IAP TCP forwarding | IAP TCP forwarding; the authenticated tunnel to a VM's internal IP address; IAP firewall source range and SSH port requirements; required IAP IAM roles | What does IAP TCP forwarding change about the network path to a VM, and what must exist in the firewall and in IAM before it works? |
| OS Login | OS Login and centralized Linux account management; required OS Login IAM roles; IAP versus OS Login (network access control versus operating-system authentication) | Which part of SSH access does OS Login control, and does enabling it affect whether the VM can be reached over the network? |
| Connectivity troubleshooting | Basic connectivity troubleshooting; firewall issues and IAP connection prerequisites; applying identify, scope, inspect, test and verify to a failed SSH connection | For a failed SSH connection, in what order would the checks on the firewall, IAM, the IAP prerequisites, the network path and operating-system authentication be made, and why? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Format | A read-and-reason lab with a read-only inspection of the existing firewall rules. No resource is provisioned or changed |
| Inputs | None from the trainer. The trainee takes firewall rule examples from the VPC firewall documentation, or from the project's existing rules, writes their own traffic-flow cases, and finds a documented failed SSH connection example, citing each source |
| Read-only inspection | Trainees have read access to the existing firewall rules, which are inspected read-only. The existence of an IAP rule is not assumed |
| Not permitted | Creating, modifying or deleting firewall rules, routes or IAM permissions |
| Evidence | A screenshot is accepted as evidence for any Acceptance clause, for example of the console, of Cloud Shell or terminal output, or of the trainee's own notes. Screenshots are redacted. For a clause that asks the trainee to explain or decide, the screenshot shows the trainee's own explanation, not the source alone |

## Labs

### Lab 5.1: Read and reason about the network policy for the training VMs

| Step | What the trainee does |
| --- | --- |
| 1 | Reads each firewall rule example the trainee sourced and identifies its direction, source, target, protocol, port and action. |
| 2 | Writes traffic-flow cases and decides, for each connection, whether it should be allowed or denied, and why. |
| 3 | Compares an IAM permission failure with a network firewall failure. |
| 4 | Distinguishes network reachability from SSH authentication. |
| 5 | Traces the secure SSH path from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication, explaining how IAP and OS Login work together. |
| 6 | Explains why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place. |
| 7 | Inspects the existing firewall rules that would apply to the training VMs, read-only, without assuming an IAP rule exists. |
| 8 | Applies the identify, scope, inspect, test and verify approach to a failed SSH connection example the trainee sourced and names which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first. |
| **Acceptance** | The trainee read each firewall rule example the trainee sourced and identified its direction, source, target, protocol, port and action.<br>For each traffic-flow case the trainee wrote, the trainee decided whether the connection should be allowed or denied, and gave the reason.<br>The trainee compared an IAM permission failure with a network firewall failure.<br>The trainee distinguished network reachability from SSH authentication.<br>The trainee traced the secure SSH path from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication, and explained how IAP and OS Login work together.<br>The trainee explains why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place.<br>The existing firewall rules that would apply to the training VMs were inspected read-only, and the trainee reports what they found without assuming an IAP rule exists.<br>The identify, scope, inspect, test and verify approach was applied to a failed SSH connection example the trainee sourced, naming which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first. |

## Deliverable

- [ ] The completed breakdown of each firewall rule example
- [ ] The traffic-flow cases the trainee wrote, with an allow or deny decision and its reason for each connection
- [ ] The traced SSH path from the trainee workstation to OS Login authentication
- [ ] A side-by-side comparison of an IAM permission failure and a network firewall failure
- [ ] The output of the read-only firewall inspection
- [ ] The worked troubleshooting of the failed SSH connection example, with its source
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
