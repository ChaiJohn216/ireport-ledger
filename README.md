# iReport Append-Only Public Ledger

- **Chain ID**: `ireport-mainnet-v1`
- **Genesis Hash (SHA-256)**: `a323b4c75cb7ee1f752d59f1b25da0cbcfc545b6be98efb5dfa447e46cccee8f`
- **App Source Code**: https://github.com/ChaiJohn216/ireport

This repository is the single source of truth for **iReport**, an append-only, tamper-evident geek credibility forum.
Every report, evidence addendum, community vote, and anti-malicious-report dispute is committed sequentially as a canonical JSON event linked by SHA-256 hashes (`prev_hash`, `event_hash`, `rolling_root`).

Anyone can **Fork** this repository to mirror the full forum history and independently verify every block and confidence score directly in their browser or locally.
