# rePHONENT

![rePHONENT logo](https://raw.githubusercontent.com/yogiags56/rePHONENT/main/assets/rephonent-logo.svg?v=847afbd188404af8b4ac2e10f2470f174c3e13a4)

> **rePHONENT** is an experimental mobile operating-system project built on [LiberNT](https://github.com/LiberNT/LiberNT), with a smartphone-oriented system architecture and an experience inspired specifically by **Windows Phone 8.1 Update 2 (GDR2)** and the **Nokia Lumia Denim** generation.

The goal is to investigate and build a genuinely mobile operating system—not merely scale a desktop interface down to a phone display. Windows Phone is a design and experience reference, not a compatibility target or an implementation dependency.

## Project identity

| Area | Direction |
| --- | --- |
| Product name | rePHONENT |
| Upstream foundation | [LiberNT](https://github.com/LiberNT/LiberNT) |
| Initial architecture target | ARM64 (subject to board and driver audit) |
| Primary experience reference | Windows Phone 8.1 Update 2 (GDR2) |
| Device-era / visual reference | Nokia Lumia Denim |
| Android-hosted VM environment | reVPHONENT |
| Application marketplace | Store |
| Application package | `.rppnt` |
| Development toolkit | rePHONENT SDK |
| Touch controller | rePTC — rePHONENT Touch Controller |
| Input framework | rePIF — rePHONENT Input Framework |
| Adaptive application framework | DMAF — Desktop-to-Mobile Adaptive Application Framework |

## Release strategy — Dual Release

rePHONENT targets **two separately qualified Release 1.0 editions**:

- **VM Edition:** rePHONENT runs as an ARM64 guest inside reVPHONENT on explicitly tested Android host devices and VM configurations.
- **Physical Device Edition:** rePHONENT runs natively on explicitly supported physical hardware, with device-specific boot, driver, power, and recovery validation.

The editions share the rePHONENT product direction and core platform where practical, but have independent compatibility matrices, validation evidence, release gates, and potentially different release dates. Passing the VM Edition release gate does not qualify the Physical Device Edition, and passing the physical-device gate does not qualify the VM Edition.

An edition may be designated **1.0** only after it independently meets its release criteria. If one edition is ready first, it may ship while the other remains in development. The project will identify the edition and its tested configurations in every release announcement and artifact.

See the [Development Roadmap](docs/ROADMAP.md) for the separate VM Edition and Physical Device Edition qualification tracks. The [Feature & Compatibility Matrix](docs/FEATURE-COMPATIBILITY-MATRIX.md) defines shared platform contracts and edition-specific hardware boundaries. The [Capability Registry Specification](docs/CAPABILITY-REGISTRY.md) defines how the running system and applications discover verified capabilities.

## Project principles

1. **Mobile-first interaction:** touch, compact layouts, gestures, and one-handed use are first-class requirements.
2. **Native system architecture:** define mobile services and hardware interfaces explicitly instead of assuming desktop components are phone-ready.
3. **Upstream separation:** keep LiberNT as the upstream operating-system foundation and maintain the rePHONENT mobile product layer in this repository.
4. **Evidence-based compatibility:** distinguish upstream capabilities, audited capabilities, implemented features, and hardware-tested features.
5. **Open development:** document design decisions, interfaces, limitations, and test results.
6. **Independent ecosystem:** define the rePHONENT application package, SDK, Store, and input APIs as a coherent platform, subject to implementation and licensing review.
7. **VM-first validation:** develop and validate the guest OS in reVPHONENT on Android before moving to physical target-device integration, without treating VM results as proof of native hardware support.
8. **Edition-specific release quality:** qualify and publish VM and physical-device editions against separate, explicit test requirements.

## Design direction

The intended experience takes **Windows Phone 8.1 Update 2 (GDR2)** as its primary software reference, with **Nokia Lumia Denim** as the device-generation and Lumia experience reference. The design language should preserve the distinctive Lumia-era character: typography-led layouts, the Start Screen, Live Tiles, concise system surfaces, and purposeful motion.

This is an inspiration baseline, not a promise to reproduce Microsoft's software or support Windows Phone applications. The visual and interaction principles are documented in [Design Language](docs/DESIGN-LANGUAGE.md).

## reVPHONENT — Android VM environment

**reVPHONENT** is the planned Android-hosted virtual machine environment for running rePHONENT as an ARM64 guest operating system on Android smartphones. Android remains the host operating system; rePHONENT runs inside an isolated guest environment.

The goal is to use the smartphone's available compute, memory, display, and input capabilities for development and testing without replacing or flashing the Android host. Access to GPU, audio, sensors, networking, and other devices depends on the selected virtualization backend and Android's permitted interfaces. VM testing does not replace physical-device driver validation.

See [reVPHONENT VM Environment](docs/RE-VPHONENT-VM.md) for the conceptual architecture and validation boundaries.

## Ecosystem

- **Store:** the planned official marketplace for discovering, installing, updating, and removing applications.
- **`.rppnt`:** the planned native application package format. It is a package container, not an executable format by itself.
- **rePHONENT SDK:** the planned developer toolkit for building native applications and packaging them as `.rppnt`.
- **rePTC:** the planned virtual touch-controller system for games and other applications.
- **rePIF:** the planned common input framework for touch, physical controllers, keyboard, mouse, and supported USB/Bluetooth HID devices.
- **Steam integration:** a research direction. Streaming through an officially supported Steam Link path is distinct from running PC games locally; neither is claimed as implemented.

See [Ecosystem specification](docs/ECOSYSTEM.md) for the current conceptual boundaries and non-goals.

## Current status

The repository remains at the documentation and feasibility stage. reVPHONENT is a planned environment, not a working VM application. No smartphone-ready build, supported phone list, working mobile shell, application Store, `.rppnt` installer, SDK, or controller stack is claimed at this time.

The first engineering priority remains an ARM64 source and platform audit of LiberNT, followed by definition of the reVPHONENT VM architecture and a reproducible guest boot path. Physical target-device integration follows VM validation and requires its own hardware-specific work. The Dual Release strategy is a release plan, not a claim that either edition is already implemented or qualified.

See:
- [Roadmap](docs/ROADMAP.md)
- [Feature & Compatibility Matrix](docs/FEATURE-COMPATIBILITY-MATRIX.md)
- [Capability Registry Specification](docs/CAPABILITY-REGISTRY.md)
- [Architecture overview](docs/ARCHITECTURE.md)
- [Design Language](docs/DESIGN-LANGUAGE.md)
- [reVPHONENT VM Environment](docs/RE-VPHONENT-VM.md)
- [Android Host Feasibility](docs/ANDROID-HOST-FEASIBILITY.md)
- [Ecosystem specification](docs/ECOSYSTEM.md)
- [LiberNT ARM64 feasibility audit](docs/LIBERNT-ARM64-AUDIT.md)

## Upstream and licensing

LiberNT is a separate upstream project. Its repository identifies the main project license as GNU GPL-3.0 and notes that inherited components may carry their own licenses. Before copying, modifying, linking, or redistributing upstream components, inspect the applicable file headers, notices, component licenses, and trademark guidance.

This repository does not claim affiliation with or endorsement by the LiberNT contributors or Microsoft. Windows and Windows Phone are trademarks of Microsoft Corporation. Product naming, visual assets, and branding for rePHONENT are independently developed.

Third-party service clients (including any potential Steam integration) must use permitted APIs, SDKs, protocols, and distribution terms. rePHONENT must not imply endorsement by service providers or bypass subscriptions, DRM, advertising, or access restrictions.

## Contributions and status labels

When documenting a feature, use one of these labels:

- **Upstream:** present in the upstream LiberNT project.
- **Audited:** verified in source or documentation for a specific revision.
- **Implemented:** added in this repository or an identified integration branch.
- **Tested:** verified by a reproducible test; include hardware or emulator details.
- **Planned:** an approved design direction that is not yet implemented.
- **Blocked:** a known dependency or missing capability prevents progress.

Do not describe a feature as supported merely because its CPU architecture is supported.
