## Section 7: Deal Prioritization & Pipeline Management

### Overview

```
┌─────────────────────────────────────────────────────────────────┐
│              DEAL PRIORITIZATION & PIPELINE MANAGEMENT           │
├─────────────────────────────────────────────────────────────────┤
│  ALWAYS (works standalone)                                       │
│  ✓ Daily briefing from user-provided meetings and deals         │
│  ✓ RICE-scored deal prioritization for pipeline focus           │
│  ✓ Suggested top-3 actions for the day                          │
│  ✓ End-of-day summary mode                                      │
│  ✓ Quick brief mode (< 2 minutes)                               │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + Calendar: auto-pull today's meetings with attendees          │
│  + CRM: open pipeline, closing soon, stale deals, tasks         │
│  + Email: unread from key accounts, waiting on replies          │
│  + Enrichment: overnight signals on your accounts               │
└─────────────────────────────────────────────────────────────────┘
```

### Trigger Phrases

- "Morning briefing" / "Start my day" / "Daily brief"
- "What's on my plate today?"
- "Prioritize my deals / pipeline"
- "Quick brief" / "tldr my day"
- "Wrap up my day" / "End of day summary"

---

### 7.1 Daily Briefing Workflow

**Step 1: Gather context**

```
If connectors active:
1. Calendar → Get today's external meetings
   Pull: time, attendees, title, description
2. CRM → Query your pipeline
   Pull: open opps, deals closing within 7 days, stale (7+ days no activity)
   Pull: overdue tasks, upcoming tasks due today
3. Email → Priority messages
   Pull: unread from opportunity contact domains
   Pull: sent messages with no reply (3+ days)
4. Enrichment → Overnight signals
   Pull: funding, hiring, news on open accounts

If no connectors:
Ask user:
1. "What meetings do you have today?"
2. "What deals are you focused on? Any closing soon or needing attention?"
3. "Anything urgent I should know about?"
```

**Step 2: Priority ranking**

```
Priority tiers:
1. URGENT:  Deal closing today/tomorrow not yet won
2. HIGH:    Meeting today with >$50K or strategic deal
3. HIGH:    Unread email from decision-maker (>3 days old)
4. MEDIUM:  Deal closing this week
5. MEDIUM:  Stale deal (7+ days no activity)
6. LOW:     Tasks due this week

#1 Priority logic:
- If meeting with high-value deal today → prep that meeting
- If deal closing today → focus on close activity
- If urgent email from buyer → respond first
- Else → highest-value stale deal
```

**Step 3: Generate briefing**

Assemble based on available data:
1. #1 Priority — Include when supported by the available evidence
2. Today's Numbers — If CRM connected
3. Today's Meetings — From calendar or user input
4. Pipeline Alerts — If CRM connected
5. Email Priorities — If email connected
6. Suggested Actions — Include only supported, useful priorities; no fixed count required

---

### 7.2 Daily Briefing Output Format

```markdown
# Daily Briefing | [Day, Month Date]

---


## #1 Priority

**[Most important thing to do today]**
[Why it matters and what to do about it]

---


## Today's Numbers

| Open Pipeline | Closing This Month | Meetings Today | Action Items |
|---------------|-------------------|----------------|--------------|
| $[X]          | $[X]              | [N]            | [N]          |

---


## Today's Meetings

### [Time] — [Company] ([Meeting Type])
**Attendees:** [Names]
**Context:** [One-line: deal status, last touch, what's at stake]
**Prep:** [Quick action before this meeting]
**RICE Priority Score:** [Deal score from 7.3]

Run `call-prep [company]` for detailed meeting prep

---


## Pipeline Alerts

### Needs Attention
| Deal | Stage | Amount | Alert | Action |
|------|-------|--------|-------|--------|
| [Deal] | [Stage] | $[X] | [Why flagged] | [What to do] |

### Closing This Week
| Deal | Close Date | Amount | Confidence | Blocker |
|------|------------|--------|------------|---------|
| [Deal] | [Date] | $[X] | [H/M/L] | [If any] |

---


## Email Priorities

### Needs Response
| From | Subject | Received |
|------|---------|----------|
| [Name @ Company] | [Subject] | [Time] |

### Waiting On Reply
| To | Subject | Sent | Days Waiting |
|----|---------|------|--------------|
| [Name @ Company] | [Subject] | [Date] | [N] |

---


## Suggested Actions

1. **[Action]** — [Why now]
2. **[Action]** — [Why now]
3. **[Action]** — [Why now]

---

Run `call-prep [company]` before your meetings
Run `call-follow-up` after each call
```

---

### 7.3 RICE Framework for Deal Prioritization

Adapted from the PM RICE prioritization framework (Reach × Impact × Confidence ÷ Effort) for sales pipeline management.

**RICE Deal Scoring:**

| Dimension | Sales Definition | Scoring |
|-----------|-----------------|---------|
| **Reach** | Estimated expansion/referral opportunity | One documented 1–10 rubric shared by all compared deals; never mix it with raw user counts |
| **Impact** | Deal ARR mapped to the non-overlapping rubric below; strategic context is reported separately | Scoring below |
| **Confidence** | Win probability based on qualification signals | Probability from 0 to 1 inclusive; 3% = 0.03. Do not assign a floor. If unknown, leave the score uncomputed. |
| **Effort** | Estimated remaining selling effort (meetings, POC work, legal, etc.) | One shared effort-point rubric below; do not mix it with days or weeks |

**RICE Score Formula:**
```
RICE Score = (Reach × Impact × Confidence) / Effort
```

**Impact Scoring Table (for sales):**

| Impact Score | Deal Size Equivalent | Strategic Value |
|-------------|----------------------|-----------------|
| 4 (Massive) | ≥$250K ARR | Platform deal, referenceable logo |
| 3 (High) | $50K–<$250K ARR | Growth account, strong reference potential |
| 2 (Medium) | $10K–<$50K ARR | Solid deal, limited expansion |
| 1 (Low) | $5K–<$10K ARR | Transactional, low strategic value |
| 0.5 (Minimal) | <$5K ARR | Long-tail, high overhead |

**Effort Scoring Table:**

Use XS only for paperwork-only deals. Otherwise use remaining weeks (fractions allowed) to select exactly one row. Divide by the effort points, not by elapsed time.

| Effort Level | Label | Description |
|-------------|-------|-------------|
| 0.5 | XS | Ready to close, paperwork only |
| 1 | S | 0 ≤ weeks < 2; minor final steps |
| 2 | M | 2 ≤ weeks < 4; demo, legal, approval |
| 4 | L | 4 ≤ weeks < 8; POC, multiple stakeholders |
| 8 | XL | weeks ≥ 8; complex enterprise |

**Example RICE Deal Scoring:**

```
Deal: Acme Corp
  Reach: 4 (platform deal, could expand to 3 divisions)
  Impact: 3 (high — $120K ARR, strong logo)
  Confidence: 0.7 (good champion, budget confirmed, 70% win prob)
  Effort: 2 (medium — 3-week final push needed)

  RICE Score = (4 × 3 × 0.7) / 2 = 4.2

Deal: Beta Inc
  Reach: 1 (single department, limited expansion)
  Impact: 1 (low — $8K ARR)
  Confidence: 0.9 (clear buy signal, champion bought in)
  Effort: 0.5 (XS — just paperwork)

  RICE Score = (1 × 1 × 0.9) / 0.5 = 1.8

Deal: Gamma Co (Strategic)
  Reach: 8 (industry logo, case study ready)
  Impact: 4 (massive — $400K ARR + partner ecosystem)
  Confidence: 0.4 (early stage, champion still building)
  Effort: 8 (XL — complex enterprise, 3 months out)

  RICE Score = (8 × 4 × 0.4) / 8 = 1.6
```

**Portfolio Analysis for Pipeline:**

```
Quick Wins (high Confidence + low Effort):
- Beta Inc (RICE 1.8) → Close this week

Big Bets (high Reach + Impact, lower Confidence):
- Gamma Co (RICE 1.6) → Invest in champion building

Core Focus (balanced scores):
- Acme Corp (RICE 4.2) → Top priority this week
```

---

### 7.4 Pipeline Scoring Output

```
============================================================
PIPELINE PRIORITIZATION — RICE SCORING
============================================================

Scored deals (display order is not rank; descending priority: Zeta, Delta, Acme)

1. Acme Corp
   RICE Score: 4.2
   Reach: 4 | Impact: High ($120K) | Confidence: 70% | Effort: Medium
   Status: Final proposal sent, legal review pending
   Action: Follow up with VP Procurement on contract timeline

2. Delta Systems
   RICE Score: 5.85
   Reach: 3 | Impact: High ($85K) | Confidence: 65% | Effort: Small
   Status: Demo complete, champion building business case
   Action: Send champion kit + exec one-pager for internal approval

3. Zeta Corp
   RICE Score: 6.4
   Reach: 2 | Impact: Medium ($35K) | Confidence: 80% | Effort: XS
   Status: Verbal yes, paperwork not started
   Action: Send order form today

Portfolio Analysis:
  Total Pipeline: $[X]
  Quick Wins: [N] deals (close in <2 weeks)
  Big Bets: [N] deals (>$200K, need champion investment)
  Stale: [N] deals (7+ days no activity, needs re-engagement)

Today's Focus (RICE top 3):
  Q1 Actions: Close Zeta Corp, advance Acme legal, build Delta champion
```

---

### 7.5 Quick Brief Mode

Trigger: "quick brief" or "tldr my day"

```markdown
# Quick Brief | [Date]

**#1:** [Priority action — one sentence]

**Meetings:** [N] — [Company 1], [Company 2]

**Top Deal Alert:** [Deal] — [What needs to happen]

**Do Now:** [Single most important action with ETA]
```

---

### 7.6 End-of-Day Mode

Trigger: "wrap up my day" or "end of day summary"

```markdown
# End of Day | [Date]

**Completed:**
- [Meeting 1] — [Outcome: positive / neutral / negative, next step]
- [Meeting 2] — [Outcome]

**Pipeline Changes:**
- [Deal] moved to [Stage]
- [Deal] — new blocker surfaced: [description]

**RICE Score Updates:**
- [Deal] Confidence updated: [old%] → [new%] — reason: [why]
- [Deal] Effort updated: [old] → [new] — reason: [discovery meeting, POC started, etc.]

**Tomorrow's Focus (RICE-ranked):**
1. [Priority 1 — deal + action]
2. [Priority 2 — deal + action]
3. [Priority 3 — deal + action]

**Open Loops:**
- [ ] [Unfinished item with owner + due date]
- [ ] [Follow-up promised to prospect]
```

---

### 7.7 Deal Health Indicators

**Green (On Track):**
- Active champion advocating internally
- Budget confirmed or allocated
- Timeline defined
- Agreed next step within 7 days
- Multi-stakeholder engagement

**Yellow (Monitor):**
- Champion going quiet (>5 days no response)
- Timeline slipped without explanation
- New stakeholder added late in process
- Competitor mentioned that wasn't before
- Procurement delays

**Red (At Risk):**
- No contact for 10+ days
- Decision maker has changed
- Budget moved or reduced
- Competitor selected for POC
- Legal review stalled >2 weeks

**Intervention Playbook by Color:**

| Status | Intervention |
|--------|-------------|
| Yellow — champion quiet | Champion re-engagement email + exec outreach |
| Yellow — timeline slipped | "What changed?" conversation; re-qualify urgency |
| Yellow — new stakeholder | Research them fast (Section 2); get intro from champion |
| Red — no contact 10+ days | Break-up email; re-engage from different contact |
| Red — competitor POC | Accelerate your POC; request joint technical session |
| Red — budget moved | ROI conversation with finance stakeholder |

---
