## Section 4: Competitive Intelligence & Positioning

### Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                  COMPETITIVE INTELLIGENCE                        │
├─────────────────────────────────────────────────────────────────┤
│  ALWAYS (works standalone via web search)                        │
│  ✓ Competitor product deep-dive: features, pricing, positioning │
│  ✓ Recent releases: what they've shipped in last 90 days        │
│  ✓ Your company releases: what you've shipped to counter        │
│  ✓ Differentiation matrix: where you win vs. where they win     │
│  ✓ Sales talk tracks: how to position against each competitor   │
│  ✓ Landmine questions: expose their weaknesses naturally        │
│  ✓ Brand voice analysis: their tone vs. your tone              │
├─────────────────────────────────────────────────────────────────┤
│  OUTPUT: Interactive HTML Battlecard                             │
│  ✓ Comparison matrix overview                                    │
│  ✓ Clickable tabs for each competitor                           │
│  ✓ Dark theme, professional styling                             │
│  ✓ Brand voice positioning overlay                              │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + CRM: Win/loss data, competitor mentions in closed deals      │
│  + Docs: Existing battlecards, competitive playbooks            │
│  + Chat: Internal intel, field reports from colleagues          │
│  + Transcripts: Competitor mentions in customer calls           │
└─────────────────────────────────────────────────────────────────┘
```

### Trigger Phrases

- "Build battlecard for [Competitor]"
- "Research competitors"
- "How do we compare to [Competitor]"
- "Competitive intel"
- "What's new with [Competitor]"
- "Analyze [Competitor]'s brand voice"

---

### 4.1 Competitor Research Methodology

**Phase 1: Gather seller context**

```
If first time:
1. Ask: "What company do you work for?"
2. Ask: "What do you sell? (one line)"
3. Ask: "Who are your main competitors? (up to 5)"
4. Reuse context within this task. Persist it across sessions only when the user explicitly requests a memory update.

If returning user:
1. Confirm: "Still at [Company] selling [Product]?"
2. Ask: "Same competitors, or any new ones to add?"
```

**Phase 2: Research your company**

```
Web searches:
1. "[Your company] product"           → Current offerings
2. "[Your company] pricing"           → Pricing model
3. "[Your company] news"              → Recent announcements (90 days)
4. "[Your company] changelog releases" → What you've shipped
5. "[Your company] vs [competitor]"    → Existing comparisons
```

**Phase 3: Research each competitor**

```
For each competitor, run:
1. "[Competitor] product features"          → What they offer
2. "[Competitor] pricing"                   → How they charge
3. "[Competitor] news"                      → Recent announcements
4. "[Competitor] changelog releases"        → What they've shipped (90 days)
5. "[Competitor] reviews G2 Capterra TrustRadius" → Customer sentiment
6. "[Competitor] vs alternatives"           → How they position
7. "[Competitor] customers"                 → Who uses them
8. "[Competitor] careers"                   → Hiring signals (their strategy)
9. "[Competitor] brand voice about page"    → Tone and messaging style
```

**Phase 4: Brand voice analysis for each competitor**

```
For each competitor, analyze their website copy and marketing for:
- Formality level (formal ↔ casual, score 1–100)
- Tone characteristics: professional, conversational, technical, bold, friendly
- Perspective: 1st person ("we"), 2nd person ("you"), 3rd person
- Key messaging pillars (what they repeat)
- Emotional appeal: fear, ambition, efficiency, community
- Readability: complex/technical vs. accessible

Compare to your own brand voice:
- Where do they sound similar to you? (differentiation risk)
- Where are they opposite to you? (exploit the contrast)
- What emotional territory do they own? (avoid or challenge)
```

**Phase 5: Pull connected sources (if available)**

```
If CRM connected:
1. Query closed-won deals with competitor field = [Competitor]
2. Query closed-lost deals with competitor field = [Competitor]
3. Extract win/loss patterns and win rate

If docs connected:
1. Search for "battlecard [competitor]"
2. Pull existing positioning docs

If chat connected:
1. Search "[Competitor]" mentions (last 90 days)
2. Extract field intel and colleague insights

If transcripts connected:
1. Search calls for "[Competitor]" mentions
2. Extract objections and customer quotes about competitor
```

---

### 4.2 Competitor Data Structure

```yaml
competitor:
  name: "[Name]"
  website: "[URL]"
  profile:
    founded: "[Year]"
    funding: "[Stage + amount]"
    employees: "[Count]"
    target_market: "[Who they sell to]"
    pricing_model: "[Per seat / usage / etc.]"
    market_position: "[Leader / Challenger / Niche]"

  what_they_sell: "[Product summary]"
  their_positioning: "[How they describe themselves]"

  brand_voice:
    formality_score: "[0-100]"
    tone: "[Professional / Conversational / Technical / Bold]"
    perspective: "[We / You / Third person]"
    key_pillars: ["[Pillar 1]", "[Pillar 2]", "[Pillar 3]"]
    emotional_appeal: "[Fear / Ambition / Efficiency / Community]"
    vs_your_voice: "[How to exploit the contrast]"

  recent_releases:
    - date: "[Date]"
      release: "[Feature/Product]"
      impact: "[Why it matters]"

  where_they_win:
    - area: "[Area]"
      advantage: "[Their strength]"
      how_to_handle: "[Your counter]"

  where_you_win:
    - area: "[Area]"
      advantage: "[Your strength]"
      proof_point: "[Evidence]"

  pricing:
    model: "[How they charge]"
    entry_price: "[Starting price]"
    enterprise: "[Enterprise pricing]"
    hidden_costs: "[Implementation, overage, etc.]"
    talk_track: "[How to discuss pricing comparison]"

  talk_tracks:
    early_mention: "[Strategy if they come up early in deal]"
    displacement: "[Strategy if customer currently uses them]"
    late_addition: "[Strategy if added late to eval]"
    voice_contrast: "[Emphasize your voice/positioning contrast]"

  objections:
    - objection: "[What customer says]"
      response: "[How to handle]"

  landmines:
    - "[Question that exposes their weakness naturally]"
    - "[Question about hidden cost or implementation complexity]"

  win_loss:  # If CRM connected
    win_rate: "[X]%"
    common_win_factors: "[What predicts wins against them]"
    common_loss_factors: "[What predicts losses against them]"
    key_battleground_deals: "[Deal types where this matters most]"
```

---

### 4.3 Win/Loss Pattern Analysis

Run after 10+ competitive deals to identify patterns:

```
Win Patterns (deals won against Competitor X):
- Common buyer persona: [which archetype wins]
- Common deal size: [$X–$Y range]
- Common use case that tipped: [specific capability]
- Common champion profile: [title/role]
- Common objection resolved: [what we overcame]

Loss Patterns (deals lost to Competitor X):
- Common loss scenario: [what triggered the loss]
- Feature gap that mattered: [what they had we didn't]
- Pricing gap that mattered: [discount required]
- Champion who didn't advocate: [why they didn't]
- Competitive move that worked against us: [their tactic]

Countermeasures:
- For win scenarios: Double down on [strength], lead with [angle]
- For loss scenarios: Disqualify earlier, improve [area], add [proof point]
```

---

### 4.4 HTML Battlecard Structure

The battlecard is a self-contained HTML file with:

**Landing View — Comparison Matrix:**
- Feature comparison grid (you vs. each competitor)
- Pricing comparison table
- Market positioning diagram
- Win rate indicators (if CRM connected)
- Quick win/loss guide per competitor

**Competitor Tabs (click to expand each):**
- Company profile (size, funding, target market)
- Brand voice summary + contrast with yours
- Recent releases (last 90 days)
- Where they win vs. where you win
- Pricing intelligence + hidden cost exposure
- Talk tracks (early mention / displacement / late addition)
- Objection handling card
- Landmine questions

**Visual Design:**
```css
:root {
    --bg-primary: #0a0d14;
    --bg-elevated: #0f131c;
    --bg-surface: #161b28;
    --text-primary: #ffffff;
    --text-secondary: rgba(255, 255, 255, 0.7);
    --accent: #3b82f6;
    --you-win: #10b981;
    --they-win: #ef4444;
    --tie: #f59e0b;
}
```

**Refresh Cadence:**

| Trigger | Action |
|---------|--------|
| Monthly | Quick refresh — releases, news, pricing |
| Before major deal | Deep refresh for specific competitor |
| After win/loss | Update patterns |
| Competitor announcement | Immediate update |

---

### 4.5 Talk Track Templates

#### When Competitor Comes Up Early (Prospect Mentions Them Proactively)

```
"[Competitor] is a solid option and I'd expect them to be on your list.
Here's what I'd suggest — let's first make sure we're aligned on what
you actually need to solve. Then you'll have a clear lens to evaluate
both of us on what matters. Does that make sense?

[If they push on comparison]

The biggest differences I hear from customers who've evaluated both:
[Difference 1 in their language, not yours]
[Difference 2 tied to their specific pain point]

The best way to make this concrete is [landmine question]."
```

#### Displacement (Customer Currently Uses Competitor)

```
"I appreciate you sharing that. A lot of our customers came from
[Competitor]. Can I ask — what's prompting you to look at alternatives
right now? [Let them answer]

[After they answer]
That makes sense. That's actually one of the areas where [your product]
was designed differently — [specific differentiator in their context].
Mind if I show you how that works?"
```

#### Competitive Landmine Questions (Examples)

```
On pricing complexity:
"How does [Competitor]'s pricing scale as your usage grows?"

On implementation:
"What does the typical implementation timeline look like with [Competitor]?"

On support:
"When something breaks at 2am, how does support work with [Competitor]?"

On data ownership:
"If you were to switch away from [Competitor], how easy is it to export your data?"

On roadmap:
"Have you had a chance to talk to [Competitor] about their roadmap for [area you win in]?"
```

---
