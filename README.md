# GCP Bootcamp: Build-to-Teach Modules

A 7-day entry-level Google Cloud bootcamp, split into nine stages (one per course module). Each stage is built and written up at the same time, so the work produces two things: a working result in the training sandbox, and a training module that the next cohort can follow on their own.

There is no capstone and no graded checkpoint. Reviews give feedback to revise against, not a pass or fail.

The stage folders are under `modules/`, and the curriculum and framework are under `docs/`.

## The cycle

1. The trainer hands over the stage brief (`brief.md`): objective, scope, stack constraints, labs or definition of done, and the deliverable. A brief holds no lessons and no answers.
2. The trainee builds the stage and writes it up together, filling in `write-up.md` as the work goes, not afterwards.
3. The trainer reviews the build and the write-up together, and pushes for changes before the next stage starts.
4. The trainee revises based on that feedback.
5. The finished pair (the stage's work and its write-up) goes into the content library. The trainer decides what carries into the next cohort's plan.

## What a stage folder holds

| File | Written by | Purpose |
| --- | --- | --- |
| `brief.md` | Trainer | The curriculum handoff for the stage. |
| `write-up-template.md` | Trainer | Blank. The trainee copies it to `write-up.md` in the same folder and fills it in during the build. Never paste credentials, tokens or key material. |
| `tasks.md` | Generated with `/trainee-task-planner` | An ordered checklist of research, build and verify tasks derived from the brief. It guides the work and contains no solutions. |

## Stages

| Stage | Day | Folder | Shape |
| --- | --- | --- | --- |
| M01 Introduction to Google Cloud | 1 | `modules/m01-introduction-to-google-cloud` | Definition of done |
| M02 Identity and Access Management | 1 | `modules/m02-identity-and-access-management` | Definition of done |
| M03 VPC Fundamentals | 2 | `modules/m03-vpc-fundamentals` | Lab |
| M04 Compute Engine and VM Management | 3 | `modules/m04-compute-engine-and-vm-management` | Lab |
| M05 Firewall Rules and Secure Connectivity | 4 | `modules/m05-firewall-rules-and-secure-connectivity` | Definition of done |
| M06 Cloud Storage and the Temporary Bucket | 5 | `modules/m06-cloud-storage-temporary-bucket` | Lab |
| M07 Managed and Serverless Services | 5 | `modules/m07-managed-and-serverless-services` | Definition of done |
| M08 Terraform for Compute Engine | 6 | `modules/m08-terraform-for-compute-engine` | Lab |
| M09 Cloud Monitoring and Cloud Logging | 7 | `modules/m09-monitoring-and-logging` | Lab |

## Troubleshooting, VM lifecycle and cost

These three are not a module of their own. Each stage adds one layer, so they build up across the course. Every troubleshooting exercise uses the same approach: identify, scope, inspect, test and verify.

| Stage | Troubleshooting layer added | VM lifecycle and cost added |
| --- | --- | --- |
| M01 | The approach itself; wrong project, region or zone, and API not enabled errors | Billing, budgets and Free Tier limits |
| M02 | IAM: `Permission denied` | None |
| M03 | Network: routing, internal versus external IP connectivity | Cleanup of two VMs with nothing left behind |
| M04 | VM provisioning errors, unavailable zones, quotas, and VM startup and connection problems | Stopping versus deleting, components that keep incurring charges, labels and naming, a cost example the trainee builds |
| M05 | Access: firewall rules, IAP prerequisites, IAM, OS Login | None |
| M06 | A sample bucket operation error | Soft delete and what still costs after a delete |
| M07 | API not enabled errors for managed services | Cost review before using a service |
| M08 | A failed Terraform validate, plan or apply | Destroying versus stopping, and cleanup verification |
| M09 | Logs and metrics used to confirm which layer failed | Deleting the monitoring resources before the VMs, and cleanup verification |
