# Chess experience verification — 27 November 2026

- Production frontend build, application and Worker TypeScript checks, ESLint, and all 18 Vitest tests pass.
- The six new Chromium scenarios pass: guest/account palette merge, account learning progress, tap/drag and special moves, all 16 boards and eight piece collections, custom colors and responsive widths from 320 to 1920, six legal lessons, and real two-player chat with reconnect, idempotency, privacy, reporting, spoofing rejection and flood limits.
- All 19 local browser scenarios passed across the full run (18 passed) and a targeted matchmaking rerun (three consecutive passes). The full run exposed an early-click connection race; Find a match now stays disabled until its WebSocket is connected. Coverage includes clock alarms, exactly-once ratings, R2 privacy, recovery/session revocation, all Stockfish bots, and real Anvil escrow settlement.
- Native drag handling is retained. The drag test now centers its source square before pressing, so the sticky navigation cannot intercept it on a short viewport.
- Updated desktop game, mobile chat, Board Studio and learning screenshots were visually inspected. Mobile clock summaries now round minutes and seconds consistently.
- Staging packaging dry-run passes with the existing staging D1, R2 and Durable Object bindings. Development secrets are excluded.
- Remote migration `0002_experience.sql` applied successfully. Staging deployed on 27 November as version `78576136-7ed2-4ac8-98c0-a9893246a992` at https://chainmate-staging.chainmate.workers.dev.
- Hosted Chromium verification: **14 passed (2.6m)** against the deployed HTTPS site. Includes all six experience scenarios, matchmaking, D1/R2 profile privacy and reload, mobile/reduced-motion navigation, all three Stockfish bots, and two-player synchronization/reconnect/resignation/replay. A read-only backend review found no material authorization or privacy regression in chat, reports, account cleanup or retention.

# Verification — 26 November 2026

## Cloudflare implementation

- Frontend production build, application and Worker TypeScript checks, and ESLint passed.
- 15 Vitest tests and 21 Solidity tests passed.
- All 13 Cloudflare Chromium scenarios passed across the full run (12 passed) and a focused rerun of the profile suite (2 passed). The profile assertion was fixed to wait for avatar decoding rather than reading naturalWidth immediately after reload.
- Coverage includes D1 profiles/settings, R2 JPEG upload and private media, verification/reset/session revocation/account deletion, illegal and duplicate moves, exactly-once ratings, idle clock alarms, matchmaking, reconnect/replay, real Stockfish, and actual Anvil escrow settlement. Confirmed event indexing and repeated indexing without duplicates passed.
- Worker deployment dry-run and local D1 migrations passed. Local Cloudflare runtime: http://127.0.0.1:8787.
- Mobile metallic board and wallet screenshots were visually inspected.
- The latest production dependency audit reports one high advisory in transitive Zod 3 dependencies introduced by WalletConnect. The application's Zod 4 is patched; a Zod 4-only override does not resolve the older third-party dependency. Do not describe the current dependency audit as clean.
- Staging deployed to https://chainmate-staging.chainmate.workers.dev with remote D1, R2 and Durable Objects. HTTPS health returns 200. Initial TLS propagation failures resolved without bypassing certificate validation. Email provider delivery, public-testnet contracts, WalletConnect relay, real browser extensions and Mainnet balances remain externally unverified.
- Hosted Chromium run: **7 passed (1.1m)** against the HTTPS staging URL, covering profile/settings reload, private R2 avatar upload, homepage/mobile/reduced-motion behavior, all three Stockfish bots, and two registered players creating a challenge, exchanging moves, reconnecting, resigning and replaying.

## Earlier redesign verification (25 November)

## Executed checks

- `pnpm build`: passed TypeScript and Vite production build.
- `pnpm lint`: passed.
- `pnpm test`: 15 passing game-rule and API tests, including persistent database/auth/game behavior.
- `pnpm contracts:test`: 18 passing Solidity tests, including fuzz cases, fee-token rejection and reentrancy protection.
- `pnpm test:e2e`: **7 passed (1.4m)**. Covers actual Stockfish replies, illegal-move rejection, resignation/rematch, two-session synchronization, reconnect and replay; local escrow funding and settlement; interactive homepage moves, mode selection, mobile navigation and reduced motion.
- `pnpm audit --prod`: no known vulnerabilities reported at execution time.
- `node scripts/visual-review.mjs`: captured homepage at 320, 390, 768, 1024, 1440 and 1920 CSS pixels; product screens at 390 and 1440. No horizontal overflow or browser page exceptions reported.

## Visual review

Screenshots are in `.local/review/` (ignored local artifacts). Desktop and mobile homepage, bot selection, actual chess board, sign-in, Arena, profile and wallet dialog were visually inspected. The redesign uses original generated chrome/pearl sculptures, oversized Manrope typography, restrained glass controls and pearl gallery sections. Small-screen board controls retain a typed-move alternative. Refined word spacing and the move-history empty state after inspection. Read-only session checks no longer consume the authentication-attempt allowance; rate limits return a readable JSON error.

## Boundaries

Browser coverage is Chromium, not a cross-browser certification. Wallet automation uses local test adapters, not a real extension; there is no mainnet or public testnet deployment. Solidity tests are not an independent audit. Screenshot review is not a formal accessibility audit. Optional tournaments, badge minting and advanced analysis remain explicitly unavailable. See GAME_ENGINE.md and THREAT_MODEL.md for rule and production-operation limitations.

The Vite build reports a dependency's `node:worker_threads` module externalized for the browser; build succeeds and exercised wallet flows pass. The app uses the EVM paths, not that dependency's worker feature.

