# rePHONENT Capability Registry Specification

**Status:** Initial design specification; no registry service or API is implemented yet.  
**Applies to:** VM Edition and Physical Device Edition  
**Related:** [Feature & Compatibility Matrix](FEATURE-COMPATIBILITY-MATRIX.md), [Architecture Overview](ARCHITECTURE.md), [Ecosystem Specification](ECOSYSTEM.md)

## 1. Purpose

The Capability Registry is the authoritative, queryable description of the features and device interfaces available to the running rePHONENT instance.

It allows the shell, system services, Store, SDK, and applications to make decisions based on verified runtime capabilities instead of assuming that a feature exists because an API is defined or a device is visible.

The registry must work across both release editions:

- **VM Edition:** reports guest-visible virtual devices and explicitly exposed host bridges. It must not imply that the guest owns or directly controls the Android host's physical hardware.
- **Physical Device Edition:** reports native devices and services that have been discovered and validated on the specific target.

This document defines data semantics and behavior. It does not select an implementation language, IPC mechanism, storage format, or final API ABI.

## 2. Core design principles

1. **Discover, do not assume.** Unknown capability state is not equivalent to available.
2. **Separate availability from permission.** A camera can exist while an application is not authorized to use it.
3. **Separate runtime state from test evidence.** A capability may be available at runtime without having passed the project's release validation.
4. **Identify the provider.** Distinguish virtual devices, host bridges, native devices, and software-only services.
5. **Expose limitations.** Partial, simulated, host-derived, or restricted functionality must be explicit.
6. **Version the contract.** Capability identifiers and schemas must remain stable or be migrated through documented API versions.
7. **Minimize sensitive data.** Applications should receive capability information, not raw device identifiers or private host details they do not need.
8. **Fail safely.** If discovery fails or data is stale, report unknown or unavailable rather than silently assuming support.

## 3. Capability record

Every registered capability should have a stable identifier and a structured record. The following fields are proposed:

| Field | Required | Meaning |
|---|---|---|
| `id` | Yes | Stable namespaced identifier, e.g. `org.rephonent.camera.capture` |
| `schema_version` | Yes | Version of the registry record schema |
| `api_version` | Yes | Version of the capability-facing API contract |
| `state` | Yes | Runtime availability: available, unavailable, simulated, or unknown |
| `provider` | Yes | Provider class: native, virtual, host_bridge, or software |
| `edition` | Yes | VM or physical_device |
| `scope` | Yes | system, device, session, or application |
| `permissions` | Yes | Required permission identifiers; empty when none |
| `limitations` | Yes | Explicit limitations; empty when none are known |
| `evidence` | Yes | Validation level and test target reference, if any |
| `source` | No | Non-sensitive driver, service, or backend identity |
| `attributes` | No | Capability-specific, non-sensitive metadata |
| `last_updated` | Yes | Monotonic generation or timestamp for cache invalidation |

Example record (illustrative only):

```json
{
  "id": "org.rephonent.camera.capture",
  "schema_version": 1,
  "api_version": 1,
  "state": "unavailable",
  "provider": "virtual",
  "edition": "vm",
  "scope": "device",
  "permissions": ["camera.capture"],
  "limitations": ["No camera device is exposed to this guest."],
  "evidence": {
    "level": "specified",
    "target": null,
    "reference": null
  },
  "last_updated": 1
}
```

A missing record must be interpreted as **unknown**, not available. The registry should avoid emitting a fabricated record merely to make an unsupported capability appear present.

## 4. Runtime state, provider, and evidence are separate dimensions

### Runtime state

| State | Meaning |
|---|---|
| `available` | Capability is currently exposed and can be attempted subject to permission and operational errors |
| `unavailable` | Capability is not exposed in this configuration |
| `simulated` | A software/test implementation supplies behavior that is not real physical hardware |
| `unknown` | Discovery has not completed, failed, or returned inconclusive information |

### Provider

| Provider | Meaning |
|---|---|
| `native` | Provided by a physical target device through its native system stack |
| `virtual` | Provided by the VM's virtual hardware model |
| `host_bridge` | Explicitly forwarded through a supported host interface |
| `software` | Implemented entirely by a software service, with no claim of physical hardware |

The VM Edition must never label a host-bridged camera, sensor, or battery value as a native guest device. Host-derived data should identify its origin and limitations.

### Evidence level

Evidence describes engineering validation, not momentary runtime availability:

- `specified` — contract documented only.
- `implemented` — implementation exists at a named revision.
- `vm_tested` — tested in a documented reVPHONENT configuration.
- `physical_tested` — tested on an exact physical target configuration.
- `limited` — tested, but with documented restrictions.
- `simulated_tested` — a simulation or test fixture was validated.

A capability may be `available` at runtime while its project evidence remains `implemented`. Do not infer release qualification from runtime state.

## 5. Permission and operational state

The registry describes whether a capability exists. It does not grant access.

The calling application or service must separately determine:

- whether the user or system granted the required permission;
- whether the capability is currently busy or temporarily unavailable;
- whether the application is in an allowed lifecycle state;
- whether policy, privacy, or security restrictions prevent access.

Permission outcomes should use a separate access result, for example: `granted`, `denied`, `not_requested`, or `restricted`. These are not capability states.

A successful capability query is not authorization to access a device. The actual operation must still enforce permissions and security policy.

## 6. Registry service behavior

The future registry service should provide these logical operations:

- **Query one:** retrieve a record by stable capability identifier.
- **Query many:** retrieve a consistent snapshot for a requested set of identifiers.
- **Enumerate:** list capabilities visible to the caller, subject to access policy.
- **Subscribe:** receive change notifications when device availability or provider state changes.
- **Refresh:** request a re-discovery when permitted; applications must not trigger expensive hardware scans without policy control.

The API must return explicit outcomes for not found, unknown, permission restricted, stale snapshot, and service failure. It must not collapse all errors into a boolean.

The registry should support a generation number or equivalent snapshot token. A client can compare generations and refresh cached information when a device is attached, removed, enabled, disabled, or when the VM session changes.

## 7. Edition and provider reporting

### VM Edition

The registry should distinguish at least:

- virtual devices created by the selected VM profile;
- host bridges explicitly implemented by reVPHONENT;
- software-only guest services;
- capabilities that are not exposed to the guest.

Android host hardware must not be enumerated wholesale into the guest registry. Only resources deliberately exposed through a supported interface may be reported.

Host bridge records should identify the bridge provider and state that the resource is host-owned. The guest must not assume direct control over the Android kernel driver.

### Physical Device Edition

The registry should report:

- native devices discovered by the platform;
- driver/service readiness and supported operating modes;
- missing or unsupported device functions;
- board/device-specific limitations.

A device node or enumerated bus function alone does not prove that the user-facing capability works. The service must verify initialization and operational readiness before reporting it as available.

## 8. Capability identifier conventions

Use stable reverse-domain identifiers under the rePHONENT namespace. Identifiers should describe the capability, not a particular chipset or implementation.

Examples:

- `org.rephonent.display.output`
- `org.rephonent.input.touch`
- `org.rephonent.storage.block`
- `org.rephonent.network.ip`
- `org.rephonent.audio.output`
- `org.rephonent.camera.capture`
- `org.rephonent.sensor.accelerometer`
- `org.rephonent.location.position`
- `org.rephonent.telephony.voice`
- `org.rephonent.power.battery`
- `org.rephonent.power.thermal`
- `org.rephonent.controller.gamepad`

Once published, an identifier must not be silently repurposed. Breaking semantic changes require a new API version or a new identifier and a documented migration path.

## 9. Application and Store integration

The SDK should expose typed capability queries and safe fallback patterns. Applications should declare:

- required capabilities;
- optional capabilities;
- permissions required to use each capability;
- fallback behavior when optional capabilities are absent.

Store compatibility checks should compare the package manifest with the capability profile of the actual edition and target configuration. Store may warn or block installation based on declared requirements, but runtime checks remain mandatory because devices can change after installation.

The package format should not encode assumptions that all VM Edition or all Physical Device Edition installations have identical hardware. Capability discovery remains a runtime responsibility.

## 10. Security and privacy requirements

- Do not expose raw serial numbers, IMEI, SIM identifiers, precise location, or unrelated host metadata through generic capability records.
- Require explicit permission and access checks for sensitive capabilities such as camera, microphone, location, and telephony.
- Do not allow untrusted applications to register or overwrite system capability records.
- Authenticate registry clients and restrict enumeration according to caller identity and policy.
- Validate host-bridge requests at both the Android host and guest boundary.
- Treat capability metadata received from a virtual device or host bridge as untrusted input.
- Log security-relevant changes without recording sensitive payloads unnecessarily.

## 11. Testing requirements

The registry implementation must eventually test:

- unknown state before discovery completes;
- available and unavailable transitions;
- simulated versus real provider reporting;
- virtual versus host-bridge versus native provider classification;
- permission denial independent of capability availability;
- device attach/remove and VM pause/resume transitions;
- stale cache and generation invalidation;
- malformed or untrusted provider records;
- application behavior when required or optional capabilities are absent;
- privacy filtering for sensitive device metadata.

## 12. Release 1.0 requirements

### VM Edition

- Registry reports the guest's virtual hardware profile accurately.
- Host bridges are explicitly identified and only listed when implemented and accessible.
- Unexposed Android host peripherals are not reported as guest capabilities.
- Simulated and unavailable devices are clearly distinguished.
- Registry behavior is tested across every advertised VM profile.

### Physical Device Edition

- Registry reports native capabilities only after driver/service readiness checks.
- Unsupported or partially working hardware is accurately represented.
- Device-specific capability profiles are published for each supported target.
- Registry behavior is tested across each advertised hardware and firmware configuration.

Both editions must expose compatible query semantics and stable shared capability identifiers wherever the underlying feature is part of the common platform contract.

## 13. Open design decisions

The following remain open until implementation feasibility is investigated:

- registry service process and trust boundary;
- IPC and client binding mechanism;
- schema serialization and wire format;
- persistent versus generated capability records;
- event delivery and subscription lifecycle;
- capability profile packaging and version negotiation;
- exact permission identifiers and policy integration;
- boot-time discovery ordering and timeout policy.

Do not select an IPC framework or claim a stable public ABI before the service model and security boundaries are designed.

## 14. Related documents

- [Feature & Compatibility Matrix](FEATURE-COMPATIBILITY-MATRIX.md)
- [Development Roadmap](ROADMAP.md)
- [Architecture Overview](ARCHITECTURE.md)
- [Ecosystem Specification](ECOSYSTEM.md)
- [reVPHONENT VM Environment](RE-VPHONENT-VM.md)
- [Android Host Feasibility](ANDROID-HOST-FEASIBILITY.md)
