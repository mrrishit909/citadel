# Citadel: What Happens to 1,000 People When One Exit Closes?

A stadium crowd-flow and evacuation intelligence platform: one 320-glyph instanced crowd reads as a flow-field gradient from a distance and individual people up close, and closing a single gate visibly redistributes its flow across the other seven in real time.

- Live demo: https://mrrishit909.github.io/projects/citadel/demo/
- Case study: https://mrrishit909.github.io/projects/citadel/

## What is real and what is not

Everything is synthetic: the 8 gates, their flow and the operations log come from a deterministic generator; the crowd is a closed-form density field, not an agent-based simulation. Not built: a real navmesh/pathfinding solver, deck.gl/PostGIS, auth.

## What is in the repository

One repository with the whole pipeline.
- A scripted asset: `model/build.py` builds a gate/turnstile prop and a human glyph, exports GLBs, renders a poster.
- A domain model: a radial density field (gaussian bumps around each gate, weighted by live flow), and a reroute function that splits a closed gate's full flow evenly across the rest, all pure and unit-tested.
- A browser runtime where 320 glyph instances share one draw call; each instance's scale and color come from the same `densityAt` function the gate table reads, so from a distance it reads as a gradient and up close as individual people appearing and thinning.
- An intro that grows the crowd from one person to a packed concourse, rises to the operational view, closes a gate, and hands off through a light mask.
- Fallbacks: poster for no WebGL, static keyframes for reduced motion.

## Stack

- Blender 4.5 (Python, headless)
- glTF / GLB
- TypeScript
- Next.js 16 (static export)
- React Three Fiber / three.js
- Instanced-mesh density field
- GSAP
- Node (http + ws)
- OpenAPI 3.1
- Playwright
- 10 unit/API tests, 19 e2e tests

## Run it

Needs Node 24.

```
npm ci
npm run seed        # writes the seeded synthetic data
npm run typecheck
npm test            # unit and API tests
npm run build       # static export of the web app
npm run e2e         # Playwright, needs a build
```

`npm run model` rebuilds the 3D assets with Blender 4.5 in the background; the script expects Blender at `~/Applications/Blender.app`.

`apps/api` serves the same data over HTTP and WebSocket for a future server deployment; the public demo is static and does not use it.

## Documents

- [`docs/architecture.md`](docs/architecture.md)
- [`docs/asset-contract.md`](docs/asset-contract.md)
- [`docs/performance-report.md`](docs/performance-report.md)
- [`docs/qa-report.md`](docs/qa-report.md)
