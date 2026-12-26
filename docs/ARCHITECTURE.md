# rePHONENT Architecture Overview

**Status:** Concept baseline; interfaces are not yet implemented.

## 1. Architectural boundary

rePHONENT is a mobile product layer built on an independently maintained upstream foundation:

- **Upstream layer — LiberNT:** kernel, HAL, boot infrastructure, drivers, system libraries, and existing operating-system components.
- **Mobile platform layer — rePHONENT:** mobile-oriented services, hardware integration, lifecycle, permissions, package management, and device configuration.
- **Experience layer — Lumia-inspired shell:** Lock Screen, Start Screen, Live Tiles, app navigation, notifications, and system UI.
- **Application layer:** native mobile applications and, later, DMAF-based adapted applications.

The mobile layer must not silently assume that an upstream desktop capability is already suitable for a phone.

## 2. Conceptual component map

```text
+------------------------------------------------------+
|                 Applications                         |
|       Native Apps             DMAF Apps               |
+------------------------------------------------------+
|              Lumia-inspired Shell                    |
| Lock Screen | Start | Live Tiles | All Apps | UI      |
+------------------------------------------------------+
|               Mobile Platform Services               |
| App Lifecycle | Notifications | Permissions | Power  |
| Package Manager | Settings | Accounts | Connectivity  |
+------------------------------------------------------+
|              Mobile Hardware Abstraction             |
| Display | Touch | Audio | Camera | Sensors | Modem    |
| Storage | USB | I2C | SPI | GPIO | Battery | Thermal  |
+------------------------------------------------------+
|             LiberNT Upstream Foundation               |
| Kernel | HAL | Boot | Drivers | System Components     |
+------------------------------------------------------+
|                   ARM64 Hardware                      |
+------------------------------------------------------+
```

This is a logical target architecture, not a claim that these components currently exist.

## 3. Hardware abstraction requirements

Each hardware interface must document:
- supported device or board identifiers;
- bus and firmware dependencies;
- driver source and license;
- initialization and shutdown sequence;
- interrupt and concurrency behavior;
- power-state behavior;
- test coverage and known limitations.

The first hardware audit should prioritize boot, display, touch, storage, serial debugging, and power control. Cellular, camera, sensors, and audio follow according to the selected target device.

## 4. Mobile service requirements

The platform service design must eventually cover:

- **Application lifecycle:** launch, foreground, background, suspension, termination, and restoration.
- **Input and display:** touch events, orientation, density, scaling, accessibility, and multi-window policy.
- **Notifications:** delivery, grouping, priority, and user controls.
- **Permissions and security:** explicit access to sensitive hardware and user data.
- **Power:** battery state, charging, thermal constraints, background limits, suspend, and resume.
- **Connectivity:** Wi-Fi, Bluetooth, cellular data, SIM and telephony where hardware and drivers permit.
- **Package management:** installation, signing, updates, rollback, and removal.

These are requirements for investigation and design, not implemented features.

## 5. Shell experience principles

The shell's primary experience reference is **Windows Phone 8.1 Update 2 (GDR2)**, with **Nokia Lumia Denim** providing the device-generation context. This is a design reference only; rePHONENT will use an independent native implementation.

- The Start Screen and Live Tiles should form the central, glanceable home experience.
- Typography, spacing, and content hierarchy should retain the clarity of the Lumia-era interface.
- Lock Screen, app list, Settings, and notification surfaces should feel like one coherent system.
- Navigation should be touch-first, predictable, and gesture-aware.
- Motion should communicate state and spatial relationships without delaying interaction.
- Themes and accent customization should preserve readable contrast and accessibility.
- Layouts must adapt to different resolutions and aspect ratios without stretching content.

Detailed visual and interaction guidance is maintained in [DESIGN-LANGUAGE.md](DESIGN-LANGUAGE.md).

## 6. VM-first development and validation

The intended development path uses **reVPHONENT**, an Android-hosted virtual machine environment, to run rePHONENT as an ARM64 guest on an Android smartphone before physical target-device integration.

The host/guest boundary is explicit:
- Android remains the host operating system and owns the physical device's kernel and hardware drivers.
- reVPHONENT manages the guest VM and presents virtual hardware to rePHONENT.
- rePHONENT runs against the virtual machine's exposed devices and guest interfaces.
- Access to host GPU, audio, sensors, networking, and other peripherals is conditional on backend support and Android permissions/interfaces.

VM testing can validate guest boot, system services, virtual storage, virtual display, input paths, application lifecycle, and repeatable regression scenarios. It cannot prove that rePHONENT has native drivers for a future phone. Physical-device integration remains a separate stage.

See [RE-VPHONENT-VM.md](RE-VPHONENT-VM.md) for the VM environment specification. The shared platform contracts and edition-specific hardware boundaries are tracked in [FEATURE-COMPATIBILITY-MATRIX.md](FEATURE-COMPATIBILITY-MATRIX.md).

## 7. DMAF boundary

DMAF is a future adaptation framework, not a compatibility promise. Its purpose is to let selected desktop application models present mobile-appropriate layouts and interaction patterns.

The framework must define which application APIs it can adapt, which behaviors require application changes, and which desktop behaviors cannot be represented safely or usefully on mobile.

## 8. Dual-edition compatibility boundary

rePHONENT targets two separately qualified Release 1.0 editions: VM Edition and Physical Device Edition. Shared application APIs, package semantics, shell behavior, security principles, and capability discovery should remain consistent where practical. Boot, display, input, storage, connectivity, power, recovery, and peripheral implementations may differ according to virtual or native hardware.

A feature is not considered supported merely because an API or device abstraction is specified. Engineering records must distinguish specified, implemented, VM tested, and physical tested states. The VM Edition cannot certify native hardware support, and physical-device tests do not certify reVPHONENT host compatibility.

See [FEATURE-COMPATIBILITY-MATRIX.md](FEATURE-COMPATIBILITY-MATRIX.md) for the full feature boundary and release evidence policy. The runtime discovery model is specified in [CAPABILITY-REGISTRY.md](CAPABILITY-REGISTRY.md).

## 9. Open decisions

The following decisions remain intentionally unresolved:
- first physical target device;
- Android VM backend and minimum host capabilities;
- guest firmware and virtual machine machine profile;
- graphics/compositor implementation strategy;
- mobile application ABI and package format;
- service isolation and IPC model;
- modem and telephony stack;
- native application toolkit;
- DMAF source application models;
- release and update mechanism.

Decisions should be recorded only after source and hardware feasibility evidence is available.

## 10. Application ecosystem boundary

The planned application ecosystem is specified separately in [ECOSYSTEM.md](ECOSYSTEM.md). Its principal components are:

- **Store:** marketplace and package-distribution client.
- **`.rppnt`:** native application package container.
- **rePHONENT SDK:** application APIs, templates, build tools, and package tooling.
- **rePIF:** common input abstraction for touch, game controllers, keyboard, mouse, and supported HID devices.
- **rePTC:** configurable virtual touch-controller layer built on rePIF.

These names describe planned components. They do not imply that the package manager, runtime, SDK, marketplace, or controller services are implemented.
