# rePHONENT Design Language

**Status:** Design direction baseline; no shell implementation is implied.

## 1. Reference definition

The primary software experience reference for rePHONENT is **Windows Phone 8.1 Update 2 (GDR2)**. The **Nokia Lumia Denim** generation provides the device-era context for the intended Lumia experience.

These references are not interchangeable labels: Windows Phone 8.1 Update 2 identifies the software version used as the main interaction reference, while Lumia Denim identifies the Lumia firmware/device generation associated with that era.

rePHONENT is an independent operating-system project. It does not use Microsoft's proprietary source code or assets and does not promise Windows Phone application compatibility.

## 2. Experience goals

- **Personal Start Screen:** a user-arranged home surface built around glanceable information.
- **Live Tiles:** meaningful, concise updates with restrained animation and clear states.
- **Typography-led hierarchy:** strong text, spacing, and alignment rather than excessive decoration.
- **Direct navigation:** predictable touch interaction, clear back behavior, and coherent app navigation.
- **System consistency:** Lock Screen, Start Screen, app list, Settings, and notifications should feel like parts of one platform.
- **Responsive behavior:** preserve composition and readability across supported display sizes and densities.

## 3. Shell surfaces

The planned shell should investigate the following surfaces:

### Lock Screen
A focused glance surface for time, status, and user-selected notifications. Privacy controls and notification visibility must be explicit.

### Start Screen
A customizable tile-based home surface. Tile sizes, grouping, arrangement, and content density should be defined as native rePHONENT behaviors.

### App list
A fast, readable application index with predictable alphabetical and search behavior.

### System settings
A coherent settings hierarchy with clear categories, search, and consistent controls. The reference should inform organization and visual language, not dictate a literal copy of Microsoft's implementation.

### Notifications and quick actions
A compact system surface for notification review and frequently used controls. Interaction, priority, and privacy behavior must be specified independently.

## 4. Visual system

- Use a clear sans-serif typography system with deliberate size and weight hierarchy.
- Establish a grid, spacing scale, and alignment rules suitable for narrow screens.
- Support dark and light appearances and a user-selectable accent color.
- Treat wallpaper-derived or adaptive color as an optional theme strategy, subject to contrast validation.
- Use flat color and simple geometry where they improve clarity; avoid reproducing proprietary assets.
- Define iconography and motion as original rePHONENT assets and behavior.

## 5. Motion and interaction

Animations should communicate navigation, focus, state change, and continuity. They must be interruptible, performant, and respectful of reduced-motion preferences.

Touch targets, gesture conflicts, edge behavior, keyboard navigation, accessibility semantics, and one-handed reachability must be specified before visual polish is considered complete.

## 6. Implementation constraints

The design direction must not outrun platform feasibility. Before implementing a full shell, the project must establish reliable display/compositor, touch input, orientation, scaling, and power behavior on a documented target.

All surfaces in this document are **planned design requirements**, not implemented or tested features. Record implementation status and hardware evidence separately.

## 7. Non-goals

- Reproducing Microsoft's proprietary Windows Phone source code or assets.
- Claiming Windows Phone 8.1 Update 2 firmware or application compatibility.
- Treating Lumia Denim as a separate operating-system base.
- Building a visual mock-up and presenting it as a functioning mobile shell.
