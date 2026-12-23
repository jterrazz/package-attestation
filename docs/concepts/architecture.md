# Architecture

One package gives you three imports and a command, because a browser cannot run what a
server can. Knowing the line between them tells you which to import, and where a change
belongs.

## A verify page, from the click to the answer

A reader opens a verify page. The site's code calls `verifyFromUrl`, from the
`/browser` import. It downloads the article and its signature, then checks both in the
tab. No server is trusted for that part.

The date is different. Reading an OpenTimestamps proof needs Node, so the tab asks an
endpoint of the site, which calls `verifyOts` from the `/node` import.

```text
in the reader's tab    on the server
┌──────────────────┐  ┌──────────────┐
│ /browser         │  │ /node        │
│                  │  │              │
│ words, signer ✓  │  │              │
│ date? ───────────┼─▶│ reads .ots   │
│                  │◀─┼─ asks Bitcoin│
└──────────────────┘  └──────────────┘
```

If both lived in one import, every reader's tab would try to load Node's file and
network modules, and the page would not build.

## Three imports and a command

| Entry                           | Source                   | Runs in     | Carries                                                                      |
| ------------------------------- | ------------------------ | ----------- | ---------------------------------------------------------------------------- |
| `@jterrazz/attestation`         | `src/index.ts`           | Node        | Canonicalize, audit, build, sign, store, verify                              |
| `@jterrazz/attestation/browser` | `src/index.browser.ts`   | Any runtime | The same without signing or audit, plus `verifyFromUrl` and `resolveEnsName` |
| `@jterrazz/attestation/node`    | `src/index.node.ts`      | Node        | Bitcoin dates, and signing with a browser wallet                             |
| The `attestation` command       | `src/attestation.bin.ts` | Node        | [`sign`, `verify`, `upgrade`](../reference/cli.md)                           |

## The folders under `src/`

| Folder             | Owns                                                                                              |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| `src/primitives/`  | Canonical form, audit, SHA-256, the EIP-712 message, and reading JSON safely. Pure, runs anywhere |
| `src/attestation/` | The record: build, sign, digest, store, verify                                                    |
| `src/browser/`     | `verifyFromUrl`, the `proof.json` manifest, ENS names. No Node module                             |
| `src/ots/`         | OpenTimestamps: the file format, the calendars, stamp, upgrade, verify. Node                      |
| `src/eth/`         | The page your wallet signs on, and its one-time server on 127.0.0.1. Node                         |
| `src/cli/`         | The command: its arguments, its refusals, its output. Node                                        |

The command is Node, yet it reads a published article through the helpers of
`src/browser/`, since those run anywhere.

## The boundary the browser entry keeps

`src/index.browser.ts` re-exports only from `src/primitives/`, `src/attestation/` and
`src/browser/`. None of those may reach `fs`, `node:http`, `node:crypto` or `src/ots/`:
one such import breaks every site that uses the package.

No lint rule holds that today. The spec `specs/cli/node/subpaths.spec.ts` pins the names
each entry publishes. A person reviewing an import added under `src/browser/` holds the
rest.

## Two versions that never move

`CANONICAL_VERSION` and `SCHEMA_VERSION` live in `src/version.ts`, and both are `1`.
They name the rules in `src/primitives/canonicalize.ts` and
`src/primitives/eip712-schema.ts`. Editing either file in place would make published
signatures fail, for the reason told in
[Signing and anchoring](signing-and-anchoring.md#why-the-rules-can-never-change).

## The build reads the manifest

No build file exists. `typescript build` reads the `exports` and `bin` of `package.json`,
finds each source by its name, and writes ES modules and CommonJS with their types.
[Building](https://github.com/jterrazz/package-typescript/blob/main/docs/reference/building.md)
explains the naming.

## Next

- [Develop](../guides/develop.md) says where a new file goes in this layout.
- [Signing and anchoring](signing-and-anchoring.md) explains what these folders compute.
