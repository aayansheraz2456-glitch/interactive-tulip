# Interactive Flower

A web recreation of the TouchDesigner "Interactive Flower" concept — three
L-system bouquets that grow, sway and bloom in response to your hand or your
smile, tracked through the webcam with **MediaPipe**.

## How it works

- **L-system** — each plant comes from the grammar
  `A -> F[+B][B][-B]`, `B -> F[+T][-T]`, `T -> FC`, expanded 3 times. The
  sentence is parsed once into a branch tree and drawn with turtle graphics
  on a `<canvas>`; every `C` is a blossom tip. Plants grow depth by depth
  over ~14 seconds, and each of the three plants gets its own deterministic
  jitter seed so no two look alike.
- **Three layered plants** — a yellow bouquet rising from below, a red one
  hanging from the top, and a blue one reaching in from the left. Back
  layers render smaller and dimmer for a depth-of-field feel.
- **Look** — a natural palette (cream-gold, coral, lavender) with film
  grain, one consistent light direction baked into every sprite, and
  glassmorphism UI panels with live Grow / Bloom / Smile readouts.
- **Realism** — flowers open petal-by-petal from sepaled buds across 7
  pre-rendered bloom stages instead of scaling; stems taper, curve, and
  sway on damped angular springs driven by gusty layered wind; serrated
  leaves with veins alternate along the arms; the back plant is blurred
  for depth of field; petals shed while the bloom closes, tumble in the
  air, and settle on the ground. A relaxation solver keeps flowers from
  overlapping each other, the UI panels, and the screen edges.
- **Hand & face tracking** — click *Enable Hand Tracking* to load MediaPipe's
  HandLandmarker and FaceLandmarker (from CDN, runs fully in the browser):
  - Move your hand **left / right** → wind blows through the plants
  - **Pinch** thumb and index finger, or **smile** → flowers bloom / close
- **Fallbacks** — mouse X/Y controls wind/bloom on desktop; on touch devices
  drag a finger (X = wind, Y = bloom) or tilt the phone for wind.
- Respects `prefers-reduced-motion` by damping the ambient sway.

## Run it

It is a single static file — no build step, no dependencies to install.

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

Note: hand/face tracking needs camera permission, which browsers only grant
on `localhost` or HTTPS (fine for shared hosting).
