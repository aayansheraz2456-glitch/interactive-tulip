# Interactive Tulip

A lively cartoon tulip — one plant, centered on screen, in a flat
outlined style — that grows, sways and blooms in response to your hand
or your smile, tracked through the webcam with **MediaPipe**.

## How it works

- **The tulip** — three curved black stems from one base, each topped
  with a classic cartoon tulip head (two pointed side petals, a creased
  front petal, bold outlines), plus two-tone green base leaves. All
  drawn procedurally on a `<canvas>` — no images.
- **Lively animation** — the plant grows in over ~8 seconds with the
  heads popping in on a bounce; stems sway on damped springs driven by
  gusty wind; heads breathe with a subtle squash-and-stretch; tulip cups
  open and close petal-by-petal with the bloom control; petals shed
  while closing, tumble down, and settle on the ground; leaves stretch
  with the bloom.
- **Hand & face tracking** — click *Enable Hand Tracking* to load
  MediaPipe's HandLandmarker and FaceLandmarker (from CDN, runs fully
  in the browser):
  - Move your hand **left / right** → wind sways the tulip
  - **Pinch** thumb and index finger, or **smile** → the cups open / close
- **Fallbacks** — mouse X/Y controls wind/bloom on desktop; on touch
  devices drag a finger (X = wind, Y = bloom) or tilt the phone for wind.
- Glassmorphism UI (light pastel theme) with live Grow / Bloom / Smile
  readouts. Respects `prefers-reduced-motion` by damping the sway.

## Run it

It is a single static file — no build step, no dependencies to install.

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

Note: hand/face tracking needs camera permission, which browsers only
grant on `localhost` or HTTPS (fine for shared hosting).
