# Hint Ladder: The Tutor That Won't Tell You

**Track:** Project Proposal · **Themes:** Support and Empower + Understand and Diagnose
**Tagline:** AI tutors hand over the answer and steal the learning. Hint Ladder gives the smallest hint that unblocks you — and tracks how independently you climbed.

**Try it:** An interactive demo accompanies this proposal — press the **60-second judge tour** on the demo's first screen, climb a hint ladder rung by rung across six hand-authored demo problems (equations, percent base, rates, fractions, geometry, word problems), and watch your independence score and mastery map respond.

**Source code:** https://github.com/wangfengqiang87-pixel/constructed-2026-demos — single-file HTML/CSS/JS, no build step, no login.

**Audience:** Students ages 12–18 who reach for an AI chatbot the moment they are stuck, and their teachers.

**The evidence.** By December 2025, 62% of U.S. students from middle school through college reported using AI for homework help (RAND American Youth Panel, December 2025 survey, n=1,214; report 2026) — the question is no longer whether students use AI, but what shape that help takes. In fall 2024, 26% of U.S. teens ages 13–17 said they had used ChatGPT for schoolwork, double the share in 2023 (Pew Research Center, 2025). What that help does to learning depends entirely on its design. In a field experiment with nearly 1,000 high school math students, unrestricted GPT-4 access raised practice performance by 48% — but when the AI was taken away, those students scored 17% *worse* than classmates who never had it; a version prompted to give teacher-designed hints instead of answers largely erased that harm (Bastani et al., *PNAS*, 2025). Design cuts the other way too: in a Harvard randomized trial (N = 194), students using a purpose-built AI tutor showed median learning gains more than double those of an active-learning class, in less time (Kestin et al., *Scientific Reports*, 2025). **The shape of help decides whether learning happens** — and today's default shape is a finished answer.

## The problem: help that arrives as an answer

Getting stuck is where learning happens — and where students quit or copy. A full worked answer feels like help but functions as substitution: homework completes, understanding does not. Worse, it trains a reflex — stuck means ask, receive, transcribe — until "I solved it" and "I watched it be solved" feel identical.

The missing skill is help-seeking itself: knowing *what kind* of stuck you are, and asking for the smallest useful push. A student who cannot start, one who started wrong, and one arithmetic slip from done all need different things — today's AI tutors flatten all three into the complete solution. Hint Ladder starts from the opposite premise: **the best hint is the smallest one that unblocks you, and needing fewer hints over time is the outcome worth measuring.**

## The idea: five rungs, never the answer

Every problem ships with a hand-authored hint ladder of five typed rungs:

1. **Nudge** — reorients attention without new information ("both sides have an x-term; your job is to gather them").
2. **Concept** — names the underlying idea ("percentages apply to a base, and the base just changed").
3. **Representation** — rewrites the problem in a friendlier form ("write it as 3x − 6 = 2x + 5; now what moves?").
4. **First step** — performs the opening move and hands back control.
5. **Worked step** — walks the penultimate line; the final step and the answer remain the student's to produce.

The answer is never a rung, and no answer button exists anywhere. Students reveal one rung at a time; a stuck-slider first asks how stuck they feel — help-seeking as a diagnosable state, not a confession.

**Independence score and mastery map.** Each solve records rungs needed, per skill. The independence score responds to rungs used — judgement-free, no leaderboard — and the mastery map fills across skills (equations, percent base, rates, fractions, geometry, word problems), recommending the next problem as "your weakest neighbour" with the reason shown, never a black box. A wrong answer routes back to the rung addressing that exact slip, rather than ending the attempt.

**The teacher view.** Teachers see where the class stalls — which skills consume the most rungs, and at which rung type; a class stuck at Representation needs different teaching from one stuck at Concept. Ladders also print as rung cards for paper classrooms: no devices, no accounts. Every hint is hand-authored and teacher-approved before a student sees it; AI may draft candidates offline, never at runtime.

## Why this is original

Most AI tutors compete on explanation quality; static hint buttons on convenience. Hint Ladder is neither: its unit of design is the *typed, ordered, measured hint*, and its headline metric is help needed per problem, declining over time. That turns the Bastani finding into a product rule — if unrestricted answers leave students worse off, a tutor should be engineered, rung by rung, to withhold. It also gives students a language for stuckness: "I need a representation, not an answer." 

## Evaluation and execution plan

**How we will know it works.** The primary outcome is independence growth, measured three ways:
- **Rungs-needed trajectory:** median rungs per skill across a 4-week module; target ≥30% reduction from week 1 to week 4 on matched-difficulty problems.
- **Unaided transfer:** pre/post problem sets solved with no hints available, including sibling problems in formats never practiced; target ≥15-point gain in unaided solve rate. This is the guardrail metric — if rungs fall but unaided performance does not rise, students are gaming the ladder, not learning.
- **Delayed check at 6 weeks:** a short unaided set plus one ladder problem, to measure whether independence persists after the novelty fades.

Secondary outcomes: stuck-slider calibration, time-to-first-attempt before requesting a hint, and willingness to attempt hard problems (pre/post survey). Null results will be reported honestly — if independence improves in-tool but transfer does not, the ladders teach ladder-climbing, and the sibling-problem design needs strengthening.

**Pilot.** Two classrooms (~60 learners, ages 12–18), 4 weeks, three 25-minute sessions per week, printed rung cards alongside the demo so device access is not a filter. Teachers get a weekly one-page stall profile (skills × rung types). Data handling is deliberately boring: no accounts, no names leave the classroom, only aggregate rung counts.

**Build plan (8 weeks).** Weeks 1–2: authoring templates and 60 teacher-reviewed problems across six skills. Weeks 3–4: skill graph and weakest-neighbour recommendation. Weeks 5–6: teacher dashboard, stall profiles, print pipeline. Weeks 7–8: pilot instrumentation and classroom trial — single-file and dependency-free throughout.

**Risks and mitigations.** Authoring cost — mitigated by per-skill templates, teacher review rather than teacher writing, and ladder reuse across variants. Rung-spamming — the score rewards fewer rungs, the final step is always the student's, and unaided transfer is measured separately. Strong students — the ladder is opt-in, and zero-rung solves are the celebrated outcome. Teacher skepticism — this is the tool that refuses to do the homework.

## Free, judgement-free, mastery — not scores

This demo is **free, needs no login, and runs as a single file on any phone** — no paywall, no data leaves the device. Feedback is **judgement-free**: five rungs is data, not failure. Progress means **mastery** — fewer rungs, then unaided, then in a format never seen — not points for speed.

**How this maps to the judging criteria:** the educational problem and its evidence are stated up front (30%); the typed-ladder mechanism and independence metric are original to this proposal (25%); a working interactive prototype with source code accompanies it, including a 60-second judge tour (25%); and evaluation targets, pilot design, build plan, and risks are specified above (20%).

## Inspiration

Every student knows the moment: stuck at 9 p.m., homework due tomorrow, and the chatbot will simply finish it. The tragedy is not laziness — the smallest useful help was never on offer, only the complete answer. Hint Ladder treats being stuck as the beginning of learning, gives the least help that works, and measures the only progress that matters: needing it less.

**Accessibility and reach.** The demo is a single self-contained file: free, no login, no account, and it runs on a low-end phone browser. Interactive controls are real buttons and labelled inputs with a visible keyboard focus outline, charts carry text labels, and animation respects the operating system's reduced-motion setting. Nothing a student enters leaves the device.

*Disclosure: AI assistants were used to help draft this proposal and demo, as permitted by the ConstructEd 2026 rules. Hint ladders are hand-authored teaching examples.*
