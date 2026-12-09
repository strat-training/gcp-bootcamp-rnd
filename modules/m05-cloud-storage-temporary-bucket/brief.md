# M05 Brief: Cloud Storage Fundamentals and Temporary Bucket Lab

**Day:** 5 · **Builds on:** M01 (the troubleshooting approach) and M02 (IAM concepts for bucket access)

## Objective

The trainee can create a basic private regional bucket, upload, list, replace, download and delete small objects, inspect object metadata, understand basic access controls and storage classes, clean up the bucket while recognizing the cost implications of location, storage class, operations and soft delete, and apply the structured troubleshooting approach to a sample bucket error.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| Object storage and buckets | Introduction to Cloud Storage and object storage; buckets, objects, object names and prefixes; bucket naming requirements and global uniqueness; Cloud Storage versus persistent disks | How are buckets, objects and prefixes related, what rules govern bucket names, and when would object storage be chosen over a persistent disk? |
| Locations and storage classes | Regional, dual-region and multi-region locations; Standard, Nearline, Coldline and Archive and their common use cases | How do location type and storage class change cost and behaviour, including any minimum storage duration? |
| Working with objects | Uploading, downloading, listing and deleting objects; replacing an object by uploading the same name; object metadata and basic organization | What metadata does an object carry, where can it be read, and what happens to an existing object when one with the same name is uploaded? |
| Access control and protection | Uniform bucket-level access; public access prevention; bucket IAM (read-only discussion); default encryption; Object Versioning and lifecycle management (conceptual) | What do uniform bucket-level access and public access prevention each restrict, and how is a bucket's effective access worked out? |
| Soft delete and cost | Soft delete and its cost implications; what continues to incur charges after a delete | What happens to deleted objects under soft delete, what does that cost, and what is the trade-off of turning it off? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Project and bucket count | Project `sandbox-cloud-450205`; one bucket per trainee |
| Location and class | Regional `asia-southeast1`; Standard storage class. No dual-region, multi-region, Nearline, Coldline or Archive |
| Access | Uniform bucket-level access and public access prevention enabled; the bucket stays private; no IAM changes |
| Disabled features | Object Versioning, Autoclass, retention policies and locks, hierarchical namespace, lifecycle automation, customer-managed encryption keys and any public access |
| Data | Synthetic website files only, 5 MB combined at most; no personal, confidential, production or copyrighted data |
| Replacing and removing | Overwriting an object and deleting one before cleanup apply only to the trainee's own objects in the trainee's own bucket |
| Naming | The bucket name is globally unique and starts with the trainee's surname and first name in lowercase, joined by a hyphen, for example `tumnog-toni-` followed by the rest of the name. It contains no other personal or sensitive information. A name of more than one word, or with accents or apostrophes, is written in lowercase without accents or apostrophes and with its words joined by hyphens, for example `de-la-cruz-maria`. Where two trainees would share an identifier, the trainer assigns a numeric suffix such as `-2` |
| Labels | The bucket carries the labels `projectcode: cloud-bootcamp` and `owner:` the trainee's surname and first name in lowercase, joined by a hyphen |
| Soft delete | Disabled on this bucket only, at creation, where project policy allows it, and the administrator has approved this. Where project policy does not allow it, the administrator has approved the 7-day retention and its cost, and the bucket keeps the default. No organization-wide setting or existing bucket is changed |
| Cost | A Singapore bucket is not Always Free. Storage, operations and network transfer can be billed. Only the bucket and objects created for this lab are deleted |
| Inputs | None from the trainer. The trainee takes a sample bucket error from their own lab, such as requesting an object that does not exist, captured before cleanup, or from a documented Cloud Storage error, citing the source. No IAM or project policy is changed to provoke an error |
| Cleanup | Objects are deleted individually, then the empty bucket. The instructor also verifies that no bucket or live objects remain for the trainee |

## Labs

### Lab 5.1: Create, use and delete a temporary Cloud Storage bucket

Scenario: a developer needs a temporary place to store a few non-sensitive files for a short test. The bucket acts as the document root of a small test website, whose files are published, checked, replaced and retired.

| Step | What the trainee does |
| --- | --- |
| 1 | Confirms the active project is `sandbox-cloud-450205`. |
| 2 | Chooses a globally unique bucket name that meets the naming constraint. |
| 3 | Creates one regional bucket in `asia-southeast1` with Standard storage, uniform bucket-level access, public access prevention and the required labels. |
| 4 | (Conditional on project policy allowing it) Sets the soft-delete duration to zero at bucket creation. |
| 5 | Creates three small synthetic website files named `index.html`, `config.json` and `logo.png`, with a combined size of at most 5 MB. |
| 6 | Uploads the three objects to the bucket. |
| 7 | Explores the bucket in the console, covering its location, storage class, access settings and labels, then lists the objects and inspects basic object metadata: name, size, content type and update time. |
| 8 | Changes the page locally, uploads it again under the same name, and lists the objects again to see what changed in its metadata. |
| 9 | Downloads the live copy of the page and confirms its content matches the changed version, not the first one. |
| 10 | Deletes one object individually, lists the bucket to confirm it is gone, and requests it once more to capture the not found error. |
| 11 | Explains why the bucket is private and why public access should not be enabled for this activity. |
| 12 | Deletes the remaining objects individually, then deletes the empty bucket. |
| 13 | Verifies that the bucket is gone. |
| 14 | Works through a sample bucket error taken from the trainee's own lab or from documentation, applying identify, scope, inspect, test and verify and naming the layer to investigate first. |
| **Acceptance** | The bucket was created with only the settings the stack constraints allow: regional `asia-southeast1`, Standard class, uniform bucket-level access, public access prevention, and none of the disabled features.<br>The bucket's name and labels meet the naming and label constraints.<br>The three website files were uploaded, with a combined size of at most 5 MB.<br>The trainee reports each object's name, size, content type and update time from its metadata.<br>The content of the downloaded live copy of the page matches the changed version.<br>The trainee explains why the bucket is private and why public access should not be enabled.<br>The trainee explains the cost implications of location, storage class, operations and soft delete.<br>The objects and the bucket are deleted, and the bucket no longer appears in the project.<br>The trainee applies the identify, scope, inspect, test and verify approach to a sample bucket error the trainee sourced and names the layer to investigate first.<br>The replaced page shows a changed size or update time in the listing, and the trainee explains why the first version is no longer in the bucket.<br>The deleted object no longer appears in the listing, and the trainee captured the not found error for it. |

## Deliverable

- [ ] The bucket's description output, showing its location, storage class, access settings and labels
- [ ] The object listing and metadata output
- [ ] The listing before and after the page was replaced
- [ ] Output showing the downloaded live copy of the page matches the changed version
- [ ] The not found error output for the deleted object
- [ ] Output verifying the bucket no longer appears in the project
- [ ] The worked troubleshooting of the sample bucket error, with its source
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
