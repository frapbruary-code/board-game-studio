# Board Game Studio — KataGo workspace patch

## Files in this patch
Replace these five files in the root of `frapbruary-code/board-game-studio`:
- `app.js`
- `index.html`
- `style.css`
- `sw.js`
- `README.md`

## What this patch changes
- Keeps the existing Chess board and Stockfish worker flow.
- In Go + Play with AI mode, embeds the hosted Web KaTrain KataGo app inside Board Game Studio instead of redirecting the whole page.
- In Go + 2 players mode, retains the existing local Go board.
- Makes it explicit that the local Go board is pass-and-play; it is not presented as KataGo.
- Updates the service-worker cache name so clients fetch the new app files.

## Commit
1. Open the GitHub repository: https://github.com/frapbruary-code/board-game-studio
2. Upload/replace the five files at the repository root.
3. Commit the changes to `main`.
4. Vercel is already linked to this repository and should start a deployment from the new commit. Check the Vercel deployment status before treating it as live.

## Important KataGo model note
The embedded Go workspace runs at the Web KaTrain origin (`https://sir-teo.github.io/web-katrain/`). Browser storage isolation/partitioning can prevent an embedded frame from seeing the same cached Strong network as a top-level visit. If Strong is not available inside the embedded view, use the **เปิด Go workspace เต็มหน้า** link and select/confirm Strong there. The patch does not copy or bundle KataGo's model into Board Game Studio.

Upstream Web KaTrain: https://github.com/Sir-Teo/web-katrain/
