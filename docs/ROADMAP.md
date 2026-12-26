# rePHONENT Development Roadmap

**Status:** Initial planning baseline  
**Product name:** rePHONENT  
**Android VM environment:** reVPHONENT  
**Upstream:** [LiberNT/LiberNT](https://github.com/LiberNT/LiberNT)

The development strategy is **VM-first**. rePHONENT is developed and validated as an ARM64 guest operating system inside reVPHONENT on Android smartphones before moving to physical target-device integration. VM validation reduces the need for early device flashing, but it does not prove native driver support or eliminate all host-side risk.

## Phase 0 — Repository and project baseline

- [x] Establish the rePHONENT repository.
- [x] Add project overview and initial roadmap.
- [x] Record the upstream repository and separate product-layer direction.
- [x] Establish reVPHONENT as the planned Android-hosted VM environment.
- [ ] Establish contribution, issue, and decision-record conventions.
- [ ] Complete a license and third-party component review before code reuse.

## Phase 1 — LiberNT ARM64 feasibility audit

**Milestone ID: LPN-001**

- [x] Pin the exact upstream commit to be audited: `20ac4b4b9b4bc9253088959a6cd1fe5a9956bec9`.
- [x] Map ARM64 bootloader source and ACPI/PSCI handoff at source level.
- [x] Inspect ARM64 HAL, GIC, DMA, PCI routing, and secondary CPU startup source.
- [x] Inventory initial ARM64 board/display evidence, including Raspberry Pi 5.
- [x] Audit the GOP framebuffer and RPi5 display-only miniport paths.
- [x] Record touchscreen/HID evidence and its explicit unsupported test skip.
- [x] Identify major mobile gaps: modem/SIM/telephony, camera, sensors/GPS, battery/charging, thermal, and phone-grade suspend/resume.
- [x] Produce a preliminary capability matrix with source references and confidence levels.
- [ ] Build and boot ARM64 images in a virtual environment and on a documented board.
- [x] Inventory explicit stubs and unimplemented entry points in `halarm64.c`, with source evidence and preliminary impact assessment.
- [ ] Complete call-site/call-graph analysis for every identified stub and audit the remaining ARM64 HAL source files.
- [ ] Validate display, input, storage, USB, and power on Raspberry Pi 5 or another selected board.

**Exit criteria:** a reproducible audit report tied to an upstream commit, with no unverified phone-readiness claims. The initial source review and a focused `halarm64.c` deep audit are documented; full call-graph and cross-file HAL review plus hardware/build validation remain open.

## Phase 2 — reVPHONENT Android VM foundation

**Milestone ID: RVM-001**

### RVM-001A — Android host feasibility and backend selection

**Initial reference device:** iQOO Z9 5G · Snapdragon 7 Gen 3 · 8 GB RAM · Android 16 (user-reported configuration).

- [x] Survey Android AVF, QEMU TCG, and hardware-accelerated KVM/Gunyah/GenieZone paths at documentation/source level.
- [x] Record the AVF third-party application permission boundary and distinguish Microdroid payload execution from general-purpose custom-OS boot.
- [x] Establish QEMU TCG as the provisional no-root baseline for the first proof of concept.
- [x] Record iQOO Z9 5G as the first reference host and add its known platform specifications.
- [ ] Record the exact Android 16 build fingerprint, kernel version, storage configuration, and ABI from the device.
- [ ] Verify the actual availability and app-level accessibility of `/dev/kvm`, `/dev/gunyah`, `/dev/gzvm`, and AVF capabilities; do not assume any are exposed.
- [ ] Build/run a minimal QEMU TCG ARM64 test guest and capture serial output.
- [ ] Measure guest boot, CPU, memory, thermal, and battery behavior on the host.

See [Android Host Feasibility](ANDROID-HOST-FEASIBILITY.md) for the source-level assessment and test criteria. The backend choice is provisional until a real-device test passes.

### RVM-001B — VM engine and virtual machine profile

- [ ] Select and pin the QEMU Android integration/build approach after the RVM-001A device test.
- [ ] Define the guest machine profile, firmware/UEFI strategy, virtual CPU, memory, storage, display, and input devices.
- [ ] Build a minimal Android host application and VM lifecycle controller.
- [ ] Establish safe guest storage, resource limits, process lifecycle, and crash isolation.
- [ ] Boot a minimal ARM64 test guest and capture serial/debug output.
- [ ] Document which host peripherals can be exposed and by what supported interfaces.

**Exit criteria:** reVPHONENT can reliably start, stop, and inspect a minimal ARM64 guest on a documented Android device. This milestone does not yet claim a rePHONENT boot.

## Phase 3 — rePHONENT guest boot in reVPHONENT

**Milestone ID: RVM-002**

- [ ] Define the guest boot image and virtual hardware contract.
- [ ] Adapt or implement the required guest firmware and boot handoff.
- [ ] Build an ARM64 rePHONENT guest image for the selected virtual machine profile.
- [ ] Boot the guest to a serial console.
- [ ] Validate virtual memory, interrupt, timer, storage, and device discovery paths.
- [ ] Add repeatable boot and shutdown tests.

**Exit criteria:** rePHONENT boots reproducibly as a guest on reVPHONENT, with documented logs and a pinned VM profile.

## Phase 4 — VM graphics, input, and shell validation

**Milestone ID: RVM-003**

- [ ] Establish a guest display/compositor strategy compatible with the selected virtual display.
- [ ] Render a basic guest display in the Android host application.
- [ ] Map Android touchscreen input to guest pointer/touch events with defined coordinate and orientation handling.
- [ ] Validate keyboard and controller paths where supported.
- [ ] Boot a minimal interactive shell before implementing visual polish.
- [ ] Validate Lock Screen, Start Screen, Live Tiles, app navigation, and Settings incrementally.

**Exit criteria:** the guest shell is interactively usable through the Android host on the documented VM configuration.

## Phase 5 — VM stabilization and guest platform

**Milestone ID: RVM-004**

- [ ] Test guest application lifecycle, memory pressure, storage persistence, and recovery from guest crashes.
- [ ] Add automated boot, display, input, storage, and service regression tests.
- [ ] Record CPU, memory, thermal, and battery impact on the Android host.
- [ ] Validate guest networking and audio only through supported host/backend interfaces.
- [ ] Document unavailable or simulated devices and explicitly separate them from physical hardware support.

**Exit criteria:** a repeatable VM test suite passes on named Android host devices, with known limitations and resource profiles documented.

## Phase 6 — Physical target device strategy

**Milestone ID: LPN-002**

- [ ] Select a realistic first physical hardware target.
- [ ] Confirm boot firmware, boot chain, memory map, storage, display, and input documentation.
- [ ] Determine availability and licensing of board support packages and drivers.
- [ ] Define recovery, serial-console, and debug procedures.
- [ ] Map guest/VM assumptions to physical hardware requirements and identify required native drivers.

**Exit criteria:** one target platform with a documented boot and driver feasibility plan. Passing VM tests is necessary for this project path but is not sufficient for device compatibility.

## Phase 7 — Physical device bring-up and mobile architecture

**Milestone ID: LPN-003 onward**

- [ ] Define the mobile system service model and hardware abstraction boundaries.
- [ ] Implement and validate native display, touch, storage, audio, camera, sensors, connectivity, and power support as target hardware permits.
- [ ] Define process lifecycle, app activation, background execution, permissions, and resource limits.
- [ ] Validate battery, charging, thermal, suspend, and resume behavior.
- [ ] Publish alpha images only for explicitly tested hardware.

**Exit criteria:** repeatable hardware-specific builds and test reports. No generic device compatibility claim without device-level evidence.

## Phase 8 — Native application platform and ecosystem

**Milestone group: RPE-001 onward**

- [ ] Define native application APIs, ABI boundaries, lifecycle, accessibility, localization, and adaptive UI.
- [ ] Specify the `.rppnt` package container, manifest schema, versioning, signing, and integrity validation.
- [ ] Specify Store catalogue, installation, update, rollback, and uninstall flows.
- [ ] Define rePIF input abstractions and rePTC virtual controller integration.
- [ ] Research permitted third-party service integrations and API/licensing requirements.
- [ ] Evaluate Steam Link-style game streaming separately from local PC-game execution.

**Exit criteria:** reviewed package, SDK, input, and Store specifications with a reproducible sample package workflow.

## Tracking rules

Every milestone should have:
- a scope and explicit non-goals;
- source revision and hardware target;
- reproducible validation steps;
- known limitations and evidence links.

Progress percentages must be calculated from completed, weighted tasks—not estimated from elapsed time or documentation volume.
