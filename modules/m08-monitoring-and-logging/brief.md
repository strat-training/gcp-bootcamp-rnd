# M08 Brief: Cloud Monitoring and Cloud Logging (Concepts and Samples)

**Day:** 6 · **Builds on:** M01 to M05 (the layers whose errors are investigated) and the VM logs from the earlier labs

## Objective

The trainee can explain what Cloud Monitoring and Cloud Logging are used for, interpret basic sample metrics and logs, understand how observability supports troubleshooting, and use logs and metrics together to confirm which layer failed in a sample error.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Cloud Monitoring | Introduction to Google Cloud Observability; Cloud Monitoring; metrics, time series and monitored resources; dashboards and charts | What are a metric, a time series and a monitored resource, and how does a chart relate to them? |
| Alerting and uptime checks | Alerting policies and notification channels; uptime checks (conceptual) | What turns a metric into an alert, and where does the notification go? |
| Cloud Logging | Cloud Logging overview; Logs Explorer; resource and application logs; audit logs (Admin Activity and Data Access, conceptual) | How do resource logs, application logs and audit logs differ, and how are entries found in Logs Explorer? |
| VM telemetry and troubleshooting | Ops Agent overview for VM metrics and logs; using logs and metrics together during troubleshooting | What does the Ops Agent add for a VM, and how would a change in a metric be tied to a log entry? |
| Troubleshooting with logs and metrics | The identify, scope, inspect, test and verify approach; errors from earlier days (project, API, IAM, VM, network and access); confirming which layer failed | For each sample error from the earlier days, which log entries and metrics would confirm which layer failed, and which would rule a layer out? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Format | Concept and sample practice. No resource is provisioned |
| Inputs | Trainer-provided screenshots, sample metrics and sample log entries, including sample errors from earlier days with matching logs and metrics. Logs from the trainee's own VM in earlier labs are used for a brief read-only review where they exist |
| Not permitted | Installing an agent; creating dashboards, alerting policies, notification channels or logging sinks. None of these is assumed to exist |

## Definition of done

| ID | Definition of done |
| --- | --- |
| DoD-01 | Explains what Cloud Monitoring and Cloud Logging are each used for. |
| DoD-02 | Discusses which metrics may be available for a Compute Engine VM and how they show VM health. |
| DoD-03 | Interprets the trainer-provided sample metrics. |
| DoD-04 | Identifies the timestamp, severity, resource type and error message in each sample log entry. |
| DoD-05 | Where logs from the trainee's earlier VM labs are available, reviews them read-only. |
| DoD-06 | Explains how observability supports troubleshooting by using logs and metrics together. |
| DoD-07 | Applies the identify, scope, inspect, test and verify approach to a trainer-provided sample error, using its logs and metrics to confirm which layer failed. |

## Deliverable

- [ ] The annotated sample metrics
- [ ] The annotated sample log entries
- [ ] A worked troubleshooting of a sample error that combines a metric and a log entry to confirm which layer failed
- [ ] The notes from the read-only review of the trainee's own VM logs, where available
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
