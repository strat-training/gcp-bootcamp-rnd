# M03 Write-Up: Compute Engine and VM Management

> **Instructions for the trainee:**
> Copy this file to `write-up.md` in this folder and fill it in as the work goes, not at the end. A write-up finished after the build already works tends to be thin, and it is both the checkpoint evidence and the draft teaching content for the next cohort. Write it so a trainee starting this stage next cohort could follow the same path. Delete all blockquotes (like this one) before submitting. **Never paste credentials, tokens, or key material.**

## 1. Deliverable & Evidence
> Link the code and provide the exact output proving it works, based on the Definition of Done (DoD) IDs from the brief. Paste real output, trimmed to the relevant lines and redacted, or link a screenshot.

**Repository:** [Link here]
**Overview:** [One or two sentences, in the trainee's own words, on what was built in this stage]
**Deliverable:** The VM's description output before deletion, the post-deletion verification output, the worked VM examples with their sources and the cost example, with this write-up as the companion

*   **DoD-3.1.1:** The VM's description output, trimmed to the name, labels, zone, machine type, status, boot disk, network interface, subnet and internal IP fields, with a line on what each tells the reader.
    *   *Output/Evidence:*
*   **DoD-3.1.3:** The output after deletion showing the VM and its boot disk are gone, and that no standalone disk or static external IP address remains.
    *   *Output/Evidence:*
*   **DoD-3.1.4:** For each VM example, its source, the error, what was identified, scoped, inspected, tested and verified, and the layer to investigate first.
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next trainee)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that order. Use the trainee's own output and logs to show reasoning, not just a list of commands. Assume the reader is a peer who has not started this stage yet.

**Guide scope:** from a chosen zone and machine type to a described VM deleted with its boot disk and verified gone, then on to worked VM error examples and a cost example

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **Which VM settings did the trainee choose, how was the machine type shown to be the smallest the zone offers, and how was the disk size justified by cost and usage?:**
*   **What does each network interface field in the described VM (subnet, internal IP, external IP setting) say about how the VM can be reached?:**
*   **What does each lifecycle action (stop, restart, delete) change for the VM, its boot disk and its billing, and which components keep incurring charges after a stop?:**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the trainee's own words, based on how it was actually used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** machine families and machine types, images and operating system selection, VM metadata and startup scripts, VM provisioning errors, unavailable zones and quotas, resource labels and naming conventions, or building a cost example from public pricing information.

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
