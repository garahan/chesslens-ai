# ChessLens AI

Live at [chesslens-ai.vercel.app](https://chesslens-ai.vercel.app)

I built ChessLens to make checking a chess position on my phone quick and painless. Pick a screenshot, fix any square the scanner missed, and let Stockfish walk through the best continuation.

Duolingo Chess is the default scanner since that is what I test against most. If your screenshot comes from another app or site, switch to **General** in the scan details.

## How to use it

1. Tap **Choose image** or open the camera.
2. Check the detected board and tap any square if a piece needs adjusting.
3. Confirm whose turn it is and tap **Analyze**.

If a screenshot is cropped or shifted, use **Adjust board crop**. You can also set up a position manually or paste a FEN directly.

## What's inside

- Phone-friendly board and controls designed for one-handed use.
- On-device Stockfish analysis with depth controls or open-ended (`∞`) search.
- Calibrated Duolingo board detection plus a browser-side ONNX fallback for general chessboards.
- Six preset themes (Classic Club, Midnight, Matcha, Royal, Ocean, Sunset), plus mix-and-match boards, piece sets, and finishes.
- Subtle sound effects for moves, captures, checks, and scans (mutable from the top bar).
- Offline scanning and analysis with positions saved locally on your device.

## Running locally

```bash
npm install
npm run dev
```

Build and run tests:

```bash
npm run build
npm test
```

## Stack

React, TypeScript, Vite, Stockfish WASM, ONNX Runtime Web, and Vercel.
