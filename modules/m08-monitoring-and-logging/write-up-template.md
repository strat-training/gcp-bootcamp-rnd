# M08 Write-Up: Cloud Monitoring and Cloud Logging (Console Lab)

> **Instructions for the trainee:**
> Copy this file to `write-up.md` in this folder and fill it in as the work goes, not at the end. A write-up finished after the build already works tends to be thin, and it is both the checkpoint evidence and the draft teaching content for the next cohort. Write it so a trainee starting this stage next cohort could follow the same path. Delete all blockquotes (like this one) before submitting. **Never paste credentials, tokens, or key material.**

## 1. Deliverable & Evidence
> Link the code and provide the exact output proving it works, based on the Definition of Done (DoD) IDs from the brief. Paste real output, trimmed to the relevant lines and redacted, or link a screenshot.

**Repository:** [Link here]
**Overview:** [One or two sentences, in the trainee's own words, on what was built in this stage]
**Deliverable:** The refactored plan and cost estimate, the dashboard and alerting policy screenshots with the incident, the scale-out evidence, the annotated log entries including those for the stop, restart, second VM and caused error, the worked troubleshooting of that error and the cleanup verification output, with this write-up as the companion

*   **DoD-8.1.3:** The alerting policy's condition, a screenshot of its incident opening and closing, and the explanation of why stopping the VM triggered it.
    *   *Output/Evidence:*
*   **DoD-8.1.4:** The plan outputs for raising and lowering the minimum, and the dashboard showing the group's size going from one VM to two and back, with the time of each change.
    *   *Output/Evidence:*
*   **DoD-8.1.7:** The destroy output and the verification output showing the group, its VMs, the instance template, the autoscaler, their boot disks and the firewall rule are gone and that no monitoring resource or other resource was left behind, including the state bucket.
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next trainee)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that order. Use the trainee's own output and logs to show reasoning, not just a list of commands. Assume the reader is a peer who has not started this stage yet.

**Guide scope:** from the trainee's own Terraform refactored into an autoscaling group to a dashboard, an alerting policy that fires when a VM is stopped, a one-VM scale-out spike, the log entries behind the incident, the spike and an error the trainee caused, then a clean teardown

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **Which built-in metrics did the trainee choose for the dashboard and the alerting policy, why do they show VM health and the group's size, and how did the trainee keep the spike within the cost estimate?:**
*   **How did the trainee choose the alert condition so that a stopped VM would trigger it, and what did the incident show about that choice?:**
*   **How did the trainee combine the log entry for the caused error with the VM metrics to confirm which layer failed, and which layers did the metrics rule out?:**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the trainee's own words, based on how it was actually used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** alerting policies and notification channels, uptime checks, audit logs (Admin Activity and Data Access), autoscaling groups and their metrics, or the Ops Agent.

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
