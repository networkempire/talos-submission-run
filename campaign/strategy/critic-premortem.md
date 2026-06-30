gaps:
  - lens: Pre-mortem
    missing: Quiz scoring logic and archetype-to-result mapping — the actual decision rules that turn 7 answers into a "tailored" archetype + #1 move
    severity: high
    confidence: high
    rationale: The entire funnel's trust hinges on the quiz result feeling "obviously tailored — not a generic horoscope." If executed fully but the scoring is shallow, a skeptical buyer instantly detects the generic-horoscope failure, the Reciprocity/IKEA effect inverts into proof of vaporware, and every downstream tier collapses. No task defines or stress-tests the scoring engine. This is the most plausible single cause of disaster: the lead-with-output doctrine has no actual output-generation mechanism specified.

  - lens: Pre-mortem
    missing: Proof-seeding execution plan — concrete beta pilot recruitment, case-capture, and testimonial-collection workflow with owners and deadlines
    severity: high
    confidence: high
    rationale: The plan repeatedly states proof "is being seeded via beta pilots and founding pre-sale buyers," but no task actually recruits pilots, captures results, or produces the first testimonials/screenshots. Disaster scenario: launch goes live, "zero proof" never becomes "some proof," and the $497/mo and DFY tiers (which need proof to justify high stakes) never convert. The plan treats seeded proof as a given precondition with no producing task.

  - lens: Pre-mortem
    missing: Resolution of the $97-own-it vs $497/mo-subscription contradiction — the actual message/mechanic that survives the buyer noticing the reversal
    severity: high
    confidence: medium
    rationale: The plan itself names this as "the central tension of the entire funnel" and the section is truncated before delivering the resolution. If the funnel ships and the recurring-tier framing fails, the buyer feels baited ("you just told me to never subscribe"), reactivating the exact "burned before" wound the whole strategy is built to avoid — turning the funnel's signature buyer into its angriest detractor. No verified task closes this.

  - lens: Pre-mortem
    missing: Substantiation file for the "fractional CMO at $5K–$22K/mo" anchor and all comparator claims
    severity: high
    confidence: medium
    rationale: The plan instructs anchoring $97 against a five-figure retainer using "real, sourced comparators only" — but provides no task to source/document them. Disaster: an unsourced anchor + "Domination" results-branding draws a legal/ASA-style challenge or simply reads as inflated to a cynical buyer, destroying credibility at the funnel's center of gravity. The guardrail is stated; the evidence-gathering task is absent.

  - lens: Pre-mortem
    missing: Refund/chargeback handling and guarantee-abuse plan for the stacked money-back guarantees ($27, $97, presumably $497/mo)
    severity: medium
    confidence: medium
    rationale: Risk-reversal via money-back guarantees is load-bearing at three tiers. Failure mode: high refund or chargeback rates on a digital "owned" product (easily copied, then refunded) silently erode margin and trigger payment-processor flags that can freeze the account mid-launch. No task defines refund operations, fulfillment-after-refund policy, or processor-risk monitoring.

  - lens: Pre-mortem
    missing: Cold-traffic acquisition source feeding the top of funnel — where the first quiz-takers actually come from
    severity: high
    confidence: medium
    rationale: The whole ladder is gated on quiz starts, yet the visible content depends on SEO ("searchable") and organic share, which produce near-zero volume at launch. Disaster: an elegant funnel with no one entering it. Pre-mortem's strongest catch here is an end-stage silence: no paid-acquisition, partnership, or list-borrowing task to bootstrap the cold cohort before organic compounds.

  - lens: Pre-mortem
    missing: Defined launch-failure thresholds and a kill/pivot decision rule (e.g., minimum quiz→$27 and $27→$97 conversion before scaling spend)
    severity: medium
    confidence: medium
    rationale: With multiple sequential conversion gates, the realistic disaster is silent compounding leak — each step loses 90%+ and the team keeps pushing traffic into a broken middle. Nothing in the visible plan sets go/no-go conversion floors, a measurement window, or an escalation trigger to stop the bleed.

  - lens: Pre-mortem
    missing: Deliverability and email-gate dependency plan (sender domain warm-up, spam-compliance) for a funnel whose Tier 0 "price" is the email
    severity: medium
    confidence: medium
    rationale: Every result reveal and the entire email sequence are gated behind email capture and delivery. If welcome/result emails land in spam or the new sending domain is throttled, the Zeigarnik open-loop is never closed and the funnel breaks at its first paid handoff — a quiet, high-impact failure with no preventing task shown.

  - lens: Pre-mortem
    missing: Single-product-IP concentration risk mitigation — what happens if the core "decision/sequencing" mechanic is judged thin or wrong by early buyers
    severity: medium
    confidence: low
    rationale: "One IP at five depths" means a single point of failure: if the prescribed sequences don't actually help a buyer's real situation, the flaw propagates across all five tiers simultaneously and there is no fallback offer. No task validates the mechanic's real-world efficacy with target users pre-launch (beyond copy-testing for clarity).

note: Two source documents are truncated (the Tier 3 resolution and the content-strategy channels/topics), so some of the above may be addressed in unseen sections — flagged to human rather than treated as confirmed omissions where confidence is medium/low.