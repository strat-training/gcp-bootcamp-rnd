# M02 Tasks: Identity and Access Management (IAM)

**Objective:** Explain how GCP IAM controls access, recognize common principal types, understand role inheritance, identify the kinds of permissions required for VM provisioning and cleanup, and troubleshoot a `Permission denied` error with the structured approach.

> There is no solutions file for this stage. This checklist guides the work. It does not contain it. The Deliverable list, the Inputs constraint and the "Still open" note stay in `brief.md`, and the write-up is `write-up-template.md`.

## ID scheme

| Prefix | Meaning | Source in `brief.md` |
| --- | --- | --- |
| `R-<nn>` | One research task per Scope subject, in brief order | Scope table, row `<nn>` |
| `B-<lab>.<step>` | Build task per lab step. Not used here, the stage has no labs | None |
| `V-<nn>` | One verify task per definition-of-done row. `V-<nn>` checks `DoD-<nn>` | Definition of done, row `<nn>` |

## Traceability

| Scope subject | Research | Build | Verify |
| --- | --- | --- | --- |
| 1. The IAM model | R-01 | none | V-01, V-02, V-03, V-05, V-06 |
| 2. Scope, inheritance and least privilege | R-02 | none | V-01, V-02, V-04, V-06 |
| 3. Service accounts and identities | R-03 | none | V-03, V-06 |
| 4. Permissions for the VM lifecycle | R-04 | none | V-05, V-06 |

## Research

- [ ] **R-01 The IAM model** (Scope 1). Research how a permission differs from a role, and decide when a basic, a predefined and a custom role would each be the right choice. Include principals (users, groups, service accounts). Look in the IAM overview and roles documentation. Take IAM policy examples from the sources the brief's Inputs constraint names, and note where each came from.
- [ ] **R-02 Scope, inheritance and least privilege** (Scope 2). Research what a principal can do in a project below a folder when a role is granted at the folder level, and what that implies for least privilege. Include granting roles at the organization, folder, project and resource levels. Look in the IAM documentation on the resource hierarchy and access control.
- [ ] **R-03 Service accounts and identities** (Scope 3). Research when a workload acts as a user identity and when as a service account, and why long-lived service account keys are discouraged. Include workload identities and attaching a service account to a VM (conceptual only). Look in the IAM service accounts documentation.
- [ ] **R-04 Permissions for the VM lifecycle** (Scope 4). Research which permissions creating a VM in an existing subnet involves beyond the VM itself, and which are involved in deleting a VM. Research how a `Permission denied` message is traced to identity, role assignment or resource access using identify, scope, inspect, test and verify, and include common IAM permission errors. Look in the Compute Engine documentation on creating a VM in a specific subnet and in the IAM troubleshooting documentation. Source a `Permission denied` example the same way.

## Build

No build tasks. This stage has no labs.

## Verify

- [ ] **V-01** checks **DoD-01**. Confirm the trainee explains how IAM controls access, including the difference between a role and an individual permission, in the trainee's own written comparison. Validates: R-01, R-02.
- [ ] **V-02** checks **DoD-02**. Confirm the principal, the role and the scope are identified in each IAM policy example the trainee sourced. Validates: R-01, R-02.
- [ ] **V-03** checks **DoD-03**. Confirm the common principal types (users, groups, service accounts) are recognized in the examples. Validates: R-01, R-03.
- [ ] **V-04** checks **DoD-04**. Confirm the trainee explains how a role granted at the organization, folder, project or resource level is inherited. Validates: R-02.
- [ ] **V-05** checks **DoD-05**. Confirm the kinds of permissions needed to create and delete a Compute Engine VM and to use an existing subnet are identified. Validates: R-01, R-04.
- [ ] **V-06** checks **DoD-06**. Confirm a `Permission denied` example the trainee sourced was worked through identify, scope, inspect, test and verify, and that the trainee states whether the issue relates to identity, role assignment or resource access. Validates: R-01, R-02, R-03, R-04.
