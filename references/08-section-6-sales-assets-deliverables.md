## Section 6: Sales Assets & Deliverables

### Overview

Generate custom sales assets tailored to your prospect, audience, and goals. Supports interactive landing pages, presentation decks, executive one-pagers, and workflow/architecture demos.

### Trigger Phrases

- "Create an asset / landing page / one-pager for [Company]"
- "Build a demo for [Prospect]"
- "Make a workflow demo for [Company]"
- "Create a deck for my meeting with [Company]"

---

### 6.1 Asset Types

| Format | Description | Best For | Build Time |
|--------|-------------|----------|------------|
| **Interactive Landing Page** | Multi-tab HTML page with demos, metrics, calculators | Exec alignment, intros, value prop | Medium |
| **Deck-Style** | Linear slides, presentation-ready | Formal meetings, large audiences | Medium |
| **One-Pager** | Single-scroll executive summary | Leave-behinds, quick summaries | Fast |
| **Workflow / Architecture Demo** | Interactive animated diagram | Technical deep-dives, POC demos, integrations | Slow |

---

### 6.2 7-Phase Asset Creation Process

#### Phase 0: Context Detection & Input Collection

**Detect seller context:**
```
1. Extract domain from user's email
2. Search: "[domain]" company products services
3. If single-product company → auto-populate
4. If multi-product → ask: "Which product is this asset for?"
5. If unknown → ask: "What are you selling?"
```

**Collect prospect context:**

| Field | Prompt | Required |
|-------|--------|----------|
| Company | "Which company is this asset for?" | Yes |
| Key contacts | "Who are the key contacts? (names, roles)" | No |
| Deal stage | "What stage is this deal?" | Yes |
| Pain points | "What pain points have they shared?" | No |
| Materials | "Upload transcripts, emails, or notes" | No |

**Deal stages:**
- Intro / First meeting → Awareness/discovery
- Discovery → Problem qualification
- Evaluation / Technical review → Feature comparison
- POC / Pilot → Proof of concept
- Negotiation → Value justification
- Close → Final commitment

**Collect audience context:**

| Audience Type | Primary Concern | Lead Section |
|--------------|-----------------|--------------|
| Executive (C-suite, VPs) | ROI / Business impact | Strategic Fit → Business Impact |
| Technical (Architects, Engineers) | Architecture / Security | Integration → Security → Performance |
| Operations (IT, Procurement) | Workflow / Change management | Implementation → Support |
| Mixed / Cross-functional | Strategic + tactical balance | Balance with tabbed depth levels |

**Select format:**

```
"What format works best for this?"
→ Interactive landing page / Deck-style / One-pager / Workflow demo
```

#### Phase 1: Research (Adaptive)

**Assess context richness:**

| Level | Indicators | Research Depth |
|-------|------------|----------------|
| Rich | Transcripts uploaded, detailed pain points | Light — fill gaps only |
| Moderate | Some context, no transcripts | Medium — company + industry |
| Sparse | Just company name | Deep — full research pass |

**Research missing, relevant context only; use current dates rather than fixed historical years:**
1. `"[Company]" annual report CEO strategy priorities current year`
2. `"[Company]" CEO CTO CIO current leadership` — extract names, titles, quotes
3. `"[Company]" brand guidelines` — primary/secondary colors
4. Industry trends: `"[Industry]" challenges trends current year`

**If moderate/sparse, also research:**
5. Technology landscape: `"[Company]" technology stack tools`
6. Competitive context: `"[Company]" vs [your competitors]`

**If transcripts/materials uploaded:**
7. Extract stated pain points, decision criteria, objections, timeline
8. Pull exact customer quotes (use their language in the asset)
9. Note specific terminology, acronyms, internal project names

#### Phase 2: Structure Decision

**Interactive Landing Page by Purpose:**

| Purpose | Recommended Section Order |
|---------|--------------------------|
| Intro / First impression | Company Fit → Solution Overview → Use Cases → Why Us → Next Steps |
| Discovery follow-up | Their Priorities → How We Help → Relevant Examples → ROI Framework → Next Steps |
| Technical deep-dive | Architecture → Security → Integration → Performance → Support |
| Exec alignment | Strategic Fit → Business Impact → ROI Calculator → Risk Mitigation → Partnership |
| POC proposal | Scope → Success Criteria → Timeline → Team → Investment → Next Steps |
| Deal close | Value Summary → Pricing → Implementation Plan → Terms → Sign-off |

**One-Pager Structure:**

```
┌─────────────────────────────────────────────────────────┐
│ HERO: "[Prospect Goal] with [Product]"                  │
│ Subhead: [Tied to their stated priority]                │
├─────────────────────────────────────────────────────────┤
│ KEY POINT 1    │ KEY POINT 2    │ KEY POINT 3           │
│ [Icon + 2-3    │ [Icon + 2-3    │ [Icon + 2-3           │
│ sentences]     │ sentences]     │ sentences]            │
├─────────────────────────────────────────────────────────┤
│ PROOF POINT: [Metric, quote, or case study]             │
├─────────────────────────────────────────────────────────┤
│ CTA: [Clear next action]  │  [Contact info]             │
└─────────────────────────────────────────────────────────┘
```

**Workflow Demo Structure (by complexity):**

| Complexity | Components | Structure |
|------------|------------|-----------| 
| Simple | 3–5 | Single-view diagram with step annotations |
| Medium | 5–10 | Zoomable canvas with step-by-step walkthrough |
| Complex | 10+ | Multi-layer (overview → detailed) with guided tour |

#### Phase 3: Content Generation

**Core principles for all assets:**
- Reference **specific pain points** from input or transcripts
- Use **their language** — their terminology, their priorities, their acronyms
- Map your product to their needs explicitly
- Include **proof points** (case studies, metrics, customer quotes)
- Feel tailored, not templated

**Section templates:**

```
Hero / Intro:
Headline: "[Prospect's Goal] with [Seller's Product]"
Subhead: Tie to their stated priority or top industry challenge
Metrics: 3-4 key facts about the prospect (shows homework done)

Their Priorities (discovery follow-up only):
- Use exact words from their transcript/notes where possible
- Show you listened; connect each to how you help

Solution Mapping:
For each pain point:
├── The challenge (in their words)
├── How [Product] addresses it
├── Proof point or example
└── Outcome / benefit (quantified)

ROI / Business Case:
Interactive calculator:
├── Inputs: relevant to their business from research
│   ├── Number of users/teams
│   ├── Current costs or time spent
│   └── Expected improvement %
├── Outputs:
│   ├── Annual value / savings
│   ├── Cost of solution
│   ├── Net ROI and payback period
└── Assumptions clearly stated (editable)

Next Steps / CTA:
├── Clear action aligned to purpose
├── Specific next step (not vague "let's chat")
├── Contact information
├── Suggested timeline
└── What happens after they act
```

#### Phase 4: Visual Design (Non-Web Outputs Only)

For decks, one-pagers, and workflow demos:

```css
:root {
    /* Prospect brand colors (extracted from research) */
    --brand-primary: #[extracted];
    --brand-secondary: #[extracted];

    /* Dark theme */
    --bg-primary: #0a0d14;
    --bg-surface: #161b28;
    --text-primary: #ffffff;
    --text-secondary: rgba(255, 255, 255, 0.7);
    --accent: var(--brand-primary);
    --success: #10b981;
    --warning: #f59e0b;
}
```

**Typography:**
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
h1: 2.5rem, font-weight: 700
h2: 1.75rem, font-weight: 600
body: 1rem, line-height: 1.6
```

**Brand color fallbacks by industry:**

| Industry | Primary | Secondary |
|----------|---------|-----------|
| Technology | #2563eb | #7c3aed |
| Finance | #0f172a | #3b82f6 |
| Healthcare | #0891b2 | #06b6d4 |
| Manufacturing | #ea580c | #f97316 |
| Retail | #db2777 | #ec4899 |
| Default | #3b82f6 | #8b5cf6 |

> **For interactive landing pages:** Use the available website/design skill selected from the current catalog for all visual design, typography, color systems, and CSS.

#### Phase 5: Clarifying Questions (Only Material Unknowns)

Reuse already supplied choices. Ask only if an unknown materially changes facts, scope, audience or the deliverable. Otherwise build the reviewable draft directly. Optional clarification summary:

```
"Here's what I'm planning to build:

Asset: [Format] for [Prospect Company]
Audience: [Type] — specifically [roles if known]
Goal: [Purpose] → driving toward [desired action]
Key themes: [2-3 main points to emphasize]

[For workflow demos:]
Components: [List of systems]
Flow: [Step 1] → [Step 2] → [Step 3] → ...
```

**Optional questions, only when not already answered and necessary:**
1. "Does this match your vision?"
2. "What's the ONE thing this must nail to succeed?"
3. "Tone preference? (Bold & confident / Consultative / Technical & precise)"
4. "Focused and concise, or comprehensive?"

For reversible presentation choices, use a reasonable assumption. For material factual or authorization uncertainty, keep dependent actions paused until answered.

#### Phase 6: Build & Deliver

**Output format:** Match the requested deliverable. Use the available presentation/document/PDF skill for those formats. For an interactive web asset, use self-contained HTML with inline CSS/JS and local or system fonts; name it `[ProspectName]-[format]-[YYYY-MM-DD].html`. Do not turn a requested deck or document into HTML without a user choice.

**Delivery message:**

```markdown


## ✓ Asset Created: [Prospect Name]

[View your asset]

---

Summary:
- Format: [Interactive Page / Deck / One-Pager / Workflow Demo]
- Audience: [Type and roles]
- Purpose: [Goal] → [Desired action]
- Sections/Steps: [Count]

---

Deployment Options:
- Static hosting: Upload to Netlify, Vercel, GitHub Pages, AWS S3
- Password protection: Available on most hosting platforms
- Direct share: Send the HTML file — fully self-contained
```

#### Phase 7: Iteration Support

| User Request | Action |
|--------------|--------|
| "Change the colors" | Regenerate with new palette, keep content |
| "Add a section on X" | Insert new section, maintain flow |
| "Make it shorter" | Condense, prioritize key points |
| "The flow is wrong" | Rebuild architecture from correction |
| "Use our brand instead" | Switch from prospect to seller brand |
| "Add more detail on step 3" | Expand that section specifically |
| "Can I get this as a PDF?" | Provide print-optimized version |

---

### 6.3 Quality Checklist

**Content:**
- [ ] Prospect company name spelled correctly throughout
- [ ] Leadership names are current (not outdated)
- [ ] Pain points accurately reflect input/transcripts
- [ ] No placeholder text remaining
- [ ] Proof points are accurate and sourced

**Visual:**
- [ ] Brand colors applied correctly
- [ ] All text readable (sufficient contrast)
- [ ] Animations smooth, not distracting
- [ ] Mobile responsive (if interactive page)

**Functional:**
- [ ] All tabs/sections load correctly
- [ ] Interactive elements work (calculators, demos)
- [ ] Navigation is intuitive
- [ ] CTA is clear and clickable

**Professional:**
- [ ] Tone matches audience
- [ ] No typos or grammatical errors
- [ ] Feels tailored, not templated

---
