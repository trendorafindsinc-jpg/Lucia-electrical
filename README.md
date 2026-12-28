# Lucia Electrical — Continuous Architectural Journey

The experience is designed as one continuous scroll-controlled 3D world, not a conventional page with separate content sections.

## Journey sequence

1. Modern residential house exterior — approach, facade and architectural detail.
2. Commercial building — move beyond the residence into larger electrical and intelligent infrastructure.
3. Streetscape — leave the building environment and travel into a street corridor with road and street-light assets.

The camera moves continuously with small scroll increments. Chapter copy changes as the visitor travels; it is not a set of separate page panels.

## Downloaded asset sources

The 3D models are loaded as existing GLB assets from their public download endpoints; the scene does not procedurally build substitute houses, buildings, roads or streetlight models.

- [Modern House Exterior — Mint](https://mint.gg/free-3d-models/modern-house-exterior) — CC0 1.0.
- [Modern Commercial Building — Mint](https://mint.gg/free-3d-models/modern-commercial-building) — CC0 1.0.
- [City Street Diorama — Mint](https://mint.gg/free-3d-models/city-street-diorama) — CC0 1.0.
- [Modern LED Street Light — Mint](https://mint.gg/free-3d-models/modern-led-street-light) — CC0 1.0.
- [Asphalt Road Segment — Mint](https://mint.gg/free-3d-models/asphalt-road-segment) — CC0 1.0.

These model pages identify the assets as CC0 public-domain assets for commercial use. The GLB files are fetched from Mint's download endpoints by the browser at runtime, so the visitor needs an internet connection. The binary models are not currently vendored into this Git repository.

## Owner identity

**ENGR AFOLABI OLUWASEYI**

Email: Afolabis921@gmail.com  
WhatsApp: 0808-390-4910

## Technical notes

- Three.js r128 and GLTFLoader.
- Scroll-controlled Catmull–Rom camera and look-at paths.
- The imported GLB assets form the visible architecture and streetscape.
- No live building-management or electrical hardware control is connected.
- Run locally with `npx serve .` and deploy as a static site.


## Interior walkthrough and intelligent lighting hub

The architectural route now includes imported furnished room assets inside the building: living room, kitchen, bedroom and server room, plus imported wall-switch fixtures. The lighting orb opens a compact row of four zone controls (Living, Kitchen, Bedroom and Exterior). Each control toggles its matching Three.js lighting group; all zones start ON. Selecting a switch folds the controls back into the orb, and moving the pointer away from the hub closes it on desktop. On touch devices, tap the orb to open and tap a zone to toggle and close.

Interior and switch asset sources (CC0 1.0):
- [Furnished Living Room](https://mint.gg/free-3d-models/furnished-living-room) — `furnished-living-room.glb`
- [Bedroom Interior](https://mint.gg/free-3d-models/bedroom-interior) — `bedroom-interior.glb`
- [Modern Kitchen Interior](https://mint.gg/free-3d-models/modern-kitchen-interior) — `modern-kitchen-interior.glb`
- [Server Room Interior](https://mint.gg/free-3d-models/server-room-interior) — `server-room-interior.glb`
- [Light Switch](https://mint.gg/free-3d-models/light-switch) — `light-switch.glb`

**Asset hosting status:** the GLB files are referenced from their public download endpoints and loaded at runtime. They have not yet been copied into this repository, so the site still depends on those third-party endpoints and their cross-origin availability.

## Adaptive loading and device-aware rendering

The browser continues to load the original GLB files directly from Mint; no local asset copies or alternate fallback models are introduced.

- The house is requested first; as soon as it loads (or its request times out), the opening scene is revealed while the remaining assets continue loading in the background.
- Kitchen, bedroom, server room, switches, streetscape, lamps and road assets load progressively after the core scene.
- The loader limits concurrent requests on constrained connections/devices and allows the visitor into the scene once the core assets have completed or timed out.
- Connection hints (effectiveType and saveData) and device capability hints (deviceMemory and hardwareConcurrency) reduce rendering pixel ratio and disable antialiasing on constrained devices.
- When connection quality changes, rendering resolution is recalculated. The original camera path, scene positions, orb controls and lighting behaviour are unchanged.
- Failed asset requests are reported in the browser console and do not block the rest of the scene from loading.

This is adaptive loading, not an offline mode: Mint's public GLB endpoints still need to be reachable. Browsers that do not expose Network Information API hints use the device-capability defaults.