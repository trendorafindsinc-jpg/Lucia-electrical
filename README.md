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
