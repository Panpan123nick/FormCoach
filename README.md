# Form Coach

A web app that coaches exercise form using pose tracking that runs entirely in the browser.
Camera video never leaves the device; answers and settings are saved in localStorage only.

**Live site:** https://panpan123nick.github.io/FormCoach/
(On a phone: open it in Safari, tap Share → **Add to Home Screen** to install it like an app.)

## Run it

```bash
npm install      # first time only
npm run dev      # start the app at http://localhost:5173
npm test         # run the unit tests
npm run dev:phone  # same app over https, so a phone on your Wi-Fi can use the camera
```

**Testing on a phone:** run `npm run dev:phone`, then open the `https://` "Network" address it
prints on your phone (same Wi-Fi). Your phone will warn that the certificate isn't trusted; that's
expected for a local test server, so continue anyway. Camera access only works on https pages.

## Publishing to GitHub Pages

The built site lives in `docs/`, and GitHub Pages publishes that folder.
After changing the code:

1. `npm run build` (rebuilds `docs/`)
2. Upload the changed files to GitHub (or push with git)
3. Wait a minute or two for GitHub Pages to update

To redraw the app icons: `node scripts/make-icons.mjs`

## Status

- [x] Phase 1 – Onboarding survey (9 questions, safety notice, review & edit)
- [x] Phase 2 – Setup directions and camera check
- [x] Phase 3 – Workout tracking (reps, plank timer, spoken cues, STOP button, plan)
- [ ] Phase 4 – Settings (voice, language, feedback style, clear data)

## Future ideas

Not started. Written down so we can decide later.

### 1. Live heart rate during workouts

- Read heart rate from a Bluetooth chest strap or watch using the standard Heart Rate service (Web Bluetooth).
- Show it on the workout screen. Later, maybe use it in coaching (e.g. a longer rest when heart rate is still high).
- Must stay on-device like everything else: no accounts, no uploads.
- Big catch: Safari on iPhone doesn't support Web Bluetooth (neither does any other iPhone browser, since they all use Safari's engine). It would only work in Chrome or Edge on Android or a laptop. Decide based on which devices I actually use.

**Work:** about 1–2 days for connect + show heart rate; using it in coaching is extra, and needs care so it never sounds like medical advice.
**Blockers:** no iPhone support at all; Apple Watch and most fitness watches don't share heart rate this way without an extra app, so in practice it needs a chest strap (e.g. Polar or Garmin).

### 2. Big-screen "mirror" mode

- Run Form Coach on a TV or laptop with a webcam so I see myself large while it coaches, like the Lululemon Mirror.
- Mostly a layout change: a large camera view, big rep counter and cues readable from a few meters away.
- Check whether the camera check and full-body check work at that distance and with a laptop webcam.

**Work:** about 1 day; laptops already get a bigger counter and cues (≥900px wide), so what's left is a full-screen mirrored camera view, a full-screen button, and testing at 2–4 m.
**Blockers:** smart-TV browsers usually can't use a camera, so "on a TV" really means a laptop plugged into the TV or a phone screen-mirrored to it (AirPlay/Chromecast); laptop webcams are lower quality, so tracking at a distance may be less accurate. Test that first.

## Where things are

| Folder | What's in it |
|---|---|
| `src/survey/questions.js` | The survey questions, as data. Edit here to add/change questions. |
| `src/survey/surveyLogic.js` | Survey rules ("None" option, safety check, answered or not). |
| `src/i18n/en.json` | Every piece of on-screen text. Add `es.json`, `zh.json` for other languages. |
| `src/storage/storage.js` | Saving/loading from localStorage. |
| `src/intro/` | Boot animation and title screen. |
| `src/setup/` | Setup directions and the live camera check. |
| `src/pose/` | Pose model loading, landmark names, full-body check, skeleton drawing. |
| `src/exercises/catalog.js` | **Every exercise** and who it suits (ages, levels, goals, areas to avoid, equipment). |
| `src/exercises/exercises.js` | **All form thresholds** (angles, plank limits). Tune these after real testing. |
| `src/workout/` | Plan generator (picks exercises from the catalog), live workout session, stopped and done screens. |
| `src/voice/` | Spoken cues and the "don't nag" timing rules. |
| `public/models/` | The pose model, served by the app itself (no outside downloads at runtime). |
| `src/components/PoseFigure.jsx` | The animated skeleton mascot. |
| `src/styles/` | `global.css` (colors, survey, home), `intro.css` (boot, mascot) and `poster.css` (title screen). |
