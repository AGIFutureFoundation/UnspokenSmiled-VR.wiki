# Lessons Learned — what we learned, what we'd do differently

*A first-person reflection from the team that built UnspokenSmiles VR Training in a day — Mike Rice and AGI Future Foundation — for the NemulAI × Hack District "Zero to Demo" hackathon, Impact track. Written the day of the build, from real events in this build. No invented anecdotes.*

---

## What we learned today

### 1. Honesty-first engineering pays — the "Enter VR" fix

Our own review caught an **Enter VR** button that overclaimed. It implied a WebXR session the code never started: the button's handler never called `requestSession`, and no headset session existed anywhere in the build. A judge on a Quest would have pressed it, watched nothing happen, and quite fairly stopped believing everything else on the page.

We fixed it before submission rather than let a judge discover it. The button is now **Check headset**: it only reports whether the browser and device support an immersive-vr WebXR session, and every status message on the page says so — no session is started, training runs in the magic-window view, a real WebXR session is Phase 4 work, not yet built, and no Quest hardware test has happened.

The lesson is not "don't make mistakes". The lesson is that the cheapest time to catch an overclaim is while you still own the page — and that an honest capability check reads as competence, while a broken promise reads as carelessness. Every claim in this project now goes through that same test: does the code actually do what the words say?

### 2. Verify every claim against a primary source before writing it

Exam fees, hours, temperatures, and frequencies were checked against the primary source before they went into the app — DANB's own site for the $450 CDA fee (which corrected a secondary "~$525" figure we had first), the Dental Board of California's RDA application for the 800-hour split (275 didactic + 260 lab/preclinical + 265 extramural clinical), the CDC's MMWR 2003;52(RR17) for infection control, dentalcare.com's CE643 course for four-handed dentistry.

Where a spec could not be verified, it stayed **TBD**. The lab bench has no verified dimensions anywhere we looked, so the app models it generically and marks the spec TBD rather than inventing numbers. That felt slower in the moment. It is the reason nothing in the app has had to be retracted since.

Where sources conflicted, we quoted the conflict instead of resolving it. The Unspoken Smiles Foundation's founding is given as 2014 in most sources and 2011 in one; children served is "over 10,000" on the homepage and "over 9,000+" on the About page. We use neither figure as a settled fact, anywhere — not in the app, not in the deck, not in the submission. A training tool that smooths over its own sources teaches learners to do the same, and in a clinical setting that habit is dangerous.

### 3. Borrow structure, never assets or tone

Two outside projects shaped this build, and both are credited as inspiration only, with no affiliation claimed:

- **Helsinki XR Center's STAI Health** taught us the Teeth & Calculus Lab's structure: Study / Quiz / Clean, tip recognition instead of grip, remote-control cleaning instead of a grab that clips through teeth. We took the structure. We took no models, no assets, no branding.
- **Dentist Simulator 2** taught us structure too: sandbox before graded, sequence as the scored spine, adjustable pressure, a comfort meter, randomised cases, a live checklist. We took the structure and deliberately left the tone behind — its scream-driven pressure-as-entertainment became our comfort meter, which pauses the run and redoes the step instead of frightening the learner.

The line is simple and it held all day: if we did not make it and do not own it, we do not ship it. Structure is learnable; assets are not ours to take.

### 4. Keep filed fact and intended plan visibly apart

This is a standing discipline of ours, and the build tested it all day. Only two entities in our world are verified filed nonprofits — the AGI Future Foundation and the AGI Fellowship — and neither has an IRS 501(c)(3) determination letter on file, so neither is presented as IRS tax-exempt. AGI Corp has an EIN only, no state filing in the uploads. SmartCiti.X, the W3 series, and any for-profit benefit corporation are proposed, not formed, funded, or offered.

The same discipline applies inside this app: the prototype is a *proposal* to the Unspoken Smiles Foundation, not their product. No partnership, pilot, endorsement, or affiliation exists, and the app says so on its cover, in its wiki, and in its pitch deck. A pilot would need practising DA/RDH review, ULACIT faculty review if they choose, a small cohort, and a written agreement before any use of their name, logo, or learners. Until then, it is a demo with a clear ask — and the clarity is the point. A funder, a judge, or a partner should never have to guess which parts are real and which are planned.

### 5. Licensure is external only — and the app must say so on every page

The app cannot licence anyone, and it never pretends to. Licensure lives outside it: a CODA-accredited program, a state board, DANB's CDA, the NBDHE, a state X-ray certification. What the app does is map skills to those real pathways — DANB CDA $450 / 195 minutes / 245 questions, California RDA 800 hours — so a learner knows what a credential actually requires.

"VR practice ≠ clinical hours" and "Simulation ≠ certification" appear on every relevant page, and badges stay local and private, never a completion record. That is not boilerplate. It is the difference between a training tool and a credential mill, and a learner who confuses the two is a learner we have failed.

---

## What we would do differently to speed things up

### 1. Check the submission form exists — and contact the organisers — on day one

Hours were lost discovering the hackathon's submission form had not been set up yet. The project was ready to submit; the place to submit it did not exist. We filed a help-desk request, kept building, and checked back — the form appeared without the request ever being answered.

Next time: confirm the form on day one, open the organiser channel immediately, and treat "the form exists" as a day-one checklist item, not a deadline-day discovery. The fastest build in the world is worthless if there is nowhere to hand it in.

### 2. Record the demo video first, not last

The 120-second walkthrough storyboard and the narrated voiceover track were ready late. Capturing the video early would have driven the build priorities — the camera would have shown us which screens were worth polishing and which were not, and the narration would have forced the pitch into one clear story before the code locked it in. Next time, the video is the first artefact, not the last.

### 3. Set up connectors before building

Accounts, emulators, and research tools should be connected and tested before the first line of scene code. We connected Firecrawl mid-build and it worked; SerpAPI returned HTTP 401 in this chat while working in others, and Lovable was never connected here at all. Each of those cost a context switch in the middle of building. Next time, the first hour is connections and a smoke test of every one of them — before any building starts.

### 4. Match the push route to the file size, from the start

Small text files go fast via snapshot push; large single-file builds go via upload. We learned that mid-hackathon: a three-file snapshot failed with HTTP 413 on a 6.2 MB build, a rename of a 6 MB file failed three times in the web editor, and the upload flow that eventually worked was the one we should have used from the start. The rule is now written down: text by snapshot push, big builds by browser upload, verify the commit SHA and size every time. Learning it cost real time; having it written down costs nothing next time.

### 5. Build the honesty check into every step instead of at the end

The "Enter VR" fix happened because a review caught it hours before the deadline. It should have been caught the hour the button was written. Next time, the honesty check is part of each step, not a final pass: every button label is checked against what its handler actually does, every number against its primary source, every claim against what the code can prove — at the moment it is written, while the fix is still a one-line change.

---

## Thank you

Thank you to the sponsors — **Red Bull, Lovable, East Bay Family Dentistry, Firecrawl, Algoverse, YRI Fellowship, CleanShot AI, and CodeCrafters** — to the judges for their time and scrutiny, and to **NemulAI × Hack District** for the opportunity to participate in Zero to Demo.

This prototype exists because a hackathon gave a training idea a deadline. Whatever the result, the Fellows' Resource Hub, the honesty fixes, and the lessons above carry forward into the next build.

---

*Related: the shorter version of this reflection is in the [Pitch Deck](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/wiki/PITCH%E2%80%90DECK) (Reflection section) and in the hackathon submission itself. The full build history — every commit, every fix, every source — is in the [repository](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR) and the [roadmap](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/blob/main/docs/unspokensmiles-vr-roadmap.pdf).*
