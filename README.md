# ZK Mixer — Tornado Cash Educational Simulator

A fully client-side, single-file educational simulator of Tornado Cash built for a university Blockchain assignment (Questions 1 & 2).

It demonstrates the core privacy primitives — **SHA-256 commitments, Merkle Trees, Zero-Knowledge Proofs and Nullifiers** — entirely in the browser, with no servers, no paid APIs and no installs.

## How to run

1. Download / unzip the folder.
2. Double-click **`index.html`** (or open it in any modern browser: Chrome, Edge, Firefox, Safari).
3. That's it. State is persisted in `localStorage`; click **Reset** in the header to start fresh.

> No build step. No `npm install`. Tailwind & fonts load from CDN.

## Demo script for the professor (≈ 3 minutes)

1. **Home** — read the 4-step explanation panel.
2. **Deposit tab** — click `🎲` twice to auto-generate a secret + nullifier, then **Deposit 1 ETH (simulated)**. Click **Copy withdrawal note**. Add `+ Seed 8 fake deposits` to enlarge the anonymity set.
3. **Merkle tab** — pick your leaf in the dropdown, click **Generate Merkle Proof**. The tree highlights your leaf (cyan), the path (mint) and the sibling hashes (violet). The JSON proof is shown and verified live.
4. **Withdraw tab** — paste the same secret + nullifier, click **Generate ZK Proof** → **Verify & Withdraw**. Watch the step-by-step verifier log and the confetti. Then click **Try double-spend** to see the nullifier reject the replay.
5. **ZKP Demo tab** — set a 4-digit PIN, run 80 rounds as honest vs cheating prover. Honest = 100%, cheater ≈ 50% per round → 2⁻⁸⁰ overall.
6. **Docs tab** — assignment coverage table + side-by-side comparison with the real Tornado Cash protocol.

## Assignment coverage

| Requirement | Where |
|---|---|
| Q1.a — Commitments / mixing pool | Deposit tab (Web Crypto SHA-256) |
| Q1.b — Merkle Tree + proof | Merkle tab (interactive SVG, JSON proof, live verify) |
| Q1.c — ZK withdrawal & verifier | Withdraw tab (proof artifact + verifier log) |
| Q1.d — Nullifiers / double-spend | Withdraw tab → "Try double-spend" |
| Q1.e — Anonymity-set & linkage discussion | Home + Withdraw bottom card |
| Q2 — Color-Blind-Friend ZKP | ZKP Demo tab (n rounds, success-rate stats, 1-page explanation) |

## Bonus features

- Dark / light theme toggle
- Persistence with `localStorage` + Reset button
- Copy-to-clipboard for every hash, proof and withdrawal note
- Animated SVG Merkle tree with leaf / path / sibling highlighting
- Confetti on successful withdrawal
- Demo console with timestamped logs
- Attack simulation (double-spend replay) showing why nullifiers work
- Fully responsive (mobile-friendly)
- Real cryptography (`window.crypto.subtle` SHA-256), no `Math.random` shortcuts for hashing
- Pure vanilla JS, no build chain, no dependencies beyond Tailwind CDN

## Tech notes

- `sha256(secret ‖ nullifier)` produces the deposit commitment.
- `nullifierHash = SHA256("NH" ‖ nullifier)` is revealed at withdrawal; the secret never leaves the prover.
- Merkle tree uses pair-wise SHA-256, duplicating the last node when a level has odd length (Bitcoin/IMT convention).
- The "proof" exposes its witness for educational clarity — a real Tornado Cash uses a Groth16 zk-SNARK so the witness stays hidden.

## File structure

```
tornado-zkp/
├─ index.html   # the entire app (HTML + Tailwind + vanilla JS)
└─ README.md    # this file
```

Educational use only. Not affiliated with the Tornado Cash protocol.
