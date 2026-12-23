# alert-delivery/v1: the freeze event

Decided 2026-12-23.

## Decision

The record of `alert-delivery/v1` names its freeze event as the runtime's
claiming merge at `def9da7bfc5b` (2026-12-14). An earlier qualifying claim
exists. The gateway's `docs/releases/v1.1.0.md` at gateway commit
`ccc82e24d429`, merged 2026-12-08T13:55:15Z, says under `### Claim` (line 160)
"This release implements [alert-delivery/v1][alert-v1].", unqualified. The
gateway wires `alertdelivery` into `cmd/ori-gateway/app.go` at that commit, and
the implementation was on its main branch.

Under the freeze rule in [VERSIONING.md](../VERSIONING.md), a qualifying
conformance claim merged with its production implementation freezes the
contract at the first such merge. The gateway's merge at `ccc82e24d429` is six
days earlier than the runtime's merge at `def9da7bfc5b`, so it is the freeze
event, under the claiming-merge correction in
[VERSIONING.md](../VERSIONING.md#corrections):

- `frozen_by` becomes: claiming merge, gateway `ccc82e24d429`, 2026-12-08, no
  release, contract revision `c99c4ca`; the gateway's merge pins no ori-specs
  revision.
- The baseline audit's freeze revision becomes `c99c4ca`, and its contract
  digest the digest of `alert-delivery/v1.md` at that revision.
- The runtime's claim at `def9da7bfc5b` stays recorded on its adoption entry.

The history basis is ori-specs `03e3103`, the last commit on `main`'s first
parent at or before 2026-12-08T13:55:15Z. The next one, `6301193`, is dated
2026-12-08T19:39:46+01:00. `c99c4ca` is the last commit in the basis that
changed `alert-delivery/v1.md`.

## Rederivation

- In the gateway repository, `ccc82e24d429` is dated 2026-12-08T13:55:15Z, and
  its release notes carry the claim at line 160.
- `git rev-list -1 --first-parent --before=2026-12-08T13:55:15Z main` in this
  repository gives `03e3103`.
- `git log -1 03e3103 -- alert-delivery/v1.md` gives `c99c4ca`. That commit
  changed only the generated `Status:` paragraph of the contract.
- `alert-delivery/vectors/alert-delivery-v1.json` has the same bytes at
  `c99c4ca` as at the earlier freeze revision `447836e`.
- The ori-specs commits after `c99c4ca` that change the contract or its
  attributed files, outside the generated `Status:` paragraph, are `1fc86bb`,
  `43f8c1c`, `d578087`, `0f4b23e` and `95559bf`: the same list as before.
- Between `447836e` and `c99c4ca` the contract text differs only in the
  generated `Status:` paragraph, so the recorded hunk of `1fc86bb` remains the
  only difference from the new freeze revision.

The correction is recorded in
[status/alert-delivery/v1.json](../status/alert-delivery/v1.json).
