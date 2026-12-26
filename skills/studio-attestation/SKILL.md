---
name: studio-attestation
description: 'Cryptographic article attestation via @jterrazz/attestation: an EIP-712 signature over canonicalized content, Bitcoin anchoring through OpenTimestamps, browser-safe verification. Use when signing or verifying article attestations, working with .attestation.json / .ots files, the attestation CLI (sign, verify, upgrade), canonicalization, content digests, or proof/verify pages.'
---

# @jterrazz/attestation: sign once, verify anywhere

An attestation proves an article existed, unmodified, at a point in time, signed by its author: EIP-712 signature over the canonicalized content digest, anchored to Bitcoin via OpenTimestamps.

## The two artifacts

- `<article>.attestation.json` is the signed EIP-712 record (`StoredAttestation`): `subject` (title, content digest, locale), `claims` (slug, publishedAt, revision, priorAttestation), `schemaVersion`, the signature and its signer.
- `<article>.ots` is the OpenTimestamps proof of the digest: it starts pending and becomes Bitcoin-anchored after `upgrade`.

## Pick the right entry

| Task                                   | Entry                                                                                                                                    |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Sign, serialize, audit, full verify    | `@jterrazz/attestation` (Node)                                                                                                           |
| Verify in a page/component             | `@jterrazz/attestation/browser`: pure ESM, no Node imports; `verifyFromUrl` does the whole dance from public URLs                        |
| Stamp/upgrade/verify the Bitcoin proof | `@jterrazz/attestation/node` (`stampDigest`, `upgradeProof`, `verifyOts` with an optional `explorerUrl`)                                 |
| One-off operations                     | `npx @jterrazz/attestation <command>` (`sign`, `verify [--explorer]`, `upgrade`); `attestation` once installed (`docs/reference/cli.md`) |

## Invariants (do not fight them)

- **Canonicalize before digesting.** The signature covers the canonical form, not the raw file. `CANONICAL_VERSION`/`SCHEMA_VERSION` are versioned: changing either means a new version that still verifies the old ones.
- **The browser entry stays runtime-agnostic.** Never add a Node-only import there; the export map is the boundary.
- **Check what changed.** A display title can change separately from the signed `subject.title`. Keep the existing proof when the signed fields and content are unchanged. A change to a signed field or the canonical text requires a new signed revision.
- **The digest chain.** Start at revision 1 with `NO_PRIOR_ATTESTATION`. Each later revision names the previous `attestationDigest()` in `claims.priorAttestation`. See `--revision` and `--prior-attestation` in `docs/reference/cli.md`.
- Signature verification is offline; stamping and upgrading talk to the OpenTimestamps calendars, and the Bitcoin date to a block explorer (`explorerUrl` / `--explorer` names your own). `parse` refuses a document that is no stored attestation.

## Reference consumer

`jterrazz-web`: verify page (`/articles/<slug>/verify`), proof-card, `verify-ots.json` route, and the signing pipeline (`scripts/sign-all.ts`, `scripts/attach-bitcoin-timestamps.ts`).
