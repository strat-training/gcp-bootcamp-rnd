# M08 Tasks: Cloud Monitoring and Cloud Logging (Concepts and Samples)

**Objective:** Explain what Cloud Monitoring and Cloud Logging are used for, interpret basic sample metrics and logs, understand how observability supports troubleshooting, and use logs and metrics together to confirm which layer failed in a sample error.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the trainer-supplied inputs and the "Still open" note stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-<lab>.<step>` | Build task per lab step. Not used here, the stage has no labs | None |
| `V-<nn>` | One verify task per definition-of-done row. `V-<nn>` checks `DoD-<nn>` | Definition of done, row `<nn>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Cloud Monitoring | R-01 | none | V-01, V-02, V-03, V-07 |
| 2. Alerting and uptime checks | R-02 | none | V-01 |
| 3. Cloud Logging | R-03 | none | V-01, V-04, V-05, V-07 |
| 4. VM telemetry and troubleshooting | R-04 | none | V-02, V-03, V-05, V-06 |
| 5. Troubleshooting with logs and metrics | R-05 | none | V-06, V-07 |

## Research

- [ ] **R-01 Cloud Monitoring** (Scope 1). Research what a metric, a time series and a monitored resource are, and how a chart relates to them. Include the introduction to Google Cloud Observability and dashboards. Look in the Cloud Monitoring documentation.
- [ ] **R-02 Alerting and uptime checks** (Scope 2). Research what turns a metric into an alert, and where the notification goes. Include alerting policies, notification channels and uptime checks, conceptually only. Look in the Cloud Monitoring documentation.
- [ ] **R-03 Cloud Logging** (Scope 3). Research how resource logs, application logs and audit logs (Admin Activity and Data Access) differ, and how entries are found in Logs Explorer. Look in the Cloud Logging documentation.
- [ ] **R-04 VM telemetry and troubleshooting** (Scope 4). Research what the Ops Agent adds for a VM, and how a change in a metric would be tied to a log entry. Look in the Ops Agent overview, and in the Cloud Monitoring and Cloud Logging documentation.
- [ ] **R-05 Troubleshooting with logs and metrics** (Scope 5). Research, for each kind of sample error from the earlier days (project, API, IAM, VM, network and access), which log entries and metrics would confirm which layer failed, and which would rule a layer out. Apply the identify, scope, inspect, test and verify approach.

## Build

No build tasks. This stage has no labs.

## Verify

- [ ] **V-01** checks **DoD-01**. Confirm the trainee explains what Cloud Monitoring and Cloud Logging are each used for. Validates: R-01, R-02, R-03.
- [ ] **V-02** checks **DoD-02**. Confirm the trainee discusses which metrics may be available for a Compute Engine VM and how they show VM health. Validates: R-01, R-04.
- [ ] **V-03** checks **DoD-03**. Confirm the trainer-provided sample metrics are interpreted. Validates: R-01, R-04.
- [ ] **V-04** checks **DoD-04**. Confirm the timestamp, severity, resource type and error message are identified in each sample log entry. Validates: R-03.
- [ ] **V-05** checks **DoD-05**. Conditional: only where logs from the trainee's earlier VM labs are available, confirm they were reviewed read-only. If none are available, record this check as not applicable. Validates: R-03, R-04.
- [ ] **V-06** checks **DoD-06**. Confirm the trainee explains how observability supports troubleshooting by using logs and metrics together. Validates: R-04, R-05.
- [ ] **V-07** checks **DoD-07**. Confirm the identify, scope, inspect, test and verify approach was applied to a trainer-provided sample error, using its logs and metrics to confirm which layer failed. Validates: R-01, R-03, R-05.
