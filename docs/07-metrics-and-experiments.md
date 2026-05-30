# Metrics & Experiment Backlog

## Analytics setup (recommended)

### Minimum viable instrumentation

| Event | Trigger | Properties |
|-------|---------|------------|
| `page_view` | All pages | `path`, `referrer`, UTM |
| `submit_start` | `/submit` load | `logged_in` |
| `submit_complete` | Successful listing | `category`, `project_id` |
| `upvote` | Upvote click | `project_id`, `user_id` |
| `share_click` | Post-submit share | `channel` |
| `outbound_click` | Website link on product | `project_id` |

**Tools:** Plausible (privacy-friendly) or PostHog (funnels). Add UTM parsing on `/submit`.

### Weekly dashboard (manual OK at start)

| Metric | Source |
|--------|--------|
| Launches this week | DB / `/api/projects` filtered by `launchedAt` |
| Featured Today fill rate | Admin check / homepage |
| Upvotes per launch | API `upvoteCount` |
| Submit → publish conversion | `submit_complete / submit_start` |
| Top referrers | UTM in analytics |

---

## KPI definitions

| KPI | Formula | Notes |
|-----|---------|-------|
| **Launch velocity** | Count published launches per 7 days | Core health |
| **Crown fill rate** | Days with ≥1 launch / 7 | Urgency metric |
| **Engagement depth** | Total upvotes / launches | Quality signal |
| **Hunter DAU** | Unique users upvoting or viewing / day | Needs auth or proxy |
| **Founder conversion** | New submitters / outreach DMs sent | Track in spreadsheet |
| **Virality** | `share_click` / `submit_complete` | Post-submit share |

---

## Funnel

```
Awareness (X, Discord, partner)
    ↓
Visit homepage
    ↓
Click /submit
    ↓
Complete listing
    ↓
Share launch (X)
    ↓
Receive upvotes → featured slot
    ↓
Return founder (v2 / new product)
```

**Biggest leak today:** Awareness → Visit (low traffic) and Visit → Submit (empty board reduces trust).

---

## Experiment backlog

| ID | Hypothesis | Change | Primary metric | Kill / scale criteria |
|----|------------|--------|----------------|----------------------|
| E1 | Empty crown creates urgency | X posts emphasizing open slot | Submits / day | Scale if +50% submits in 7d |
| E2 | Social proof increases submit | Show “10 products listed” + recent launches above fold | Submit rate | Kill if no lift in 14d |
| E3 | Post-submit share increases traffic | One-click tweet with pre-filled copy | `share_click` rate | Scale if >30% share |
| E4 | Upvote party drives engagement | Telegram coordinated 1h upvote | Upvotes / launch | Scale if 2x upvotes |
| E5 | Partner cohort drives batch launches | 1 hackathon partnership | Launches during event week | Scale if ≥10 launches |
| E6 | Hunter leaderboard retains users | Ship leaderboard page | DAU week 2 | Kill if DAU flat |
| E7 | Category pages improve SEO | `/category/defi` landing pages | Organic visits | Scale if >100 organic/wk |
| E8 | Relaunch badge brings back founders | “v2” relaunch flow | Repeat submitters | Scale if >5 relaunches |

Run **max 2 experiments at once**. Document results in `templates/weekly-ship-report.md`.

---

## Reporting cadence

| Report | Frequency | Audience |
|--------|-----------|----------|
| Daily crown status | Daily | Internal Telegram |
| Weekly growth snapshot | Monday | Founder |
| 90-day retrospective | End of Phase 3 | Public thread |

---

## Baseline snapshot (May 30, 2026)

Captured from public site/API for reference:

| Metric | Value |
|--------|-------|
| Products listed | 10 (UI) / 5 (API sample) |
| Categories | 6 |
| Top upvote count | 1 |
| Featured Today | Empty |
| Featured Yesterday | Empty |
| Last month winner | Fractionax (1 upvote) |

Re-measure weekly; update this table in weekly report.
