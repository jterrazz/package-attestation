# The CLI

Every command of `attestation`, with its flags, its messages and its exit codes. Run it
with `npx @jterrazz/attestation <command>`, or `npx attestation <command>` in a project
that installed the package.

It never holds a key: `sign` asks your browser wallet. Colour is off when the output is
not a terminal, or when `NO_COLOR` is set.

## sign

Signs an article, then asks for its Bitcoin date.

```sh
attestation sign en.md \
  --title "Hello" --slug hello
```

It writes `en.attestation.json` and `en.ots` beside `en.md`, and prints the attestation
digest that a next revision will need.

| Flag                          | Means                                                                                                        | Default                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| `--title <t>`                 | The title, signed                                                                                            | Required                                                    |
| `--slug <s>`                  | The slug, signed                                                                                             | Required                                                    |
| `--locale <l>`                | The language, signed                                                                                         | The file's name, when it is two lowercase letters (`en.md`) |
| `--published-at <iso>`        | The publication date, signed in Unix seconds                                                                 | Now                                                         |
| `--revision <n>`              | A whole number from 1 to 65535                                                                               | `1`                                                         |
| `--prior-attestation <0x...>` | The [attestation digest](../concepts/signing-and-anchoring.md#the-attestation-digest) of the revision before | 32 zero bytes                                               |
| `--skip-audit`                | Signs even with invisible or directional characters                                                          | Off                                                         |
| `--skip-stamp`                | Asks for no date, writes no `.ots`                                                                           | Off                                                         |

A second version of the same article:

```sh
attestation sign en.md \
  --title "Hello" --slug hello \
  --revision 2 \
  --prior-attestation 0x129fbbdc...
```

Every mistake in the command, and every invisible character, is refused before the wallet
opens. Characters are listed with their line and column. The wallet's answer is then
checked against the article before anything is written, so a file on disk always verifies.
The page waits five minutes for you.

### When the stamp fails

If no calendar answers, `sign` exits 1. `en.attestation.json` is already written and
stays valid. Only the date is missing, and there are two ways to get it:

- Run `sign` again with the same flags and the same `--published-at`. If you gave none,
  the date is `claims.publishedAt` in `en.attestation.json`, in Unix seconds, to convert to an ISO date.
- Or pass the content digest to [`stampDigest`](library.md#date-with-bitcoin) from code.

## verify

Checks the words and the signer, then the Bitcoin date when a proof is there.

```sh
attestation verify en.md
attestation verify https://example.com/articles/hello
```

A file needs its `en.attestation.json` beside it, and `en.ots` if it has one. A URL is
read through the [`proof.json`](library.md#the-manifest-proofjson) it serves.

| Flag                   | Means                                                           |
| ---------------------- | --------------------------------------------------------------- |
| `--skip-ots`           | Checks the words and the signer alone                           |
| `--explorer <esplora>` | Looks Bitcoin blocks up on your own Esplora-compatible explorer |

| What it finds                                   | Exit code |
| ----------------------------------------------- | --------- |
| The signature holds, and there is no `.ots`     | `0`       |
| The signature holds, the date is still pending  | `0`       |
| The words changed, or another wallet signed     | `1`       |
| The proof is not one, or a block contradicts it | `1`       |
| The explorer could not show a block             | `1`       |

A pending date passes because the calendars take about a day, and a fresh article is not
a false one. An unreachable explorer exits 1 and says so: run it again.

## upgrade

Collects the Bitcoin date of one or more proofs, about a day after `sign`.

```sh
attestation upgrade en.ots fr.ots
```

A proof that gained a block is rewritten. One already anchored, or still waiting, is left
untouched. Every file is read before any is rewritten, so a wrong name changes nothing.

## What it refuses, and how it says so

A mistake in the command is a refusal: one line on stderr, in four parts.

```text
found: no file de.md
  · why: the signature is checked against
    the content of that file
  · fix: name the article's markdown file,
    or its URL
  · read: (the section of this page)
```

Every command refuses an unknown flag, a flag given twice, a missing value, a value given
to a switch, and a second article. Guessing would run something you did not ask for. A
value that starts with `--` is written `--title=--Hello`. After a lone `--`, everything is
read as a file name.

| Exit code | Means                                                                          |
| --------- | ------------------------------------------------------------------------------ |
| `0`       | Done, or help printed (`attestation`, `help`, `-h`, `--help`, `sign --help`)   |
| `1`       | A refusal, a failure printed as `Error: <what>`, or a verification that failed |
| `2`       | No such command. The usage follows on stderr                                   |
