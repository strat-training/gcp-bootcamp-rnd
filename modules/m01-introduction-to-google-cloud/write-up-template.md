# M01 Write-Up: Introduction to Google Cloud

> **Instructions for the trainee:**
> Copy this file to `write-up.md` in this folder and fill it in as the work goes, not at the end. A write-up finished after the build already works tends to be thin, and it is both the checkpoint evidence and the draft teaching content for the next cohort. Write it so a trainee starting this stage next cohort could follow the same path. Delete all blockquotes (like this one) before submitting. **Never paste credentials, tokens, or key material.**

## 1. Deliverable & Evidence
> Link the code and provide the exact output proving it works, based on the Definition of Done (DoD) IDs from the brief. Paste real output, trimmed to the relevant lines and redacted, or link a screenshot.

**Repository:** [Link here]
**Overview:** [One or two sentences, in the trainee's own words, on what was built in this stage]
**Deliverable:** The installed CLI version and signed-in account output, the workstation and Cloud Shell comparison, a short project, region and zone note, the cost example and the worked sample errors with their sources, with this write-up as the companion

*   **DoD-1.1.3:** The cost example, with its public pricing source and a line on which usage drives cost and where Free Tier limits do and do not apply, as a screenshot or pasted text.
    *   *Output/Evidence:*
*   **DoD-1.1.4:** For each sample error, its source, the error text, what was identified, scoped, inspected, tested and verified, and the layer checked first, as a screenshot or pasted text.
    *   *Output/Evidence:*
*   **DoD-1.1.5:** The workstation CLI output showing the installed version, the account and the project, beside the Cloud Shell output showing the same account and project, redacted, as a screenshot or pasted text.
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next trainee)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that order. Use the trainee's own output and logs to show reasoning, not just a list of commands. Assume the reader is a peer who has not started this stage yet.

**Guide scope:** from an unopened console and no local CLI to an installed, signed-in Google Cloud CLI set to the sandbox project, a verified active project and region, a working Cloud Shell session, and worked sample errors

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **How did the trainee confirm the active project and region, and what would have shown that a command was running against the wrong project?:**
*   **How does the trainee tell a region from a zone, and what scope does each supplied resource (VPC, subnets, a VM) have?:**
*   **For each sample error (wrong project, wrong region or zone, API not enabled), which layer did the trainee check first, and what evidence would have changed that decision?:**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the trainee's own words, based on how it was actually used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** cloud service models (IaaS, PaaS, SaaS), the resource hierarchy (organization, folders, projects), project ID, project name and project number, or billing, budgets and Free Tier limits.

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
