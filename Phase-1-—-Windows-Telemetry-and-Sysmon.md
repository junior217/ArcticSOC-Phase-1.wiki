# Phase 1 — Windows Telemetry and Sysmon

<escape>**Status:**</escape> Completed

## 1. Phase Overview

Phase 1 of Project Arctic SOC focused on developing an understanding of Windows endpoint telemetry and learning how Sysmon can be used to monitor system activity.

The objective was to move beyond theoretical cybersecurity knowledge and gain practical experience working with Windows event data.

This phase introduced the basic workflow of a SOC analyst: collecting telemetry, locating relevant events, examining event information and documenting observations.

## 2. Objectives

The main objectives were to:

- Understand the purpose of Windows telemetry.
- Understand what Sysmon does and why security analysts use it.
- Install and verify Sysmon.
- Locate Sysmon events in Windows Event Viewer.
- Create a custom Event Viewer view.
- Examine process creation telemetry.
- Understand important event fields.
- Document practical findings.

## 3. Implementation

### Step 1: Downloading and Installing Sysmon

I downloaded Sysmon from Microsoft Sysinternals and followed the installation process on my Windows 10 Home environment.

The purpose of this step was to introduce endpoint monitoring and generate additional telemetry that could be examined during the investigation.

### Step 2: Verifying the Installation

After installation, I opened PowerShell and ran commands to check the installation and locate the relevant Sysmon files or services.

This helped me understand how to use PowerShell to inspect a Windows environment instead of relying entirely on graphical interfaces.

The commands used and their purpose are documented in the PowerShell evidence section.

### Step 3: Locating Sysmon in Event Viewer

I opened Windows Event Viewer and navigated to the Sysmon Operational event log.

This is where Sysmon records the events it generates.

Finding the correct log was important because the information collected by Sysmon needs to be accessible before it can be analysed.

### Step 4: Creating a Custom View

I created a custom view in Event Viewer so that I could access the relevant Sysmon events more easily.

This improved my workflow and reduced the need to repeatedly navigate through the event log hierarchy.

### Step 5: Generating and Examining Telemetry

I generated normal Windows activity and examined the resulting Sysmon events.

I focused on understanding process information, including executable paths, command lines, user context and file hashes where available.

## 4. Practical Investigation

One of the activities examined during Phase 1 involved a process creation event associated with:

`C:\Windows\System32\ipconfig.exe`

The event provided information that could be used to examine the executable, command line, user context and SHA256 hash.

This was an introductory exercise in understanding how process execution is represented in Windows telemetry.

The investigation details are documented on the **Investigation Findings** Wiki page.

## 5. Skills Developed

Through this phase, I practised:

- Windows endpoint monitoring.
- Sysmon installation and verification.
- PowerShell fundamentals.
- Windows Event Viewer navigation.
- Event log analysis.
- Process creation investigation.
- Technical documentation.
- Evidence collection.

## 6. Challenges and Learning

An important part of this phase was learning where Sysmon stores its events and how to navigate Event Viewer efficiently.

I also began understanding that an event contains several fields that must be interpreted together.

For example, knowing the name of an executable is not enough to determine whether its execution is suspicious. An analyst must consider its location, command line, parent process, user context and surrounding activity.

## 7. Phase Outcome

Phase 1 established the foundation for practical Windows endpoint investigations.

I gained experience installing Sysmon, accessing its event logs and examining process creation information.

This provides the starting point for the next phase, which will focus on identifying and investigating suspicious endpoint activity.

## 8. Supporting Evidence

Supporting evidence should be stored in the repository's relevant folders.

Suggested evidence:

- Sysmon installation.
- PowerShell installation verification.
- Event Viewer Sysmon Operational log.
- Custom Event Viewer view.
- Process creation event details.
- Investigation notes.

## 9. Next Phase

Phase 2 will focus on investigating suspicious Windows telemetry.

The goal is to move from recognising event fields to using them as evidence in a structured investigation.