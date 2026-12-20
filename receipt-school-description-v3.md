# Receipt School: Decode the Discount, Master the Math

**Track:** Project Proposal · **Themes:** Understand and Diagnose + Explain and Explore
**Tagline:** Students can compute 20% off in class and still misread every real offer in a store. Receipt School uses real promotion rules to diagnose why.

**Try it:** An interactive demo accompanies this proposal — press the **60-second judge tour** on the demo's first screen for a guided path — three receipts (threshold, stacking order, transfer) where you predict the total, state your reason, and get a wrong-answer autopsy.

**Source code:** https://github.com/wangfengqiang87-pixel/constructed-2026-demos — single-file HTML/CSS/JS demos, no build step, no login.

**Audience:** Middle- and high-school students (ages 12–18), plus any adult who has ever stared at a receipt wondering why the total is not what they expected.

**The evidence.** On average across OECD countries, 18% of 15-year-olds performed below the baseline level of financial literacy in PISA 2022 — the level needed to apply knowledge to everyday financial decisions (OECD, 2024). Among low-performing students, 64% still said they knew how to manage their own money (OECD PISA 2022, 2024): the gap is not only skill, it is calibration. And the core misconception is measurable: in a classic experiment, 59% of university students simply added two successive discounts together, and only 26% calculated the total correctly (Chen & Rao, Journal of Consumer Research, 2007).

## The problem: the right answer, the wrong understanding

ConstructEd asks how we help people build deeper understanding instead of chasing perfect scores. I have watched this exact gap from the other side of the counter.

For five years I have worked as a product manager for commercial shopping malls in China — designing promotion mechanics, coupon systems, checkout and payment flows, and the consumer app shoppers use to claim offers. My job was to build the rules. And every day, I watched people who could compute "20% off" on a classroom worksheet fail to evaluate a real offer in a real store:

- "Spend ¥300, save ¥50" (about $42 / $7) feels like a bigger discount than 20% off — until you check what it does to a ¥310 basket (it is 16.1% off, and only if you were going to spend ¥300 anyway).
- Two coupons that each look generous cannot stack, or stack in an order that changes the final price by more than either coupon's face value.
- "Buy one get one 50% off" is read as "50% off everything."
- A coupon expiring tonight pushes people to buy things they did not want, at a "discount" that costs them money.

These are not arithmetic failures. The arithmetic is easy; students get it right in class. They are **misconception failures**: percentage treated as an absolute amount, thresholds ignored, stacking order invisible, base price never questioned. The learner produces a confident, wrong decision — the right-answer habit applied where understanding was needed. Percent, ratio, and conditional logic are core school mathematics, yet the place students will use them most for the rest of their lives — the checkout — is exactly where school never tests them. Financial-literacy programs usually teach saving and budgeting in the abstract; almost none teach learners to *decode the rule system* that retailers actually run.

## The idea: the receipt is the textbook

Receipt School turns real promotion mechanics into a diagnostic learning system. Instead of drilling percentage problems with made-up numbers, learners work inside a faithful simulator of how retail offers actually behave — thresholds, stacking rules, caps, expiry, member pricing — and the system diagnoses *which misconception* produced each wrong decision, not just that the answer was wrong.

The design has four parts:

**1. Misconception-first diagnostic (Understand and Diagnose).**
A 24-item diagnostic presents realistic offers (modeled on mechanics I have shipped in production) and asks not only "what do you pay?" but "why?" Each distractor is engineered to expose one of six documented misconception types: percent-as-amount, threshold blindness, stacking-order error, base-price neglect, BOGO misreading, and expiry-pressure buying. The output is not a score — it is a misconception map, shown to the learner in plain language, with no grade attached.

**2. A real rule engine, not canned examples (Explain and Explore).**
The simulator implements an actual promotion rule engine of the kind used in mall POS systems: threshold rules ("spend X save Y"), percentage rules with caps, item-level vs. order-level discounts, stacking eligibility and application order, and time-boxed expiry. Learners can change one variable at a time — add an item, swap a coupon, reorder the stack — and watch the receipt recompute line by line, with each line annotated by the rule that produced it. The receipt becomes an explanation, not a verdict.

**3. Wrong-answer autopsy.**
When a learner's prediction misses, the system replays their reasoning against the rule trace: "You expected ¥240. The coupon applied after the member discount, not before — that order cost you ¥12." Feedback targets the misconception, in a judgement-free tone, and immediately offers a near-transfer variant to try again.

**4. Mastery view, not a leaderboard.**
Progress is shown as misconceptions retired and transfer checks passed — can the learner evaluate an offer type they have never seen? There are no points for speed and no ranking against classmates, by design: the goal is understanding that survives contact with a real store.

## Why this is original

Ed-tech already has thousands of percentage drills and AI homework helpers. What it does not have is the retailer's rulebook as curriculum. The mechanics in Receipt School are not invented for a textbook; they are the production rules of a working coupon and checkout system, simplified only where real systems add legal fine print. That authenticity is the pedagogy: learners are not practicing for a test about discounts — they are rehearsing the exact decisions they will make with their own money, in an environment where being wrong is free and instructive.

## Evaluation and execution plan

**How we will know it works.** The primary outcome is misconception reduction with transfer, measured three ways:
- Pre/post diagnostic: the same 24-item misconception inventory before and after a 3-week module; target ≥40% reduction in targeted misconception responses.
- Transfer test: 8 unseen offer formats (e.g., points-as-currency, tiered cashback) never practiced in the simulator; target ≥65% correct decisions with correct reasoning.
- Delayed check at 6 weeks on a 12-item short form to measure retention, not just recency.

**Pilot.** Two classrooms or one online cohort of ~60 learners, ages 13–16, three 30-minute sessions per week for three weeks. Teachers receive a one-page misconception report per class (which of the six types dominates) to guide follow-up discussion.

**Build plan (8 weeks).** Weeks 1–2: rule engine core (threshold, percent-with-cap, stacking order) and receipt renderer. Weeks 3–4: diagnostic item bank and misconception mapping. Weeks 5–6: autopsy feedback and mastery view. Weeks 7–8: pilot instrumentation, teacher report, and classroom trial. The stack is a standard web app; the rule engine is deliberately small — a few hundred lines — because real promotion logic is mostly order and eligibility, not exotic math. That smallness is a feature: a teacher or student can read the rules.

**Risks and mitigations.** Offer formats vary by country — mitigated by parameterizing currency and mechanic templates rather than hard-coding one market. Learners may game the simulator by trial and error — mitigated by requiring a written prediction and reason before each reveal. Retailers may dislike being "decoded" — the curriculum teaches evaluation, not exploitation; every mechanic taught is one shoppers are entitled to understand.

## Free, judgement-free, mastery — not scores

This demo is **free, needs no login, and runs as a single file on any phone** — no account, no paywall, no data leaves the device. Feedback is **judgement-free** by design: the output is a named knowledge gap and a next step, never a grade, a rank, or a streak to protect. Progress means **mastery** — misconceptions retired and transfer checks passed on formats the learner has never seen — not points for speed.

**How this maps to the judging criteria:** the educational problem and its evidence are stated up front (30%); the mechanism is original to this proposal (25%); a working interactive prototype with source code accompanies it, including a 60-second judge tour (25%); and evaluation targets, pilot design, build plan, and risks are specified above (20%).

## Inspiration

I spent five years building the machine that prints the receipt. Receipt School is the other side of that work: teaching people to read it. If a student leaves able to say *why* an offer is or is not good — beyond whether the final number looks small — that is the deeper understanding ConstructEd is asking for, practiced where it will actually be used.

**Accessibility and reach.** The demo is a single self-contained file: free, no login, no account, and it runs on a low-end phone browser. Interactive controls are real buttons and labelled inputs with a visible keyboard focus outline, charts carry text labels, and animation respects the operating system's reduced-motion setting. Nothing a student enters leaves the device.

*Disclosure: AI assistants were used to help draft and structure this proposal, as permitted by the hackathon rules. The promotion mechanics, misconception taxonomy, and product design are drawn from my own professional work.*
