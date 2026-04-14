![Flippin' Bird](docs/assets/flippin-bird-banner.png)

# Flippin' Bird

A Flappy Bird clone you control by flipping off your webcam.

Built with vanilla HTML5 Canvas and [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) for real-time gesture detection. No build step, no dependencies to install — just open `index.html`.

## How to play

**Standard controls** — Space, click, or tap to flap.

**Gesture control** — Point your middle finger at the webcam to flap. The camera overlay appears in the top-right corner. MediaPipe tracks your hand landmarks in real time; when the middle finger is extended and all others are curled, the bird flaps.

## Running locally

Because the game loads assets via relative paths and the gesture model via CDN, you need a local server (browsers block `file://` fetches):

```bash
npx serve .
# or
python3 -m http.server
```

Then open `http://localhost:3000` (or whatever port your server uses).

## Stack

- HTML5 Canvas for rendering
- [MediaPipe Tasks Vision](https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest) for hand landmark detection
- No framework, no bundler
