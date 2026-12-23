# @jterrazz/attestation

Lets anyone check who signed an article, that not a word has changed since, and
that it already existed on a given day. Nobody has to take the website's word
for it.

## Why it exists

A web page can be rewritten in silence. An author edits a prediction after the
event, or someone copies a text and claims it first. The page still says "9 May",
and nothing on it proves that.

This package puts two proofs beside the article. A signature from the author's
Ethereum wallet covers its exact words. A Bitcoin block, which nobody can
rewrite, shows that those words existed by the time it was mined.

## How it works

You sign the article once. Its proofs are two small files you publish next to it,
and anyone verifies them, from a terminal or a browser tab.

```text
          your article, en.md
                   │
                   ▼
       one fingerprint of its words
          │                  │
          ▼                  ▼
   your wallet signs   Bitcoin dates
          │                  │
          ▼                  ▼
 en.attestation.json      en.ots
          │                  │
          └────────┬─────────┘
                   ▼
        anyone can verify both
```

- **The signature** needs no network to check. Change one letter and it fails.
- **The date** comes from [OpenTimestamps](https://opentimestamps.org), a free
  service that groups many fingerprints into one Bitcoin transaction. It takes
  about a day.
- **Your key stays in your wallet.** The package never sees it.

[Signing and anchoring](docs/concepts/signing-and-anchoring.md) follows one real
article through every step.

## Try it

You need Node 24 or later. Verify an article that is already published:

```sh
npx @jterrazz/attestation verify \
  https://www.jterrazz.com/articles/17-architects-of-inversion
```

The lines that matter:

```text
✓ Content digest matches signature
✓ Signature valid, signed by
  0x75117fE22ce373ec31d0Fe07638Afc25a525023b
✓ Bitcoin timestamp confirmed at
  2026-05-09T14:51:40.000Z
```

Then [sign an article of your own](docs/start/first-attestation.md).

## Use it in your code

```sh
npm install @jterrazz/attestation
```

Verify a published article, in a browser tab or on a server:

```ts
import { verifyFromUrl } from '@jterrazz/attestation/browser';

const report = await verifyFromUrl('https://www.jterrazz.com/articles/17-architects-of-inversion');
console.log(report.authorship.kind); // verified
console.log(report.date.kind); // verified
```

| Import                          | Runs in     | Use it to                                         |
| ------------------------------- | ----------- | ------------------------------------------------- |
| `@jterrazz/attestation`         | Node        | Sign with a key you hold, store, read, verify     |
| `@jterrazz/attestation/browser` | Any runtime | Verify, from a file or a URL                      |
| `@jterrazz/attestation/node`    | Node        | Get a Bitcoin date, or sign with a browser wallet |

[The library](docs/reference/library.md) lists every function and every answer.

## Find your way

| You want to                              | Read                                                            |
| ---------------------------------------- | --------------------------------------------------------------- |
| Sign, date and verify your first article | [The first attestation](docs/start/first-attestation.md)        |
| Know what is proved, and what is not     | [Signing and anchoring](docs/concepts/signing-and-anchoring.md) |
| Look up a command or a flag              | [The CLI](docs/reference/cli.md)                                |
| Look up a function or a verdict          | [The library](docs/reference/library.md)                        |
| Change this package                      | [Develop](docs/guides/develop.md)                               |
| See every page                           | [The map](docs/README.md)                                       |

[jterrazz-web](https://github.com/jterrazz/jterrazz-web) uses it for real: a verify
page, a proof card and the scripts that sign each article. Coding agents have a
[skill](skills/studio-attestation/SKILL.md) that routes them through this manual.

## License

[MIT](LICENSE)
