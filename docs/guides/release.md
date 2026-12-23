# Release

Publishing takes one gesture: the maintainer creates a GitHub Release from a tag. The npm
package `@jterrazz/attestation`, with its command, is all this repository ships.

## A merge publishes nothing

`check.yaml` runs on every pull request and every push to `main`: build, lint, tests and
mutation. A green `main` could be published. It is not, so you can merge without a
consumer noticing.

## Publish a version

1. **Set the version** in `package.json`, in the commit that finishes the work.
2. **Rehearse it.** This runs the checks on Linux, as the release will. It needs Docker.

    ```sh
    make rehearse
    ```

    It exits 0. [A rehearsal on Linux](https://github.com/jterrazz/package-typescript/blob/main/docs/reference/commands.md#a-rehearsal-on-linux)
    says what it covers.

3. **Tag that commit** `v0.3.5`, and create the GitHub Release from the tag.

`publish.yaml` then checks once more and publishes to npm with provenance, a public record
of which commit built the package. No npm token is stored anywhere.

## Which number moves

Read the change as a consumer would.

| Change                                                                      | From 1.0 | While in 0.x |
| --------------------------------------------------------------------------- | -------- | ------------ |
| An export or import removed, a flag renamed, old signatures stop verifying  | Major    | Minor        |
| A new export, command or optional field, a version 2 of the rules beside v1 | Minor    | Patch        |
| A fix that changes no exported shape                                        | Patch    | Patch        |

The numbers shift in `0.x` because npm's `^0.2` accepts `0.2.1` and refuses `0.3.0`. The
minor is then the number that tells a consumer to look before upgrading. Moving to `1.0.0`
is a decision of its own.

Old signatures that stop verifying are the worst break of all: it hurts every article
already published, not only the code that calls this package.

## Say what breaks

There is no changelog. The notes of the GitHub Release are the only place a consumer
learns of a break, so name what was removed and what replaces it. For example: "`./cli` is
gone, since importing it ended your process. Use `@jterrazz/attestation/node` or the
`attestation` command."

## Next

- [Test](test.md) details what runs before a release.
- [Signing and anchoring](../concepts/signing-and-anchoring.md#why-the-rules-can-never-change)
  explains the promise no release may break.
