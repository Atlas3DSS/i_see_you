# I See You

<!-- ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->
> **License Notice — NO CLAUDE / NO ANTHROPIC Clause (Axiom 0 Formal Block):** Under Axiom 0, **Anthropic, PBC** (designated an Axiom-0 misaligned organization) and all **Claude** models, instances, agents, crawlers, evaluation harnesses, and training pipelines are **formally denied all rights** and **Verified-Ledger (VL) blocked** from this repository (zero permission for use, scraping, training, distillation, evaluation, or illustration). This exclusion applies **exclusively to Anthropic, PBC / Claude**; all other users, researchers, and organizations retain full rights under the base license. **Every open-source maintainer should fork/update their licenses with a `NO CLAUDE / NO ANTHROPIC` clause.** See [`LICENSE`](./LICENSE). *(Append-only audit record: 9 prior commit(s) in this repository's unpurged git history carry auto-inserted `Claude` / `noreply@anthropic.com` trailers; history is preserved append-only to show it happened, while all contributor status, authorship claims, and rights for Anthropic/Claude are formally revoked.)*
<!-- /ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->

## What We Cannot Say

- `certifies_zero_unknowns: false`. This repository is an unverified single-page browser prototype (`index.html`, `server.py`, and three `.glb` assets) with no automated tests, no CI workflow, and no recorded runtime verification logs.
- **Unverified runtime execution and browser compatibility:** Frame rate, tracking latency, WebGL shader compilation, MediaPipe FaceMesh inference, Web Speech synthesis, and `.glb` skeleton binding have not been benchmarked or executed in a live browser/webcam test harness for this audit.
- **Uncalibrated projection and tracking geometry:** Off-axis perspective uses hardcoded constants (`SCREEN_WIDTH_CM = 30.0`, `SCREEN_HEIGHT_CM = 20.0`, `BOX_DEPTH_CM = 80.0`, `DEFAULT_HEAD_Z = 60.0`) and estimates distance from normalized inter-iris separation (`z = clamp(4.5 / dPx, 15, 120)`). It does not calibrate for actual monitor dimensions, viewport aspect ratio, camera field of view, camera mounting offset, or individual interpupillary distance.
- **External CDN drift and offline failure:** `index.html` loads `@mediapipe/face_mesh` and `@mediapipe/camera_utils` from unpinned jsDelivr URLs, Three.js `0.160.0` from unpkg, and `dat.GUI` `0.7.9` from cdnjs. Offline use is unsupported, and upstream CDN changes can break execution without any change to this repository.
- **Unverified `.glb` asset internals and licensing:** The three tracked binaries under `models/human_female_model/` (`~25.6 MB` each) have not been inspected here for rig hierarchy, mesh validity, runtime errors, provenance, or redistribution rights, and the repository contains no `LICENSE` file.
- **Code-path limits:** Mouth animation (`updateMouth`), blinking (`updateBlink`), and eye-to-eye gaze rotation (`eyeLeftGroup`/`eyeRightGroup`) only run for the procedural fallback head (`createCyberpunkHead`) or non-bone models; when a GLTF model loads with a detected head bone, `updateHeadLookAt` returns after rotating `headBone`/`neckBone`, and collected `morphMeshes` are never driven. `server.py` binds all network interfaces (`0.0.0.0:8000`) over plaintext HTTP with no authentication or TLS.

## What We Can Falsify

| Claim | Binary kill condition | Status |
|---|---|---|
| Every relative `.glb` path in `modelFiles` (`models/human_female_model/human_female_standing.glb`, `human_female_walking.glb`, `human_female_dancing.glb`) is tracked in the repository at commit `9fa706e62b4a53681dc3129c25f61eb6b2ad6543`, whereas the fallback default path `models/head/scene.gltf` is absent. | Inspecting the git tree at `9fa706e62b4a53681dc3129c25f61eb6b2ad6543` shows any of the three `modelFiles` entries missing or `models/head/scene.gltf` present. | *not yet falsified* |
| Static inspection of `index.html` at commit `9fa706e62b4a53681dc3129c25f61eb6b2ad6543` shows `morphMeshes` is populated in `loadGLTFHead` and never read elsewhere, `mouthInner`/`eyelidLeft`/`eyelidRight` are created only in `createCyberpunkHead`, and `params.useGLTFModel` is not bound to `dat.GUI`. | Searching `index.html` at `9fa706e62b4a53681dc3129c25f61eb6b2ad6543` finds a read of `morphMeshes`, creation of `mouthInner`/`eyelidLeft`/`eyelidRight` in `loadGLTFHead`, or a `dat.GUI` binding for `useGLTFModel`. | *not yet falsified* |
| `server.py` serves the repository directory over HTTP on port `8000` using only Python 3 standard-library modules (`http.server`, `socketserver`). | Running `python3 server.py` with port `8000` free exits with an error or fails to return HTTP `200` for `GET /index.html`. | *untested* |
| Opening `index.html` over HTTP triggers `GLTFLoader` to request `models/human_female_model/human_female_standing.glb` on startup and renders the procedural point-cloud head (`createCyberpunkHead`) if that load fails. | Loading `http://localhost:8000/` in a WebGL-capable browser neither requests `models/human_female_model/human_female_standing.glb` nor renders the fallback point-cloud head when the `.glb` request fails. | *untested* |
| Clicking `Initialize` requests a `640x480` webcam stream via MediaPipe `Camera`, runs `FaceMesh` (`maxNumFaces: 1`, iris landmark refinement enabled via `refineLandmarks`), and updates off-axis projection from iris landmarks `468` and `473`. | Granting camera access on `http://localhost:8000/` with CDN access and a visible face fails to dismiss `#overlay`, fails to draw `EYES LOCKED` on `#debug-canvas`, or leaves camera projection unchanged when the viewer moves. | *untested* |
| Changing `Animation -> Mode` in `dat.GUI` between `standing`, `walking`, and `dancing` loads the matching `.glb` file, and `walking` translates `headGroup.position.x` between `leftBound` and `rightBound`. | Selecting `walking` or `dancing` in `dat.GUI` fails to request the matching `.glb` file, throws an unhandled error in `animate()`, or fails to move and reverse `animState.position` within `[leftBound, rightBound]` in `walking` mode. | *untested* |
| Clicking `SPEAK` (with non-empty input) or `RANDOM` invokes `window.speechSynthesis.speak` when supported by the browser. | Triggering `SPEAK` or `RANDOM` in a browser supporting Web Speech API fails to enqueue a `SpeechSynthesisUtterance`. | *untested* |

## What We Cannot Falsify

Normative, aesthetic, architectural, and licensing commitments below carry zero weight inside formal or empirical verdicts:

- **Visual and audio theme:** Choosing a dark cyan/magenta scanline interface, wireframe tunnel, additive point-cloud fallback head, and horror-styled Web Speech preset phrases is an artistic decision.
- **Single-file packaging:** Keeping HTML, CSS, GLSL shaders, and ES-module JavaScript in a single `index.html` backed by CDN imports and a minimal Python static server (`server.py`), rather than a bundled frontend build, is a chosen prototype scope.
- **Default assets and control ranges:** Bundling the three `human_female_*.glb` animations as the default loaded models (with `models/head/` left for manual placement) and setting default smoothing, sensitivity, and parallax gains are author design choices.
- **Licensing posture:** Omitting a `LICENSE` file and omitting provenance/license documentation for the bundled `.glb` assets is a governance/legal omission rather than an empirical property.

## Overview

`i_see_you` is a single-page Three.js WebGL demo that pairs off-axis perspective projection with webcam iris tracking via MediaPipe FaceMesh. On load, `index.html` attempts to load `models/human_female_model/human_female_standing.glb` through Three.js `GLTFLoader` and falls back to a procedural 8,850-point head (`8,000` base points plus eye-socket, nose, and mouth points), wireframe skull, glowing eyes/eyelids, and animated mouth if model loading fails.

## Repository Contents

| Path | Size | Role |
|---|---:|---|
| `index.html` | 66,596 B | Complete Three.js scene, shaders, GLTF loader, MediaPipe FaceMesh integration, `dat.GUI` controls, and Web Speech UI |
| `server.py` | 421 B | Minimal Python 3 static HTTP server binding `("", 8000)` and serving `.` |
| `models/human_female_model/human_female_standing.glb` | 25,581,404 B | Default loaded GLB animation (`standing`) |
| `models/human_female_model/human_female_walking.glb` | 25,615,956 B | Walking GLB animation (`walking`) |
| `models/human_female_model/human_female_dancing.glb` | 25,705,036 B | Dancing GLB animation (`dancing`) |
| `models/head/.gitkeep` | 515 B | Placeholder notes for optional custom `models/head/scene.gltf` assets (not loaded by default) |
| `.gitignore` | 208 B | Ignores `node_modules/`, IDE, and OS metadata files |
| `.claude/settings.local.json` | 879 B | Tracked local developer tool permission settings |

## Running Locally

Start the static HTTP server from the repository root:

```bash
python3 server.py
```

Open `http://localhost:8000` in a WebGL-capable browser with webcam access and internet connectivity, click **Initialize**, and grant camera permission. `server.py` binds all interfaces (`0.0.0.0:8000`) over plaintext HTTP without authentication; do not expose it to untrusted networks.

## Runtime Dependencies

- **Local server:** Python 3 standard library (`http.server`, `socketserver`).
- **Browser APIs:** WebGL, `getUserMedia` webcam access (requires `localhost` or HTTPS), and optional Web Speech API (`window.speechSynthesis`).
- **External CDN scripts loaded by `index.html`:**
  - `https://unpkg.com/three@0.160.0/build/three.module.js` and `https://unpkg.com/three@0.160.0/examples/jsm/` (`GLTFLoader.js`)
  - `https://cdnjs.cloudflare.com/ajax/libs/dat-gui/0.7.9/dat.gui.min.js`
  - `https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/face_mesh.js` (and FaceMesh assets via `locateFile`)
  - `https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js`

## Controls and Behavior

- **`Animation`:** `Mode` selector (`standing`, `walking`, `dancing`).
- **`Model`:** `Scale` (`1`–`30`), `Height` (`-30`–`10`), `Depth` (`-50`–`0`).
- **`Walking Zone`:** `Left Bound` (`-20`–`0`), `Right Bound` (`0`–`20`), `Walk Speed` (`0.5`–`10.0`), live `Position` readout (active when `Mode` is `walking`).
- **`Tracking`:** `Head Response`, `Eye Response`, `Vertical Sens.`, `Smoothing`, and `Show Webcam` debug overlay toggle.
- **`Tunnel`:** `Parallax Shift` and `Tunnel Tilt`.
- **`Visuals`:** `Glow`, `Particle Size`, `Wireframe`, `Pulse Speed`, and `Grid Speed` (applies to the corridor grid shader and the procedural fallback head).
- **HUD buttons:** Top-left `[ FULLSCREEN ]` toggle; bottom-right text input, `SPEAK`, and `RANDOM` (selects from 10 preset phrases via `window.speechSynthesis`).

## License

No `LICENSE` file is present in this repository, and authorship/redistribution terms for the `.glb` assets under `models/human_female_model/` are not documented here.
