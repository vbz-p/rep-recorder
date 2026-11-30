# Rep Recorder: project brief

Camera-based rep counter. The user records ONE example of any movement; the app learns it and counts reps of it live, guides workouts (sets/reps/rest), and will export sessions to Strava/COROS with a body-part heatmap. Like RepCap, but any movement, user-taught.

Owner: Viktor (creative director, runner and gym user, iPhone, COROS watch, Strava). Wants short, direct answers, with overconfident claims flagged.

## Status (fw 0.16, Nov 2026)
- Working prototype: single file `index.html` (vanilla ES module), hosted on GitHub Pages: https://vbz-p.github.io/rep-recorder
- Next: harden the prototype (exercise tags, heatmap, FIT export), then a native iOS app with a Strava integration.

## Rules for working in this repo
- Bump the version in the header (`<span id="ver">fw X.Y<br>dd.mm.yy hh:mm</span>`) on EVERY push, so the owner can see what's deployed.
- Everything stays in `index.html` until the native rewrite. No build step, no frameworks.
- CDN-only dependencies (pinned): MediaPipe tasks-vision 0.10.14, three 0.160.0 (via importmap), Garmin `@garmin/fitsdk` 21.222.0 (jsDelivr, imported lazily on export), Google Fonts IBM Plex Mono + Doto.
- Test headless before pushing (see Testing). Camera, models and fonts are stubbed there, so say clearly what was NOT tested on a device.
- Data lives in localStorage: `rr3_mv` (movements), `rr3_wo` (workouts), `rr3_log` (log). Bump the key prefix on breaking format changes.

## How the prototype works

### Screens
home (library entry, workouts, log) · lib (tile grid, search >6, action sheet) · rec · rev (review/trim) · cnt (count) · wb (workout builder) · wo (workout runner).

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
- Feedback: flash, "+1", beep, vibration, English TTS (forced en-US/en-GB voice).

### Exercise type (fw 0.14)
- `EX` table: key, label, FIT `exercise_category` number, primary/secondary muscle groups. `exMuscles(k)` gives weights (primary 1.0, secondary 0.4) for the heatmap.
- Suggestion on the review screen: name keywords first (`EXNAME`, most specific first), else dominant joints over the trimmed rep (`exFromJoints`: ranges of the 20 features, torso tilt, wrist height, hip L/R asymmetry, image hip travel for pull-up vs press, thigh angle to gravity `thighVert` for deadlift vs sit-up). The user confirms or changes it in a select; saved as `m.ex`. Old movements show "untagged" until edited.
- Logs carry `ex:{type:reps}` for the heatmap.
- Synthetic tests: 12/12 movements at full range, 9/12 at 60 % range (lunge, swing, jacks get confused). Sit-up vs deadlift: fixed in fw 0.16 with the thigh cue (14/14 incl. two sit-up variants). Not tested on real recordings.
- The Strava exercise list was NOT checked (developers.strava.com was unreachable from the build container); the mapping is to FIT categories only.

### Heatmap (fw 0.15)
- 16 muscle groups (`MUSCLES`). Load = Σ reps × `exMuscles` weight (primary 1.0, secondary 0.4) over log entries.
- Body = a 25×50 dot grid per view (front/back), regions as ellipses/rects in `HM` + `SKIN` (first match wins, mirrored). Brightness = 5 LED steps relative to the busiest muscle in the view.
- Home card: session (latest log entry) / 7 days / 30 days, top 3 muscles, untagged reps, "not trained in 7 days". The workout summary shows the session map.
- Log entries without `ex`: single sets are guessed from the movement or name; old workout entries count as nothing. The log keeps 500 entries (was 100).
- Load is relative, not absolute: one rep of curls lights the biceps as bright as 100 reps would.

### FIT export (fw 0.16)
- Garmin's official FIT JS SDK encoder (`buildFit`). Proprietary licence: allows use in our software, forbids redistribution, so it's loaded from jsDelivr, not vendored.
- Messages: file_id (manufacturer development, product name "rep recorder"), device_info (creator), timer start, `set` per set (active: start_time, duration, repetitions, category[]; rest: gaps ≥1 s), timer stopAll, lap, session (sport training, sub_sport strength_training), activity (manual, local timestamp).
- Log entries carry `t0` and `sets:[{n, e: exercise type, r, a: start ms, b: end ms}]` (fw 0.16+; older entries can't be exported). Workout sets start when the countdown ends (or on the first tap if +1/next came during the countdown).
- Export buttons: workout summary and the log list (last 50 entries shown). iOS share sheet if `navigator.canShare` files, else a download.
- Verified: decodes cleanly with Garmin's Decoder (integrity, no errors, all fields round-trip). NOT verified: Strava/COROS upload acceptance, the jsDelivr load on a device, whether Strava needs `category_subtype` (exercise name) or `record` messages.

### Workouts
- Data: `{name, steps:[{mv, reps}], rounds, restEx, restSet}`.
- The runner expands this into a plan, counts each item to its target, shows rest overlays with the next item, offers −1/+1/next/end, and logs totals and per-movement detail.

### Design (current)
- Hardware-instrument look: warm grey body, black inset displays, raised round keys, a 24-segment LED rep meter, dot-matrix numbers (Doto), lowercase IBM Plex Mono.
- Colour-coded limbs: arms blue `#2f6bff`, legs green `#1fbf6b`, core and head orange `#ff5a1f`.
- It's inspired by teenage engineering. For a commercial product, develop an own design language rather than mimicking their trade dress.

### Testing
- `python3 -m http.server` + Playwright + `/usr/bin/google-chrome --use-fake-device-for-media-stream`.
- Stub the CDN modules: tasks-vision gets a fake `detectForVideo`; three and OrbitControls get empty classes.
- Seed localStorage with synthetic movements. Click through the flows, screenshot, and assert there are no page errors.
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
