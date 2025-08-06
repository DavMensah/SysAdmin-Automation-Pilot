# SysAdmin-Automation-Pilot
Reduce manual system admin workload by automating user lifecycle management, common IT requests, and low-level device tasks using AI and automation tools across your existing stack.


# 📂 System Admin Automation Pilot — Workflow Logic Docs

Each task includes:

* Goal
* Trigger
* Logic Steps
* Tools/Integrations
* Notes
* Resource Links

---

## 🔁 1. Automated Offboarding Workflow

### 🎯 Goal

Fully automate offboarding when a user is deactivated in OneLogin or Google Workspace.

### ⚙️ Trigger

* User status = "suspended" or "deleted" in OneLogin or Google Workspace.

### 🔄 Logic

```yaml
1. Detect deactivated user from OneLogin (via webhook or scheduled poll).
2. Trigger BetterCloud or API workflow.
3. Actions:
   - Revoke Zoom license
   - Remove from all Slack channels & deactivate user
   - Transfer Box ownership of files to manager
   - Lock or wipe Jamf-managed device
   - Remove from Google Workspace groups
4. Log activity to central audit sheet or send Slack confirmation to IT.
```

### 🛠️ Tools

* BetterCloud (recommended)
* OneLogin API: [https://developers.onelogin.com/api-docs/1/users](https://developers.onelogin.com/api-docs/1/users)
* Slack API: [https://api.slack.com/methods/users.admin.setInactive](https://api.slack.com/methods/users.admin.setInactive)
* Box API: [https://developer.box.com/guides/users/user-delete/](https://developer.box.com/guides/users/user-delete/)
* Jamf API: [https://developer.jamf.com](https://developer.jamf.com)
* Google Admin SDK: [https://developers.google.com/admin-sdk/directory](https://developers.google.com/admin-sdk/directory)

---

## 🤖 2. AI-Powered Slack IT Assistant

### 🎯 Goal

Resolve common IT issues inside Slack via GPT-powered assistant.

### ⚙️ Trigger

* User posts a message in IT support Slack channel or DMs bot.

### 🔄 Logic

```yaml
1. Parse user request using GPT-4o (e.g. "I need access to Box folder X").
2. Classify request (e.g. reset password, grant access, check device status).
3. If routine:
   - Trigger integration (e.g. send Box invite, email reset link, Jamf lookup).
   - Respond with confirmation or action status.
4. If complex:
   - Auto-create ticket (e.g. in Jira, Asana).
   - Summarize user message and forward to human IT support.
```

### 🛠️ Tools

* Moveworks or Aisera (commercial)
* Custom GPT bot using Slack API + OpenAI
* Slack Events API: [https://api.slack.com/apis/connections/events-api](https://api.slack.com/apis/connections/events-api)
* OpenAI SDK: [https://platform.openai.com/docs](https://platform.openai.com/docs)

---

## 📅 3. Device Return Scheduler

### 🎯 Goal

Schedule device return after offboarding, with Google Calendar invite and confirmation.

### ⚙️ Trigger

* Same offboarding event (user flagged for deactivation).

### 🔄 Logic

```yaml
1. Detect offboarding event (see Workflow 1).
2. Query Jamf API for user’s device details.
3. Create Google Calendar event:
   - Title: "[User] Device Return Appointment"
   - Location: HQ or shipping instructions
   - Attendees: user, IT staff
4. Email event invite + return label (optional).
```

### 🛠️ Tools

* Zapier + Google Calendar + Gmail
* Jamf API
* Google Calendar API: [https://developers.google.com/calendar/api](https://developers.google.com/calendar/api)
* Gmail API: [https://developers.google.com/gmail/api](https://developers.google.com/gmail/api)

---

## 🧠 4. GPT-Powered Admin Log Summarizer

### 🎯 Goal

Summarize logs from OneLogin, Jamf, and Box using GPT and send weekly report.

### ⚙️ Trigger

* Weekly scheduled script (cron job or serverless function).

### 🔄 Logic

```yaml
1. Pull logs via APIs:
   - Login failures from OneLogin
   - Device alerts from Jamf
   - Public file shares from Box
2. Clean and aggregate data into prompt-friendly format.
3. Feed to GPT-4o with system prompt:
   "Summarize key security and usage events from these logs."
4. Output summary → email, Slack, or log archive.
```

### 🛠️ Tools

* Python + OpenAI SDK
* Scheduled via cron, GitHub Actions, or AWS Lambda
* APIs:

  * OneLogin Events: [https://developers.onelogin.com/api-docs/1/events](https://developers.onelogin.com/api-docs/1/events)
  * Jamf Pro Logs: [https://developer.jamf.com/apis](https://developer.jamf.com/apis)
  * Box Activity: [https://developer.box.com/guides/tracking-user-activity/events/](https://developer.box.com/guides/tracking-user-activity/events/)

---

## 📉 5. License Usage Monitor (Zoom, Box)

### 🎯 Goal

Flag unused licenses to optimize costs.

### ⚙️ Trigger

* Scheduled report weekly (via Zapier or custom script).

### 🔄 Logic

```yaml
1. Query Zoom API for meeting activity in last 30 days.
2. Query Box API for file access activity in last 30 days.
3. Filter users with 0–low activity.
4. Generate list of candidates to downgrade or remove.
5. Send to IT Slack or Google Sheet.
```

### 🛠️ Tools

* Zapier / Google Apps Script
* Zoom API: [https://marketplace.zoom.us/docs/api-reference/](https://marketplace.zoom.us/docs/api-reference/)
* Box API (user activity): [https://developer.box.com/reference/resources/events/](https://developer.box.com/reference/resources/events/)

---

## 📁 Repo Folder Structure Suggestion

```plaintext
/automation-strategy/
├── README.md
├── workflows/
│   ├── 01_offboarding.md
│   ├── 02_ai_slack_assistant.md
│   ├── 03_device_return.md
│   ├── 04_log_summary.md
│   └── 05_license_monitor.md
├── scripts/
│   └── log_summarizer.py
├── gpt/
│   └── prompts/
│       └── log_summary_prompt.txt
└── docs/
    └── tools.md
```

