# Aroma WebAR

A lightweight WebAR prototype for previewing and placing a 3D model in the real world. It uses Three.js and WebXR hit testing where supported, with a browser-based 3D preview and an Apple AR Quick Look option as the fallback.

**Live demo:** [aroma-ar-prototype.vercel.app](https://aroma-ar-prototype.vercel.app/)

## Features

- Detects WebXR immersive AR and hit-test support before starting the AR experience.
- Shows a reticle when a surface is detected; tap to place or reposition the model.
- Rotates the placed model smoothly over time.
- Provides an interactive 3D preview when WebXR is unavailable.
- Configures Apple AR Quick Look through `<model-viewer>` for compatible iOS browsers.
- Displays status messages for model loading, surface detection, and unsupported browsers.

## Try it

The project is static and has no build step or package installation.

1. Clone the repository and open a terminal in the project folder.
2. Start a local web server:

   ```sh
   python -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in a browser.

WebXR requires a secure context. `localhost` is treated as secure for local testing, but testing from a phone or sharing the experience requires deployment to an HTTPS host.

## Device support and test status

| Environment | Experience | Status |
| --- | --- | --- |
| Android browser with WebXR immersive AR and hit testing | Surface placement using Three.js | Tested by the project author |
| Desktop browser without WebXR AR | Interactive 3D model preview | Checked in a local desktop browser |
| iPhone/iPad browser with AR Quick Look | Opens the model in Apple AR Quick Look | Configured, but not verified on a physical iPhone or iPad |

Actual WebXR availability depends on the browser, device, permissions, and secure hosting. The Quick Look path should be confirmed on an iPhone or iPad before describing it as device-tested.

## How it works

1. `app.js` checks for a secure context, WebXR immersive AR support, and hit-test support.
2. On compatible browsers, Three.js loads `model.glb`, starts the AR session, and updates the reticle from hit-test results.
3. Selecting a detected surface places the model; selecting another detected surface moves it.
4. If WebXR is unavailable, the page loads `<model-viewer>` for 3D preview and offers Quick Look where the browser supports it.

## Project files

- `index.html` — AR status UI and fallback 3D viewer.
- `app.js` — WebXR support checks, model loading, hit testing, placement, and fallback handling.
- `style.css` — AR overlay and responsive fallback styling.
- `model.glb` — 3D model used by both experiences.

## Dependencies

Dependencies are loaded from CDNs at runtime; there is no local package manifest:

- Three.js `0.160.0`, including `GLTFLoader`, `DRACOLoader`, and `ARButton` from esm.sh.
- `<model-viewer>` `4.0.0` from Google Hosted Libraries for the fallback experience.
- Draco decoder files from Google Static Content when needed by the GLB model.

An internet connection is required to load these dependencies and any external model decoders.

## Known limitations

- iOS Quick Look has not yet been verified on physical Apple hardware.
- WebXR hit testing is not available in all browsers and requires HTTPS outside localhost.
- External CDN dependencies mean the app depends on third-party availability and network access.
- The project currently has no automated test suite or build pipeline.
