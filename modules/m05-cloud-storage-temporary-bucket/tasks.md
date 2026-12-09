# M05 Tasks: Cloud Storage Fundamentals and Temporary Bucket Lab

**Objective:** Create a basic private regional bucket, upload, list, replace, download and delete small objects, inspect object metadata, understand basic access controls and storage classes, clean up the bucket while recognizing the cost implications of location, storage class, operations and soft delete, and apply the structured troubleshooting approach to a sample bucket error.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" questions stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-5.1.<step>` | One build task per step of Lab 5.1, in step order. Conditional steps are marked | Lab 5.1, step `<step>` |
| `V-5.1.<n>` | One verify task per clause of the Lab 5.1 Acceptance row. `V-5.1.<n>` checks `DoD-5.1.<n>` | Lab 5.1 Acceptance, clause `<n>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. Object storage and buckets | R-01 | B-5.1.2, B-5.1.3 | V-5.1.2, V-5.1.9 |
| 2. Locations and storage classes | R-02 | B-5.1.3 | V-5.1.1, V-5.1.7, V-5.1.9 |
| 3. Working with objects | R-03 | B-5.1.5, B-5.1.6, B-5.1.7, B-5.1.8, B-5.1.9, B-5.1.10 | V-5.1.3, V-5.1.4, V-5.1.5, V-5.1.9, V-5.1.10, V-5.1.11 |
| 4. Access control and protection | R-04 | B-5.1.3, B-5.1.8, B-5.1.11 | V-5.1.1, V-5.1.6, V-5.1.9, V-5.1.10 |
| 5. Soft delete and cost | R-05 | B-5.1.4, B-5.1.12, B-5.1.13 | V-5.1.1, V-5.1.7, V-5.1.8, V-5.1.9 |

B-5.1.1 and B-5.1.14 apply across subjects rather than to a single one. V-5.1.9 lists every research task because the trainee-sourced sample error can touch any subject in this stage.

## Research

- [ ] **R-01 Object storage and buckets** (Scope 1). Research how buckets, objects and prefixes are related, what rules govern bucket names, and when object storage would be chosen over a persistent disk. Look in the Cloud Storage documentation.
- [ ] **R-02 Locations and storage classes** (Scope 2). Research how location type (regional, dual-region, multi-region) and storage class (Standard, Nearline, Coldline, Archive) change cost and behaviour, including any minimum storage duration. Look in the Cloud Storage documentation.
- [ ] **R-03 Working with objects** (Scope 3). Research what metadata an object carries and where it can be read, what happens when an object is uploaded under a name already in use, and how objects are uploaded, downloaded, listed and deleted and organized. Look in the Cloud Storage documentation.
- [ ] **R-04 Access control and protection** (Scope 4). Research what uniform bucket-level access and public access prevention each restrict, and how a bucket's effective access is worked out. Cover bucket IAM (read-only), default encryption, and Object Versioning and lifecycle management at a conceptual level. Look in the Cloud Storage documentation.
- [ ] **R-05 Soft delete and cost** (Scope 5). Research what happens to deleted objects under soft delete, what that costs, and what the trade-off of turning it off is. Include what continues to incur charges after a delete. Look in the Cloud Storage documentation.

## Build

### Lab 5.1: Create, use and delete a temporary Cloud Storage bucket

- [ ] **B-5.1.1** (step 1). Confirm the active project is the sandbox project the brief names.
- [ ] **B-5.1.2** (step 2). Choose a globally unique bucket name that meets the brief's Naming constraint.
- [ ] **B-5.1.3** (step 3). Create the one regional bucket with the settings and labels step 3 lists, using the name from B-5.1.2.
- [ ] **B-5.1.4** (step 4, conditional on project policy, per the brief's Soft delete constraint). Carry out the soft-delete step at bucket creation, together with B-5.1.3.
- [ ] **B-5.1.5** (step 5). Create the three synthetic website files step 5 names, keeping their combined size within the cap.
- [ ] **B-5.1.6** (step 6). Upload the three objects to the bucket.
- [ ] **B-5.1.7** (step 7). Explore the bucket in the console, covering the settings step 7 names, then list the objects and inspect the metadata fields step 7 names.
- [ ] **B-5.1.8** (step 8). Change the page locally, upload it again under the same name, and list the objects again to see what changed in its metadata.
- [ ] **B-5.1.9** (step 9). Download the live copy of the page and compare it with the changed version to confirm the content matches, not the first one.
- [ ] **B-5.1.10** (step 10). Delete one object individually, list the bucket to confirm it is gone, and request it once more to capture the not found error.
- [ ] **B-5.1.11** (step 11). Explain why the bucket is private and why public access should not be enabled for this activity.
- [ ] **B-5.1.12** (step 12). Delete the remaining objects individually, then delete the empty bucket. Delete only what was created for this lab.
- [ ] **B-5.1.13** (step 13). Verify that the bucket is gone.
- [ ] **B-5.1.14** (step 14). Work through a sample bucket error taken from the trainee's own lab (captured before cleanup) or from documentation, applying identify, scope, inspect, test and verify, and name the layer to investigate first.

## Verify

### Lab 5.1: Create, use and delete a temporary Cloud Storage bucket

- [ ] **V-5.1.1** checks **DoD-5.1.1**. Confirm the bucket was created with only the settings the stack constraints allow: its location, storage class, access settings and soft-delete handling, and none of the disabled features. Validates: R-02, R-04, R-05; B-5.1.1, B-5.1.3, B-5.1.4.
- [ ] **V-5.1.2** checks **DoD-5.1.2**. Confirm the bucket's name and labels meet the naming and label constraints. Validates: R-01; B-5.1.2, B-5.1.3.
- [ ] **V-5.1.3** checks **DoD-5.1.3**. Confirm the three website files were uploaded, with a combined size within the cap. Validates: R-03; B-5.1.5, B-5.1.6.
- [ ] **V-5.1.4** checks **DoD-5.1.4**. Confirm the trainee reports each object's name, size, content type and update time from its metadata. Validates: R-03; B-5.1.7.
- [ ] **V-5.1.5** checks **DoD-5.1.5**. Confirm the content of the downloaded live copy of the page matches the changed version. Validates: R-03; B-5.1.9.
- [ ] **V-5.1.6** checks **DoD-5.1.6**. Confirm the trainee explains why the bucket is private and why public access should not be enabled. Validates: R-04; B-5.1.11.
- [ ] **V-5.1.7** checks **DoD-5.1.7**. Confirm the trainee explains the cost implications of location, storage class, operations and soft delete. Validates: R-02, R-05; B-5.1.3, B-5.1.4, B-5.1.12.
- [ ] **V-5.1.8** checks **DoD-5.1.8**. Confirm the objects and the bucket are deleted and the bucket no longer appears in the project. Validates: R-05; B-5.1.12, B-5.1.13.
- [ ] **V-5.1.9** checks **DoD-5.1.9**. Confirm the identify, scope, inspect, test and verify approach was applied to a sample bucket error the trainee sourced, naming the layer to investigate first. Validates: R-01, R-02, R-03, R-04, R-05; B-5.1.14.
- [ ] **V-5.1.10** checks **DoD-5.1.10**. Confirm the replaced page shows a changed size or update time in the listing, and the trainee explains why the first version is no longer in the bucket. Validates: R-03, R-04; B-5.1.8.
- [ ] **V-5.1.11** checks **DoD-5.1.11**. Confirm the deleted object no longer appears in the listing, and the trainee captured the not found error for it. Validates: R-03; B-5.1.10.
