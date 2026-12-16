# `runtime-config-orchestration/v1` vectors

One file, `set-transitions.json`: state-transition cases over the
configuration set. No case carries bytes — the artifacts' own contracts own
byte-level verification — so anchors are labels with opaque key material,
signatures are `valid` or `invalid`, and a binding event carries the verdict
its own contract returns.

## Reading a case

`anchors` maps a label to `class`, `generation` and `key`; two labels sharing
a `key` collide. A case may also configure the `offline_token` anchor, of class
`offline_approval`. `initial` is the durable set state: the accepted provisioning
document (generation, content, whether it declares actuating hardware), the
accepted binding (generation, `binding_seq`), any pending binding, whether an
entitlement is held, and whether the latch is set. An optional
`withdrawn_binding` holds a binding the latch withdrew; it licenses nothing and
stays the `binding_seq` and `supersedes` predecessor. A binding is labelled by
`id`, the predecessor it `supersedes`, and a `mapping` label for its zones'
hardware.

`initial` is a persisted image, and so is the `image` of a `recover` event: the
set is always built from an image, and `restart` reloads from the image the set
persisted. An image may also carry `record` (`ok`, `missing` or `corrupt`),
`occupied`, and a `presented_provisioning` document not yet decided, which the
next startup decides as an arrival.

A provisioning document's `content` labels its signed payload's `config`
member, the only part freshness compares at an equal generation. A document may
also carry `signed_at_ms`, a label for that envelope value, which freshness
never compares.

Events are `startup` with a `posture`, `provisioning`, `binding` (with its
`proof`, `fresh` or `reused`), `entitlement`, `restart`, and `recover`. Each carries `expect`: the verdict, and the
state view a consumer must report afterwards — generations held, pending
binding, entitlement, latch, whether actuation is licensed, and whether the
set reports an inventory mismatch.

## Checking it

```bash
python3 scripts/check-runtime-config-orchestration-vectors
```

It runs as a pre-commit hook and as an explicit step in `validate.yml`. The
checker recomputes every verdict and state from the contract's rules and
refuses the corpus on disagreement, and checks that every verdict and startup
outcome the contract names has a case, and that the offline-token anchor
collides with each of the five other anchors in some case. It is a reader of
the corpus against the contract, not a second implementation.
