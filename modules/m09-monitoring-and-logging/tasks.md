# M09 Tasks: Cloud Monitoring and Cloud Logging (Console Lab)

**Objective:** Explain what Cloud Monitoring and Cloud Logging are used for, explore them in the console on VMs provisioned from the trainee's own Terraform configuration, build a dashboard and an alerting policy that fires when a VM is stopped, find the log entries behind an incident and behind an error the trainee caused, and use logs and metrics together to confirm which layer failed.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list and the stack constraints stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-9.1.<step>` | One build task per step of Lab 9.1, in step order | Lab 9.1, step `<step>` |
| `V-9.1.<clause>` | One verify task per clause of Lab 9.1's Acceptance row. `V-9.1.<n>` checks `DoD-9.1.<n>` | Lab 9.1, Acceptance clause `<clause>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Cloud Monitoring | R-01 | B-9.1.2, B-9.1.3 | V-9.1.1, V-9.1.2, V-9.1.3 |
| 2. Alerting and uptime checks | R-02 | B-9.1.4, B-9.1.5 | V-9.1.1, V-9.1.4 |
| 3. Cloud Logging | R-03 | B-9.1.6, B-9.1.8 | V-9.1.1, V-9.1.5, V-9.1.7 |
| 4. VM telemetry and troubleshooting | R-04 | B-9.1.1, B-9.1.7, B-9.1.10 | V-9.1.2, V-9.1.6, V-9.1.9 |
| 5. Troubleshooting with logs and metrics | R-05 | B-9.1.9 | V-9.1.6, V-9.1.8 |

## Research

- [ ] **R-01 Cloud Monitoring** (Scope 1). Research what a metric, a time series and a monitored resource are, and how a chart relates to them. Include the introduction to Google Cloud Observability and dashboards. Look in the Cloud Monitoring documentation.
- [ ] **R-02 Alerting and uptime checks** (Scope 2). Research what turns a metric into an alert, and where the notification goes. Include alerting policies, notification channels and uptime checks, conceptually only. Look in the Cloud Monitoring documentation.
- [ ] **R-03 Cloud Logging** (Scope 3). Research how resource logs, application logs and audit logs (Admin Activity and Data Access) differ, and how entries are found in Logs Explorer. Look in the Cloud Logging documentation.
- [ ] **R-04 VM telemetry and troubleshooting** (Scope 4). Research what the Ops Agent adds for a VM, and how a change in a metric would be tied to a log entry. Look in the Ops Agent overview, and in the Cloud Monitoring and Cloud Logging documentation.
- [ ] **R-05 Troubleshooting with logs and metrics** (Scope 5). Research, for each kind of error from the earlier days (project, API, IAM, VM, network and access), which log entries and metrics would confirm which layer failed, and which would rule a layer out. Apply the identify, scope, inspect, test and verify approach.

## Build

### Lab 9.1: Monitor the VMs provisioned from the trainee's own Terraform configuration

- [ ] **B-9.1.1** (Lab 9.1, step 1). Confirm the active project is the one the brief names and provision the VMs again from the trainee's own M08 Terraform configuration, following the same workflow and apply gate as in M08.
- [ ] **B-9.1.2** (Lab 9.1, step 2). Explore Cloud Monitoring in the console and identify the built-in metrics a VM reports and what each shows about the VM's health.
- [ ] **B-9.1.3** (Lab 9.1, step 3). Build one dashboard with at least two charts of a VM's metrics, named as the brief's Naming constraint requires.
- [ ] **B-9.1.4** (Lab 9.1, step 4). Create one alerting policy on a VM metric, with a condition chosen by reasoning about what a stopped VM looks like in that metric, named as the Naming constraint requires and with no notification channel.
- [ ] **B-9.1.5** (Lab 9.1, step 5). Stop one VM and observe the alerting policy until its incident opens, then restart the VM and observe the incident close, recording when each happened and what the metric showed.
- [ ] **B-9.1.6** (Lab 9.1, step 6). Explore Logs Explorer in the console, find the log entries that record the creation, stop and restart of a VM, and record each entry's timestamp, severity, resource type and message.
- [ ] **B-9.1.7** (Lab 9.1, step 7). Pick the point on a dashboard chart where the incident opened, find the log entries that explain it, and explain how the metric and the log entries together support troubleshooting.
- [ ] **B-9.1.8** (Lab 9.1, step 8). Cause one harmless error as the brief's Caused error constraint describes, find its log entry in Logs Explorer, and record the entry's timestamp, severity, resource type and error message.
- [ ] **B-9.1.9** (Lab 9.1, step 9). Apply identify, scope, inspect, test and verify to the error, use its log entry and the VM metrics together to confirm which layer failed, and state which layers the metrics rule out.
- [ ] **B-9.1.10** (Lab 9.1, step 10). Delete the alerting policy and the dashboard, then destroy the VMs with Terraform and verify that both VMs, their boot disks and the firewall rule are gone and that nothing else was left behind, keeping the state until destroy and verification have finished. Then delete the state (on the remote backend, only the trainee's own state object) and the local working directory.

## Verify

### Lab 9.1: Monitor the VMs provisioned from the trainee's own Terraform configuration

- [ ] **V-9.1.1** checks **DoD-9.1.1**. Confirm the trainee explains what Cloud Monitoring and Cloud Logging are each used for. Validates: R-01, R-02, R-03.
- [ ] **V-9.1.2** checks **DoD-9.1.2**. Confirm the VMs were provisioned from the trainee's own M08 configuration, and that the trainee states which built-in metrics a VM reported and how they show the VM's health. Validates: R-01, R-04, B-9.1.1, B-9.1.2.
- [ ] **V-9.1.3** checks **DoD-9.1.3**. Confirm one dashboard with at least two charts of a VM's metrics was built, with a name that meets the naming constraint. Validates: R-01, B-9.1.3.
- [ ] **V-9.1.4** checks **DoD-9.1.4**. Confirm one alerting policy with no notification channel was created, with a condition the trainee justified, and that the trainee reports when its incident opened and closed after the VM was stopped and restarted, and what the metric showed. Validates: R-02, B-9.1.4, B-9.1.5.
- [ ] **V-9.1.5** checks **DoD-9.1.5**. Confirm that from the VM's own log entries the trainee reports the timestamp, severity, resource type and message of the entries that record its creation, stop and restart. Validates: R-03, B-9.1.6.
- [ ] **V-9.1.6** checks **DoD-9.1.6**. Confirm the trainee ties the incident to the log entries that explain it and explains how logs and metrics together support troubleshooting. Validates: R-04, R-05, B-9.1.7.
- [ ] **V-9.1.7** checks **DoD-9.1.7**. Confirm the trainee reports the timestamp, severity, resource type and error message of the log entry for the error the trainee caused. Validates: R-03, B-9.1.8.
- [ ] **V-9.1.8** checks **DoD-9.1.8**. Confirm the identify, scope, inspect, test and verify approach was applied to the error the trainee caused, using its log entry and the VM metrics to confirm which layer failed and to state which layers the metrics rule out. Validates: R-05, B-9.1.9.
- [ ] **V-9.1.9** checks **DoD-9.1.9**. Confirm the dashboard and the alerting policy are deleted, both VMs, their boot disks and the firewall rule are verified removed, and no monitoring resource, standalone disk or static external IP address remains. Validates: R-04, B-9.1.10.
