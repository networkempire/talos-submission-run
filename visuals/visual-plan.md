# Domination Engine™ — Visual & Video Plan

*For the AI Marketing Operating System product page + campaign*
*Last updated: June 30, 2026*

---

## 0. Visual Strategy & Brand Direction

**The central visual idea:** *Order out of chaos.* Every asset must dramatize the core promise — going from "drowning in AI marketing noise" to "one clear, sequenced move." Visually this means **a recurring before→after motif**: tangled/scattered → single illuminated path.

**Why this matters for this buyer:** The owner-operator is fatigued, skeptical of "another tool," and burned by vaporware. The visual system must *feel like judgment and clarity*, not hype. Lead with **output** (a diagnosed move, a sequence, a workflow), never with stock "AI brain" clichés.

### Art direction principles
- **Anti-hype, pro-clarity.** No glowing blue brains, no robot hands. We sell sequencing and judgment.
- **Show the artifact.** Whenever possible, render the actual output: the #1 move card, the 5-move sequence, the copy-paste workflow block.
- **Owned, not rented.** Visual language of *ownership* — a vault, a blueprint, a command room — not a subscription meter.
- **Operator's desk, not a corporate boardroom.** This is a solo-to-10-person business owner. Real, lived-in, capable — not glossy enterprise.

### Color & type system (drives all SVGs + image prompts)
- **Ink Black** `#0B0E14` — backgrounds, authority
- **Signal Gold** `#E8B33D` — the "illuminated move," CTAs, the single path
- **Command Teal** `#1FB6A6` — system/UI accents, "engine running"
- **Fog Gray** `#9AA4B2` — the noise/chaos state, secondary text
- **Paper White** `#F5F7FA` — clean output surfaces
- **Type:** Geometric sans for headlines (e.g. Space Grotesk / Satoshi), monospace for workflow/code blocks (e.g. JetBrains Mono) to signal "copy-paste, tool-agnostic."

---

## 1. Generated Graphics (SVGs)

These are vector assets — to be produced as clean, on-brand SVGs. Each entry: **what it is**, **where it goes**, **spec**.

### 1.1 Hero SVG — "The Decision Layer"
- **Concept:** Left third = chaos field of ~40 faint Fog Gray scattered nodes/labels (tool logos abstracted, prompt snippets, arrows pointing everywhere). A vertical "decision layer" seam runs down the middle. Right side = a single Signal Gold node labeled **"Move #1"** with a clean numbered sequence (1→2→3→4→5) descending below it in Command Teal.
- **Where it goes:** Top of the $97 Engine sales page (right of the headline) and the homepage hero. The animating version (CSS) draws the gold path last, on scroll-in.
- **Spec:** 1440×900 viewBox, responsive; transparent background variant + Ink Black background variant. Keep text live (not outlined) for one localized variant.

### 1.2 OG / Social Share Card
- **Concept:** Ink Black background. Centered headline: **"Stop collecting AI tools. Get the next move."** Below: a horizontal 5-node sequence with node #1 glowing gold. Bottom-left lockup: *Domination Engine™ — The AI Marketing OS*.
- **Where it goes:** OpenGraph/Twitter meta image for every shared URL (quiz, triage, Engine, Command Room). 1200×630.
- **Spec:** Two variants — generic (Engine) and quiz-specific ("What's your #1 AI marketing move? Take the 2-min quiz.").

### 1.3 Social Square A — "The Five Doses" (value ladder)
- **Concept:** Vertical staircase of 5 steps rising left→right: FREE quiz → $27 Triage → $97 Engine → $497/mo Command Room → DFY Install. Same gold path threading through all five steps to communicate "one IP, five depths."
- **Where it goes:** Instagram/LinkedIn feed post; "how it works" section anchor image on the page.
- **Spec:** 1080×1080. High-contrast, legible at thumbnail size — step labels must read on mobile.

### 1.4 Social Square B — "Prompt Pack vs. Decision Layer"
- **Concept:** Split square. Left (Fog Gray, "Prompt Pack"): a messy pile of 200 prompt cards, caption *"Inventory. You still decide."* Right (Gold/Teal, "Domination Engine"): one card that says *"Do this next →"* with a sequence, caption *"A decision. Already made."*
- **Where it goes:** Paid social hook, objection-handling carousel slide 1, comparison section on page.
- **Spec:** 1080×1080 + 1080×1350 (portrait) variant for Stories/Reels cover.

### 1.5 Feature Icon Set (line icons, 1 stroke weight, gold-on-ink)
A cohesive 6-icon set for the feature/benefit grid on the $97 page:
1. **Diagnose** — magnifier over a node cluster (maps to "diagnoses your situation")
2. **Sequence** — numbered 1-2-3 path (maps to "what order")
3. **Copy-paste workflow** — clipboard with monospace lines (maps to "tool-agnostic LLM workflows")
4. **Tool-agnostic** — plug fitting multiple sockets / no-lock-in (maps to "any LLM")
5. **Owned asset** — a vault/key (maps to "$97 one-time, you keep it")
6. **Orchestrator** — concentric rings routing to one output (the proprietary decision layer)
- **Where they go:** Feature grid on the Engine page; repeated small in the comparison table and ladder section.
- **Spec:** 64×64 and 128×128, single stroke, consistent corner radius; gold default, teal hover state.

---

## 2. Photography / Imagery

Each entry includes a **stock search query** (Unsplash/Pexels) and an **on-brand text-to-image prompt** (DALL·E / Flux / SD). These are ready to feed the image model MCP.

### 2.1 Hero backdrop (behind/beside hero SVG)
- **Use:** Subtle environmental layer behind the hero — an operator's real workspace, dim, focused, capable. Not the focal point; the SVG sequence is.
- **Stock search query:** `small business owner working late laptop dark desk focused`
- **Text-to-image prompt:**
> "Cinematic photo of a solo small-business owner at a clean modern desk at dusk, single warm desk lamp, looking calm and focused at a laptop, dark moody background with deep navy and ink-black tones, one warm gold light accent, shallow depth of field, no visible screen UI, professional but lived-in, editorial photography, 35mm, high detail. Negative: stock-photo smile, robots, glowing brain graphics, blue tech cliché."

### 2.2 Founder portrait
- **Use:** "Who's behind this / why trust the judgment" section near the Engine offer and on the DFY page (judgment is the product — a credible human matters).
- **Stock search query:** `founder portrait dark background natural light confident casual`
- **Text-to-image prompt:**
> "Authentic environmental portrait of a marketing operator/founder in their late 30s, casual smart attire, leaning against a desk in a softly lit studio-office, dark ink-black background with a single gold rim light, direct confident gaze, approachable not corporate, editorial magazine style, 50mm, natural skin texture. Negative: overly polished, fake smile, suit-and-tie corporate, AI artifacts."
- **Note:** If a real founder exists, use a real photo. AI-generated portraits should **not** be passed off as a real person; use only as placeholder/abstracted.

### 2.3 Lifestyle / "before" state (the chaos)
- **Use:** Problem section ("you're drowning in AI marketing noise") and as a paid-social hook frame.
- **Stock search query:** `overwhelmed entrepreneur too many browser tabs sticky notes cluttered desk`
- **Text-to-image prompt:**
> "Overhead photo of a cluttered desk overwhelmed with sticky notes, scattered notebooks, a laptop showing too many open tabs, coffee cups, a faint look of decision fatigue — muted desaturated Fog Gray palette, slightly chaotic composition, documentary realism, natural window light. Negative: tidy, cheerful, gold accents (keep this frame intentionally drab to contrast the 'after')."

### 2.4 Lifestyle / "after" state (the clarity)
- **Use:** Pairs with 2.3 as the transformation; testimonial/outcome section.
- **Stock search query:** `relaxed business owner one notebook clean desk morning coffee calm`
- **Text-to-image prompt:**
> "Photo of the same desk now calm and ordered: a single open notebook with one clear handwritten plan, a closed laptop, warm morning light, a single gold sticky note that reads 'Do this next', composed and minimal, warm and confident mood, editorial, shallow depth of field. Negative: clutter, multiple screens, stress cues."

### 2.5 Product / screens — the actual output artifacts
- **Use:** This is the most important imagery — *show the output*. Used in the "what you get" section for the $27 Triage and $97 Engine, and in the demo video.
- **Stock search query (background/device only):** `clean macbook on desk minimal mockup top view`
- **Text-to-image prompt (device + clean composition; UI added in post/SVG overlay):**
> "Clean product mockup: a laptop and tablet on a Paper White desk surface, top-down and three-quarter angles, soft even studio light, lots of negative space for UI overlay, Ink Black and Signal Gold brand accents in props only, crisp commercial product photography. Negative: busy background, distracting reflections, hands."
- **Overlay note:** Composite the **actual artifacts** onto these mockups (do not hallucinate UI): the **Move Finder quiz result card** (archetype + #1 move), the **5-Move Triage sequence**, and a **copy-paste monospace workflow block** in a Notion/Sheets hub. These overlays come from SVG §1.1 / §1.5 styling.

### 2.6 Command Room imagery (for $497/mo tier)
- **Use:** Command Room landing section — sell the "living, reviewed engine + monthly drops + live room."
- **Stock search query:** `modern mission control room dark screens warm lighting`
- **Text-to-image prompt:**
> "Atmospheric photo of a sleek, dark 'command room' workspace, a single curved monitor glowing with a calm dashboard, warm gold and teal accent lighting, sense of an expert standing by, premium and reassuring, cinematic, no readable text on screen. Negative: cold sterile data-center, NASA cliché, lens flare overload."

---

## 3. Video

Two short videos: **(A)** a 25-30s explainer/demo for the page + paid traffic, and **(B)** a 12-15s social hook clip for Reels/Shorts/TikTok. Each includes storyboard, script/VO, and **ready-to-run Pika + Higgsfield prompts**.

---

### VIDEO A — 28s Explainer / Demo: "From Noise to Next Move"

**Goal:** Convert cold/warm traffic to the FREE quiz or $27 triage by demonstrating the mechanic (output, not promises). Lives on the Engine page hero and runs as a paid pre-roll/feed ad.

#### Storyboard (scene by scene)

| # | Time | Visual | On-screen text |
|---|------|--------|----------------|
| 1 | 0–4s | Fast push-in on a chaotic Fog-Gray field of dozens of floating AI tool names, prompt snippets, arrows pointing everywhere. Overwhelming. | "Too many AI tools. Too many prompts." |
| 2 | 4–8s | Operator at desk, head in hands, then looks up. Tabs/noise reflected dimly. | "Still don't know what to actually do next?" |
| 3 | 8–13s | The noise field collapses inward through a vertical "decision layer" seam — chaos funnels into one point. Gold light ignites. | "Meet the Domination Engine™." |
| 4 | 13–19s | The single Gold node resolves into a **Move #1 card**, then a clean 1→2→3→4→5 sequence draws downward in teal. | "It tells you the #1 move — and the next 4, in order." |
| 5 | 19–24s | Card flips to a **copy-paste monospace workflow** block; a cursor selects it, "Copied" pings. Runs in a generic LLM window (no branded tool). | "Plus copy-paste workflows that run in any AI tool you already have." |
| 6 | 24–28s | Logo lockup on Ink Black, gold path underline. CTA button animates in. | "Find your #1 move — free. Take the 2-min quiz." |

#### Script / Voiceover
> "You don't need more AI tools. You need to know what to do next. The Domination Engine diagnoses your exact situation, hands you the number-one move — and the next four, in the right order. Then it gives you copy-paste workflows that run in any AI tool you already have. No new subscription. You own it. Find your number-one move free — take the two-minute quiz."

*(VO ~26s at a calm, confident pace. Tone: a sharp operator who's done the thinking for you. Music: minimal, building, resolves on a clean note at the gold reveal.)*

#### Pika prompt (ready to run)
> "28-second cinematic product explainer. Scene 1 (0-4s): dense cloud of floating gray text labels and arrows in chaotic motion on an ink-black background, claustrophobic, fast push-in. Scene 2 (4-8s): a focused small-business owner at a dark desk looking up from a laptop, warm single lamp. Scene 3 (8-13s): the gray chaos funnels inward into one glowing gold point of light, smooth collapse transition. Scene 4 (13-19s): a single gold 'Move #1' card materializes, then a clean teal numbered sequence 1 to 5 draws downward. Scene 5 (19-24s): the card flips to a monospace text/code block, a cursor highlights it, subtle 'copied' flash. Scene 6 (24-28s): minimal logo lockup on ink-black with a gold underline and a button. Palette: ink black #0B0E14, signal gold #E8B33D, command teal #1FB6A6. Cinematic, premium, smooth camera moves, no text artifacts, 16:9."

#### Higgsfield prompt (ready to run)
> "Premium SaaS explainer, 16:9, 28s. Mood: clarity emerging from chaos. Beat 1: swarming gray particles and floating UI labels in turbulent motion, dark moody backdrop — use aggressive push-in / dolly. Beat 2: live-action style shot, entrepreneur at a moody desk, soft warm key light, subtle rack focus to camera. Beat 3: vortex/funnel transition pulling all chaos into a single gold spark, ease-in-out. Beat 4: elegant motion-graphic reveal of a gold card and a descending teal 1–5 step sequence, kinetic but restrained. Beat 5: macro on a monospace workflow block with a selection sweep and a quick highlight pulse. Beat 6: clean brand lockup, gold accent line wipes in. Color grade: deep teal-and-gold on near-black, high contrast, filmic. Camera: confident, motivated moves only. Avoid: glowing-brain or robot clichés, garbled text."

---

### VIDEO B — 14s Social Hook: "Prompt Pack vs. A Decision"

**Goal:** Stop the scroll on Reels/TikTok/Shorts, dramatize the differentiator (inventory vs. judgment), drive to the quiz link. Vertical 9:16.

#### Storyboard (scene by scene)

| # | Time | Visual | On-screen text |
|---|------|--------|----------------|
| 1 | 0–3s | POV hands dumping a giant stack of "200 AI prompts" cards on a desk; they spill everywhere. | "Bought another prompt pack?" |
| 2 | 3–6s | Operator stares at the pile, paralyzed. Cards still scattering. | "Cool. Now WHICH one? In what order?" |
| 3 | 6–10s | Snap cut: pile vanishes (gold flash). One gold card slides into frame: **"Do this next →"** with a small 1-5 sequence. | "A decision layer — not more inventory." |
| 4 | 10–14s | Card → quick monospace workflow → logo + CTA. | "Take the free 2-min quiz. Get your #1 move." |

#### Script / Voiceover (punchy, creator-style)
> "Another prompt pack? Great — now which one do you run, and in what order? Prompts are inventory. You still have to decide. The Domination Engine makes the decision: your number-one move, the next four in sequence, and the workflows to run them. Take the free quiz — link in bio."

*(VO ~13s, energetic, slightly confrontational hook. Captions burned in for sound-off viewing — essential for this format.)*

#### Pika prompt (ready to run)
> "14-second vertical 9:16 social hook video. Shot 1 (0-3s): top-down POV of hands dropping a tall messy stack of paper cards labeled with prompt snippets onto a desk, cards scattering, energetic. Shot 2 (3-6s): a person staring at the messy pile looking overwhelmed, quick zoom. Shot 3 (6-10s): bright gold flash, the pile disappears, a single clean gold card slides in reading 'Do this next' with a tiny teal 1-to-5 step row. Shot 4 (10-14s): card morphs into a monospace workflow block, then a bold logo lockup and call-to-action button. Palette ink black, signal gold #E8B33D, command teal #1FB6A6. Fast snappy cuts, punchy, high energy, social-ready, clean text. 9:16 vertical."

#### Higgsfield prompt (ready to run)
> "Vertical 9:16, 14s, fast-paced social hook. Beat 1: dynamic top-down shot, hands dropping an overflowing stack of prompt cards, chaotic spill, quick whip movement. Beat 2: punch-in on an overwhelmed operator's face, handheld feel. Beat 3: hard cut with a gold light burst, everything clears, a single gold 'Do this next' card snaps into place with a kinetic teal 1–5 sequence. Beat 4: card-to-workflow morph, then a snappy brand lockup with CTA. Grade: high-contrast gold-on-black, vivid, scroll-stopping. Energy: TikTok/Reels native, quick cuts, motivated whips. Avoid: slow pacing, tiny illegible text, AI-brain clichés."

---

## 4. Asset → Placement Map (quick reference)

| Asset | Quiz (FREE) | $27 Triage | $97 Engine page | $497 Command Room | DFY page | Paid social |
|-------|:----:|:----:|:----:|:----:|:----:|:----:|
| Hero SVG (1.1) | ✓ | ✓ | ✓ (primary) | | | |
| OG card (1.2) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Square A – ladder (1.3) | | | ✓ | ✓ | | ✓ |
| Square B – vs. prompt pack (1.4) | | ✓ | ✓ | | | ✓ (primary) |
| Feature icons (1.5) | | ✓ | ✓ (primary) | ✓ | ✓ | |
| Hero backdrop photo (2.1) | ✓ | | ✓ | | | |
| Founder portrait (2.2) | | | ✓ | | ✓ (primary) | |
| Before/after lifestyle (2.3/2.4) | ✓ | ✓ | ✓ | | | ✓ |
| Product/screens (2.5) | | ✓ (primary) | ✓ (primary) | ✓ | | ✓ |
| Command Room photo (2.6) | | | | ✓ (primary) | | |
| Video A – explainer | | ✓ | ✓ (primary) | | ✓ | ✓ |
| Video B – social hook | ✓ (drives traffic) | | | | | ✓ (primary) |

---

## 5. Production Notes & Guardrails

- **Lead with output everywhere.** The single highest-converting visual is the *real artifact* (Move #1 card + 5-move sequence + copy-paste workflow). Prioritize §2.5 and the §1.1 hero over any abstract imagery.
- **No AI/tech clichés.** Banned: glowing brains, robot hands, generic blue circuit boards, humanoid robots. They undercut the "judgment, not hype" positioning and read as vaporware to a burned buyer.
- **Tool-agnostic must be visible.** Render workflows in a *generic* LLM window / monospace block, never a single branded vendor UI — this reinforces "no lock-in."
- **Ownership cue for $97.** Wherever the $97 core appears, include the vault/key icon (1.5 #5) and "you keep it" language visually — directly answers subscription-fatigue objection.
- **Recurring honesty for $497.** Command Room visuals (2.6) should depict *living/reviewed value* (a person reviewing real output, monthly drops) so the recurring price reads as structurally justified, not a "tool you'll cancel."
- **Captions on all video.** Both videos ship with burned-in captions; Video B especially is built for sound-off.
- **Real humans:** Do not present AI-generated portraits as a real founder/customer. Use real photography for any claimed person; AI portraits are placeholder-only.
- **Localization-ready SVGs:** Keep headline text as live text in at least one variant of the hero and OG card so copy can be A/B tested without re-rendering.
