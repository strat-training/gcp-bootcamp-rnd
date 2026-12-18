# GCP Bootcamp: Build-to-Teach Modules

An 8-day entry-level Google Cloud bootcamp, split into eight stages (one per course module). Each stage is built and written up at the same time, so the work produces two things: a working result in the training sandbox, and a training module that the next cohort can follow on their own.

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
| M01 Introduction to Google Cloud | 1 | `modules/m01-introduction-to-google-cloud` | Lab |
| M02 Identity and Access Management | 1 | `modules/m02-identity-and-access-management` | Definition of done |
| M03 Compute Engine and VM Management | 2 | `modules/m03-compute-engine-and-vm-management` | Lab |
| M04 VPC, Firewall Rules and Secure Connectivity | 3–4 | `modules/m04-vpc-firewall-and-secure-connectivity` | Two labs |
| M05 Cloud Storage and the Temporary Bucket | 5 | `modules/m05-cloud-storage-temporary-bucket` | Lab |
| M06 Managed and Serverless Services | 5 | `modules/m06-managed-and-serverless-services` | Definition of done |
| M07 Terraform for Compute Engine | 6–7 | `modules/m07-terraform-for-compute-engine` | Lab |
| M08 Cloud Monitoring and Cloud Logging | 8 | `modules/m08-monitoring-and-logging` | Lab |

## Troubleshooting, VM lifecycle and cost

These three are not a module of their own. Each stage adds one layer, so they build up across the course. Every troubleshooting exercise uses the same approach: identify, scope, inspect, test and verify.

| Stage | Troubleshooting layer added | VM lifecycle and cost added |
| --- | --- | --- |
| M01 | The approach itself; wrong project, region or zone, and API not enabled errors | Billing, budgets and Free Tier limits |
| M02 | IAM: `Permission denied` | None |
| M03 | VM provisioning errors, unavailable zones, quotas, and VM startup and connection problems | Stopping versus deleting, components that keep incurring charges, labels and naming, a cost example the trainee builds |
| M04 | Network: routing, internal versus external IP connectivity, and the access layers (firewall rules, IAP prerequisites, IAM, OS Login), traced end to end | Cleanup of two VMs with nothing left behind |
| M05 | A sample bucket operation error | Soft delete and what still costs after a delete |
| M06 | API not enabled errors for managed services | Cost review before using a service |
| M07 | A failed Terraform validate, plan or apply | Destroying versus stopping, and cleanup verification |
| M08 | Logs and metrics used to confirm which layer failed | Deleting the monitoring resources before the autoscaling group and the state bucket last, and cleanup verification |
