# rePHONENT Ecosystem Specification

**Status:** Concept baseline; components are planned and not yet implemented.

## 1. Product identity

- Operating system: **rePHONENT**
- Android-hosted VM environment: **reVPHONENT**
- Application marketplace: **Store**
- Native application package extension: **`.rppnt`**
- Development toolkit: **rePHONENT SDK**
- Touch controller: **rePTC — rePHONENT Touch Controller**
- Input framework: **rePIF — rePHONENT Input Framework**

The GitHub repository is **`yogiags56/rePHONENT`**.

The primary software experience reference is Windows Phone 8.1 Update 2 (GDR2), with Nokia Lumia Denim as the Lumia device-generation reference. This design inspiration does not establish Windows Phone application compatibility.

reVPHONENT is the planned Android-side virtualization environment. It hosts rePHONENT as a guest OS and is separate from the guest's own kernel, HAL, services, and shell. See [RE-VPHONENT-VM.md](RE-VPHONENT-VM.md).

## 2. Store

Store is the planned first-party application marketplace. Its responsibilities are expected to include:

- application discovery and catalogue presentation;
- package download and installation;
- update, rollback, and uninstall workflows;
- publisher and package identity display;
- compatibility and architecture metadata;
- permission disclosure before installation or first use.

Store is not implemented. Distribution policies, signing infrastructure, catalogue format, and update trust model remain open design work.

## 3. `.rppnt` application package

The `.rppnt` extension identifies a rePHONENT application package. It should be treated as a versioned package container, not as a renamed executable.

A future package specification should define:

- package format version and compatibility rules;
- unique application identity and publisher identity;
- manifest schema and entry point declaration;
- ARM64 executable and resource layout;
- dependency declarations and version constraints;
- permissions and capability requests;
- cryptographic signatures, hashes, and trust-chain rules;
- install, update, rollback, and uninstall behavior.

Illustrative layout only:

```text
ExampleApp.rppnt
├── manifest.json
├── application/
├── assets/
├── resources/
├── dependencies/
└── signature/
```

No archive/container encoding or executable ABI is fixed by this document.

## 4. rePHONENT SDK

The SDK is the planned developer toolkit for native applications. Its future scope includes:

- application lifecycle and navigation APIs;
- native UI controls and layout primitives guided by the rePHONENT design language;
- resource, localization, accessibility, and theme tooling;
- application identity and permission declarations;
- compiler/build integration and ARM64 packaging;
- package validation, signing, and developer diagnostics;
- sample applications and API documentation.

The SDK must be designed against the actual rePHONENT runtime and ABI. It must not promise Windows Phone binary or source compatibility.

## 5. rePIF — rePHONENT Input Framework

rePIF is the planned common input abstraction. The architecture should account for:

- touchscreen and multitouch;
- physical game controllers;
- keyboard and mouse;
- USB HID and Bluetooth HID devices where supported;
- input focus, device discovery, hot-plug, and device removal;
- button/axis mapping, calibration, and deadzones;
- haptic or rumble capabilities where supported by hardware and drivers.

Hardware support must be verified per device and driver. Protocol naming alone does not establish compatibility with every controller.

## 6. rePTC — rePHONENT Touch Controller

rePTC is the planned virtual touch-controller system, primarily for games and remote-play scenarios. It should be implemented as a higher-level input service using rePIF rather than as a competing low-level input stack.

Expected capabilities:

- configurable virtual D-pad and analog sticks;
- face buttons, shoulder buttons, and triggers;
- per-application or per-game control profiles;
- adjustable opacity, size, placement, and visibility;
- touch-to-gamepad mapping and, where appropriate, pointer emulation;
- accessibility and safe-area-aware layouts.

The actual mapping backend and compatibility model remain to be designed.

## 7. Third-party service clients and Steam

Native clients for popular services may be considered when the service provider permits the required API, SDK, authentication, and distribution model. Applications must clearly identify themselves as independent clients unless officially published or endorsed by the provider.

Steam-related work must distinguish:

1. **Steam catalogue/account integration:** subject to Valve's available APIs and terms.
2. **Remote play / streaming:** evaluate officially supported Steam Link functionality and its platform requirements.
3. **Local PC-game execution:** a separate, much larger compatibility project involving runtime, graphics, CPU architecture, drivers, and game-specific constraints.

No Steam client, Steam Link integration, or local Steam game execution is currently implemented or promised. rePHONENT must not bypass DRM, subscriptions, licensing, or service restrictions.

## 8. Implementation order

1. Define rePIF interfaces and hardware input prerequisites.
2. Define application identity, lifecycle, and security model.
3. Specify the `.rppnt` container and manifest.
4. Specify the rePHONENT SDK and native UI framework.
5. Build package validation and a minimal sample application.
6. Implement installation and lifecycle management.
7. Develop Store after package installation is reliable.
8. Add rePTC on top of rePIF.
9. Evaluate third-party service clients and Steam integration against provider terms and technical feasibility.

## 9. Non-goals and compatibility boundaries

- `.rppnt` is not intended to be a drop-in replacement for Windows Phone `.xap`, Android `.apk`, or Windows `.msix`.
- rePHONENT does not claim Windows Phone application binary compatibility.
- Steam game availability is not implied by Steam account or catalogue integration.
- A virtual touch overlay does not make an unsupported game or streaming path compatible.
- All components in this document remain planned until implementation and reproducible tests are recorded.
