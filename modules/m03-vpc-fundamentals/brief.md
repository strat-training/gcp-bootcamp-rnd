# M03 Brief: Virtual Private Cloud (VPC) Fundamentals

**Day:** 2 · **Builds on:** M01 (the troubleshooting approach) and M02 (the IAM permissions needed to use a subnet and to create and delete a VM)

## Objective

The trainee can describe the relationship between a VPC, a subnet, a route and a VM network interface; distinguish the network attachment of a VM in each supplied subnet; understand the dependencies that affect connectivity; and troubleshoot a failed connection between VMs with the structured approach.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| VPC structure | VPC networks and network isolation; global VPC networks and regional subnets; auto mode versus custom mode | How does a global VPC hold regional subnets, and what differs between an auto mode and a custom mode network? |
| IP addressing | IPv4 ranges and CIDR notation; subnet IP ranges and secondary IP ranges (conceptual); internal and external IP addresses | How is a CIDR range read to tell which addresses belong to a subnet, and when does a VM have an internal address, an external address, or both? |
| Routes and VM communication | Routes and default routes; how VM instances communicate within a VPC | What has to exist in the network for one VM to reach another in the same VPC, and what does a default route add? |
| Connecting networks (conceptual) | VPC network peering; Shared VPC | What problem does each of VPC network peering and Shared VPC solve, and how do they differ? |
| The supplied network | Understanding `bootcamp-vpc`, `bootcamp-public` and `bootcamp-private`; public and private subnet labels do not by themselves determine internet reachability | If the name of a subnet does not decide whether a VM in it is reachable, what does? |
| Troubleshooting connectivity | Internal versus external IP connectivity; routing and firewall dependencies; applying identify, scope, inspect, test and verify to a failed connection | For a connection between two VMs that fails, which checks separate a routing problem, a firewall problem and an addressing problem, and in what order? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Project and region | Project `sandbox-cloud-450205`; region Singapore (`asia-southeast1`); any zone in that region (the default is `asia-southeast1-a`) |
| Network | The existing VPC `bootcamp-vpc` with subnets `bootcamp-public` and `bootcamp-private` only |
| VMs | Two temporary VMs, one in each supplied subnet, using a general-purpose machine type and boot disk size the trainee chooses by cost and usage. A trainee may run up to two VMs at once. Boot disks auto-delete with the VM. No external IP and no static external IP address |
| Read-only inspection | Routes and firewall configuration are reviewed only where the trainee has read access |
| Not permitted | Creating or modifying routes, firewall rules, network tags or IAM settings; GPUs, Local SSDs, additional disks, snapshots or reservations |
| Connectivity | A test between the VMs is attempted only if the existing firewall configuration permits it. The configuration is never changed to force a result. The subnet names `bootcamp-public` and `bootcamp-private` do not guarantee internet access or traffic between the VMs |
| Naming | Every resource name starts with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-public-vm`. A name of more than one word, or with accents or apostrophes, is written in lowercase without accents or apostrophes and with its words joined by hyphens, for example `de-la-cruz-maria`. Where two trainees would share an identifier, the trainer assigns a numeric suffix such as `-2` |
| Labels | Every VM carries the labels `projectcode: cloud-bootcamp` and `owner:` the trainee's surname and first name in lowercase, joined by a hyphen |
| Inputs | None from the trainer. The trainee takes the scenario from their own two VMs, contrasting internal and external IP connectivity, or from a documented example where the firewall blocks the test, citing the source |
| Cost | VMs in Singapore are sandbox-funded, potentially billable usage and are not Always Free. No VM is left running beyond the lab |
| Cleanup | Both VMs are deleted, not stopped. Only the VMs created for this lab are deleted |

## Labs

### Lab 3.1: Compare VM network attachment in the existing subnets

| Step | What the trainee does |
| --- | --- |
| 1 | Explores the supplied `bootcamp-vpc` in the console and records the CIDR ranges and region of `bootcamp-public` and `bootcamp-private`, where permissions allow. |
| 2 | Creates one temporary VM in `bootcamp-public` and one in `bootcamp-private`, with unique names and a general-purpose machine type and boot disk size the trainee chooses by cost and usage, named and labelled as the stack constraints require. |
| 3 | For each VM, inspects in the console the network interface, subnet, internal IP, zone and external IP setting. |
| 4 | Compares the two VMs' network attachments and explains which subnet each internal IP belongs to. |
| 5 | (Optional, only with read access) Explores the available routes and firewall configuration in the console. |
| 6 | (Optional, only if the existing firewall configuration permits it) Attempts a connectivity test between the VMs. If it fails, identifies which network path or firewall dependency may be responsible, applying identify, scope, inspect, test and verify to the result. |
| 7 | Deletes both VMs and their boot disks before ending the lab and verifies that neither instance remains and that no standalone disk or static external IP address was left behind. |
| 8 | Works through a VM connectivity scenario that contrasts internal and external IP connectivity, taken from the trainee's own two VMs or from a documented example, applying identify, scope, inspect, test and verify and naming the layer to investigate first. |
| **Acceptance** | The trainee recorded the CIDR range and region of `bootcamp-public` and `bootcamp-private`, where permissions allowed.<br>One temporary VM was created in each supplied subnet using a general-purpose machine type and a boot disk size the trainee chose by cost and usage.<br>The VMs' names and labels meet the naming and label constraints.<br>The trainee states each VM's subnet, internal IP, zone and external IP setting, and explains which subnet each internal IP belongs to.<br>The trainee describes how a VPC, a subnet, a route and a VM network interface relate.<br>The trainee identifies the network paths or firewall dependencies that affect connectivity between the two VMs. A failed connectivity test is acceptable evidence when its likely dependency is explained, and connectivity success is not required.<br>Both VMs and their boot disks are deleted, and the trainee verified that neither instance remains and that no standalone disk or static external IP address was left behind.<br>The trainee applies the identify, scope, inspect, test and verify approach to a connectivity scenario the trainee sourced and explains how internal and external IP connectivity differ. |

## Deliverable

- [ ] The recorded CIDR ranges and regions of the two subnets
- [ ] A side-by-side comparison of the two VMs' network attachments
- [ ] The output of the connectivity attempt, or of the route and firewall review, with the dependency it points to
- [ ] The worked troubleshooting of the connectivity scenario, with its source
- [ ] Output verifying both VMs and their boot disks are gone
- [ ] The completed write-up

## Still open

| Question | Who decides |
| --- | --- |
| Does the trainee have read access to routes and firewall rules? | Trainer |
