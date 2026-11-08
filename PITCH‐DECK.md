# Pitch Deck — UnspokenSmiles VR Training

> This page reproduces the finished 11-page pitch deck in Markdown, faithfully. The PDF itself is attached: **[pitch-deck.pdf](pitch-deck.pdf)** (11 pages, Letter, dark teal + warm amber). Built for the NemulAI × Hack District "Zero to Demo" hackathon, **Impact track**.

---

**NEMULAI × HACK DISTRICT · ZERO TO DEMO · IMPACT TRACK**

# UnspokenSmiles VR Training

A VR training environment that teaches dental assisting, hygiene and school screening before a learner ever touches a patient.

- **Live demo:** https://agifuturefoundation.github.io/UnspokenSmiled-VR/
- **Repository:** https://github.com/AGIFutureFoundation/UnspokenSmiled-VR
- **Built by:** Mike Rice, AGI Future Foundation

**3D clinic · Screening · Simulation Studio · Learning Library**

**Prototype framing — please read this first.** This is a hackathon prototype built for demonstration. It is a demo only, not the official product of AGI Future Foundation or Unspoken Smiles, and it is not endorsed by or affiliated with those programs beyond this prototype offer. Nothing in this deck is a licensure, certification, or clinical-training claim. Simulation is not certification, and VR practice does not count as clinical hours.

For judges and reviewers: every factual figure in this deck is labelled with its source. Where sources conflict, the conflict is flagged in Sources and Honesty Notes rather than smoothed over.

---

## The problem

### Oral disease is widespread — and hands-on training is the bottleneck

Learners cannot practise chairside skills, sterilisation, and school screening safely on real patients on day one. Clinics and schools need a place to rehearse first.

| Figure | Source |
|---|---|
| **3.58 billion** people affected by oral disease — nearly half the world's population | As stated on the Unspoken Smiles homepage |
| **About 20%** of children have at least one decayed tooth | CDC figure, as cited on the Zero Cavity page |

### The training gap for Fellows

Unspoken Smiles Fellows work in Costa Rica and across the Americas, supporting prevention and school-based screening. The gap is not motivation — it is access to repeatable, supervised practice before a Fellow is in a school or clinic:

- No safe way to repeat a screening sequence, a sterilisation chain, or an instrument transfer until it is consistent.
- Limited chair time and supervision mean early mistakes happen with real patients, real instruments, and real time pressure.
- Tools, methods, and vocabulary differ by site, so new team members start from uneven baselines.
- Coaches need a way to see what a learner did, in what order, and where comfort or sequence broke down — not just whether they finished.

**What this prototype tests:** can a browser-based VR environment give Fellows that rehearsal space — structured sessions, immediate feedback, and a coach-readable record — before any clinical setting?

---

## The solution — product tour (1 of 3)

### Start in the clinic, then run a full screening session

**3D dental clinic.** The training opens in a navigable 3D dental clinic — chair, light, tray, and stations laid out as a working operatory. Learners orient in the magic-window view on desktop and mobile today. A headset check is built in (see Stack Overview): it reports WebXR support honestly and starts no session.

**Prevention and School Screening — 9-step session.** The core chairside session walks a learner through a complete prevention and school screening sequence in order. A live checklist highlights the current step throughout, a short theory card precedes each step, and the sequence itself is the lesson: out-of-order actions in a graded run are recorded as sequence faults with a stated consequence.

**Guided sequence.** Nine steps, one clear goal per step, with prompts that arrive as calm banners — for example suction and gauge checks — never as jump-scares.

**Patient comfort meter.** Force, angle, and anaesthesia state drive a visible comfort meter. Push too hard, work at the wrong angle, or skip an anaesthesia confirmation and comfort drops; Coach Mira pauses the run and the step is redone.

**Simulation Studio.** Built on the Cognition.X flow model: a short brief, then **5 decisions scored 2 / 1 / 0**, then a debrief. Difficulty adapts — succeed easily and the next block adds a complication; struggle and the coach drops back or offers a hint. A flow readout after each run says whether the learner was in the flow band, found it too easy, or found it too hard, and what to practise next. Transfer to a real setting is never marked done inside the simulation.

---

## The solution — product tour (2 of 3)

### Teeth, calculus, and equipment — learned by doing

**Teeth and Calculus Lab.** Three modes — **Study, Quiz, and Clean** — across the full dentition: **32 permanent teeth plus 20 primary teeth**, charted in FDI notation. Clean mode is tip-recognition only: the learner chooses the correct instrument tip for the tooth and surface. Grip, stroke, feel, and haptic precision are explicitly not taught. **Four calculus instruments:** micro sickle, mesial curette, distal curette, and buccal-lingual curette.

**Equipment Lab.** **12 tools** to identify, hold, transfer, and care for correctly. **8-stage sterilisation chain** run in order. In a graded run, a contamination event restarts the load — the chain teaches why order matters, not just what the order is. **Tray challenge:** set the tray correctly for the procedure ahead.

**Why two labs?** The Teeth Lab builds recognition — which tooth, which surface, which tip. The Equipment Lab builds process — which tool, which stage, which order. Assisting and hygiene need both.

---

## The solution — product tour (3 of 3)

### Practice first, then graded — with a library behind it

**Practice Mode (sandbox).** All steps open, hints on, nothing scored. Labelled in the app as practice — not a credential. Learners explore freely before any assessment.

**Graded runs.** Step order is the score. Sequence faults carry stated consequences; three faults end the run. A pressure dial defaults to Low, where missed calls cost nothing.

**Randomised fictional cases.** Six clearly fictional teaching cases with different FDI teeth, given findings, and consent and anaesthesia states. One no-consent case changes the correct first step to stopping. Findings are given — learners never examine and diagnose.

**Badges stay private.** A graded finish can earn a session badge shown only on the page, for learner and coach. Never public, never a completion record.

**Learning Library / Fellows' Resource Hub.** **Tools Encyclopedia — 14 entries:** what each tool is, what it is for, how to hold and transfer it, and care and sterilisation. **Four-handed dentistry:** clock-face zones (operator 7–12, transfer 4–7, assistant 2–4, static 12–2), an 8-question single-handed transfer drill, grasp cards, and motion economy — grounded in dentalcare.com CE course CE643. **Assistant and Hygiene learning paths** mapped to DANB and California RDA requirements (see Licensure Bridge). Infection-control chain, radiography (ALARA, simulated only), sealants and fluoride, FDI charting, the Zero Cavity screen–educate–refer workflow, glossary (18 terms), and printable checklists. Plus a **37-station catalogue and in-app wiki** tying every station to its cited sources.

---

## Video walkthrough

### The 120-second walkthrough — storyboard

This is the timed storyboard for the video to be recorded with CleanShot X. **No recorded video is claimed in this deck.** A separate narrated voiceover track (about 2 minutes) exists for laying under that recording: [voiceover-120s.mp3](voiceover-120s.mp3).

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

---

## Stack overview

### Built on immersive-web patterns, honest about what runs today

| Layer | What it is and what it does here |
|---|---|
| Meta Immersive Web SDK patterns (IWSDK 1.0) | Architecture patterns for grab, locomotion, and spatial UI, with a dual-runtime approach, over vendored Three.js. The patterns structure the scene and interactions. |
| Three.js (vendored) | The 3D engine for the clinic, labs, and stations. Vendored so the demo runs self-contained from GitHub Pages with no build step. |
| Magic-window view (today) | Desktop and mobile browser view. This is how the training actually runs now. |
| Check headset (not Enter VR) | The button only reports whether the browser and device support an immersive-vr WebXR session. It starts no session and `requestSession` is never called. A real WebXR session is Phase 4 work, not yet built, and no Quest hardware test has happened. |
| IWER emulator | Desktop WebXR emulator used for testing headset-facing behaviour without hardware claims. |
| Cognition.X model | Simulation Studio flow: brief, decisions, debrief, adaptive difficulty, flow readout. Transfer is never marked done; simulation is not certification. |
| SmartCiti.X patterns | Skill-graph and sequencer patterns adapted for block-based progression — one doable skill plus one transfer check per block. |
| Firecrawl | Research tooling used to gather and verify source material for the library and wiki. |
| Lovable | Companion route for related web surfaces. |
| CleanShot X | Planned capture tool for the 120-second walkthrough video. |

**Honesty note on VR:** judges on a Quest will see an honest capability check, not a promise the code does not keep. That wording was a deliberate fix made before submission — see [Lessons Learned](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/wiki/LESSONS%E2%80%90LEARNED).

---

## Reference

### Equipment to spec — and the licensure bridge

**Equipment to spec (verified ranges only):**

| Item | Spec used in the app | Note |
|---|---|---|
| Dental chair travel | 430–720 mm | Range as modelled |
| Operating light | 8,000–30,000 lux | Range as modelled |
| Class B autoclave | 132–134 °C | Sterilisation stage |
| Ultrasonic cleaner | 35–48 kHz | Cleaning stage |
| Ultrasonic scaler | 28 kHz | Hygiene tools |
| X-ray unit | 60–70 kV | Simulated only — no real exposure |
| Lab bench | TBD | Dimensions not verified — not invented |

**Licensure bridge — what real credentials require:**

- **DANB Certified Dental Assistant (CDA):** $450 exam fee, 195 minutes, 245 questions (RHS, ICE, and GC components).
- **California Registered Dental Assistant (RDA):** 800 hours — 275 didactic + 260 lab/preclinical + 265 extramural clinical.
- **Infection control guidance:** CDC MMWR 2003;52(RR17), Guidelines for Infection Control in Dental Health-Care Settings.
- **Costa Rica:** no verified standalone licence is presented in the app; the path is framed as ULACIT supervision and academic credit.

**The line that never moves:** VR practice is not clinical hours. Simulation is not certification. This prototype makes no licensure claims and issues no credentials.

---

## Roadmap and ask

### Roadmap Phases 0–6 — and a careful pilot offer

| Phase | Focus |
|---|---|
| Phase 0 | Prototype: browser clinic, screening session, labs, and wiki — this hackathon build. |
| Phase 1 | Expert review and correction: practising DA / RDH review of sequences, specs, and language. |
| Phase 2 | Learning Library depth: full Fellows paths, printable packs, Spanish narration parity. |
| Phase 3 | Small pilot cohort with a coach dashboard and structured feedback. |
| Phase 4 | Real WebXR session: implement, then test on Quest hardware before any claim is made. |
| Phase 5 | Localisation and site adaptation for Costa Rica and Americas cohorts. |
| Phase 6 | Scale only on pilot evidence: more stations, more cases, partner sites under written agreement. |

**Pilot offer / ask:**

- A practising dental assistant or hygienist review of the clinical sequences and specs.
- ULACIT faculty review, if they choose — an invitation, not an assumed partnership.
- A small pilot cohort of Fellows, coach-supervised, with feedback loops built in.
- Written agreement before any use of a partner's name, logo, or learners. Nothing is used on goodwill.

---

## Reflection

### What we learned — and what we would do differently

**What we learned today:**

- **Honesty-first engineering pays.** Our own review caught an Enter VR button that overclaimed — it implied a WebXR session the code never started. We fixed it to Check headset before submission rather than let a judge on a Quest discover it.
- **Verify every claim against a primary source before writing it.** Exam fees, hours, temperatures, and frequencies were checked against DANB, the Dental Board of California, CDC, and course sources — and where a spec could not be verified, it stayed TBD.
- **Borrow structure, never assets or tone.** STAI Health and Dentist Simulator 2 taught us structure — practice-first flow, pressure, checklists. Their assets, branding, and in one case scream-driven tone were not borrowed; our comfort meter pauses and redoes instead of frightening.

**What we would do differently to speed things up:**

- **Check the submission form exists first, and contact organisers early.** Hours were lost discovering the form had not been set up. Next time: confirm the form on day one and open the organiser channel immediately.
- **Record the demo video first, not last.** The storyboard and voiceover were ready late; capturing early would have driven the build priorities.
- **Set up connectors before building.** Accounts, emulators, and research tools should be connected and tested before the first line of scene code.
- **Match the push route to the file size.** Small text files go fast via snapshot push; large single-file builds go via upload. Learning that mid-hackathon cost real time.

The full reflection is on the [Lessons Learned](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/wiki/LESSONS%E2%80%90LEARNED) page.

---

## Thank you

### Thank you to the sponsors, judges, and organisers

Thank you to the sponsors — **Red Bull, Lovable, East Bay Family Dentistry, Firecrawl, Algoverse, YRI Fellowship, CleanShot AI, and CodeCrafters** — to the judges for your time and scrutiny, and to **NemulAI × Hack District** for the opportunity to participate in Zero to Demo.

This prototype exists because a hackathon gave a training idea a deadline. Whatever the result, the Fellows' Resource Hub, the honesty fixes, and the lessons above carry forward into the next build.

---

## Sources and honesty notes

- **Oral disease figure:** 3.58 billion / nearly half the world's population — as stated on the Unspoken Smiles homepage.
- **Children's decay figure:** about 20% of children with at least one decayed tooth — CDC figure as cited on the Zero Cavity page.
- **Four-handed dentistry:** dentalcare.com Continuing Education course CE643 (zones, transfers, grasps, motion economy).
- **Credentials:** DANB CDA ($450, 195 minutes, 245 questions); California RDA 800 hours (275 + 260 + 265); CDC MMWR 2003;52(RR17).
- **Conflicts flagged, not resolved:** Unspoken Smiles founding is given as 2014 in some sources and 2011 in others; children served is given as 10,000 in some sources and 9,000+ in others. This deck uses neither figure as a settled fact.
- **Inspiration only, no affiliation:** STAI Health (Helsinki XR Center — gamifying dental calculus cleaning) and Dentist Simulator 2 (Frogz / Meta Quest) were reviewed for structure ideas. No assets, code, branding, or endorsement is claimed from either.
- **Demo and code:** Live demo — https://agifuturefoundation.github.io/UnspokenSmiled-VR/ · Repo — https://github.com/AGIFutureFoundation/UnspokenSmiled-VR

**Final framing:** UnspokenSmiles VR Training is a hackathon prototype and demo only — not an official product, not endorsed or affiliated beyond this prototype offer, and not a credential. Built by Mike Rice, AGI Future Foundation, for the NemulAI × Hack District Zero to Demo hackathon, Impact track.
