gaps:
  - lens: Pre-mortem
    missing: No traffic / audience-acquisition plan — nothing in the plan drives strangers to the free quiz
    severity: high
    confidence: high
    rationale: Disaster cause — funnel ships by July 4 but zero sales because no one sees the quiz. The plan explicitly disclaims "no paid-ads dependence (free quiz is the organic top-of-funnel)" but never specifies WHERE organic traffic comes from (list size, audience, channels, posting cadence, partner/affiliate outreach). A funnel with no top-of-funnel volume produces zero conversions regardless of quality. There is no task that produces traffic.

  - lens: Pre-mortem
    missing: No validation of the core's "verified whitespace" / pricing / demand claims before committing 8 days of build
    severity: high
    confidence: medium
    rationale: Disaster cause — the entire ladder is built on the assumption that established-business operators will pay $97 for a "decision layer" and ascend to $497/mo. If that assumption is wrong, all five slots fail simultaneously because they share one IP. The plan asserts whitespace and buyer intent but contains no task to test the offer/price with real prospects (pre-sale, landing-page smoke test, customer interviews) before locking and building everything.

  - lens: Pre-mortem
    missing: No quality bar / acceptance test for the diagnostic decision layer itself
    severity: high
    confidence: high
    rationale: The plan names "diagnostic feels thin / vaporware" as the biggest risk, but every listed mitigation is funnel-placement and messaging — none is a task that actually verifies the orchestrator produces correct, useful, situation-specific move sequences. "Lead with output, not inventory" is meaningless if the output is wrong. There is no task to test the diagnostic against real businesses and confirm it gives good advice before it ships at every tier.

  - lens: Pre-mortem
    missing: No Premium churn / retention mechanism beyond monthly drops; recurring revenue may collapse after month 1–2
    severity: high
    confidence: medium
    rationale: Disaster cause — $497/mo is sold as the recurring engine of the business, but a one-time core buyer can extract most value in the first month. The plan has a downsell ($297 save offer) but no task to design ongoing retention/engagement, measure cohort churn, or ensure monthly drops are perceived as worth $497. If Premium churns out, the DFY "graduates into Premium" logic and the whole LTV model break.

  - lens: Pre-mortem
    missing: No legal/claims, refund-policy, or payment-processor risk handling for "Domination/Domination™" branding and high-ticket DFY
    severity: medium
    confidence: medium
    rationale: Disaster cause — aggressive results-implying branding plus AI-marketing claims invites chargebacks, refund disputes, processor holds (Whop/Stripe), and trademark conflicts on the heavily-™'d names. A $7.5K–$18K DFY with no stated contract, deliverable-acceptance, or refund terms is a dispute waiting to happen. No task registers/clears the marks, drafts terms, or sets refund policy.

  - lens: Pre-mortem
    missing: No DFY fulfillment-capacity / founder-bottleneck contingency
    severity: medium
    confidence: high
    rationale: Disaster cause — DFY is delivered personally by "the builder," who is simultaneously the sole producer of all monthly Premium drops, all live calls, all 5-lens reviews, and core updates. The plan caps concurrency (2–3 installs) but has no task addressing what happens when DFY demand, Premium reviews, and content drops collide on one human. Success itself becomes the failure mode: delivery quality drops, SLAs slip, refunds rise.

  - lens: Pre-mortem
    missing: No buffer / fallback for the ~8-day build estimate; July 4 first-sale target has zero slack
    severity: medium
    confidence: high
    rationale: Disaster cause — "<1 day" and "~2 days" estimates that assume carve-outs go smoothly leave no margin for the diagnostic-logic work being harder than the optimistic "60% built" claim. If the core slips, the whole sequenced launch and the public-facing July 4 / July 8 dates slip. No task defines a minimum-shippable fallback or what gets cut if the timeline breaks.

  - lens: Pre-mortem
    missing: No instrumentation/analytics to detect WHICH funnel step is failing post-launch
    severity: medium
    confidence: medium
    rationale: Disaster cause — funnel goes live and underperforms, but with no quiz-completion, email-capture, tripwire-conversion, or core-conversion tracking in place, the team can't tell whether the failure is traffic, the quiz, the $27→$97 step, or the offer. Without per-step metrics, the launch produces no diagnostic signal to fix anything. No task stands up step-level tracking before launch.

  - lens: Pre-mortem
    missing: No plan for email deliverability / nurture beyond the single "3-email sequence"
    severity: low
    confidence: medium
    rationale: Disaster cause — the entire funnel hinges on email capture from the quiz, but a brand-new sending domain plus a thin 3-email sequence risks landing in spam and converting almost no one. No task addresses sending-domain warmup, deliverability setup, or a longer nurture for leads who don't buy immediately.