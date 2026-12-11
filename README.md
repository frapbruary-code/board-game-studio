# Board Game Studio — Go AI handoff update

## What changed
- Chess remains in this app.
- When **Play with AI** is selected, tapping **Go · KataGo** opens Web KaTrain, a browser-based Go study/play app that runs KataGo neural-network inference locally in a Web Worker.
- When **2 players** is selected, the original local Go board remains available for pass-and-play.
- This is an explicit handoff to the maintained Web KaTrain app, not a claim that KataGo has been bundled into this repository.

## Use the stronger KataGo model
The Web KaTrain live app initially bundles a tiny test model (~3.6 MB), which is for smoke testing and casual UI work, not strong play. For stronger play:
1. Open https://sir-teo.github.io/web-katrain/
2. Open Settings.
3. Open Network.
4. Select **Strong** (approximately 49 MB) rather than the bundled test network.
5. In Settings → AI, increase the AI move budget if the phone can handle the extra compute.
6. If the phone becomes hot or slow, choose Balanced or reduce the move budget.

Web KaTrain uses TensorFlow.js with WebGPU where available and falls back to WASM/CPU. Performance depends on the phone/browser. The Strong model is a substantial download and may use significant memory/battery.

## Upstream project and license
Web KaTrain: https://github.com/Sir-Teo/web-katrain
Live app: https://sir-teo.github.io/web-katrain/
The upstream repository declares an MIT license. This project links to its hosted app; it does not copy its source code.

## Deploy
Upload the updated `app.js`, `index.html`, and this `README.md` to the root of this GitHub repository, replacing the existing files, then commit to `main`. Vercel should automatically deploy the new commit.
