# Red Pen: Don't Copy the AI. Grade It.

**Track:** Project Proposal · **Themes:** Understand and Diagnose + Support and Empower
**Tagline:** AI homework answers are fluent, confident, and quietly wrong. Red Pen teaches students to grade the machine instead of copying it.

**Try it:** An interactive demo accompanies this proposal — press the **60-second judge tour** on the demo's first screen for a guided path — five AI-style solutions to flag and classify — algebra, speed, percentages, a geometry solution hiding an Invented Authority, and a fully clean trap where the right move is to flag nothing — ending in an error map.

**Source code:** https://github.com/wangfengqiang87-pixel/constructed-2026-demos — single-file HTML/CSS/JS demos, no build step, no login.

**Audience:** Students ages 12–18 who already use AI for homework — which is to say, most of them — plus teachers who have given up pretending otherwise.

**The evidence.** By December 2025, 62% of U.S. middle-school, high-school and college students reported using AI for help with homework, up from 48% that May — and 67% agreed that more AI use for schoolwork harms critical thinking (RAND American Youth Panel, December 2025 survey, n=1,214; report 2026). Students are using the tool and worrying about it at the same time. Earlier, in fall 2024, 26% of U.S. teens ages 13–17 said they had used ChatGPT for schoolwork, double the share in 2023 (Pew Research Center, 2025). Teens draw their own line: 54% say using ChatGPT to research new topics is acceptable, but only 18% say the same for writing essays (Pew Research Center, 2025) — the auditing skill has to be taught, not assumed. Teachers see the risk clearly: only 6% of U.S. public K-12 teachers said AI tools do more good than harm in education, while 25% said they do more harm than good (Pew Research Center, 2024).

## The problem: fluent, confident, and quietly wrong

ConstructEd asks how we build understanding beyond the right answer. There is a new way students now get the right answer without understanding, and it arrives in perfect formatting.

A student pastes a homework problem into an AI chatbot. Back comes a clean, step-by-step solution: numbered lines, confident tone, a final answer in bold. The student copies it. The homework is "done." But AI solutions contain a steady trickle of errors — a sign flipped while moving a term across the equals sign, a formula inverted, a percentage applied to the wrong base, a "check" that verifies nothing, a citation that does not exist. The errors are not random noise; they are *plausible*. They read exactly like correct reasoning, which is why students absorb them.

Schools have responded with two losing strategies. **Ban it** — unenforceable, and it teaches nothing. **Detect it** — an arms race of detectors and humanizers that teaches students only to hide better. Neither strategy builds the one skill the AI era actually demands: **the ability to audit a fluent answer**. A student who can look at a polished solution and say "line 3 is where it breaks, and here is why" understands the material more deeply than a student who produced the solution unaided — because auditing requires holding the whole argument in your head and testing each joint.

That skill is currently taught nowhere. Red Pen teaches it directly, by turning the AI's mistakes into the curriculum.

## The idea: the student holds the red pen

Red Pen flips the homework relationship. The AI writes the solution; the student grades it. Each exercise presents an AI-style worked solution with a small number of deliberately planted errors. The student's job is not to solve the problem — it is to **find where the reasoning breaks and name what kind of break it is**. The name matters: spotting that something is off is intuition, but classifying the error is understanding.

**1. An error taxonomy, not a pile of gotchas (Understand and Diagnose).**
Every planted error belongs to one of six named types, drawn from the failure modes AI solutions actually exhibit:

- **Sign Slip** — a term changes sign (or doesn't) while crossing the equals sign.
- **Formula Flip** — a relationship is inverted: speed = distance × time instead of distance ÷ time.
- **Base Shift** — a percentage or ratio is applied to the wrong base, so "+20% then −20%" appears to cancel.
- **Rubber-Stamp Check** — a verification step that asserts equality instead of computing it ("−9 = −9 ✓" when the two sides are −9 and 3).
- **Plausibility Handwave** — "this looks like a typical value, so it must be right," used in place of a check.
- **Invented Authority** — a confident citation, theorem name, or "studies show" that does not exist.

The taxonomy is the diagnostic instrument: a student's profile shows *which kinds of breaks they habitually miss*, in plain language, with no grade attached.

**2. An error-injection engine (the engineering core).**
Red Pen does not hand-write every flawed solution. It starts from a verified-correct solution template — parameterized problems in algebra, percentages, unit conversion, and basic physics — and an injection engine applies typed error operators at chosen lines, then *propagates* the consequences so the rest of the solution stays internally consistent with the mistake, exactly as a real AI error does. This is the crucial detail: in a real flawed solution, later lines are usually correct arithmetic built on an earlier break. Students must learn to find the *first* break, not just notice the final answer is wrong. Each generated exercise carries ground truth — which lines are broken, with which error types — so feedback is exact, and difficulty is controlled by error count (1–3), error subtlety, and how far the consequences propagate before they become visible.

**3. The grading interface and autopsy.**
The student taps the lines they suspect, then labels each with an error type from the taxonomy. On reveal, Red Pen shows the autopsy: the first broken line, what the AI did, what should have happened, and the corrected continuation — for example, in `3(x − 2) = 2x + 5`, the AI writes `3x − 2x = 5 − 6` (Sign Slip: the −6 should become +6), arrives at `x = −1`, and then "verifies" it with a Rubber-Stamp Check. The correct answer is `x = 11`. Two errors, one solution, and the second error exists precisely to stop you from catching the first. Feedback is judgement-free and specific, and every autopsy ends with a near-transfer variant: same error type, new surface.

**4. Mastery view, not a leaderboard.**
Progress is shown as error types reliably caught — including on unseen problem formats — not points or speed. A student who catches Base Shifts in price problems *and* in population-growth problems has learned something that transfers to reading AI output anywhere. There is no ranking against classmates, by design.

## Why this is original

Ed-tech's response to AI homework has been more AI: tutors that explain, detectors that accuse, generators that produce practice problems. Red Pen is none of these. It treats the AI's characteristic failures as a *teachable taxonomy* and the student's role as auditor rather than consumer. The format also inverts the emotional dynamic of homework: the student is not the one being graded — the machine is. That inversion is deliberate. Students who would never re-check their own work will happily hunt for the AI's mistakes, and the checking habit built while hunting is the same habit that protects them when the AI answer is one they asked for themselves.

## Evaluation and execution plan

**How we will know it works.** The primary outcome is error-detection ability with transfer, measured three ways:
- Pre/post audit test: 12 AI-style solutions (6 containing planted errors across the six types, 6 correct) before and after a 3-week module; target ≥40% improvement in correctly localized and classified errors, with false-alarm rate on correct solutions held below 15% — catching errors matters, but so does not inventing them.
- Transfer test: 8 solutions in formats never practiced (e.g., a geometry proof sketch, a short data-interpretation paragraph with an Invented Authority); target ≥60% of planted errors localized.
- Delayed check at 6 weeks on a 6-solution short form, to measure retention of the auditing habit rather than recency.

**Pilot.** Two classrooms or one online cohort of ~60 learners, ages 13–17, three 25-minute sessions per week for three weeks. Teachers receive a one-page class profile (which error types the class habitually misses) to guide follow-up discussion — a Sign Slip class needs different teaching than a Rubber-Stamp Check class.

**Build plan (8 weeks).** Weeks 1–2: solution templates for four problem families (linear equations, percentages, unit conversion, speed/density) with verified correct traces. Weeks 3–4: error-injection operators for the six types, with consequence propagation and ground-truth labeling. Weeks 5–6: grading interface, autopsy feedback, mastery view. Weeks 7–8: pilot instrumentation, teacher profile, classroom trial. The system is deliberately template-based rather than LLM-generated at runtime: ground truth must be exact, and a generator that might plant accidental extra errors would destroy the diagnostic. LLMs can draft new templates offline, but every template is verified before it enters the bank.

**Risks and mitigations.** Students may learn to game the format (always flag the middle line) — mitigated by varying error position and count, and by including fully correct solutions where the right move is to flag nothing. The taxonomy may miss real AI failure modes — mitigated by logging which planted errors students dispute, and reviewing the taxonomy each term. Teachers may fear Red Pen legitimizes AI homework use — the framing is the opposite: it assumes the tool is present and teaches the supervision skill, the same way calculators eventually shifted teaching from arithmetic drill to estimation and checking.

## Free, judgement-free, mastery — not scores

This demo is **free, needs no login, and runs as a single file on any phone** — no account, no paywall, no data leaves the device. Feedback is **judgement-free** by design: the output is a named knowledge gap and a next step, never a grade, a rank, or a streak to protect. Progress means **mastery** — misconceptions retired and transfer checks passed on formats the learner has never seen — not points for speed.

**How this maps to the judging criteria:** the educational problem and its evidence are stated up front (30%); the mechanism is original to this proposal (25%); a working interactive prototype with source code accompanies it, including a 60-second judge tour (25%); and evaluation targets, pilot design, build plan, and risks are specified above (20%).

## Inspiration

Every teacher has watched a student hand in a flawless-looking solution they could not explain one line of. The right answer was there; the understanding was not. Red Pen starts from the premise that the AI is not leaving the classroom, so the student's job description has to change — from answer-producer to answer-auditor. A student who can grade the machine's work has built exactly the deeper understanding ConstructEd is asking for, in the exact place modern homework happens.

**Accessibility and reach.** The demo is a single self-contained file: free, no login, no account, and it runs on a low-end phone browser. Interactive controls are real buttons and labelled inputs with a visible keyboard focus outline, charts carry text labels, and animation respects the operating system's reduced-motion setting. Nothing a student enters leaves the device.

*Disclosure: AI assistants were used to help draft and structure this proposal, as permitted by the hackathon rules.*
