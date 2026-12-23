# Phase 2 — Suspicious Activity Investigation

<escape>**Status:**</escape> Planned

## 1. Phase Overview

Phase 2 of Project Arctic SOC will focus on developing practical investigation skills by identifying and analysing potentially suspicious activity recorded in Windows telemetry.

Phase 1 introduced Sysmon and the fundamentals of Windows event analysis.

Phase 2 will build on that foundation by moving towards a more realistic SOC investigation workflow.

The objective is not simply to find an unusual event. It is to investigate the activity, collect supporting evidence, assess its significance and produce a professional incident report.

## 2. Objectives

The objectives for this phase are:

- Identify potentially suspicious Windows activity.
- Understand the events associated with the activity.
- Analyse process creation information.
- Investigate parent and child process relationships.
- Examine command-line arguments.
- Identify the user context involved.
- Correlate related events.
- Establish a timeline of activity.
- Determine whether the activity is suspicious, benign or inconclusive.
- Document the investigation in a professional report.

## 3. Investigation Methodology

The investigation will follow a structured approach.

### Step 1: Identify Suspicious Activity

Review available Sysmon events and identify activity that requires further investigation.

Potential areas of interest include:

- Unusual process execution.
- Unexpected command-line arguments.
- Suspicious parent-child process relationships.
- Executables running from unusual locations.
- Unexpected network connections.
- Unusual file or registry activity.

An unusual event is not automatically malicious. It is an indicator that further investigation may be necessary.

### Step 2: Collect Evidence

Collect the relevant event information.

Depending on the event, this may include:

- Event ID.
- Timestamp.
- Process name.
- Executable path.
- Command line.
- Parent process.
- User account.
- Process ID.
- File hashes.
- Network information.

Preserve relevant evidence and record where it came from.

### Step 3: Analyse Process Relationships

Investigate which process initiated the activity and whether the relationship between processes makes sense.

For example, an unexpected application launching a command-line utility may deserve further investigation.

Process relationships should be assessed in context rather than treated as proof of malicious behaviour.

### Step 4: Correlate Events

Examine other events recorded around the same period.

The purpose is to determine whether the activity forms part of a larger sequence.

For example, process creation information may become more useful when considered alongside file creation or network connection events.

### Step 5: Build a Timeline

Arrange relevant events chronologically.

A timeline helps establish the sequence of activity and identify relationships between events.

Record timestamps accurately and consider the time zone used by the system.

### Step 6: Assess the Activity

Based on the evidence, classify the activity using an appropriate assessment.

Possible outcomes:

- **Benign:** Evidence supports an expected or legitimate explanation.
- **Suspicious:** Evidence indicates activity that requires further investigation.
- **Inconclusive:** Available evidence is insufficient to reach a reliable conclusion.

The classification must be supported by documented reasoning.

### Step 7: Produce an Investigation Report

Document:

- Investigation objective.
- Summary of the activity.
- Evidence collected.
- Analysis performed.
- Timeline.
- Findings.
- Assessment and reasoning.
- Recommended next steps.

## 4. Tools

The initial investigation will use:

- Microsoft Sysmon.
- Windows Event Viewer.
- Windows PowerShell.
- GitHub for documentation and evidence.

Additional tools may be introduced as the project develops.

## 5. Expected Deliverables

By the end of Phase 2, the project should contain:

1. A documented investigation scenario.
2. Relevant Sysmon event evidence.
3. Analysis of the suspicious activity.
4. A timeline of relevant events.
5. An evidence-based assessment.
6. A professional investigation report.
7. A reflection explaining what was learned.

## 6. Skills to Develop

This phase aims to develop:

- Endpoint investigation.
- Windows event correlation.
- Process analysis.
- Basic threat detection.
- Incident triage.
- Evidence handling.
- Analytical reasoning.
- Technical reporting.

## 7. Future Development

After completing this investigation, I plan to expand the lab by introducing Wazuh and learning how endpoint telemetry can be centralised and analysed through a SIEM platform.

This will provide a foundation for developing detection rules and investigating security alerts in a more realistic SOC environment.

## 8. Success Criteria

Phase 2 will be considered complete when I can:

- Identify an event requiring investigation.
- Explain why it deserves attention.
- Collect and interpret relevant evidence.
- Correlate related events.
- Build a timeline.
- Produce a defensible assessment.
- Communicate findings clearly in a professional report.

