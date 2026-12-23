# Signing and anchoring

An attestation makes three separate claims: these exact words, this signer, this date.
Knowing which proof carries which claim tells you what to believe when one is missing.

## One article, from its text to its proof

Take a [real one](https://www.jterrazz.com/articles/17-architects-of-inversion), "What
remains when machines handle everything?". Four things happen to it.

### 1. Its text gets one spelling

Two editors can save the same words as different bytes: Windows line endings, a hidden
mark at the start, an accent stored in two pieces. A signature covers bytes, so the text
is first put in one form. That is called canonicalizing. In order:

1. Refuse broken text (an unpaired UTF-16 surrogate) with `InvalidContentError`.
2. Remove a leading byte order mark (U+FEFF).
3. Join split accents, with Unicode NFC.
4. Turn CRLF and a lone CR into LF.
5. Trim the end, then add exactly one LF.
6. Encode as UTF-8.

Nothing else moves. Markdown is not parsed, lines are not trimmed one by one, and tabs
stay tabs. Two spaces at the end of a line are a line break in Markdown, so trimming
them would change what the author published.

### 2. Its words get a fingerprint

SHA-256 turns those bytes into 32 bytes, the **content digest**. This article's starts
with `0x1de09488`. Any other text gives another digest.

### 3. The author signs

The wallet signs a structured message (the EIP-712 standard), so it can show readable
fields instead of a line of hexadecimal:

| Field                     | Holds                                                                                       |
| ------------------------- | ------------------------------------------------------------------------------------------- |
| `schemaVersion`           | `1`, the version of these rules                                                             |
| `subject.title`           | The title                                                                                   |
| `subject.contentDigest`   | The fingerprint of the words                                                                |
| `subject.locale`          | The language                                                                                |
| `claims.slug`             | The article's slug                                                                          |
| `claims.publishedAt`      | The date the author gives, in Unix seconds                                                  |
| `claims.revision`         | `1`, then one more at each new version                                                      |
| `claims.priorAttestation` | The [attestation digest](#the-attestation-digest) of the previous version, or 32 zero bytes |

The message also carries a domain, `jterrazz.com Article Attestation`, version `1`, on
chain `1`. It keeps a signature made here from being accepted by another application.
The result is saved as `en.attestation.json`.

### 4. Bitcoin dates the words

The digest goes to OpenTimestamps calendars, mixed with a random number first, so a
calendar never learns which article it is dating. Each calendar groups many requests
and commits them to a Bitcoin block. The path from the digest to the block is `en.ots`.

This article's earliest block was mined on 9 May 2026 at 14:51:40 UTC.

## Verifying walks back up

A verifier needs the article and the two files. It never asks the author.

1. **The words.** Canonicalize, hash, compare with the signed digest.
2. **The signer.** Recover the wallet address from the signature, and compare it with
   the one the file declares.
3. **The date.** Follow `en.ots` to its Bitcoin blocks, and check each block on a public
   explorer. The earliest one is the date.

The first two are offline and give the same answer in Node, at the edge or in a browser.
The third needs the network. When the explorer is down, the answer is
`explorer-unreachable`, never "false": it says nothing about the proof, so ask again.

This package reads an `.ots` file in Node only, so a site offers a browser a small server endpoint that
answers for it. Without one, the date is reported as skipped.

## The attestation digest

Edit an article and you sign it again, as revision 2. The new version names the one it
follows by its attestation digest, so the history forms a chain.

That digest is the EIP-712 hash of the message, the very 32 bytes the author signed. It
is taken over the message and never over the JSON file. Re-indent the file and the
digest stays the same. The signature and the signer are not part of it.

`sign` prints it. For an article signed earlier, `attestationDigest(parse(json))` gives
the same value.

## Why the rules can never change

Every published signature was made over the bytes these rules produce. Change one rule
and each of those articles would suddenly look forged.

So the canonical form and the message are frozen. A new idea ships as version 2 beside
version 1, and version 1's verifier stays. The stored `schemaVersion: 1` is what tells a
future verifier which rules to apply, canonicalization included.

The check for invisible characters is kept outside for the same reason. It advises the
author while signing and no verifier ever runs it. Otherwise a longer list next year
would fail an article signed honestly today.

## Where it stops

- **The signature names a wallet, not a person.** An author has to say which address is
  theirs. An ENS name shown beside it is decoration, and is never signed.
- **`publishedAt` is only the author's word.** The article above says 9 May 2025, and its
  block is a year younger. Bitcoin proves the words existed by the block's time, not
  when they were written.
- **Bitcoin dates the words, not the signature.** The proof starts from the content
  digest, so it does not say when the wallet signed.
- **The block itself is taken from an explorer.** The proof is checked against the block,
  and you trust the explorer to show the real one. You can name your own.

## Next

- [The library](../reference/library.md) gives the function and the exact verdicts behind
  each step.
- [Architecture](architecture.md) shows which folder holds each piece.
