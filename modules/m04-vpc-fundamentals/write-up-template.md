# M04 Write-Up: Virtual Private Cloud (VPC) Fundamentals

> **Instructions for the trainee:**
> Copy this file to `write-up.md` in this folder and fill it in as the work goes, not at the end. A write-up finished after the build already works tends to be thin, and it is both the checkpoint evidence and the draft teaching content for the next cohort. Write it so a trainee starting this stage next cohort could follow the same path. Delete all blockquotes (like this one) before submitting. **Never paste credentials, tokens, or key material.**

## 1. Deliverable & Evidence
> Link the code and provide the exact output proving it works, based on the Definition of Done (DoD) IDs from the brief. Paste real output, trimmed to the relevant lines and redacted, or link a screenshot.

**Repository:** [Link here]
**Overview:** [One or two sentences, in the trainee's own words, on what was built in this stage]
**Deliverable:** The side-by-side comparison of the two VMs' network attachments, the connectivity or route and firewall output, the worked connectivity scenario with its source and the cleanup verification output, with this write-up as the companion

*   **DoD-4.1.4:** The two VMs' descriptions side by side, trimmed to subnet, internal IP, zone and external IP setting, with the subnet each internal IP belongs to.
    *   *Output/Evidence:*
*   **DoD-4.1.6:** The output of the connectivity attempt, or of the route and firewall review, and the dependency it points to, worked through identify, scope, inspect, test and verify (a failed result is acceptable).
    *   *Output/Evidence:*
*   **DoD-4.1.7:** The output after deletion showing neither VM, either boot disk, any standalone disk nor any static external IP address remains.
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next trainee)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that order. Use the trainee's own output and logs to show reasoning, not just a list of commands. Assume the reader is a peer who has not started this stage yet.

**Guide scope:** from the supplied VPC and subnets to a verified side-by-side comparison of two VMs, a worked connectivity scenario and a clean project

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **How did the trainee work out which subnet each internal IP belongs to, and what differs between the two VMs' network interfaces?:**
*   **Which dependencies (routes, firewall rules, external IPs) did the trainee identify as deciding whether the VMs can reach each other or the internet, and how was each confirmed or ruled out?:**
*   **How would the trainee explain the relationship between a VPC, a subnet, a route and a VM network interface to someone who has never seen them?:**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the trainee's own words, based on how it was actually used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** auto mode versus custom mode VPC networks, CIDR notation and secondary IP ranges, VPC network peering and Shared VPC, or internal versus external IP connectivity.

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
