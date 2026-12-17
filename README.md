# Asset Creation Attestations

This repository publishes cryptographic SHA-256 hashes and OpenTimestamps (`.ots`) proofs for my original digital assets. Source archives are kept offline and can be produced for verification when needed.

## Records

| ID | Date (UTC) | SHA-256 | Proof |
| :--- | :--- | :--- | :--- |
| `asset-001` | 2026-12-17 | `1325babd35e7e23dcb582a668f08e1d06d245097a011f0234b08377f55b99c93` | [asset-001.ots](./proofs/asset-001.ots) |

## Verification

Given the original sealed archive, anyone can independently verify:

1. `shasum -a 256 <archive.zip>` matches the published SHA-256 hash above.
2. `ots verify proofs/asset-001.ots` (or uploading both files to https://opentimestamps.org) confirms the Bitcoin blockchain timestamp.
