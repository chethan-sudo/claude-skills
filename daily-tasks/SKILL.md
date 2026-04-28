# Daily Tasks

Use when the user asks for their daily tasks, today's work, or wants to update their QA task sheet.

## What it does

Pulls today's tasks assigned to Chethan Bhat from:
1. Slack channel #retention-pod (C0AGFCPSCA2) — the daily plan posted by do.it bot
2. Groups them by status (Go Live Today, In QA, In Dev, Live on Prod, Other)

## How to run

1. Read the latest messages from Slack channel `C0AGFCPSCA2` (limit 15)
2. Find the "Today's Plan" message from the do.it bot
3. Extract all tickets tagged to `<@U0ABABML51A|Chethan Bhat>`
4. Format as:

```
Today's Tasks — Chethan Bhat
Date: <today's date>

Go Live Today:
- <task description> — <do.it link>

In QA:
- <task description> — <do.it link>

Live on Prod:
- <task description> — <do.it link>

Copy-paste for QA Task Update sheet:
<all tasks in one block with do.it links, ready to paste into the Google Sheet cell>
```

## User details
- Slack user ID: U0ABABML51A
- Name: Chethan Bhat
- Slack channel: C0AGFCPSCA2 (#retention-pod)
- Sheet: QA Task Update (row 8)
