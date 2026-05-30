# Launch Campaigns

## Campaign 1 — Claim the Crown (Weeks 1–2)

### Insight

The homepage literally shows: **“#1 spot is open today”** — this is a growth asset, not a bug.

### Campaign hook

> **Ship first. Claim the crown.**  
> The first project to launch today gets Featured Today — in front of every hunter.

### Mechanics

| Element | Detail |
|---------|--------|
| Duration | 14 days |
| Eligibility | New or relaunch listing on submit day |
| Winner | Highest upvotes by 23:59 UTC among that day’s launches; tie → earliest submit |
| Prize (optional) | Shoutout thread + pin for 24h; future: small SOL/USDC from sponsor |
| Hashtag | `#ClaimTheCrown` |

### Daily operator checklist

- [ ] 08:00 UTC — Post “crown is open” on X
- [ ] Check `/api/projects` for today’s `launchedAt` count
- [ ] 18:00 UTC — Reminder if slot empty
- [ ] 23:00 UTC — Announce winner or “still open”
- [ ] QT winner’s post with crown graphic

### Assets needed (design)

- 1200×675 “CROWN OPEN” neo-brutalist graphic
- 1200×675 “CROWN CLAIMED by {Project}” template

### Success metrics

| Metric | Target (14 days) |
|--------|------------------|
| Days with ≥1 launch | 10/14 |
| Days crown filled | 7/14 |
| New submitters | 20 |
| Campaign hashtag impressions | 50k (stretch) |

---

## Campaign 2 — Ship Sunday (Ongoing weekly)

### Concept

Solana builders already treat weekends as ship time. Own **Ship Sunday** as weekly ritual.

### Mechanics

- Every Sunday, encourage **3+ launches** same day.
- Telegram + X recap at 21:00 UTC: “Sunday’s ships.”
- Bonus: Sunday winner also eligible for “Yesterday” slot Monday.

### Post template

See `content/twitter/weekly-posts.md` → Ship Sunday section

---

## Campaign 3 — Hunter Week (Week 5)

### Objective

Shift focus from supply to **demand** (upvoters).

### Mechanics

| Day | Activity |
|-----|----------|
| Mon | Explain upvote = signal |
| Tue | “Try 1 launch, reply what you think” |
| Wed | Poll: best DeFi launch this week |
| Thu | Tag a friend who hunts alpha |
| Fri | Top hunter shoutout (manual) |

### Incentive (no budget)

- Top 3 hunters get founder DM thank-you + early access to new features.
- Public shoutout on X.

---

## Campaign 4 — Cohort Takeover (Partner weeks)

### Template

**{Partner} Ship Week on Onchain Hunt**

1. Partner announces to cohort.
2. OH homepage banner: “Radar May 2026 Cohort — shipping now.”
3. Minimum 10 listings during week.
4. End-of-week blog: “10 projects that shipped.”

### Pitch deck bullets for partners

- Zero cost listing board for alumni.
- Permanent archive + social proof.
- OH promotes cohort on X + Telegram.
- Partner promotes OH in demo day comms.

---

## Campaign 5 — Relaunch Rally (Week 8+)

### Target

Existing listings with `upvoteCount < 3` and no activity in 30 days.

### Offer

Founders can **relaunch** (update tagline, bump `launchedAt` if product allows) with “v2” badge.

### Message

> Your v1 shipped. v2 deserves a new crown shot. Relaunch on Onchain Hunt.

---

## Campaign calendar (first 90 days)

| Week | Campaign |
|------|----------|
| 1–2 | Claim the Crown |
| 3–4 | Claim the Crown (finale) + first partner Discord post |
| 5 | Hunter Week |
| 6–7 | Ship Sunday (weekly) + outreach |
| 8 | Relaunch Rally |
| 9–10 | Cohort Takeover #1 |
| 11–12 | Cohort Takeover #2 + 90-day retrospective thread |
