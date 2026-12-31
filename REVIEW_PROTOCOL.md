# Medical Accuracy Review Protocol: ICU App

*A copy of the Claude Project doc "claude/Medical Accuracy Review Protocol.md", for agents that cannot open the Claude Project. If the two differ, the Project doc wins; update this copy to match.*

**Owner:** Kevon Hatamian, DO (final physician sign-off)
**Applies to:** every agent working on ICU Studies
**Adopted:** 2026-12-13

## Purpose

The ICU App teaches critical care fellows. Learners will act on what it says, so every piece of clinical content is checked by an independent fact-checking agent before it is published or shipped in the app. This document is the standing instruction for how that agent works.

## When the review runs

Run the fact-check agent whenever a chat produces or changes any of the following, before the content is published, committed or handed back as final:

- Teaching text, explanations, captions, tooltips or labels with clinical meaning
- Quiz and case questions, answer keys and explanations
- Numeric content: formulas, thresholds, targets, ranges, settings, doses, units
- Anatomy content: names, numbering, branching order, orientation of images or diagrams
- Algorithms, flowcharts and decision trees
- Any claim attributed to a trial, guideline or society

Pure UI, styling or code changes that do not touch clinical content skip the fact-check. If unsure, run it. Such changes may still need another reviewer: see "Additional reviewer roles".

## How the agent is set up

1. **Independent.** Spawn a fresh subagent that did not write the content. Give it only the content to check and this protocol, not the drafting reasoning, so the work is not grading itself.
2. **Claim-by-claim.** The agent breaks the content into individual checkable claims (one fact, number or relationship per line) before checking anything.
3. **Sourced, not recalled.** Each claim is checked against a retrieved source (web search / fetch), not memory alone. Guidelines change; the agent searches for the current version every time.
4. **Default to doubt.** A claim the agent cannot confirm from a source is marked Unverified, never assumed correct.

## Source hierarchy (highest first)

1. Current society guidelines and consensus statements (e.g., ATS, ERS, ESICM, SCCM, ACCP, AABIP, BTS, Surviving Sepsis Campaign)
2. Landmark RCTs and their primary publications (NEJM, JAMA, Lancet, AJRCCM, Intensive Care Med, Chest, Crit Care Med)
3. Systematic reviews / meta-analyses (e.g., Cochrane)
4. Authoritative references: standard textbooks, FDA labeling / DailyMed for drugs, manufacturer manuals for ventilator modes
5. Review articles and educational sites: supporting only, never the sole source for a high-risk claim

Retracted papers, preprints, forums, and uncited web pages do not count as verification.

## High-risk claim types (always need a primary source)

- Drug names, doses, routes, intervals, weight-based calculations, renal/hepatic adjustments
- Ventilator settings and targets, and the formulas behind them (e.g., predicted body weight, compliance, driving pressure, oxygenation indices)
- Numeric thresholds that trigger an action (e.g., when to prone, escalate, extubate, transfuse)
- Bronchial / segmental anatomy: nomenclature system used, segment numbering, left–right differences, common variants, image orientation
- Trial results: name, year, population, primary outcome, effect direction
- Contraindications and safety warnings

## Output: the claims ledger

The agent returns a table for every review:

| # | Claim (as written) | Verdict | Severity | Source (title + link) | Correction / note |
|---|---|---|---|---|---|

**Verdicts:** Verified · Partially correct · Incorrect · Unverified · Outdated (superseded guideline) · Contested (credible sources disagree; present both)

**Severity:**
- **Critical:** could lead to patient harm if a learner acted on it (wrong dose, wrong threshold, wrong side/segment). Blocks publishing.
- **Major:** factually wrong or outdated but not directly dangerous. Fix before publishing.
- **Minor:** imprecise wording, missing nuance, citation formatting.

Then a short summary: counts by verdict, every Critical/Major item listed first, and the exact corrected wording proposed.

## After the review

1. Apply all Critical and Major corrections; re-run the agent on changed claims only.
2. Contested items are shown to learners as contested, with both positions and their sources, not silently resolved.
3. Every clinical screen/module in the app carries a "Sources" list and a "Last reviewed" date.
4. Kevon gives final sign-off. The agent's review supports, and never replaces, physician review.
5. Re-review existing modules when a major guideline in their area is updated, and at least yearly.

## Additional reviewer roles

Added 2026-12-14. The fact-check agent stays mandatory for clinical content. These five roles run only when their trigger applies. Each is a fresh agent that did not build the work, reports findings without editing the app, and uses the Critical / Major / Minor scale above.

| Role | Run when | What it checks | What it returns |
|---|---|---|---|
| **Simulator Tester** | A simulator, model, case goal or layout changes | Every case at normal and extreme settings: impossible physiology, goals that cannot be met or are met without the right action, script errors, phone-width layout | Settings used, expected vs actual result, steps to reproduce |
| **Image Reviewer** | Any anatomy, ultrasound, waveform or diagram changes | Rendered images, first without labels or the intended diagnosis: what it sees, then whether that matches the intended finding, orientation and markers | What was seen vs what was intended, for each image |
| **Guideline Watcher** | Monthly, and before any module is re-reviewed | Every source cited in the app: superseded, updated or retracted | Old source, new source, screens affected, what changes |
| **Teaching Reviewer** | Questions, cases or feedback change | One best answer, plausible distractors, no cues from answer position or length, feedback that explains each wrong choice, fellow-level difficulty | Question, problem, proposed rewrite |
| **Simulated Fellow** | A new module or case is finished | Works through it as a first-year fellow without seeing the answers: confusing steps, missing background, answers that can be guessed | Where it got stuck or guessed, and why |

**Order:** Simulator Tester and Image Reviewer, then Teaching Reviewer and Simulated Fellow, then the fact-check agent last, so it reviews the final wording. Any clinical wording changed after the fact-check is checked again.

**Limits:** the Image Reviewer and Simulated Fellow are AI reviewers. They do not replace review by an echocardiographer, bronchoscopist or real fellow, and Kevon's final sign-off still applies.

## Standing caveats for the agent

- Say when a source is behind a paywall and only the abstract was read.
- Say when practice varies by institution rather than calling one approach wrong.
- Never invent a citation, DOI, page number or trial name. If it can't be found, say so.
