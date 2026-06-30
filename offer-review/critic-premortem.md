gaps:
  - lens: Pre-mortem
    missing: A delivery/fulfillment mechanism for instant access (payment processor → license/access provisioning → hub duplication for each buyer). The plan repeatedly promises "instant delivery" and "you're inside the hub right away" but no task builds or tests the automated checkout→access pipeline.
    severity: high
    confidence: high
    rationale: Disaster scenario — paid buyers during the F&F/Early-Bird window receive no access or broken access, generating refunds, chargebacks, and reputational damage at exactly the moment proof is being captured. "Instant delivery" is a core promise with no producing task; a launch that sells before delivery works fails on contact with the first sale.

  - lens: Pre-mortem
    missing: Refund-abuse / margin-protection guardrail given the "30-day no-questions refund + keep every keepable bonus" structure. No task models the worst case where buyers take all keepable assets (interpretation guide, sequence map, template pack, books, swipe file, mini-tool) then refund.
    severity: medium
    confidence: medium
    rationale: Disaster scenario — because nearly the entire deliverable is flagged keepable-on-refund, a rational buyer can extract 100% of value and refund at $48.50, especially during low-trust cold traffic. Nothing caps this, gates high-value bonuses behind non-refund, or monitors refund rate as a kill metric.

  - lens: Pre-mortem
    missing: A traffic/reach acquisition and conversion-rate plan. The pre-publish checklist asks for a "reach figure" but no task generates or buys traffic, and no funnel conversion assumptions are stated.
    severity: high
    confidence: high
    rationale: Disaster scenario — the offer is published, the delivery works, the proof exists, and nobody arrives. A smoke test/founding pre-sale "collecting real dollars" (G17) is meaningless without a quantified traffic source feeding it. The plan gates the build on dollars but never builds the mechanism that produces buyers.

  - lens: Pre-mortem
    missing: Legal/compliance review of guarantee terms, refund mechanics, trademark usage (™ on Domination Engine, Domination Matrix, Domination Command Room, 5-Lens, AI Marketing Move Finder), and income/results claims.
    severity: medium
    confidence: medium
    rationale: Disaster scenario — unregistered ™ marks invite infringement or cease-and-desist exposure, and an income-adjacent offer with a public guarantee can trigger consumer-protection/FTC scrutiny. The disclaimer addresses results-may-differ but no task validates the legal enforceability of the trademarks or guarantee terms.

  - lens: Pre-mortem
    missing: A circular-dependency / chicken-and-egg resolution between the proof gate (G5: ≥3 seed results before selling) and the revenue gate (G17: real dollars before full build). No task sequences how you get paying pilots to generate proof when proof is required to sell.
    severity: high
    confidence: medium
    rationale: Disaster scenario — the launch deadlocks: you cannot ethically sell without proof, but you cannot capture proof without users who paid/used the product. The plan names both gates but no task defines the bootstrap path (free pilots? founder-network beta?) to break the loop, so the project stalls indefinitely at "TODO (human)."

  - lens: Pre-mortem
    missing: Support / customer-success and complaint-handling capacity, especially for the $497/mo Command Room SLA and the DFY tier's 90-day co-pilot.
    severity: medium
    confidence: medium
    rationale: Disaster scenario — premium and DFY buyers churn or post public complaints when the single-builder bottleneck (acknowledged in G9) can't meet the review SLA or co-pilot commitments. Capacity is capped for seats but no task provisions who answers tickets, handles refunds, or staffs the SLA — the bottleneck is named as scarcity but never resolved as an operational risk.

  - lens: Pre-mortem
    missing: A measurable success/kill-criteria definition for the smoke test (target units, conversion %, refund-rate threshold) and a go/no-go decision rule.
    severity: medium
    confidence: high
    rationale: Disaster scenario — the founding pre-sale collects "some" dollars, the team rationalizes weak demand as success, and the full build proceeds into a market that didn't actually validate. "Real dollars before scale" (G17) has no numeric threshold, so the gate cannot actually fail and provides false safety.

  - lens: Pre-mortem
    missing: Price-integrity / discount-anchoring exposure on the $97 retail with steep ramp ($48.50 F&F). No task validates that $97 is a defensible anchor or that the perceived value (still all TODO) will exceed price by the margin the method requires.
    severity: low
    confidence: medium
    rationale: Disaster scenario — the total perceived value is sold as large but every value cell is TODO; if assigned values turn out thin, the "irresistible" math collapses and the discount ramp looks like a permanently-discounted low-ticket product rather than a real saving. The plan correctly blocks publishing on this but has no task to pressure-test whether the value will actually clear the bar.