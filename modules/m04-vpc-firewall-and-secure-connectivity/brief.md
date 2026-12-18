# M04 Brief: VPC, Firewall Rules and Secure Connectivity

**Day:** 3–4 · **Builds on:** M03 (creating, inspecting and deleting VMs in the supplied subnet), M01 (the troubleshooting approach) and M02 (the IAM permissions needed to use a subnet, and IAM permission failures)

## Objective

The trainee can describe the relationship between a VPC, a subnet, a route and a VM network interface; distinguish the network attachment of a VM in each supplied subnet; read basic firewall rules; trace a connection through the addressing, route, firewall, IAP and OS Login layers; distinguish network reachability from SSH authentication; explain how IAP and OS Login work together to provide secure VM access; and troubleshoot a failed connection with the structured approach.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| VPC structure | VPC networks and network isolation; global VPC networks and regional subnets; auto mode versus custom mode | How does a global VPC hold regional subnets, and what differs between an auto mode and a custom mode network? |
| IP addressing | IPv4 ranges and CIDR notation; subnet IP ranges and secondary IP ranges (conceptual); internal and external IP addresses | How is a CIDR range read to tell which addresses belong to a subnet, and when does a VM have an internal address, an external address, or both? |
| Routes and VM communication | Routes and default routes; how VM instances communicate within a VPC | What has to exist in the network for one VM to reach another in the same VPC, and what does a default route add? |
| Connecting networks (conceptual) | VPC network peering; Shared VPC | What problem does each of VPC network peering and Shared VPC solve, and how do they differ? |
| The supplied network | Understanding `bootcamp-vpc`, `bootcamp-public` and `bootcamp-private`; public and private subnet labels do not by themselves determine internet reachability | If the name of a subnet does not decide whether a VM in it is reachable, what does? |
| Firewall rule anatomy | Introduction to VPC firewall rules; ingress versus egress; direction, priority, action and targets; source and destination IP ranges; protocols and ports; network tags and service account targeting (introductory); implied firewall rules | Given a rule's direction, priority, action, source, target, protocol and port, how is it decided whether a connection is allowed, and what applies when no rule matches? |
| Exposure and policy layers | Firewall rules versus IAM permissions; external IP addresses and exposure to the internet; why unrestricted SSH access from `0.0.0.0/0` should be avoided | How does a firewall failure differ from an IAM permission failure, and what makes open SSH from `0.0.0.0/0` a risk? |
| IAP TCP forwarding | IAP TCP forwarding; the authenticated tunnel to a VM's internal IP address; IAP firewall source range and SSH port requirements; required IAP IAM roles | What does IAP TCP forwarding change about the network path to a VM, and what must exist in the firewall and in IAM before it works? |
| OS Login | OS Login and centralized Linux account management; required OS Login IAM roles; IAP versus OS Login (network access control versus operating-system authentication) | Which part of SSH access does OS Login control, and does enabling it affect whether the VM can be reached over the network? |
| Tracing and troubleshooting connectivity | Internal versus external IP connectivity; routing, firewall, IAP and OS Login dependencies; tracing a connection through the addressing, route, firewall and access layers; applying identify, scope, inspect, test and verify to a failed connection, whether between two VMs or over SSH | For a connection that fails, whether between two VMs or over SSH from the trainee workstation, which checks separate an addressing, a routing, a firewall, an IAM, an IAP and an OS Login problem, and in what order are they made? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Format | Two labs. Lab 4.1 (Day 3) is a console lab on two temporary VMs in the supplied subnets. Lab 4.2 (Day 4) is a read-and-reason lab that uses what was recorded in Lab 4.1, with one read-only inspection of the existing firewall rules. No resource is provisioned or changed in Lab 4.2 |
| Project and region | Project `sandbox-cloud-450205`; region Singapore (`asia-southeast1`); any zone in that region (the default is `asia-southeast1-a`) |
| Network | The existing VPC `bootcamp-vpc` with subnets `bootcamp-public` and `bootcamp-private` only |
| VMs | Lab 4.1 only: two temporary VMs, one in each supplied subnet, using the smallest general-purpose machine type the zone offers, as in M03, and a boot disk size the trainee chooses by cost and usage. A trainee may run up to two VMs at once. Boot disks auto-delete with the VM. No external IP and no static external IP address |
| Read-only inspection | Trainees have read access to routes and read and write access to firewall rules. Both are inspected read-only in these labs: no route or firewall rule is created, changed or deleted, even though the access would allow it for firewall rules. The existence of an IAP rule is not assumed |
| Not permitted | Creating, modifying or deleting routes, firewall rules, network tags or IAM settings; GPUs, Local SSDs, additional disks, snapshots or reservations |
| Connectivity | A test between the VMs is attempted only if the existing firewall configuration permits it. The configuration is never changed to force a result. The subnet names `bootcamp-public` and `bootcamp-private` do not guarantee internet access or traffic between the VMs |
| Naming | Every resource name starts with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-public-vm`. A name of more than one word, or with accents or apostrophes, is written in lowercase without accents or apostrophes and with its words joined by hyphens, for example `de-la-cruz-maria`. Where another trainee's resource already uses the same name, the trainee adds a numeric suffix such as `-2` to their own name prefix |
| Labels | Every VM carries the labels `projectcode: cloud-bootcamp` and `owner:` the trainee's surname and first name in lowercase, joined by a hyphen |
| Inputs | None provided. In Lab 4.1 the trainee takes the scenario from their own two VMs, contrasting internal and external IP connectivity, or from a documented example where the firewall blocks the test. In Lab 4.2 the trainee uses the network attachments recorded in Lab 4.1, takes firewall rule examples from the VPC firewall documentation or from the project's existing rules, writes their own traffic-flow cases, and finds a documented failed SSH connection example. The trainee cites each source |
| Cost | VMs in Singapore are sandbox-funded, potentially billable usage and are not Always Free. Each trainee's budget is $2 for the whole bootcamp. No VM is left running beyond the lab |
| Cleanup | Both VMs are deleted, not stopped, before Lab 4.1 ends. Only the VMs created for that lab are deleted. Lab 4.2 creates nothing to clean up |
| Evidence | A screenshot is accepted as evidence for any Acceptance clause, for example of the console, of Cloud Shell or terminal output, or of the trainee's own notes. Screenshots are redacted. For a clause that asks the trainee to explain or decide, the screenshot shows the trainee's own explanation, not the source alone |

## Labs

### Lab 4.1: Compare VM network attachment in the existing subnets

| Step | What the trainee does |
| --- | --- |
| 1 | Explores the supplied `bootcamp-vpc` in the console and records the CIDR ranges and region of `bootcamp-public` and `bootcamp-private`, where permissions allow. |
| 2 | Creates one temporary VM in `bootcamp-public` and one in `bootcamp-private`, with unique names and the smallest general-purpose machine type the zone offers, as in M03, and a boot disk size the trainee chooses by cost and usage, named and labelled as the stack constraints require. |
| 3 | For each VM, inspects in the console the network interface, subnet, internal IP, zone and external IP setting. |
| 4 | Compares the two VMs' network attachments and explains which subnet each internal IP belongs to. |
| 5 | Explores the available routes and firewall configuration in the console. |
| 6 | (Optional, only if the existing firewall configuration permits it) Attempts a connectivity test between the VMs. If it fails, identifies which network path or firewall dependency may be responsible, applying identify, scope, inspect, test and verify to the result. |
| 7 | Deletes both VMs and their boot disks before ending the lab and verifies that neither instance remains and that no standalone disk or static external IP address was left behind. |
| 8 | Works through a VM connectivity scenario that contrasts internal and external IP connectivity, taken from the trainee's own two VMs or from a documented example, applying identify, scope, inspect, test and verify and naming the layer to investigate first. |
| **Acceptance** | The trainee recorded the CIDR range and region of `bootcamp-public` and `bootcamp-private` where permissions allowed, and created one temporary VM in each supplied subnet, using the smallest general-purpose machine type the zone offers and a boot disk size chosen by cost and usage, with names and labels that meet the constraints. The trainee states each VM's subnet, internal IP, zone and external IP setting, and explains which subnet each internal IP belongs to.<br>The trainee describes how a VPC, a subnet, a route and a VM network interface relate.<br>The trainee identifies the network paths or firewall dependencies that affect connectivity between the two VMs. A failed connectivity test is acceptable evidence when its likely dependency is explained, and connectivity success is not required.<br>Both VMs and their boot disks are deleted, and the trainee verified that neither instance remains and that no standalone disk or static external IP address was left behind.<br>The trainee applies the identify, scope, inspect, test and verify approach to a connectivity scenario the trainee sourced and explains how internal and external IP connectivity differ. |

### Lab 4.2: Trace connectivity to the two VMs and reason about the network policy

| Step | What the trainee does |
| --- | --- |
| 1 | Reads each firewall rule example the trainee sourced and identifies its direction, source, target, protocol, port and action. |
| 2 | Writes traffic-flow cases and decides, for each connection, whether it should be allowed or denied, and why. |
| 3 | Compares an IAM permission failure with a network firewall failure. |
| 4 | Distinguishes network reachability from SSH authentication. |
| 5 | Inspects the existing firewall rules that would apply to the training VMs, read-only, without assuming an IAP rule exists. |
| 6 | Traces a connection between the two Lab 4.1 VMs layer by layer, using their recorded network attachments, the routes and the inspected firewall rules: the addresses, the route, the firewall rule that decides it and the verdict. |
| 7 | Traces the secure SSH path from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication for the Lab 4.1 VMs, marking at each hop what must be in place and whether the inspected configuration provides it, and explaining how IAP and OS Login work together. |
| 8 | Explains why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place. |
| 9 | Applies the identify, scope, inspect, test and verify approach to a failed SSH connection example the trainee sourced and names which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first. |
| **Acceptance** | The trainee read each firewall rule example the trainee sourced and identified its direction, source, target, protocol, port and action. For each traffic-flow case the trainee wrote, the trainee decided whether the connection should be allowed or denied, and gave the reason.<br>The trainee compared an IAM permission failure with a network firewall failure, and distinguished network reachability from SSH authentication.<br>The existing firewall rules that would apply to the training VMs were inspected read-only, and the trainee reports what they found without assuming an IAP rule exists.<br>The trainee traced a connection between the two Lab 4.1 VMs through its addresses, the route and the firewall rule that decides it, and states whether it should be allowed and which layer decides.<br>The trainee traced the secure SSH path from the trainee workstation through IAP TCP forwarding and the VM's internal IP address to OS Login authentication, marked what each hop needs and whether the inspected configuration provides it, and explained how IAP and OS Login work together and why a private VM with no external IP can still be reached through IAP when the firewall and IAM prerequisites are in place.<br>The identify, scope, inspect, test and verify approach was applied to a failed SSH connection example the trainee sourced, naming which firewall rule, IAM permission, IAP prerequisite or OS Login setting to check first. |

## Deliverable

- [ ] The recorded CIDR ranges and regions of the two subnets, and a side-by-side comparison of the two VMs' network attachments
- [ ] The output of the connectivity attempt, or of the route and firewall review, with the dependency it points to
- [ ] The worked troubleshooting of the connectivity scenario, with its source
- [ ] Output verifying both VMs and their boot disks are gone
- [ ] The completed breakdown of each firewall rule example, with the traffic-flow cases and an allow or deny decision and reason for each
- [ ] A side-by-side comparison of an IAM permission failure and a network firewall failure
- [ ] The output of the read-only firewall inspection
- [ ] The layer-by-layer trace of a connection between the two VMs, and the traced SSH path from the trainee workstation to OS Login authentication, with what each hop needs
- [ ] The worked troubleshooting of the failed SSH connection example, with its source
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
