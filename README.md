# ori-specs

Versioned contract definitions for the Ori ecosystem.

This repository is documentation-only. It contains no runtime implementation code.

## Contracts

Each contract version's status lives in its record under [`status/`](status/),
and [VERSIONING.md](VERSIONING.md#status-records) defines the fields. The rows
below are checked against those records.

The rows do not show proof. Each record's `proof` says what end-to-end,
hardware-in-the-loop and production evidence exists, and
[Proof Levels](VERSIONING.md#proof-levels) defines what each level and state
requires. A `partial` state shows part of a contract at that level, never the
whole contract.

| Contract | File | Maturity | Adoption | Compatibility |
| --- | --- | --- | --- | --- |
| Actuator-platform qualification | [actuator-platform-qualification/v1.md](actuator-platform-qualification/v1.md) | `draft` | none recorded | `amendable` |
| Alert delivery report | [alert-delivery/v1.md](alert-delivery/v1.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed`, runtime `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-08), audit `complete` |
| Alert delivery report (report-signing enrolment shared by four record kinds) | [alert-delivery/v2.md](alert-delivery/v2.md) | `draft` | none recorded | `amendable` |
| Alert delivery report (`app` channel) | [alert-delivery/v3.md](alert-delivery/v3.md) | `draft` | none recorded | `amendable` |
| Alert delivery transport | [alert-delivery-transport/v1.md](alert-delivery-transport/v1.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-08), audit `complete` |
| Alert delivery transport (next) | [alert-delivery-transport/v2.md](alert-delivery-transport/v2.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-24), audit `complete` |
| App notice carrier | [app-notice/v1.md](app-notice/v1.md) | `draft` | gateway `implemented-unreleased`, `unassessed`, runtime `implemented-unreleased`, `unassessed` | `amendable` |
| Capability grant | [capability-grant/v1.md](capability-grant/v1.md) | `draft` | none recorded | `amendable` |
| Capability grant (signature suite) | [capability-grant/v2.md](capability-grant/v2.md) | `draft` | none recorded | `amendable` |
| Capability grant issuance | [capability-grant-issuance/v1.md](capability-grant-issuance/v1.md) | `draft` | none recorded | `amendable` |
| CLI commands | [cli-commands/v1.md](cli-commands/v1.md) | `draft` | runtime `shipped` in v0.9.0-beta.1, `partial` at assessed implementation snapshot `eee40d3` (7 missing requirements); current `d2aba48` unassessed, cli `implemented-unreleased`, `unassessed` | `frozen` (2026-05-08), audit `complete` |
| CLI commands | [cli-commands/v2.md](cli-commands/v2.md) | `draft` | none recorded | `amendable` |
| Operator Socket | [operator-socket/v1.md](operator-socket/v1.md) | `draft` | runtime `shipped` in v2.5.0-rc.12, claimed, `non-conforming` at assessed implementation snapshot `4078762` (1 divergence); current `a0380b7` unassessed, cli (runtime) `shipped` in v2.5.0-rc.12, claimed, `non-conforming` at assessed implementation snapshot `4078762` (1 divergence); current `a0380b7` unassessed, installer (runtime) `shipped` in v2.5.0-rc.12, `partial` at assessed implementation snapshot `25e0d9c` (1 missing requirement); current `a0380b7` unassessed | `frozen` (2026-09-29), audit `complete` |
| Operator Socket | [operator-socket/v2.md](operator-socket/v2.md) | `draft` | runtime `shipped` in v2.5.0-rc.12, `unassessed`, cli (runtime) `shipped` in v2.5.0-rc.12, `unassessed` | `frozen` (2026-10-01), audit `complete` |
| Operator Socket | [operator-socket/v3.md](operator-socket/v3.md) | `draft` | runtime `shipped` in v2.5.1, `unassessed` | `frozen` (2026-12-07), audit `complete` |
| Operator Socket (signature suite) | [operator-socket/v4.md](operator-socket/v4.md) | `draft` | none recorded | `amendable` |
| Commissioned safety binding | [commissioned-safety-binding/v1.md](commissioned-safety-binding/v1.md) | `draft` | producer (cli) `implemented-unreleased`, `unassessed`, verifier (cli) `implemented-unreleased`, `unassessed`, consumer (runtime) `shipped` in v2.5.0-rc.8, `unassessed` | `frozen` (2026-09-07), audit `complete` |
| Commissioned safety binding | [commissioned-safety-binding/v2.md](commissioned-safety-binding/v2.md) | `draft` | consumer (runtime) `shipped` in v2.5.0-rc.11, `unassessed`, producer (cli) `implemented-unreleased`, `unassessed`, verifier (cli) `implemented-unreleased`, `unassessed` | `frozen` (2026-09-23), audit `complete` |
| Commissioned safety binding (signature suite) | [commissioned-safety-binding/v3.md](commissioned-safety-binding/v3.md) | `draft` | none recorded | `amendable` |
| Data at rest | [data-at-rest/v1.md](data-at-rest/v1.md) | `draft` | none recorded | `amendable` |
| Device configuration | [device-configuration/v1.md](device-configuration/v1.md) | `draft` | none recorded | `amendable` |
| Device policy | [device-policy/v1.md](device-policy/v1.md) | `draft` | consumer (runtime) `shipped` in v0.9.0-beta.2, `unassessed` | `frozen` (2026-05-11), audit `complete` |
| Device policy | [device-policy/v2.md](device-policy/v2.md) | `draft` | consumer (runtime) `shipped` in v2.1.0, `unassessed` | `frozen` (2026-07-24), audit `complete` |
| Device policy | [device-policy/v3.md](device-policy/v3.md) | `draft` | consumer (runtime) `shipped` in v2.5.1, claimed, `unassessed` | `frozen` (2026-11-30), audit `complete` |
| Device policy (next) | [device-policy/v4.md](device-policy/v4.md) | `draft` | consumer (runtime) `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-19), audit `complete` |
| Device provisioning lifecycle | [device-provisioning/v1.md](device-provisioning/v1.md) | `draft` | consumer (runtime) `shipped` in v2.1.0, claimed, `unassessed`, consumer (evidence-authority) `shipped` in ingest-v0.1.0, `unassessed`, producer (edge-firmware) `implemented-unreleased`, `unassessed` | `frozen` (2026-07-21), audit `complete` |
| Device provisioning lifecycle (next) | [device-provisioning/v2.md](device-provisioning/v2.md) | `draft` | none recorded | `amendable` |
| Event schema | [events/v1.md](events/v1.md) | `draft` | producer (runtime) `shipped` in v0.9.0-beta.1, `unassessed` | `frozen` (2026-05-08), audit `complete` |
| Event schema | [events/v2.md](events/v2.md) | `draft` | none recorded | `amendable` |
| Ed25519 key admission | [ed25519-key-admission/v1.md](ed25519-key-admission/v1.md) | `draft` | verifier (runtime) `shipped` in v2.5.2, `unassessed`, verifier (gateway) `shipped` in v1.0.0, `unassessed` | `frozen` (2026-12-05), audit `complete` |
| Ed25519 verification | [ed25519-verification/v1.md](ed25519-verification/v1.md) | `draft` | verifier (runtime) `shipped` in v2.5.2, `unassessed`, verifier (gateway) `shipped` in v1.0.0, `unassessed` | `frozen` (2026-12-05), audit `complete` |
| Evidence chain (previous) | [evidence/v1.md](evidence/v1.md) | `draft` | runtime `shipped` in v2.1.0, `unassessed`, producer (evidence-authority) `shipped` in ingest-v0.1.0, `unassessed` | `frozen` (2026-07-24), audit `complete` |
| Evidence chain | [evidence/v2.md](evidence/v2.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.3, `unassessed`, verifier (evidence-authority) `shipped` in ingest-v0.1.0, `unassessed` | `frozen` (2026-08-25), audit `complete` |
| Evidence chain | [evidence/v3.md](evidence/v3.md) | `draft` | none recorded | `amendable` |
| Evidence Audit | [evidence-audit/v1.md](evidence-audit/v1.md) | `draft` | none recorded | `amendable` |
| Evidence Commissioning Ingest | [evidence-commissioning-ingest/v1.md](evidence-commissioning-ingest/v1.md) | `draft` | authority (evidence-authority) `unimplemented`, `unassessed` | `amendable` |
| Evidence exchange (off-site delivery) | [evidence-exchange/v1.md](evidence-exchange/v1.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.3, `unassessed`, consumer (runtime) `shipped` in v2.5.0-rc.3, `non-conforming` at assessed implementation snapshot `5a82b87` (1 divergence); current `ebda42c` unassessed, gateway `implemented-unreleased`, claimed, `unassessed`, authority (evidence-authority) `shipped` in ingest-v0.1.0, `unassessed` | `frozen` (2026-08-25), audit `complete` |
| Evidence exchange (off-site delivery) | [evidence-exchange/v2.md](evidence-exchange/v2.md) | `draft` | authority (evidence-authority) `shipped` in ingest-v0.1.0, `partial` at assessed implementation snapshot `43f03e8` (4 missing requirements) | `frozen` (2026-10-01), audit `complete` |
| Evidence exchange (off-site delivery) | [evidence-exchange/v3.md](evidence-exchange/v3.md) | `draft` | none recorded | `amendable` |
| Evidence exchange (off-site delivery) | [evidence-exchange/v4.md](evidence-exchange/v4.md) | `draft` | none recorded | `amendable` |
| Evidence Transport | [evidence-transport/v1.md](evidence-transport/v1.md) | `draft` | authority (evidence-authority) `shipped` in ingest-v0.1.0, `non-conforming` at assessed implementation snapshot `43f03e8` (1 divergence), gateway `implemented-unreleased`, `unassessed` | `frozen` (2026-10-01), audit `complete` |
| Evidence Transport | [evidence-transport/v2.md](evidence-transport/v2.md) | `draft` | authority (evidence-authority) `shipped` in ingest-v0.1.0, `partial` at assessed implementation snapshot `43f03e8` (4 missing requirements), gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-10-01), audit `complete` |
| Evidence Transport | [evidence-transport/v3.md](evidence-transport/v3.md) | `draft` | none recorded | `amendable` |
| Firmware commands | [firmware-commands/v1.md](firmware-commands/v1.md) | `draft` | producer (runtime) `shipped` in v2.1.0, claimed, `unassessed`, consumer (edge-firmware) `implemented-unreleased`, `unassessed` | `frozen` (2026-07-17), audit `complete` |
| Firmware commands | [firmware-commands/v2.md](firmware-commands/v2.md) | `draft` | producer (runtime) `shipped` in v2.5.2, `unassessed`, consumer (edge-firmware) `implemented-unreleased`, `unassessed` | `frozen` (2026-12-07), audit `pending` |
| Firmware commands (signature suite) | [firmware-commands/v3.md](firmware-commands/v3.md) | `draft` | none recorded | `amendable` |
| Firmware command results | [firmware-command-result/v1.md](firmware-command-result/v1.md) | `draft` | none recorded | `amendable` |
| Firmware MQTT transport-identity provisioning | [firmware-mqtt-provisioning/v1.md](firmware-mqtt-provisioning/v1.md) | `draft` | issuer (runtime) `shipped` in v2.1.0, claimed, `unassessed`, consumer (edge-firmware) `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-07-23), audit `complete` |
| Firmware MQTT transport-identity provisioning (certificate lifecycle) | [firmware-mqtt-provisioning/v2.md](firmware-mqtt-provisioning/v2.md) | `draft` | none recorded | `amendable` |
| Firmware telemetry / evidence Layer 1 | [firmware-telemetry/v1.md](firmware-telemetry/v1.md) | `draft` | producer (edge-firmware) `implemented-unreleased`, claimed, `unassessed`, verifier (runtime) `shipped` in v2.1.0, claimed, `unassessed`, verifier (sdk-python) `implemented-unreleased`, `unassessed`, verifier (evidence-authority) `shipped` in ingest-v0.1.0, `unassessed` | `frozen` (2026-07-16), audit `complete` |
| Firmware telemetry / evidence Layer 1 | [firmware-telemetry/v2.md](firmware-telemetry/v2.md) | `draft` | verifier (runtime) `shipped` in v2.5.2, `unassessed`, producer (edge-firmware) `implemented-unreleased`, `unassessed` | `frozen` (2026-12-07), audit `complete` |
| Firmware telemetry / evidence Layer 1 (signature suite) | [firmware-telemetry/v3.md](firmware-telemetry/v3.md) | `draft` | verifier (runtime) `implemented-unreleased`, `unassessed` | `amendable` |
| Gateway API | [gateway-api/v1.md](gateway-api/v1.md) | `draft` | runtime `shipped` in v1.0.0, `unassessed`, gateway `implemented-unreleased`, claimed, `unassessed`, consumer (sdk-python) `implemented-unreleased`, `unassessed` | `frozen` (2026-06-04), audit `complete` |
| Gateway API | [gateway-api/v2.md](gateway-api/v2.md) | `draft` | producer (runtime) `shipped` in v2.5.2, `unassessed`, gateway `shipped` in v1.0.0-rc.1, claimed, `unassessed` | `frozen` (2026-12-02), audit `pending` |
| Gateway API (next) | [gateway-api/v3.md](gateway-api/v3.md) | `draft` | gateway `implemented-unreleased`, `unassessed` | `amendable` |
| Gateway cloud hop | [gateway-cloud-hop/v1.md](gateway-cloud-hop/v1.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-16), audit `pending` |
| Gateway cloud hop (next) | [gateway-cloud-hop/v2.md](gateway-cloud-hop/v2.md) | `draft` | gateway `implemented-unreleased`, `unassessed` | `amendable` |
| Gateway config surface | [gateway-config/v1.md](gateway-config/v1.md) | `draft` | gateway `implemented-unreleased`, `non-conforming` at assessed current snapshot `4c28c93` (1 divergence) | `frozen` (2026-06-09), audit `complete` |
| Gateway config surface | [gateway-config/v2.md](gateway-config/v2.md) | `draft` | gateway `shipped` in v1.0.0, `non-conforming` at assessed implementation snapshot `e75a964` (2 divergences, 3 missing requirements, 1 prior assessment); current `97e1b39` unassessed | `frozen` (2026-12-05), audit `complete` |
| Gateway config surface | [gateway-config/v3.md](gateway-config/v3.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-16), audit `pending` |
| Gateway config surface (next) | [gateway-config/v4.md](gateway-config/v4.md) | `draft` | none recorded | `amendable` |
| Gateway Evidence Carriage | [gateway-evidence-carriage/v1.md](gateway-evidence-carriage/v1.md) | `draft` | gateway `shipped` in v1.0.0-rc.1, claimed, `unassessed` | `frozen` (2026-12-02), audit `complete` |
| Gateway Evidence Carriage (next) | [gateway-evidence-carriage/v2.md](gateway-evidence-carriage/v2.md) | `draft` | gateway `implemented-unreleased`, `unassessed` | `amendable` |
| Gateway Operator Socket | [gateway-operator-socket/v1.md](gateway-operator-socket/v1.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-08), audit `complete` |
| Gateway Operator Socket (next) | [gateway-operator-socket/v2.md](gateway-operator-socket/v2.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-24), audit `complete` |
| Gateway MQTT canonical JSON | [gateway-mqtt-canonical-json/v1.md](gateway-mqtt-canonical-json/v1.md) | `draft` | runtime `shipped` in v2.5.0-rc.3, `unassessed`, gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-08-25), audit `complete` |
| LAN application API | [lan-app-api/v1.md](lan-app-api/v1.md) | `draft` | none recorded | `amendable` |
| LAN application API (signature suite) | [lan-app-api/v2.md](lan-app-api/v2.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-16), audit `pending` |
| LAN application API (offline product session, app notices) | [lan-app-api/v3.md](lan-app-api/v3.md) | `draft` | none recorded | `amendable` |
| Local Interlock policy | [local-interlock/v1.md](local-interlock/v1.md) | `draft` | none recorded | `amendable` |
| Node state | [node-state/v1.md](node-state/v1.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-16), audit `complete` |
| Offline Tier C tokens | [offline-tokens/v1.md](offline-tokens/v1.md) | `draft` | verifier (runtime) `shipped` in v0.9.0-beta.2, `unassessed`, cli `implemented-unreleased`, `unassessed` | `frozen` (2026-05-11), audit `complete` |
| Offline Tier C tokens | [offline-tokens/v2.md](offline-tokens/v2.md) | `draft` | verifier (runtime) `shipped` in v2.5.0-rc.12, claimed, `unassessed` | `frozen` (2026-09-26), audit `complete` |
| Reasoning authority | [reasoning-authority/v1.md](reasoning-authority/v1.md) | `draft` | runtime `implemented-unreleased`, `unassessed` | `amendable` |
| Runtime config surface | [runtime-config/v1.md](runtime-config/v1.md) | `draft` | consumer (runtime) `shipped` in v0.9.0-beta.2, `unassessed` | `frozen` (2026-05-11), audit `complete` |
| Runtime config surface (closed) | [runtime-config/v2.md](runtime-config/v2.md) | `draft` | none recorded | `amendable` |
| Runtime configuration orchestration | [runtime-config-orchestration/v1.md](runtime-config-orchestration/v1.md) | `draft` | none recorded | `amendable` |
| Runtime config signing/install | [runtime-config-signing/v1.md](runtime-config-signing/v1.md) | `draft` | consumer (runtime) `shipped` in v2.0.0, `unassessed` | `frozen` (2026-07-10), audit `complete` |
| Runtime config signing/install (signature suite) | [runtime-config-signing/v2.md](runtime-config-signing/v2.md) | `draft` | none recorded | `amendable` |
| Runtime evidence anchor | [runtime-evidence-anchor/v1.md](runtime-evidence-anchor/v1.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.3, claimed, `unassessed`, verifier (evidence-authority) `shipped` in ingest-v0.1.0, `unassessed` | `frozen` (2026-08-23), audit `complete` |
| Runtime evidence anchor | [runtime-evidence-anchor/v2.md](runtime-evidence-anchor/v2.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.12, claimed, `unassessed` | `frozen` (2026-09-26), audit `complete` |
| Runtime health socket RPC (previous) | [runtime-health/v1.md](runtime-health/v1.md) | `draft` | producer (runtime) `shipped` in v0.9.0-beta.2, `unassessed`, consumer (sdk-python) `implemented-unreleased`, `unassessed`, cli `implemented-unreleased`, `unassessed` | `frozen` (2026-05-11), audit `complete` |
| Runtime health socket RPC | [runtime-health/v2.md](runtime-health/v2.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.3, `non-conforming` at assessed current snapshot `d2aba48` (2 divergences), cli `implemented-unreleased`, `unassessed` | `frozen` (2026-08-25), audit `complete` |
| Runtime health socket RPC | [runtime-health/v3.md](runtime-health/v3.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.12, `non-conforming` at assessed current snapshot `3ec61ee` (2 divergences, 2 prior assessments) | `frozen` (2026-10-01), audit `complete` |
| Runtime health socket RPC | [runtime-health/v4.md](runtime-health/v4.md) | `draft` | producer (runtime) `shipped` in v2.5.2, `unassessed`, consumer (gateway) `shipped` in v1.0.0-rc.1, claimed, `unassessed` | `frozen` (2026-12-02), audit `pending` |
| Runtime health socket RPC (next) | [runtime-health/v5.md](runtime-health/v5.md) | `draft` | consumer (gateway) `implemented-unreleased`, `unassessed` | `amendable` |
| Android runtime mobile payload | [runtime-mobile/v1.md](runtime-mobile/v1.md) | `draft` | producer (runtime) `shipped` in v2.0.0, `unassessed` | `frozen` (2026-07-10), audit `complete` |
| Android runtime payload publication | [runtime-mobile/v2.md](runtime-mobile/v2.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.10, claimed, `unassessed`, verifier (runtime) `shipped` in v2.5.0-rc.10, claimed, `unassessed` | `frozen` (2026-09-16), audit `complete` |
| Runtime posture record | [runtime-posture/v1.md](runtime-posture/v1.md) | `draft` | producer (runtime) `shipped` in v2.5.1, `unassessed`, verifier (gateway) `shipped` in v1.0.0, claimed, `unassessed` | `frozen` (2026-12-05), audit `complete` |
| Runtime posture record (next) | [runtime-posture/v2.md](runtime-posture/v2.md) | `draft` | none recorded | `amendable` |
| Runtime release bundle/install | [runtime-release-bundle/v1.md](runtime-release-bundle/v1.md) | `draft` | producer (runtime) `shipped` in v2.3.0, `unassessed`, consumer (runtime) `shipped` in v2.3.0, `unassessed` | `frozen` (2026-08-13), audit `complete` |
| Runtime release bundle/install (next) | [runtime-release-bundle/v2.md](runtime-release-bundle/v2.md) | `draft` | none recorded | `amendable` |
| Runtime release bundle/install (signature suite) | [runtime-release-bundle/v3.md](runtime-release-bundle/v3.md) | `draft` | none recorded | `amendable` |
| Runtime telemetry HTTP export | [runtime-telemetry/v1.md](runtime-telemetry/v1.md) | `draft` | producer (runtime) `shipped` in v2.0.0, `unassessed` | `frozen` (2026-07-10), audit `complete` |
| Runtime telemetry HTTP export | [runtime-telemetry/v2.md](runtime-telemetry/v2.md) | `draft` | producer (runtime) `shipped` in v2.5.0-rc.10, `unassessed` | `frozen` (2026-09-16), audit `complete` |
| Runtime telemetry HTTP export | [runtime-telemetry/v3.md](runtime-telemetry/v3.md) | `draft` | producer (runtime) `shipped` in v2.5.2, `unassessed` | `frozen` (2026-12-07), audit `pending` |
| Runtime telemetry HTTP export (next) | [runtime-telemetry/v4.md](runtime-telemetry/v4.md) | `draft` | none recorded | `amendable` |
| Safety profile | [safety-profile/v1.md](safety-profile/v1.md) | `draft` | consumer (runtime) `shipped` in v2.5.0-rc.8, `unassessed` | `frozen` (2026-09-07), audit `complete` |
| Safety profile (next) | [safety-profile/v2.md](safety-profile/v2.md) | `draft` | none recorded | `amendable` |
| Safety profile HIL procedure | [safety-profile-hil/v1.md](safety-profile-hil/v1.md) | `draft` | none recorded | `amendable` |
| Safety qualification fixture | [safety-qualification-fixture/v1.md](safety-qualification-fixture/v1.md) | `draft` | none recorded | `amendable` |
| Schema descriptor core | [schema-descriptor/v1.md](schema-descriptor/v1.md) | `draft` | consumer (runtime) `shipped` in v2.5.0-rc.6, `unassessed` | `frozen` (2026-08-29), audit `complete` |
| Schema descriptor core (next) | [schema-descriptor/v2.md](schema-descriptor/v2.md) | `draft` | consumer (runtime) `shipped` in v2.5.2, `unassessed` | `frozen` (2026-12-07), audit `complete` |
| Sensor configuration | [sensor-configuration/v1.md](sensor-configuration/v1.md) | `draft` | consumer (runtime) `shipped` in v2.5.0-rc.6, `unassessed` | `frozen` (2026-08-29), audit `complete` |
| Sensor configuration (next) | [sensor-configuration/v2.md](sensor-configuration/v2.md) | `draft` | consumer (runtime) `shipped` in v2.5.2, claimed, `unassessed` | `frozen` (2026-11-30), audit `pending` |
| Signature suite | [signature-suite/v1.md](signature-suite/v1.md) | `draft` | none recorded | `amendable` |
| Skill signing contract | [signing/v1.md](signing/v1.md) | `draft` | verifier (runtime) `shipped` in v1.0.0, `non-conforming` at assessed implementation snapshot `1411814` (1 divergence); current `d2aba48` unassessed, issuer (skills-hub) `implemented-unreleased`, `unassessed`, verifier (sdk-python) `implemented-unreleased`, `unassessed` | `frozen` (2026-06-12), audit `complete` |
| Skill signing contract | [signing/v2.md](signing/v2.md) | `draft` | none recorded | `amendable` |
| Skill signing (signature suite) | [signing/v3.md](signing/v3.md) | `draft` | none recorded | `amendable` |
| Skill hook isolation | [skill-hook-isolation/v1.md](skill-hook-isolation/v1.md) | `draft` | none recorded | `amendable` |
| Skills Hub API | [skills-hub-api/v1.md](skills-hub-api/v1.md) | `draft` | none recorded | `amendable` |
| Skill package format (previous) | [skills-package/v1.md](skills-package/v1.md) | `draft` | consumer (runtime) `shipped` in v0.9.0-beta.1, `unassessed`, producer (sdk-python) `implemented-unreleased`, `unassessed`, consumer (skills-hub) `implemented-unreleased`, `unassessed` | `frozen` (2026-05-08), audit `complete` |
| Skill package format | [skills-package/v2.md](skills-package/v2.md) | `draft` | consumer (runtime) `shipped` in v2.4.0-rc.3, `unassessed` | `frozen` (2026-08-17), audit `complete` |
| Skill package format (next) | [skills-package/v3.md](skills-package/v3.md) | `draft` | none recorded | `amendable` |
| Skill package format (signature suite) | [skills-package/v4.md](skills-package/v4.md) | `draft` | none recorded | `amendable` |
| Supply transfer | [supply-transfer/v1.md](supply-transfer/v1.md) | `draft` | none recorded | `amendable` |
| Tier C Approval | [tier-c-approval/v1.md](tier-c-approval/v1.md) | `draft` | runtime `shipped` in v2.5.0-rc.12, `unassessed` | `frozen` (2026-10-01), audit `complete` |
| Tier C Approval (next) | [tier-c-approval/v2.md](tier-c-approval/v2.md) | `draft` | none recorded | `amendable` |
| Tier C approver registry | [tier-c-approvers/v1.md](tier-c-approvers/v1.md) | `draft` | runtime `shipped` in v2.5.2, `unassessed` | `frozen` (2026-12-07), audit `complete` |
| Tier C approver registry (signature suite) | [tier-c-approvers/v2.md](tier-c-approvers/v2.md) | `draft` | none recorded | `amendable` |
| Transport security | [transport-security/v1.md](transport-security/v1.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-08), audit `complete` |
| Webhook bridge | [webhook-bridge/v1.md](webhook-bridge/v1.md) | `draft` | gateway `implemented-unreleased`, claimed, `unassessed` | `frozen` (2026-12-16), audit `complete` |
| Webhook bridge (next) | [webhook-bridge/v2.md](webhook-bridge/v2.md) | `draft` | none recorded | `amendable` |

Companion documents carry no record of their own; see
[VERSIONING.md](VERSIONING.md#companion-documents):

- [safety-profile/ratification.md](safety-profile/ratification.md): the six
  arguments a dossier must close before a profile's status may flip, and who
  decides.
- [safety-qualification-fixture/procedure.md](safety-qualification-fixture/procedure.md):
  how a supervised session is conducted, and the source of the fixture
  exposure ceilings.
- [safety-qualification-fixture/hazard-session.md](safety-qualification-fixture/hazard-session.md):
  discrimination and protection runs for the trip-point argument; unreviewed.

## Gaps

- Open gaps: [gaps/open.md](gaps/open.md)
- Resolved gaps: [gaps/resolved.md](gaps/resolved.md)

## Governance

- Contribution policy: [CONTRIBUTING.md](CONTRIBUTING.md)
- Versioning policy: [VERSIONING.md](VERSIONING.md)
- Security policy: [SECURITY.md](SECURITY.md)
