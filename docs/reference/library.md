# The library

Every function the three imports publish, what it answers, and the limits of its network
calls. The values come from `src/`.

## Sign with a key you hold

This runs offline, with a throwaway key. It also imports `viem`, so install it beside the
package: `npm install @jterrazz/attestation viem`.

```ts
import { createAttestation, parse, stringify, verifyAttestation } from '@jterrazz/attestation';
import { generatePrivateKey, privateKeyToAccount } from 'viem/accounts';

const author = privateKeyToAccount(generatePrivateKey());
const content = '# Hello\n\nWorld.';

const signed = await createAttestation(
    {
        content,
        locale: 'en',
        publishedAt: new Date(),
        slug: 'hello',
        title: 'Hello',
    },
    author,
);
const json = stringify(signed);

const verdict = await verifyAttestation({
    attestation: parse(json),
    content,
});
console.log(verdict);
// { ok: true, signerAddress: '0x...' }
```

## Build, sign and store

From `@jterrazz/attestation`. The `/browser` column says whether that import has it too.

| Function                                 | `/browser` | Gives                                                                   |
| ---------------------------------------- | ---------- | ----------------------------------------------------------------------- |
| `canonicalize(text)`                     | Yes        | The bytes that are signed. Throws `InvalidContentError` on broken text  |
| `sha256Hex(bytes)`                       | Yes        | The digest, in hexadecimal without `0x`                                 |
| `audit(bytes)`                           | No         | Each invisible or directional character: line, column, code point, name |
| `buildAttestationMessage(input)`         | Yes        | The message to sign                                                     |
| `signAttestation(message, account)`      | No         | The signed record, from a viem `LocalAccount`                           |
| `createAttestation(input, account)`      | No         | Both steps above in one                                                 |
| `attestationDigest(attestation)`         | Yes        | What the next revision names as `priorAttestation`                      |
| `stringify(signed)`, `parse(json)`       | Yes        | To and from the text of `en.attestation.json`                           |
| `toStored(signed)`, `fromStored(stored)` | Yes        | To and from the JSON-safe object                                        |

The input takes `content`, `title`, `slug`, `locale`, `publishedAt` (a `Date`, or Unix
seconds), and optionally `revision` (1 by default) and `priorAttestation`.

In memory `publishedAt` is a `bigint`. In the file it is a string, since JSON has no
bigint. `parse` throws a `TypeError` when a member is missing or of the wrong type, and
drops members it does not know. Whether the record is authentic is `verifyAttestation`'s
to say.

`CANONICAL_VERSION` and `SCHEMA_VERSION` are exported from `@jterrazz/attestation` alone.
`NO_PRIOR_ATTESTATION` and the EIP-712 domain, types and primary type are in both.

## Verify the words and the signer

`verifyAttestation({ attestation, content })` is offline, and checks in this order:

| Answer                       | Means                                                     |
| ---------------------------- | --------------------------------------------------------- |
| `schema-version-unsupported` | The record follows rules this version does not know       |
| `content-mismatch`           | The words are not the ones signed. Both digests are given |
| `invalid-signature`          | No signer can be recovered from the signature             |
| `signer-mismatch`            | Another wallet signed. Both addresses are given           |
| `ok: true`                   | Everything holds, with the `signerAddress`                |

## Date with Bitcoin

From `@jterrazz/attestation/node`.

| Function                            | Does                                                                                      |
| ----------------------------------- | ----------------------------------------------------------------------------------------- |
| `stampDigest(digest)`               | Asks four public calendars. Gives the bytes of an `.ots` file, or throws if none answered |
| `upgradeProof(bytes)`               | Asks the calendars for the block. Gives `{ bytes, upgraded }`                             |
| `verifyOts(digest, bytes, options)` | Gives `{ ok: true, bitcoinBlockTime }` or a reason                                        |

The digest is 32 bytes. `verifyOts` first asks the calendars what they now hold, as
`upgradeProof` does, and writes nothing back. Then it checks every Bitcoin block the proof
names, and the earliest gives the date.

| Reason                 | Means                                                                     | Do                             |
| ---------------------- | ------------------------------------------------------------------------- | ------------------------------ |
| `pending-bitcoin`      | No block yet                                                              | Come back in a day             |
| `explorer-unreachable` | The explorer did not show a block, after a second try half a second later | Ask again, and do not store it |
| `invalid-proof`        | Not a proof, not this article's, or a block contradicts it                | Read `details`                 |
| `digest-mismatch`      | The digest given is not 32 bytes                                          | Fix the call                   |

`options.explorerUrl` names an Esplora-compatible explorer of your own. The default is
`https://blockstream.info/api`. These functions also report their progress on stdout,
such as `Lite-client verification, assuming block <hash> is valid`.

## Sign with a browser wallet

From `@jterrazz/attestation/node`. Both open a page on `127.0.0.1`, reachable from your
machine only, that asks `window.ethereum` to sign.

| Function                           | Signs                   | Gives                                     | Waits      |
| ---------------------------------- | ----------------------- | ----------------------------------------- | ---------- |
| `signViaBrowser({ message })`      | One message             | The signature and its address             | 5 minutes  |
| `signBatchViaBrowser({ entries })` | Several, in one session | `signatures` and `skipped`, by entry `id` | 30 minutes |

`timeoutMs` changes the wait. `onUrlReady` receives the page's URL instead of opening
your default browser. The page posts to `/done`, or for a batch to `/sig`, `/skip`, then
`/done`. Anything that is not a 65-byte signature with a 20-byte address is answered 400,
and the page can try again.

## Verify from a URL

From `@jterrazz/attestation/browser`. `verifyFromUrl(url, options)` reads
`{url}/proof.json`, then the files it names, and gives two states:

| State        | `kind` when it ends                        | Notable reasons                                            |
| ------------ | ------------------------------------------ | ---------------------------------------------------------- |
| `authorship` | `verified`, `failed`                       | `fetch`, or an answer of `verifyAttestation`               |
| `date`       | `verified`, `pending`, `skipped`, `failed` | `fetch`, `no-ots-file` when the manifest names no verifier |

A page that does not answer 2xx, a manifest that is none, or an unreadable attestation
fails both as `fetch`, with `details`. When the signature fails, the date is not looked
up: it reads `skipped`, with the reason `opt-out`.

Options: `skipOts` leaves the date out, `fetchFn` replaces the global `fetch`.

`resolveEnsName(address)` gives the wallet's ENS name for display, or `null`.

### The manifest, `proof.json`

```json
{
    "schemaVersion": 1,
    "slug": "hello",
    "content": "/articles/hello/en.md",
    "attestation": "/articles/hello/en.attestation.json",
    "ots": "/articles/hello/en.ots",
    "otsVerifier": "/articles/hello/verify-ots.json"
}
```

Paths are resolved against the manifest's own URL. `otsVerifier` is optional. It is an
endpoint of yours that calls `verifyOts` and answers `{ "ok": true, "bitcoinTime": "..." }`
or `{ "ok": false, "reason": "...", "details": "..." }`, with a reason from the table
above. The `attestation` command ignores it, and reads the `.ots` file itself.

## The OpenTimestamps client

The package has its own, in `src/ots/`, built on `@noble/hashes` alone.

- **What it reads.** The operations `sha1`, `ripemd160`, `sha256`, `keccak256`, `append`
  and `prepend`, with pending and Bitcoin attestations. Another notary's attestation is
  kept as its bytes and never verified. A proof read and written back is the same bytes.
- **Who it asks.** Only calendars under `calendar.opentimestamps.org`,
  `calendar.eternitywall.com` and `calendar.catallaxy.com` can upgrade a proof, so a
  proof cannot send you to a server its author chose.
- **How long it waits.** 10 seconds for an answer, and 2 seconds to connect to each
  address of a host. Node's own 250 ms fails on a distant host when the network has no
  IPv6 route.
- **Proxies.** `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` are honoured.
