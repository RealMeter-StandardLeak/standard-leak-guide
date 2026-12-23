**TECHNICAL WHITE PAPER**

# The Essential Return of Helium Leak Testing: Comparing the Size of Leak Holes
## — Three-Piece Verification and the Helium-Reduction Paradigm

*Based on first principles: verification determines reliability — the 10× to 100× helium reduction is merely a by-product*

**RealMeter Instruments (Shanghai)**
V7.0 Official Release · Ten Chapters · December 2026

---

> If helium supply were restored tomorrow at yesterday's price, how much of today's work on helium reduction would still be worth doing?
> Starting from the nature of tightness testing, this white paper presents the equivalent leak-aperture comparison method and the three-piece verification system developed by RealMeter. Even a factory that decides to use pure helium forever should still ask: on what grounds do we trust this leak-testing line today?

---

## Contents

- Prologue: From *The Three-Body Problem* to Leak Detectors — Mystery Comes from Ignorance, Common Sense from Understanding
- Executive Summary
- Chapter 1 The Helium Supply-Chain Crisis: From Price Volatility to Structural Shortage
  - 1.1 The 2026 Middle-East Geopolitical Shock and Qatar's Helium Supply
  - 1.2 Global Helium Supply-Demand Structure and Price Transmission
  - 1.3 The Structural Fragility of China's Helium Supply
- Chapter 2 Physical First Principles: Equivalent-Aperture Comparison — the Nature of All Tightness Testing
  - 2.1 From "Pure-Helium Faith" to "Forced Helium Reduction": Three Cognitive Postures
  - 2.2 Physical Reality: How Large an Equivalent Leak Hole Is a Workpiece Allowed to Have?
  - 2.3 The Four-Layer Framework: From Physical Reality to Instrument Readout
  - 2.4 The Binary-Decision Nature of Production-Line Leak Testing
  - 2.5 The Prerequisite for Comparison: Order Preservation, Not Linearity
  - 2.6 Air Leak Testers Have Long Proven That Non-Helium Gases Compare Apertures Reliably
  - 2.7 The Cognitive Error of Pure-Helium Faith: Concentration Anxiety Is Not Reliability Anxiety
- Chapter 3 The Equivalent-Aperture Relative-Comparison Method: Three-Piece Verification and Concentration-Stepping
  - 3.1 "Blind Faith in the Instrument" and "Forced Reduction": Two Dangerous Modes on Production Lines
  - 3.2 The Three-Piece System (Q₀+OK+NG): The Gold Standard of Tightness Testing
  - 3.3 Feasibility and Core Conditions of the Three-Piece System
  - 3.4 Concentration-Stepping: Finding the Minimum Working Concentration (MWC)
  - 3.5 The Same Set of Calibrated Leaks, a Different Gas — Do We Need Conversion?
  - 3.6 Why the Three-Piece System Is Also the Best Choice Under Pure Helium
- Chapter 4 Turning the Leak Boundary on Drawings into a Physical Object
  - 4.1 When Customers Specify Both Pressure and Leak Rate, Where Is the Difficulty?
  - 4.2 How RealMeter Hits the Leak-Rate Target at a Specified Pressure
  - 4.3 Seven Calibrated Leaks, Two Sets of Calibration Records
- Chapter 5 The Active Noise-Reduction Effect of Low-Concentration Helium
  - 5.1 Causes and Quantification of Ambient Helium Contamination
  - 5.2 Memory Effect After Gross Leaks and Recovery Time
  - 5.3 Baseline Stability Improvement and False-Alarm Reduction
- Chapter 6 Tiered Helium-Reduction Plan: Three-Piece Measurement as the Final Authority
  - 6.1 The 10⁻⁴ mbar·L/s Range: Check Existing Sorting Margin First
  - 6.2 The 10⁻⁵ mbar·L/s Range: The Core Application Zone
  - 6.3 The 10⁻⁶ mbar·L/s Range: Where an Appropriate Concentration Is Needed
  - 6.4 If the Helium Signal Doubles, Is the Hole Twice as Large?
  - 6.5 Common Customer Concerns: Mixture Uniformity, Mixture Accuracy, and Helium Recovery
- Chapter 7 Engineering Implementation Path
  - 7.1 Phase 1: Establishing the Three-Piece Baseline (1–2 Weeks)
  - 7.2 Phase 2: Concentration-Stepping Verification (2–4 Weeks)
  - 7.3 Phase 3: Line Deployment and Continuous Monitoring
  - 7.4 Implementation Notes for the Sniffer and Pressure Accumulation Methods
- Chapter 8 Economic Analysis
- Chapter 9 Strategic Significance: Cost-Plus-Performance and Supply-Chain Security
  - 9.1 Cost Reduction and Performance Gain
  - 9.2 Supply-Chain Security and Control over Helium Usage
  - 9.3 From "Catching Up" to "Defining the Standards"
- Chapter 10 Applicability, Risk Boundaries, and Honest Disclosure
  - 10.1 Applicability of Testing Methods
  - 10.2 Temperature Effects
  - 10.3 Coordination with Industry Standards
  - 10.4 Concentration-Fluctuation Control
  - 10.5 Applicability Boundaries of Helium Recovery
- Epilogue: Physics Not Only Exists — It Is Beautiful
- References
- Appendix: V6.0 → V7.0 Revision Notes

---

# Prologue: From *The Three-Body Problem* to Leak Detectors — Mystery Comes from Ignorance, Common Sense from Understanding

In Liu Cixin's *The Three-Body Problem*, Wang Miao puts on 3K glasses and watches the cosmic microwave background flicker on a predicted schedule. A countdown meant for one person's eyes is somehow written across the entire sky.[11]

An experimentalist has every reason to trust what he observes again and again. But what if someone can interfere with the observation itself? The flicker Wang Miao saw was real. The doubt it planted in his mind, however, was exactly the trap laid for him.

The leak-testing industry is living through a similar "three-body moment."

Imagine a quality manager receiving two process-change applications. The first asks to reduce the helium concentration from 100% to 80%. He picks up his pen and writes four words: **Prove it.** The second asks to restore pure helium. Almost without hesitation, he is ready to sign.

Both applications concern the same two concentrations. One demands evidence; the other gets a free pass on common sense. The manager pauses. He realizes he has never once asked: **back when we used pure helium, how did we prove this line was reliable?**

For decades, engineers simply got better at using helium. Only when supply tightened did we get the chance to re-examine a long-held premise. Pure helium has irreplaceable value for certain tiny leaks. But can it prove for us that today's fixture seals are sound, that instrument sensitivity has not drifted, and that out-of-limit parts really landed in the reject bin?

That question brings us back from the gas cylinder to the workpiece: **how large a leak hole is a workpiece actually allowed to have?**

RealMeter's three-piece verification starts exactly from this question. Give the allowed hole a physical representative. On either side of it, place a sample known to pass and a sample known to fail. Then let the leak-testing system that judges tens of thousands of parts every day pass a test of its own first.

Even a factory determined to use pure helium forever now has something worth doing on tomorrow's morning shift.

# Executive Summary

In March 2026, Qatar's helium production was interrupted. For a continuously running leak-testing line, the price increase can at least be booked; what happens after the last cylinder is empty is much harder to explain to customers.[7]

Out of this supply crisis, RealMeter asks a more fundamental question: **what is tightness testing actually comparing?** A crack or a cluster of micro-holes in a workpiece can, under specified reference conditions, be treated as one equivalent hole producing the same total leak. **Sorting means deciding whether that hole is larger than the hole the product is allowed to have.**

Reproduce the physical leak boundary with a calibrated leak, build the decision through order-preserving comparison against physical references under identical conditions, and verify the decision capability with known-good and known-defective samples — this is RealMeter's **three-piece verification**. Only with a way to test the line itself can we fairly ask: pure helium, low-concentration helium, air, or nitrogen — which of them can do the same job on this line?

**Keywords:** helium leak testing; equivalent-aperture comparison; three-piece verification; concentration-stepping; low-concentration helium; tightness testing; supply-chain security; physical first principles

> 💡 **Key Findings**
>
> - **First principles.** The essence of leak testing is comparing the size of equivalent leak holes. Once the product requirement is fixed, the choice of test gas and instrument remains open.
> - **Order preservation is the prerequisite of comparison.** Every form of tightness testing — pure helium, mixtures, air, nitrogen, pressure decay, differential pressure, mass flow — rests on the same premise: a leak beyond the allowed boundary must produce a response that lands stably on the far side of the boundary response. The premise applies equally to all methods; pure helium enjoys no exemption and was never asked to prove it. We do not rely on linearity — we only guard the order at the boundary.
> - **Pure helium must also be verified.** Higher concentration usually means stronger signal. But a factory still needs to know whether, at this shift's actual cycle time, a part just over the limit can actually be caught.
> - **The value of the three-piece system is independent of helium price.** Q₀ reproduces the allowed boundary; OK checks that good parts pass; NG checks that out-of-limit parts are actually rejected.
> - **From method to physical object.** Every drawing may bring a new pressure-leak-rate pair. RealMeter designs against both simultaneously, machines precisely, and values every unit individually — making the three-piece system usable on different production lines.
> - **The minimum working concentration is determined by test.** Verify step by step with the same three pieces, and re-check with near-limit products. Dropping from pure helium to 10% or 1% He at equal total charge volume means each part receives one tenth or one hundredth of the helium.
> - **The decision order has changed.** Verify the line first, then choose the gas strategy. Even if pure helium is kept in the end, the factory gains a daily way to confirm its sorting capability.

> 📌 **Scope of This Book**
>
> This book addresses sorting in industrial production. Where drawings, regulations, or customer agreements specify test methods or quantitative reports, those requirements prevail. The reduction figures in this book are conditional examples at equal total charge volume; each workstation must be verified individually. Boundaries for different applications are given in Chapter 10.

---

# Chapter 1 The Helium Supply-Chain Crisis: From Price Volatility to Structural Shortage

## 1.1 The 2026 Middle-East Geopolitical Shock and Qatar's Helium Supply

In March 2026, production at Ras Laffan Industrial City in Qatar was interrupted, jolting a supply chain that spans natural-gas liquefaction, helium extraction, cryogenic storage and transport, and factory consumption. Helium may account for only a few cents of a product's cost — but without those few cents of material, the product cannot be shipped at all.[7]

The U.S. Geological Survey (USGS) estimates 2025 global helium production at roughly 190 million cubic meters, of which Qatar supplied about 63 million cubic meters — about one third. That share measures how concentrated supply is. How much an interruption actually affects deliveries depends on its duration, inventories, and alternative sources.[6]

When prices rise, the purchasing manager asks what a cylinder costs. When supply stops, the production manager asks how many days the stockroom will last. At the third question, purchasing has to call process engineering: **how much helium does it actually take to pass one good product?**

## 1.2 Global Helium Supply-Demand Structure and Price Transmission

Take one factory using 3,000 standard cubic meters of helium per year. If the delivered price moves from CNY 60 to CNY 300 per cubic meter, annual purchasing cost jumps from CNY 180,000 to CNY 900,000. Now change the second condition: the price is negotiable, but the allocation is only half of normal. Where does the gap come from?

**Table 1-1 Two Versions of the Same Line's Account: Price Surge vs. Rationing (scenario estimate)**

| Condition | Original process | After change | Impact |
| --- | --- | --- | --- |
| Delivered helium price | CNY 60/m³ | CNY 300/m³ | Unit price ×5 |
| Annual pure-helium use 3,000 m³ | CNY 180,000 | CNY 900,000 | +CNY 720,000 |
| Keep pure helium, allocation halved | Full-year usage | Half-year usage | Remaining output at risk |
| Switch to verified 10% He | 3,000 m³ He needed | 300 m³ He needed | One tenth of the original allocation |

Note: volumes are converted to the same standard state. Assumes uniform year-round production with identical total charge volume; displacement, recovery, and supply losses are not counted. Prices are scenario assumptions.

## 1.3 The Structural Fragility of China's Helium Supply

Citing Longzhong data, Jovo Energy's annual report puts China's 2025 helium imports at about 4,913 tonnes, an import dependency of roughly 84.44%. Building domestic supply, diversifying import sources, and creating reserves all take time. Manufacturers can also change the arithmetic from the demand side.[8]

If one line can ship the same quantity of products with the same tightness requirements using only one tenth of the helium, then one unit of reserve supports ten units of testing. Not a single new plant is built on the supply side — yet the security on the demand side has changed. **But who proves that the products' tightness requirements are still being met?**

---

# Chapter 2 Physical First Principles: Equivalent-Aperture Comparison — the Nature of All Tightness Testing

## 2.1 From "Pure-Helium Faith" to "Forced Helium Reduction": Three Cognitive Postures

The flicker in *The Three-Body Problem* confronts the experimentalist with a hard question. You can trust what you saw — but do you know what it actually proves?

We have the same habit when facing a number on a leak detector. Drop the helium in the cylinder from 100% to 80%, and the number on the screen drops with it. Many people blurt out: accuracy has fallen.

The industry is lost in a similar fog. Three distinct cognitive postures exist today:

**Table 2-1 Three Cognitive Postures in Leak Testing**

| Posture | The choice faced | What they think | The question still to answer |
| --- | --- | --- | --- |
| Pure-helium holdouts | Keep pure helium even when the process could change | "With the best gas, quality is guaranteed." | What verifies today's line? |
| Forced reducers | Already running 80% or 60% He | "Make do for now; switch back when prices fall." | Did quality really degrade? By how much? |
| Three-piece verifiers | Let different processes face the same physical test | "Bring the just-passing and just-failing parts and try them." | Can the line separate them stably at the required cycle time? |

The group that needs the most attention is **the second — the forced reducers**. Under cost pressure, these factories have already cut helium concentration from 100% to 80%, 60%, or lower. Note one detail: **concentration went down, but the belief that pure helium is more reliable did not.** They are uneasy, treating the change as a stopgap to be reversed once prices fall.

That is "concentration reduced, faith intact." Interestingly, holding out for pure helium and being forced to reduce — two seemingly opposite choices — rest on the very same belief.

For decades, three "iron rules" have been taken as unshakable:

1. **Instrument readout = physical reality** — the 2.3×10⁻⁵ mbar·L/s on the detector is treated as an intrinsic property of the workpiece
2. **Pure helium = the only reliable condition** — any dilution must degrade accuracy
3. **Absolute precision = core value** — a system is as good as the smallest number it can display

The first confuses the readout with the workpiece; the second confuses the means with the end; the third mistakes the instrument's limiting performance for the whole line's decision capability. Together they suggest that buying a purer cylinder of helium also buys a more reliable quality guarantee.

Helium's physical advantages are scientifically grounded. "Using pure helium guarantees reliable leak testing" has never been a law of physics.

## 2.2 Physical Reality: How Large an Equivalent Leak Hole Is a Workpiece Allowed to Have?

> 📌 **First principle — the equivalent leak aperture**
>
> A weld may have one fine crack or a hundred micro-holes. Under specified gas, end pressures, temperature, and direction, the leak they produce together can be treated as one equivalent hole — and compared in size with the hole that is allowed.
>
> Changing the helium concentration in the cylinder adds no material to the weld. The workpiece is unchanged; what changed is the gas flowing through the channel, and the way we observe the leak.

Given the channel geometry G, the leak rate also depends on the gas, the two absolute pressures, and the temperature.[4]

$$Q = F(G,\ gas,\ p_1,\ p_2,\ T) \tag{2-1}$$

Channels of different shapes can share the same reference leak rate. When we speak of an equivalent hole's size, we mean its leak capacity under agreed conditions. Let Q₀ denote the upper limit allowed by the drawing, and Qₓ the workpiece's leak rate under the same reference conditions.

## 2.3 The Four-Layer Framework: From Physical Reality to Instrument Readout

**Table 2-2 The Four-Layer Framework of Tightness Testing**

| Layer | Content | Variable? | Industry misconception |
| --- | --- | --- | --- |
| Physical reality | The workpiece's actual leak channel | Focus on the same workpiece and stress state | The defect itself is ignored |
| Purpose | Qₓ > Q₀ or Qₓ ≤ Q₀ | Set by product requirement | Chasing ever-smaller displayed values |
| Means | Helium tracer, pressure decay, differential pressure, mass flow, etc. | Replaceable once verified | Believing only pure helium works |
| Readout | Helium signal, pressure change, flow, etc. | Varies with method and conditions | Mistaking the number for physical reality |

The industry's core mistake is treating the fourth layer (the readout) as the first layer (physical reality) — and treating one option in the third layer as the only option.

## 2.4 The Binary-Decision Nature of Production-Line Leak Testing

A production line makes tens of thousands of comparisons a day without ever ranking the parts by leak rate. **Each part is compared against exactly one object: the equivalent leak hole allowed by the drawing.** If the upper limit is inclusive, the decision is:

- Qₓ ≤ Q₀ — within the allowed range.
- Qₓ > Q₀ — beyond the allowed range.

Take pressure decay as an example. With the same starting pressure and measurement time under comparable conditions, a larger leak means a larger decay and a lower residual pressure. The readout points the opposite way, but the side of the boundary a part falls on is the same conclusion. Borderline parts are handled under the agreed decision rules and measurement uncertainty.[3]

## 2.5 The Prerequisite for Comparison: Order Preservation, Not Linearity

Beneath every binary decision sits a premise that is rarely said out loud. Making it explicit gives every later argument — including "does reduction scramble the order?" — somewhere to land.

> 📌 **The order-preservation premise**
>
> Under specified conditions and reading rules, a leak beyond the allowed boundary must produce a response that lands stably on the far side of the boundary response. That is order preservation: the response need not be proportional to the leak rate — it only needs to keep the order at the boundary.

Note three things.

**First, the premise is equal for everyone.** Pure helium, helium mixtures, air, nitrogen, pressure decay, differential pressure, mass flow — every form of tightness testing rests on order preservation. Pure helium enjoys no exemption, and nobody has ever asked pure helium to prove it. If order preservation ever genuinely fails on a line, that is the line's problem, not the original sin of any gas; it is the same bad news for a pure-helium station and a 1% He station. Therefore "switching back to pure helium" and "switching to a mixture" are two equivalent process changes that should pass the same verification — exactly what the quality manager in the prologue finally understood.

**Second, we do not need linearity.** There is no general one-to-one linear mapping between the leak signal and the physical channel. A doubled helium signal may come from a channel half as long, an aperture about 19% larger, one crack becoming two, or any combination of these (see Section 6.4). Real measurements are further entangled with pressure, temperature, flow regime, background, pumping speed, and transmission efficiency. Philosophically speaking, **non-linearity is the rule; linearity is the lucky accident.** Any scheme built on "response strictly proportional to leak rate" has laid its foundation on an accident.

**Third, since we do not rely on linearity, the only thing left to guard is the order at the boundary — and the order is guarded not by derivation but by physical objects.** Q₀ pins the boundary; OK and NG pin the two sides; near-limit pieces pin the resolution. Derivation gives way to verification.

One more point: for two products on the same side of the boundary, a change in their order changes nothing about any release decision. The customer cares whether the boundary was crossed, not about rankings among good parts. What comparison must guard is not the complete order — only the single crossing at the boundary.

> 💡 **One-sentence summary**
>
> Order preservation is the shared premise of all tightness testing; linearity is a luxury nobody can afford. RealMeter's methodology is therefore minimal: **don't untangle the full complexity of the physical world — make the comparison solid at the boundary.**

## 2.6 Air Leak Testers Have Long Proven That Non-Helium Gases Compare Apertures Reliably

In the same factory, one upstream process tests with air pressure decay while a downstream process uses helium mass spectrometry. The former uses not a gram of helium, yet few people doubt it. But propose cutting pure helium to 80% in the latter, and doubts appear instantly.

The two processes may have different jobs. Air testing handles the coarse stage, which does not prove it can handle the fine stage. The question worth asking is: what justified accepting the air method in the first place?

**Because at the specified pressure and cycle time, it can pick out the products that process requires it to pick out.** Measure helium testing by the same principle, and how much helium is actually needed becomes a testable question.

Suppose a calibrated leak with a pure-helium leak rate of 1×10⁻³ mbar·L/s under the specified pressure is mounted on a leak-free master part and flushed with air. If the existing pressure-decay or differential-pressure station can already separate real defects on both sides of the allowed boundary within the production cycle, and the product specification permits it — **does this process still need helium at all?**

Reference channels can be built with pure helium, argon, or a 50% He / 50% N₂ mixture, each valued under agreed conditions. Helium projects favor pure helium for modeling convenience. Once the channel is made, keep the same physical piece and vary the test gas round by round. The leak rate on the original certificate still corresponds to the original calibration conditions.

## 2.7 The Cognitive Error of Pure-Helium Faith: Concentration Anxiety Is Not Reliability Anxiety

Suppose the quality department agrees today to restore concentration from 80% to 100%. The cylinder is switched back. Will the part wrongly released yesterday necessarily be caught today?

> 📌 **Core claim**
>
> **Verification determines reliability.** Whether using pure helium, a mixture, air, or nitrogen, a factory should be able to produce evidence that the line can separate, at the required cycle time, which products pass and which must be rejected.

### None of the following problems disappear automatically under pure helium

From "purer helium means stronger signal" to "stronger signal means a more reliable line" — how many conditions are silently skipped in that last step?

**Table 2-3 Factors That Can Still Undermine Reliability Under Pure Helium**

| Source | Manifestation | Impact on reliability |
| --- | --- | --- |
| Instrument drift | Aging spectrometer filaments reduce sensitivity daily; electronic zero drift; pump degradation | Yesterday's calibration ≠ today's response; the threshold may no longer match actual sensitivity |
| Ambient helium contamination | Gross leaks, venting, or fixture residue raising the background | Later good parts may show abnormally high readings |
| Unknown reference state | Calibration conditions unmet; contaminated reference parts; joint leaks | The decision baseline itself may be shifting |
| Operator variables | Fixture sealing, workpiece temperature, handling technique | Repeated clamping may change the result |

A pure-helium line with no per-shift verification records may have performed well for years. But when a customer asks "from which part did the problem start?", the purity certificate on the cylinder is no help at all.

### To the factories already at 80% or 60% helium

> 💡 **A word for the forced reducers**
>
> Your unease does not come from dropping 100% to 80% — it comes from not knowing whether the system is reliable right now. If you start three-piece verification today, you will likely find the system perfectly stable at 80% He — or discover it was already unstable back at 100% He.

Hold both processes to the same burden of proof — pure helium included.

The market sets the helium price. Which three pieces you verify with before a shift, and which batch you trace back to after an anomaly, is entirely in your own hands.

**Table 2-4 What Three Lines Can Show a Quality Auditor**

| Line | He concentration | Records on hand | What can be concluded |
| --- | --- | --- | --- |
| A | 100% | Instrument zeroing log | Zeroed; whole-line sorting capability unconfirmed |
| B | 80% | Process confirmed; three pieces pass pre-shift | This shift reproduced the approved sorting state |
| C | 1% | Three ordered tier means; near-limit pieces not yet re-checked | Worth continued testing; evidence insufficient for production |

Line A has not been proven unreliable, and line C has not been proven reliable. Of the three, only line B can explain on what grounds it releases parts.

**Whether you run 100%, 80%, 60%, or plan to go lower, the first thing to do is build a three-piece daily verification system.**

---

# Chapter 3 The Equivalent-Aperture Relative-Comparison Method: Three-Piece Verification and Concentration-Stepping

With "compare equivalent apertures" established as the first principle, the engineering question follows: **how is this comparison made reliable on a real production line?** The answer is the three-piece verification system (Q₀+OK+NG) plus concentration-stepping.

It must be stressed again: **the three-piece system is not an accessory of helium reduction.** Even if you never plan to reduce helium, it is worth adopting. Reduction is simply its natural extension — since you verify every day anyway, why not find the lowest workable concentration in passing?

## 3.1 "Blind Faith in the Instrument" and "Forced Reduction": Two Dangerous Modes on Production Lines

Consider a familiar factory routine:

> Power on → instrument auto-zero → load part → compare reading with threshold → Pass / Fail

One step is missing. Before the detector starts examining products, who examines the system?

**Table 3-1 Problems with the Traditional "Blind Faith" Mode of Pure-Helium Testing**

| Question | What actually happens | Consequence |
| --- | --- | --- |
| What does the instrument "zero" reset? | The vacuum background, not system sensitivity | Filament aging and electronic drift go undetected |
| Where does the threshold come from? | Factory default or an engineer's rule of thumb | May not match the system's current state |
| Is the instrument accurate today? | No verification method | Systematic drift causes batch-level misjudgment |
| Can NG parts be caught? | Known-NG parts never tested | Missed-reject risk cannot be quantified |
| Are OK parts misjudged? | Known-OK parts never tested | False-reject risk cannot be quantified |

This is like using a scale every day without ever checking it against a standard weight. It was accurate yesterday — is it accurate today? Nobody knows. Worse, you cannot even be sure it was accurate yesterday.

### Mode Two: "Forced reduction" — the body is honest, the faith is not

The second dangerous mode is the forced reducers. Under cost pressure these factories have cut helium concentration to 80%, 60%, or lower. Their state of mind runs like this:
> "I know 80% He can't be as accurate as 100% He, but the cost is unbearable. Let's make do for now, and switch back to pure helium when the price comes down."

The essence of this mindset is: **concentration reduced, faith intact.** Deep down they still believe pure helium is more reliable — they are merely "forced to make do."

But here is the question: if 80% He really is "worse" than 100% He, how do you know by how much? 10%? 50%? Or is there actually no difference? You cannot know, because:

- Without checking the three-piece records at 80% He, how do you know whether the system is stable today?
- Without running known out-of-limit parts through, how do you know where this machine will send them?
- Without testing good parts near the limit, how do you know whether the release line is set too tight?
- And if you never ran the same verification at 100% He, what is your comparison baseline?

So your "80% He is definitely worse than 100% He" is merely an **untested hypothesis** — like the pure-helium faith, it comes from path dependence, not from measurement.

> 💡 **The key cognitive shift: from "concentration determines reliability" to "verification determines reliability"**
>
> The 80% He station can produce a complete physical-verification record. The 100% He station can only produce a gas-purity certificate. If you had to sign the release log, which one would you sign?
>
> Only when both lines face the same examination does the answer become comparable.

## 3.2 The Three-Piece System (Q₀+OK+NG): The Gold Standard of Tightness Testing

The three-piece system is RealMeter's daily verification method for tightness testing: **let the boundary and the physical references on both sides of it be examined every single day.**

Start by selecting three workpieces whose volume, structure, and interfaces match the production parts and whose own residual leak is negligible — these are the leak-free master parts. At representative leak locations, fit each with a passive calibrated leak standard or micro leak core valued under reference conditions. Re-verify the assembled units. From then on, the three pieces carry their own serial numbers and are clamped, charged, tested, and sorted together with production parts.

> 💡 **Definitions of the three pieces**
>
> - **Q₀, the boundary piece.** Reproduces the allowed leak boundary and provides the comparison reference for the current conditions.
> - **OK, the known-good piece.** Typically 1/3 to 1/2 of the allowed limit; checks that a good part with some leak can pass normally.
> - **NG, the known-defective piece.** Typically 2 to 3 times the limit; checks that an out-of-limit part really ends up in the reject channel.
>
> The ratios are given relative to Q₀ for reference. Exact tier spacing follows the station's resolution, allowed risk, and the assemblies' actual values. Daily use runs all three pieces; for line setup and troubleshooting, additionally measure the zero state of a pure master part with no leak fitted or with the leak blanked off.

The three-piece system is the "daily scale check" of tightness testing:

**Table 3-2 Analogy: Checking the Scale Every Day**

| Piece | Question it answers | Scale-check analogy |
| --- | --- | --- |
| Q₀ | Where is today's comparison reference? | Put on the 1 kg weight — does the scale read 1 kg? |
| OK | Do parts that should pass actually pass? | The 0.5 kg weight should land on the light side |
| NG | Are out-of-limit parts actually rejected? | The 2 kg weight should land on the heavy side |

That is the "daily scale check." Run the three pieces through one full cycle — and the last step is to look inside the reject bin. The screen flashes red while the robot drops the part into the good-parts bin: that kind of mistake is only visible if you walk the whole path.

## 3.3 Feasibility and Core Conditions of the Three-Piece System

When handing a newly commissioned station to the next shift, the outgoing shift must be able to state three things clearly.

> 📌 **Three checks before and after a shift**
>
> **1. Is the reference in place?** The Q₀ reading must stay within the approved control range. If it drifts, re-measure the pure-master background and verify the net response. Never chase the drift by silently editing the alarm line.
>
> **2. Are the three tiers separated?** On stations where readings rise with leak size, you must have Y_OK < Y₀ < Y_NG, and the spread and drift of repeated measurements must be smaller than the reserved margin.
>
> **3. Do the parts go where they should?** OK really passes, NG really is rejected, and the controller, sorting mechanism, and records all agree.

Shift checks answer whether the approved test process is still behaving normally today. Approving the process for the first time also answers a second question: **for products just under the limit, how much separation is there?**

If the project specifies Gage Repeatability and Reproducibility (GR&R) for evaluating the measurement system, the study design, the denominator, and the acceptance criterion must be written down. For example, divide 6σ_GRR by the agreed tolerance width and require no more than 15%. **That percentage must not be read as "every reading is within ±15%."**[5]

### Near-Limit Pieces: The Protagonists of "Verification Instead of Proof"

Section 2.5 said we neither intend to nor need to prove order preservation on paper. Order preservation is verified with physical objects at the boundary — and the pieces that carry this verification are the near-limit pieces. They are not unsettling exceptions; they are the direct embodiment of the methodology "verification instead of proof."

The same scale separates half a kilogram from two kilograms — can it separate 950 g from 1,050 g? Suppose a station has a mean background of 1 division and a boundary-piece net signal of 3 divisions. For easy mental arithmetic, assume local linearity and feed the three pieces in sequence:

- Q₀ reads 1 + 3 = **4 divisions**.
- OK (0.5 Q₀) reads 1 + 1.5 = **2.5 divisions**.
- NG (2 Q₀) reads 1 + 6 = **7 divisions**.
- Two near-limit samples (0.95 Q₀, 1.05 Q₀) read **3.85 and 4.15 divisions**.

The original three are far apart; the last two sit only 0.15 divisions from the boundary. Those 0.15 divisions are not abstract math — they are the touchstone of this station's order-preservation capability. Put them next to the actual spread and drift on site, and whether the station may enter production is answered by physical records, not by any derivation. This is also the division of labor between the three-piece system and "same-source cancellation" arguments: the latter tries to eliminate variables on paper; the former holds the variables in check at the station.

Take a battery housing as an example. Limit: 5×10⁻⁵ mbar·L/s; pure helium; inlet 2 bar absolute, outlet vacuum; 23 °C. Using the same three pieces first with pure helium, then with 1% He, estimated provisionally at ideal ratios:

**Table 3-3 Net Signals of the Same Three Pieces at Two Concentrations (assumed values)**

| Piece | Pure-He reference rate / (mbar·L/s) | 100% He / div | 1% He / div |
| --- | --- | --- | --- |
| OK | 2.5×10⁻⁵ | 50 | 0.5 |
| Q₀ | 5.0×10⁻⁵ | 100 | 1.0 |
| NG | 1.0×10⁻⁴ | 200 | 2.0 |
| NG / OK | — | 4 | 4 |

NG/OK is 4 in both columns, but the gap between OK and the boundary shrinks from 50 divisions to 0.5. Is 0.5 divisions enough? Only when the actual fluctuation and drift of each tier are placed beside it can you tell. Note that the linear assumption is borrowed here only for a mental demonstration — the scheme does not depend on it. The station's real order-preservation capability is determined by measuring the three pieces and the near-limit pieces.

## 3.4 Concentration-Stepping: Finding the Minimum Working Concentration (MWC)

For a given workpiece, machine, and cycle time, the lowest helium concentration that passes verification in the current round of testing is called the minimum working concentration (MWC). **It is a measured tier, limited by the step size of the test.**

**Stepping example** (same three pieces throughout; 2% passes, 1% fails):

- 100% He: establish the current process baseline; keep the pieces' serial numbers
- 50% He: same three pieces; re-measure this round's boundary
- 20% He: also check the reading time and leak-point positions
- 10% He: re-verify with independent near-limit good and defective pieces
- 5% He: meets requirements; candidate production tier
- 2% He: passes this round's verification requirements
- 1% He: near-limit mis-sorting exceeds limit; stop stepping down
- **Lowest passing tier 2% He　　Example production tier 5% He**

> 💡 **Concentration-stepping procedure**
>
> - **Starting point.** Confirm the three pieces and independent near-limit pieces per the specified method; record the current process baseline.
> - **Step-by-step testing.** Purge thoroughly and verify the mixture ratio. Keep the gas, pressures, flow direction, path, and reading window identical in every round.
> - **Re-establish the boundary.** Keep the same three pieces and re-measure the baseline; never scale alarm values directly by concentration.
> - **Product re-check.** Blind-test near-limit good and defective pieces; record false rejects and false passes separately.
> - **Stop condition.** Tiers overlap, margin insufficient, or mis-sorting exceeds limit — stop and find the cause.
> - **Production setting.** Reserve margin for cylinder changes, temperature, and drift; record the lowest passing tier and the approved tier separately.

In the example, 2% is the lowest passing tier this round. Suppose stepping from 5% down to 2% costs one extra second of test time — is the factory still willing to reduce? That question must weigh helium savings against throughput together (see Chapter 8).

## 3.5 The Same Set of Calibrated Leaks, a Different Gas — Do We Need Conversion?

If readings under a mixture must be converted back into pure-helium leak rates, a justified relationship between quantities is required. But if the only question is whether a product should pass or fail, the workpiece and the physical representative of the allowed boundary can simply be compared on the same station.

Earlier editions of this book discussed "same-source cancellation": when the background-subtracted net signal and the reference leak rate share one proportionality coefficient, Sₓ/S₀ = Qₓ/Q₀ does hold. We later realized that **for sorting, there is no need to prove that equation first.**

- **The drawing gives the boundary.** No matter how many micro-holes or cracks exist, the product is accepted against one single tightness requirement.
- **The calibrated leak reproduces the boundary.** RealMeter turns the allowed leak into a physical object at the specified pressure and leak rate. When the method changes, carry that object along.
- **The station produces the reading.** Let the reference and the product experience the same gas, end pressures, flow direction, reading window, and equivalent measurement path. Each station builds its own decision baseline.

A helium mass spectrometer and a differential-pressure instrument do not even share units — yet they can be examined with the same batch of products.

> 💡 **One physical ruler can carry different scales**
>
> - **Bound.** Use the Q₀ piece to establish the baseline on each machine. One reads a helium signal, the other a pressure difference; the workpiece is compared against its own machine's reference.
> - **Verify.** Use OK and NG to check that passing and rejecting work correctly, and use independently confirmed near-limit products to test resolution near the limit.
> - **Choose.** Among the schemes that meet the quality requirement, compare gas consumption, cycle time, re-inspection, and maintenance cost.

Only when the customer also requires a leak-rate report under the original reference conditions does quantitative measurement or a verified conversion become necessary, per the agreement.

## 3.6 Why the Three-Piece System Is Also the Best Choice Under Pure Helium

> 📌 **The core question**
>
> If I never plan to reduce helium, do I still need the three-piece system?

**Yes. It is precisely on a line determined to use pure helium forever that the system's independent value shows most clearly.**

### Pure helium cannot automatically solve any of these problems

Many practitioners believe: "I use 100% He — strongest signal, least interference — so I don't need the three-piece system." That is a dangerous illusion.

**Table 3-4 Why Three-Piece Verification Is Still Needed Under Pure Helium**

| Problem | Why it persists under pure helium | How the three-piece system helps |
| --- | --- | --- |
| Sensitivity drift | Filaments and electronics still age | Q₀ net response leaves the control range → investigate |
| Background after a gross leak | Residue may affect the next part | Re-measure zero state and the three pieces; confirm recovery time |
| Reference-piece changes | Contamination or joint bypass leaks may still occur | Cross-check with an independent check piece or send for calibration |
| Handling and clamping variation | Seal force and connection states still vary | Re-clamp repeatedly; check where the three pieces actually went |
| Signal transport delay | Remote welds still take time to reach the pump | Re-test at the worst location at the actual cycle time |

Take the second item. After one gross leak, the first good part is wrongly rejected. The operator runs it again — and it passes. Between the two judgments, nothing was repaired and no cylinder was changed. The most valuable evidence is the zero-state background at that moment, the boundary-piece response, and how much time elapsed from the gross leak to each of the two samplings.

Raising the helium concentration increases tracer-gas input, but it cannot plug in the quick-connect for the operator. Testing reliability involves the instrument, the environment, the operator, the tooling, and the reference parts — it is a property of the whole system.

### The right frame: the three-piece system is not an accessory of helium reduction

Reading the three-piece system as a procedure temporarily added for helium reduction inverts the causality.

> 💡 **Verify first, then decide how much helium to use**
>
> Whatever the concentration, verify the sorting capability first. Even if helium were free tomorrow, you would still need to know whether today's line is letting out-of-limit parts through.
>
> Since you run the three-piece verification every day anyway, why not also see how much helium the line actually needs?
>
> Once that question has a measured answer, helium reduction becomes the natural extension of the three-piece system.

**Table 3-5 Cognitive Frames Compared**

| Dimension | Wrong frame | Right frame |
| --- | --- | --- |
| Core goal | "Cut helium cost" | "Ensure testing reliability" — cost is a by-product |
| Three-piece role | "An accessory of reduction" | "The gold standard of tightness testing" — works at any concentration |
| Concentration decision | "How low can we go?" | Which tiers work technically? Which tier pays economically? |
| Quality view | "Reduction must sacrifice accuracy" | Compare false passes and false rejects under the same product requirement |

### A thought experiment

Suppose two lines both use 100% He:

- **Line A:** never runs three-piece verification — power on, zero, test.
- **Line B:** runs the three pieces through the real process before each shift and checks them against the approved control range.

Suppose both lines originally read a net boundary signal of 100 divisions, with the alarm line also at 100. One day, both instruments' sensitivity drops 20% while the zero stays normal. Under a local linearity assumption, an out-of-limit part that should read 110 now reads only 88.

Line A sees 88 and releases it. Line B, before the first product is even loaded, sees the boundary piece that should read 100 now reading 80 — outside the approved range — and stops to find the cause first.

Both lines use the same bottle of pure helium. The same part is released on one line and never even reaches production on the other. **The step that changes the outcome happens before the first product is tested.**

That is what the three-piece system means on a pure-helium station. Not a gram of helium was saved that day — yet a batch-level quality accident may have been avoided.

---

# Chapter 4 Turning the Leak Boundary on Drawings into a Physical Object

## 4.1 When Customers Specify Both Pressure and Leak Rate, Where Is the Difficulty?

Proposing the three-piece system first means turning a decades-old question upside down. The leak-testing system examines tens of thousands of products every day — **who examines the system?** And once a factory decides to do exactly this on tomorrow's morning shift, a second question follows immediately: where do we find three workpieces with exactly the required leak rates?

Industrial tightness testing spans pressures from a few kPa to tens of MPa, and target leak rates across more than ten orders of magnitude. Hitting the limit on either dimension alone is already hard. A catalog's highest pressure and smallest leak rate may come from two different leaks. **The pressure and leak rate specified on a customer's drawing must be realized simultaneously on one single leak.**

Suppose you hold a ready-made leak whose rate, at lower pressure, happens to equal the drawing's limit. But once the pressure changes, the seal's load and the weld's opening may change with it. To make the leak show the right number, we would have altered the very condition we needed to verify.

**Table 4-1 From One Leak to a Set of Three: How the Manufacturing Task Escalates**

| Given condition | Required outcome | Manufacturing difficulty |
| --- | --- | --- |
| Given pressure | Channel works stably at that pressure | Pressure-bearing structure and sealing |
| Given pressure and leak rate | Hit the target leak rate at the specified pressure | Control the actual rate within the agreed tolerance |
| Same pressure, three targets | Reproduce OK, Q₀, and NG respectively | Produce three tiers of flow resistance under identical mounting conditions |

## 4.2 How RealMeter Hits the Leak-Rate Target at a Specified Pressure

Crushing a metal tube to form a micro-slit can produce very small leak rates. But reaching a target through repeated adjustment, measurement, and screening means starting over for every new pressure-rate pair. The three-piece system further demands that at one single pressure, the limit itself and the two targets beside it each be made accurately.
RealMeter takes pressure and leak rate together as design inputs: **calculate the required channel dimensions first, then machine to those dimensions.**[9]

- **RMI-Cal™ conductance calculation.** From the gas, temperature, the two absolute pressures, the target leak rate, and the installation envelope, the inner diameter and effective length of each capillary are solved respectively.
- **RMI-MTC™ precision machining.** Micro-channels are manufactured to the calculated dimensions. Take a round capillary in isothermal continuum viscous laminar flow: with everything else unchanged, a 1% larger inner diameter raises the leak rate by about 4.06%. An oversize of about 2.41% in diameter nearly consumes the whole 10% positive tolerance on leak rate.
- **RMI-Metal™ integral sealing.** The micro-channel and the fitting are sealed into one body, and every leak is valued individually under the agreed conditions — so every unit carries an actual leak rate that can be checked.

RealMeter's passive series works up to 40 MPa, and standard specifications can be customized to a ±10% machining tolerance.[9] For the three-piece system, the most valuable capability is this: **bring a new drawing, and the corresponding three holes can still be produced to the new pressure and leak-rate requirements.**

## 4.3 Seven Calibrated Leaks, Two Sets of Calibration Records

**First, hold the pressure constant.** The three RealMeter calibrated leak standards in Table 4-2 are all pure helium, inlet 20 bar absolute, outlet to vacuum, with the same R1/4 male-thread and KF25-flange interfaces. The three targets are 60%, 100%, and 140% of the middle tier.[10]

**Table 4-2 Targets and Calibration Results of Three Passive Calibrated Leaks at the Same Pressure**

| Serial | Target | Nominal | Calibrated | Deviation from target | Calibration certificate No. |
| --- | --- | --- | --- | --- | --- |
| 607049 | 2.10 | 2.07 | 2.05 | −2.38% | C2607243630001 |
| 607050 | 3.50 | 3.51 | 3.48 | −0.57% | C2607243630002 |
| 607051 | 4.90 | 5.00 | 4.98 | ＋1.63% | C2607243630003 |

Note: leak rates in Table 4-2 are in 10⁻⁶ Pa·m³/s. Calibration results are converted to 23 °C. The deviation from target is calculated at the calibration center value. The three records belong to independent physical units; the tier ratios illustrate the matching principle.

Moving from the low tier to the high tier requires neither a pressure change nor a different interface — only the micro-channel's flow resistance changes. **At one production pressure, both the boundary and the known leaks on its two sides can be made physical.**

**Then hold the target leak rate constant.** One line runs 100 psi gauge, another 1,200 psi gauge. To reproduce the same target leak rate on both lines, RealMeter designed one unit per pressure point. Then the target was lowered to one hundredth, and one more unit was made for each point.[10]

**Table 4-3 Cross Configuration of Two Gauge Pressures × Two Target Leak Rates**

| Serial | Gauge / psi | Target | Calibrated | Calibration certificate No. |
| --- | --- | --- | --- | --- |
| 27646 | 100 | 1.00×10⁻⁵ | 1.08×10⁻⁵ | C2605152320001 |
| 27643 | 1,200 | 1.00×10⁻⁵ | 1.07×10⁻⁵ | C2605152320002 |
| 27618 | 100 | 1.00×10⁻⁷ | 1.02×10⁻⁷ | C2605152320003 |
| 27648 | 1,200 | 1.00×10⁻⁷ | 1.10×10⁻⁷ | C2605152320004 |

Note: Table 4-3 uses 10% He balanced with N₂, outlet to vacuum. Helium partial leak rates are in mbar·L/s, converted to 23 °C. The relative expanded uncertainty of all seven calibration records in the two tables is 12% (k = 2). In Table 4-2, deviation from target means (calibrated − target) / target — a different concept from machining tolerance and from calibration uncertainty.

The gauge pressures differ by a factor of 12, the targets by 100. Every combination in the tables corresponds to a serialized physical unit with a calibration record. **The customer specifies pressure and target leak rate; RealMeter pins those two numbers onto a physical channel that can be used over and over.** With that channel, a factory can carry the acceptance line on its drawing to the machine builder, to the supplier, and to tomorrow's morning shift. Even if the method changes later, the same three pieces can be re-verified under the applicable conditions.

---

# Chapter 5 The Active Noise-Reduction Effect of Low-Concentration Helium

## 5.1 Causes and Quantification of Ambient Helium Contamination

Cutting the charged helium to one tenth weakens the signal — that part is obvious. What is easy to miss is that the previous product also releases less helium into the environment. The helium that part vents may be exactly the trouble for the next part's test. Start by checking four places:

- Is the exhaust after testing drawn in by the next station?
- Do vacuum joints, valve seats, or fixture sealing faces leak into the test chamber?
- How long does the helium trapped in blind holes, fixture dead volumes, or sealing materials take to desorb?
- Where does the gas vented during calibration, purging, and disassembly actually end up?

With identical total charge volume and vent ratio, switching from pure helium to 1% He reduces the helium released per test by about 99%. How far the workshop background actually falls depends on ventilation, exhaust locations, adjacent stations, and other helium sources. Record the pure-master mean and fluctuation per shift in the same sampling window — and look at the two separately.

## 5.2 Memory Effect After Gross Leaks and Recovery Time

One gross-leak product leaves the chamber, and the following good parts alarm in a row: residual helium in the vacuum chamber, lines, and sealing materials is still desorbing. What the factory loses is both the waiting time after alarms and the misjudgments caused by resuming too early.

When comparing two concentrations, repeat the same representative gross-leak event and time from the end of the event. Record the recovery time only after the pure-master background returns to the specified range and the three pieces pass re-verification. Multiply the seconds actually saved by the event count to quantify the effect of recovery time on capacity.

## 5.3 Baseline Stability Improvement and False-Alarm Reduction

**Table 5-1 How to Verify the "Active Noise Reduction" of a Low-Concentration Scheme**

| Object of observation | Possible change | Confirmed by which records |
| --- | --- | --- |
| Ambient helium contamination | Lower emission load | Background mean and fluctuation at fixed position, per shift |
| Gross-leak memory effect | Shorter purge recovery | Recovery curve after the same gross-leak event |
| Joints and seals | Weaker helium signal; bypass leaks persist | Blanking and sectional-isolation re-check |
| Surface and dead-volume residue | Less interference for the next part | Compare consecutive parts and different wait times |
| Overall false alarms | Fewer good parts wrongly rejected | Blind-test the actual destination of near-limit good parts from the same batch |

Record background level and background fluctuation separately. Raising the helium concentration can make this part's signal stronger — and it can also bring more interference from the previous part's residue. **Only by comparing net signal and fluctuation in the same reading window can you tell whether the two sides of the boundary have become easier or harder to separate.**

---

# Chapter 6 Tiered Helium-Reduction Plan: Three-Piece Measurement as the Final Authority

Acceptance limits vary by orders of magnitude across products. The following concentrations set the order of experiments. **Approving a process depends on what this line can actually separate at the required cycle time.**

> 📌 **Put detector sensitivity back into the production cycle**
>
> The minimum detectable leak rate in the host manual is tied to its measurement conditions. With the workpiece connected, charging, pumping down, transport, and stabilization all take time. If the whole cycle is five seconds, the time truly available for measurement may be only one second.
>
> When white noise dominates and the signal has stabilized, a longer integration time usually reduces the fluctuation of the mean. But if the signal from a remote leak has not arrived yet, the manual's sensitivity figure tells you nothing.
>
> **The line decides in a few seconds; verification must happen inside those same seconds.** Place the three pieces at the worst leak locations, keep the full response curves, and mark the actual reading time.

## 6.1 The 10⁻⁴ mbar·L/s Range: Check Existing Sorting Margin First

**Typical applications:** automotive A/C lines, common refrigeration parts, general industrial seals.

Under the vacuum or pressure-accumulation method, if the current conditions have ample margin, 1%–3% He can be listed as a candidate tier. Before and after the gas change, run the same set of three pieces and independent near-limit samples through the whole line.

**Do not overlook the air-tightness equipment already on hand.** If the drawing permits, the pressure-decay, differential-pressure, or mass-flow method can be tried with the same applicable channels. Changing the measurement principle requires building a new decision baseline.

## 6.2 The 10⁻⁵ mbar·L/s Range: The Core Application Zone

**Typical applications:** battery-pack housings, refrigeration compressors, industrial parts with medium tightness requirements.

This range is the main scenario of this book. A battery cover inside the vacuum chamber has several welds. A calibrated leak mounted next to the pumping port and one mounted at the weld farthest from the port may produce similar final signals — but very different readings in the first three seconds.

**Cycle-time example.** Suppose the response at the flange stabilizes in two seconds, the far end needs five, and the machine reads at the third second. If verification is done only at the flange, the machine may pass every time — while the same out-of-limit defect on the product may be missed.

List 1%–5% He as exploration tiers, keeping the current and a higher concentration as controls. At each tier, compare the distribution of near-limit pieces, reading time, mis-sorting, and purge time. Chapter 8 does a separate economic calculation at 10% He.

## 6.3 The 10⁻⁶ mbar·L/s Range: Where an Appropriate Concentration Is Needed

**Typical applications:** high-tightness relays, some medical devices, critical aerospace seals.

Start trials from 10%–20% He. Giving the same product a few more seconds may separate the two tiers of signals — but may miss the customer's cycle time. Reading time and concentration must be recorded in the same document.

**Keeping pure helium may itself be the most valuable test conclusion.** The factory finally learns which process genuinely cannot do without helium, and purchasing learns where to send the limited supply when it is tight.

## 6.4 If the Helium Signal Doubles, Is the Hole Twice as Large?

First, a thought experiment with 100% pure helium. Two products are tested under identical conditions; after background subtraction, product A's helium signal is exactly twice product B's. Assume an ideal detector whose net signal is strictly proportional to helium leak rate.

We may say A's helium leak rate is twice B's. Now ask the process engineer to point out on the drawing: **exactly which dimension doubled?**

Even when a real weld is simplified to an isothermal round capillary, under the continuum viscous laminar approximation with the same gas, temperature, and end pressures, the leak rate scales with the fourth power of diameter and inversely with channel length.[4] Even in this simplified model, a doubled leak rate can arise in several different ways:

- **Same diameter:** halving the effective channel length is enough.
- **Same length:** the diameter only needs to grow to 2^(1/4) of the original — about +18.9%.
- **Same geometry entirely:** B has one hole, A has two. Two identical holes in parallel also double the total leak rate.

In real welds, channel length, cross-section, and count may all vary simultaneously. Even with a perfectly linear instrument, a single reading cannot reconstruct what happened inside the weld. **And so far we have been using pure helium throughout.**

If the task is failure analysis — why does the weld leak? — the engineer must chase where the hole is and how long the channel is. At the sorting station, the same product answers a much simpler question: **without knowing the aperture in micrometers, can we still tell whether it exceeds the allowed hole?**

> 💡 **Bring the allowed hole to the workstation**
>
> RealMeter turns the boundary on the drawing into a calibrated leak at the customer-specified pressure and leak rate. Compare the workpiece against it under identical conditions, then verify the sorting with a known-good and a known-defective piece.
>
> Whether using pure helium, a mixture, air, or nitrogen, the factory must separate the two sides of the boundary stably within the production cycle.

### Could the order flip?

At this point someone will push back with assumed numbers. Under pure helium, suppose a crack's leak rate is 1.05 times the limit. After changing the gas, suppose the boundary piece's net signal shrinks to 10% of before, while this crack's net signal shrinks to 9%. If the original station's net signal is proportional to leak rate, then at the new station the crack's reading relative to the boundary becomes 1.05 × 0.09 ÷ 0.10 = 0.945 — a product that should have been rejected lands on the passing side.

This example deserves a careful breakdown, because what it actually illustrates is *not* that helium reduction carries a special risk.

**First, if order reversal can really happen, it applies equally to every method.** Section 2.5 noted that all tightness testing shares the order-preservation premise. If response ratios shift between gases, the first thing to question is not "reduction" but the station's order-preservation condition itself — the same bad news for a pure-helium station and a mixture station. Switching back to pure helium does not remove the problem; it belongs to "re-verify after changing conditions" — and restoring pure helium is itself a change.

**Second, the linearity assumption is the only fragile thing in the example.** The 0.945 figure is derived under "net signal strictly proportional to leak rate" — a ratio we never rely on (see Section 2.5). Sorting does not require knowing each crack's signal attenuation coefficient; it only asks one question at the boundary: which is bigger, this crack or the allowed hole? The answer comes from physical objects — Q₀ pins the boundary, near-limit pieces pin the resolution. If the tiers still line up cleanly and the near-limit pieces still land where they belong, the crack in the example will be given away by its own reading.

**Third, order within the same side does not matter.** Of two good products, which leaks slightly more; of two defective ones, which leaks slightly less — changing that order changes no release decision. What comparison must guard is not the complete order, only the single crossing at the boundary.

That is how the Section 2.5 methodology behaves against "the harshest possible question": **don't untangle the full complexity of the physical world — make the comparison solid at the boundary.**

## 6.5 Common Customer Concerns: Mixture Uniformity, Mixture Accuracy, and Helium Recovery

In promoting the reduction scheme, customers keep asking three questions. Is the gas inside the cylinder well mixed? Nominal 1% He — what if the actual ratio is slightly off? We already have a recovery system — is the three-piece system still necessary? The first two concern the actual conditions at the point of use; the third concerns how a factory evaluates its own investment.

### Concern 1: Is the gas inside the cylinder uniform?

Ask two things first: does the supplier's mixture meet the specified uniformity, and has the point of use been thoroughly purged from cylinder to workpiece?

Helium is lighter than nitrogen. Will a well-mixed gas stratify inside an ordinary cylinder like oil and water? Estimated by ideal-gas gravitational equilibrium, at 23 °C and a height difference of 1.4 m, the relative change in the He/N₂ molar ratio is about 0.013%.

That estimate describes gas already at equilibrium. It cannot tell us how long a freshly filled cylinder takes to mix — much less prove that the old gas in a long branch line has been flushed out.

> 💡 **Verify at the workpiece**
>
> For bottled mixtures, check the supplier's blending and test records. For dynamic mixing, sample at switchover, peak demand, and the farthest branch. After cylinder changes, re-check with the same three pieces; when abnormal, compare the supply records against the raw signals.

### Concern 2: Nominal 1% He, actually 0.9% or 1.1% — does it matter?

If the three tiers are widely separated, a small ratio deviation may not change the conclusion. But if 1% happens to sit at the equipment's resolution limit, losing that 0.1 percentage point can change the decision.

The minimum working concentration is a tested lower limit. The production setting must also account for batch-to-batch supply fluctuation, cylinder changes, and site conditions.

If the accepted supply range is 0.9%–1.1%, put both ends into verification. At the low end, focus on whether borderline out-of-limit parts can be caught; at the high end, also check background, false rejects, and recovery time.

> 💡 **Analogy: the volume knob of a radio**
>
> When tuning the volume, you first find a spot where the sound is clear. But there is background noise in the workshop, and tomorrow's noise may be louder. The notch that is barely audible today may not be the right notch for every day.

Write the approved mixture range into the process documents together with the three-piece control range. A ratio beyond the verified range is evaluated as a change.

### Concern 3: Does helium recovery conflict with the three-piece system?

**No conflict. The two answer different questions.**

Some factories say: we already bought a helium recovery system — do we still need the three-piece system? Rephrase the question and it becomes clear:

- **The three-piece system answers "can we tell them apart?"** Whether running pure helium, a mixture, or recovered gas, the station's actual state is checked before every shift.
- **Recovery answers "is the used helium worth recovering?"** Like lowering the concentration, it is a way to buy less new helium.

The real choice is among reduction, recovery, or a combination of the two. Whichever is adopted, tomorrow's morning shift must still confirm the sorting capability. Chapter 8 compares that account in detail.

Think one step further: recovered gas varies in composition, moisture, and impurities over cycles. Is the purification unit healthy? Did the signal drift across makeup? These questions make the three pieces' historical records even more valuable.

> 📌 **One sentence: three roads, one gate**
>
> Pure helium, reduction, recovery — all three roads pass the three-piece gate.
>
> - **Mixture uniformity.** Check supply records; confirm at the actual workstation.
> - **Mixture accuracy.** Control within the verified working window.
> - **Helium recovery.** Recovery manages gas consumption; the three-piece system manages sorting. Recovered gas must also be verified.

---

# Chapter 7 Engineering Implementation Path

## 7.1 Phase 1: Establishing the Three-Piece Baseline (1–2 Weeks)

**Objective:** establish the Q₀, OK, and NG baselines under current conditions and confirm the original process. If the current process already runs a reduced concentration, record the actual conditions and additionally confirm samples per the reference method specified for the product. The durations below are scheduling examples.

**Table 7-1 Phase 1 Verification Items and Acceptance Criteria**

| Item | Method | Acceptance |
| --- | --- | --- |
| Boundary confirmation | Check Q₀ actual value, residual leak after assembly, and zero state | Boundary correspondence confirmed; records traceable |
| NG detection | Out-of-limit pieces run the whole line | Alarm, reject action, and physical destination all agree |
| OK release | Repeated clamping of non-zero-leak good pieces | Released per approved rules |
| Measurement system | 20 cycles per piece first, then planned repeats across operators and shifts | Short-term spread and reproducibility meet project requirements |
| Independent blind test | Near-limit good and defective samples randomly mixed in | False-release and false-reject risks recorded separately |

If a reference piece representing the allowed boundary is available, measure its baseline reading on the machine directly. If only two leaks A and B straddling the limit are on hand, approximate linearity of response across that interval must first be confirmed before interpolating with Equation (7-1), followed by re-checking with independent near-limit pieces. Both approaches must count the uncertainty of valuation.

$$Y_0 = Y_A + \frac{Q_0 - Q_A}{Q_B - Q_A} \times (Y_B - Y_A) \tag{7-1}$$

In Equation (7-1), Q_A < Q₀ < Q_B, all three being leak rates under the same reference conditions. Y_A and Y_B are the two reference pieces' readings in the current round — same units, stable background, and identical reading rules are required.

## 7.2 Phase 2: Concentration-Stepping Verification (2–4 Weeks)

**Objective:** record the measured sorting results at each concentration tier for the same product and cycle time, and determine the lowest passing tier.

- If the original process uses pure helium, try 50%, 20%, 10%, 5%, 2%, and 1% He in sequence.
- At each tier, keep the three pieces' serial numbers and positions; complete purging; verify the actual end pressures and the concentration at the point of use.
- Blind-test with the same batch of near-limit samples. Record false rejects, false passes, and physical destinations separately for pure helium and for each mixture tier.
- If any key condition fails, stop first and find the cause. Confirm the lowest passing tier and the intended production tier separately.
- When trying air or nitrogen instead, establish the boundary and re-verify independently under the new measurement principle.

## 7.3 Phase 3: Line Deployment and Continuous Monitoring

- Configure the line within the approved working range; record the three pieces' serial numbers, decision baseline, and release rules.
- Run the three pieces first at shift start; test workpieces only after they pass.
- Re-verify at shift end. If an NG is released, suspend release, trace the batches since the last valid check, and isolate and re-inspect per the quality plan.
- Record background, the three pieces' readings, and actual sorting destinations per shift; build trend charts.
- Review trends regularly, focusing on changes around cylinder changes, maintenance, and tooling replacement.

## 7.4 Implementation Notes for the Sniffer and Pressure Accumulation Methods

> 💡 **Sniffer method implementation notes**
>
> - Stabilize the probe's intake flow; specify distance, travel speed, angle, and dwell time. Place the calibrated leak at real suspect points and verify along the actual scan path.
> - A constant-flow pump or flow controller may be used. For manual operation, include operator-to-operator differences in the re-verification.
> - The atmospheric helium background does not drop with the workpiece charge ratio. The lower the probe capture efficiency, the more carefully near-limit pieces must be checked at the specified distance and speed.

> 💡 **Pressure accumulation method implementation notes**
>
> - Measure the increase of tracer-gas concentration inside a closed chamber over a specified time.
> - **Comparison conditions.** Keep the accumulation chamber's effective volume, mixing method, and accumulation time identical, and record the initial background. If the cycle is shortened, re-confirm the response of the farthest leak at the reading time.

**Station Three-Piece Verification Record (one form per round)**

| Station, date, shift | Gas and composition | End pressures and direction |
| --- | --- | --- |
| Master background and units | Cycle and reading window | Decision-rule version |

| Sample and serial | Approved range | Reading this round | Actual destination and conclusion |
| --- | --- | --- | --- |
| OK | | | |
| Q₀ | | | Reference check |
| NG | | | |

| Last valid check | Anomaly handling and re-verification | Signature |
| --- | --- | --- |

---

# Chapter 8 Economic Analysis

Take one battery-component line producing 5 million parts per year. Assume about 300 cylinders of pure helium are used per year, each providing 10 standard cubic meters of usable gas at CNY 3,000 per cylinder. Both schemes run the three-piece system, so the benefit of dilution can be seen in isolation.

**Table 8-1 Annual Gas Cost of a 5-Million-Part Battery Line (worked example)**

| Item | Pure helium | 10% He + 90% N₂ | Calculation basis |
| --- | --- | --- | --- |
| Annual pure-He equivalent purchased | 300 cylinders | 30 cylinders | Same total annual charge volume |
| Annual helium cost | CNY 900,000 | CNY 90,000 | CNY 300 / standard m³ |
| Annual nitrogen cost | 0 | CNY 8,100 | 2,700 standard m³ at CNY 3 |
| Total annual gas cost | CNY 900,000 | CNY 98,100 | Excluding blending, displacement, and recovery |
| Gas cost per part | CNY 0.1800 | CNY 0.01962 | **Annual saving: CNY 801,900** |

Dropping from 100% to 10% saves about CNY 800,000 per year. Going further from 10% to 5% saves only another CNY 44,550 on the same basis — less than one cent per part. **If that step requires a longer cycle, an extra station, or additional re-inspection, it may well cost more than it saves.**

Beyond gas costs, the following accounts deserve separate lines.

**Table 8-2 How to Account for the Benefits of Three-Piece and Reduction Separately**

| Item | Accounting basis | Notes |
| --- | --- | --- |
| Verification investment | Calibrated leaks, master parts, assembly, re-calibration | Include pure-helium stations too |
| Line downtime | Gross-leak frequency and single recovery time | Compare under the same recovery standard |
| Supply interruption | Stock coverage days; losses from material-shortage stoppage | Count only verified processes |
| Quality traceability | Isolated batches and re-inspection hours | Based on the last valid check record |
| Gas-blending cost | Mixture, lines, supply, and QC cost | Verify against the supplier's delivered quotation |

If premixed gas is purchased instead, use the actual delivered price and do not double-count helium and nitrogen line items. The annual net benefit should also deduct process modification, line-stop trials, re-inspection, and related equipment costs.

## Reduction vs. Recovery: Sort the Dimensions First, Then Do the Math

Before the economic account, a confusion seen repeatedly at customer sites must be cleared up: **helium recovery and the three-piece system are different dimensions and do not conflict** (see Concern 3 in Section 6.5). The three-piece system is the criterion in the reliability dimension — regardless of whether the line runs fresh or recovered gas. Recovery is a gas-saving measure in the economic dimension — parallel to dilution. So this section does not compare "recovery vs. three-piece," but two routes inside the economic dimension: **the dilution route vs. the recovery route.**

**How many times can one share of helium be cycled?** If each round recovers, purifies, and reuses fraction r of the helium actually consumed, the theoretical effective multiplier is 1/(1−r): 50% gives 2×, 80% gives 5×. In accounting, the actual usable recovery rate must include changeover venting, joint losses, and purification losses.

**Recovery's marginal benefit declines as concentration drops.** Following Table 8-1, at a 50% effective recovery rate the pure-helium process could buy CNY 450,000 less helium per year. After dropping to 10%, annual helium cost is only CNY 90,000, and recovery saves another CNY 45,000. The savings that each of the two proposals justifies on its own cannot simply be added.

**Recovery's benefit boundary can be calculated.** If the equipment's annual depreciation, energy, consumables, and maintenance total CNY 60,000, then in this example the pure-helium process still nets CNY 390,000, while the 10% process would lose CNY 15,000 a year. For equipment already installed, whether to keep it running is a separate calculation of what can actually be saved after shutdown.

**Recovery certainly has value.** At stations with large per-part charge volumes and high required helium partial pressures, the absolute benefit can be substantial. Before investing, first verify with products and the three pieces how much helium each process actually needs — then size the equipment to the remaining usage.

> 💡 **One project, two kinds of benefit**
>
> - **The gas account.** How much less helium is bought per year, after deducting all incremental costs of carrier gas, supply, and process change.
> - **The quality account.** How late an out-of-control event would be detected at worst, and how many products would need isolation and re-inspection.
>
> The first account can be priced in money. The value of the second is usually felt only the first time a whole-batch rework is avoided.

---

# Chapter 9 Strategic Significance: Cost-Plus-Performance and Supply-Chain Security

## 9.1 Cost Reduction and Performance Gain: A Double Leap

The core strategic value of the scheme is a double leap in cost and performance:

- **Cost.** In the Chapter 8 example, subject to passing sorting verification, annual gas purchase falls by about CNY 800,000.
- **Performance.** The moment an anomaly is discovered moves forward — from after a customer return, to the first verification after a shift start, a cylinder change, maintenance, or a gross leak.

One cylinder less of helium shows up in the financial statements. A quality accident that never happened — because a misplaced NG piece at shift start stopped the line in time — usually does not. For a manufacturer, both kinds of benefit deserve to be recorded.

## 9.2 Supply-Chain Security: From Fighting for Quotas to Controlling Helium Usage

Suppose a factory consumes 100 shares of helium per year. Purchasing can fight for a larger quota, while process engineering asks line by line: **of these 100 shares, how many are truly irreplaceable?**

- Category A uses 20 shares: specifications or testing capability require pure helium — still 20 shares.
- Category B uses 60 shares: after verification, 10% He is adopted at unchanged total charge volume — only 6 shares of helium.
- Category C uses 20 shares: air differential-pressure testing is approved for daily sorting — production helium drops to zero.

Excluding separately reserved sampling and losses, the plant's annual helium usage falls from 100 shares to 26. A reserve that once covered one month of production now covers about 3.85 months. More importantly, **the factory now knows exactly where the next cylinder must go.**

- For the factory: the same inventory supports more orders.
- For the supply chain: limited high-purity helium can go first to processes with genuinely no alternative.
- For resource security: the same reserve covers longer transport and supply interruptions.
- For procurement negotiations: a verified alternative is one more option beyond "can you go any cheaper?"

This is the **demand-side revolution** of helium reduction. Before a single new helium plant is built, manufacturers can already release part of the resource by changing processes. How much can be released should be summed from each line's verified results by actual helium consumption.

## 9.3 From "Catching Up" to "Defining the Standards"

In the past, an equipment maker pitching a leak detector would lead with how small a leak rate it could measure. Now the customer can place its three master parts and a batch of confirmed near-limit workpieces in front of the machine: **at my pressure, my leak locations, and my cycle time — sort this batch for me.**

That sentence changes the starting point of equipment acceptance. The first machine is in Shanghai; the second is overseas. They may use different technologies and produce different readings. As long as the product requirement is the same, both sides can, under agreed conditions, use the same set of serialized physical pieces to test whether the two lines reach consistent decisions.

In the past, an OEM handed suppliers a drawing with a leak-rate limit. When a dispute arose, each side produced a certificate for a properly calibrated instrument. Both instruments were calibrated — so why did this batch pass at one factory and need rework at the other?

Take the mutually accepted three pieces and the disputed products to both lines, and cross-test under conditions agreed by both sides. First check whether the boundary piece's response at each station is within the approved range; then check whether known-good pieces pass and known-defective pieces are rejected. Finally, take the disputed batch and compare readings, time windows, and actual destinations piece by piece. **The dispute now has a repeatable experiment.**

An allowed leak rate on a drawing thereby becomes a physical object that design, equipment vendors, suppliers, and quality can all hold and re-verify. **A manufacturer that can set questions for leak-testing systems is also a manufacturer that can help define their acceptance standards.**

> 💡 **From "catching up" to "defining the standards"**
>
> When we can only compare instrument specifications given by others, we are chasing specifications. When we can turn product quality requirements into physical objects and put different machines through the same test, we are participating in making the rules. RealMeter's three-piece system gives manufacturers a way to examine leak-testing systems; precisely customized calibrated leaks at specified pressure and leak rate let different factories apply that method to their own products.
>
> To take this beyond one factory, the next step is to write reference conditions, preparation and re-verification of the three pieces, representative defects, allowed mis-sorting risk, and inter-laboratory comparison into a mutually recognized procedure. For Chinese manufacturing to move from catching up to co-defining industry standards, what is needed is exactly this kind of evidence that others can reproduce independently.

---

# Chapter 10 Applicability, Risk Boundaries, and Honest Disclosure

A method that dares to question "pure helium is naturally reliable" must also allow itself to be examined with the same strictness. The following conditions determine how far the conclusions generalize.

## 10.1 Applicability of Testing Methods

**Table 10-1 Applicability Assessment by Method**

| Method | Applicability | Core requirement | Notes |
| --- | --- | --- | --- |
| Vacuum method | Tier-by-tier trials possible | Actual pumping speed, position, reading window | Check recovery after gross leaks |
| Pressure accumulation | Tier-by-tier trials possible | Volume, time, mixing conditions | Check initial background |
| Sniffer method | Capture conditions must be controlled | Flow, distance, speed, angle | Re-check operator differences |
| Pressure decay / differential pressure / mass flow | Three-piece system applicable | Re-confirm boundary and actual defects | Do not apply helium concentration-stepping |

## 10.2 Temperature Effects

Temperature correction must correspond to the specific leak. For the three passive units in Table 4-2, the temperature coefficient on the certificates is −0.6%/°C. A 2 °C difference within the same temperature zone can change the leak's response by about 1.2% on its own. Thermal deformation of the workpiece, seal-ring load, and fixture temperature may have additional effects.

Two changes deserve special attention. First, switching the outlet from vacuum to atmosphere changes not only the test gas but possibly the differential pressure across the seal. Second, a gross-leak product may have vented all its tracer gas before the fine test starts. Cover that interval with an upstream coarse test, and use real gross-leak parts to confirm there is no undetected gap between coarse and fine testing.

## 10.3 Coordination with Industry Standards

The three-piece system can be used for process verification and daily checks. Where product specifications designate test gas, pressure, method, or per-part quantitative reports, those agreements prevail. When a quality agreement permits dual tracks, production sorting and quantitative re-inspection are archived separately and linked by batch and part numbers. Where per-part reports are required, sampling must not replace them.[1][2]

## 10.4 Concentration-Fluctuation Control

The reading on a blending cabinet may differ from the actual composition at the moment the workpiece is sampled. Size the buffer capacity for the maximum flow of concurrent stations, displacement volume, and allowed fluctuation. After cylinder changes, main-line switchovers, maintenance, and demand peaks, verify within the confirmed range.

On one line, the morning shift may start with a single machine drawing gas, while at peak production ten machines charge simultaneously. Both use the same main line — yet the final pressure and concentration inside the workpieces may differ. **If verification is scheduled only for the morning shift, it avoids exactly the moment most worth testing.**

## 10.5 Applicability Boundaries of Helium Recovery

Helium recovery is not a wrong technology — it is an engineering means with clear applicability boundaries. This white paper's position can be summarized in three points.

**First, recovery does not conflict with the three-piece system.** Recovery manages gas consumption; the three-piece system manages reliability — two dimensions, neither replaces the other (see Section 6.5 and Chapter 8). No recovery scheme may be a reason to skip three-piece verification.

**Second, per-part helium consumption sets the starting point of recovery's value.** Combinations of high concentration, large volume, and high usage frequency deserve separate accounting: compare the annual value of recoverable helium against purchase, purification, energy, consumables, and maintenance.

**Third, when supply conditions change, the verification scope must be reviewed.** At the end of the recovered-gas line, re-check actual concentration, background, and sorting results — with particular attention to moisture, air, and oil contamination.

> ⚠️ **Applicability and risk disclosure**
>
> This book focuses on production sorting in the 10⁻⁴–10⁻⁵ mbar·L/s range. The 10⁻⁶ range is assessed item by item; no general reduction recommendation is made for 10⁻⁷ and below. Whatever the gas, after changing pressure, flow direction, stress state, or cycle time, the sorting capability must be re-confirmed. When a new process has not met the agreed requirements, continue using the confirmed process.

---

# Epilogue: Physics Not Only Exists — It Is Beautiful

Let us return to the night Wang Miao saw the universe flicker.

**Mystery comes from ignorance; common sense comes from understanding.** Once people see clearly how the observation was interfered with, physics is right there again.

The leak-testing industry is going through the same cognitive leap.

At the beginning of this book, the quality manager faced two applications. For reducing the helium concentration, he demanded evidence. For restoring pure helium, he almost signed without thinking. Now, on the second application, he writes the same four words: **Prove it.**

Return to the first principle of tightness testing — **comparing the size of equivalent leak holes** — and everything becomes clear:

- A workpiece may have many leak channels; the drawing gives one allowed boundary.
- Air, nitrogen, pure helium, and low-concentration helium give us different ways to observe.
- Readings come in many forms; at sorting time the factory answers only one question: is this workpiece's equivalent leak hole larger than the allowed hole?

The calibrated leak turns that boundary into a physical object, so that different people, different factories, and we ourselves tomorrow can repeat today's examination.

Follow this line of thought, and you see where reliability actually comes from.

> 💡 **Verification determines reliability; reduction is only a by-product**
>
> A cylinder can come with a purity certificate. A line's sorting capability must be proven by the line itself.
>
> A line examines tens of thousands of products every day. Even if it mis-sorted nothing yesterday, before starting today we still feed those three pieces in first.
>
> Watch the piece that should pass pass, the boundary still sit where it was, and the piece that should be rejected drop into the reject bin. This simple act has nothing to do with what a cylinder of helium costs today.

We do not require readings to be linear with leak rate, do not require geometry to be reconstructed from signals, and do not require any gas to issue itself an exemption certificate. We require only one thing: make the comparison solid at the boundary. Order preservation is the premise all methods share, and verification is its only guardian — the sentence this book keeps returning to: **a complex physical world, a simple engineering decision.**

**The three-piece system is not an accessory of helium reduction. It is the gold standard of tightness testing — with 100% He or with 1% He alike.**

One line may settle on a working concentration of 10%; another may put 1% into verification; some stations may use air directly. And there will be a line that, after repeated comparison, decides to keep pure helium.

That last line saves not a gram of helium. Yet, like all the others, it has completed this paradigm shift.

This is also what RealMeter would like to say to the factories that dropped to 80% or 60% but still feel uneasy: **lay down the pure-helium faith; pick up three-piece verification.**

Tomorrow morning, the operator loads the first product onto the line as usual. Before that, the leak-testing system itself will have passed one examination.

**Physics not only exists — it is beautiful.**

---

# References

1. ISO 20485:2017. Non-destructive testing — Leak testing — Tracer gas method.
2. ISO 20486:2017. Non-destructive testing — Leak testing — Calibration of reference leaks for gases.
3. JCGM 106:2012. Evaluation of measurement data — The role of measurement uncertainty in conformity assessment.
4. Leybold. Fundamentals of Leak Detection. See leak-rate conversions across pressures, gases, and flow regimes.
5. Minitab. Specify the options for Crossed Gage R&R Study. Definitions of study variation and tolerance.
6. U.S. Geological Survey. Mineral Commodity Summaries 2026, Helium. 2025 production is an estimate.
7. Chemical & Engineering News. Iran war threatens global helium supply. March 6, 2026. Cited for the March supply interruption.
8. Jovo Energy Co., Ltd. 2025 Annual Report — helium business and market analysis, April 2026. Import volume and import dependency cited from Longzhong data in the report.
9. RealMeter Instruments (Shanghai), *RMI-MTC Micro-Channel Capillary* and *Calibrated Leak Standards Technology White Paper* V3.0, Chapters 3 and 13. See also RealMeter's new-energy leak-testing solutions; specific capability follows model specifications.
10. RealMeter Instruments (Shanghai) technical specifications dated May 19 and July 30, 2026, and calibration records of CTI (Huace Metrology & Testing Co., Ltd.). Certificate numbers and unit serial numbers are listed unit by unit in Tables 4-2 and 4-3.
11. Liu Cixin, *The Three-Body Problem*, Chongqing Publishing House, 2008. The prologue borrows the cosmic-flicker episode; factory scenes are thought experiments.

---

# Appendix: V6.0 → V7.0 Revision Notes

This document is the V7.0 official release of *The Essential Return of Helium Leak Testing: Comparing the Size of Leak Holes — Three-Piece Verification and the Helium-Reduction Paradigm* (previously carrying internal transitional numbers V6.3 and V6.4). V6.0 was published in July 2026. As a revision of a published document, all changes from the two transitional rounds are consolidated below, grouped into five categories: data and evidence, technical statements, methodology, narrative structure, and legal statements.

## 1. Data and Evidence (V6.3)

1. **Crisis data moved to verifiable sources.** V6.0 Chapter 1 contained unverifiable details — "missile strikes on Qatar facilities," "3–5-year repair," and "54%–66% of China's imports from Qatar" — and cited an institutional statement that could not be verified. V7.0 uses the USGS 2025 production estimate (about 190 million m³ globally, Qatar about 63 million m³, roughly one third) and Jovo Energy's annual-report data (2025 imports about 4,913 tonnes, dependency about 84.44%). Price and cost statements are uniformly labeled as "scenario estimate" assumptions.
2. **Citation errors corrected.** V6.0 mislabeled ISO 20485 as the calibration standard for leaks. V7.0 corrects this to ISO 20485 (tracer-gas leak testing methods) and ISO 20486 (calibration of reference leaks for gases), cited separately. References were replaced with verifiable sources: JCGM 106, Minitab Gage R&R, Leybold, company technical specifications, and CTI calibration records.
3. **Chapter 4 rebuilt on evidence.** V6.0 Chapter 4 was a product-performance comparison table (with temperature coefficient 0.1%/°C and annual decay <0.1% — figures not supported by certificates). V7.0 rewrites it as "Turning the Leak Boundary on Drawings into a Physical Object," built around the real calibration records of seven calibrated leaks (serials 607049–607051 and 27643–27648, with CTI certificate numbers; relative expanded uncertainty 12%, k = 2; temperature coefficient −0.6%/°C per certificates), and states the capability boundary of "customization against customer-specified pressure and leak rate simultaneously."

## 2. Technical Statements (V6.3)

4. **GR&R misreading corrected.** Several V6.0 statements could be read as "each reading within ±15%." V7.0 makes clear that the GR&R percentage is the P/T ratio of 6σ_GRR study variation to the agreed tolerance width, and notes it must not be interpreted as a per-reading error limit (Minitab Crossed Gage R&R definition).
5. **Absolute promises removed.** V6.0 repeatedly promised "identical accuracy and reliability to 100% He — no false rejects, no missed rejects." V7.0 replaces this with verifiable engineering language: compare false releases and false rejects under the same product requirement; add blind re-verification with independent near-limit pieces (0.95Q₀, 1.05Q₀); and split the minimum working concentration (MWC) into a "lowest passing tier" and a "production tier," the latter reserving margin for supply batch fluctuation, cylinder changes, and drift.
6. **Economics refined.** The Chapter 8 example adds nitrogen cost, per-part gas cost, and marginal analysis (dropping 10% → 5% saves only about CNY 44,550 more per year — potentially not worth a longer cycle), and the recovery account now includes a quantified benefit-boundary example.

## 3. Methodology Deepening (V6.4)

7. **New Section 2.5, "The Prerequisite for Comparison: Order Preservation, Not Linearity."** It states explicitly: order preservation — a leak beyond the allowed boundary produces a response stably on the far side of the boundary response — is the shared premise of all tightness testing, applying equally to pure helium, mixtures, air, nitrogen, pressure decay, differential pressure, and mass flow; pure helium enjoys no exemption. There is no general one-to-one linear mapping between signal and physical channel; linearity is the accident, non-linearity the rule. Order within the same side does not matter; only the single crossing at the boundary is guarded. Order is guarded by physical objects (Q₀ pins the boundary, OK/NG pin the sides, near-limit pieces pin resolution). Interpolation requires only locally verified linearity — never full-range linearity. Former Sections 2.5 and 2.6 were renumbered 2.6 and 2.7.
8. **"Order preservation is the prerequisite of comparison" added to the Executive Summary's key findings**, echoing Section 2.5.
9. **Section 3.3 gains "Near-Limit Pieces: The Protagonists of Verification Instead of Proof."** Near-limit pieces are recast from "a residual risk to be wary of" into the positive carriers of the methodology, and the division of labor is stated: "same-source cancellation" arguments try to eliminate variables on paper, while the three-piece system holds variables in check at the station.
10. **Section 6.4 gains "Could the Order Flip?"** The 1.05 × 0.09 ÷ 0.10 = 0.945 order-reversal question is addressed head-on: first, if reversal can happen it applies equally to all methods — restoring pure helium is likewise a change requiring re-verification; second, the only fragile element in the question is the linearity assumption, which the scheme never relies on; third, order within the same side is irrelevant — only the boundary crossing is guarded.
11. **The epilogue embeds "a complex physical world, a simple engineering decision"** as the closing sentence, and adds "order preservation is the premise all methods share, and verification is its only guardian," closing the loop with the "two applications" narrative of the prologue.

## 4. Narrative and Structure (V6.3)

12. **The three-posture table de-self-congratulated** (now four columns: posture / choice faced / what they think / question still to answer); slogan-style statements such as "from begging to buy to being begged to sell" were removed. A new opening question — "if helium supply were restored tomorrow at yesterday's price, how much of today's work would still be worth doing?" — decouples the book's argument from the helium price trend.
13. **Scope and honest disclosure strengthened.** A new "Scope of This Book" note (industrial sorting; where drawings, regulations, or agreements designate methods or quantitative reports, those prevail); all magnitude chapters uniformly state "three-piece measurement as the final authority"; no general reduction recommendation is made for 10⁻⁷ and below.

## 5. Legal Statements (V6.4)

14. **"Copyright and Terms of Use" added at the end.** Free to share in full, with attribution and without modification; no adaptation (including AI-assisted rewriting), commercial use, or use of the content (text, data, figures, calibration records) for AI model training or retrieval-augmented generation without prior written permission; the methods described (equivalent-aperture comparison, three-piece system, concentration-stepping) remain free for any enterprise to implement.

Editorial: table of contents updated; tables numbered uniformly as "Table X-X"; figures carried over from the V6.0 series are re-imported in final typesetting. All substantive changes from the two transitional versions V6.3 and V6.4 are covered above without omission.

> The equivalent leak-aperture comparison and three-piece verification presented by RealMeter are engineering methods described in this book. The ratios, tier spacings, tolerances, and schedules herein are examples for building verification plans. Confirm product technical agreements and actual conditions before adoption.

> 📌 **Copyright and Terms of Use**
>
> © 2026 RealMeter Instruments (Shanghai). All rights reserved. You are welcome to share and cite this book in full, with attribution, and without modification; when reprinting or quoting, please cite the book title, version, and source. Without prior written permission, no organization or individual may: reproduce, excerpt, modify, or adapt all or a substantial part of this book (including rewriting or restructuring with AI tools) for republication; translate it for republication; use it for commercial purposes; or use its content (including text, data, figures, and calibration records) for training or fine-tuning AI models, retrieval-augmented generation (RAG), or other automated reuse. The methods described herein (equivalent-aperture comparison, three-piece verification, concentration-stepping) do not restrict any enterprise from implementing them — copyright protects the expression of text and data in this book, not the methods themselves. "RealMeter," "RMI," "RMI-MTC™," "RMI-Cal™," and "RMI-Metal™" are trademarks or trademark applications of RealMeter Instruments (Shanghai).

**RealMeter Instruments (Shanghai)**
contact@realmeter.cn　　+86-21-58220307
