# UnspokenSmiles VR Training — Wiki

> **Prototype — please read this first.** This is a hackathon prototype built for demonstration. It is a demo only, not the official product of AGI Future Foundation or Unspoken Smiles, and it is not endorsed by or affiliated with those programs beyond this prototype offer. Nothing here is a licensure, certification, or clinical-training claim. Simulation is not certification, and VR practice does not count as clinical hours.

**Live demo:** https://agifuturefoundation.github.io/UnspokenSmiled-VR/
**Code:** https://github.com/AGIFutureFoundation/UnspokenSmiled-VR
**Built by:** Mike Rice, AGI Future Foundation — for the NemulAI × Hack District "Zero to Demo" hackathon, Impact track.

---

## What this is

**UnspokenSmiles VR Training** is a browser-based VR training environment for the Unspoken Smiles program — a 3D dental clinic where learners practise dental assisting, hygiene, and school screening before ever touching a patient.

The problem it answers: oral disease affects nearly half the world's population (3.58 billion people, as stated on the Unspoken Smiles homepage), and about 20% of children have at least one decayed tooth (a CDC figure, as cited on the Zero Cavity page). Unspoken Smiles Fellows work in Costa Rica and across the Americas, supporting prevention and school-based screening — but there is no safe way to repeat a screening sequence, a sterilisation chain, or an instrument transfer until it is consistent. This prototype tests whether a browser-based VR world can give Fellows that rehearsal space: structured sessions, immediate feedback, and a coach-readable record — before any clinical setting.
## What this is not

| Claim | The truth |
|---|---|
| An official Unspoken Smiles product | No. A prototype offer / demo. No partnership, pilot, or endorsement has been agreed. |
| A way to get licensed | No. Licensure is external only (see [Licensure — the line that never moves](#licensure--the-line-that-never-moves)). |
| A real VR headset session | Not yet. The app runs in a magic-window browser view. The **Check headset** button only reports whether your browser and device support an immersive-vr WebXR session — it starts no session. A real WebXR session is Phase 4 work, not yet built, and no Quest hardware test has happened. |
| A completion record or credential | No. XP, ratings, and badges are play only, shown on the page for learner and coach. Never public, never a completion record. |
| Medical or dental advice | No. General guidance for training. Nothing in the app diagnoses — findings are given; learners never examine and diagnose. |

## Quick start — open it and play

No install. No account. No headset needed.

1. Open the live demo: https://agifuturefoundation.github.io/UnspokenSmiled-VR/
2. It opens on **desktop and mobile** in your browser (the app file is a single ~6.2 MB page, so give it a moment to load on a slow connection).
3. You start in the **3D clinic world**. Walk it with mouse/touch (magic-window view) — no headset, no controllers.
4. Talk to **Coach Mira** to start the quest, or scroll down the page to jump straight into a session, a lab, or the Learning Library.
5. Nothing is saved: progress lives only while the page is open. Close or reload and it resets — that is by design (see [Troubleshooting](TROUBLESHOOTING.md)).

**Check headset:** the button in the app reports whether your browser and device support an immersive-vr WebXR session. It never starts one, and `requestSession` is never called. If it says "unsupported", that is expected on most desktops — the training runs in the browser view either way.

---

## Map of the app

| Section | What it is | Playable? |
|---|---|---|
| 3D clinic world + quest | Navigable clinic, 4 districts, Coach Mira, 5-step quest, 3 collectibles | Yes — explore + quest |
| Prevention & School Screening | The flagship session: 9 steps, lesson → checklist → tasks → visual quiz | **Yes — fully playable end to end** |
| Simulation Studio | Brief + 5 decisions scored 2/1/0 + debrief + portable run record | Yes |
| Teeth & Calculus Lab | Study / Quiz / Clean across 32 permanent + 20 primary teeth | Yes |
| Equipment Lab | 12 tools, 8-stage sterilisation chain, tray challenge | Yes |
| Practice Mode vs graded runs | Sandbox first, then graded runs where step order is the score | Yes |
| Learning Library / Fellows' Resource Hub | Tools Encyclopedia, methods, learning paths, glossary, printable checklists | Yes — read + drills |
| Flow State layer | Block-based progression, adaptive difficulty, Flow Meter, flow readout | Yes — runs through everything |
| Catalogue + in-app wiki | 37 stations, 6 games, 16 eggs, with cited sources | Browsable catalogue |

---

## Walkthrough

### 1. The 3D clinic world and the quest

![Clinic overview — illustration, not a screenshot](assets/clinic-overview.webp)
*Illustration of the clinic world. All images in this wiki are labelled illustrations — they show what a space teaches, not a screenshot of the build.*

The training opens in a navigable 3D dental clinic: chair, light, tray, and stations laid out as a working operatory, in four districts. Coach Mira, the guide NPC, waits by the door.

**The quest — 5 steps:**

1. Talk to Coach Mira
2. Collect 3 checkpoints — **Fluoride Spark, Sealant Relic, Chart Data**
3. Visit the Sterilization district
4. Talk to Coach Mira again
5. Report back — file the visit log

The quest is the orientation: it walks you through the clinic once, so every later session starts from a place you have already visited. The world also carries **12 equipment hotspots** you can tap in 3D (or open from buttons): the delivery unit, HVE/saliva ejector, cuspidor, stools, chart monitor, tray instruments, wall X-ray arm and lead apron, ultrasonic scaler, and the sterilisation bench. Each hotspot gives the spec range, the learner's job, a safety line, and how the interaction works.

### 2. Prevention & School Screening — the flagship session (9 steps)

![Screening session — illustration, not a screenshot](assets/screening-session.webp)
*Illustration of a school screening station: privacy screens, kit case, oversized brush model.*

This is the one session that is fully playable end to end. It follows the Zero Cavity workflow — **screen → educate → refer** — with no treatment in the field. A live checklist highlights the current step throughout, and a short theory card precedes each step. The sequence itself is the lesson: in a graded run, out-of-order actions are recorded as sequence faults with a stated consequence.

| Step | What happens | What it teaches |
|---|---|---|
| 1. Arrive & set up the hall | Set up the screening hall: privacy screens, kit case, stations | Field setup before any child is seen |
| 2. Check the chart & consent | Check the consent list against the class list | Consent check before anyone is seen — in that order |
| 3. Welcome the class | Greet the class and set expectations | Communication and comfort, first |
| 4. The brushing demo | Demonstrate brushing on the big tooth model | Teaching a skill, not just telling it |
| 5. The fluoride talk | Explain fluoride in plain language | Prevention education |
| 6. The screening example | Walk through a screening on the model | What a screening looks like, step by step |
| 7. Snacks sorting game | Sort snacks by what they do to teeth | Prevention teaching that children remember |
| 8. Chart & log the morning | Chart what was seen and log the morning | Records: chart it, or it did not happen |
| 9. Visual quiz & debrief | Visual quiz, then a debrief of the run | Check understanding, then reflect |

**Scoring:** each session runs lesson → checklist → tasks (50 points) → visual quiz (100 points), rated Bronze <40% / Silver <70% / Gold <95% / All-Star 95%+. The rating is play only — never a credential or completion record.

### 3. Simulation Studio

Built on the Cognition.X Simulation Studio model: a short brief, then **5 decisions scored 2 / 1 / 0**, then a debrief — with a portable run record you can copy.

**The run: "School Screening Morning"** — five decisions:

1. **The consent list** — a child has no signed form. The correct first step is to stop: seat the child with the brushing demo group and start with the consented children.
2. **The tray** — the tray is laid wrong. Re-lay it in working order before the session starts.
3. **The unknown instrument** — you do not recognise a tool. Say so, and let the clinician point: *"I don't recognise that one — show me?"*
4. **The dark spot** — you see a dark spot on a tooth. Record what you see and flag it — the clinician decides what it is. Learners never diagnose.
5. **The pouch** — a sterilised pouch looks compromised. Quarantine it, log it, reprocess a fresh set, and tell the coach the session starts with a substitute exercise.

At higher difficulties, **complications** arrive mid-run (never first, never last): the referral pad runs out, or a child is anxious. The anxious-child complication is the comfort lesson in miniature: pause the line, drop to her level, explain on the big tooth first, agree a stop signal — and if she still says no, she joins the demo unscreened and it is noted, kindly.

Every run carries **"Simulation ≠ certification"** and `transfer.done_here: false` — transfer to a real setting is never marked done inside the simulation. After each run you get a **flow readout**: in band, too easy, or too hard — plus what to practise next and a recommended next difficulty.

**The patient comfort meter:** force, angle, and anaesthesia state drive a visible comfort meter. Push too hard, work at the wrong angle, or skip an anaesthesia confirmation and comfort drops; Coach Mira pauses the run and the step is redone. Calm banners, never jump-scares — the pressure dial defaults to **Low**, where missed calls cost nothing.

### 4. Teeth & Calculus Lab

![Teeth & Calculus Lab — illustration, not a screenshot](assets/teeth-calculus-lab.webp)
*Illustration of a dental arch model with numbered teeth, gold calculus patches, and the four calculus instruments.*

Adapted from the Helsinki XR Center's STAI Health project (credited as design inspiration only — ideas, no assets, models, or branding copied). Three modes across the full dentition — **32 permanent teeth plus 20 primary teeth**, charted in FDI notation, with US Universal numbers shown alongside:

- **Study** — see FDI numbers, tooth types, surfaces, and instrument usage areas all at once, with toggleable layers. Tap any tooth for its detail.
- **Quiz** — a 60-second timed tooth-naming quiz.
- **Clean** — Coach Mira picks a tooth and a calculus surface; you pick the correct instrument first, then clean by remote control. **Four calculus instruments:** micro sickle, mesial curette, distal curette, buccal-lingual curette.

Clean mode is **tip recognition only**: choosing the right instrument tip for the tooth and surface. Grip, stroke, feel, and haptic precision are explicitly not taught. The lab runs in English and Spanish.

### 5. Equipment Lab

![Equipment Lab — illustration, not a screenshot](assets/equipment-lab.webp)
*Illustration of a sterilisation bench: autoclave, ultrasonic cleaner, trays, pouches, one-way flow arrows.*

Twelve tools to identify, hold, transfer, and care for correctly — each with what it is, what it is for, how to hold and transfer it, and care/sterilisation. Specs are shown only where verified; the lab bench is marked TBD rather than invented.

**The 8-stage one-way sterilisation chain:** pre-treat → transport → ultrasonic clean → rinse → inspect → package → autoclave → store. In a graded run, a contamination event restarts the load — the chain teaches *why* order matters, not just what the order is. The **tray challenge** asks you to set the tray correctly for the procedure ahead (mirror → explorer → periodontal probe → cotton pliers → HVE tip → gauze, in working order).

**Why two labs?** The Teeth Lab builds recognition — which tooth, which surface, which tip. The Equipment Lab builds process — which tool, which stage, which order. Assisting and hygiene need both.

### 6. Practice Mode vs graded runs

**Practice Mode is the sandbox:** all steps open, hints on, nothing scored. Labelled in the app as *practice — not a credential*. Explore freely before any assessment.

**Graded runs** are where step order is the score — for Chairside Assisting (9 steps) and Sterilisation (8 steps). Sequence faults carry stated consequences; a contamination event restarts the load; three faults end the run. A theory card comes before each step, linked to cited CDC/DANB sources.

**Six randomised, clearly fictional teaching cases** drive the graded runs, each with given findings and consent/anaesthesia states. One no-consent case changes the correct first step to stopping — and the case is flagged to the clinician while no procedure steps start. Findings are always given; learners never examine and diagnose.

**Badges stay private:** a graded finish can earn a session badge shown only on the page, for learner and coach. Never public, never a completion record. Graded results feed an Instructor Review panel.

### 7. Flow State layer

![Flow Meter — illustration, not a screenshot](assets/flow-meter.webp)
*Illustration of the Flow Meter: Too easy / Flow band / Too hard, with recent accuracy and pace.*

Grounded in the Cognition.X flow model (docs/SIMULATION.md and docs/XR_REVIEW.md, read at build time — inspiration only, no affiliation claimed). Three ideas, applied everywhere:

- **Clear goals up front.** The four Flow Zone tracks state a goal first, then break into numbered **blocks** — each one doable skill plus its own transfer check — and end in a practice milestone labelled never-a-credential.
- **Immediate feedback.** Correct / partly / not-that-one, with the consequence, at once — in sims, in the playable session, in the transfer drill and sequence challenges.
- **Challenge–skill balance.** A shared flow engine adapts difficulty using Cognition.X's own rule: **85%+ moves up, under 50% moves down, otherwise stay** — advice, never a gate. Succeed easily and the next block adds a complication; struggle and the coach offers a hint or a one-tap drop-back to the sandbox for that step.

The **Flow Meter** sits in the Practice/Graded sessions, the playable session, and the Simulation Studio: a Too easy / Flow band / Too hard track with a marker, recent accuracy, pace, current challenge, and Coach Mira narrating. After every run, a flow readout says whether you were in band, too easy, or too hard — and what to practise next. The Learning Library has a Flow State section explaining the model in plain language, attributed to Csikszentmihalyi, with a feature-by-feature mapping and verbatim links to the Cognition.X docs.

### 8. Learning Library / Fellows' Resource Hub

![Learning Library — illustration, not a screenshot](assets/learning-library.webp)
*Illustration of the resource hub: encyclopedia, tool cards, the four-handed dentistry clock diagram, checklists.*

- **Tools Encyclopedia — 14 entries:** mirror, explorer, periodontal probe, scalers/curettes, high- and slow-speed handpieces, ultrasonic scaler, ultrasonic cleaner, HVE, saliva ejector, 3-way syringe, simulated-only X-ray, Class B autoclave, packaging and spore-test kit. What each tool is, what it is for, how to hold and transfer it, care and sterilisation. Specs only where verified.
- **Methods:** four-handed dentistry per dentalcare.com CE course CE643 — clock-face zones (operator 7–12, transfer 4–7 below the chin, assistant 2–4, static 12–2), an 8-question single-handed transfer drill, grasp cards (pen, palm, palm-thumb), motion economy, infection-control chain, radiography (ALARA, simulated only), sealants and fluoride, FDI charting, the Zero Cavity screen→educate→refer workflow, communication and comfort, ergonomics.
- **Assistant and Hygiene learning paths** mapped to DANB CDA and California RDA requirements (see [Licensure](#licensure--the-line-that-never-moves)).
- **Resource shelf:** external links only (DANB, CODA, CDC, ADA, Dental Board of California, CCDCR, ULACIT — see [Help](HELP.md)).
- **Glossary** (18 terms) and **3 printable checklists** with copy-to-print.

### 9. Catalogue and in-app wiki

A searchable catalogue of **37 stations, 6 games, and 16 eggs**, carried over from the SmartCiti.X smiles registry — with the honest label that only Prevention & School Screening is playable in this app; the rest is a browsable catalogue. The in-app wiki documents every station with its cited sources, the dental skill registry, the LearnerProgressEvent contract (a local draft proposal, not shipped code), the IWSDK stack and IWER/Quest plan, and a review of vr-safety-training. One flagged discrepancy is kept visible in the wiki: the build docstring says 8 eggs, the registry counts 16 — the wiki uses 16 and notes the mismatch.

---

## The 120-second video walkthrough

There is **no recorded video yet**. What exists is a timed storyboard, a narrated voiceover track, and an in-browser walkthrough player in the pitch deck. The video is a CleanShot X recording task, still to be done.

**Storyboard — 12 beats × 10 seconds** (condensed lines from the pitch deck; the full narration script is in the voiceover track):

| Time | Beat | Narration line |
|---|---|---|
| 0:00 | Intro | Before a Fellow ever touches a patient, they can learn the clinic here. |
| 0:10 | Clinic tour | This is the 3D dental clinic — chair, light, tray, and stations, in the browser. |
| 0:20 | Screening session | The 9-step prevention and school screening session, with a live checklist beside every run. |
| 0:30 | Study | Study mode: 32 permanent and 20 primary teeth, charted in FDI notation. |
| 0:40 | Quiz / Clean | Quiz and Clean: choose the right tip for the tooth and surface — recognition, not haptics. |
| 0:50 | Equipment Lab | The Equipment Lab: 12 tools, learned by identifying, holding, and transferring. |
| 1:00 | Sterilisation chain | The 8-stage sterilisation chain, in order — break the order and the load restarts. |
| 1:10 | Simulation Studio + comfort | Simulation Studio decisions, scored and debriefed, with the patient comfort meter watching force and angle. |
| 1:20 | Practice Mode | Practice first, then graded — sandbox to explore, graded runs where sequence is the score. |
| 1:30 | Licensure bridge | Paths mapped to DANB and California RDA — and VR practice is not clinical hours. |
| 1:40 | Pilot offer | The ask: expert review, a small pilot cohort, and a written agreement before any use. |
| 1:50 | Call to action | Try the live demo, read the code, and help us train the next Fellows safely. |

**Narration track:** [voiceover-120s.mp3](voiceover-120s.mp3) — the full 12-beat script narrated (about 2 minutes). It is the audio track for the CleanShot X recording, not a video itself. The pitch deck page also has a voice player that speaks each beat (browser speech synthesis, EN/ES, with a mute toggle).

---

## Licensure — the line that never moves

**VR practice ≠ clinical hours. Simulation ≠ certification.** This prototype makes no licensure claims and issues no credentials.

The app maps skills to the real external pathways so learners know what a credential actually requires:

- **DANB Certified Dental Assistant (CDA):** $450 exam fee, 195 minutes, 245 questions (RHS + ICE + GC taken together). Pathways: CODA-accredited program graduate, or high-school diploma + ≥3,500 hours approved work experience, or former CDA / dental degree routes — plus current hands-on CPR/BLS/ACLS. Source: danb.org.
- **California Registered Dental Assistant (RDA):** board-approved program ≥800 hours = 275 didactic + 260 lab/preclinical + 265 extramural clinical; or 15 months + ≥1,280 hours work experience; or current DANB CDA. Exam: RDA Combined Written and Law and Ethics. No reciprocity in California. Source: Dental Board of California.
- **Infection control guidance:** CDC Guidelines for Infection Control in Dental Health-Care Settings — 2003, MMWR 2003;52(RR17) — nine recommendation areas.
- **Costa Rica:** no verified standalone assistant/hygienist licence is presented in the app. The path is framed as ULACIT supervision and academic credit — that is the honest limit of what was verified.

Full links: [Help](HELP.md).

---

## Wiki pages

- **[Help](HELP.md)** — every link: demo, repo, roadmap, research, pitch deck, and the external sources (DANB, CODA, CDC, ADA, Dental Board of CA, CCDCR, ULACIT), plus how to get help.
- **[Troubleshooting](TROUBLESHOOTING.md)** — the self-fixing guide: run the checklist, ask Coach Mira, file a templated issue.
- **[Pitch Deck](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/wiki/PITCH%E2%80%90DECK)** — the full 11-page pitch deck reproduced in Markdown, with the [pitch-deck.pdf](pitch-deck.pdf) attached.
- **[Lessons Learned](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/wiki/LESSONS%E2%80%90LEARNED)** — what we learned building this in a day, and what we would do differently next time.

## Credits — inspiration only, no affiliation

- **Helsinki XR Center, STAI Health** — Teeth & Calculus Lab structure (Study/Quiz/Clean, tip recognition, remote-control cleaning). Ideas only; no assets, models, or branding copied.
- **Dentist Simulator 2 (Code Lab, via Frogz)** — structure ideas: sandbox vs graded, sequence-as-scored-spine, adjustable prompts, comfort meter, randomised fictional cases, live checklist. No assets, branding, or tone borrowed; the scream mechanic was reframed into a calm comfort meter.
- **Cognition.X** — Simulation Studio model and Flow State layer (docs/SIMULATION.md, docs/XR_REVIEW.md).
- **SmartCiti.X** — smiles station registry, skill-graph and sequencer patterns.
- **WorldForge** — world schema patterns.

*All images on this page are labelled illustrations made for this wiki. They are not screenshots of the app and not photographs of people.*
