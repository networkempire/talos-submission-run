gaps:
  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "An email service provider / list infrastructure to receive, store, and send to the captured emails"
    severity: high
    confidence: high
    rationale: "The Lead Magnet's stated output is 'email capture' and the Core launch depends on a '3-email launch sequence,' yet no task stands up an ESP, list, deliverability/domain authentication, or automation. The 3-email sequence is an output with no producer of the system that sends it — the entire free→paid conversion path has no wired email backbone."

  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "A payment / checkout / billing mechanism that produces the ability to collect $27, $97, and recurring $497/mo"
    severity: high
    confidence: high
    rationale: "Every paid slot consumes a 'paid sale' as input, and the first-sale target (July 4) depends on it, but no task creates checkout for the tripwire/core or recurring billing for Premium. Whop is mentioned as a 'listing' but billing setup, payment processor connection, refund handling, and especially recurring subscription billing are never produced as tasks. Premium's Day-2 'billing' note is the only mention and is unscoped."

  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "A traffic / top-of-funnel source that produces visitors to the free quiz"
    severity: high
    confidence: high
    rationale: "The quiz is the entry node and every downstream sale (including the July 4 first-sale target) requires its input: visitors. The plan asserts 'no paid-ads dependence (free quiz is the organic top-of-funnel)' but the quiz is a destination, not a source — there is no task producing the audience/distribution (list, social, partnerships, content). 'Cold stranger to a paid sale' is claimed with no upstream producer of the cold stranger."

  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "Affiliate program infrastructure as a precondition for the listed 'affiliate terms'"
    severity: low
    confidence: medium
    rationale: "Core build Day 2 lists 'affiliate terms' as an output, but no task produces affiliate tracking, payout, or recruitment — the terms reference a program with no producer. Low severity because affiliates are not on the critical path to first sale."

  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "An identified source for the 5-lens 'expert panel' human reviewer(s) feeding Premium's review SLA"
    severity: high
    confidence: high
    rationale: "Premium pillar 2 and the risk mitigation both depend on output being 'expert-reviewed' / run through a panel with a turnaround SLA, and the Monthly Sequencing Room is 'performed by human + Engine together.' The Critic Skills Pack provides the framework, but no task or supplied resource produces the human expert capacity/time required to honor a recurring monthly SLA. The recurring 'result people pay monthly for' has a labor input with no declared producer."

  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "Resolution of the conflicting build-priority ordering for the Lead Magnet vs. Tripwire"
    severity: medium
    confidence: high
    rationale: "Section 1 states the Lead Magnet is 'Build priority: #3' and the Tripwire is '#2,' while the BUILD TIMELINE table sequences Tripwire as order 2 (Day 3) and Lead Magnet as order 3 (Day 4) — internally consistent there — but Section 2 also calls the Tripwire 'carved immediately after the core,' i.e. before the lead magnet, while Section 1 calls the lead magnet 'carved from the core after the Engine and tripwire exist.' The dependency graph is consistent only if both extractions strictly follow the core; this should be confirmed since both claim to be a 'carve-out of the core' and the core is not fully locked until Day 2."

  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "Quiz-result-archetype → tripwire/core mapping as a produced artifact the funnel logic consumes"
    severity: medium
    confidence: medium
    rationale: "The Lead Magnet promises '5–6 result archetypes, each mapped to a first-move teaser' and a result→tripwire CTA, and the DFY claims engagements 'sharpen the archetypes powering the cheaper tiers.' The archetype set is an input consumed by quiz scoring, result pages, and downstream personalization, but the only producer task is 'Author 5–6 archetypes' folded into a <1-day build — the scoring logic that maps 7 answers to one of 6 archetypes is an output with no explicit producer step."

  - lens: "Lens 4 — Precondition/Dependency Closure"
    missing: "Sales pages for the Tripwire and Premium as produced artifacts"
    severity: medium
    confidence: medium
    rationale: "The Core build explicitly produces a 'sales page' (Day 2) and Premium produces one (Day 3), but the Tripwire's required conversion surface is only an 'interpretation guide with CTA to the core' — there is no producer for a $27 checkout/sales surface that converts the free-quiz lead. The funnel edge quiz→$27 sale needs a buy page that no task creates."