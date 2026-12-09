# M02 Brief: Identity and Access Management (IAM)

**Day:** 1 · **Builds on:** M01 (project navigation and Cloud Shell basics)

## Objective

The trainee can explain how GCP IAM controls access, recognize common principal types, understand role inheritance, identify the kinds of permissions required for VM provisioning and cleanup, and troubleshoot a `Permission denied` error with the structured approach.

## Scope

| Subject | Key concepts | Research |
| --- | --- | --- |
| The IAM model | Introduction to IAM; principals (users, groups, service accounts); permissions and roles; basic, predefined and custom roles | How does a permission differ from a role, and when would a basic, a predefined and a custom role each be the right choice? |
| Scope, inheritance and least privilege | Granting roles at organization, folder, project and resource levels; IAM policy inheritance; principle of least privilege | When a role is granted at the folder level, what can the principal do in a project below it, and what does that imply for least privilege? |
| Service accounts and identities | Service accounts and workload identities; user identity versus service account identity; attaching a service account to a VM (conceptual); service account keys and why long-lived keys are avoided | When does a workload act as a user identity and when as a service account, and why are long-lived keys discouraged? |
| Permissions for the VM lifecycle | Permissions commonly needed to create and delete a Compute Engine instance and use an existing subnet; common IAM permission errors, including `Permission denied`; the identify, scope, inspect, test and verify approach from M01 | Which permissions does creating a VM in an existing subnet involve beyond the VM itself, and how is a `Permission denied` message traced to identity, role assignment or resource access using identify, scope, inspect, test and verify? |

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Format | Concept and written practice. No resource is provisioned |
| Inputs | None from the trainer. The trainee takes IAM policy examples from the IAM documentation, or from the project's own policy where it is readable, and finds a documented `Permission denied` example, citing the source of each and redacting any real identities |
| Not permitted | Creating or modifying IAM roles, service accounts, service account keys or project-level policies |
| Service accounts | Attaching a service account to a VM is conceptual only |

## Definition of done

A screenshot is accepted as evidence for any item below, for example of the console, of Cloud Shell output, of an annotated diagram or example, or of the trainee's own notes. Screenshots are redacted. For an item that asks the trainee to explain or decide, the screenshot shows the trainee's own explanation, not the source alone.

| ID | Definition of done |
| --- | --- |
| DoD-01 | Explains how IAM controls access, including the difference between a role and an individual permission, in the trainee's own written comparison. |
| DoD-02 | Identifies the principal, the role and the scope in each IAM policy example the trainee sourced. |
| DoD-03 | Recognizes the common principal types (users, groups, service accounts) in the examples. |
| DoD-04 | Explains how a role granted at the organization, folder, project or resource level is inherited. |
| DoD-05 | Identifies the kinds of permissions needed to create and delete a Compute Engine VM and to use an existing subnet. |
| DoD-06 | Works through a `Permission denied` example the trainee sourced, using the identify, scope, inspect, test and verify approach, and identifies whether the issue relates to identity, role assignment or resource access. |

## Deliverable

- [ ] The trainee's written comparison of a role and a permission
- [ ] The principal, role and scope analysis of each IAM policy example
- [ ] The worked diagnosis of the `Permission denied` example, with its source, step by step through identify, scope, inspect, test and verify
- [ ] The completed write-up

## Still open

None. The source leaves no choice open for this stage.
