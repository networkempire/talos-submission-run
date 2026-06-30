# Domination Engine™ — Distribution Channel Plan

*Campaign artifact · prepared June 30, 2026*
*Stage: pre-launch (founding-member pre-sale) · Budget: organic-first, $0–$2K/mo · Model: five-tier ladder sold via Whop*

---

## Purpose & guardrails

This plan governs **how each distribution channel pushes traffic into the funnel** — the free AI Marketing Move Finder™ quiz → $27 Domination Matrix™ triage → $97 Domination Engine™ core asset → founding-member pre-sale.

**Three governing constraints (from the marketing plan):**

1. **Organic-first.** No paid acquisition in earnest until the funnel converts on organic traffic and we have named results. Every channel here is owned/earned, not bought.
2. **Lead with output, not inventory.** Every channel's primary CTA routes to the **free quiz** — the trust object that demonstrates judgment for free. The quiz is both acquisition *and* activation.
3. **One destination logic.** Almost every link lands on the quiz (`/quiz`). A small set of warm-audience links may route directly to the $97 Engine page (`/engine`) or the founding-member pre-sale (`/founding`).

**Primary campaign for the launch window:** `founding-presale-2026q3`

---

## UTM convention (read this before the table)

We standardize on lowercase, hyphenated values, no spaces, no capitals — so analytics don't fragment one source into five rows.

- **`utm_source`** = *where the click physically came from* (the specific platform/property). One source = one platform.
- **`utm_medium`** = *the type of traffic / channel role* (email, social, referral, community, organic, directory).
- **`utm_campaign`** = *the initiative*. Default to `founding-presale-2026q3` across the launch. Append a content/format suffix where you need to tell two efforts apart (e.g. `founding-presale-2026q3-quizshare`).

**Rules:**
- Keep `utm_campaign` stable per initiative so the funnel rolls up cleanly; vary `utm_source`/`utm_medium` per channel.
- Use `utm_content` (optional, not required here) for A/B variants — e.g. `utm_content=cta-a` vs `cta-b`.
- Never reuse the same `utm_source` for two different platforms (e.g. don't label both LinkedIn and X as "social").
- Destination defaults to the quiz unless a channel is explicitly warm-audience.

---

## Channel matrix

| # | Channel | Role in the system | Cadence | Default destination |
|---|---|---|---|---|
| 1 | Email list (founding list) | Conversion engine; warm asks up the ladder | 2–3×/week launch window | `/founding` then `/engine` |
| 2 | LinkedIn | Authority + lead-with-output demos; founder-led | 4–5×/week + comments daily | `/quiz` |
| 3 | X (Twitter) | Real-time build-in-public; quiz-share velocity | 1–3×/day | `/quiz` |
| 4 | Facebook (groups + page) | SMB-owner watering holes; community trust | 3–4×/week | `/quiz` |
| 5 | Directories (Product Hunt, Whop, listings) | Discovery + step-function launch spike | Per-listing; PH = 1 event | `/quiz` (PH) / `/engine` (Whop) |
| 6 | Communities (Reddit, Indie Hackers) | Earn trust with value-first content | 3–5 value posts/week | `/quiz` |

---

## 1. Email list (founding-member list)

**Role.** The highest-intent channel and the conversion engine of the launch. This is where we make the warm ladder ask — quiz completions and community contacts have opted in, so email carries the $27 → $97 → founding-member offers and the proof-driven follow-ups. It is *the* channel that turns earned attention into the first dollar.

**Cadence.** 2–3 sends/week during the founding pre-sale window (launch sequence + proof drops + scarcity/deadline reminders), settling to 1–2×/week as a steady lifecycle rhythm post-launch. Front-load around the **July 4 first-dollar** and the **late-July full-ladder / Product Hunt** moments.

**Destination logic.** Warm audience → route to the founding pre-sale (`/founding`) and the $97 Engine (`/engine`) directly; only route new/cold segments to the quiz.

**UTM scheme:**

| Send type | Link target | UTM string |
|---|---|---|
| Founding pre-sale push | `/founding` | `?utm_source=email&utm_medium=email&utm_campaign=founding-presale-2026q3` |
| $97 Engine ask | `/engine` | `?utm_source=email&utm_medium=email&utm_campaign=founding-presale-2026q3-engine` |
| Quiz invite (cold/new segment) | `/quiz` | `?utm_source=email&utm_medium=email&utm_campaign=founding-presale-2026q3-quiz` |

- `utm_source = email`
- `utm_medium = email`
- `utm_campaign = founding-presale-2026q3` (+ suffix per offer)

---

## 2. LinkedIn (founder-led)

**Role.** Authority + lead-with-output. LinkedIn is where the owner-operator ICP scrolls in professional mode, so the founder posts "watch the Engine diagnose a real business" demos, sequencing teardowns, and "which move, in what order" frameworks. Primary job: drive quiz completions and build the founder's credibility as the person who ships *decisions, not inventory*.

**Cadence.** 4–5 posts/week (mix of text, carousel, short native video), plus daily commenting in the founder's network and relevant founder/SMB threads. Link in post or first comment routes to the quiz.

**Destination logic.** Cold-to-warm audience → quiz first.

**UTM scheme:**

- `utm_source = linkedin`
- `utm_medium = social`
- `utm_campaign = founding-presale-2026q3`

```
?utm_source=linkedin&utm_medium=social&utm_campaign=founding-presale-2026q3
```

Optional content split for demo posts vs. framework posts:
`?utm_source=linkedin&utm_medium=social&utm_campaign=founding-presale-2026q3&utm_content=engine-demo`

---

## 3. X (Twitter)

**Role.** Real-time build-in-public and quiz-share velocity. X is the fastest loop for "lead with output" — quote a real (anonymized) diagnosis, post the #1 move, and let the quiz be the shareable trust object. Job: maximize quiz starts and seed shareable proof as it accumulates.

**Cadence.** 1–3 posts/day (build-in-public updates, single-move tips, quiz-result screenshots, reply-guy presence in SMB/AI-marketing threads). Highest-frequency channel because the format rewards volume.

**Destination logic.** Cold audience → quiz.

**UTM scheme:**

- `utm_source = x`
- `utm_medium = social`
- `utm_campaign = founding-presale-2026q3`

```
?utm_source=x&utm_medium=social&utm_campaign=founding-presale-2026q3
```

*(Use `utm_source=x` consistently — do not mix with `twitter` — so the channel rolls up as one row.)*

---

## 4. Facebook (SMB-owner groups + page)

**Role.** Community trust in the SMB-owner watering holes. Many established owner-operators live in Facebook groups (local business, niche-industry, AI-for-business). Job: earn trust with value-first contributions, then route interested members to the free quiz. Lower priority than LinkedIn/X but high-intent for the "already-running business" ICP.

**Cadence.** 3–4 value posts/comments per week across qualifying groups + the brand page; respect each group's self-promotion rules (value first, link only where allowed or in DMs/comments).

**Destination logic.** Cold audience → quiz.

**UTM scheme:**

- `utm_source = facebook`
- `utm_medium = social`
- `utm_campaign = founding-presale-2026q3`

```
?utm_source=facebook&utm_medium=social&utm_campaign=founding-presale-2026q3
```

Group-vs-page split (optional):
`utm_content=group` or `utm_content=page`

---

## 5. Directories & listing surfaces (Product Hunt, Whop, listings)

**Role.** Discovery + step-function spikes. **Product Hunt** is the planned late-July launch event for the SMB/maker audience — a one-time velocity moment, not a steady channel. **Whop** is the buying surface itself (catalog/marketplace discovery). General directory/listing entries provide passive discovery and backlinks.

**Cadence.**
- Product Hunt: **single coordinated launch event** (~late July), with pre-launch teaser + launch-day push + follow-up.
- Whop marketplace: persistent listing; refresh copy/assets per ladder update.
- Other directories (AI tool lists, SMB resource roundups): submit once, maintain quarterly.

**Destination logic.** Product Hunt → quiz (lead with output for a new audience). Whop marketplace links → the $97 Engine / ladder.

**UTM scheme:**

| Surface | Target | UTM string |
|---|---|---|
| Product Hunt launch | `/quiz` | `?utm_source=producthunt&utm_medium=referral&utm_campaign=founding-presale-2026q3-phlaunch` |
| Whop marketplace | `/engine` | `?utm_source=whop&utm_medium=referral&utm_campaign=founding-presale-2026q3` |
| Other directories/listings | `/quiz` | `?utm_source=directories&utm_medium=referral&utm_campaign=founding-presale-2026q3` |

- `utm_medium = referral` for all directory/listing surfaces (a discrete external property sending a click).

---

## 6. Communities (Reddit, Indie Hackers)

**Role.** Earn trust where the buyer already is. Per the acquisition plan, the founder posts "what to do first / what to ignore" content in **r/entrepreneur, r/smallbusiness, and Indie Hackers**. These communities are allergic to ads, so the role is value-first contribution; the quiz is offered only when genuinely useful and where rules permit.

**Cadence.** 3–5 value posts/comments per week across the target subreddits + Indie Hackers. Lead with help, not links; link to the quiz only in-context or via profile.

**Destination logic.** Cold, skeptical audience → quiz (the proof mechanic does the selling).

**UTM scheme:**

- `utm_source = reddit` or `utm_source = indiehackers` (keep them distinct)
- `utm_medium = community`
- `utm_campaign = founding-presale-2026q3`

```
?utm_source=reddit&utm_medium=community&utm_campaign=founding-presale-2026q3
?utm_source=indiehackers&utm_medium=community&utm_campaign=founding-presale-2026q3
```

---

## Roll-up: every UTM at a glance

| Channel | utm_source | utm_medium | utm_campaign | Default destination |
|---|---|---|---|---|
| Email — founding push | `email` | `email` | `founding-presale-2026q3` | `/founding` |
| Email — Engine ask | `email` | `email` | `founding-presale-2026q3-engine` | `/engine` |
| Email — quiz invite | `email` | `email` | `founding-presale-2026q3-quiz` | `/quiz` |
| LinkedIn | `linkedin` | `social` | `founding-presale-2026q3` | `/quiz` |
| X | `x` | `social` | `founding-presale-2026q3` | `/quiz` |
| Facebook | `facebook` | `social` | `founding-presale-2026q3` | `/quiz` |
| Product Hunt | `producthunt` | `referral` | `founding-presale-2026q3-phlaunch` | `/quiz` |
| Whop marketplace | `whop` | `referral` | `founding-presale-2026q3` | `/engine` |
| Other directories | `directories` | `referral` | `founding-presale-2026q3` | `/quiz` |
| Reddit | `reddit` | `community` | `founding-presale-2026q3` | `/quiz` |
| Indie Hackers | `indiehackers` | `community` | `founding-presale-2026q3` | `/quiz` |

---

## Conventions & QA checklist

- [ ] All UTM values lowercase, hyphenated, no spaces.
- [ ] `utm_campaign` stays `founding-presale-2026q3` (± suffix) for the whole launch so the funnel rolls up as one initiative.
- [ ] One platform = one `utm_source` (never relabel X as `twitter`, never merge LinkedIn + X under `social-misc`).
- [ ] `utm_medium` reflects channel *type*: `email`, `social`, `referral`, `community`.
- [ ] Default destination is `/quiz` (lead with output); only warm audiences (email) and the buying surface (Whop) route to `/engine` or `/founding`.
- [ ] Per-step instrumentation must fire on quiz start, quiz complete, email capture, $27 purchase, $97 purchase — UTMs are persisted through to the Whop checkout so channel → revenue is attributable.
- [ ] Use `utm_content` only for A/B variants; do not overload it as a second campaign field.

> **Note on attribution honesty:** Per the plan, CAC and reach are still unknown and paid is deferred. This UTM scheme exists so that *when* organic funnel math is validated, channel-level contribution is already cleanly measured — and the first profitable channel is identifiable before any spend turns on.
