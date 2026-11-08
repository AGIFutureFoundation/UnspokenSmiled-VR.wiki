# Troubleshooting — the self-fixing guide

Most problems with this demo have a fix you can run yourself in under a minute. Work down the checklist for your symptom. If nothing here fixes it, the last section tells you how to get a human — and what to include so the fix is fast.

> **What "self-fixing" means here.** There is no autonomous repair bot watching this app. The self-fixing path is: (1) run the checklist below, (2) ask Coach Mira in the app, (3) file a templated issue. That path is the "self-fixing agent" for this prototype — guided self-service plus a human maintainer, not a program that edits the app on its own.

## Quick diagnostic — run this first, whatever the symptom

1. **Reload the page.** A hard refresh clears a stale cached copy: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac).
2. **Check the address.** The demo lives at https://agifuturefoundation.github.io/UnspokenSmiled-VR/ — the app file is `unspokensmiles-vr-training.html`; the home page redirects to it. If you are on any other address, you are not on the demo.
3. **Try another browser.** Chrome and Edge are the best-tested; Firefox and Safari should work for the magic-window view. If it works in one browser and not another, the problem is the browser, not the demo.
4. **Try a private/incognito window.** This rules out extensions and ad-blockers, the most common cause of a broken page.
5. **Check your connection.** The app is a single ~6.2 MB page. On a slow connection it can take a while to load — wait for it before deciding it is broken.

## Symptom by symptom

### The page won't load at all / stays blank

- **Check the address** (step 2 above) — a typo lands you nowhere.
- **Wait.** A ~6.2 MB single-file page on a slow connection looks blank while it loads. Give it 30 seconds.
- **Hard refresh** (`Ctrl+Shift+R` / `Cmd+Shift+R`) — you may be looking at a half-cached copy from an earlier visit.
- **Disable extensions / try private mode.** Ad-blockers and privacy extensions sometimes block the page's scripts.
- **Try another device or network** (phone on mobile data, for example) to tell a device problem from a network problem.
- **Check GitHub Pages status.** The demo is hosted on GitHub Pages. If github.com itself is down or slow, the demo is down with it — wait and retry.

### The 3D clinic scene is blank, frozen, or black

- **Your browser needs WebGL.** The clinic is Three.js/WebGL. If WebGL is disabled or blocked (some managed school or work computers disable it), the 3D scene cannot render — the rest of the page (sessions, labs, library) still works, because it is ordinary page content around the 3D view.
- **Update the browser.** Very old browsers lack the WebGL features the scene uses.
- **Close other heavy tabs.** The 3D scene shares your device's graphics memory; a dozen video tabs open at once can starve it.
- **On a phone:** rotate to landscape for the widest view, and close background apps first.

### Buttons or hotspots don't respond

- **Click/tap once, then wait a second.** The page is a single large file; a first tap while scripts are still settling can be swallowed.
- **Reload the page.** If a script failed to finish loading, a reload usually clears it.
- **The 12 equipment hotspots** work by tapping in 3D *or* from the buttons listed beside the scene — if tapping in 3D misses, use the buttons; they open the same hotspot.
- **If a whole section is unresponsive** (for example, the Teeth & Calculus Lab does not open), note exactly which section and file an issue (see below) — that is a real bug, not a setting.

### The voice / narration doesn't speak

- **Press Play first.** Browsers block audio until you interact with the page. The walkthrough player's voice starts when you press Play, not on page load.
- **Check the mute toggle.** Voice is on by default when you press Play in the pitch-deck walkthrough player — but if mute was switched on, nothing speaks. The voice picker and the 0.70×–1.40× rate slider are beside it.
- **Speech synthesis varies by browser.** The voice uses your browser's built-in speech synthesis. Some browsers and some Linux installs have no voices installed at all — in that case the player shows a note and plays captioned only. That is expected, not a bug: the captions carry the same words.
- **Check device volume and output.** The oldest cause in the book: muted tab, Bluetooth headphones connected, or volume at zero.
- **The MP3 is a track, not a player.** [voiceover-120s.mp3](voiceover-120s.mp3) is the narration audio file for the walkthrough recording. It plays in any audio player; it is not embedded in the demo page.

### "Check headset" says unsupported

- **That is expected on most desktops.** The button reports whether your browser and device expose an immersive-vr WebXR session. Most desktop browsers do not.
- **It is not an error and it blocks nothing.** Training runs in the magic-window browser view either way. No headset is needed for any session, lab, or run.
- **It never starts a session.** By design: the button only reports support; `requestSession` is never called. A real WebXR session is Phase 4 work, not yet built, and no Quest hardware test has happened. If the button ever *did* try to open a headset session, that would be a bug — report it.

### My progress / score / badge disappeared after reload

- **By design — nothing is saved.** The app has no persistence: no account, no storage, no server. Progress lives only while the page is open. Reload or close the page and it resets.
- **Badges and XP are play only.** They are shown on the page for learner and coach, never public, never a completion record — and they are not stored anywhere. If you need a record of a run, use the Simulation Studio's **portable run record** (copy button) and paste it somewhere yourself before closing the page.

### The video walkthrough won't play

- **There is no recorded video yet.** The walkthrough exists as a timed 12-beat storyboard plus a narrated voiceover track — the recording itself is a CleanShot X task, still to be done. See the [home page](Home.md#the-120-second-video-walkthrough).
- **The pitch deck has an in-browser player** that auto-advances through the 12 beats on a real 120-second clock, with captions and optional spoken narration. That player is a storyboard player, not a video.
- **If the player itself is stuck:** reload the page, then press Restart — the clock and captions reset together.

### Text looks wrong / layout is broken on my phone

- **Rotate to landscape** for the 3D scene and the wider tables.
- **Pinch-zoom works** — the page is a normal web page; zooming is fine.
- **Try another browser on the phone.** Mobile Safari and mobile Chrome render the page slightly differently; one usually reads better than the other on a given device.

### A fact in the app looks wrong

- **Check the cited source.** Sessions, labs, and the wiki cite their sources (DANB, CDC, Dental Board of California, CE643, and others — all listed in [Help](HELP.md)). If the app disagrees with its own cited source, that is a real error — file an issue and quote both.
- **Known conflicts are flagged, not hidden.** The Foundation's founding year (2014 vs 2011) and children served (10,000 vs 9,000+) differ across the Foundation's own published material. The wiki quotes both with sources and settles neither. Do not "fix" this by picking one.

## The self-fixing agent — when the checklist isn't enough

**Step 1 — Ask Coach Mira.** She is the first-line helper inside the app: she narrates the quest, pauses runs when comfort drops, and explains the next step. If you are stuck *inside* a session, she is the fastest answer. She is a demo guide, not a clinician — she does not diagnose and she does not give medical advice.

**Step 2 — Re-run the quick diagnostic** at the top of this page. Half of all "broken" reports are a stale cache or an extension.

**Step 3 — File a templated issue.** Issues are open on the repo (verified: the issue tracker is enabled). Use the pre-filled template — it asks for exactly what a maintainer needs:

[Open a pre-filled issue](https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/issues/new?title=%5BHelp%5D%20%3Cshort%20summary%3E&body=%23%23%20What%20I%20was%20doing%0A%3C!--%20e.g.%20running%20the%20Prevention%20%26%20School%20Screening%20session%2C%20step%204%20--%3E%0A%0A%23%23%20What%20I%20expected%0A%3C!--%20what%20you%20thought%20would%20happen%20--%3E%0A%0A%23%23%20What%20happened%0A%3C!--%20what%20actually%20happened%2C%20including%20any%20message%20on%20screen%20--%3E%0A%0A%23%23%20My%20setup%0A-%20Browser%20%2B%20version%3A%0A-%20Device%20%28desktop%20%2F%20phone%20%2F%20tablet%29%3A%0A-%20Headset%20check%20result%20%28if%20relevant%29%3A)

Or open it plain: https://github.com/AGIFutureFoundation/UnspokenSmiled-VR/issues/new — and paste this template:

```markdown
## What I was doing
<!-- e.g. running the Prevention & School Screening session, step 4 -->

## What I expected
<!-- what you thought would happen -->

## What happened
<!-- what actually happened, including any message on screen -->

## My setup
- Browser + version:
- Device (desktop / phone / tablet):
- Headset check result (if relevant):
```

**What happens next:** the maintainer triages the issue against the checklist above. If it is a real bug, the fix goes into the app file on the repo's main branch and the live demo updates when GitHub Pages rebuilds. If it is a content question (a spec, a sequence, a licensure point), the answer is checked against the primary source first — DANB, CDC, the Dental Board of California — and the app and wiki are corrected together, never one without the other.

**What not to file here:** questions about the Unspoken Smiles Foundation's own programs, Fellowship, clinic, or donations — those go to the Foundation at https://www.unspokensmiles.org/. This tracker covers the training prototype only.
