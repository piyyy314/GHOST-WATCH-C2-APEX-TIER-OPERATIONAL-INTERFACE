# ⟐ GHOST-WATCH // APEX INTERFACE

**TACTICAL VISUALIZATION · SYNTHETIC TELEMETRY · SECURITY-LAB SIMULATION**

[![CI](https://github.com/piyyy314/GHOST-WATCH-C2-APEX-TIER-OPERATIONAL-INTERFACE/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/piyyy314/GHOST-WATCH-C2-APEX-TIER-OPERATIONAL-INTERFACE/actions/workflows/ci.yml)
[![GitHub Pages](https://github.com/piyyy314/GHOST-WATCH-C2-APEX-TIER-OPERATIONAL-INTERFACE/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/piyyy314/GHOST-WATCH-C2-APEX-TIER-OPERATIONAL-INTERFACE/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-16a34a.svg?style=for-the-badge)](LICENSE)
[![Node.js 20 / 22](https://img.shields.io/badge/Node.js-20%20%7C%2022-339933.svg?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)
[![React 19](https://img.shields.io/badge/React-19-61dafb.svg?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite 6](https://img.shields.io/badge/Vite-6-646cff.svg?style=for-the-badge&logo=vite)](https://vite.dev/)
[![TypeScript 5.8](https://img.shields.io/badge/TypeScript-5.8-3178c6.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Simulation only](https://img.shields.io/badge/telemetry-simulation--only-lightgrey.svg?style=for-the-badge)](#important-implementation-limitations)

*A static React/Vite front-end for exploring defensive telemetry concepts, cyber-lab visualizations, and post-quantum security demonstrations.*

**Scope boundary:** GitHub Pages serves a static frontend only. Hardware, RF, AI, ledger, and command-and-control scenarios are demonstrations unless separately connected to verified services and equipment. This is not an operational defense, command system, or weapons-control platform.

[Open the GitHub Pages site](https://piyyy314.github.io/GHOST-WATCH-C2-APEX-TIER-OPERATIONAL-INTERFACE/)

---

## Clone the repository

```bash
git clone https://github.com/piyyy314/GHOST-WATCH-C2-APEX-TIER-OPERATIONAL-INTERFACE.git
cd GHOST-WATCH-C2-APEX-TIER-OPERATIONAL-INTERFACE
npm install
```

## Run locally

- Node.js 20 or later
- npm

```bash
npm run dev
npm run build
npm run preview
```

## Current scope

The application demonstrates:
- A cyber operations dashboard and navigation layout.
- Simulated 313-BIND receipt and ledger presentation.
- Demo cryptographic/quantum security status panels.
- Synthetic telemetry and threat visualization.
- UI concepts for LoRa/915 MHz mesh, IPFS anchoring, and AI-assisted analysis.

## Important implementation limitations

The current source code does **not** implement the cryptographic, hardware, or AI capabilities implied by the original product copy:

- `src/lib/temporal_binder.ts` uses `Math.random()` to create SHA3-looking strings, SLH-DSA-looking signature strings, and IPFS-looking CIDs. These are not SHA3-512 digests, SLH-DSA signatures, or IPFS content identifiers.
- `verifyKeyIntegrity()` currently returns `verified: true` and a `PASS` proof trail unconditionally. This is a UI simulation, not cryptographic verification.
- The system-health UI generates CPU/RAM/disk values with random numbers; these are not measured host telemetry.
- The repository contains no demonstrated LoRa radio adapter or live 915 MHz mesh integration.
- A source search found no Google Gen AI SDK call or `generateContent` implementation. The `GEMINI_API_KEY` example is not proof that Gemini is integrated.
- The current code does not establish FIPS 203/204/205 validation, a verified 313-BIND ledger, a real IPFS anchor, or an independently verified zero-gap state.

Do not use any generated receipt, hash, signature, CID, telemetry value, compliance label, or status badge as security evidence, audit evidence, incident-response data, or a production control.

## Requirements for future real integrations

Before restoring any “verified”, “live”, “FIPS-compliant”, “IPFS-anchored”, “SLH-DSA”, or “LoRa-connected” claim, implement and independently test:
- A reviewed cryptographic library and real key custody.
- Actual digest/signature verification with negative test cases.
- A real IPFS client and CID verification.
- Authenticated hardware/service adapters with source identity and freshness.
- A server-side Gemini route with authentication, request limits, rate limits, and secret isolation.
- Provenance fields that distinguish `measured`, `imported`, `simulated`, and `unavailable`.

## Validation

The current workflow validates the front-end build. It does not establish real cryptographic correctness, hardware connectivity, AI integration, or production readiness.

## License

MIT — see [LICENSE](LICENSE).
