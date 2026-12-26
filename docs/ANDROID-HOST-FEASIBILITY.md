# RVM-001A — Android Host Feasibility and Backend Selection

**Status:** Initial source/documentation survey complete; no physical Android device has been tested by this project.  
**Parent milestone:** RVM-001 — reVPHONENT Android VM foundation.

## 1. Objective

Determine which virtualization paths can support reVPHONENT as an ARM64 guest operating system inside an Android-hosted application, while keeping Android as the host OS.

This report separates documented platform capabilities from device-specific assumptions. It does not claim that reVPHONENT currently runs on Android.

## 2. Findings

### 2.1 Android Virtualization Framework (AVF)

Android's Virtualization Framework is an ARM64-focused platform based on KVM/pKVM and crosvm. It provides protected and non-protected VM capabilities on supported devices.

However, the framework Java APIs are `@SystemApi` and require the restricted `android.permission.MANAGE_VIRTUAL_MACHINE` permission. The AOSP API documentation states that these APIs are not available to ordinary third-party apps by default. The permission is available to privileged/preinstalled apps; ADB permission granting is described for development/testing scenarios.

The documented AVF app flow runs a Microdroid VM and executes an application-provided native payload. It must not be assumed to be a general-purpose interface for booting an arbitrary custom OS image with a custom kernel. Protected VM boot also applies platform image-signing and boot restrictions.

**Assessment:** technically interesting for a privileged/system-integrated deployment or a controlled development build, but not a dependable baseline for a normal installable reVPHONENT APK.

References:
- [AOSP — AVF overview](https://source.android.com/docs/core/virtualization)
- [AOSP — AVF architecture](https://source.android.com/docs/core/virtualization/architecture)
- [AOSP source — AVF framework API README](https://android.googlesource.com/platform/packages/modules/Virtualization/+/HEAD/libs/framework-virtualization/README.md)
- [AOSP — AVF security](https://source.android.com/docs/core/virtualization/security)

### 2.2 QEMU software emulation (TCG)

QEMU's TCG accelerator can emulate a complete guest machine without requiring the Android host to expose `/dev/kvm` or another hypervisor device node. Existing Android projects demonstrate QEMU-based guest execution without root, although guest architecture and performance vary by project.

A relevant reference is vmConsole, which documents QEMU TCG, no root/custom kernel requirement, and explicitly notes lower performance. Its documented example emulates x86_64, so it is evidence for the Android application deployment model—not a ready-made ARM64 rePHONENT machine profile.

For rePHONENT, an ARM64 guest can be configured on an ARM64 Android host using QEMU's emulation path. This still incurs emulation/translation overhead; it is not equivalent to native execution or hardware-accelerated KVM.

**Assessment:** strongest initial baseline for a broadly installable, non-root Android prototype. Start with a minimal serial-console guest and measure boot time, CPU load, memory use, thermals, and battery impact before adding graphics.

Reference:
- [vmConsole — QEMU TCG on Android without root](https://github.com/markbirss/vmConsole)

### 2.3 Hardware-accelerated VM backends

Current Android VM projects document multiple backend families, including:
- Linux KVM via `/dev/kvm`;
- Qualcomm Gunyah via `/dev/gunyah`;
- MediaTek GenieZone via `/dev/gzvm`;
- QEMU and crosvm as VM monitors/backends, depending on integration.

A current third-party example, DroidVM, documents Android 13+, root access, supported ARM64 SoCs, firmware/kernel enablement, and the relevant device nodes for its hardware-accelerated paths. Its supported-device claims are project-specific and must not be generalized to all Android phones.

**Assessment:** a future optional acceleration backend, not the first portability target. It requires per-device checks of SoC, firmware, kernel configuration, node permissions, and the exact backend implementation.

Reference:
- [DroidVM — Android VM manager and backend requirements](https://github.com/Droid-VM/DroidVM)

## 2.4 Initial reference host — iQOO Z9 5G

The first planned Android host test device is:

| Attribute | Reference value | Evidence / status |
| --- | --- | --- |
| Device | iQOO Z9 5G | User-designated test device |
| SoC | Qualcomm Snapdragon 7 Gen 3 | Confirmed by iQOO and Qualcomm product specifications |
| CPU architecture | 64-bit ARM | Qualcomm platform specification |
| CPU configuration | 1 × 2.63 GHz + 3 × 2.4 GHz + 4 × 1.8 GHz | iQOO specification |
| GPU | Qualcomm Adreno | Qualcomm lists Adreno; Adreno 720 is commonly identified for this platform, but confirm on-device |
| Physical RAM | 8 GB | User-reported device configuration |
| Host OS | Android 16 | User-reported installed version; record exact build fingerprint during testing |
| Display | 6.78-inch AMOLED, 2800 × 1260, up to 144 Hz | iQOO specification |
| Storage | Not yet recorded | Query actual device |
| Kernel / build fingerprint | Not yet recorded | Query actual device |

Official device references:
- [iQOO Indonesia — Z9 5G specifications](https://www.iqoo.com/id/products/param/z9-5g)
- [Qualcomm — Snapdragon 7 Gen 3 specifications](https://www.qualcomm.com/smartphones/products/7-series/snapdragon-7-gen-3-mobile-platform)

The official iQOO product page lists the original software as Funtouch OS 14 / Android 14. The Android 16 version in this project record is the user's report of the device's current installed software, not the original launch configuration.

**Important:** neither the SoC name nor the presence of a 64-bit ARM CPU proves that the retail firmware exposes KVM, Gunyah, AVF, or another usable hypervisor interface to an ordinary app. No public device-specific evidence has yet confirmed such access on this exact iQOO Z9 5G firmware. The first test must inspect the live device.

## 3. Backend decision

### Initial direction: QEMU TCG first

For the first reVPHONENT proof of concept, prioritize a QEMU-based ARM64 guest using software emulation, with no root requirement as a design goal.

Reasons:
1. It does not depend on ordinary apps receiving KVM or AVF system privileges.
2. It provides a path to boot a complete guest machine with a defined virtual hardware model.
3. It allows the Android application, display, input, storage, and VM lifecycle to be developed incrementally.
4. It avoids making the initial project dependent on one SoC vendor's hypervisor interface.

This is a provisional architecture decision. It must be validated with a minimal ARM64 guest on a real Android device.

### Future optional acceleration

Keep the VM backend behind an abstraction so a future implementation can use KVM, Gunyah, GenieZone, or an eligible AVF integration when the device and distribution model permit it.

Do not require root for the baseline application. If an accelerated backend needs root or a custom kernel, make it an explicitly optional advanced mode with a clear device compatibility matrix.

## 4. Recommended proof-of-concept sequence

1. Build or integrate a minimal QEMU Android native runtime for ARM64.
2. Launch QEMU from a small Android host application.
3. Create a minimal guest machine profile with serial console and virtual RAM.
4. Boot a known ARM64 test image and capture serial output.
5. Add a persistent app-private virtual disk.
6. Add a basic virtual display and Android touch/input bridge.
7. Replace the test guest with a rePHONENT ARM64 image only after its boot contract is defined.
8. Measure sustained CPU use, memory, thermal behavior, and battery drain.

Do not begin with GPU passthrough, camera, modem, sensor passthrough, or a full graphical shell.

## 5. Host-device validation checklist

The first real-device test should collect, not assume:

- Android version/API level and build fingerprint;
- SoC model and ARM64 ABI;
- available RAM and storage;
- whether `/dev/kvm`, `/dev/gunyah`, or `/dev/gzvm` exists and is accessible to the app;
- whether AVF is advertised by the system and which capabilities are exposed;
- whether the app can run QEMU TCG within Android sandbox limits;
- guest boot result and serial log;
- CPU, memory, temperature, and battery impact during a sustained test.

The app must not attempt to modify bootloader, kernel, system partitions, or protected Android configuration to obtain virtualization access.

## 6. Important limitations

- A VM guest uses the smartphone's physical CPU, memory, storage, display, and input only through the host OS and VM backend.
- Guest virtual display and virtual input do not prove native rePHONENT GPU or touchscreen drivers.
- QEMU TCG is expected to be slower than hardware-assisted virtualization; actual performance must be measured.
- Android may terminate or restrict long-running workloads due to thermal, memory, or background-execution policies.
- Guest isolation reduces risk but cannot guarantee that an emulator bug, host application bug, or host kernel issue will never affect Android stability.
- AVF availability does not automatically mean a third-party app can boot arbitrary guest OS images.

## 7. Exit criteria

RVM-001A can be considered complete only when:
- a named Android device and OS build are recorded;
- backend selection is supported by a reproducible device test;
- a minimal ARM64 guest boots and provides serial output;
- the test is repeatable after stopping and restarting the VM;
- resource and thermal impact are measured;
- no root, bootloader unlock, or Android system modification is required for the baseline path, or any exception is explicitly documented.

Until then, the backend decision remains **QEMU TCG as the provisional baseline**, not a validated device capability.
