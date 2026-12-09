# M06 Tasks: Cloud Storage Fundamentals and Temporary Bucket Lab

**Objective:** Create a basic private regional bucket, upload and download small objects, inspect object metadata, understand basic access controls and storage classes, clean up the bucket while recognizing the cost implications of location, storage class, operations and soft delete, and apply the structured troubleshooting approach to a sample bucket error.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" questions stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-6.1.<step>` | One build task per step of Lab 6.1, in step order. Conditional steps are marked | Lab 6.1, step `<step>` |
| `V-6.1.<n>` | One verify task per clause of the Lab 6.1 Acceptance row. `V-6.1.<n>` checks `DoD-6.1.<n>` | Lab 6.1 Acceptance, clause `<n>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Object storage and buckets | R-01 | B-6.1.2, B-6.1.3 | V-6.1.2, V-6.1.9 |
| 2. Locations and storage classes | R-02 | B-6.1.3 | V-6.1.1, V-6.1.7, V-6.1.9 |
| 3. Working with objects | R-03 | B-6.1.5, B-6.1.6, B-6.1.7, B-6.1.8 | V-6.1.3, V-6.1.4, V-6.1.5, V-6.1.9 |
| 4. Access control and protection | R-04 | B-6.1.3, B-6.1.9 | V-6.1.1, V-6.1.6, V-6.1.9 |
| 5. Soft delete and cost | R-05 | B-6.1.4, B-6.1.10, B-6.1.11 | V-6.1.1, V-6.1.7, V-6.1.8, V-6.1.9 |

B-6.1.1 and B-6.1.12 apply across subjects rather than to a single one. V-6.1.9 lists every research task because the trainee-sourced sample error can touch any subject in this stage.

## Research

- [ ] **R-01 Object storage and buckets** (Scope 1). Research how buckets, objects and prefixes are related, what rules govern bucket names, and when object storage would be chosen over a persistent disk. Look in the Cloud Storage documentation.
- [ ] **R-02 Locations and storage classes** (Scope 2). Research how location type (regional, dual-region, multi-region) and storage class (Standard, Nearline, Coldline, Archive) change cost and behaviour, including any minimum storage duration. Look in the Cloud Storage documentation.
- [ ] **R-03 Working with objects** (Scope 3). Research what metadata an object carries and where it can be read, and how objects are uploaded, downloaded, listed and deleted and organized. Look in the Cloud Storage documentation.
- [ ] **R-04 Access control and protection** (Scope 4). Research what uniform bucket-level access and public access prevention each restrict, and how a bucket's effective access is worked out. Cover bucket IAM (read-only), default encryption, and Object Versioning and lifecycle management at a conceptual level. Look in the Cloud Storage documentation.
- [ ] **R-05 Soft delete and cost** (Scope 5). Research what happens to deleted objects under soft delete, what that costs, and what the trade-off of turning it off is. Include what continues to incur charges after a delete. Look in the Cloud Storage documentation.

## Build

### Lab 6.1: Create, use and delete a temporary Cloud Storage bucket

- [ ] **B-6.1.1** (step 1). Confirm the active project is the sandbox project the brief names.
- [ ] **B-6.1.2** (step 2). Choose a globally unique bucket name that meets the brief's Naming constraint.
- [ ] **B-6.1.3** (step 3). Create the one regional bucket with the settings and labels step 3 lists, using the name from B-6.1.2.
- [ ] **B-6.1.4** (step 4, conditional on administrator approval and project policy, per the brief's Soft delete constraint). Carry out the soft-delete step at bucket creation, together with B-6.1.3.
- [ ] **B-6.1.5** (step 5). Create the three synthetic sample files step 5 names, keeping their combined size within the cap.
- [ ] **B-6.1.6** (step 6). Upload the three objects to the bucket.
- [ ] **B-6.1.7** (step 7). Explore the bucket in the console, covering the settings step 7 names, then list the objects and inspect the metadata fields step 7 names.
- [ ] **B-6.1.8** (step 8). Download one object and compare the downloaded copy with the original to confirm the content matches.
- [ ] **B-6.1.9** (step 9). Explain why the bucket is private and why public access should not be enabled for this activity.
- [ ] **B-6.1.10** (step 10). Delete the three objects individually, then delete the empty bucket. Delete only what was created for this lab.
- [ ] **B-6.1.11** (step 11). Verify that the bucket is gone.
- [ ] **B-6.1.12** (step 12). Work through a sample bucket error taken from the trainee's own lab (captured before cleanup) or from documentation, applying identify, scope, inspect, test and verify, and name the layer to investigate first.

## Verify

### Lab 6.1: Create, use and delete a temporary Cloud Storage bucket

- [ ] **V-6.1.1** checks **DoD-6.1.1**. Confirm the bucket was created with only the settings the stack constraints allow: its location, storage class, access settings and soft-delete handling, and none of the disabled features. Validates: R-02, R-04, R-05; B-6.1.1, B-6.1.3, B-6.1.4.
- [ ] **V-6.1.2** checks **DoD-6.1.2**. Confirm the bucket's name and labels meet the naming and label constraints. Validates: R-01; B-6.1.2, B-6.1.3.
- [ ] **V-6.1.3** checks **DoD-6.1.3**. Confirm the three sample objects were uploaded, with a combined size within the cap. Validates: R-03; B-6.1.5, B-6.1.6.
- [ ] **V-6.1.4** checks **DoD-6.1.4**. Confirm the trainee reports each object's name, size, content type and update time from its metadata. Validates: R-03; B-6.1.7.
- [ ] **V-6.1.5** checks **DoD-6.1.5**. Confirm the content of a downloaded object matches the original. Validates: R-03; B-6.1.8.
- [ ] **V-6.1.6** checks **DoD-6.1.6**. Confirm the trainee explains why the bucket is private and why public access should not be enabled. Validates: R-04; B-6.1.9.
- [ ] **V-6.1.7** checks **DoD-6.1.7**. Confirm the trainee explains the cost implications of location, storage class, operations and soft delete. Validates: R-02, R-05; B-6.1.3, B-6.1.4, B-6.1.10.
- [ ] **V-6.1.8** checks **DoD-6.1.8**. Confirm the objects and the bucket are deleted and the bucket no longer appears in the project. Validates: R-05; B-6.1.10, B-6.1.11.
- [ ] **V-6.1.9** checks **DoD-6.1.9**. Confirm the identify, scope, inspect, test and verify approach was applied to a sample bucket error the trainee sourced, naming the layer to investigate first. Validates: R-01, R-02, R-03, R-04, R-05; B-6.1.12.
