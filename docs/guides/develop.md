# Develop

Set the package up, make a change and prove it, in three commands. You need Node 24 or
later and `make`.

## See it work

```sh
make install
make build
node dist/attestation.js --help
```

The usage of `sign`, `verify` and `upgrade` appears. That is your own build.

| Command             | Does                                                                |
| ------------------- | ------------------------------------------------------------------- |
| `make install`      | `npm ci`, once per lockfile                                         |
| `make build`        | Compiles into `dist/`                                               |
| `make lint`         | Builds, then runs every quality check                               |
| `make fix`          | Repairs what a tool can repair                                      |
| `make test`         | Builds, then runs every offline test                                |
| `make test-network` | The same, plus the live OpenTimestamps calendars                    |
| `make mutation`     | Breaks the lines you changed on purpose, and expects a test to fail |
| `make check`        | `lint`, `test` and `mutation`: what CI runs                         |

`lint` and `test` build first because they judge what a consumer installs, not the
sources.

## Where a new file goes

Ask which import needs it. There is no shared `utils.ts`, since one Node call hidden in it
would break every browser.

| It does this                                     | It goes in                                    |
| ------------------------------------------------ | --------------------------------------------- |
| Hashes, encodes or reads JSON, and runs anywhere | `src/primitives/`                             |
| Builds, signs, stores or verifies the record     | `src/attestation/`                            |
| Serves the browser import, with no Node module   | `src/browser/`                                |
| Talks to OpenTimestamps                          | `src/ots/`, exported from `src/index.node.ts` |
| Serves the wallet's signing page                 | `src/eth/`                                    |
| Is a command                                     | `src/cli/`, routed in `src/cli/dispatch.ts`   |

A new import is a new `exports` subpath in `package.json` and its
`src/index.<subpath>.ts`. The build finds it.

## Four promises a change keeps

- **The signed bytes never move.** Never edit `canonicalize()` or the EIP-712 message in
  place: every published article would stop verifying. Add a version 2 beside version 1.
- **Advice stays with the author.** `audit()` runs when signing, never when verifying, so
  a longer list of characters cannot fail an old article.
- **A mistake is explained.** Throw a `RefusalError` (`src/cli/refusal.ts`) with what was
  found, why it stops and how to fix it. It links to a heading of
  [The CLI](../reference/cli.md), so `sign`, `verify` and `upgrade` must stay headings
  there.
- **JSON from outside is not believed.** Read it as `unknown` and check its shape first:
  a stored record, a manifest, a verifier's answer, a wallet's post.

Write no comment by default. One that stays says its kind: `invariant:`, `hazard:`,
`outside:` or `value:`. A published function keeps a one-line description.

## One file configures the tools

`studio.config.ts` says this is a Node library tested with `@jterrazz/test`. `make fix`
writes the config of each tool from it, so never edit those by hand. It holds one
exception: the network specs are left out unless `ATTEST_E2E_NETWORK` is set.

## Two versions are held above what a tool asks for

`overrides` in `package.json` lifts `semver` and `qs`. The tools we use here still ask for a version with a
known flaw. Remove a line once its tool has moved on:

| Line                 | Remove it when                                                          |
| -------------------- | ----------------------------------------------------------------------- |
| `dependency-cruiser` | `@jterrazz/typescript` brings `dependency-cruiser` 18.8 or later        |
| `typed-rest-client`  | Stryker, which runs the mutation, brings one that asks for a fixed `qs` |

`npm audit` still names `minimatch` 10. Only version 11 fixes it, and Stryker asks for 10. It reads only this
repository's own patterns, and none of it is in the published package.

## Next

- [Test](test.md) says where your test goes, and what the fakes stand for.
- [Architecture](../concepts/architecture.md) explains the line between browser and Node.
