# rePHONENT Brand and Naming Guide

**Status:** Initial naming and design-reference baseline.

## Product name

Use **rePHONENT** as the mobile operating-system product name, preserving this exact capitalization in headings, prose, diagrams, and UI references.

Do not use LiberPhoneNT as the current product name. **LiberNT** remains the name of the upstream operating-system foundation and must not be renamed.

## Companion virtualization environment

Use **reVPHONENT** as the name of the Android-hosted virtual machine environment used to run and test rePHONENT as a guest operating system.

- **rePHONENT** is the guest operating system.
- **reVPHONENT** is the Android host-side VM environment.
- Android remains the host OS; reVPHONENT must not be described as replacing or modifying Android's core system.
- Describe reVPHONENT as planned until an implementation and reproducible tests exist.
- Do not call it PocketNT or rePOCKETNT.

## Design references

The primary software experience reference is **Windows Phone 8.1 Update 2 (GDR2)**. The device-generation and Lumia experience reference is **Nokia Lumia Denim**.

Use these references precisely:
- Say **Windows Phone 8.1 Update 2 (GDR2)** when describing the target software-era interaction and system experience.
- Say **Lumia Denim** when describing the Lumia device-generation context and its associated experience.
- Do not describe rePHONENT as a Windows Phone port, clone, or compatible replacement.
- Do not use Microsoft or Nokia logos, proprietary assets, or copied interface resources without the necessary rights.
- rePHONENT's implementation, assets, code, and product identity must remain independently developed.

See [DESIGN-LANGUAGE.md](DESIGN-LANGUAGE.md) for the design principles.

## Ecosystem names

| Name | Meaning / role |
| --- | --- |
| rePHONENT | Mobile operating system product |
| reVPHONENT | Android-hosted VM environment for rePHONENT |
| Store | First-party application marketplace |
| `.rppnt` | Native application package extension |
| rePHONENT SDK | Developer toolkit |
| rePTC | rePHONENT Touch Controller |
| rePIF | rePHONENT Input Framework |
| DMAF | Desktop-to-Mobile Adaptive Application Framework |

## Writing conventions

- Use **rePHONENT** for the guest OS and product.
- Use **reVPHONENT** for the Android-hosted virtualization environment.
- Use **LiberNT** only when referring to the upstream project or its components.
- Use **Store** as the marketplace's product name, not "rePHONENT Store", unless disambiguation is needed.
- Write the package extension exactly as `.rppnt` in lowercase.
- Expand rePTC and rePIF at first use in technical documents.
- Clearly label proposed components as planned until implementation and tests exist.
- Do not imply Microsoft, Nokia, Valve, or third-party service endorsement or compatibility without evidence.

## Repository naming

The GitHub repository is **`yogiags56/rePHONENT`**. Use the current repository URL in badges, documentation, clones, and external integrations.
