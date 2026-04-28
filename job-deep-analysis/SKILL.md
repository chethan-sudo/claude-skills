---
name: job-deep-analysis
description: "Deep analysis of any Emergent agent job. Generates interactive HTML report with 10 charts, dark/light mode, query buttons, error tracking, cumulative cost curve. ONE command. Trigger on 'analyze job', 'deep analysis', 'job report', or job_id + analysis intent."
user-invocable: true
argument-hint: "<job_id> [prod|eph]"
allowed-tools: "Bash"
---

# Job Deep Analysis

**ONE COMMAND. ZERO MCP CALLS. ZERO INLINE HTML.**

## Usage

```bash
cd ~/.claude/skills/job-deep-analysis/scripts && python3 job_report.py <JOB_ID> prod
```

That's it. The script:
1. Calls Redash API directly (13 parallel queries)
2. Builds structured JSON at `/tmp/jda-<ID>.json`
3. Generates interactive HTML at `~/tasks/job-reports/job-<ID>.html`
4. Prints key findings + file path

## Input
- **job_id** — REQUIRED. Ask if not provided.
- **environment** — `prod` (default) or `eph`. Ask if unclear.

## What the report includes
- KPI cards (duration, steps, ECU, tokens, budget %, HITL, sub-agents, errors)
- 4 tabs: Details | Charts & Analytics | HITL | Tools
- 10 Chart.js charts including cumulative cost line chart and per-HITL-window costs
- Expandable sections with "Show Query" buttons (exact SQL used)
- Dark/light mode toggle
- Error tracking section
- Knob/experiment analysis
- Parent job data (if fork)

## After running
Tell user: `open ~/tasks/job-reports/job-<ID_SHORT>.html`

## If script fails
- Check `pip3 install requests` is available
- For EPH: not yet supported in script, use manual Redash MCP queries
