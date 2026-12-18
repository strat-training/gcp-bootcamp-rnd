# M07 Write-Up: Infrastructure as Code and Terraform Fundamentals

> **Instructions for the trainee:**
> Copy this file to `write-up.md` in this folder and fill it in as the work goes, not at the end. A write-up finished after the build already works tends to be thin, and it is both the checkpoint evidence and the draft teaching content for the next cohort. Write it so a trainee starting this stage next cohort could follow the same path. Delete all blockquotes (like this one) before submitting. **Never paste credentials, tokens, or key material.**

## 1. Deliverable & Evidence
> Link the code and provide the exact output proving it works, based on the Definition of Done (DoD) IDs from the brief. Paste real output, trimmed to the relevant lines and redacted, or link a screenshot.

**Repository:** [Link here]
**Overview:** [One or two sentences, in the trainee's own words, on what was built in this stage]
**Deliverable:** The Terraform configuration, the plan, the remote state evidence, the access evidence, the drift and replacement plans, the state, lock, refactor and import evidence, the lifecycle and validation evidence, the cleanup verification output and the worked failed run, with this write-up as the companion

*   **DoD-7.1.3:** Evidence that the trainee created their own state bucket and that the state is stored in it with no local state file, or, where the bucket could not be created, the explanation of the remote backend drawn from the documentation.
    *   *Output/Evidence:*
*   **DoD-7.1.5:** The plan output of the refactor showing both existing VMs moved and nothing created, changed or destroyed.
    *   *Output/Evidence:*
*   **DoD-7.1.7:** The verification output after destroy showing both VMs and their boot disks are gone and nothing else was left behind.
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next trainee)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that order. Use the trainee's own output and logs to show reasoning, not just a list of commands. Assume the reader is a peer who has not started this stage yet.

**Guide scope:** from an empty directory and a new state bucket to two VMs created with their state kept remotely, reached over IAP with OS Login, a drift and replacement exercise, a state, refactor, import, lifecycle and validation exercise, destroyed and verified gone, plus a worked failed run

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **How did the trainee structure the configuration (variables and outputs included), and what was left as an input rather than fixed?:**
*   **What does the plan tell the trainee that the apply would not, and how did the trainee decide it was safe to apply?:**
*   **How did the trainee show that both VMs were reached the same secure way, and what differs in their addressing?:**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the trainee's own words, based on how it was actually used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** Infrastructure as Code and its benefits, Application Default Credentials, remote state, state locking and state protection, drift and replacement in a plan, referencing existing network resources without creating them, refactoring with recorded moves, importing a resource into state, lifecycle rules and input validation, or troubleshooting a failed Terraform run.

## 4. AI Collaboration Log
> Be specific, and answer each prompt below in as many lines as it needs. Only if no AI was used at all, say so in one line and skip the rest.

*   **Tools & Scope:** Which AI tool(s) were used, and for roughly what portion of the work?
*   **Prompt Examples:** Give 2 to 3 concrete examples of what the trainee asked for.
*   **Course Correction:** Describe at least one moment the tool's first suggestion was wrong, inefficient, or did not fit the design. What was wrong, how was it noticed, and what was done instead?
*   **Human Intervention:** What was accepted largely as-is, and what did the trainee rewrite or redesign personally?

## 5. Retrospective & Self-Assessment
> Reflect on the friction faced, how the work grades against the DoD, and what would change.

*   **Friction Log (What tripped the trainee up):** Where was the most time spent, and why? What did not behave as expected the first time? Keep the exact error texts, the cause, and how each was resolved, including dead ends and how the trainee got unstuck.
*   **What I'd do differently:** If the trainee started this stage over today, what is the single biggest change to the approach?
*   **DoD Self-Assessment:** Rate the work honestly against every DoD ID in the stage (Met, Partly Met, Not Met) and against the stage rubric.
*   **Blind Spots:** Name any part of the work the trainee would struggle to explain cold right now, without re-reading it first.
