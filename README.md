# Board Game Studio

Mobile-first Chess and Go PWA.

## Deploy to Vercel
Import this repository, select Framework Preset **Other**, leave Build Command blank, set Output Directory to `.` and deploy.

## Important engine notes
Chess uses chess.js for legal move validation and attempts to load Stockfish 16 single-threaded WASM from jsDelivr. If the remote engine is unavailable, a basic legal-move fallback is used. Go includes basic capture/liberty/ko handling and a heuristic AI; it is not KataGo or tournament-strength. Go scoring is approximate. The app shell is cached for offline reopening; external chess dependencies may need internet on first use.
