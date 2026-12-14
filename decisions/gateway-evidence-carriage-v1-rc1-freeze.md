# gateway-evidence-carriage/v1: frozen by gateway v1.0.0-rc.1

Decided 2026-12-14.

## Decision

The record of `gateway-evidence-carriage/v1` names its freeze event as the
shipment of gateway release `v1.0.0` (`e75a9646425d`, 2026-12-05), pinning
ori-specs `18f9260`. An earlier gateway release already shipped the version:
`v1.0.0-rc.1`, a signed tag at gateway commit `494b25f19e23` dated
2026-12-02T10:51:08Z. The records treat a release-candidate tag as a release,
as runtime `v2.5.0-rc.11` and `v2.5.0-rc.12` do. That tag carries the evidence
courier under `internal/evidence/courier/`, wires it in
`cmd/ori-gateway/app.go`, and vendors this version's three corpora from
ori-specs `9705a0d`.

On the maintainer's ruling of 2026-12-14, the freeze event is corrected to that
earlier shipment, under the earlier-shipment correction in
[VERSIONING.md](../VERSIONING.md#corrections):

- `frozen_by` becomes: shipment, gateway `494b25f19e23`, 2026-12-02, release
  `v1.0.0-rc.1`, contract revision `2a25d1a`, pinned revision `9705a0d`.
- The baseline audit is re-derived from freeze revision `9705a0d`.
- The gateway entry's `implementation` moves to that release, and its
  `vendored_revision` to `9705a0d`.

The history basis is ori-specs `50d40a2`, the last commit on `main` before the
event. It contains `9705a0d`, and `2a25d1a` is the last commit in it that
changed `gateway-evidence-carriage/v1.md`.

The same ruling leaves `gateway-config/v2` frozen by `v1.0.0`. Redoing its
audit from rc.1 would move its broker connection, retained-critical store and
required state directory to v3. That would reach into the frozen
runtime-posture/v1 corpus, whose configuration cases expect the `required`
refusal, and into `broker-connection-v2.json` and `state-directory-v2.json`,
which the gateway vendors. Its record instead states that rc.1 shipped an
earlier subset of it.

## Rederivation

- In the gateway repository, `git rev-parse v1.0.0-rc.1^{commit}` gives
  `494b25f19e23cb5053b01132e107ba2ac6a0fb30`, and `git tag -v v1.0.0-rc.1`
  verifies.
- At that commit, `internal/specvectors/vectors/MANIFEST.json` pins
  `source_commit` `9705a0d30cccc3238e4f905a82859407a3a98cdb` and lists the
  three `gateway-evidence-carriage/vectors/` files.
- `git rev-list -1 --first-parent --before=2026-12-02T10:51:08Z origin/main`
  in this repository gives `50d40a2`.
- `git log -1 50d40a2 -- gateway-evidence-carriage/v1.md` gives `2a25d1a`.
- `scripts/check-contract-status --draft-audit` against freeze revision
  `9705a0d` gives two net hunks. Both are errata: an informative implementation
  note, and a clarification of when `stopped_custody_full` is raised that
  changes no conforming output.
