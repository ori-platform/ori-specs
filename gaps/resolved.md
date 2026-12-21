# Resolved Gaps

## G-01 — Fingerprint population in poll path

Resolved: fingerprint is populated for sensor poll events before dedup/publish.

## G-02 — Deduplicator wiring in poll path

Resolved: sensor poll path dedup is wired after history write and before EventBus publish.

## G-03 — Event source propagation

Resolved: poll path explicitly propagates `event.source` from reading metadata.

## G-06 — Tier 3/4 README accuracy

Resolved: runtime documentation now defines three runtime reasoning tiers: rule, local SLM, and gateway. Cloud reasoning is documented as a gateway backend, not a runtime tier.

## G-08 — `escalate_to` tier floor behavior

Resolved: elevator uses trigger `escalate_to` as a floor in tier selection.

## G-09 — Per-trigger approval timeout dispatch wiring

Resolved for the trigger: a trigger's `approval_timeout_seconds`, declared in its skill package (`skill.yaml`), bounds that trigger's Tier C proposal lifetime under the release maximum. The deployment override, `skills[].config.approval_timeout_seconds` in `ori.yaml`, was never wired to a proposal; the runtime now refuses `skills[].config` in any form, and `runtime-config/v2` declares none.

## G-10 — Basic prompt interpolation + sanitization

Resolved: core placeholders are interpolated and sanitized; `{history.*}` interpolation is implemented with AST-safe parsing, load-time per-template cap (`max=16`), and deterministic unresolved substitution (`null`) with `WARNING` logs.

## G-07 — Skill signature verification enforcement

Resolved: community skill signatures are verified at load time against the hub root trust anchor.

## G-11 — Runtime health/status RPC socket

Resolved: runtime exposes read-only health snapshot RPC over Unix domain socket for CLI diagnostics.

## G-13 — Signing contract for community skills

Resolved: `signing/v1.md` defines Ed25519 signature format, public key format, bundled sentinel semantics, verification order, and deterministic test vectors for SDK/CLI/Hub/runtime consumers.

## G-04 — Gateway reasoning transport

Resolved: runtime now publishes Tier 3 reasoning requests over MQTT and receives
provider-neutral responses on `ori/{device_id}/reasoning/response`. Gateway/cloud
provider details remain outside the runtime boundary.

## G-05 — Gateway availability check

Resolved: runtime `CapabilityPostureTracker` tracks `ori/gateway/health` heartbeat
freshness and uses it before routing non-explicit deterministic escalation signals to
gateway reasoning. Gateway heartbeat publisher is fully implemented in `ori-gateway`
(`internal/heartbeat/publisher.go`).

## G-14 — Runtime export surface for gateway/reporting

Resolved: runtime exposes bounded MQTT exports for `health`, `sensor_history`,
`action_log`, `reasoning_log`, and `tier_c_decision_log`; gateway consumers do
not read runtime SQLite directly.

## G-12 — ContextEnricher device snapshot integration

Resolved (2026-06-08): `ori/reasoning/context_enricher.py` implements prompt-time
cross-sensor snapshot enrichment. Config lives under `reasoning.context_enricher`
(`enabled`, `staleness_window_ms`, `max_entries`, `include_sources`). Disabled by
default; fail-open. Staleness evaluated at prompt-build time, not event-emit time.
Tier D never reaches the enricher by construction. See `ori-runtime/DECISIONS.md`
2026-06-08 entry and `docs/CAPABILITY_MATRIX.md` for full implementation scope.

## G-17 — Gateway config surface not spec'd

Resolved (2026-06-09): `gateway-config/v1.md` documents all `gateway.yaml` keys,
types, defaults, and validation rules for all five top-level sections: `gateway`,
`provider`, `reporting`, `sim`, `fleet`. Separation between `provider` (Tier 3
reasoning) and `reporting.provider` (advisory/product) is made explicit.

## G-15 — Tier C enrichment MQTT transport wiring

Resolved: `ori-gateway` now defines Tier C enrichment topics, subscribes per
configured runtime device when `reporting.tier_c_enrichment.enabled=true`, and
publishes advisory-only responses on `ori/{device_id}/tier_c/enrichment/response`.
The gateway-side contract and handler are implemented in `internal/contracts`,
`internal/enrichment`, and `cmd/ori-gateway/app.go`. Runtime client integration
is a runtime-side follow-up, not a gateway contract gap.

## G-16 — `reasoning_log` export missing from gateway runtimeclient

Resolved: `ori-gateway` runtimeclient exposes `ReasoningLog` over the bounded
runtime export surface. Reporting/cloud consumers can request `reasoning_log`
without reading runtime SQLite directly.

## G-18 — Runtime/gateway MQTT hardening contract

Resolved: `gateway-api/v1.md`, `runtime-config/v2.md`, and `gateway-config/v1.md`
document runtime-gateway HMAC envelopes, verify-only previous secrets, AES-GCM
sensitive export encryption, runtime node heartbeat auth, gateway heartbeat auth,
and production broker posture attestation.

## G-19 — SMS webhook public-ingress hardening

Resolved: `runtime-config/v2.md` documents raw-body HMAC verification, nonce
replay protection, source CIDR requirements, no query-token fallback, and sender
allowlisting for runtime SMS webhook ingress. `gateway-config/v1.md` documents the
gateway SMS webhook signing bridge for providers that cannot sign webhooks.

## G-20 — Site health and weekly report delivery contracts

Resolved: `gateway-api/v1.md` and `gateway-config/v1.md` document the gateway
site-health HTTP projection, runtime posture enrichment, weekly report delivery
channels (`log`, `file`, `cloud`), customer-safe report payload constraints, and
the cloud service identity ownership rules for report persistence.

## G-21 — Runtime public integration boundary

Resolved: `runtime-config/v2.md` documents the typed `ori.integration` rule
evaluation boundary and `py.typed` package marker used by product/demo consumers
such as product/demo API consumers.

## G-22 — Signed runtime config provisioning contract

Resolved: `runtime-config-signing/v1.md` documents backend-generated `ori.yaml`
signing, the `ori.config_signature.v1` envelope, canonical payload rules, runtime
trust-anchor environment handling, `ORI_CONFIG_REQUIRE_SIGNED`, and the
`ori-config-install` verification/atomic-install boundary consumed by private APK
and assisted local provisioning.

## G-23 — Dedicated safety-action evidence event type

Resolved: the private evidence artifact 0.2.0 provides `SAFETY_ACTION_EXECUTED`, and
the runtime emits it for new Tier C/D attestations when its loaded artifact
supports it, falling back to `MAINTENANCE_PERFORMED` on older or unparseable
artifact versions. Verifiers must accept both forms; the per-device emission
vocabulary is visible as `action_event_type` in runtime health and the
heartbeat evidence block. See `evidence/v1.md`. Superseded: the runtime now
emits `SAFETY_ACTION_EXECUTED` natively; the fallback applies only to rows from
the retired producer.

## G-24 — Public evidence protocol version projection

Resolved (2026-07-23): runtime health reports the public evidence contract
version `evidence.v1` while evidence signing is available and `''` otherwise.
The loaded artifact's declared protocol identifier remains internal to startup
validation and is not exposed through the public health contract. Implemented
in `ori-runtime`. Superseded by evidence/v2: health reports `ori.evidence.v2`.

## G-25 — `evidence.artifact_version` reported to operators

Resolved: `runtime-health/v2` is implemented on both sides. `ori-runtime`
stopped emitting the field in the release following `2.4.0`; `ori-cli` removed
it from the RPC struct, the doctor report projection, the text render, and —
the part the migration analysis originally missed — the raw envelope
passthrough behind `ori doctor runtime-health --json` and `ori --json doctor
runtime-health`, which no typed removal reaches. Released runtimes at `2.4.x`
and earlier still send the field and are accepted rather than rejected.
`ori-gateway` never consumed it.

Tracked in `ori-runtime` and `ori-cli`.

## G-26 — `storage_degraded` producer adoption

Implemented: firmware emits `storage_degraded` from a latch held outside the
failed store (the device firmware), and the runtime verifies it against a
shared vector. Hardware-in-the-loop proof pending. See
`firmware-telemetry/v2.md`.

## G-27 — The unsafe NC rule in governing documents

Resolved: the operator-facing wiring instructions in `ori-runtime`
(`CLAUDE.md`, `docs/RASPBERRY_PI_SUPPORT.md`) now say never to select NC or NO
by convention, matching the "contact type is not an input" rule in
`commissioned-safety-binding/v1.md`.

## G-28 — Example cutoff beyond the sensor's full scale

Withdrawn: the premise was a `5.0×` capacity multiplier. The electrical
overcurrent profile in `safety-profile/v1.md` uses `2.0×`.

## G-29 — Non-Python enforcement of the binding grammar

Resolved: the Go verifier in `ori-cli` enforces the closed grammar of
`commissioned-safety-binding/v1.md` against the corpus.

## G-30 — Cross-language independence of the binding corpus

Resolved: `ori-cli` reproduces the `commissioned-safety-binding/v1.md` corpus
in Go as producer and verifier, sharing no code with the Python generator.

## Webhook bridge signing has no contract

Resolved: [webhook-bridge/v1.md](../webhook-bridge/v1.md) fixes the exact input
the gateway webhook bridge signs and the runtime verifies: the timestamp,
nonce and raw body. It also states the path and `Content-Type` as unsigned
inputs, and binds one ingress to one channel, so a second channel on one
ingress waits for a later version. The authenticated WhatsApp ingress still
belongs at the runtime's provider seam
([runtime #887](https://github.com/ori-platform/ori-runtime/issues/887)).

## SMS phone enrolment and Tier C replies over an unauthenticated provider ingress

Resolved in the contracts:
[tier-c-approvers/v2.md](../tier-c-approvers/v2.md#sms-received-on-the-webhook)
and [tier-c-approval/v2.md](../tier-c-approval/v2.md#admission). The runtime's
SMS webhook, directly or behind the [webhook bridge](../webhook-bridge/v1.md),
is an authenticated `sms` ingress only while it signs every request with a
mandatory nonce; a token-only or nonce-optional webhook carries no approval
evidence. Because no provider signature is verified, a reply on a signed
webhook proves only the holder of the shared secret. So a phone reply names a
code only its ask carries: a Tier C reply names its proposal's reply code,
never the `proposal_id` the LAN sees, and an existing approver authorizes an
enrolment only by answering an enrolment ask sent to the credential the
request names; `ORI-ENROL-V1` authorizes nothing on any route. The modem and
the WhatsApp provider poll are authenticated ingresses under the same rules.
Carrier and provider delivery prove neither the human sender nor resistance to
SIM takeover, as
[Route limits](../tier-c-approvers/v2.md#route-limits) states. Enforcement
lives in `ori-runtime`, which records no adoption of either version.
