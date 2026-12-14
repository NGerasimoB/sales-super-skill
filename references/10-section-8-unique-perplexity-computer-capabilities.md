## Section 8: Unique Perplexity Computer Capabilities

Capabilities that exist only in Perplexity Computer and cannot be replicated in offline/static environments like Claude Code.

---

### 8.1 Live Web Research with Real-Time Data

**What it does:** Searches the live web in real time, returning current information published within hours or days.

**Why it matters for sales:**
- Catch funding announcements the day they happen → trigger outreach immediately
- Find leadership changes before they're in LinkedIn (often announced in press first)
- Monitor competitor product launches as they go live
- Detect hiring spikes that signal a new initiative (they're building X → sell them Y)
- Pull current pricing from competitor websites (prices change; static knowledge doesn't)

**Sales use cases:**
```
Trigger event detection:
- "[Company] funding announcement this week"
- "[Company] news today"
- "[Executive name] leaving [Company]"

Real-time hiring signals:
- "[Company] site:lever.co OR site:greenhouse.io"
- "[Company] VP of [function] new hire"

Live competitor intel:
- "[Competitor] pricing 2026"
- "[Competitor] new features released"
```

---

### 8.2 Social Media Search (X/Twitter)

**What it does:** Searches live X (formerly Twitter) posts, threads, and replies.

**Why it matters for sales:**
- Find complaints about competitors from real users in real time
- Identify prospects publicly discussing pain points you solve
- Track executive thought leadership to personalize outreach
- Monitor competitor announcements before they hit mainstream press

**Sales use cases:**
```
Competitor sentiment:
from:[competitor_handle] product -is:retweet

Prospect pain points:
"[pain point keyword]" "[competitor product]" is:reply

Executive monitoring:
from:[prospect_ceo_handle] -is:retweet

Industry conversation:
#[industry_hashtag] from:[prospect_company]
```

---

### 8.3 Website Deployment for Sales Assets

**What it does:** Deploys HTML sales assets to live URLs (Netlify, Vercel, etc.) directly from the conversation.

**Why it matters for sales:**
- Share a custom prospect URL instead of an email attachment
- Password-protect assets for confidential proposals
- Track opens and engagement (if analytics added)
- Update assets in real time before and after meetings

**Deployment options:**
- Netlify instant deploy → `https://[your-company]-[prospect].netlify.app`
- Password protection for sensitive pricing or roadmap content
- Custom domain if available

---

### 8.4 AI Image and Video Generation for Assets

**What it does:** Generates original images and short video clips using AI models.

**Why it matters for sales:**
- Create custom hero images for landing pages featuring prospect's industry
- Generate workflow diagrams without needing a designer
- Produce short product demo video clips for email attachments
- Create infographics for ROI summaries or one-pagers

**Sales use cases:**
```
Images:
- Hero image for [Prospect]'s industry with your product featured
- Workflow diagram showing [Prospect]'s process before/after
- Infographic summarizing ROI calculation visually

Videos:
- 8-second product teaser clip for email footer
- Animated workflow demo (alternative to interactive HTML)
- Personalized "Hi [Prospect]" intro video
```

---

### 8.5 400+ App Integrations (CRM, Email, Calendar, Chat)

**What it does:** Connects natively to CRM systems (Salesforce, HubSpot), email (Gmail, Outlook), calendar (Google, Outlook), chat (Slack, Teams), and 400+ other apps.

**Why it matters for sales:**

| Integration | What It Unlocks |
|-------------|-----------------|
| **CRM (Salesforce, HubSpot)** | Auto-read account history, contact records, opportunity pipeline, activity log |
| **Email (Gmail, Outlook)** | Draft outreach directly in inbox, read thread context, send follow-ups |
| **Calendar (Google, Outlook)** | Auto-detect today's meetings, pull attendees, schedule prep briefs |
| **Slack / Teams** | Read internal account discussions, surface competitor mentions, tag colleagues |
| **LinkedIn** | Enrich prospect profiles, find mutual connections, surface shared content |
| **Enrichment (Apollo, Clay, ZoomInfo)** | Verified emails, phone numbers, org charts, intent signals |
| **Document storage (Notion, Confluence)** | Read existing battlecards, playbooks, case studies |
| **Call transcripts (Gong, Chorus, Otter)** | Pull prior call recordings, extract objections and competitor mentions |

**No manual copy-paste required.** Available connector capabilities depend on the runtime; perform only the requested and authorized actions.

---

### 8.6 Scheduled Monitoring (Competitor Alerts, Deal Alerts)

**What it does:** Runs recurring automated searches on a schedule (daily, weekly) and surfaces changes since the last run.

**Why it matters for sales:**

| Alert Type | Schedule | What to Watch |
|-----------|----------|---------------|
| Competitor news | Weekly | New features, pricing changes, funding, leadership |
| Prospect signals | Daily (hot accounts) | Funding, hires, news, job postings |
| Deal health | Daily | Champion LinkedIn activity, company news |
| Win/loss triggers | Weekly | Closed competitor deals, reference checks |

**Setting up a monitoring workflow:**
```
"Monitor [Competitor] for product releases and pricing changes.
Alert me every Monday morning with anything new."

"Watch [Prospect Company] for funding announcements and executive
changes. Alert me immediately when something happens."
```

---

### 8.7 Wide Parallel Research Across Multiple Entities

**What it does:** Runs dozens of web searches simultaneously across multiple companies, people, or topics and synthesizes the results.

**Why it matters for sales:**
- Research 20 accounts before a prospecting blitz in minutes (not hours)
- Build a complete territory landscape — all competitors, all key players
- Run account research on every attendee before a large conference
- Score and rank an entire inbound lead list by firmographic fit

**Example parallel research prompts:**
```
"Research all 15 companies from my lead list and score them
by [ICP criteria]. Output a ranked table."

"Build a competitive landscape of all 8 vendors in [category].
Compare them on pricing, features, and recent releases."

"Research all attendees at [Conference] from [Target Industry]
and find the top 10 most relevant prospects for my product."
```

---

### 8.8 Capability Comparison Summary

| Capability | Perplexity Computer | Claude Code (offline) | Notes |
|------------|--------------------|-----------------------|-------|
| Live web search | ✅ Real-time | ❌ Knowledge cutoff | Critical for trigger events |
| Social media search | ✅ X/Twitter live | ❌ | Competitor intel, prospect pain |
| CRM integration | ✅ 400+ apps | ❌ | Native data pull |
| Email integration | ✅ Draft + send | ❌ | Outreach automation |
| Calendar integration | ✅ Auto-pull | ❌ | Meeting prep automation |
| Image generation | ✅ AI models | ❌ | Asset creation |
| Video generation | ✅ AI models | ❌ | Demo clips |
| Website deployment | ✅ Netlify/Vercel | ❌ | Asset hosting |
| Scheduled monitoring | ✅ Recurring | ❌ | Competitor alerts |
| Parallel research | ✅ Many entities at once | Limited | Territory research |
| RICE prioritization logic | ✅ | ✅ | Both can execute |
| Interview analysis | ✅ | ✅ | Both can execute |
| Brand voice analysis | ✅ | ✅ | Both can execute |
| Journey mapping | ✅ | ✅ | Both can execute |
| Battlecard generation | ✅ | Limited | Perplexity adds live data |
| Asset creation | ✅ | Limited | Perplexity adds live research + deploy |

---
