# Board Game Studio — KataGo launch fix

## Files
Replace these four files at the repository root:
- `app.js`
- `index.html`
- `style.css`
- `sw.js`

## Why this change
The previous build attempted to display Web KaTrain inside a cross-origin iframe. It worked as a top-level page but rendered as a blank panel inside Board Game Studio. A destination site can block framing through `X-Frame-Options` or the CSP `frame-ancestors` directive; the parent app cannot override those response headers.

## What changed
- Removes the blank iframe and replaces it with a clear Web KaTrain launch panel.
- Opens `https://sir-teo.github.io/web-katrain/` in a separate tab so the existing Web KaTrain application, KataGo engine, and browser-stored Strong model remain in their own origin.
- Keeps Board Game Studio open in its original tab.
- Hides Board Game Studio's Go undo/new-game controls while using the external Go workspace because those controls cannot control a separate application.
- Keeps Chess/Stockfish and local Go 2-player mode unchanged.
- Bumps the service-worker cache name to `bgs-v4-katago-launch`.

## Apply
1. Open https://github.com/frapbruary-code/board-game-studio
2. Replace the four files listed above at the repository root.
3. Commit to `main`.
4. Confirm the new Vercel Production deployment reaches **Ready**.

## Important
This is a reliable launch integration, not a native KataGo engine embedded into Board Game Studio. Web KaTrain runs as its own full-page application. The patch does not bundle or redownload the Strong model.

## Technical reference
MDN: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options
