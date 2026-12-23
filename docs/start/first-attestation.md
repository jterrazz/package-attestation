# The first attestation

In four commands, your article gets a signature anyone can check and a date nobody can
forge. Signing takes a few minutes. The Bitcoin date takes about a day.

You need Node 24 or later, and a browser with an Ethereum wallet extension. Signing is
free: it sends no transaction.

## 1. Sign your article

Name the file by its language, `en.md`, because the language is part of what you sign.

```sh
npx @jterrazz/attestation sign en.md \
  --title "Hello" --slug hello
```

Your browser opens on a page served by your own machine, and your wallet shows what you
are about to sign. Once you accept, the terminal says:

```text
✓ Canonicalized 53 bytes (en)
· Content digest: 0x0c756fb2...
· Opening the browser to sign
  with your wallet
✓ Signed by 0xf39Fd6e5...
✓ Wrote en.attestation.json
· Attestation digest (a next revision's
  --prior-attestation): 0x129fbbdc...
```

Keep that last value. If you edit the article one day, it links the new version to
this one.

If the command stops on "suspicious char(s)", your text holds characters nobody can see,
such as a zero-width space. Remove them: a reader could not know what you signed.

## 2. Ask for a date

You have nothing to type. The same command sends a fingerprint to the OpenTimestamps
calendars, the public servers that write to Bitcoin, and saves their answer:

```text
✓ Wrote en.ots (… bytes, calendar-only)
```

"Calendar-only" means promised, not yet written in a block.

If no calendar answered, your signature is safe and `en.ots` is missing. Run `sign`
again with the same flags, adding the `--published-at` that gives the first
signature's date. [The CLI](../reference/cli.md#when-the-stamp-fails) shows how to read it.

## 3. Collect the date, a day later

```sh
npx @jterrazz/attestation upgrade en.ots
```

```text
· en.ots
  ✓ Upgraded to Bitcoin attestation
```

Too early? It says "No new attestation available yet" and leaves the file alone. Try
again later.

## 4. Verify

```sh
npx @jterrazz/attestation verify en.md
```

```text
✓ Content digest matches signature
✓ Signature valid, signed by 0xf39F...
✓ Bitcoin timestamp confirmed at ...
```

Now change one word in `en.md` and run it again: `Verification failed: content-mismatch`.
That is the whole point.

## Publish the proof

Put four files on your site, beside the article: `en.md`, `en.attestation.json`,
`en.ots`, and a `proof.json` that names the other three. Anyone can then run `verify`
on the article's URL. [The library](../reference/library.md#the-manifest-proofjson)
shows what `proof.json` holds.

## Next

- [Signing and anchoring](../concepts/signing-and-anchoring.md) explains what you just
  proved, and what you did not.
- [The CLI](../reference/cli.md) lists every flag, for a second revision or your own
  block explorer.
