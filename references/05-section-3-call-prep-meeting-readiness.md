## Section 3: Call Prep & Meeting Readiness

### Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CALL PREP                                 │
├─────────────────────────────────────────────────────────────────┤
│  ALWAYS (works standalone)                                       │
│  ✓ You tell me: company, meeting type, attendees                │
│  ✓ Web search: recent news, funding, leadership changes         │
│  ✓ Output: prep brief with agenda, questions, objections        │
│  ✓ Journey-stage-aware discovery questions                      │
│  ✓ Persona-mapped talking points per attendee                   │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + CRM: account history, contacts, opportunities, activities    │
│  + Email: recent threads, open questions, commitments           │
│  + Chat: internal discussions, colleague insights               │
│  + Transcripts: prior call recordings, key moments              │
│  + Calendar: auto-find meeting, pull attendees                  │
└─────────────────────────────────────────────────────────────────┘
```

### Trigger Phrases

- "Prep me for my call with [Company]"
- "I'm meeting with [Company], prep me"
- "Call prep [Company]"
- "Get me ready for [Meeting type] with [Company]"

---

### 3.1 Context Gathering

**Required inputs:**
- Company or contact name
- Meeting type (discovery / demo / negotiation / check-in / QBR)

**Helpful if available:**
- Attendee names and titles
- Prior notes, emails, or context to paste
- What you want to accomplish ("I want to get them to agree to a pilot")
- Known concerns ("They mentioned budget is tight")

**If connected sources are relevant and permitted, read only the needed context:**

```
1. Calendar → Find upcoming meeting matching company name
   Pull: title, time, attendees, description, attachments

2. CRM → Query account
   Pull: account details, all contacts, open opportunities
   Pull: last 10 activities, account notes, competitor field

3. Email → Search recent threads
   Query: emails with company domain (last 30 days)
   Extract: key topics, open questions, commitments

4. Chat → Search internal discussions
   Query: company name mentions (last 30 days)
   Extract: colleague insights, competitive intel, red flags

5. Transcripts → Find prior calls
   Pull: call recordings with this account
   Extract: key moments, objections raised, topics covered
```

---

### 3.2 Meeting Type Playbooks

#### Discovery Call
- **Goal:** Understand their world, qualify the opportunity
- **Agenda emphasis:** Questions > Talking (70/30 ratio)
- **Key output:** Qualification signals, next step proposal
- **Duration:** 30–45 minutes

**Discovery Question Bank (Journey-Stage Mapped):**

```
Situation Questions (understand current state):
1. "Walk me through your current process for [relevant workflow]."
2. "How long has this been the way you've handled [area]?"
3. "Who else is involved in [process]?"

Problem Questions (surface pain):
4. "What's the hardest part about [current process]?"
5. "What happens when [pain scenario] occurs?"
6. "How much time does your team spend on [area] each week?"

Implication Questions (amplify impact):
7. "What does that cost you in terms of [time/money/opportunity]?"
8. "How does that affect [downstream team or goal]?"
9. "If nothing changes, where does that leave you in [6–12 months]?"

Need-Payoff Questions (future state):
10. "If you could [solve the problem], what would that mean for your team?"
11. "What would a successful outcome look like?"
12. "How would you measure whether this was working?"

Qualification Questions (process/authority/timeline/budget):
13. "How are decisions like this typically made here?"
14. "Who else needs to be involved in evaluating a solution?"
15. "Is there a timeline driving this initiative?"
16. "Do you have budget allocated, or is this exploratory?"
```

#### Demo / Presentation
- **Goal:** Show relevant capabilities, get technical/business validation
- **Agenda emphasis:** Tailored use cases, their language, feedback checkpoints
- **Key output:** Technical requirements confirmed, timeline established

**Pre-Demo Checklist:**
- [ ] Know the top 2–3 pain points to anchor the demo around
- [ ] Prepare industry-specific examples, not generic
- [ ] Identify which features to demo based on their stated priorities
- [ ] Prepare a "what if" scenario for likely objections
- [ ] Set the agenda explicitly at the start: "I've prepared X, Y, Z — is that still the right focus?"

**Demo Structure:**
```
1. Confirm agenda + their priorities (5 min)
2. Set up the scenario — "Here's the situation we'll walk through" (2 min)
3. Demo section 1 → pause, check in: "How does that compare to today?" (10 min)
4. Demo section 2 → pause, check in: "Is this relevant to what [Name] mentioned?" (10 min)
5. Demo section 3 → tie to ROI: "What would this mean for your team?" (10 min)
6. Next steps (3 min)
```

#### Negotiation / Proposal Review
- **Goal:** Address concerns, justify value, close gaps
- **Agenda emphasis:** Handle objections, clarify terms, find path to agreement
- **Key output:** Agreed path forward, clear next steps with dates

**Negotiation Prep:**
```
For each open issue, prepare:
- Our position
- Their likely concern
- Our response / trade
- Acceptable compromise
- Walk-away line

Common negotiation scenarios:
- Price pushback → ROI justification, multi-year discount, scope reduction
- Timeline concern → Phased implementation, pilot first
- Legal/terms → Pre-approved redlines, escalation to legal contact
- Competitor comparison → Differentiation talk track (see Section 4)
```

#### Check-in / QBR
- **Goal:** Demonstrate value delivered, surface expansion opportunities
- **Agenda emphasis:** Review wins, align on usage, identify new needs
- **Key output:** Renewal confidence, upsell pipeline, reference potential

**QBR Structure:**
```
1. Review metrics since last QBR
   - Usage data vs. baseline
   - Business outcomes achieved
   - ROI calculation (use their metrics)

2. Highlight wins
   - Specific examples from their team
   - Quote from internal champions

3. Address challenges openly
   - Issues encountered
   - Actions taken / planned

4. Strategic alignment
   - Their priorities for next period
   - How your roadmap supports them

5. Expansion discussion
   - Additional use cases
   - Other teams / departments
   - Upcoming features relevant to them

6. Confirm renewal / next steps
```

---

### 3.3 Attendee Research Framework

For each meeting attendee, research:

```
1. Web search: "[Name] [Title] [Company] LinkedIn"
2. Extract: Prior companies, education, tenure, published content
3. Identify: Their functional priority (revenue / cost / risk / efficiency)
4. Map to persona archetype (Section 2.4)
5. Generate: 1 personal hook + 1 professional hook
```

**Attendee Role Mapping:**

| Title Pattern | Likely Role in Deal | What They Care About | Best Message |
|--------------|---------------------|----------------------|--------------|
| C-suite (CEO, CFO, COO) | Economic Buyer | ROI, risk, strategic fit | Business outcomes, not features |
| CTO, VP Engineering | Technical Evaluator | Architecture, security, scalability | Integration depth, reliability |
| VP Sales, RevOps | Champion/Champion-builder | Revenue impact, adoption | Time to value, ease of rollout |
| Director, Manager | Day-to-day Champion | Ease of use, team productivity | Workflow improvement, support quality |
| IT/Procurement | Gatekeeper | Compliance, cost, contracts | Security, vendor stability, terms |

---

### 3.4 Call Prep Output Format

```markdown
# Call Prep: [Company Name]

**Meeting:** [Type] — [Date/Time if known]
**Attendees:** [Names with titles]
**Your Goal:** [What you want to accomplish]

---


## Account Snapshot

| Field | Value |
|-------|-------|
| **Company** | [Name] |
| **Industry** | [Industry] |
| **Size** | [Employees / Revenue if known] |
| **Status** | [New prospect / Active opportunity / Customer] |
| **Last Touch** | [Date and summary] |

---


## Who You're Meeting

### [Name] — [Title]
- **Background:** [Career history, education if found]
- **LinkedIn:** [URL]
- **Persona Archetype:** [Economic Buyer / Technical Evaluator / Champion / End User]
- **Role in Deal:** [Decision maker / Champion / Evaluator]
- **Last Interaction:** [Summary if known]
- **Talking Point:** [Personal or professional hook]

---


## Context & History

**What's happened so far:**
- [Key point from prior interactions]
- [Open commitments or action items]
- [Any concerns or objections raised]

**Recent news about [Company]:**
- [News item 1 — why it matters]
- [News item 2 — why it matters]

**Buyer Journey Stage:** [Awareness / Evaluation / Negotiation / Onboarding / Adoption]

---


## Suggested Agenda

1. **Open** — [Reference last conversation or trigger event]
2. **[Topic 1]** — [Discovery question or value discussion]
3. **[Topic 2]** — [Address known concern or explore priority]
4. **[Topic 3]** — [Demo section / Proposal review / etc.]
5. **Next Steps** — [Propose clear follow-up with timeline]

---


## Discovery Questions

Prioritized for this meeting type and buyer stage:

1. [Situation question]
2. [Problem question]
3. [Implication question]
4. [Need-payoff question]
5. [Qualification question]

---


## Potential Objections

| Objection | Suggested Response |
|-----------|-------------------|
| [Likely objection] | [How to address it] |
| [Common objection for this stage] | [How to address it] |

---


## Internal Notes

[Any internal chat context, colleague insights, or competitive intel]

---


## After the Call

Run call-follow-up to:
- Extract action items and commitments
- Update CRM with outcome and next step
- Draft follow-up email
- Identify any new qualification signals
```

---

### 3.5 Post-Call Follow-Up Framework

```
When post-call work is requested, prepare the following relevant items. CRM mutations and sending require authorization for the specific action; a call-prep or analysis request alone does not authorize them:
1. Prepare CRM notes; save to CRM only when authorized:
   - Meeting outcome (positive / neutral / negative)
   - Pain points surfaced
   - Objections raised and how handled
   - Commitments made by both sides
   - Next step agreed with date

2. Draft a follow-up email; send only when authorized:
   - Subject: "Following up — [Company] + [Your Company]"
   - Thank them for time
   - Recap top 3 takeaways
   - List all action items with owners and dates
   - Confirm next step

3. Propose deal-stage changes; apply only when authorized
4. Propose contact-record changes with sourced intel; apply only when authorized
5. Flag any new competitive mentions for battlecard update
```

---
