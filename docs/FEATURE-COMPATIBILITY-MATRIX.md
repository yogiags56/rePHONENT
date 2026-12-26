# rePHONENT Feature & Compatibility Matrix

**Status:** Planning specification; no feature in this document is claimed as implemented.  
**Release model:** Dual Release — VM Edition and Physical Device Edition  
**Architecture target:** ARM64, subject to upstream and target-device validation

This document defines which capabilities belong to the shared rePHONENT platform and which depend on the execution edition. It is a planning and test-classification document, not a support declaration.

## 1. Edition definitions

- **VM Edition:** rePHONENT runs as an ARM64 guest inside reVPHONENT. Android remains the host OS and owns physical device drivers. The guest sees only virtual devices and host interfaces deliberately exposed by the selected backend.
- **Physical Device Edition:** rePHONENT boots natively on a specifically supported physical target. It relies on the target's boot chain, native drivers, firmware interfaces, and power-management implementation.

A feature marked **Shared** means both editions should expose a consistent platform contract where technically practical. It does not require identical implementation, binaries, or low-level drivers.

## 2. Capability classifications

| Classification | Meaning |
|---|---|
| Shared platform | Common API, service behavior, UX, or application contract intended for both editions |
| VM-specific | Depends on reVPHONENT, virtual hardware, Android host integration, or VM lifecycle |
| Physical-specific | Depends on native boot, target hardware, firmware, or device drivers |
| Conditional | Available only when the specific host/backend or physical target exposes and validates it |
| Simulated / unavailable | May be stubbed or simulated for development; must not be advertised as real hardware support |

## 3. Feature matrix

| Feature area | Shared platform contract | VM Edition implementation boundary | Physical Device Edition implementation boundary |
|---|---|---|---|
| Boot and startup | Common startup state, diagnostics, and recovery expectations | Guest firmware, virtual machine profile, reVPHONENT lifecycle | Native boot chain, firmware, bootloader and device recovery |
| Kernel and ARM64 | ARM64 platform requirements and upstream revision tracking | Guest kernel/HAL configuration for virtual hardware | Kernel/HAL and board support for each target |
| Display and compositor | Common display server/compositor and scaling model | Virtual display adapter and Android host presentation | Native display controller, panel, modes and brightness |
| Touch and input | Common event model, focus, gestures and accessibility | Android input forwarding and virtual input devices | Native touchscreen, buttons, HID and interrupt path |
| Storage | Common filesystem, package and persistence semantics | Virtual block devices and guest disk images | Native UFS/eMMC/other storage controller and partition layout |
| Networking | Common network service and application-facing APIs | Virtual NIC, backend networking and host restrictions | Native Wi-Fi, Bluetooth and cellular drivers |
| Audio | Common audio service and app-facing API | Virtual audio device or supported host audio bridge | Native codec, amplifier, routing, microphone and speaker support |
| Camera | Common capture API and permissions | Unavailable by default; optional host bridge only after feasibility and privacy review | Native camera sensors, ISP, drivers and camera pipeline |
| Sensors and location | Common sensor/location API and permission model | Unavailable or simulated unless a permitted host interface is implemented and validated | Native sensor, GNSS and location stack for target |
| Cellular and telephony | Common service/API design, where implemented | Normally simulated or unavailable; no modem passthrough assumption | Native modem, SIM/eSIM, radio interface and telephony stack |
| Battery and charging | Common power-state and battery API | Host telemetry may be exposed conditionally; guest values must be labelled as host-derived | Native battery gauge, charger, thermal and power drivers |
| Thermal management | Common thermal policy interfaces | Host thermal monitoring and VM resource throttling where available | Native thermal sensors, zones, throttling and cooling policy |
| Suspend and resume | Common lifecycle expectations | Guest pause/resume and host process lifecycle; not equivalent to device sleep | Native platform suspend/resume, wake sources and device restoration |
| Security and permissions | Common identity, permission, signing and isolation policy | Guest isolation plus Android host security boundary; no assumption of perfect isolation | Native secure boot, key storage, access control and device security |
| Applications and packages | Package identity, manifest, signing and lifecycle contract | Guest ARM64 runtime and virtual-device capability profile | Native ARM64 runtime and physical-device capability profile |
| Store | Common catalogue, package metadata and update policy | Download/install inside guest; host networking and storage constraints apply | Native package installation and device update/recovery constraints |
| SDK and developer tools | Common APIs, package tooling and diagnostics | VM profile, virtual-device testing and host integration tools | Device-target profiles, hardware diagnostics and native deployment tools |
| rePIF input framework | Common input abstraction and mapping behavior | Virtualized touch/controller/keyboard/mouse input | Native touch, buttons, USB/Bluetooth HID and controller input |
| rePTC touch controller | Common configurable virtual control profiles | Rendered as guest UI; Android touch events forwarded by reVPHONENT | Rendered as native shell/app UI and driven by native touch stack |
| DMAF | Common adaptive application model and declared capabilities | Adapted layout within guest display/input constraints | Adapted layout with physical screen, input and hardware capabilities |
| Updates and recovery | Common release identity, integrity checks and rollback policy | VM image, guest data and host app update/recovery procedures | Device image, boot slots/recovery mechanism and device-specific procedures |

## 4. Shared platform contract

The following should remain consistent across editions unless a documented technical constraint requires divergence:

1. Application identity, package manifest semantics, signing and permission declarations.
2. Application lifecycle concepts, navigation model, notifications and settings behavior.
3. rePHONENT design language, shell interaction model and accessibility expectations.
4. Store metadata, versioning, update policy and package trust model.
5. rePIF event semantics and rePTC control-profile format.
6. SDK API versioning and documented capability discovery.
7. Security principles, privacy expectations and user-facing disclosure.

Shared contracts do not mean every feature must be available on every device. Applications and services must query declared capabilities and handle absent devices gracefully.

## 5. Application compatibility policy

A .rppnt package should declare:

- minimum rePHONENT platform/API version;
- CPU architecture and executable ABI;
- required and optional capabilities;
- display/input adaptation requirements;
- permission requests;
- edition constraints, only when a genuine technical dependency exists.

**Default policy:** a package targeting the shared ARM64 application ABI and shared APIs may be eligible for both editions. Eligibility is not a guarantee of identical behavior. Store and runtime compatibility checks must compare package requirements against the capability profile of the actual edition and target.

Apps must distinguish:
- **Required capability:** installation or execution must be blocked or the app must clearly explain the missing requirement.
- **Optional capability:** app must provide a useful fallback.
- **Simulated capability:** must be disclosed and must not be represented as physical hardware.

Do not create separate VM and physical package formats merely because their device drivers differ. Edition-specific packages should be introduced only when ABI, runtime, security, or genuine hardware requirements make a single package impractical.

## 6. Capability discovery

The platform should expose a versioned capability registry to system services, Store, SDK, and applications. At minimum, each capability record should identify:

- stable capability identifier and API version;
- availability: present, absent, simulated, or unknown;
- provider: virtual device, host bridge, or native device;
- implementation/driver identity where appropriate;
- permission and security requirements;
- validation status and target configuration.

Unknown must never be treated as present. A device being visible to the guest or kernel is not sufficient evidence that the full feature works.

## 7. Validation labels and evidence

Every capability must carry an evidence label in engineering records:

- **Specified:** contract documented, no implementation implied.
- **Implemented:** code exists in a named revision.
- **VM Tested:** tested in a named reVPHONENT configuration, with Android host and backend recorded.
- **Physical Tested:** tested on an exact device model and hardware/firmware configuration.
- **Limited:** works only with documented restrictions.
- **Simulated:** behavior is emulated or supplied by test fixtures.
- **Unavailable:** not implemented or not exposed.
- **Blocked:** dependency prevents implementation or validation.

VM Tested and Physical Tested are separate labels. Neither implies the other.

## 8. Release 1.0 minimum evidence

### VM Edition

- Reproducible guest boot and shutdown on every advertised host/backend profile.
- Validated virtual display, input, storage, networking and audio to the extent advertised.
- Guest persistence, application lifecycle, crash recovery and update/rollback tests.
- Documented host resource use, thermal behavior, battery impact and known host limitations.
- Explicit disclosure for simulated or unavailable camera, sensors, location, cellular, battery and other host-dependent features.
- Supported Android host, build, backend, VM profile and guest image matrix.

### Physical Device Edition

- Reproducible native boot and recovery for every advertised target.
- Validated native display, touch, storage, connectivity, audio and all other advertised device capabilities.
- Validated battery, charging, thermal, suspend/resume and essential power behavior.
- Device-specific security, update, rollback and recovery procedures.
- Supported model, hardware revision, firmware/boot-chain and driver matrix.
- No generic smartphone compatibility claim based on ARM64 support alone.

## 9. Non-goals and safeguards

- VM Edition is not a shortcut for claiming native phone hardware support.
- Physical Device Edition is not required to reproduce Android host integration.
- Android host APIs and peripherals are not assumed to be accessible to ordinary applications or guests.
- A simulated modem, sensor, camera or battery must not be presented as a working physical device.
- The same feature name across editions does not prove equivalent implementation or certification.
- Release readiness must be based on reproducible tests, not feature checklists alone.

## 10. Related documents

- [Development Roadmap](ROADMAP.md)
- [Architecture Overview](ARCHITECTURE.md)
- [Capability Registry Specification](CAPABILITY-REGISTRY.md)
- [Ecosystem Specification](ECOSYSTEM.md)
- [reVPHONENT VM Environment](RE-VPHONENT-VM.md)
- [Android Host Feasibility](ANDROID-HOST-FEASIBILITY.md)
