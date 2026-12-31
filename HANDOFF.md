# ICU Studies: Handoff for Agents

Read this whole file before you change anything. Then follow "How to Make a Change Safely" step by step.

**Owner:** Kevon Hatamian, DO. Critical care attending and fellowship program director. He gives final physician sign-off on all clinical content.
**Last updated:** 2026-12-31 by Claude (Vent Lab physiology updates signed off by Kevon and released to the website)

---

## 1. What This Is

ICU Studies is an interactive teaching website for critical care fellows and residents, modeled on ICU Reasoning Lab. Learners **predict, act, watch and explain** on simulated patients. It is educational simulation with fictional patients, never clinical decision support.

**Goals**
- Teach bedside reasoning in ventilator management, bronchoscopy, airway, echo and shock.
- Every clinical statement must be accurate, sourced and signed off by Kevon (see section 5).
- Work well on a phone and on a projector (Vent Lab Lecture Mode is used for live lectures to residents).
- Stay public with no login, so Kevon can share it with colleagues for feedback.

**Live site:** https://icustudies.com (and www.icustudies.com)

---

## 2. Where Things Live

| Thing | Location | Notes |
|---|---|---|
| The whole app | `public/index.html` in GitHub repo `kevonha/icu-studies` (branch `main`) | One self-contained HTML file (about 660 KB): HTML, CSS and JS inline. No build step. |
| Hosting | Cloudflare Workers static assets, auto-deployed from `main` | `wrangler.jsonc` serves `./public`. A push to `main` goes live in about 1 minute. Files outside `public/` (like this one) are not served. |
| Claude working copy | Claude artifact "ICU Studies", slug `b215ddae-40dc-40b0-8fec-16958103fc6e` | Only Claude sessions in Kevon's account can reach it. It must stay identical to `public/index.html` (section 4). |
| Review logs | Claude Project "ICU App" docs, `claude/Review log - <module>.md` | One log per module. Non-Claude agents: write your log to `reviews/` in this repo instead, and Claude sessions will copy it into the Project. |
| Review protocol | Claude Project doc `claude/Medical Accuracy Review Protocol.md`; copy in this repo: `REVIEW_PROTOCOL.md` | Mandatory for clinical content. |
| This handoff | `HANDOFF.md` in this repo, and the same text in the Claude Project as `claude/HANDOFF - ICU Studies.md` | Keep both identical. |

---

## 3. The App

Routing is by URL hash. Labs (`const views` in the script):

| Hash | Lab | Contents |
|---|---|---|
| `#home` | Home | Lab cards |
| `#vent` | Vent Lab | Live ventilator simulator (VC, PC, PRVC / APV, PSV) with 9 guided cases: ARDS, Asthma, COPD, DKA, Peak Pressure Alarm, Obesity, Asynchrony, PC vs PRVC, Weaning (PSV). "Cases Start In" choice; **Lecture Mode** (presets, patient builder, live events, split screen, freeze, pen, loops, hide numbers, big text, full screen, **Presenter View**). |
| `#lecture-<preset>` | Vent Lab in Lecture Mode | Presets: normal, ards, asthma, copd, obese, edema, dka, wean |
| `#present-<preset>` | Presenter View audience screen | Bedside view only (monitor, modes, settings, holds, blood gas). Opened by the Presenter View button; the lecturer's window becomes a console and sends changes over `BroadcastChannel('icu-present')` (fallback `localStorage` key `icuPresent.msg`). The audience window runs the simulator. New code uses the `pv` prefix. |
| `#bronch` | Bronch Lab | 3D bronchoscope, segment navigator, EBUS station quiz (TNM 9th edition) |
| `#airway` | Airway Lab | Laryngoscopy, anatomy drill, airway cases (DAS 2025 wording) |
| `#echo` | Echo Lab | Simulated ultrasound from a 3D chest, views, wall motion, shock cases |
| `#hf` | Heart Failure Lab | PV loops, MCS devices, problems and cases |
| `#trials` | Trials | Landmark trials library (about 468 entries) |
| `#progress` | My Progress | Stored in the browser only (`localStorage` key `icuLab.v1`; Vent start mode in `icuLab.startMode`). Keep these keys and ids stable so saved progress still loads. |

**Standing design rules (from Kevon)**
- **Title Case** for headings, labels, buttons, questions and answer choices. The app applies it automatically to case questions.
- Ventilator **settings are green** boxes under "Ventilator Settings"; measured values stay neutral.
- Adaptive pressure mode is named **"PRVC / APV"**. No brand-specific mode variants.
- The simulator follows the **Hamilton rule**: total inspiratory pressure (PEEP + P Insp) stays at least 10 cmH₂O below **Pmax** (high pressure alarm), with steps of at most 2 cmH₂O per breath. Pmax starts at **60** (the simulator maximum) in every case and Lecture Mode patient, at Kevon's request, so lectures can show high pressures; the page states this is a teaching choice.
- Every clinical screen has a **Sources** list and a **"Content last reviewed … physician sign-off …"** line. Keep them current.
- Answer choices are shuffled. The right answer must not be guessable by length or wording.
- **Fix errors you come across** (bugs, guessable answers, broken goals) without asking first. Tell Kevon what you fixed.

---

## 4. How to Make a Change Safely

Several agents may work at the same time. **Never overwrite someone else's newer work.**

### Before you start
1. Read the newest entries in the Change Log (section 7) and any open items (section 8).
2. Get the latest version:
   - Repo: `git fetch origin main`, then `git log --oneline -5 origin/main`. Work from `origin/main`.
   - Claude sessions also: call `get_artifact` for the slug above and note its version. Then check that the artifact and the repo hold the same file: compare `list_files` sha256 with `sha256sum` of `public/index.html` from `origin/main`.
   - **If they differ**, the newer one wins, and you must bring the other in line before editing. Check the Change Log to see which one is newer. Never edit an older copy.
3. Add a line under "In Progress" in section 7 (who, what, start time) and push it, so others know.

### While you work
- Make small, targeted edits to `public/index.html`. Do not rewrite or reformat the file.
- Do not rename functions or top-level variables without searching the whole file: there are many labs in one script, and a duplicate `function` name silently overrides another lab's.
- Test in a real browser (for example Playwright with Chromium): open every lab, check there are no page errors, check no sideways scroll at 390 px width, and play through any case you changed.

### Before you release
1. Run the review process (section 5) for any clinical change.
2. **Re-check for newer work.** Fetch again and compare with the version you started from (repo commit, and the artifact version for Claude). If someone released in the meantime, merge your change onto theirs, then retest. Never push over it.
3. Claude sessions: update the artifact first (`publish_files` with the `base_version` you just checked). A version conflict means someone else saved: re-read and merge.
4. **Website:** push to `main` **only when Kevon asks** ("update the website"). Then wait about 75 s and confirm the change is live on both https://icustudies.com and https://www.icustudies.com (for example, `curl` the page and grep for your new text).

### After you release
1. Write or update the module's review log (section 2).
2. **Update this HANDOFF.md** (section 6) and push it in the same commit as the change, or right after.

---

## 5. Review Rules (Summary)

The full rules are in `REVIEW_PROTOCOL.md`. In short:

- **Any clinical content change** (teaching text, questions, numbers, thresholds, anatomy, algorithms, trial or guideline claims) must be checked by an **independent fact-check agent** before release. That agent did not write the content, checks each claim against a retrieved source (not memory), and defaults to doubt.
- Severity: **Critical** (could harm a patient if acted on; blocks release), **Major** (wrong or outdated; fix before release), **Minor**.
- Extra reviewers, run when triggered, in this order:
  1. **Simulator Tester** (models, cases, layout) and **Image Reviewer** (anatomy, ultrasound, waveforms)
  2. **Teaching Reviewer** and **Simulated Fellow** (questions and cases)
  3. **Fact-check** last
- Re-check any clinical wording changed after the fact-check.
- Contested points are shown to learners as contested, with both sides.
- **Kevon gives final sign-off.** Until he does, the screen's footer says "physician sign-off pending". Once he signs off, update the footer and the log.
- Pure code or UI fixes with no clinical wording skip the fact-check, but still need testing.

---

## 6. Rule: Keep This Handoff Current

**Every update to the app must update this file.** At minimum:
- Add a Change Log entry: date, agent, what changed, artifact version (Claude), commit hash, review result, and sign-off status.
- Move finished work out of "In Progress".
- Update "Open Items" (add what you found, remove what you fixed).
- Update sections 3–5 if a rule, lab, file location or setting changed.
- Change "Last updated" at the top.
- Keep the Claude Project copy (`claude/HANDOFF - ICU Studies.md`) identical. Non-Claude agents who cannot reach it should note "Project copy not updated" in their Change Log entry, and the next Claude session will sync it.

---

## 7. Change Log (newest first)

### In Progress
- (none)

### 2026-12-31: Claude — release (branch `rr-physiology` merged to main)
- Kevon signed off (31 Dec 2026) on all of today's Vent Lab changes listed below down to "high-rate physiology" (high-rate ARDS physiology, Pmax 60, blood gas from delivered breaths, alveolar gas equation, limit box with cues off, effort sliders and ineffective-trigger cue, asthma/COPD expiratory flow, Lecture Mode base settings). Footer updated; released to icustudies.com.

### 2026-12-31: Claude (branch `rr-physiology`)
- Lecture Mode: every patient preset now starts on the same ventilator settings (`LBASE`: VC, VT 450, RR 14, PEEP 5, FiO₂ 40%, flow 60, Ti 1.0, PS 10, Pmax 60), so each presentation shows its own problem (Kevon's request; the DKA preset used to start at RR 28). Per-preset `s` removed from `PRE`. The DKA preset now starts deeply sedated (no patient effort; "Sedation Wears Off" turns it on), as in the guided DKA case: pH about 6.83 at the base settings. Normal Lungs preset tuned to PaCO₂ about 41 at the base settings (VCO₂ 180, dead-space fraction 0.05). Panel note lists the base settings. Scenario values only, no new clinical claims (no fact-check).

### 2026-12-31: Claude (branch `rr-physiology`)
- Asthma and COPD expiratory flow now shows the textbook trapping shape (sharp expiratory peak, slow tail that does not reach zero). Expiratory resistance depends on lung volume: `rExp(c,R,V)` = R × (1 + obs×1.2) / (1 + obs×0.5×(V/500)³); `c.obs` = 1 for the asthma case and Lecture asthma preset, 0.5 for the Lecture COPD preset (COPD case unchanged; it already has airway collapse). The steady-state model solves exhalation numerically (`expEnd`, `expSS`, cached). This is a calibration device: early in exhalation Rexp falls below inspiratory R, which real obstruction does not do; a two-compartment model would be more faithful. Asthma baseline unchanged (total PEEP about 14, plateau 25); getting auto-PEEP ≤ 3 now needs RR about 8–10. Asthma PRVC questions updated (P Insp about 44, peak 49, close to the 45 ceiling at PEEP 5: one bronchospasm event tips it into the pressure-limit state). Step text adds flow-trace teaching and "rate about 10–12 or lower, high inspiratory flow, I:E about 1:4". Fixed a MAP NaN in PSV apnea with these lungs. Fact-check round 5: 0 Critical/Major (NSW ACI crashing asthmatic guide).

### 2026-12-31: Claude (branch `rr-physiology`)
- Lecture Mode: moving the patient rate or effort (Pmus) slider now turns Patient Breathing on. New teaching cue when at least 2 patient efforts in 15 s fail to trigger (not shown in the COPD and asynchrony cases, which ask about this): explains the auto-PEEP threshold load and that Total Rate counts only delivered breaths. Kevon reported the rate not rising with Pmus 15 and patient rate 32 in an asthma patient with R 50: that was real ineffective triggering (about 9–14 cmH₂O of auto-PEEP). Fact-check round 4: 0 Critical/Major, wording fixed (Prinianakis, Intensive Care Med 2003).

### 2026-12-31: Claude (UI fix, branch `rr-physiology`)
- With Teaching Cues off, the PRVC / APV pressure-limit box shows only its one-line headline ("PRVC / APV has hit its pressure limit: delivering X of Y mL"); the bars, explanation and fix buttons return when cues are on. Kevon's request. No clinical wording changed.

### 2026-12-31: Claude (artifact 1798734008-f071; branch `rr-physiology`, released 31 Dec)
- Kevon: the blood gas should follow PRVC's slowly changing VT, and missing VT should cause hypoxemia. The displayed blood gas (and case goals, Presenter View status) now follows the breaths actually delivered in the last 10 s: PaCO₂ → 0.863 × VCO₂ / delivered VA, time constant 20 s, rise ≤ 0.6 mmHg/s, fall ≤ 1 mmHg/s; PaO₂ time constant 10 s. About 10× faster than real life; the caption says so. Code: `vmS()` is the steady-state model, `vm()` overlays `E.gas`; `gasStep()` runs every 0.25 s of engine time; breaths are logged in `E.dh`.
- PaO₂ now scales with the alveolar gas equation (PAO₂ = FiO₂ × 713 − PaCO₂/0.8, relative to PaCO₂ 40), damped when shunt is large (`alvO2()`).
- ARDS oxygenation goal now PaO₂ ≥ 55 (ARDSNet 55–80 or SpO₂ 88–95%).
- Fact-check round 3: 0 Critical; caption and shunt damping fixed. Tests as before (ARDS CO₂ step in PC needs P Insp about 25 with Ti 0.5, RR 28; the auto-player does not raise P Insp, a player limit). Physician sign-off pending.

### 2026-12-31: Claude (artifact 1798732646-bb6a; branch `rr-physiology`, released 31 Dec)
- Kevon reported that raising the rate in ARDS had no cost. ARDS-type lungs now exhale more slowly than they inhale (expiratory time constant x2.5 in the ARDS case and ARDS preset, x2.0 pulmonary edema preset, x1.6 obesity preset; a model assumption standing in for higher expiratory resistance and slow compartments). With trapping, alveolar dead space rises (0.18 x (1 − e^(−autoPEEP/7)) x VT) and P/F falls 1% per cmH₂O (max 10%). At RR 30: auto-PEEP about 2–5, PaCO₂ about 70% of the linear fall; gains flatten or reverse by RR 35–40 (Richard 2002; Vieillard-Baron 2002; de Durante 2002).
- ARDS case: CO₂ step goal now pH ≥ 7.25 (permissive hypercapnia text), PEEP/FiO₂ step pH ≥ 7.20; new hint (shorter Ti, higher flow); new debrief bullet and two sources. PC-only text now says about 530 mL.
- Pmax 60 everywhere; asthma PRVC questions rewritten (now not pressure-limited: P Insp about 40, plateau 28, total PEEP 17, VT 550). PRVC explainer wording updated.
- Fact-check (2 rounds): 0 Critical; Majors fixed. Tests: all cases play through in VC, PC and PRVC (COPD/DKA/async auto-player gaps are old player limits, unchanged), all labs no errors, no sideways scroll at 360/390/820 px. Physician sign-off pending.

### 2026-12-31: Gemini (built) and Claude (reviewed) — artifact 1798723081-2bb0; commit 951c075 on main
- Vent Lab Lecture Mode **Presenter View**: a projector window shows only the bedside view; the lecturer's window holds presets, patient builder, live events and tools, plus an Audience Screen Status card (connection, settings, pressures, blood gas, alarms, applied events), Reopen Audience Screen and End Presenter View. Full Screen button on the audience window.
- Gemini worked from 9434327 on the PC (no GitHub push rights, so it handed over the file through ai-hub). Claude verified the file's SHA-256, read the full diff, and retested in Playwright: two-window sync (slider, event, split screen, loops, mode switch mirrored back, audience reload re-sync, End Presenter View), all labs with no page errors, no sideways scroll at 390 px. No clinical wording changed (status alarms reuse existing app wording), so no fact-check.

### 2026-12-31: Claude (artifact 1798719021-e76f; commit 67815a5)
- Recorded Kevon's physician sign-off (31 Dec 2026) for the PSV mode, the Weaning (PSV) case, Lecture Mode, any-mode cases and the PRVC / APV limit explainer, in the Vent Lab footer and review logs. All labs now carry sign-off.
- Created this handoff and `REVIEW_PROTOCOL.md`.

### 2026-12-31: Claude (commit 5ce0b86, artifact 1798694499-c1c5)
- PRVC / APV switched to the Hamilton rule (Pmax − 10, total pressure; 2 cmH₂O steps); setting renamed "Pmax (High Pressure Alarm)", default 45. Compact limit panel on phones. Fact-check: 0 Critical, 1 Major (fixed).

### 2026-12-31: Claude (commit a67d77b)
- Tidal volume target rounded to 10 mL after mode switches (code fix).

### 2026-12-30: Claude (commit f1e8ff6, artifact 1798692713-35ef)
- Vent Lab: Lecture Mode, "Cases Start In" (VC / PC / PRVC), pressure-mode versions of the ARDS and asthma questions, PRVC pressure-limit explainer, PSV row in Compare Modes, alarm bar above the waveform. Fixed two older steps (COPD counterbalance, flow starvation). Full review: 0 Critical, 0 Major open. Log: "Review log - Vent Lab lecture mode and PRVC".

### 2026-12-30: Claude (commit 54a9406, artifact 1798684745-1267)
- Vent Lab: PSV mode and Weaning (PSV) case; green ventilator settings. Log: "Review log - Vent Lab PSV and weaning".

### Earlier
- See the review logs in the Claude Project for: Bronch Lab anatomy, EBUS, Vent Lab modes and disease sections, case question rewrite, guideline updates (TNM 9, AHA/ACC PE 2026, ASE 2025, ATS 2024), Airway Lab 3D (DAS 2025), Echo Lab, Heart Failure Lab, and Landmark Trials.

---

## 8. Open Items

- **Guideline Watcher** (monthly source check) is defined in the protocol but not scheduled.
- **ESC pulmonary embolism guideline** is due in 2027: re-review the Echo Lab PE case when it is published.
- **Vent Lab:**
  - COPD and Asynchrony patients on PSV mostly fail to trigger (auto-PEEP), with low minute ventilation and no apnea alarm. This is plausible, but no case teaches it.
  - The pen drawing clears when Big Text is toggled.
  - Share links open a preset only; slider changes are not saved in the link.
  - Lecture presets are teaching values, checked for plausibility mostly by reasoning. At the shared base settings: ARDS pH 7.15/PaO₂ 43, asthma pH 7.19 with peak 53, obesity PaO₂ 75, edema PaO₂ 57, DKA pH 6.83.
  - Presenter View: reloading the audience window restores the patient and tools but resets the ventilator mode and knobs to the preset defaults.
  - Oxygenation falls at extreme rates (PRVC, Ti 0.9, RR 35–40) are model behaviour beyond the studied range (Richard 2002 found PaO₂ unchanged at RR 30); do not cite studies for them.
  - Blood-gas kinetics are time-compressed (about 10×); do not teach the rates as real.
  - The PSV physiology is simplified (effort adds to PS; very high PS gives very large breaths).
- **Ideas Kevon has considered:** Android and iOS app versions that update together with the website.
