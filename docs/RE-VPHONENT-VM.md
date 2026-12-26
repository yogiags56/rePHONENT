# reVPHONENT VM Environment

**Status:** Architecture proposal; no working VM application or guest boot is claimed.

## 1. Purpose

**reVPHONENT** is the planned Android-hosted virtual machine environment for developing, running, and testing **rePHONENT** as an ARM64 guest operating system on Android smartphones.

The Android device remains the host. reVPHONENT does not replace Android, flash system partitions, or require the guest to take ownership of the physical device's boot chain. The intended development workflow is to validate the OS in a controlled VM before attempting native integration on a selected physical target.

## 2. Host and guest responsibilities

```text
+-------------------------------------------------------+
| Android Smartphone — HOST                             |
| Android OS, host kernel, physical device drivers      |
|                                                       |
|  +-------------------------------------------------+  |
|  | reVPHONENT — Android VM Environment             |  |
|  | VM lifecycle, guest memory, virtual devices     |  |
|  |                                                 |  |
|  |  +-------------------------------------------+  |  |
|  |  | rePHONENT — ARM64 GUEST OS                |  |  |
|  |  | LiberNT foundation, mobile services,      |  |  |
|  |  | shell, native applications                |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Android host

- Retains control of the physical smartphone and its kernel/drivers.
- Provides the Android application runtime and permitted host APIs.
- Enforces application sandboxing and resource permissions.
- May expose selected host capabilities through supported interfaces.

### reVPHONENT

- Creates and manages the guest VM lifecycle.
- Configures virtual CPU, memory, firmware, storage, display, and input devices.
- Provides guest console/debug access and VM diagnostics.
- Manages guest disk images and resource limits.
- Keeps guest state separate from Android system partitions.

### rePHONENT guest

- Boots against the virtual machine's exposed hardware contract.
- Uses guest-side drivers and system services for virtual devices.
- Runs the rePHONENT shell and applications.
- Must not assume direct access to physical devices unless an explicit supported interface is provided.

## 3. Virtual hardware profile

The initial profile should be deliberately small and reproducible:

| Device | Initial requirement |
| --- | --- |
| CPU | ARM64 guest CPU model supported by the chosen backend |
| Memory | Configurable guest RAM with host-side limits |
| Firmware | Defined boot firmware and guest handoff |
| Storage | Persistent virtual block device |
| Display | Virtual framebuffer or supported virtual graphics device |
| Input | Virtual pointer/touch and keyboard paths |
| Console | Serial/debug output |
| Network | Optional virtual network interface |
| Audio | Deferred until backend support is established |

Exact machine type, firmware, device models, and supported features must be pinned in a versioned VM profile after backend selection.

## 4. Backend investigation

Candidate technologies include QEMU-based emulation and any Android-accessible hardware virtualization facilities supported by the host device. These are candidates for investigation, not confirmed implementation choices.

The project must verify:
- Android version and host kernel requirements;
- whether the device exposes usable virtualization extensions;
- availability and permission model of the required hypervisor interface;
- whether nested virtualization or privileged access is required;
- compatibility of the guest machine model and firmware;
- graphics and input integration options;
- performance, thermal, and battery behavior.

Do not assume that KVM is available to an ordinary Android application. Where hardware virtualization is inaccessible, software emulation may be considered, with its performance limitations documented.

## 5. Android hardware access

The first milestone should prioritize virtual devices, not direct hardware passthrough.

- **Display:** render the guest's virtual display inside the Android application.
- **Touch:** translate Android touch coordinates and gestures into the guest input protocol.
- **Keyboard/controller:** expose supported Android input events through a defined virtual input device.
- **Storage:** use an app-private guest disk image with explicit import/export controls.
- **Networking:** use a virtual network backend subject to Android permissions.
- **GPU:** investigate supported graphics sharing or host rendering paths; do not assume direct GPU passthrough.
- **Audio and sensors:** defer until a safe, supported host-to-guest interface is identified.

Host hardware use is mediated by Android and the VM backend. A guest-visible virtual device is not proof of native guest driver support for the corresponding physical hardware.

## 6. Safety and isolation

- Keep VM files in application-controlled storage by default.
- Apply configurable CPU and memory limits.
- Handle guest crashes without intentionally modifying Android system partitions.
- Avoid requiring root or bootloader unlock for the initial application design.
- Validate all imported guest images and configuration files.
- Provide clear start, stop, force-stop, and guest reset operations.
- Treat host stability as a test requirement; guest isolation reduces risk but cannot guarantee that a VM or host driver bug will never affect Android.

## 7. VM validation stages

1. Launch and stop the VM application reliably.
2. Boot a minimal ARM64 test guest and capture serial output.
3. Verify guest memory, timer, interrupt, and virtual storage behavior.
4. Boot a rePHONENT image to a guest console.
5. Render the guest display in the Android application.
6. Map touchscreen input and validate orientation/scaling.
7. Test guest storage persistence, app lifecycle, and crash recovery.
8. Run repeatable regression tests and record host resource impact.

## 8. What VM testing can and cannot prove

VM testing can provide evidence for guest boot, kernel behavior against virtual devices, services, storage, display, input, application lifecycle, and reproducibility.

VM testing cannot prove native compatibility with a future phone's physical GPU, camera, modem, sensors, battery controller, charging circuitry, or power-management implementation. Those require a separate target-device driver and hardware validation phase.

A successful guest boot in reVPHONENT must therefore be reported as **VM-tested**, not **phone-native tested**.

## 9. Open decisions

- Android minimum version and host-device capability baseline.
- VM backend and privilege model.
- Virtual machine machine type and firmware.
- Guest CPU feature exposure.
- Virtual display and rendering path.
- Touch/input translation protocol.
- Guest image format and update strategy.
- Host-to-guest audio, network, and peripheral interfaces.

These decisions require feasibility prototypes and reproducible measurements before being finalized.
