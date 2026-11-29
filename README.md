# AeroCraft AI - Rocket Lab

Draw a rocket (or photograph one), see it in 3D, then launch it.

AeroCraft is a single-page rocket design and flight simulator built for BananaHacks. You sketch the side outline of a rocket on a canvas, or upload a photo of a hand-drawn one, and the app builds a 3D model from that exact outline. Then you fly it through a physics simulation with real atmosphere and gravity. An auto-tuner can pick the engine and parachute settings for you.

It's one HTML file with no build step and no server.

## Layout

- One-row header at laptop widths and up: brand, destination, the two lab tabs, then Hangar, Demo, Share, day/night and Pip. Pip docks in the header inside the lab so it never covers a control (it floats on the home page).
- The design panel scrolls inside itself and its rows never squeeze; the part tabs are Nose, Body, Fins, Stages and Mission.
- In the simulator, Launch, Pause and Reset sit right under the main readouts, followed by the speed row, stage gauges, telemetry, graph and mission log.
- Messages appear at the bottom center; stage cards fold with a chevron.

## Multi-stage rockets and accurate flight physics

- **Stages tab.** Pick 1, 2 or 3 stages. Each stage has its own propellant (RP-1, methane or hydrogen with LOX, or solid), nozzle (sea-level or vacuum), engine count, vacuum thrust per engine, propellant mass and, for upper stages, a coast before ignition. A live Δv budget shows each stage's ignition mass, TWR, burn time, sea-level/vacuum Isp and Δv, plus how much tank space the propellant needs. Quick setups load a sounding rocket (about 60 km), a two-stage (about 450 km) and a three-stage (about 1,500 km).
- **Physics.** One step function (`physStep`) drives the live flight, the predictions and Auto-Tune, so they always agree (a live flight lands on the predicted apogee to the metre).
  - Mass flow is fixed by the vacuum rating, and thrust follows ambient pressure: `T = ṁ·g₀·Isp(p)`, `Isp(p) = Isp_vac − (Isp_vac − Isp_sl)·p/1 atm` (floored at 20% for flow separation). Each world has its own surface pressure, so Venus's 92 bar strangles engines.
  - Stage dry mass is built from the aluminium skin, tankage per propellant, engines (from typical engine thrust-to-weight), interstage and fins. Stage lengths follow propellant volume.
  - Gravity falls with the square of distance, drag rises through the transonic peak and falls off when supersonic, and the flight is integrated with 4th-order Runge–Kutta in 20 ms steps. Stiff moments (parachute, re-entry into thick air) are sub-stepped instead of clipped, so decelerations are real. Parachutes are reefed and fill over 2.5 to 14 s depending on deploy speed.
  - Staging: a stage burns out (cut-off), separates and coasts for its delay, then the next ignites. The landing fuel reserve belongs to the top stage. "Stage now" (or the S key) drops a stage early.
  - Checked against theory: the delivered Δv matches the Tsiolkovsky rocket equation exactly, burnout speed on the Moon is within 0.2 m/s of the analytic answer, halving the time step changes apogee by under 0.001%, and the peak re-entry load of the sounding rocket (18 g) matches the Allen–Eggers estimate.
- **Flight view.** The stack is drawn with its stage joints and a slightly different finish per stage (in 3D too), and spent stages tumble away trailing smoke. Per-stage fuel gauges, a mission clock, g-load, Δv spent and a live mission log (liftoff, Mach 1, cut-offs, separations, ignitions, apogee, parachute, touchdown) sit beside it. The graph is plotted against time, marks every separation, and shows your previous flight as a ghost.
- **Flight report.** Score, apogee, top speed, max Q, landing speed, peak load and flight time; a Δv budget split into speed at burnout, gravity loss and drag loss; the full timeline; how close the prediction was; and missions you just completed. Download the telemetry as CSV.
- **Hangar.** Save and load named designs (kept in this browser), track 12 missions with badges, and see the keyboard shortcuts: Space launch, S stage, P pause, R reset, 1/2 tabs, H hangar, T auto-tune, N night/day, ? help.
- **Auto-Tune** now tunes every stage's thrust and propellant, the landing reserve and the parachute, with a final pass for a safe landing. New targets: 400 km and 1,500 km.
- **Pip** knows about stages and Δv ("make it two stages", "what is staging?", "vacuum nozzle vs sea level?", "stage now", "show my missions").
- **Smooth edges everywhere.** Every watercolor surface, illustration and frame has clean edges, with the paint texture inside.

## What's new: landing page, day/night, and Pip

- **Landing page.** The site opens on the lunar-landing picture itself: the lander standing on a dusty plain under a huge moon and a starry teal sky. The picture is shown untouched on the right; to its left the same sky and sand continue (built from the picture's own stars and sand texture) so the headline has room. It's embedded in the page as a WebP, so it works offline. The picture drifts slightly with the mouse and as you scroll, a few stars twinkle, and golden dust drifts along the horizon. Click the lander and its engines glow and kick up dust; "Start drawing" does the same and then rushes in toward the lander and opens the Studio. Click the moon to fly on the Moon. On phones the picture sits under the text, centered on the moon and lander. Below are "How it works" cards, the five worlds and a footer.
- **One palette everywhere.** The colors come from the picture: deep teal and jade sky, dusty amber and gold, warm sand and moon-glass green. Cards, buttons, sliders, the flight graph, the 3D view's sky and the flight view all follow it, on a teal night or a sandy daylight paper. The picture stays the same in both modes.
- **Type and icon.** Instrument Serif (headlines, with its italic for the poetic lines), Poiret One (the art-deco AEROCRAFT wordmark) and Outfit (all text, labels and numbers, with tabular figures so telemetry doesn't jitter). All three are subset to Latin and embedded, so they render even offline; their SIL Open Font License texts are in `fonts-licenses/`. The favicon, iOS home-screen icon and the mark beside the wordmark are the same small painting: a pale moon in a deep-teal tile, ringed by an amber orbit with a glowing satellite.
- **Day / night.** Night (teal) is the default. The sun/moon switch turns the Studio, Simulator and page sections into sandy daylight paper; the landing picture itself doesn't change. The choice is remembered.
- **Layout.** On wide screens the Studio controls and the Flight View stay in view while the other column scrolls, so the rocket on the pad is always visible.
- **Pip, the flight buddy.** A small watercolor astronaut-bot in the corner. It floats, blinks, follows your pointer, and waves. Open it to chat. Pip runs entirely in the page (it is not an online AI model): it knows this lab and its physics, and it can review your rocket with predicted apogee and landing speed, auto-tune for 3, 30 or 100 km, launch, switch worlds, load presets, toggle night mode, run the demo, share a link, and explain max Q, TWR, Isp, stability, drag, the Kármán line, parachutes and landing burns. After every flight it pops up with what happened and how to fix a crash.

## Running it

Open `index.html` in a browser. That's it.

The page loads Tailwind and Three.js (r128) from CDNs (fonts are embedded), so you need an internet connection the first time. To host it, drop the file in a GitHub repo and turn on GitHub Pages (Settings, then Pages, then deploy from the main branch). Because the file is named `index.html`, the repo URL works as the app link.

Want to see everything in 60 seconds? Click **Autopilot Demo** in the header.

## How to use it

1. **Draw, describe or upload.** In the Studio tab, draw one side of a rocket on the sketchpad (mirror fills in the other side), describe one with **Sketch with AI**, pick a preset (Pencil Launcher, Heavy Lifter, Delta Wing, Sci-Fi Cruiser), or click **Photo** to use a picture of a drawing on paper. The 3D model updates after every stroke.
2. **Adjust.** Use the tabs on the left (Nose, Fuselage, Fins, Engine, Mission) to change shapes, colors, fuel, thrust, propellant, payload and parachute settings. Changing the nose, body or fin-span controls by hand drops the sketch and goes back to the built-in shapes. Colors, engines, payload, parachute and the target keep it.
3. **Paint it.** **Paint Hull** wraps any picture onto the rocket's body as a texture. **Clear Paint** removes it.
4. **Set a target.** On the Mission tab, pick a target apogee (3 km, 30 km or 100 km). The design review underneath shows a predicted apogee and landing speed as you edit.
5. **Auto-tune (optional).** Click Auto-Tune Engine & Chute and the app searches for thrust, propellant, parachute size and deploy altitude that hit your target and land safely.
6. **Launch.** Go to the Launch Simulator tab, pick a speed (1x to 50x) and hit Launch. With sound on, a spoken T-minus countdown plays first. You get live telemetry, a flight graph and a sky that changes with altitude.
7. **Record, save or share.** **Record Flight** saves the launch view as a video, **Save PNG** saves a still, and **Share Link** copies a link that reopens your exact rocket.
8. **Read the report.** After touchdown you get apogee, top speed, max Q, landing speed and a score out of 100.

## Sketch with AI

Click **✦ Sketch with AI** above the sketchpad (or press **A**, or tell Pip "draw me a retro rocket with three fins"). Describe a rocket in plain words and you get three variations side by side. For the one you pick you can:

- **Accept & build.** The design goes on the sketchpad as one clean outline. The 3D model, stage split, tanks and engines are built from it (stage 1 is sized for a liftoff TWR of 1.7, upper stages for 1.0). Undo brings back what you had before.
- **Decline.** Closes the panel and leaves your sketch exactly as it was.
- **Edit by hand.** Sliders for height, slenderness, nose length, stages, upper-stage width, fin span, length and sweep, engine bell and tail taper, plus nose shape, fin count, fin shape and an escape tower. The preview redraws as you drag.
- **Ask AI to edit.** Type a change ("bigger fins", "add a stage", "pointier nose", "make it chunkier") and the design is revised. **Undo edit** steps back through the changes.

There are two designers behind the same panel:

- **Built-in (default).** Runs offline in the page. It recognises styles (retro, moon rocket, modern two-stage, sci-fi, needle, cute/toy, sounding rocket, heavy lifter, delta, water bottle) and details (height in metres, skinny/stubby, nose shapes, 1-3 stages, fin count, shape and size, escape tower, engine size, tapered tail). It's rule-based, so unusual descriptions fall back to sensible defaults.
- **Claude (optional).** Paste your own Anthropic API key and Claude interprets the description instead, returning the same design format. The key is sent only from your browser to Anthropic. It's kept in memory for the session, or in this browser's local storage if you tick "Remember on this device". Everything Claude returns is clamped to the same safe ranges before it's drawn.

Both designers produce a small design spec (height, slenderness, nose, stages, fins, nozzle and so on). The sketchpad draws the exact outline from it, and the rocket is built from the spec's geometry rather than by re-reading pixels, so what you accept is what flies.

## The sketchpad

- The pad is a vector drawing that is redrawn whenever its size changes, so a drawing always fits and stays sharp. Presets, AI designs, photos and share links are scaled and centred to fill about 86% of the pad's height.
- **Mirror** (on by default) reflects each stroke across the dashed centre line, so you only draw one side.
- **Fit** scales and centres whatever you drew. **Undo/Redo** (also Ctrl+Z / Ctrl+Shift+Z) cover strokes, presets, photos, fits, clears and accepted AI designs.
- Drawing over a generated design switches back to reading the outline from your strokes.

## Features

### Photo to rocket

Upload a photo of a hand-drawn rocket and the page turns it into a clean silhouette, then feeds it through the same pipeline as a hand-drawn sketch. It runs entirely in the browser.

1. The photo is shrunk to about 260 px on its longest side and converted to grayscale. Light drawings on dark paper are flipped automatically.
2. **Ink** is any pixel clearly darker than the average of its neighborhood, so shadows and uneven lighting don't matter.
3. Small gaps in the pen line are closed. Anything the outside can't reach (a flood fill from the image border) is the inside of the rocket.
4. The biggest blob is kept. If it's lying on its side it is turned upright, and it is flipped if needed so the narrow end (the nose) is on top.
5. The silhouette is measured row by row, lightly smoothed and drawn onto the sketchpad. From there the normal sketch reader takes over.

Tips: dark pen on plain paper, good light, the whole rocket in frame, and a closed outline. If nothing usable is found you get a message under the sketchpad instead of a broken model.

### Autopilot demo

One click runs a full tour: it draws a rocket stroke by stroke, shows the 3D model build from it, runs Auto-Tune for 100 km, launches on Earth and fast-forwards, then switches to Mars, tunes for 30 km with a landing burn, and flies again. Captions explain each step. Click the button again to stop it. It's the quickest way to see the whole app, and it makes good video footage.

### Record flight

**Record Flight** captures the Launch Simulator view as a `.webm` video and downloads it when you stop (or when you close the flight report). It needs a browser with MediaRecorder, such as Chrome, and the Launch Simulator tab open.

### Paint your rocket

**Paint Hull** takes any image and wraps it onto the rocket body as a texture in the 3D view. **Clear Paint** goes back to the plain body color. **Save PNG** on the 3D view saves the painted rocket as an image.

### Shareable links

**Share Link** packs the whole design into the page URL (after the `#`) and copies it. That covers the planet, every slider and menu, the target, and the sketch outline (sampled at 48 heights). Open the link and the same rocket appears. Nothing is uploaded anywhere, and a link made on one machine works on any other. Painted hull images are not included in links.

### Sound and countdown

Sound uses the Web Audio API and the browser's built-in speech. With sound on, Launch runs a spoken 3, 2, 1, Liftoff countdown with beeps. During flight the engine rumble follows the thrust, fades as the air thins, and is quieter at high fast-forward speeds. Parachute opening, landing and crashing each have their own sound. The **Sound** button turns it all off.

## How the sketch becomes a rocket

The sketch reader scans the canvas row by row and records how wide the outline is at each height. From that it works out:

- the body width, using the median width through the middle of the drawing
- where the nose ends, which is the first row that reaches about 90% of the body width
- how curved the nose is, which picks conical, parabolic or ogive for the drag value
- the fins, which are any parts of the outline that stick out past the body

All of it uses one pixel-to-metre scale, so the proportions match what you drew. The body is the outline revolved around the vertical axis. Each fin is the exact flared shape from your drawing, extruded flat and copied around the rocket using the fin count. In the side view it lines up with the sketch. Photos go through the same reader once they've been turned into a silhouette.

For the best result, draw a closed, left-right symmetric outline. Use the Spin button to switch between a still side view and a slowly rotating one.

## backend.py (OpenCV prototype)

`backend.py` is a small Python script that does the same sketch and photo analysis with OpenCV. It isn't connected to the web app. `index.html` runs entirely in the browser and never calls it, so the 3D model and the simulation don't depend on it.

**Sketch mode** (default):

1. Blurs the image and runs Canny edge detection.
2. Takes the largest outside contour and fills it in to get a solid silhouette. This works for both filled shapes and thin outlines.
3. Measures the width of the silhouette at every row, then splits it up the same way the browser version does: body width from the middle of the drawing, nose end where the width reaches about 90% of the body, nose shape from how curved the nose is, and fins from rows wider than the body.
4. Converts the pixel measurements to the app's slider values (nose height, body length, body diameter, fin span, nose shape) using one scale for both axes, plus a rough drag coefficient from the same formula the app uses.

**Photo mode** (`--photo`) follows the same steps as the browser's photo-to-rocket: an adaptive threshold finds the ink, a dilate closes pen gaps, the outside is found by labeling connected regions that touch the border, the biggest blob is cropped and stood upright with the nose on top, and its row widths are smoothed and sent through the same feature splitter. A sideways or upside-down photo gives the same result as an upright one.

If it finds nothing, it returns `{"status": "No valid geometry detected"}`.

To try it:

```
pip install opencv-python numpy
python backend.py                    # runs a built-in pencil-rocket test sketch
python backend.py sketch.png         # analyzes a drawn sketch
python backend.py photo.jpg --photo  # analyzes a photo of a drawing on paper
```

For sketch mode, dark lines on a light background are flipped automatically, and PNGs with transparency are treated as a mask. It prints the measurements in pixels and the converted rocket parameters. The outline thickness isn't compensated for the way the browser version does, so results can be a pixel or two wider.

## Planets

The Destination menu in the header switches the world. It changes the physics, the 3D scene, the launch view and the color of the whole interface.

| World | Gravity (m/s2) | Surface air (kg/m3) | Scale height (m) | Speed of sound (m/s) |
|-------|---------------|---------------------|------------------|----------------------|
| Earth | 9.81 | 1.225 | 8,500 | 340 |
| The Moon | 1.62 | none | none | none |
| Mars | 3.71 | 0.020 | 11,100 | 240 |
| Venus | 8.87 | 65 | 15,900 | 410 |
| Titan | 1.35 | 5.3 | 20,000 | 195 |

Gravity, air density, drag, thrust-to-weight, Max Q and Mach number all use the selected world's values, and so do the design review and Auto-Tune. Some consequences:

- On the Moon there's no air, so a parachute does nothing. Use the **Landing Fuel Reserve** slider to keep propellant for a landing burn.
- Mars has air too thin for a parachute to land a heavy rocket, so it also needs a landing burn.
- Venus air is so thick that drag matters a lot and parachutes work extremely well.
- Titan has low gravity and thick air, so flights are long and gentle.

The landing burn lights the engine at full thrust when the stopping distance catches up with the altitude. You can't change worlds in the middle of a flight.

## The physics

Flight is a vertical, one-dimensional simulation integrated with 4th-order Runge–Kutta at a fixed 20 ms step (sub-stepped when drag is very stiff). See "Multi-stage rockets and accurate flight physics" above for the full model.

- **Gravity** is the world's surface gravity, falling off with altitude (inverse square).
- **Air density** is exponential, using the world's surface density and scale height, and zero above ten scale heights (85 km on Earth).
- **Thrust and burn rate**: mass flow is the vacuum thrust over (vacuum Isp × g₀), and thrust follows ambient pressure through the nozzle's sea-level and vacuum Isp (RP-1 282/311 s with a sea-level nozzle, 150/348 s vacuum; methane 327/356 and 190/380; hydrogen 366/452 and 200/465; solid 242/268). Mass drops as propellant burns, and whole stages drop at separation.
- **Drag** is `0.5 * rho * v^2 * Cd(M) * A`. Cd comes from the nose shape plus a fin term (fins ride on stage 1), scaled through the transonic rise and supersonic fall-off. The parachute adds drag as it fills.
- **Parachute** opens when the rocket is falling and drops below the deploy altitude.
- **Landing burn** (optional): with a fuel reserve set, the engine re-lights on the way down to slow the rocket.
- **Landing** at 8 m/s or faster counts as a crash.

Fast-forward doesn't change the result. The sim always takes the same fixed steps, and the speed setting only decides how many it runs per frame. A 50x flight gives the same numbers as a 1x flight.

## Auto-tune and design review

Both use a headless copy of the same flight physics, with nothing drawn on screen.

Auto-tune is a random hill-climb: 300 tries plus 60 per stage, each nudging every stage's thrust and propellant, the landing reserve, parachute size and deploy altitude (big jumps early, small ones later). The early tries use coarser time steps for speed, and the last 60 use the exact physics, keeping whichever is closest to the target apogee while landing under 6 m/s and lifting off with a thrust-to-weight ratio of at least 1.15. It's a search algorithm, not a machine-learning model, and because it's random, two runs can give slightly different answers. A run takes a second or two on Earth and up to ten seconds on some worlds, and the button shows "Tuning..." while it works. The Moon is the hardest to land on, so if a run misses, click it again. Predictions match a real launch exactly, since both use the same physics.

The design review checks static stability (in calibers), thrust-to-weight, and the predicted apogee and landing speed.

## Score

`100 * (1 - |apogee - target| / target)`, never below 0, and halved if the rocket crashes.

## Known limits

- Flight is straight up and down. There's no wind, steering or sideways motion, so stability is reported but doesn't change the trajectory.
- The body is round, so a sketch matches from the side but not from the front.
- With an odd fin count (like 3), the fins aren't mirrored in the side view. Use 4 or 6 to match the sketch exactly.
- Mach number uses each world's speed of sound at every altitude, and there's no heating model.
- For hand-drawn sketches the outline is split between stages by propellant volume. AI and preset designs use their own stage joints, and narrower upper stages show in the 3D model, but drag still uses the widest diameter and the stage masses still come from the Stages tab settings.
- The built-in AI designer is keyword-based. The Claude option needs your own API key and an internet connection.
- Photo-to-rocket needs a reasonably clear, closed outline. Faint pencil, heavy glare, a busy background, or an outline with big gaps can fail or give an odd silhouette. Several separate objects in the photo are reduced to the biggest one.
- Photo-to-rocket reads the outer edges of each row, so inner details and concave notches are ignored. Several strokes on the sketchpad get merged into one outline.
- Share links hold the design, planet and target, but not a painted hull image. A link also drops the sketch to 48 sampled heights, so fine details can soften.
- Record Flight needs MediaRecorder (Chrome, Edge and recent Firefox work) and saves `.webm`. Speech for the countdown depends on the voices your browser has.
- `backend.py` isn't wired into the web app. Connecting them would need a small server (Flask or FastAPI, for example) that the page sends the image to.
- Mass, center of mass and center of pressure are simple estimates, good for comparing designs rather than for real engineering.

## Built with

Plain HTML, CSS and JavaScript for the app, [Tailwind CSS](https://tailwindcss.com) (CDN), the Instrument Serif, Poiret One and Outfit fonts (embedded, SIL Open Font License), inline SVG with feTurbulence filters for the watercolor art, [Three.js](https://threejs.org) r128 for the 3D view, the Canvas API for the sketchpad, photo processing, graph and flight view, MediaRecorder for flight video, and the Web Audio and Speech Synthesis APIs for sound. The `backend.py` prototype uses Python, OpenCV and NumPy.

## Files

- `index.html`: the whole app, including the landing page, the watercolor art and Pip
- `backend.py`: standalone OpenCV version of the sketch and photo analysis (not used by the app)
- `README.md`: this file
- `fonts-licenses/`: licenses for the embedded Instrument Serif, Poiret One and Outfit fonts
