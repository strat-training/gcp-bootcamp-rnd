# M08 Tasks: Cloud Monitoring and Cloud Logging (Console Lab)

**Objective:** Explain what Cloud Monitoring and Cloud Logging are used for, explore them in the console on a VM provisioned in an autoscaling group from the trainee's own refactored Terraform configuration, build a dashboard and an alerting policy that fires when a VM is stopped, show a deliberate one-VM scale-out in the metrics and the logs, find the log entries behind an incident and behind an error the trainee caused, and use logs and metrics together to confirm which layer failed.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list and the stack constraints stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-8.1.<step>` | One build task per step of Lab 8.1, in step order | Lab 8.1, step `<step>` |
| `V-8.1.<clause>` | One verify task per clause of Lab 8.1's Acceptance row. `V-8.1.<n>` checks `DoD-8.1.<n>` | Lab 8.1, Acceptance clause `<clause>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Cloud Monitoring | R-01 | B-8.1.4, B-8.1.5 | V-8.1.1, V-8.1.2 |
| 2. Alerting and uptime checks | R-02 | B-8.1.6, B-8.1.7 | V-8.1.1, V-8.1.3 |
| 3. Cloud Logging | R-03 | B-8.1.9, B-8.1.11 | V-8.1.1, V-8.1.5, V-8.1.6 |
| 4. VM telemetry and troubleshooting | R-04 | B-8.1.3, B-8.1.10, B-8.1.13 | V-8.1.1, V-8.1.4, V-8.1.5, V-8.1.7 |
| 5. Troubleshooting with logs and metrics | R-05 | B-8.1.12 | V-8.1.5, V-8.1.6 |
| 6. Autoscaling and the group's telemetry | R-06 | B-8.1.1, B-8.1.2, B-8.1.8 | V-8.1.4, V-8.1.7 |

## Research

- [ ] **R-01 Cloud Monitoring** (Scope 1). Research what a metric, a time series and a monitored resource are, and how a chart relates to them. Include the introduction to Google Cloud Observability and dashboards. Look in the Cloud Monitoring documentation.
- [ ] **R-02 Alerting and uptime checks** (Scope 2). Research what turns a metric into an alert, and where the notification goes. Include alerting policies, notification channels and uptime checks, conceptually only. Look in the Cloud Monitoring documentation.
- [ ] **R-03 Cloud Logging** (Scope 3). Research how resource logs, application logs and audit logs (Admin Activity and Data Access) differ, and how entries are found in Logs Explorer. Look in the Cloud Logging documentation.
- [ ] **R-04 VM telemetry and troubleshooting** (Scope 4). Research what the Ops Agent adds for a VM, and how a change in a metric would be tied to a log entry. Look in the Ops Agent overview, and in the Cloud Monitoring and Cloud Logging documentation.
- [ ] **R-05 Troubleshooting with logs and metrics** (Scope 5). Research, for each kind of error from the earlier days (project, API, IAM, VM, network and access), which log entries and metrics would confirm which layer failed, and which would rule a layer out. Apply the identify, scope, inspect, test and verify approach.
- [ ] **R-06 Autoscaling and the group's telemetry** (Scope 6). Research how a change in a group's size shows up in its metrics and in the logs, and what bounds how many VMs the group runs and what they cost. Build on the instance template, Managed Instance Group and autoscaling overview from M03. Look in the Compute Engine documentation on autoscaling groups of instances, and in the Cloud Monitoring and Cloud Logging documentation.

## Build

### Lab 8.1: Monitor an autoscaling group provisioned from the trainee's own Terraform configuration

- [ ] **B-8.1.1** (Lab 8.1, step 1). Confirm the active project is the one the brief names and work out the estimated VM-hours and cost of the lab from public pricing, counting one VM for the lab and one more for the spike window.
- [ ] **B-8.1.2** (Lab 8.1, step 2). Refactor the trainee's own M07 Terraform configuration so that the VM is created through an instance template, a managed instance group and an autoscaler, as the brief's Provisioning and Autoscaling group constraints describe. Look in the Compute Engine documentation on instance templates and autoscaling groups of instances.
- [ ] **B-8.1.3** (Lab 8.1, step 3). Provision the group from the refactored configuration, following the same workflow, remote state arrangement and apply check as in M07, and check that the plan creates only the template, the group, the autoscaler and the firewall rule, with the autoscaler's maximum at 2 and the estimate within the allowance.
- [ ] **B-8.1.4** (Lab 8.1, step 4). Explore Cloud Monitoring in the console and identify the built-in metrics the group's VM and the group report and what each shows about their health.
- [ ] **B-8.1.5** (Lab 8.1, step 5). Build one dashboard with at least two charts of a VM's metrics, one of them showing the group's size, named as the brief's Naming constraint requires.
- [ ] **B-8.1.6** (Lab 8.1, step 6). Create one alerting policy on a VM metric, with a condition chosen by reasoning about what a stopped VM looks like in that metric, named as the Naming constraint requires and with no notification channel.
- [ ] **B-8.1.7** (Lab 8.1, step 7). Stop the group's VM and observe the alerting policy until its incident opens, then let the group restore the VM or restart it, and observe the incident close, recording when each happened, what the group did and what the metric showed.
- [ ] **B-8.1.8** (Lab 8.1, step 8). Raise the autoscaler's minimum by one in the configuration, run a plan and apply it once the plan meets the Spike constraint and the Apply check, and observe the group grow to two VMs on the dashboard. After no more than 20 minutes lower the minimum again and apply it the same way, recording when each change happened and what the metrics showed.
- [ ] **B-8.1.9** (Lab 8.1, step 9). Explore Logs Explorer in the console, find the log entries that record the creation, stop and restart of a VM and the creation of the second VM by the group, and record each entry's timestamp, severity, resource type and message.
- [ ] **B-8.1.10** (Lab 8.1, step 10). Pick the point on a dashboard chart where the incident opened and the point where the group grew, find the log entries that explain each, and explain how the metrics and the log entries together support troubleshooting.
- [ ] **B-8.1.11** (Lab 8.1, step 11). Cause one harmless error as the brief's Caused error constraint describes, find its log entry in Logs Explorer, and record the entry's timestamp, severity, resource type and error message.
- [ ] **B-8.1.12** (Lab 8.1, step 12). Apply identify, scope, inspect, test and verify to the error, use its log entry and the VM metrics together to confirm which layer failed, and state which layers the metrics rule out.
- [ ] **B-8.1.13** (Lab 8.1, step 13). Delete the alerting policy and the dashboard, then destroy the group with Terraform and verify that the group, its VMs, the instance template, the autoscaler, their boot disks and the firewall rule are gone and that nothing else was left behind, keeping the state until destroy and verification have finished. Then delete the state (on the remote backend, only the trainee's own state object), then the trainee's own state bucket, and the local working directory.

## Verify

### Lab 8.1: Monitor an autoscaling group provisioned from the trainee's own Terraform configuration

- [ ] **V-8.1.1** checks **DoD-8.1.1**. Confirm the trainee explains what Cloud Monitoring and Cloud Logging are each used for, and states which built-in metrics a VM in the group reported and how they show its health. Validates: R-01, R-02, R-03, R-04, B-8.1.3, B-8.1.4.
- [ ] **V-8.1.2** checks **DoD-8.1.2**. Confirm one dashboard with at least two charts of a VM's metrics, one of them showing the group's size, was built, with a name that meets the naming constraint. Validates: R-01, B-8.1.5.
- [ ] **V-8.1.3** checks **DoD-8.1.3**. Confirm one alerting policy with no notification channel was created, with a condition the trainee justified, and that the trainee reports when its incident opened and closed after the VM was stopped, what the group did, and what the metric showed. Validates: R-02, B-8.1.6, B-8.1.7.
- [ ] **V-8.1.4** checks **DoD-8.1.4**. Confirm the refactored plan creates only one instance template, one managed instance group with an autoscaler whose maximum is 2, and the firewall rule, that the VM-hour estimate was within the allowance before the apply, that, where the group rejected the smallest machine type, the trainee shows the error and the type used, and that the trainee shows the group growing from one VM to two and back on the dashboard and in the log entries, with when each happened. Validates: R-04, R-06, B-8.1.1, B-8.1.2, B-8.1.3, B-8.1.8.
- [ ] **V-8.1.5** checks **DoD-8.1.5**. Confirm that from the VM's own log entries the trainee reports the timestamp, severity, resource type and message of the entries that record its creation, stop and restart, ties the incident to the entries that explain it, and explains how logs and metrics together support troubleshooting. Validates: R-03, R-04, R-05, B-8.1.9, B-8.1.10.
- [ ] **V-8.1.6** checks **DoD-8.1.6**. Confirm the trainee reports the timestamp, severity, resource type and error message of the log entry for the error the trainee caused, and that the identify, scope, inspect, test and verify approach was applied to it, using its log entry and the VM metrics to confirm which layer failed and to state which layers the metrics rule out. Validates: R-03, R-05, B-8.1.11, B-8.1.12.
- [ ] **V-8.1.7** checks **DoD-8.1.7**. Confirm the dashboard and the alerting policy are deleted, the group, its VMs, the instance template, the autoscaler, their boot disks and the firewall rule are verified removed, and no monitoring resource, standalone disk or static external IP address remains, and the trainee's own state bucket is gone. Validates: R-04, R-06, B-8.1.13.
