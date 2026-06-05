# Meta-Prompting with Microsoft Copilot
## Participant Handout — Admin Team
**Bajaj Finance Limited | AI Academy | Microsoft Copilot Training Programme**

---

## What Is Meta-Prompting?

Instead of writing a prompt yourself, you ask Copilot to **write the prompt for you** — by simply telling it your role, your task, and what you need.

Think of it as saying:

> *"You are a prompt expert. Write me a prompt I can use for my admin work."*

Copilot gives you back a **detailed, ready-to-use prompt** — which you then run on your actual data.

---

## Your Two-Step Workflow

```
Step 1 → Paste the Meta Prompt below into Copilot Chat
         (Copilot writes your working prompt)

Step 2 → Copy that working prompt, attach your Excel file,
         and run it in Copilot Chat
```

> **How to attach your file:** In Copilot Chat, type `/` and select the file from OneDrive.
> The training file to use is: `Admin_Copilot_Training_Dataset.xlsx`

---

## The Meta-Prompt Formula

Every meta-prompt follows this structure. You can use it to create your own prompts for any task:

```
Act as a Microsoft Copilot prompt expert.
I am a [YOUR ROLE] at [COMPANY/CONTEXT].
I need to [WHAT YOU WANT TO DO].
My audience is [WHO WILL READ THE OUTPUT].
Write me a detailed, structured Copilot prompt I can use to complete this task.
The prompt should specify: role, task, context, output format, and tone.
```

---

## Exercise 1 — Meeting Documentation
**Your task:** Prepare meeting agendas and summarize meeting discussions
**Dataset sheet to attach:** `Meeting & Agenda Tracker`

### Paste this Meta Prompt into Copilot Chat:

```
Act as a Microsoft Copilot prompt expert.
I am an Admin Executive at Bajaj Finance Limited. I manage meeting schedules and
documentation for multiple departments including Admin, Finance, HR, and IT. I maintain
a Meeting & Agenda Tracker in Excel with fields including: Meeting ID, Meeting Title,
Department, Date, Time, Organizer, Attendees, Agenda Items, Minutes Status, Action Items,
Owner, Due Date, Status, and Priority.

I need to identify all meetings where minutes are pending (Draft Pending or Not Started),
draft structured agendas for high-priority upcoming meetings, and produce a management
brief summarising key decisions and action items from closed meetings.

My audience is HODs and the Admin Head who need a consolidated view of pending
documentation and upcoming meeting priorities.

Write me a detailed, structured Copilot prompt I can use to produce these outputs from
my attached Excel tracker. The prompt should specify format (pending meetings table +
structured agenda with numbered sections + management brief in bullet points), tone
(professional and concise), and what to surface (Draft Pending and Not Started minutes,
Critical and High priority meetings, overdue action items).
```

### What to do next:
1. Copy the prompt Copilot gives you
2. Start a new message in Copilot Chat
3. Attach `Admin_Copilot_Training_Dataset.xlsx` using `/`
4. Paste and run the prompt

---

## Exercise 2 — Internal Communication
**Your task:** Draft announcements, notices, and follow-up coordination messages
**Dataset sheet to attach:** `Internal Communications Log`

### Paste this Meta Prompt into Copilot Chat:

```
Act as a Microsoft Copilot prompt expert.
I am an Admin Manager at Bajaj Finance Limited. I manage all internal communications
including policy notices, announcements, circulars, reminders, memos, and coordination
messages. I maintain an Internal Communications Log in Excel with fields including:
Comm ID, Communication Type, Subject, Sender, Target Audience, Date Sent, Channel,
Status, Response Required, Response Deadline, Response Received, Escalation Flag,
and Remarks.

I need to identify all communications with Escalation Flag = Yes, draft professional
follow-up notices for each escalated item addressed to the relevant audience, and
produce a single consolidated action-pending announcement for all employees covering
all escalated communications.

My audience is All Employees and HODs who need to take specific actions on
pending communications.

Write me a structured Copilot prompt I can use to produce these outputs from my
attached Excel log. The prompt should specify format (escalation summary table +
individual follow-up emails per escalated item + one consolidated all-employee
announcement), tone (firm, professional, and respectful), and what to surface
(Escalation Flag = Yes items, overdue response deadlines, target audience per
communication).
```

### What to do next:
1. Copy the prompt Copilot gives you
2. Start a new message in Copilot Chat
3. Attach `Admin_Copilot_Training_Dataset.xlsx` using `/`
4. Paste and run the prompt

---

## Exercise 3 — Administrative Reporting
**Your task:** Prepare weekly administrative updates for management
**Dataset sheet to attach:** `Admin Weekly Report Tracker`

### Paste this Meta Prompt into Copilot Chat:

```
Act as a Microsoft Copilot prompt expert.
I am an Admin Manager at Bajaj Finance Limited. I prepare weekly and monthly
administrative reports for the VP Admin and COO. I maintain an Admin Weekly Report
Tracker in Excel with fields including: Report ID, Report Name, Reporting Period,
Prepared By, Submitted To, Due Date, Submission Date, Status, Key Highlights,
Issues Flagged, Management Feedback, and Follow-up Required.

I need to analyse this tracker to calculate on-time submission compliance, identify
all late or missing reports, surface escalation items needing follow-up, and produce
a structured weekly management update covering report health, key highlights, and
recommended actions.

My audience is the VP Admin and COO who need a concise, management-ready view of
admin reporting status and open issues.

Write me a structured Copilot prompt I can use to produce this Admin Weekly Report
Summary from my attached Excel tracker. The prompt should specify format (report
submission summary table with compliance % + late submission analysis + escalation
table + key highlights bullets + management recommendations), tone (objective,
analytical, and management-ready), and what to surface (Submitted Late and Not
Submitted reports, Follow-up Required = Yes items, issues flagged with unresolved
management feedback).
```

### What to do next:
1. Copy the prompt Copilot gives you
2. Start a new message in Copilot Chat
3. Attach `Admin_Copilot_Training_Dataset.xlsx` using `/`
4. Paste and run the prompt

---

## Exercise 4 — Document Organization
**Your task:** Summarize internal documents and organize information for easy reference
**Dataset sheet to attach:** `Document Register`

### Paste this Meta Prompt into Copilot Chat:

```
Act as a Microsoft Copilot prompt expert.
I am an Admin Executive at Bajaj Finance Limited. I maintain the organization's
internal document register covering all policies, SOPs, compliance documents,
templates, and registers. The Document Register Excel file includes fields: Doc ID,
Document Title, Category, Owner, Created Date, Last Updated, Version, Location /
Drive Path, Access Level, Review Due, Status, and Summary.

I need to identify all documents currently Under Review and flag any documents whose
review is due within the next 90 days, create a category-wise document summary to
help teams locate documents quickly, and produce a clean quick-reference index sorted
alphabetically by category.

My audience is the Admin Team and HODs who need to locate, act on, and stay current
with internal documents.

Write me a Copilot prompt I can use to produce these outputs from my attached Excel
register. The prompt should specify format (Under Review documents table with action
required + review-due calendar sorted by date + category-wise summary table + quick
reference index: Title | Category | Owner | Location | Access Level), tone (organized,
clear, and actionable), and what to surface (Status = Under Review, Review Due within
90 days, documents with pending sign-offs per Remarks).
```

### What to do next:
1. Copy the prompt Copilot gives you
2. Start a new message in Copilot Chat
3. Attach `Admin_Copilot_Training_Dataset.xlsx` using `/`
4. Paste and run the prompt

---

## Exercise 5 — Task Coordination
**Your task:** Prepare structured updates on ongoing administrative tasks
**Dataset sheet to attach:** `Task Coordination Dashboard`

### Paste this Meta Prompt into Copilot Chat:

```
Act as a Microsoft Copilot prompt expert.
I am an Admin Head at Bajaj Finance Limited. I coordinate all ongoing administrative
tasks across facilities, procurement, vendor management, compliance, events, and
reporting. I maintain a Task Coordination Dashboard in Excel with fields including:
Task ID, Task Description, Category, Assigned To, Assigned By, Start Date, Target
Date, Completion Date, Priority, % Complete, Status, Blockers, Next Action,
and Remarks.

I need to produce a weekly task coordination brief for the VP Admin covering overall
task status, at-risk and overdue tasks, all Critical priority items, a blocker
summary by category, and a prioritised action plan for this week to clear pending
work.

My audience is the VP Admin and Senior Management who need a proactive, solution-
oriented view of admin task health and what is being done to clear blockers.

Write me a Copilot prompt I can use to produce this Task Coordination Brief from my
attached Excel dashboard. The prompt should specify format (task status snapshot
table with counts and % + at-risk and overdue tasks table + Critical priority section
+ blocker summary by category + top 5 weekly action plan with suggested owners),
tone (proactive, solution-oriented, and management-ready), and what to surface
(In Progress and Not Started tasks past or near target date, Priority = Critical
tasks, all non-empty Blocker entries).
```

### What to do next:
1. Copy the prompt Copilot gives you
2. Start a new message in Copilot Chat
3. Attach `Admin_Copilot_Training_Dataset.xlsx` using `/`
4. Paste and run the prompt

---

## If the Output Doesn't Look Right

If the prompt Copilot wrote feels too generic, has the wrong format, or misses something — don't rewrite it from scratch. Use this **correction prompt**:

```
The prompt you wrote is a good start, but I need you to adjust it.
Here is what I want to change:

- [Describe what felt off — e.g., "the format doesn't match what my manager expects"]
- [Describe what's missing — e.g., "it doesn't flag tasks where the blocker has
  no next action assigned"]
- [Describe the tone issue — e.g., "it sounds too casual for a management report"]

Please rewrite the prompt with these corrections.
Keep the same structure (Role / Task / Context / Format / Tone) but fix the parts
I've described.
```

---

## Quick Reference — Dataset Sheets

| Exercise | Sheet to Use | What Copilot Will Analyse |
|---|---|---|
| 1 — Meeting Documentation | Meeting & Agenda Tracker | Minutes Status, Priority, Action Items |
| 2 — Internal Communication | Internal Communications Log | Escalation Flag, Response Deadline |
| 3 — Administrative Reporting | Admin Weekly Report Tracker | Submission Status, Issues Flagged |
| 4 — Document Organization | Document Register | Status, Review Due, Category |
| 5 — Task Coordination | Task Coordination Dashboard | % Complete, Blockers, Priority |

---

## RTCFT — Your Prompt Quality Checklist

Before running any prompt, check it covers all five elements:

| | Element | Ask yourself |
|---|---|---|
| **R** | Role | Does it say who I am and my context at BFL? |
| **T** | Task | Is the task clearly described — what do I want Copilot to produce? |
| **C** | Context | Does it reference my data source and what fields are in it? |
| **F** | Format | Does it specify tables, bullet points, email format, or report sections? |
| **T** | Tone | Is the tone right — professional, concise, management-ready? |

---

*Bajaj Finance Limited | AI Academy — Admin Team | Microsoft Copilot Training Programme*
