# Lucia Electrical — Interactive Architectural Portfolio

A responsive, scroll-controlled Three.js architectural walkthrough and electrical engineering portfolio.

## Run locally

This is a static site. Open `index.html` through a local web server (recommended) or deploy the repository as a static site on Vercel.

```bash
npx serve .
```

## Experience

- Scroll-driven camera path through eight architectural viewpoints.
- Double-height living room, mezzanine, staircase, feature wall, shelving and indoor garden.
- Independent living-room, bedroom, kitchen and exterior lighting demo controls.
- Browser voice-command demo using the Web Speech API (where supported and microphone permission is granted).
- Architectural and electrical portfolio gallery using remote photographic assets.
- Responsive layout and reduced-motion preference support.
- Portfolio owner identity and direct email / WhatsApp contact links.

## Voice examples

- “Turn off the living room lights.”
- “Turn on the bedroom lights.”
- “Turn off the kitchen lights.”
- “Turn on the exterior lights.”
- “Turn off all lights.”

## Important implementation boundary

The lighting switches and voice commands change simulated lights in the browser scene only. They do **not** control installed electrical circuits or physical smart-home devices. Real-world control requires compatible controllers, a secure device API or home-automation gateway, authentication, and appropriate electrical installation and safety review.

Three.js is loaded from cdnjs. The architectural scene is primarily procedural 3D geometry; the portfolio gallery uses remote image assets and therefore requires an internet connection for those photographs.
