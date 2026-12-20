# Attention Receipt — You Can't Manage What You Misremember

**ConstructEd 2026 · Project Proposal track · Theme: Support and Empower / Understand and Diagnose**

> **Tagline:** Students don't have a phone problem first — they have a measurement problem. Predict your screen time, then read the receipt.
>
> **Try it:** An interactive demo accompanies this proposal — press the **60-second judge tour** on the demo's first screen for a guided path — estimate one student's day, print the attention receipt, and get a blind-spot diagnosis.

**Source code:** https://github.com/wangfengqiang87-pixel/constructed-2026-demos — single-file HTML/CSS/JS demos, no build step, no login.
>
> Ask a student how long they were on their phone yesterday and you will get a confident answer. It will also be wrong — usually by hours. This project is built on that gap.

**The evidence.** U.S. teens reported spending an average of 4.8 hours per day on social media, and 51% spent at least four hours daily (Gallup, 2023). U.S. teens ages 13–18 averaged 8 hours 39 minutes of entertainment screen media per day, not counting schoolwork (Common Sense Media Census, 2021). And fragmentation is the hidden half: in a week-long phone-tracking study of U.S. 11- to 17-year-olds, participants received a median of 237 notifications a day and picked up their phones a median of 51 times (Common Sense Media, 2023).

## 1. The problem: students don't have a phone problem first — they have a measurement problem (30%)

Every conversation about phones and learning starts with the wrong number. Parents quote screen-time reports students never look at. Schools ban devices and measure compliance. Students insist they "only checked for a minute" — and sincerely believe it, because fragmented use is genuinely hard to remember: dozens of short pickups leave almost no memory trace, while one long video feels like "the" phone session of the day.

That misremembering is not a character flaw; it is the mechanism. Attention research has long shown that self-reported media use diverges sharply from logged use, and that task-switching carries a refocusing cost each time attention returns to demanding work. A student who believes yesterday's scrolling cost 40 minutes will rationally conclude it is harmless. A student who sees it cost 4 hours 12 minutes, across 87 unlocks and 214 app switches, with the longest unbroken study block at 26 minutes, is looking at a different problem — one that is finally sized correctly.

This is ConstructEd's theme in another domain. GPA can stay flat while college readiness falls; likewise, a student can feel "basically focused" while their actual attention is shredded into pieces too small for deep learning. The right answer ("I barely used my phone") is not the same as understanding. Before we ask students to change behavior, we should teach them to read their own attention the way they would read a receipt: line by line, with a total at the bottom.

Three specific failures make current tools ineffective:

- **Lockout apps** treat attention as a discipline problem. Students route around them, resent them, and learn nothing about their own patterns.
- **Screen-time dashboards** report totals nobody interprets. A raw number ("5h 03m") carries no meaning until it is converted into something a student values.
- **Streaks and points** reward abstinence theater. A student can keep a streak and still fragment every study session with "quick checks" the streak never sees.

## 2. Originality: a receipt, a prediction, and a diagnosis (25%)

**Attention Receipt** does three things no lockout or dashboard does:

1. **Predict before you peek.** Each evening, before seeing any data, the student estimates yesterday's total phone time and number of unlocks. The estimate is locked in. Only then does the receipt print. The learning object is not the phone use — it is the *estimation error*. Students discover their personal bias pattern (see §3) the same way a physics student discovers a miscalibrated instrument: by comparing prediction to measurement, repeatedly.

2. **Convert minutes into forgone learning.** The receipt does not stop at "4h 12m." It itemizes the day and converts it: 252 minutes is five full 50-minute lessons; at two minutes per vocabulary word with review, it is roughly 126 words; at a 200-words-per-minute reading pace, it is about 50,000 words — a 200-page book. Fragmentation gets its own line: 214 app switches, modeled at a conservative 30 seconds of refocusing cost each, add up to about 1 hour 47 minutes of "attention tax" paid on top of the scrolling itself. These conversions are shown as explicit models with visible assumptions, not as scare numbers — students can challenge the exchange rate, which is itself a numeracy exercise.

3. **Diagnose the bias, don't shame the student.** Each receipt classifies the student's estimation pattern into a small, non-judgmental taxonomy:
   - **Time underestimation** — total hours remembered far below logged hours (the classic "only 20 minutes").
   - **Fragmentation blindness** — total time roughly right, but unlocks and switches underestimated by half or more; the student remembers sessions, not interruptions.
   - **Study-window leakage** — overall use looks moderate, but pickups cluster inside homework hours, so the damage lands exactly where deep work was supposed to happen.

   The taxonomy matters because each pattern has a different fix, and because "you're addicted" helps no one while "your blind spot is fragmentation, not total time" is actionable and judgement-free.

## 3. The solution (25%)

A lightweight web app (phone-first, no install) with four components:

**a) The nightly prediction (60 seconds).** Two questions — "How long were you on your phone yesterday?" and "How many times did you unlock it?" — answered with sliders before any data is shown. Prediction-first is the pedagogical core: it converts passive reporting into an active calibration exercise.

**b) The receipt.** A single screen styled like an itemized bill: total time, unlocks, app switches, longest focus block, pickups during the student's self-declared study window, the attention-tax line, and the learning conversions. Below the total, one sentence names the day's bias pattern and how the estimate compared with reality ("You estimated 1h 30m and 30 unlocks. The receipt says 4h 12m and 87. Your blind spot today: fragmentation.").

**c) The weekly ledger.** Seven receipts roll up into a week view: total hours (a 4h-12m day is 29.4 hours a week), estimation accuracy trend, and focus-block length trend. The headline metric is not "less phone" — it is **calibration**: is the gap between predicted and actual shrinking? A student whose estimates converge on reality has learned something durable even before behavior changes.

**d) The focus experiment.** Once a week, the student designs one small experiment against their diagnosed pattern — e.g., a fragmentation-blind student tries "phone in another room for one 50-minute block" and predicts the effect on pickups before running it. Prediction, intervention, receipt: the scientific method applied to one's own attention, which is the real curriculum here.

**Worked example (the demo day).** Estimate: 1h 30m, 30 unlocks. Receipt: 4h 12m (252 min), 87 unlocks, 214 switches, longest focus block 26 min, 23 pickups inside the 19:00–21:00 study window. Conversions: ≈5 lessons, ≈126 vocabulary words, ≈50,000 words of reading; attention tax ≈1h 47m, for a total attention spend of ≈5h 59m. Diagnosis: fragmentation blindness with study-window leakage. The interactive demo submitted with this proposal walks through exactly this day.

**Where the numbers come from (feasibility, stated plainly).** The receipt needs four aggregate counters — total screen time, unlock/pickup count, app-switch count, and pickup timestamps inside the study window — and each has a real, permission-gated source. On **Android**, `UsageStatsManager` (special-access permission the student grants in Settings) returns per-app foreground time and session events, from which total time, pickups, and switches are aggregated on-device. On **iOS**, Apple's Screen Time frameworks (FamilyControls + DeviceActivity) deliberately keep raw usage inside a report extension: the app can show threshold-based aggregates to the student but cannot export a surveillance feed — which matches our privacy design rather than fighting it, at the cost of coarser switch counts. Where a platform counter is unavailable or the student declines permission, the fallback is **manual calibration**: the student reads yesterday's totals off the built-in Screen Time / Digital Wellbeing screen and enters two numbers (total time, pickups) in under 30 seconds; switch count is then estimated from pickup sessions and labelled as an estimate on the receipt. Aggregation happens on the student's device in every path; only the summary receipt — never app-by-app history — can be shared, and only by the student. If a counter cannot be sourced honestly, the receipt prints "not measured" rather than inventing a number: a calibration tool that fabricates its ground truth teaches the opposite lesson.

**Data & privacy by design.** The app needs only aggregate counters (total time, unlock count, switch count, timestamps of pickups) — never message content, never app-by-app surveillance shared with adults. Receipts belong to the student; sharing is opt-in and summary-level. This is deliberate: a tool students experience as surveillance will be gamed or abandoned, and the learning goal — honest self-measurement — requires trust.

## 4. Evaluation and planning (20%)

**Pilot design (8 weeks, one school or after-school program, ~60 students aged 13–18):**

- **Weeks 1–2, baseline:** nightly predictions + receipts, no experiments. Measure initial estimation error (predicted vs. actual time and unlocks) and baseline focus-block length.
- **Weeks 3–7, intervention:** weekly focus experiments matched to each student's bias pattern.
- **Week 8, follow-up:** receipts continue; measure whether calibration persists without prompts.

**Primary outcomes:**

1. **Estimation accuracy** — median absolute error of predicted daily phone time; target: error at least halved from baseline by week 7 (e.g., from ~2.5 hours to ~1 hour). This is the learning outcome: a calibrated self-model.
2. **Focus-block length** — median longest unbroken study block; target: +15 minutes over baseline.
3. **Study-window pickups** — target: −30% during self-declared study hours.

**Secondary outcomes:** self-reported homework completion time for a fixed assignment type, and a short pre/post survey on perceived control over attention (the empowerment claim must be measured, not asserted). We will report null results honestly: if calibration improves but behavior does not, that is still a publishable finding about where the bottleneck sits, and it tells us the experiment-design component needs strengthening.

**Build plan:** Weeks 1–2, receipt renderer + prediction flow (the demo is the seed); weeks 3–4, aggregate-counter ingestion and weekly ledger; weeks 5–6, bias classifier and experiment templates; weeks 7–8, pilot hardening and privacy review. The stack is intentionally boring — a static front end and a small API — because the innovation is pedagogical, not infrastructural.

**Risks and mitigations:** students gaming estimates (mitigated: calibration, not low usage, is the scored metric — there is nothing to gain by lying to your own receipt); parental demand for surveillance access (mitigated by design: summary-only, student-owned); novelty wearing off (mitigated by the weekly experiment cycle, which changes the question every week).

## Free, judgement-free, mastery — not scores

This demo is **free, needs no login, and runs as a single file on any phone** — no account, no paywall, no data leaves the device. Feedback is **judgement-free** by design: the output is a named knowledge gap and a next step, never a grade, a rank, or a streak to protect. Progress means **mastery** — misconceptions retired and transfer checks passed on formats the learner has never seen — not points for speed.

**How this maps to the judging criteria:** the educational problem and its evidence are stated up front (30%); the mechanism is original to this proposal (25%); a working interactive prototype with source code accompanies it, including a 60-second judge tour (25%); and evaluation targets, pilot design, build plan, and risks are specified above (20%).

## Closing

We do not need another app that locks students out of their phones or guilts them with a total. We need students who can *read* their own attention — predict it, measure it, spot their blind spots, and run experiments on themselves. That is understanding beyond the right answer, applied to the one resource all other learning depends on.

*AI disclosure: this proposal and its interactive demo were drafted with AI assistance, as encouraged by the ConstructEd rules; the concept, worked example, and evaluation design were reviewed and edited by the author.*

**Accessibility and reach.** The demo is a single self-contained file: free, no login, no account, and it runs on a low-end phone browser. Interactive controls are real buttons and labelled inputs with a visible keyboard focus outline, charts carry text labels, and animation respects the operating system's reduced-motion setting. Nothing a student enters leaves the device.
