# M03 Brief: Compute Engine and VM Management

**Day:** 2 · **Builds on:** M01 (the troubleshooting approach and the Cloud Shell and CLI basics) and M02 (the IAM permissions needed to create and delete a VM and to use a subnet)

## Objective

The trainee can create a temporary VM in the existing public subnet, identify its compute and network configuration, explain its lifecycle, troubleshoot common VM provisioning and connection errors, explain which VM-related components can keep incurring charges, and delete the VM with its boot disk after the lab.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Compute Engine and VM basics | Introduction to Compute Engine; virtual machines and common use cases; machine families and machine types (high-level); images and operating system selection | What do a machine family and a machine type decide about a VM, and how does the choice of image affect what gets created? |
| Disks, IP addresses and network interfaces | Boot disks and persistent disks; VM regions and zones; internal and external IP addresses; network interfaces | Which parts of a VM are removed with it and which can outlive it, and how does a network interface get an internal address, an external address, or both? |
| Metadata, startup scripts and service accounts | VM metadata and startup scripts (introductory); service accounts attached to VM instances (conceptual) | What are metadata and startup scripts used for on a VM, and which identity does a VM act as? |
| VM lifecycle and cleanup | VM lifecycle: create, start, stop, restart, delete; stopping versus deleting; VM-related components that can continue to incur charges; reviewing the instance and its boot disk before and after deletion; basic `gcloud` commands for Compute Engine instance management | How do the lifecycle states differ in what is kept and what is billed, which VM-related components can keep incurring charges after a stop, and what is checked before and after a delete? |
| Connecting to a VM | Connecting to Linux VMs; secure ways to connect to a VM that has no external IP; VM startup and connection problems | Which connection methods are available to a VM that has no external IP, which of them is the most secure and why, and what is checked first when a connection fails? |
| Provisioning errors and naming | VM provisioning errors; unavailable zones; region and zone selection mistakes; quotas and resource limits (introductory); resource labels and naming conventions | How do an unavailable zone, a quota limit and a wrong region or zone each show up when a VM is created, and how do labels and naming conventions help identify who owns a resource? |
| VM cost | Cost considerations: machine type, disk size and type, uptime, external IP use; building a cost example from public pricing information | Which VM settings move the cost the most, and which of them can be decided before the VM is created? |
| Instance templates, managed instance groups and autoscaling | Instance templates; Managed Instance Groups (MIGs); autoscaling and autoscaling policies (conceptual overview) | What does an instance template define, what does a Managed Instance Group add to a set of identical VMs, and what does an autoscaler decide and what bounds its decisions? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Project and region | Project `sandbox-cloud-450205`; region Singapore (`asia-southeast1`); any zone in that region (the default is `asia-southeast1-a`) |
| Network | The existing VPC `bootcamp-vpc` and subnet `bootcamp-public` only. The trainee uses them as supplied, and how the network works is covered in M04 |
| VM | One temporary VM; the smallest general-purpose machine type the zone offers, which the trainee finds by comparing the zone's machine types (the brief names none); Debian 12; a standard boot disk whose size the trainee chooses by cost and usage, set to auto-delete with the VM |
| External access | No external IP and no static external IP address. No connection method and no internet egress is assumed to be configured, so the trainee connects only where the method they found is already in place and changes no firewall or IAM setting |
| Not permitted | Creating or changing VPCs, subnets, routes, firewall rules, IAM roles, service accounts, static IP addresses, instance templates, instance groups or autoscalers; GPUs, Local SSDs, additional disks, snapshots or reservations; changing firewall or IAM settings when access is unavailable |
| Naming | Every resource name starts with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-public-vm`. A name of more than one word, or with accents or apostrophes, is written in lowercase without accents or apostrophes and with its words joined by hyphens, for example `de-la-cruz-maria`. Where another trainee's resource already uses the same name, the trainee adds a numeric suffix such as `-2` to their own name prefix |
| Labels | Every VM carries the labels `projectcode: cloud-bootcamp` and `owner:` the trainee's surname and first name in lowercase, joined by a hyphen |
| Inputs | None provided. The trainee finds a documented example of each of a VM provisioning error, an unavailable zone and a VM connection problem, and builds a cost example for the VM from public pricing information, citing each source |
| Cost | A VM in Singapore is sandbox-funded, potentially billable usage and is not Always Free. A trainee may run up to two VMs at once. Each trainee's budget is $2 for the whole bootcamp, which is why the machine type is the smallest the zone offers. No VM is left running beyond the lab |
| Cleanup | The VM is deleted, not stopped. Only the VM created for this lab is deleted, and no resource the trainee did not create |

## Labs

### Lab 3.1: Create and decommission a VM in the existing public subnet

| Step | What the trainee does |
| --- | --- |
| 1 | Confirms the active project is `sandbox-cloud-450205`. |
| 2 | Selects a zone in `asia-southeast1` (any zone is acceptable, and the default is `asia-southeast1-a`). |
| 3 | Lists the machine types the chosen zone offers, compares their vCPUs, memory and hourly price, and chooses the smallest general-purpose one. Chooses a boot disk size based on cost and usage, and creates one temporary Compute Engine VM with them once the instructor confirms the machine type is the smallest, named and labelled as the stack constraints require. |
| 4 | Attaches the VM to the existing VPC `bootcamp-vpc` and subnet `bootcamp-public`. |
| 5 | Explores the VM in the console, then reviews the same details from the command line: zone, machine type, status, boot disk, network interface, subnet and internal IP address. |
| 6 | Researches the most secure way to connect to the VM and states the method with the reasons. Where that method is already in place, connects with it, changing no firewall or IAM setting. |
| 7 | Reviews the VM and its boot disk, deletes the VM before ending the lab, and verifies that the boot disk is also removed. |
| 8 | Finds a documented example of each of a VM provisioning error, an unavailable zone and a VM connection problem, and works through each, applying identify, scope, inspect, test and verify to each and naming the layer to investigate first. |
| 9 | Builds a cost example for the VM from public pricing information and explains which VM settings may affect cost. |
| **Acceptance** | The VM was created in a zone in `asia-southeast1`, attached to `bootcamp-vpc` and `bootcamp-public`, with the smallest general-purpose machine type the zone offers, shown by the trainee's comparison of the zone's machine types, and a boot disk size the trainee chose and justified by cost and usage. Its name and labels meet the naming and label constraints, and the trainee identifies its compute and network configuration from its described state: zone, machine type, status, boot disk, network interface, subnet and internal IP address.<br>The trainee explains the VM lifecycle (create, start, stop, restart and delete), why stopping a VM differs from deleting it, and which VM-related components, such as boot disks or reserved resources, may still incur charges.<br>The VM is deleted, its boot disk is verified removed, and no standalone disk or static external IP address remains.<br>For each VM example the trainee sourced, the trainee applies the identify, scope, inspect, test and verify approach and names the layer to investigate first.<br>The trainee explains from a cost example they built which VM settings may affect cost.<br>The trainee names the most secure way to connect to the VM and explains why, and, where that method is already in place, connects with it without changing any firewall or IAM setting. |

## Deliverable

- [ ] The VM's description output before deletion, showing its compute and network configuration and its labels
- [ ] Output verifying the VM and its boot disk are gone after deletion
- [ ] The worked troubleshooting of each VM example, with its source
- [ ] The cost example and the explanation of which VM settings may affect cost
- [ ] The most secure connection method the trainee found, with the reasons and its source
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
