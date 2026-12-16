# Rep Recorder: project brief

Camera-based rep counter. The user records ONE example of any movement; the app learns it and counts reps of it live, guides workouts (sets/reps/rest), and will export sessions to Strava/COROS with a body-part heatmap. Like RepCap, but any movement, user-taught.

Owner: Viktor (creative director, runner and gym user, iPhone, COROS watch, Strava). Wants short, direct answers, with overconfident claims flagged.

## Status (fw 0.22, Dec 2026)
- Working prototype: single file `index.html` (vanilla ES module), hosted on GitHub Pages: https://vbz-p.github.io/rep-recorder
- Next: harden the prototype (exercise tags, heatmap, FIT export), then a native iOS app with a Strava integration.

## Rules for working in this repo
- Never give an element an id that MediaPipe's Emscripten glue reads as a global (`dbg`, `out`, `err`, `print`, `Module`, …): element ids become `window` globals, and `id="dbg"` broke the model load on iPhone in fw 0.19–0.20 ("dbg is not a function"). Headless Chrome did not hit it.
- Bump the version in the header (`<span id="ver">fw X.Y<br>dd.mm.yy hh:mm</span>`) on EVERY push, so the owner can see what's deployed.
- Everything stays in `index.html` until the native rewrite. No build step, no frameworks.
- CDN-only dependencies (pinned): MediaPipe tasks-vision 0.10.14, three 0.160.0 (via importmap), Garmin `@garmin/fitsdk` 21.222.0 (jsDelivr, imported lazily on export), Google Fonts Archivo + DM Mono.
- Test headless before pushing (see Testing). Camera, models and fonts are stubbed there, so say clearly what was NOT tested on a device.
- Data lives in localStorage: `rr3_mv` (movements), `rr3_wo` (workouts), `rr4_ses` (sessions; migrated once from the old `rr3_log`, which is left untouched). Bump the key prefix on breaking format changes.

## How the prototype works

### Screens (fw 0.17 structure, agreed with the owner)
- Tabs (bottom bar): **train** (dashboard) · **lib** (Movements | Workouts) · **hist** (heatmap + sessions by week).
- Full screens: rec (teach: setup → record) · rev (check: 3D + trim; name + type) · run (full-screen camera runner) · sum (session summary/detail, also the try-it result) · wb (workout builder).
- Train dashboard: week strip (Mon–Sun, dot per trained day, today ringed), next-workout hero (rotation: the workout done least recently; lists movements, Start), last-7-days card (mini heatmap, sessions, reps, the muscle not trained longest), quick start (other workouts, count a movement, teach).
- One runner for everything: a workout is a plan of items; counting one movement is a one-item plan with no target ("free count"). Every run ends in the same session summary: dot-matrix total, heatmap, sets with −/+ to fix miscounts afterwards, .fit export, delete.
- Sessions: `{id, n, wid, t0, t1, sets:[{mv, n, e, r, tgt, a, b}]}`. Workouts store `last` (for rotation).
- The sensitivity slider and the voice checkbox are gone from the UI: threshold = `m.thr ?? 0.4`, set by "try it"; voice always on.

### Phase 2 (fw 0.18)
- **Far/near** (`proxFrame`, run screen only): near = face width >0.16 of the image, OR shoulders >0.45 wide, OR legs not visible with shoulders >0.3, OR no pose for >1 s. A state change needs 500 ms. Far hides the controls (`.stage.far`) and shows "Walk up to the phone for controls". No gestures. Starts near.
- **Rest preview** (`startFig`): the next movement's trimmed rep (`dispFrames`, three-quarter view) rasterised to a 9 px dot grid and looped at its recorded timing; arms `#7C90FF`, legs white, torso/head `#C9D1FF`.
- **Encouragement** (`cheerCheck`, pure): needs ≥2 reps; fires when the current rep runs >1.4× the median rep time with progress >0.3, or progress peaked ≥0.5 and fell below 0.2. "Just N more!" when 1–3 are left, else "Push!" / "You can do it!". Once per rep; spoken + cobalt pill. Not in try-it. Unit test: 7/7. Thresholds untuned on device.
- **Unlimited** (library "Unlimited", quick start): one movement, no target; ends 6 s after the last rep (`MAX_IDLE`), or with End. Personal best in `m.best`; "New best" badge on the summary, spoken; best shown on the sheet and in quick start.
- **Teach wizard**: 5-step bar. 1 setup (illustration + tips, camera starts on tap; the heavy model starts downloading here), 2 record (as before), 3 check (3D + trim, kept), 4 name + type, 5 **try it**: 3 reps counted with a loose threshold (0.7); `m.thr = clamp(max rep score × 1.35, 0.25, 0.7)`. Shown as strict/normal/loose. Try it doesn't create a session. Library sheet has "Try" to redo it.
- Editing a movement keeps `best` and `thr`.

### Open session (fw 0.19)
- Quick start "Open session": every taught movement is watched at once; it recognises which one you do and splits sets automatically (e.g. 5 push-ups, 10 squats, 15 sit-ups, 5 push-ups). Ends with End or after 3 min without reps (`OPEN_IDLE`).
- Per frame, `stepSide` runs for every movement (and side); `openRes` combines sides; the pure core `openStep`/`commit` decides. Unit test 9/9 (event streams); integration test with the real DTW on synthetic 20-dim feature streams (push-up, squat, sit-up, burpee containing a push-up; random speeds, noise up to 0.15): 192/192 sessions exact.
- Rules:
  - Best ratio (end score / that movement's threshold) wins a frame.
  - Bad-step check (all modes, fw 0.22): a frame is bad if it costs > `WORST`(4) × threshold; at most `BADF`(0.2) of the template's steps may be entered on a bad frame (`X` counts them; `progX` uses the same rule on the prefix). fw 0.19–0.21 used a single worst-frame limit instead: on real (headless-browser) input one glitch frame rejected every rep, the likely cause of the owner's "doesn't count all reps".
  - Lock-in: a new movement needs `OPEN_LOCK`=2 reps to start a set; the first rep is counted too. One candidate per movement (`o.cands`), so a look-alike can't push out a half-confirmed one. A rep of the current movement clears candidates of movements up to 1.3× its length (longer ones survive: the rep may be part of one). Retractions restore the candidates a retracted rep or lock-in cleared; a dissolved set lets the set it interrupted carry on.
  - Nesting (burpee contains a push-up): a shorter rep is held while a longer movement (T >1.3×) has progressed ≥ max(0.15, 0.8×T_short/T_long). The longer rep completing absorbs held reps and retracts counted ones inside its span (a set whose lock-in is retracted dissolves; a candidate it displaced is restored). Held reps are released when the longer one stalls (no progress for 0.3×T), falls back, or times out (1.5×T). After a commit only movements up to 1.3× its length are reset, so a longer one in progress can still finish.
  - More than `OPEN_GAP`=20 s without a rep closes the set; the next set locks in again.
  - Measured on synthetic data: mean count delay 0.1 s, worst about 1.4 s (held push-up inside a burpee).
- Screen: movement name + set number, big dot count, finished sets listed under the title, "Squat? One more to start a set" for candidates. Voice says "<name>, 2" on lock-in, then numbers. −1/+1 edit the current set. Tap the title for a debug panel (per movement: ratio to threshold, progress bar; held and candidate).
- Sessions carry `open:true`; their summary lets you change a set's movement (select), besides −/+.
- **Debug data** (fw 0.22): every open session records `[t_ms, 20 features]` per frame plus the engine events in memory (`dbgRec`, not stored). The summary shows "Send debug data" until reload: a JSON (`mvs` with templates/thresholds, `frames`, `ev`, `sets`) via the share sheet. Replay it offline with the page's own engine (scratchpad `replay.mjs`: extracts the functions, prints sets, events, and why near-miss frames were blocked).
- Synthetic suite (fw 0.22): 7 scripts × 4 noise levels × 8 seeds, incl. standing still and switches with 1–2 s rest. Open 217/224, normal counter 224/224. The misses: one extra squat when going from squats straight into burpees (the burpee's squat-down; a real look-alike).
- Browser end-to-end: a stored movement's recorded poses fed to the fake camera 6 times → 6 counted live; its debug file replays to the same 6.
- NOT verified on a device or with real recordings: confusion between similar movements (squat vs lunge, curl vs press), thresholds set by try-it in isolation, camera angle differences between movements, CPU cost with many movements on older iPhones.

### Pose
- MediaPipe Pose Landmarker. LIVE uses `lite` on getUserMedia at rAF rate. OFFLINE uses `heavy` (fallback `full`) on the recorded video.
- Keep 27 of 33 landmarks: `K=[0,2,5,7,8,11..32]` (nose, eyes, ears, arms, hands, legs, feet).
- Live smoothing: EMA 0.55 on world landmarks.

### Features (20-dim, view-invariant, from 3D world landmarks)
- 8 joint angles: elbows, shoulders (hip-shoulder-elbow), hips, knees.
- Wrist height relative to shoulders /torso (2).
- Torso tilt (1).
- Head yaw, pitch, roll relative to the torso frame (3).
- Forearm twist as cos/sin per side (4).
- Wrist flex (2).

### Recording flow
1. "aim": the full body is visible (visibility >0.6, inside the frame) for 1 s in a T-pose. During the hold, collect calibration: floor line (max foot y in the image), metres per image-height (world shoulder→ankle / image span).
2. 5 s countdown. MediaRecorder starts here (mp4 on Safari, webm fallback).
3. Record. Auto-stop after 2 s still: energy threshold = 2.5 × countdown noise (minimum 0.08). Hard limit 25 s.
4. Offline analysis: play the blob at reduced rate with `requestVideoFrameCallback`, adapting the rate to the model's per-frame cost. Finish within 120 ms of the end, on `ended`, OR after a 1.5 s frame stall (Safari doesn't always fire `ended`; this fixed a hang at 99%).
   - Frames are `{t, p: world 27×3, d: image 27×2}`, Gaussian-smoothed with σ=1.2 frames (no lag).
   - Fallback: the live lite frames.

### Review
- Auto-find one rep: autocorrelation of the features over the active region (first strong minimum in lag), start chosen at a low-energy, high-repeatability frame.
- Timeline with trim handles, a playhead, and frame stepping.
- 3D (three.js) uses `dispHQ`:
  1. Body shape from the model's world pose, Gaussian σ = slider × 6.
  2. Level the camera tilt: on frames with straight legs (knee angle >2.75 rad), rotate ankles→shoulders to vertical.
  3. Fixed bone lengths (median over the clip) along a bone tree.
  4. Floor = 90th percentile of the image foot-y within the clip. Foot contact = within 7 cm of the floor and image speed <0.45 m/s.
  5. Vertical offset: planted foot exactly at y=0; when airborne, follow the image hip height (bias-matched).
  6. Horizontal: planted feet anchored; otherwise follow the image hip x.
  - Synthetic test results: feet ±3 mm, slide ≤1 cm, 12° tilt corrected to 0.2°, a 30 cm jump comes out as 30 cm.
- Ghost trail (7 poses). Thumbnails ("chronophotographs"): the rep's poses overlaid, the peak pose colour-coded.

### Template (on save)
- Resample the trimmed rep to N=40.
- Per-feature weights: 85% from the template's std, 15% uniform. Scale s = weighted spread.
- One-sided detection: mirror (swap L/R landmarks, flip x), rebuild the template. If mean weighted distance / s > 0.8, store both sides (`oneSided`), so either arm or leg counts.

### Counting
- Streaming open-begin DTW (SPRING-like) per side.
  - Cost = weighted Euclidean distance; normalised by path length and s.
  - Steps: diagonal, stay, skip. Skips are never consecutive (≤2× template speed; this fixed early half-rep counts).
- A rep counts when end-score < sensitivity (default 0.4) AND duration is in [0.45T, 3T] AND >0.4T since the last rep. Then reset.
- Progress (LED meter) = furthest template index with score < 1.6 × threshold, EMA-smoothed.
- fw 0.20, all modes: a rep also needs (a) every frame of the matched path < `WORST`(4) × threshold, and (b) real motion: the weighted spread of the live features over the rep's span ≥ `MOVE_MIN`(0.35) × the template's spread (`moved`, buffer `liveBuf` of the last 40 s). Fixes phantom reps when standing still after burpees (owner report): the path-length-averaged score was diluted by standing frames matching the burpee's start and end. Synthetic: standing still 30 s after burpees went from 6 phantom reps to 0; the normal counter went from overcounting burpees (8 for 5) to 160/160 exact sessions.
- Feedback: flash, "+1", beep, vibration, English TTS (forced en-US/en-GB voice).

### Exercise type (fw 0.14)
- `EX` table: key, label, FIT `exercise_category` number, primary/secondary muscle groups. `exMuscles(k)` gives weights (primary 1.0, secondary 0.4) for the heatmap.
- Suggestion on the review screen: name keywords first (`EXNAME`, most specific first), else dominant joints over the trimmed rep (`exFromJoints`: ranges of the 20 features, torso tilt, wrist height, hip L/R asymmetry, image hip travel for pull-up vs press, thigh angle to gravity `thighVert` for deadlift vs sit-up). The user confirms or changes it in a select; saved as `m.ex`. Old movements show "untagged" until edited.
- Each session set carries its exercise type `e` for the heatmap and FIT.
- Synthetic tests: 12/12 movements at full range, 9/12 at 60 % range (lunge, swing, jacks get confused). Sit-up vs deadlift: fixed in fw 0.16 with the thigh cue (14/14 incl. two sit-up variants). Not tested on real recordings.
- The Strava exercise list was NOT checked (developers.strava.com was unreachable from the build container); the mapping is to FIT categories only.

### Heatmap (fw 0.15)
- 16 muscle groups (`MUSCLES`). Load = Σ reps × `exMuscles` weight (primary 1.0, secondary 0.4) over session sets.
- Body = a 25×50 dot grid per view (front/back), regions as ellipses/rects in `HM` + `SKIN` (first match wins, mirrored). Brightness = 5 LED steps relative to the busiest muscle in the view.
- History tab: last session / 7 days / 30 days, top 3 muscles, untagged reps, "not trained in 7 days". The dashboard and every session summary show a map too.
- Migrated old log entries: workout entries without per-type detail count as `other` (no muscles). Sessions keep the latest 1000.
- Load is relative, not absolute: one rep of curls lights the biceps as bright as 100 reps would.

### FIT export (fw 0.16)
- Garmin's official FIT JS SDK encoder (`buildFit`). Proprietary licence: allows use in our software, forbids redistribution, so it's loaded from jsDelivr, not vendored.
- Messages: file_id (manufacturer development, product name "rep recorder"), device_info (creator), timer start, `set` per set (active: start_time, duration, repetitions, category[]; rest: gaps ≥1 s), timer stopAll, lap, session (sport training, sub_sport strength_training), activity (manual, local timestamp).
- Sessions carry `t0` and `sets` with `a`/`b` (start/end ms); entries from before fw 0.16 can't be exported. Workout sets start when the countdown ends (or on the first tap if +1/next came during the countdown).
- Export button: on every session summary (sessions with set timing only). iOS share sheet if `navigator.canShare` files, else a download.
- Verified: decodes cleanly with Garmin's Decoder (integrity, no errors, all fields round-trip). NOT verified: Strava/COROS upload acceptance, the jsDelivr load on a device, whether Strava needs `category_subtype` (exercise name) or `record` messages.

### Workouts
- Data: `{name, steps:[{mv, reps}], rounds, restEx, restSet}`.
- The runner expands this into a plan, counts each item to its target, shows rest overlays with the next item, offers −1/+1/next/end, and logs totals and per-movement detail.

### Design (fw 0.17: "Lab, tinted + dots", chosen by the owner from canvas explorations)
- Ground: near-neutral cool grey `#ECEDEF` with a faint 12 px dot grid (`#CDD0D5`). White rounded cards (20 px; rows 16 px), pill buttons.
- Ink `#0B0B0C` for text and the dark "stage" (camera screens, next-workout block). Cobalt `#2B4BFF` is the one action colour. Dim text `#555B66`, lines `#DDE1E8`.
- Type: Archivo (sentence case) for text; DM Mono uppercase micro-labels. Numbers that matter (counts, timers, totals) are drawn as 5×7 dots (`dotText`), not set in a font.
- Dot language: counts, timers, heatmap, figures and the week strip are dots. Round = dots; boxes are rounded cards.
- Heatmap ramp: `#CDD1D8` (untrained) → `#C9D1FF` … `#2B4BFF`; body skin dots `#E3E5E9`.
- Skeleton colours: arms `#7C90FF`, legs white, torso/head `#C9D1FF`, nose and 3D joints cobalt.
- Training screens are dark and full-bleed, with big elements only; planning screens are light.
- The old teenage-engineering-inspired look (warm grey, orange, Doto) is retired.

### Testing
- `node --check` on the extracted page module before every push (a stray `//` comment once swallowed a closing brace).
- `python3 -m http.server` + Playwright + `/usr/bin/google-chrome --use-fake-device-for-media-stream`.
- Stub the CDN modules: tasks-vision gets a fake `detectForVideo`; three and OrbitControls get Proxy stubs; route the FIT SDK URL to a local `npm pack @garmin/fitsdk` copy.
- Seed localStorage with synthetic movements, workouts and an old-format `rr3_log` (tests the migration). Click through the flows (tabs, workout run with +1 taps, free count, summary edit, export, builder, teach, review), screenshot, and assert there are no page errors.
- Algorithm tests: extract functions from the page with regex into a Node `.mjs` and feed synthetic squats (constant bone lengths, tilt, noise) and rep streams.

### Known weak spots
- Templates come from the heavy model, live counting from the lite model, so feature distributions can differ slightly. Sensitivity may need tuning.
- Depth (z) from one camera is noisy. Hand twist is rough (3 hand points).
- Not yet verified on device: MediaRecorder + rVFC analysis speed on older iPhones; the real fonts.

## Next in the prototype (in order)
1. ~~**Exercise-type tag per movement.**~~ Done in fw 0.14, except the check against Strava's list. Auto-suggest from the name and the dominant joints; the user confirms. Map to FIT `exercise_category` and Strava's supported exercise list (developers.strava.com/docs/uploads).
2. ~~**Heatmap.**~~ Done in fw 0.15. Exercise type → muscle-group weights (primary 1.0, secondary 0.3–0.5) × reps. Front/back body map in the LED-dot style. Session, week and month views, plus "not trained in 7 days".
3. ~~**FIT export.**~~ Built in fw 0.16; manual upload tests to Strava and COROS still pending. An Activity file with sport training / sub_sport strength_training, plus `set` messages (active/rest, repetitions, category, duration, start_time), session, lap and activity. Prefer Garmin's official FIT JavaScript SDK if its encoder suits; verify that before hand-rolling one. Test by uploading manually to strava.com/upload and to COROS Training Hub (t.coros.com, desktop only: .fit/.tcx, Strength supported).

## Native app plan
- **Stack:** Swift/SwiftUI, MediaPipe Pose iOS SDK (same models), port the feature/DTW/template code 1:1. Keep the web prototype as the algorithm sandbox.
- **Backend (minimal):** Cloudflare Workers or Supabase.
  - Sign in with Apple.
  - Sync of movements/workouts/logs.
  - Strava token exchange and refresh: the client secret lives only on the server.
  - Strava deauthorization webhook (required by the API terms).
- **Strava:**
  - Sign-in: OAuth. Native flow via the Strava app deep link, with a web fallback. Scope `activity:write`.
  - Upload: POST `/uploads` with `data_type=fit`, then poll the upload status. Since May 2026, Strava ingests FIT `set` messages (exercise type, reps, weight, duration, start time) and builds muscle maps; JSON upload also exists for weight training.
  - Base URL moves to `https://api-v3.strava.com` from 4 Jan 2027. Use it from the start.
  - Capacity: new apps start at 1 athlete. Self-upgrade to 10 in the dashboard (no review); beyond 10 needs a review with no guaranteed timeline (weeks or more), so apply early. The Standard tier needs a Strava subscription. Follow the brand guidelines ("Connect with Strava" button).
- **COROS:** no open API. Partner programme application later; until then, FIT import via Training Hub.
- **Apple Health:** write workouts (and read heart rate if a watch syncs to Health) for broad compatibility.
- **Privacy:** video never leaves the device; only landmarks are processed. GDPR (EU): privacy policy, delete-account and deauthorize flows.
- **Before branding:** name and trademark check for "Rep Recorder".

## Build order
1. Prototype: exercise tags, heatmap, FIT export, manual upload tests (Strava and COROS).
2. Create the Strava API app (single player). Test OAuth and upload against the owner's account.
3. Native app skeleton: camera → pose → features → count. Port the tests.
4. Backend: auth, sync, Strava token proxy, webhook.
5. TestFlight beta (≤10 Strava athletes). Then the Strava review submission and the COROS partner request.
