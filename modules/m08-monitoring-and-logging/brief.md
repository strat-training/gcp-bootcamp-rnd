# M08 Brief: Cloud Monitoring and Cloud Logging (Console Lab)

**Day:** 7 · **Builds on:** M07 (the Terraform configuration that provisions the VMs to monitor), M03 (VM lifecycle and cleanup verification) and M01 to M04 (the layers whose errors are investigated)

## Objective

The trainee can explain what Cloud Monitoring and Cloud Logging are used for, explore them in the console on VMs provisioned from the trainee's own Terraform configuration, build a simple dashboard and an alerting policy that fires when a VM is stopped, find the log entries behind an incident and behind an error the trainee caused, and use logs and metrics together to confirm which layer failed.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Cloud Monitoring | Introduction to Google Cloud Observability; Cloud Monitoring; metrics, time series and monitored resources; dashboards and charts | What are a metric, a time series and a monitored resource, and how does a chart relate to them? |
| Alerting and uptime checks | Alerting policies and notification channels; uptime checks (conceptual) | What turns a metric into an alert, and where does the notification go? |
| Cloud Logging | Cloud Logging overview; Logs Explorer; resource and application logs; audit logs (Admin Activity and Data Access, conceptual) | How do resource logs, application logs and audit logs differ, and how are entries found in Logs Explorer? |
| VM telemetry and troubleshooting | Ops Agent overview for VM metrics and logs; using logs and metrics together during troubleshooting | What does the Ops Agent add for a VM, and how would a change in a metric be tied to a log entry? |
| Troubleshooting with logs and metrics | The identify, scope, inspect, test and verify approach; errors from earlier days (project, API, IAM, VM, network and access); confirming which layer failed | For each kind of error from the earlier days, which log entries and metrics would confirm which layer failed, and which would rule a layer out? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Format | A console lab on the VMs provisioned again from the trainee's own M07 Terraform configuration. The trainee stops one VM, causes one harmless error, and finds both in the logs. The VMs are destroyed at the end of the lab |
| Project and region | Project `sandbox-cloud-450205`; region Singapore (`asia-southeast1`); the zone, machine type and boot disk size the trainee chose in M07 |
| Provisioning | The trainee's own M07 configuration, run through the same workflow, remote state arrangement and apply gate as in M07. No resource is added to the configuration. A trainee may run up to two VMs at once |
| Metrics | Built-in VM metrics only. No agent is installed, and no application or agent metrics are assumed to exist |
| Monitoring resources | One dashboard and one alerting policy, created in the console. The alerting policy has no notification channel. Both are deleted at the end of the lab |
| Stopping a VM | The trainee stops one of the two VMs to trigger the alerting policy and restarts it afterwards. Neither VM is left stopped, and both are deleted at the end of the lab |
| Caused error | One request the trainee knows will fail and that changes nothing, such as a create request with a zone or machine type that does not exist, or a request for a VM that does not exist. The error is never caused by changing IAM, firewall, network or project settings, and the request is not repeated in a loop. If the error leaves no log entry, the trainee explains why and causes a second error |
| Not permitted | Installing an agent; creating notification channels, uptime checks, logging sinks, log-based metrics or any monitoring resource beyond the one dashboard and the one alerting policy; changing IAM, firewall or network settings outside the M07 configuration; running any VM the M07 configuration does not create |
| Naming | The dashboard and the alerting policy names start with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-vm-dashboard`. A name of more than one word, or with accents or apostrophes, is written in lowercase without accents or apostrophes and with its words joined by hyphens, for example `de-la-cruz-maria`. Where two trainees would share an identifier, the trainer assigns a numeric suffix such as `-2` |
| Inputs | None from the trainer. The trainee's own VM metrics, incident and log entries from the lab, including the entry for the error the trainee causes |
| Cost | A VM in Singapore is sandbox-funded, potentially billable usage and is not Always Free. The sandbox budget is $5 per month, shared by all trainees. No VM is left running beyond the lab. The trainee checks the current Cloud Monitoring and Cloud Logging pricing before creating a monitoring resource |
| Cleanup | The alerting policy and the dashboard are deleted first, then `terraform destroy` removes both VMs. Verification finishes first. Only then does the trainee delete their own state object, any local state files and the local working directory with the configuration |

## Labs

### Lab 8.1: Monitor the VMs provisioned from the trainee's own Terraform configuration

| Step | What the trainee does |
| --- | --- |
| 1 | Confirms the active project is `sandbox-cloud-450205` and provisions the VMs again from the trainee's own M07 Terraform configuration, following the same workflow and apply gate as in M07. |
| 2 | Explores Cloud Monitoring in the console and identifies the built-in metrics a VM reports and what each shows about the VM's health. |
| 3 | Builds one dashboard with at least two charts of a VM's metrics, named as the stack constraints require. |
| 4 | Creates one alerting policy on a VM metric, with a condition the trainee chooses by reasoning about what a stopped VM looks like in that metric, named as the stack constraints require, and with no notification channel. |
| 5 | Stops one VM and observes the alerting policy until its incident opens, then restarts the VM and observes the incident close, recording when each happened and what the metric showed. |
| 6 | Explores Logs Explorer in the console, finds the log entries that record the creation, stop and restart of a VM, and records each entry's timestamp, severity, resource type and message. |
| 7 | Picks the point on a dashboard chart where the incident opened, finds the log entries that explain it, and explains how the metric and the log entries together support troubleshooting. |
| 8 | Causes one harmless error as the stack constraints describe, finds its log entry in Logs Explorer, and records the entry's timestamp, severity, resource type and error message. |
| 9 | Applies identify, scope, inspect, test and verify to the error, uses its log entry and the VM metrics together to confirm which layer failed, and states which layers the metrics rule out. |
| 10 | Deletes the alerting policy and the dashboard, then destroys the VMs with Terraform and verifies that both VMs, their boot disks and the firewall rule are gone and that no monitoring resource, standalone disk or static external IP address was left behind, keeping the state until destroy and verification have finished. The trainee then deletes the state (on the remote backend, only their own state object) and the local working directory. |
| **Acceptance** | The trainee explains what Cloud Monitoring and Cloud Logging are each used for.<br>The VMs were provisioned from the trainee's own M07 configuration, and the trainee states which built-in metrics a VM reported and how they show the VM's health.<br>One dashboard with at least two charts of a VM's metrics was built, with a name that meets the naming constraint.<br>One alerting policy with no notification channel was created, with a condition the trainee justified, and the trainee reports when its incident opened and closed after the VM was stopped and restarted, and what the metric showed.<br>From the VM's own log entries, the trainee reports the timestamp, severity, resource type and message of the entries that record its creation, stop and restart.<br>The trainee ties the incident to the log entries that explain it and explains how logs and metrics together support troubleshooting.<br>The trainee reports the timestamp, severity, resource type and error message of the log entry for the error the trainee caused.<br>The trainee applies the identify, scope, inspect, test and verify approach to the error the trainee caused, uses its log entry and the VM metrics to confirm which layer failed, and states which layers the metrics rule out.<br>The dashboard and the alerting policy are deleted, both VMs, their boot disks and the firewall rule are verified removed, and no monitoring resource, standalone disk or static external IP address remains. |

## Deliverable

- [ ] Screenshots of the dashboard and of the alerting policy with its incident, taken before they are deleted
- [ ] The annotated log entries from the trainee's own VM, including the entries for the stop and restart
- [ ] The annotated log entry for the error the trainee caused
- [ ] A worked troubleshooting of that error that combines its log entry and the VM metrics to confirm which layer failed
- [ ] The destroy output and the cleanup verification output
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
