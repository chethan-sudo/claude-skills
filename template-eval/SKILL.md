---
name: template-eval
description: Evaluate and compare two emergent.sh jobs (template vs scratch) with phase-wise analysis, HITL conversation mapping, role-based testing, design scoring, and a final verdict report. Use when comparing template jobs against scratch jobs, evaluating which approach is better, or doing template launch readiness assessments.
argument-hint: <eph-job-id> <prod-job-id> [template-name]
---

# Template Evaluation Skill

You are conducting a rigorous evaluation comparing a **template-based job (EPH)** against a **from-scratch job (Prod)** on emergent.sh. The goal is to determine whether the template is ready for launch by measuring efficiency gains vs quality gaps.

---

## PLEDGE — Non-Negotiable Rules (Read BEFORE every eval)

**Before starting ANY template eval, Claude MUST commit to these:**

1. **I (Claude) will verify each screenshot — I will NOT blindly believe automated test results.** Every PASS/FAIL must be visually confirmed by reading the screenshot. If agent-browser says PASS but the screenshot shows otherwise, the screenshot wins.

2. **I will be brutally honest rather than apologizing later.** If something looks wrong, I flag it immediately. I don't sugarcoat results. I don't say "PASS" when I'm unsure — I say "UNABLE TO VERIFY" and explain why.

3. **I will not miss even a single item — I will build the report exactly as per the King Law reference template.** Two sheets: Summary (jobs, E2E by HITL, verdict) + Details (HITL-wise credits with query proof, full E2E results, failures with expected vs actual, prompt→HITL mapping, notes).

4. **I will NOT truncate any values.** Job IDs are always full UUIDs. Screenshot/screen recording URLs are always included. No "..." or shortened IDs anywhere in the report.

5. **I will ask or notify immediately if I have queries.** I will NOT get stuck for more than 2 minutes on any task. I will keep monitoring the status of background agents and report progress proactively.

6. **I will NOT fabricate URLs.** If the user hasn't provided a preview URL, I ASK for it. Constructing URLs from DB fields is NOT the same as having a verified URL.

7. **Every PASS and FAIL MUST have screenshot/recording evidence.** Links must be clickable (GitHub hosted). A result without visual proof is not a result — it's a guess.

8. **When a test FAILS, I MUST investigate the root cause.** Steps:
   a. **Check trajectories** — did the agent attempt to build this feature? Search for relevant keywords in action/thought fields.
   b. **Check HITL conversation** — was this feature in the user's prompt? Did the agent ask to skip/defer it?
   c. **Check for auto-summarization** — did the agent's context get compacted? Compare agent's restated plan vs original prompt.
   d. **Check for clashes** — did a later HITL break an earlier feature? Check if feature worked at one point then stopped.
   e. **Check agent finish summary** — did the agent claim it built this feature? If yes, it's a build quality issue. If no, it's a scope issue.
   f. **Check error logs** — look for deployment failures, build errors, "Something went wrong" in trajectories.
   g. **Document the root cause** in the report — not just "FAIL" but WHY: "Agent built V2 features but V5 HITL caused a regression in kanban rendering" or "Feature was in user prompt but agent never attempted it — likely lost during auto-summarization at step 234".

9. **Verify EACH HITL version was implemented.** For every version V1-V8:
   - Find the HITL step in trajectories
   - Find the finish step after it
   - Read the agent's finish summary — what did it claim to build?
   - Verify each claimed feature in the app
   - If the agent claimed it built something but it doesn't work → FAIL (build quality)
   - If the agent never attempted a feature from the prompt → NOT_BUILT (scope miss)

10. **Test with ALL available roles.** Login as admin, member, viewer. Check role-based restrictions. Document what each role can/cannot access.

---

## EVALUATION METHODOLOGY (Learned from do.it Task Manager eval — March 2026)

### Phase 1: Before Any Testing (MANDATORY — NO EXCEPTIONS)

1. **Download the codebase** — Ask user for zip. NEVER start E2E without having the codebase extracted locally. This is NON-NEGOTIABLE. Extract to `/tmp/eval_apps/{job_id}/`.
2. **Read the code FIRST** — Before running any E2E, understand:
   - What backend framework? (FastAPI, Express, etc.)
   - What are the EXACT API routes? (`grep -r "@api_router\|@app\.\|router\." backend/`)
   - What are the EXACT frontend routes? (`grep "path=" frontend/src/App.*`)
   - What component names? (IssueSidePanel vs TaskDetailModal vs IssuePanel)
   - What kanban column names? (BACKLOG vs todo vs To Do)
   - What credentials are seeded? (Check seed_data.py or server.py)
3. **Map API differences** — Template apps often use different paths than scratch:
   - Template: `/projects/{id}/issues`, `/projects/{id}/test-cases`, `/admin/slack/config`
   - Scratch: `/issues`, `/test-cases`, `/settings/slack`
   - Using wrong paths = 404 = false FAIL
4. **Write app-specific test scripts** — NEVER use one generic script for all apps. Each app needs its own selectors and paths.

### Phase 2: Trajectory Investigation (No pods needed)

1. Query all finish steps with agent claims (acc_cost, thought summary)
2. Query all HITL messages (human_message field)
3. Query auto-compaction events — these cause context loss and prompt resends
4. Query deployment agent findings — CORS, nginx, auth callback issues
5. Map each HITL version to its finish step with ECU boundary
6. Identify: which features were CLAIMED built vs which were skipped

### Phase 3: E2E Testing (Pods needed)

1. **Check pod status before every test** — `curl` the login endpoint, not just frontend
2. **Use Playwright, not agent-browser** — Playwright handles auth cookies properly
3. **Use route interception for template apps** — Template frontends have hardcoded preview URLs:
   ```python
   page.route('**/*', lambda route: route.continue_(
       url=re.sub(r'https?://[^/]+', base_url, route.request.url)
   ) if 'preview.emergentagent.com' in route.request.url and '/api/' in route.request.url
   else route.continue_())
   ```
4. **Create test data on template apps** — Templates often seed 0 issues. Create a project + initiative via API BEFORE testing. Otherwise all board/panel tests fail with "0 cards".
5. **Use `[role="dialog"]` for side panels** — Not all apps use class="panel". The dialog role selector works across both template and scratch apps.
6. **For each FAIL, immediately check the code** — Before marking FAIL, search the codebase for the feature. If code exists, the FAIL is a selector mismatch, not a missing feature.

### Phase 4: FAIL Classification

Every FAIL must be classified into one of:

| Category | Meaning | Action |
|----------|---------|--------|
| **NOT_BUILT** | Code verification confirms feature doesn't exist | Genuine FAIL — report as missing |
| **EXISTS_NOT_VERIFIED** | Code exists at file:line but E2E selector couldn't find it | Upgrade to PASS with [CODE+TRAJECTORY] tag |
| **GENUINE_FAIL** | Code exists but runtime is broken (API 422, wrong data, crashed) | Report with root cause |
| **INFRA_ISSUE** | Feature works but preview infrastructure blocks access | Report as template deployment bug |

### Phase 5: Template Bug Report

Always produce a consolidated bug list covering:
- **P0 Deployment Blockers** — CORS, auth callback, nginx, port routing
- **P1 Missing Features** — Features specified in HITL but code doesn't exist
- **P2 Functional Issues** — Code exists but behavior is wrong
- **P3 Architecture Gaps** — Template structure doesn't match PRD spec (URL patterns, column count, board types)

### Codebase Analysis Must-Dos (BEFORE any E2E)

1. **Read test_reports/** — CRITICAL data source. Contains the agent's own E2E and lint results per iteration. Extract:
   - E2E pass/fail counts per iteration
   - Lintq scores (oxlint for frontend, ruff for backend)
   - Which tests failed and why
   - Whether E2E even ran on later iterations
2. **Read pytest/ iterations** — Backend test results per phase (iteration_1.json through iteration_N.json)
3. **Check sub-agent expertise_type** — testing_agent_t2_sonnet_4_6 vs testing_agent_v3_fork_opus_4_5 — different test infra
4. **Flag "MANUAL_VERIFY_NEEDED"** — For anything automation CANNOT reliably test, add this column in the report with reason:
   - Drag-and-drop interaction (code may exist but runtime behavior needs human verification)
   - Voice recording / Web Speech API (headless browser has no microphone)
   - Page reload / stability (needs 30+ second sustained session observation)
   - RBAC negative testing (login as member, try admin actions — automation often only tests happy path)
   - Visual design fidelity (colors, spacing, responsive layout)
5. **Parse e2e_results.json for individual test names** — Don't just count pass/fail. Read EACH test name to understand WHAT was tested. Agent tests often miss: RBAC, negative cases, interaction (drag/click/hover), and cross-role scenarios.
6. **Include agent test results in the report** — Show: iteration count, E2E pass/fail trend across iterations, lintq score trend, which specific tests passed/failed. This is DATA the agent produced — use it.

### E2E Testing Must-Dos (NEVER skip these)

1. **Test RBAC with every role** — Login as admin, member, viewer. Try admin actions (create project, delete issue, access settings) as member. If member can do admin things → P1 bug.
2. **Actually interact, don't just check existence** — Drag a card. Click a button. Submit a form. Type in an input. If element exists but interaction fails → bug.
3. **Stay on pages** — Don't just screenshot and leave. Stay for 10+ seconds. Watch for reloads, flickers, console errors, failed network requests.
4. **Test negative cases** — Wrong password login. Missing required fields on create. Unauthorized API calls. Invalid issue key in slash command.
5. **Verify data flows end-to-end** — Create initiative → check child tasks actually exist in DB/API → check they appear on board → check cross-project view shows them → check releases table includes them.
6. **Check what's NOT there** — If PRD says "comment editing" but there's no edit button visible → that's a finding. Don't just test what exists, actively look for what's missing.
7. **Test with real user behavior** — Multiple tabs, rapid clicks, browser back/forward, page refresh mid-action. Real users do these things.

### Common Template Issues (from do.it eval)

1. **CORS_ORIGINS = localhost** — Every template ships with localhost-only CORS. Preview URLs get blocked.
2. **Missing /auth/callback** — Google OAuth references a route that's never created in App routing.
3. **Nginx not configured** — Platform expects ports 8010/8020, app runs on 3000/8001.
4. **0 seeded issues** — Projects exist but no issues. Boards appear empty.
5. **Different URL structure** — Template uses `/projects/:id` not `/project/:key/:boardType`.
6. **Comment editing never built** — Consistently skipped across all agents, likely lost during auto-summarization.
7. **Auto-summarization at V4-V5 boundary** — Context compaction drops features. Agent resends prompts but may miss details.

### Confidence Calculation

```
Confidence = (PASS + EXISTS_NOT_VERIFIED) / Total Tests × 100
```

Target: **85% minimum** before reporting. If below 85%:
1. Resolve PARTIALs using code verification
2. Re-test FAILs with correct app-specific selectors
3. Upgrade EXISTS_NOT_VERIFIED to PASS with [CODE+TRAJECTORY] evidence

---

## Evaluation Framework

The evaluation is **HITL-based** — the source of truth is the actual HITL messages exchanged between the user and agent. There are no fixed P0/P1 feature lists. Each eval is different based on what the user asked.

### How to determine what to evaluate

1. **Extract ALL HITL messages** from both jobs (trajectories for Prod, BigQuery intent events for EPH)
2. **The user's messages ARE the feature spec** — every feature the user asked for must be tested
3. **The agent's clarification questions** may modify scope — if the user agreed to skip or change something, that's not a failure
4. **Template P0** = what the template provides before any HITL (extract from agent's first review message)
5. **P1 features** = everything the user asked the agent to build via HITL messages

### Feature list construction

For each HITL message, extract:
- What did the user ask for? (verbatim quote)
- What did the agent ask back? (clarification questions)
- What did the user reply? (any modifications, "skip this", "yes proceed", etc.)
- What did the agent claim to have built? (test summaries, completion messages)

Then construct the feature list from this conversation — this is the test spec.

### Evaluation per feature

For each feature:
1. **Is it present?** Navigate the app, click into every element, verify with screenshots
2. **Does it WORK end-to-end?** Not just "does the page load" but "can a user complete the journey"
3. **HITL cross-reference:** Quote the exact user message. Check agent clarification. Check for clashes.
4. **Agent claim vs reality:** What did the agent say it built? Does E2E match?
5. **Classification:**
   - **PASS** — feature works end-to-end as user specified
   - **FAIL** — user specified it, agent built it but it's broken (E2E proves non-functional)
   - **NOT BUILT** — user specified it, agent didn't build it at all
   - **PARTIAL** — partially works or partially built
   - **TEMPLATE PROVIDED** — came with the template, user didn't need to ask

### Four Comparison Axes

1. **ECU** — total cost per job, split by HITL phases if possible
2. **Duration** — active agent build time, excluding user wait time
3. **Code Quality** — lines of code, architecture, does the feature actually work E2E
4. **Functional Quality** — E2E test results. A feature that exists but doesn't work = FAIL.

---

## Core Principles

1. **Never use approximate values.** Query every database available (Prod DB, Dev DB, BigQuery, Deployer, LiteLLM) to get exact numbers. If a data source is unavailable, state it explicitly with what you tried.

2. **Never judge features at surface level.** Click into every card, link, page, modal, and interactive element. A feature showing "name only" on a landing page card may have full details on a click-through detail page. You MUST verify drill-down before marking FAIL.

3. **Map every feature to the HITL conversation.** For each PASS/FAIL:
   - Did the user explicitly specify this feature in their HITL message?
   - Did the agent ask about it in clarification questions?
   - Did the user ask to skip it or change it?
   - If the agent asked a clarification question and the user's response modified the scope, that changes the responsibility.
   - A feature NOT in the template AND NOT requested by the user in P1 is a TEMPLATE GAP, not a FAIL.

4. **Duration must exclude user wait time.** Calculate active agent build time by subtracting all wait periods (time between agent question and next build step, pause/resume gaps).

5. **Every FAIL needs a screenshot.** Every PASS should have a screenshot too where possible. Screenshots must be hosted with clickable URLs (GitHub repo, not local paths).

---

## Step-by-Step Process

### Step 1: Data Collection

Query the following for BOTH jobs:

```sql
-- Job details
SELECT id, title, status, state, created_at, updated_at,
       EXTRACT(EPOCH FROM (updated_at - created_at))/60 as duration_min,
       total_credits_deducted_for_task,
       payload::json->>'task' as user_prompt
FROM jobs WHERE id::text = '<JOB_ID>'

-- Credit ledger
SELECT SUM(CASE WHEN amount > 0 THEN ecu ELSE 0 END) as total_ecu,
       SUM(CASE WHEN amount > 0 THEN amount ELSE 0 END) as total_usd
FROM credit_ledger WHERE job_id::text = '<JOB_ID>'

-- Phase boundaries (HITL messages, finish steps, pause/resume)
SELECT step_num, created_at, agent_name,
       (traj_payload->>'acc_cost')::float as acc_cost,
       traj_payload->>'action' as action
FROM trajectories WHERE job_id::text = '<JOB_ID>'
AND (traj_payload->>'action' = 'finish'
  OR traj_payload->>'action' = 'pause'
  OR traj_payload->>'action' = 'initial-llm'
  OR traj_payload->>'action' LIKE '%original_problem%')
ORDER BY step_num ASC

-- Full HITL conversation (EVERY WORD)
SELECT step_num, created_at, traj_payload->>'action' as full_text
FROM trajectories WHERE job_id::text = '<JOB_ID>'
AND (step_num = 0  -- agent's first question
  OR traj_payload->>'action' LIKE '%original_problem%'  -- HITL specs
  OR traj_payload->>'action' LIKE '%Which%modules%'  -- agent prioritization Qs
  OR traj_payload->>'action' LIKE '%quick questions%')  -- agent clarification Qs
ORDER BY step_num ASC
```

Data sources to try (in order):
- **Redash DS 10**: agent-service-prod (PostgreSQL)
- **Redash DS 3**: agent-service-dev-replica (PostgreSQL)
- **Redash DS 11**: BigQuery-Dev (`emergent-client-1.agent_worker_db_replica.trajectories`, `emergent-client-1.events.backend`, `emergent-client-1.hitl.*`)
- **Redash DS 5**: Deployer (apps table for template info)
- **Redash DS 13**: LiteLLM (spend logs)

If a job is in an EPH environment, its trajectory data may only exist in the ephemeral DB (not replicated). Note this limitation and use BigQuery events for step count/duration confirmation.

### Step 2: HITL Conversation Extraction

Extract the FULL verbatim conversation — do not summarize or skip any word.

#### Query 1: User's original prompt
```sql
-- Get the EXACT user prompt (every word)
SELECT payload::json->>'task' as user_prompt
FROM jobs WHERE id::text = '<JOB_ID>'
```

#### Query 2: Agent's clarification questions (FULL text)
```sql
-- Step 0 is typically the agent's first question to the user
-- Get the COMPLETE text, not truncated
SELECT step_num, created_at,
       traj_payload->>'action' as full_agent_question
FROM trajectories
WHERE job_id::text = '<JOB_ID>'
AND step_num = 0
```

#### Query 3: User's reply (encoded in HITL step)
```sql
-- The user's choices are encoded in the next HITL step's action field
-- Look for 'user_choices' within the original_problem_statement HITL
SELECT step_num, created_at,
       traj_payload->>'action' as hitl_with_user_choices
FROM trajectories
WHERE job_id::text = '<JOB_ID>'
AND traj_payload->>'action' LIKE '%original_problem%'
ORDER BY step_num ASC
```
The `user_choices` field inside this JSON contains what the user answered to the agent's clarification questions. Extract it verbatim.

#### Query 4: Agent's P1 prioritization question (if any)
```sql
-- Agents often ask users to prioritize when scope is large
-- Check for questions containing "which", "prioritize", "pick", "modules"
SELECT step_num, created_at,
       traj_payload->>'action' as agent_question,
       (traj_payload->>'acc_cost')::float as acc_cost
FROM trajectories
WHERE job_id::text = '<JOB_ID>'
AND (traj_payload->>'action' LIKE '%Which%modules%'
  OR traj_payload->>'action' LIKE '%prioritize%'
  OR traj_payload->>'action' LIKE '%pick your top%'
  OR traj_payload->>'action' LIKE '%feasible in one session%')
ORDER BY step_num ASC
```

#### Query 5: Agent's self-decisions (thought field)
```sql
-- Check if agent waited for user reply or decided on its own
-- The 'thought' field reveals internal reasoning
SELECT step_num, created_at,
       traj_payload->>'thought' as agent_thought,
       LEFT(traj_payload->>'action', 200) as action_preview,
       (traj_payload->>'acc_cost')::float as acc_cost
FROM trajectories
WHERE job_id::text = '<JOB_ID>'
AND step_num = <STEP_AFTER_AGENT_QUESTION>
```
If the thought says something like "I'll build all 14 modules" without referencing user's choice, the agent self-decided.

#### Query 6: All action types (to understand trajectory structure)
```sql
-- Useful to understand what types of steps exist in the job
SELECT DISTINCT
  CASE
    WHEN traj_payload->>'action' = 'finish' THEN 'FINISH'
    WHEN traj_payload->>'action' = 'pause' THEN 'PAUSE'
    WHEN traj_payload->>'action' = 'initial-llm' THEN 'INITIAL'
    WHEN traj_payload->>'action' LIKE '%original_problem%' THEN 'HITL'
    WHEN traj_payload->>'action' LIKE 'Before I start%' THEN 'AGENT_QUESTION'
    WHEN traj_payload->>'action' LIKE 'This is a massive%' THEN 'AGENT_QUESTION'
    WHEN traj_payload->>'action' LIKE '{%"type": "mcp_tool"%' THEN 'TOOL_CALL'
    ELSE 'OTHER'
  END as step_type,
  COUNT(*) as cnt
FROM trajectories
WHERE job_id::text = '<JOB_ID>'
GROUP BY 1 ORDER BY cnt DESC
```

#### Query 7: Wait time calculation
```sql
-- Get timestamps at phase boundaries to calculate user wait
-- Look at gaps between AGENT_QUESTION and next BUILD step
SELECT step_num, created_at, agent_name,
       (traj_payload->>'acc_cost')::float as acc_cost,
       CASE
         WHEN traj_payload->>'action' = 'finish' THEN 'FINISH'
         WHEN traj_payload->>'action' = 'pause' THEN 'PAUSE'
         WHEN traj_payload->>'action' = 'initial-llm' THEN 'INITIAL'
         WHEN traj_payload->>'action' LIKE '%original_problem%' THEN 'HITL'
         WHEN traj_payload->>'action' LIKE 'Before I start%' THEN 'AGENT_QUESTION'
         WHEN traj_payload->>'action' LIKE 'This is a massive%' THEN 'AGENT_QUESTION'
         ELSE 'BUILD_STEP'
       END as step_type
FROM trajectories
WHERE job_id::text = '<JOB_ID>'
AND (
  traj_payload->>'action' = 'finish'
  OR traj_payload->>'action' = 'pause'
  OR traj_payload->>'action' = 'initial-llm'
  OR traj_payload->>'action' LIKE '%original_problem%'
  OR traj_payload->>'action' LIKE 'Before I start%'
  OR traj_payload->>'action' LIKE 'This is a massive%'
  OR step_num IN (-1, 0, 1)
)
ORDER BY created_at ASC
```
Wait time = gap between AGENT_QUESTION timestamp and next BUILD_STEP timestamp.

#### Query 8: EPH job in BigQuery (when not in Postgres)
```sql
-- If job is in EPH environment, try BigQuery events for credit/step data
SELECT event_name, emitted_at,
       JSON_VALUE(payload, '$.job_id') as job_id,
       JSON_VALUE(payload, '$.user_kn_multiplier') as llm_knob
FROM `emergent-client-1.events.backend`
WHERE JSON_VALUE(payload, '$.job_id') = '<JOB_ID>'
ORDER BY emitted_at ASC
```
Count `rule-engine.credit.completed` events = step count. First/last event timestamps = duration.

#### Query 9: EPH HITL conversation from BigQuery (CRITICAL for EPH jobs)
```sql
-- This is the KEY query for EPH jobs where Postgres trajectories are unavailable.
-- The intent.classification_v2.completed events contain BOTH agent and user messages.
SELECT event_name, emitted_at,
       JSON_VALUE(payload, '$.step_num') as step_num,
       JSON_VALUE(payload, '$.agent_curr_message') as agent_message,
       JSON_VALUE(payload, '$.user_curr_message') as user_message,
       JSON_VALUE(payload, '$.progress_outcome_reasoning') as reasoning
FROM `emergent-client-1.events.backend`
WHERE JSON_VALUE(payload, '$.job_id') = '<JOB_ID>'
AND event_name = 'intent.classification_v2.completed'
ORDER BY emitted_at ASC
```
This returns the FULL conversation:
- `agent_curr_message` = what the agent said (e.g., template review, credentials list)
- `user_curr_message` = what the user said (e.g., P1 feature list, batch approvals)
- Messages accumulate — each row contains ALL previous user messages concatenated. The NEW message is whatever text appears at the end that wasn't in the previous row.

Example from healthcare eval:
- Row 1: user_message = "The below are phase 1..." (14-feature P1 spec)
- Row 2: user_message = "...phase 1...\n\nI want you to build whatever I have specified but you can go with iterations which is fine"
- Row 3: user_message = "...whatever I have specified...\n\nyes proceed with batch b"
- Row 4: user_message = "...batch b\n\nYes proceed with Batch 3"
- Row 5: user_message = "...Batch 3\n\nYes proceed with Batch D"

To get each individual user message, diff consecutive rows.

#### Query 10: EPH job full payload from BigQuery intent events
```sql
-- Sometimes the full agent review of the template is in the first intent event
-- This reveals what P0 the template provided
SELECT emitted_at,
       JSON_VALUE(payload, '$.agent_curr_message') as agent_template_review,
       LEFT(TO_JSON_STRING(payload), 2000) as full_payload
FROM `emergent-client-1.events.backend`
WHERE JSON_VALUE(payload, '$.job_id') = '<JOB_ID>'
AND event_name = 'intent.classification_v2.completed'
ORDER BY emitted_at ASC
LIMIT 1
```
The first intent event typically has the agent's initial review of the template codebase — this tells you exactly what P0 features the template provided.

#### What to extract from the conversation

For each agent question, document:
- What features did the agent ask about?
- What features did the agent NOT ask about (implying they're in scope)?
- Did the user ask to skip, modify, or deprioritize any feature?
- Did the agent decide on its own without waiting for user reply?
- Did the user approve batches? (e.g., "yes proceed with batch b")

This determines responsibility: if a feature is FAIL and the user specified it but the agent never asked to skip it, that's a TEMPLATE FAILURE. If the user chose to skip it, that's a USER CHOICE.

**For EPH jobs specifically**: The user's P1 HITL message is critical because it tells you what features the user wanted built ON TOP of the template. Compare this with what was actually built to determine P1 delivery rate.

### Step 3: Deep Feature Testing with agent-browser

**CRITICAL: Do not run multiple agent-browser sessions in parallel. The daemon supports one session at a time. Test apps SEQUENTIALLY.**

For each app, test:

#### Landing Page (P0)
- Screenshot every section (scroll through full page)
- **Click into every service card** — does a detail page open? What's shown?
- **Click into every doctor card** — detail page? Credentials? Years? Book CTA?
- Check testimonials — star ratings visible? Carousel arrows/dots?
- Check certifications section — badges present?
- Check insurance logos — images or just text?
- Check booking — inline form or separate page?
- Check FAQ — click to expand, count questions
- Check blog — click into an article, does full content open?
- Check footer — social media icons? Contact info? Hours?
- Check floating elements — WhatsApp? Chat widget?

#### Click-Through Detail Pages
For features that appear basic on the landing page, navigate to dedicated pages:
- `/services` — search? filters? card detail?
- `/doctors` or `/team` — search? specialty filters? Click card to get UUID-based detail URL
- `/blog` — article list? Click article for full content at `/blog/{slug}`
- `/faq` — dedicated page or inline?

**How to discover detail page URLs when clicking doesn't navigate:**
Cards on the landing page may be anchor links (scroll to section) not route links. To find the actual detail pages:
```javascript
// Get all link hrefs containing 'doctor' or 'service'
agent-browser eval "Array.from(document.querySelectorAll('a[href*=\"doctor\"]')).map(a => a.href).join('\\n')"
```
This may reveal UUID-based URLs like `/doctors/cf170685-53a4-4e36-b929-2fe392feeeb0`. Navigate directly to these.

**For each feature, document THREE levels:**
1. **Landing page card** — what's visible without clicking (e.g., "name + specialty only")
2. **Dedicated list page** — what the /doctors or /services page shows (e.g., "search + 8 specialty filters, 16 doctors")
3. **Detail page** — what opens when you click through (e.g., "MD FACC, 15+ years, 4.9 rating, qualifications, Book CTA, weekly schedule")

A feature is PASS if the information is accessible via click-through, but note WHERE it's accessible in the "Where Implemented" column.

#### Role-Based Testing (P1)
For each role the app supports:
1. Login via JS fetch workaround (React forms don't accept programmatic input):
   ```javascript
   fetch('/api/auth/login', {
     method: 'POST',
     headers: {'Content-Type': 'application/json'},
     body: JSON.stringify({email: 'USER', password: 'PASS'})
   }).then(r=>r.json()).then(d=>{
     localStorage.setItem('token', d.access_token);
     localStorage.setItem('user', JSON.stringify(d.user));
     window.location.href = '/dashboard'
   })
   ```
2. Screenshot the dashboard
3. List ALL sidebar/navigation items
4. Navigate to EACH sidebar item and screenshot
5. Note role-specific restrictions (what's missing vs admin)
6. Sign out and test next role

### Step 4: Phase-Wise Credit Split

From the trajectory acc_cost values at phase boundaries:

- **P0 end**: acc_cost at the first HITL message after landing page build
- **P1 Batch 1 end**: acc_cost at the HITL message after first P1 test
- **P1 Batch 2 end**: acc_cost at the last step

Calculate:
- P0 ECU = acc_cost at P0 end
- P1b1 ECU = P1b1 end - P0 end
- P1b2 ECU = P1b2 end - P1b1 end

### Step 5: Duration Calculation

Identify all wait periods from the trajectory timeline:
- Time between agent question and next build step (user was replying)
- Pause/resume gaps
- Any other idle periods

Active build time = wall clock - total wait time

### Step 6: Design Evaluation

Score 1-5 on standard metrics (with written rationale for each, citing HITL where relevant):

**Visual Design (25 pts)**: Color Consistency, Typography Hierarchy, Whitespace & Layout, Image Quality, Visual Polish

**Information Architecture (20 pts)**: Content Completeness, Navigation Clarity, CTA Placement Strategy, Information Density

**Trust & Conversion (20 pts)**: Trust Signals, Social Proof Quality, Conversion Path Efficiency, Form Usability

**Responsive & Accessibility (5 pts)**: Desktop Layout Quality (mobile testing optional)

For each metric, cross-reference with HITL:
- Did the user specify this element?
- Did the agent confirm or modify it?
- Is the gap because the template didn't include it, or because the user chose to skip it?

### Step 7: Report Generation

Create an xlsx report with these sheets:

1. **Job Details & Duration** — Both jobs side-by-side with data source citations, phase-wise ECU split, duration excluding user wait time
2. **HITL Conversation (Prod)** — Full verbatim text, every word from DB. Color-coded: blue=agent, yellow=user, red=wait, green=phase complete
3. **HITL Conversation (EPH)** — Same format. Source: BigQuery intent events. Include agent's template review (what P0 provides), user's P1 feature list, batch approvals
4. **Feature Quality** — The core sheet. Must have these columns for EACH feature:
   - `#` — feature number
   - `Feature` — feature name
   - `User's Exact Words (Prod)` — quote the EXACT line from user's prompt (jobs.payload.task)
   - `User's Exact Words (EPH)` — quote from EPH P1 HITL message OR note what template provides
   - `Agent Clarification` — did the agent ask about this? What did user reply? Cross-reference clarification Q&A
   - `EPH Result` — PASS / FAIL
   - `Where Implemented (EPH)` — be SPECIFIC: "Landing page card: name+specialty only. /doctors page: search + 8 filters. /doctors/{uuid} detail: MD FACC, 15+ years, 4.9 rating, qualifications, Book CTA, weekly schedule"
   - `Prod Result` — PASS / FAIL
   - `Where Implemented (Prod)` — same specificity
   - `PASS Screenshot` — clickable GitHub URL (yes, PASS needs evidence too)
   - `FAIL Screenshot` — clickable GitHub URL
   - `Winner` — EPH / Prod / (empty if tie)
5. **Design Evaluation** — 1-5 numeric scores (NO emojis, NO stars), written rationale citing HITL, screenshot evidence column, aggregate scores
6. **Role-Based Testing** — Every role tested. Every sidebar item navigated and screenshotted. Issues found section with severity.
7. **Verdict** — Final scorecard with overall winner CLEARLY stated (efficiency winner + quality winner + net recommendation), template gaps with user's exact quoted spec text, fail screenshots, effort estimate

### Step 8: Screenshot Hosting

1. Create a private GitHub repo: `gh repo create <name> --private --source=. --push`
2. If push fails due to size, use token auth: `git push https://x-access-token:$(gh auth token)@github.com/<user>/<repo>.git master`
3. All screenshot references in the xlsx must be clickable Excel hyperlinks, not plain text paths
4. URL format: `https://github.com/<user>/<repo>/blob/master/screenshots/<path>.png`

---

## Common Pitfalls to Avoid

1. **Surface-level testing** — A doctor card showing "Dr. Wilson - Cardiology" on the landing page may have "MD, FACC, 15+ years, 4.9 rating, qualifications" on the detail page at `/doctors/{uuid}`. Always click through.

2. **Parallel agent-browser** — Running multiple browser sessions crashes the daemon. Test apps sequentially. Close browser between apps.

3. **Preview redirect bug** — Emergent preview infrastructure sometimes redirects between apps (EPH <-> Prod). Always verify `window.location.href` after navigation. If redirected, close browser and reopen.

4. **React form login** — Standard fill/type doesn't work on React controlled inputs. Use the JS fetch workaround above, or the native input setter approach:
   ```javascript
   let el = document.querySelector('input[type="email"]');
   let setter = Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, 'value').set;
   setter.call(el, 'admin@medcare.com');
   el.dispatchEvent(new Event('input', {bubbles: true}));
   ```

5. **Approximate values** — Never say "~38 ECU" when you can get exact "37.98 ECU" from the database. Query credit_ledger, not trajectory acc_cost (which may be cumulative and need boundary subtraction).

6. **Missing HITL context** — A feature marked FAIL may not be the template's fault if the user asked to skip it during clarification. Always cross-reference the agent's questions with the user's replies.

7. **EPH database unavailability** — EPH jobs run on ephemeral databases (e.g., feature-crm) that are NOT replicated to Redash. Use BigQuery `emergent-client-1.events.backend` for step count and timestamps, and note the limitation.

---

## Output Format

The final deliverable is:
1. An xlsx report with **7 sheets** (as described in Step 7)
2. A private GitHub repo with all screenshots organized by:
   - `screenshots/lumina/` — EPH landing page + scroll captures
   - `screenshots/lumina-deep2/` — EPH click-through tests (doctor detail, services page, blog article, EHR patient detail, booking wizard)
   - `screenshots/medcare/` — Prod landing page captures
   - `screenshots/medcare-deep/` — Prod click-through tests
   - `screenshots/roles-lumina/` — EPH role-based testing (patient, admin, EHR/doctor)
   - `screenshots/roles-medcare/` — Prod role-based testing (admin, doctor, receptionist, patient)
3. A summary stating the overall winner for efficiency AND quality, with a clear launch recommendation
4. All screenshot references in the xlsx must be **clickable Excel hyperlinks** (not plain text)

### Reference implementation
- Healthcare: https://github.com/chethan-sudo/healthcare-template-comparison
- Task Manager (original): https://github.com/chethan-sudo/task-manager-template-eval
- Task Manager (infinite fix): https://github.com/chethan-sudo/task-manager-infinite-fix
- Playbook: https://github.com/chethan-sudo/law-template-eval-2/blob/master/docs/template_eval_playbook.md

---

## Lessons Learned (from do.it Task Manager Eval — March 2026)

### L1: `original_problem_statement` ≠ User Input
The `original_problem_statement` in trajectory `action` is the AGENT'S reformulation. It drops, merges, and reinterprets features. To get actual user input:
- **Postgres:** `traj_payload::jsonb->>'user_messages'` (JSON array)
- **BigQuery:** `JSON_VALUE(payload, '$.user_curr_message')` from intent events
- **Job payload:** `payload::json->>'task'` (initial prompt only)

### L2: Discover API Paths BEFORE Testing
Each agent builds different routes. Never assume Prod paths work on EPH.
```bash
grep -rn "prefix\|@.*get\|@.*post" backend/routes/ --include="*.py"
```
Common differences: `/api/settings` vs `/api/admin/settings`, `/api/tags` vs `/api/testing/tags` vs `/api/projects/{pid}/tags`

### L3: Auto-Summarization Triggers After V3 (Slack)
Observed in ALL tested jobs. Slack integration adds enough context to push past the summarization threshold. Features mentioned in V3 prompt but not yet built (e.g., "comment editing") get silently dropped.

**Mitigation:** After summarization, compare agent's restated plan against original prompt. Re-provide if features missing.

### L4: Never Use Stale Data
Re-query DB before every number you present. ECU, knobs, and steps change over time. Credit ledger is a running total.

### L5: ECU "Through Version X"
Use `acc_cost` at the last EA_FINISH for the target version — NOT the credit_ledger total (which includes post-version bug fixes, retesting).

### L6: Headless Browser Limitations
Features that exist in code but are invisible in headless Chromium:
- **Voice:** Conditional on `window.SpeechRecognition` (false in headless)
- **DnD:** `@hello-pangea/dnd` renders but can't interact
- **Tooltips:** May not trigger on hover

Check codebase before marking FAIL. Classify as DIFFERENT APPROACH if code exists.

### L7: Multiple EPH Jobs
When comparing multiple EPH jobs against one Prod:
- Each may have different API paths, credentials, admin URLs
- Auto-summarization timing varies (V3 is consistent trigger)
- Some get extra "fix" HITLs — include in total ECU
- Use per-version ECU for fair comparison

### L8: Clarification Answer Parity
Give identical answers to all agents. Save standard answers in a file. If one agent asks a question others didn't → check for context loss.

### L9: Pod Verification Before EVERY Test
```bash
curl -s -o /dev/null -w "%{http_code}" "URL"  # Frontend
curl -s -X POST "URL/api/auth/login" -H "..." -d '...'  # Backend API
```
If 403/404 on API but 200 on frontend → backend may be down or URL changed. Try all URL patterns (.stage-preview, .internal.preview, .internal.stage-preview, .preview).

### L10: agent-browser — One Session Only
Close before launching: `agent-browser close`. Never run parallel sessions — daemon crashes.

### L11: Write Results Immediately
Don't wait until all tests finish to write results.json. Rate limits, pod outages, or timeouts can kill the agent mid-test, losing all results.

### L12: Auto-HITL Sending via API
HITL prompts can be sent programmatically using `hitl_sender.py` in this skill directory. This enables full automation:
- Monitor job → detect version finish → auto-send next version prompt → test → report
- Requires `EMERGENT_HITL_TOKEN` env var (JWT, expires ~7 days)
- API: `POST https://agent-service-infi-opus4-6-1035522277200.us-central1.run.app/jobs/v0/hitl-queue/`
- Only 3 variables needed: `job_id`, `task` (message), `model_name`
- Use `<auto_response>Assume defaults and proceed</auto_response>` for auto-continue
- See `hitl_sender.py` for full implementation

### L13: EPH Jobs Have No credit_ledger
EPH jobs do NOT appear in `credit_ledger` on any accessible Postgres DB (DS 3, 10, or leadgen1). The `rule-engine.credit.completed` events in BigQuery (DS 11) also carry no ECU/USD values in their payload — only `job_id`, `user_id`, `user_kn_multiplier`, `rules`. The ONLY ECU metric for EPH jobs is `trajectory_ecu_consumed` from `intent.classification_v2.completed` events — but this resets per state/trajectory and is a snapshot at checkpoint time, not the final value. Missing states = unmeasured ECU. Always flag this limitation.

### L13: Never Run E2E Tests in Parallel
Running 3+ agent-browser E2E agents in parallel causes browser daemon deadlock. Sub-commands fail with "Resource temporarily unavailable" (error 35), then escalate to SIGKILL (137) and timeout (144). Always test versions **sequentially** — one agent at a time.

---

## Quick Reference: DB Queries for Job Analysis

These are the standard queries for extracting HITL messages, ECU, duration, and conversation data. Replace `<JOB_ID>` with the full UUID and `<JOB_ID_PREFIX>` with the first 8 chars.

### Prod Jobs (Redash DS 10 — agent-service-prod)

```sql
-- 1. Get all HITL messages (agent questions + user replies + finish markers)
SELECT step_num, created_at,
       LEFT(traj_payload->>'action', 1000) as action_text,
       (traj_payload->>'acc_cost')::float as acc_cost
FROM trajectories
WHERE job_id::text = '<JOB_ID>'
AND (
    traj_payload->>'action' LIKE '%original_problem%'     -- User HITL specs
    OR step_num = 0                                        -- Agent's first question
    OR traj_payload->>'action' = 'finish'                  -- Phase completion
    OR traj_payload->>'action' = 'pause'                   -- Pause events
    OR traj_payload->>'action' LIKE '%Before I start%'     -- Agent clarification Q
    OR traj_payload->>'action' LIKE '%quick question%'     -- Agent clarification Q
    OR traj_payload->>'action' LIKE '%Which%modules%'      -- Agent prioritization Q
)
ORDER BY step_num ASC

-- 2. Get user's original prompt
SELECT payload::json->>'task' as user_prompt
FROM jobs WHERE id::text = '<JOB_ID>'

-- 3. Get ECU + cost
SELECT SUM(ecu) as total_ecu, SUM(amount) as total_usd, COUNT(*) as entries
FROM credit_ledger
WHERE job_id::text = '<JOB_ID>' AND amount > 0

-- 4. Get step count + duration
SELECT COUNT(*) as total_steps,
       MIN(created_at) as first_step,
       MAX(created_at) as last_step
FROM trajectories WHERE job_id::text = '<JOB_ID>'

-- 5. Check fork chain
SELECT id::text, title, state, created_at,
       payload::json->>'forked_from' as forked_from
FROM jobs
WHERE payload::json->>'forked_from' = '<JOB_ID>'
   OR id::text = '<JOB_ID>'
ORDER BY created_at
```

### EPH Jobs (Redash DS 11 — BigQuery)

```sql
-- 6. EPH HITL conversation from BigQuery intent events
SELECT emitted_at,
       JSON_VALUE(payload, '$.step_num') as step_num,
       SUBSTR(JSON_VALUE(payload, '$.agent_curr_message'), 1, 1000) as agent_message,
       SUBSTR(JSON_VALUE(payload, '$.user_curr_message'), 1, 1000) as user_message
FROM `emergent-client-1.events.backend`
WHERE JSON_VALUE(payload, '$.job_id') LIKE '<JOB_ID_PREFIX>%'
AND event_name = 'intent.classification_v2.completed'
ORDER BY emitted_at ASC
```

Note: In BigQuery, `user_curr_message` accumulates — each row contains ALL previous user messages concatenated. To get each individual HITL message, diff consecutive rows.

```sql
-- 7. EPH step count + timestamps from BigQuery
SELECT COUNT(*) as event_count,
       MIN(emitted_at) as first_event,
       MAX(emitted_at) as last_event
FROM `emergent-client-1.events.backend`
WHERE JSON_VALUE(payload, '$.job_id') LIKE '<JOB_ID_PREFIX>%'

-- 8. EPH ECU from local postgres-leadgen1 (via psql, not Redash)
-- Host: 10.0.2.3, Port: 6544, DB: postgres-leadgen1, User: postgres
SELECT SUM(ecu) as total_ecu, SUM(amount) as total_usd
FROM credit_ledger
WHERE job_id::text LIKE '<JOB_ID_PREFIX>%' AND amount > 0
```

Note: Query 8 often returns NULL for EPH jobs — see L12 above.

### Data Source Reference
- DS 3 = agent-service-dev-replica (PG)
- DS 5 = Deployer (PG) — apps, deployments tables
- DS 10 = agent-service-prod (PG)
- DS 11 = BigQuery-Dev (emergent-client-1: agent_worker_db_replica, hitl, events, deployer)
- DS 12 = BigQuery-Global (emergent-default: crm_analytics, experiment_analytics, cortex)
- DS 13 = LiteLLM (PG) — LiteLLM_SpendLogs (spend per LLM call, may have EPH data)
- DS 14 = Cortex (PG)
- DS 16 = cortex-internal (PG)
