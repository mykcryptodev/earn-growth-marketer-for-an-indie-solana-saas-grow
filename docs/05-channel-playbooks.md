# Channel Playbooks

## 1. X (Twitter) — primary channel

### Account strategy

| Account | Role |
|---------|------|
| `@yash431garg` | Founder story, build-in-public, DM access |
| `@onchainhunt` (recommended) | Product updates, daily digest, retweet launches |

### Posting rules

- 1–2 posts/day minimum in Phase 1.
- Every new listing → quote-tweet the founder’s ship post with crown graphic.
- Reply to Solana `#buildinpublic` ships within 30 minutes with invite link.

### Hashtag set

Primary: `#Solana` `#buildinpublic` `#web3` `#crypto`

Secondary: `#DeFi` `#onchain` `#indiehacker` `#ProductHunt`

### Engagement loop

```
Founder ships on X → OH comments + QT → Founder lists on OH → OH features → Founder shares crown
```

### Sample reply (under a ship post)

> congrats on the ship 🚀  
> if you want onchain-native discovery (community upvotes + daily crown), list here: https://www.onchainhunt.com/submit  
> today’s #1 slot is still open

---

## 2. Telegram

### Current asset

Support group: https://t.me/+haNyKE3FDWoyMTI1

### Recommended structure

| Channel | Purpose |
|---------|---------|
| **Announcements** | Daily top launch + Ship Sunday recap (read-only) |
| **Support** | Existing group — listing help, bugs |
| **Hunters lounge** (optional) | Alpha discussion, upvote parties |

### Daily announcement template

See `content/telegram/daily-digest.md`

### Growth actions

- Pin message: “List your project → onchainhunt.com/submit”
- Weekly “Upvote party” — 3 launches, hunters upvote in 1 hour window
- Cross-post digest to 2–3 partner TGs (with permission)

---

## 3. Discord (outbound)

### Target servers (Solana)

- Superteam regional servers
- Colosseum Founders / Radar
- Solana tech Discords (developer communities)
- Hackathon-specific servers (post-event)

### Posting etiquette

- Ask mod approval before promo.
- Lead with value: “free launch board for your cohort.”
- Never spam; 1 post per server per month unless event-based.

### Template post

See `templates/partnership-pitch.md` (short version for Discord)

---

## 4. Founder direct outreach (DM / email)

### Sourcing leads

| Source | How |
|--------|-----|
| X search | `solana shipped` `launching on solana` `mainnet live` (last 7 days) |
| Onchain Hunt API | Founders who listed competitors — DM to relaunch updates |
| Hackathon winners | Colosseum, Solana hackathon GitHub README |
| Superteam Earn | Teams that completed dev bounties |

### Volume

- Phase 1: **10 personalized DMs/day**
- Phase 2: **5/day** + nurture sequences

### DM principles

- Reference **specific** ship (feature, tx, demo link).
- One CTA: submit link.
- No wall of text; ≤280 chars if possible.

Templates: `content/twitter/builder-outreach-dms.md`

---

## 5. Partnerships & ecosystem

### Superteam Earn synergy

- Offer: “Win a content bounty → get featured launch slot same week.”
- Sponsor micro-bounty: “Write a thread on your Onchain Hunt launch experience” ($50–100 USDC).

### Hackathon “Demo Day Lane”

1. Partner announces: “Submit to Onchain Hunt during demo day.”
2. OH creates filtered view: `?cohort=radar-may-2026`
3. End of day: crown winner announced on partner + OH channels.

### Newsletter swaps

Trade “Launch of the week” mention for:
- Backlink from listed project’s site
- OH mention in partner newsletter footer

---

## 6. SEO & organic search

### Quick wins

- Add `/about` and `/for-founders` pages (currently 404).
- Blog: “How to launch on Solana in 2026” → CTA to submit.
- Structured data: `WebSite` + `ItemList` for featured products.

### Link building

- Listed founders embed “Listed on Onchain Hunt” badge.
- Partner hackathon pages link OH as official launch board.

---

## 7. Farcaster (experimental)

- Cast weekly crown winner in `/crypto` `/solana`.
- Frame: “Upvote today’s top launch” (deep link to product page).

Effort: 2 casts/week; measure clicks via UTM `?utm_source=farcaster`.

---

## UTM convention

| Parameter | Values |
|-----------|--------|
| `utm_source` | `twitter`, `telegram`, `discord`, `dm`, `partner` |
| `utm_medium` | `social`, `outreach`, `email` |
| `utm_campaign` | `claim-the-crown`, `ship-sunday`, `demo-day-{name}` |

Example: `https://www.onchainhunt.com/submit?utm_source=twitter&utm_medium=social&utm_campaign=claim-the-crown`
