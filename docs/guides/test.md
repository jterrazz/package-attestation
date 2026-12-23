# Test

Prove your change offline, against the very package a consumer installs. No test opens a
window or needs a wallet.

```sh
make test
```

| Command             | Adds                                                              |
| ------------------- | ----------------------------------------------------------------- |
| `make test`         | The three suites below, offline                                   |
| `make test-network` | The live calendars: a fresh stamp, and a real proof upgraded      |
| `make mutation`     | Small faults put in the lines you changed. A test must catch each |

## Choose where your test goes

| Suite         | Files                            | Proves                                                |
| ------------- | -------------------------------- | ----------------------------------------------------- |
| `cli`         | `specs/cli/**/*.spec.ts`         | What the installed package does. Start here           |
| `integration` | `specs/integration/**/*.spec.ts` | The signed bytes never move                           |
| `unit`        | `src/**/__tests__/*.test.ts`     | `canonicalize` and `audit`, for their many edge cases |

The default is the first: `npm pack` makes the tarball, the spec installs it in an empty
folder and runs it with `node`. A file missing from the package then fails a test instead
of a user.

- `specs/cli/attestation/` runs the command: `sign`, `verify`, `upgrade`, every refusal.
- `specs/cli/node/` runs small consumer scripts, one per subject: the names each import
  publishes, messages, verdicts, storage, URLs, OpenTimestamps and both wallet pages.
  `declarations` compiles a consumer in `.mts` and `.cts`, so the shipped types keep
  working.

## The goldens nobody regenerates

`specs/integration/` compares today's output with files written once. Those marked
`{ frozen: true }` are never rewritten, even in update mode. If one changes, every article
signed so far stops verifying, so a red test here means your change is wrong.

| Folder               | Holds                                                                     |
| -------------------- | ------------------------------------------------------------------------- |
| `canonicalize/`      | The bytes and digest of fourteen inputs                                   |
| `schema/`            | The EIP-712 types, and the digest they give                               |
| `attestation/`       | One article: its signature, its file, its verdict                         |
| `storage/`           | Five articles written, read back and verified                             |
| `vectors/`           | The official OpenTimestamps examples, against the reference client        |
| `format/`            | Proofs written by hand: what reads back unchanged, what is refused        |
| `stamp/`, `upgrade/` | The calendars' real answers, recorded                                     |
| `servers/`           | What is sent to a calendar and an explorer, and what is refused from them |
| `network/`           | The live calendars, run by `make test-network` only                       |

To add a **new** case, leave `{ frozen: true }` out, run once with `TEST_UPDATE=1`, then
put it back. A frozen file retires only when a version 2 of the rules exists.

## The fakes, and what each stands for

- **The wallet.** `sign` opens a browser. The spec puts a script named `open` first on
  `PATH`: it reads the page, signs with a well-known test account and posts the answer.
  The real opener is off that `PATH`. On Linux, `$BROWSER` points at the same script.
- **The default browser.** The specs of the wallet pages name their own opener. A second
  stand-in records any URL that would have reached your real browser, and each spec
  expects none.
- **The block explorer.** `specs/cli/__fixtures__/signews/` is a published article with
  its real proof. A small local server answers for its three blocks, so the date,
  9 May 2026 at 14:51:40 UTC, is checked offline.
- **A pending proof.** It names `https://calendar.example.invalid`, which is not a trusted
  calendar, so nothing is sent.
- **The websites.** A replaced `fetch`, or a server on 127.0.0.1 for the command.

`src/eth/browser.ts` is the only module that can open the real browser, and no fault is put
in the lines that hand it over: that fault could open a window on your screen.

## When a planted fault survives

`make mutation` covers your uncommitted changes, or the last commit when there are none.
For a longer branch, name the commit it starts from:

```sh
npx typescript mutation --since <commit>
```

A survivor means no test noticed. Add the missing case. If the fault truly changes nothing,
say why on the line above: `// Stryker disable next-line <mutators>: <why>`.

## Next

- [Develop](develop.md) says where the code of your change goes.
- [Release](release.md) says what happens once it is merged.
