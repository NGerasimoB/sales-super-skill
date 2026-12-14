## Section 2: Account Research & Prospect Intelligence

### Overview

```
┌─────────────────────────────────────────────────────────────────┐
│              ACCOUNT RESEARCH & PROSPECT INTELLIGENCE            │
├─────────────────────────────────────────────────────────────────┤
│  ALWAYS (works standalone via web search)                        │
│  ✓ Company overview: what they do, size, industry               │
│  ✓ Recent news: funding, leadership changes, announcements      │
│  ✓ Hiring signals: open roles, growth indicators                │
│  ✓ Key people: leadership team, LinkedIn profiles               │
│  ✓ Customer interview analysis: pain points, JTBD, sentiment    │
│  ✓ UX persona development from research data                    │
│  ✓ Buyer journey mapping by stage                               │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + Enrichment: verified emails, phone, tech stack, org chart    │
│  + CRM: prior relationship, past opportunities, contacts        │
└─────────────────────────────────────────────────────────────────┘
```

### Trigger Phrases

- "Research [Company]" / "Look up [Company]"
- "Intel on [Company or domain]"
- "Who is [Name] at [Company]?"
- "Analyze this interview transcript"
- "Build a persona for [segment]"
- "Map the buyer journey for [persona]"

---

### 2.1 Company Research Workflow

**Step 1: Parse Request**

```
Identify what to research:
- "Research Stripe"                    → Company research
- "Look up Jane Smith at Acme"         → Person + company
- "Who is the CTO at Notion"           → Role-based search
- "Intel on acme.com"                  → Domain-based lookup
- "Analyze this transcript [file]"     → Customer interview analysis
```

**Step 2: Web Search (for material gaps in company/person research)**

Select only the searches needed to resolve material gaps; batch independent searches:
1. `"[Company name]"` → Homepage, about page, product
2. `"[Company name] news"` → Recent announcements (last 90 days)
3. `"[Company name] funding"` → Investment history, stage
4. `"[Company name] careers"` → Hiring signals, growth areas
5. `"[Person name] [Company] LinkedIn"` → Profile info
6. `"[Company name] customers"` → Who they serve
7. `"[Company name] technology stack"` → Tooling intel

**Step 3: Enrichment (If Connected)**

```
If enrichment tools available:
1. Enrich company → Firmographics, funding, tech stack
2. Search people  → Org chart, contact list
3. Enrich person  → Email, phone, background
4. Get signals    → Intent data, hiring velocity
```

**Step 4: CRM Check (If Connected)**

```
If CRM available:
1. Search for account by domain
2. Get related contacts and history
3. Get opportunity history (won/lost)
4. Get activity timeline and notes
```

**Step 5: Synthesize**

```
1. Combine all sources
2. Resolve conflicts by source provenance, primary evidence, recency and relevance; enrichment is not automatically more accurate than an official source.
3. Add CRM context if available
4. Identify qualification signals (positive, concerns, unknowns)
5. Generate talking points per contact
6. Recommend approach and entry point
```

---

### 2.2 Account Research Output Format

```markdown
# Research: [Company or Person Name]

**Generated:** [Date]
**Sources:** Web Search [+ Enrichment] [+ CRM]

---


## Quick Take

[2-3 sentences: Who they are, why they might need you, best angle for outreach]

---


## Company Profile

| Field | Value |
|-------|-------|
| **Company** | [Name] |
| **Website** | [URL] |
| **Industry** | [Industry] |
| **Size** | [Employee count] |
| **Headquarters** | [Location] |
| **Founded** | [Year] |
| **Funding** | [Stage + amount if known] |
| **Revenue** | [Estimate if available] |

### What They Do
[1-2 sentence description of their business, product, and customers]

### Recent News
- **[Headline]** — [Date] — [Why it matters for your outreach]
- **[Headline]** — [Date] — [Why it matters]

### Hiring Signals
- [X] open roles in [Department]
- Notable: [Relevant roles like Engineering, Sales, AI/ML]
- Growth indicator: [Hiring velocity interpretation]

---


## Key People

### [Name] — [Title]
| Field | Detail |
|-------|--------|
| **LinkedIn** | [URL] |
| **Background** | [Prior companies, education] |
| **Tenure** | [Time at company] |
| **Email** | [If enrichment connected] |

**Talking Points:**
- [Personal hook based on background]
- [Professional hook based on role]

---


## Tech Stack [If Enrichment Connected]

| Category | Tools |
|----------|-------|
| **Cloud** | [AWS, GCP, Azure, etc.] |
| **Data** | [Snowflake, Databricks, etc.] |
| **CRM** | [Salesforce, HubSpot, etc.] |
| **Other** | [Relevant tools] |

**Integration Opportunity:** [How your product fits their stack]

---


## Prior Relationship [If CRM Connected]

| Field | Detail |
|-------|--------|
| **Status** | [New / Prior prospect / Customer / Churned] |
| **Last Contact** | [Date and type] |
| **Previous Opps** | [Won/Lost and why] |
| **Known Contacts** | [Names already in CRM] |

---


## Qualification Signals

### Positive Signals
- ✅ [Signal and evidence]

### Potential Concerns
- ⚠️ [Concern and what to watch for]

### Unknown (Ask in Discovery)
- ❓ [Gap in understanding]

---


## Recommended Approach

**Best Entry Point:** [Person and why]
**Opening Hook:** [What to lead with based on research]

**Discovery Questions:**
1. [Question about their current situation]
2. [Question about pain points or priorities]
3. [Question about decision process and timeline]

---


## Sources
- [Source 1](URL)
- [Source 2](URL)
```

---

### 2.3 Customer Interview Analysis Framework

Use when you have interview transcripts, call recordings, or notes from customer conversations. Directly feeds account research and qualification signals.

**Trigger:**
- "Analyze this interview transcript"
- "Extract pain points from this call recording"
- "What did this customer say about their workflow?"

**Analysis Process:**

```
Step 1: Code the data
Tag each data point with:
- [GOAL]     — What they want to achieve
- [PAIN]     — What frustrates them (extract severity: HIGH/MEDIUM/LOW)
- [BEHAVIOR] — What they actually do (not what they say they'd do)
- [CONTEXT]  — When/where they use the product or encounter problems
- [QUOTE]    — Direct user words (gold for personalized outreach)
- [JTBD]     — Jobs-to-be-done pattern (When I... I want... So I can...)
- [COMP]     — Competitor mentions
- [BUDGET]   — Budget signals or willingness-to-pay indicators

Step 2: Extract pattern frequency
- Report a recurring theme as N of M independent participants in a stated segment.
- Repetition alone does not confirm prevalence; note sampling limits and corroborating evidence.

Step 3: Map to opportunity areas
- Group pain points → theme clusters
- Score by: Frequency × Severity × Solvability

Step 4: Generate sales intelligence
- Pain points → discovery question bank
- Competitor mentions → battlecard update triggers
- Budget signals → qualification confidence
- JTBD patterns → value proposition refinement
```

**Interview Analysis Output:**

```
============================================================
CUSTOMER INTERVIEW ANALYSIS
============================================================

📋 INTERVIEW METADATA
Customer: [Name, Title, Company]
Date: [Date]
Segments found: [N]

😟 PAIN POINTS ([N] found)

1. [HIGH] [Pain point]
   "[Direct quote from customer]"
   Sales implication: [How to use this in outreach/discovery]

2. [MEDIUM] [Pain point]
   "[Direct quote]"
   Sales implication: [How to use this]

💡 FEATURE REQUESTS / PRIORITIES ([N] found)
1. [Request] — Priority: High
2. [Request] — Priority: Medium

🎯 JOBS TO BE DONE

When [context/trigger]
I want [capability or outcome]
So I can [goal or result]

📊 SENTIMENT ANALYSIS
Overall: [Positive/Neutral/Negative]
Key emotions: [Frustration, Time pressure, Excitement, etc.]
Engagement level: [High / Medium / Low]

💬 KEY QUOTES (for personalized outreach)
• "[Quote 1]"
• "[Quote 2]"

🏷️ THEMES
- [Theme 1]
- [Theme 2]

🏢 COMPETITOR MENTIONS
- [Competitor] — Context: [What they said]

💰 BUDGET/BUYING SIGNALS
- [Signal] — Implication: [How to use in sales process]
```

---

### 2.4 Persona Development from Research Data

Use when building buyer personas from customer data (analytics, surveys, interviews). Bridges UX research to sales targeting.

**Input Format (JSON):**
```json
[
  {
    "user_id": "user_1",
    "role": "VP Engineering",
    "company_size": "Series B",
    "usage_frequency": "daily",
    "features_used": ["dashboard", "reports", "export"],
    "primary_device": "desktop",
    "usage_context": "work",
    "tech_proficiency": 7,
    "pain_points": ["slow reporting", "no API access"],
    "deal_size": 45000,
    "sales_cycle_days": 62
  }
]
```

**Archetype Classification for Sales:**

| Archetype | Signals | Sales Focus | Discovery Angle |
|-----------|---------|-------------|-----------------|
| **Power User / Champion** | Daily use, 10+ features, advanced needs | Efficiency, customization, API access | "What would you automate first?" |
| **Economic Buyer** | Work context, team use, budget awareness | ROI, business impact, risk reduction | "How do you measure success?" |
| **Technical Evaluator** | High tech proficiency, security questions | Architecture, integrations, compliance | "Walk me through your current stack" |
| **Casual / End User** | Weekly use, basic needs, ease-of-use focus | Simplicity, onboarding, support | "What's the hardest part today?" |

**Persona Output Template:**

```
============================================================
BUYER PERSONA: [Name] the [Archetype]
============================================================

📝 One-line summary: [Daily/weekly] user who [primary use case]

Archetype: [Power User / Economic Buyer / Technical Evaluator / End User]
Confidence: [High / Medium / Low] — based on [N] users

👤 Demographics:
  • Role Range: [e.g., VP Engineering, CTO, Director of Data]
  • Company Stage: [Seed / Series A / Series B / Enterprise]
  • Tech Proficiency: [Advanced / Intermediate / Beginner]

🎯 Goals & Needs:
  • [Primary goal]
  • [Secondary goal]
  • [Functional need]

😤 Frustrations (with frequency):
  • [Pain 1] ([N]/[total] users)
  • [Pain 2] ([N]/[total] users)

💼 Sales Implications:
  → Lead with: [angle most relevant to this persona]
  → Proof point: [type of evidence that resonates]
  → Objection to expect: [common pushback]
  → Discovery question: [best question to qualify]

📈 Deal Profile:
  • Average deal size: $[X]
  • Typical sales cycle: [N] days
  • Key stakeholders in decision: [roles]
```

---

### 2.5 Buyer Journey Mapping

Map the stages your buyers go through from awareness to advocacy. Use to build discovery questions for each stage and identify where deals stall.

**B2B SaaS Buyer Journey:**

```
Awareness → Evaluation → Onboarding → Adoption → Advocacy
```

**Stage-by-Stage Intelligence:**

| Stage | Buyer Actions | Touchpoints | Emotions | Your Sales Role | Discovery Questions |
|-------|---------------|-------------|----------|-----------------|---------------------|
| **Awareness** | Researching pain, seeing content, peer referrals | Blog, LinkedIn, G2, conferences | Frustrated, curious | Create urgency, be the catalyst | "What made you start looking at this now?" |
| **Evaluation** | Demo requests, trials, RFPs, vendor comparison | Product demos, trials, sales calls | Analytical, cautious | Remove barriers, build confidence | "What does your evaluation process look like?" |
| **Onboarding** | Implementation, training, configuration | Customer success, support | Anxious, hopeful | Ensure quick wins | "What would success look like in 30 days?" |
| **Adoption** | Regular use, team rollout, integrations | Usage analytics, QBRs | Confident, invested | Expand usage, prove ROI | "Who else in your org could benefit from this?" |
| **Advocacy** | Case studies, referrals, reviews | Reference calls, G2 reviews | Proud, loyal | Activate references, expand | "Who else do you know that has this problem?" |

**Opportunity Score:** Frequency × Severity × Solvability (1–5 each)

**Where Deals Stall (Common Bottlenecks):**

| Stage | Common Stall Reason | Intervention |
|-------|--------------------|-----------------------------|
| Awareness → Evaluation | No urgency established | Attach to a trigger event (news, hire, initiative) |
| Evaluation → Decision | Multi-stakeholder misalignment | Build champion kit + executive one-pager |
| Decision → Close | Legal/procurement delay | Start paperwork earlier; use order form template |
| Onboarding → Adoption | Poor implementation | Assign CSM at contract signature |

---

### 2.6 Research Variations

| Research Type | Focus | Key Output |
|--------------|-------|------------|
| **Company Research** | Business overview, news, hiring, leadership | Company profile + recommended approach |
| **Person Research** | Background, role, LinkedIn activity, talking points | Contact brief + hooks |
| **Competitor Research** | Product comparison, positioning, win/loss | Feeds Section 4 battlecard |
| **Pre-Meeting Research** | Attendee backgrounds, recent news, relationship history | Feeds Section 3 call prep |
| **Customer Interview Analysis** | Pain points, JTBD, sentiment, competitor mentions | Qualification signals + discovery question bank |

---
