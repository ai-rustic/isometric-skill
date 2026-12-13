---
name: isometric-diagram
description: Compose isometric architecture diagrams, AWS/Azure/GCP cloud topologies, embedded electronics wiring diagrams (ESP32, Arduino, Raspberry Pi, sensors, breadboards), and technical explainers from the 960+ ready-made assets in @ai-rustic/isometric-kit using MCP tools, the isometric-kit CLI, or tree-shakeable JS/TS layout helpers. Use when the user asks to draw a cloud architecture, system diagram, microservices topology, IoT/circuit wiring diagram, or visual explainer from existing isometric-kit assets.
---

# Isometric Diagram (`@ai-rustic/isometric-kit`)

Build clean, validated 30° isometric SVG diagrams from the 960+ built-in assets in `@ai-rustic/isometric-kit` (General, AWS, Azure, Google Cloud, Embedded Electronics with pin maps, and Icons) without guessing export names, pin IDs, or manual 3D coordinates.

## When to use this skill vs. sibling skills

- **Use `isometric-diagram` (this skill)** whenever the diagram can be built from existing `@ai-rustic/isometric-kit` assets (cloud services, servers, databases, queues, characters, boards, sensors, actuators, breadboards, wires, zones, pills, arrows).
- **Hand off to `isometric-asset`** when the user needs a brand-new custom object that is not in the `@ai-rustic/isometric-kit` catalog.
- **Combine with `isometric-scene` / `isometric-verify`** when building a standalone offline multi-step HTML explainer or running full headless Chrome screenshot checks.

## Tooling order of preference

1. **MCP server (`isometric-kit`)** if connected: call `search_assets`, `inspect_asset`, `get_scene_schema`, `validate_scene`, and `render_scene` directly.
2. **CLI (`npx -y @ai-rustic/isometric-kit`)** if shell access is available:
   - `npx -y @ai-rustic/isometric-kit search "<query>" [--pack general|aws|azure|gcp|embedded|icons] [--pin <id>] --json`
   - `npx -y @ai-rustic/isometric-kit inspect <id> --json`
   - `npx -y @ai-rustic/isometric-kit schema`
   - `npx -y @ai-rustic/isometric-kit validate <scene.json|-> --json`
   - `npx -y @ai-rustic/isometric-kit render <scene.json|-> -o out.svg --theme light --validate --json`
3. **Tree-shakeable JS/TS** when integrating into an application codebase (`@ai-rustic/isometric-kit/core`, `@ai-rustic/isometric-kit/layout`, and pack subpaths like `@ai-rustic/isometric-kit/aws/compute`).

## Mandatory 4-step workflow

### 1. Discover — never guess asset IDs or export names

Search first across the right pack (`general`, `aws`, `azure`, `gcp`, `embedded`, `icons`):
- MCP: `search_assets({ query: "lambda", pack: "aws" })` or `search_assets({ query: "esp32", pack: "embedded" })`
- CLI: `npx -y @ai-rustic/isometric-kit search "lambda" --pack aws --json`

If an asset is missing from the catalog, tell the user and switch to `isometric-asset` to draw it.

### 2. Inspect — verify footprint and pin IDs

Before wiring embedded hardware or placing dense groups, inspect each key asset:
- MCP: `inspect_asset({ id: "embedded-boards-esp32" })`
- CLI: `npx -y @ai-rustic/isometric-kit inspect embedded-boards-esp32 --json`

Record:
- Exact `id`, `exportName`, and tree-shakeable `importPath`
- `footprint` (`w × d × h`) for spacing
- Exact `pins` (`id`, `kind`, `at`, and whether `under: true`)

### 3. Compose — prefer Declarative JSON or semantic layout helpers

Avoid hand-computing 3D `[x, y, z]` coordinates whenever possible. See `references/examples.md` for complete templates.

- **Declarative JSON (lowest error rate for SVG generation)**:
  - Place the anchor node at `{ x: 0, y: 0 }` and position neighbors with `nextTo: { node, direction: "+x" | "-x" | "+y" | "-y", gap: 48..72 }`.
  - Group related nodes automatically with `zones: [{ wrap: ["a", "b"], label: "VPC", tone: "teal" }]`.
  - Connect nodes with `links`:
    - Data flow: `{ kind: "arrow", from: "api", to: "lambda", flow: true }`
    - Hardware wires: `{ kind: "wire", from: { node: "esp32", pin: "5V" }, to: { node: "sensor", pin: "Vcc" }, tone: "red" }`
    - Breadboard connections: `{ node: "bb", hole: "E12" }`
  - Set `options.theme` to `"light"` or `"dark"` for standalone static SVGs (`<img>`, docs, slides), or `null` (`"tokens"`) for live CSS-variable themed embeds.
  - Set `options.idPrefix` for deterministic SVG IDs.
- **JS/TS code integration**:
  - Import only needed subpaths (`@ai-rustic/isometric-kit/core`, `@ai-rustic/isometric-kit/layout`, `@ai-rustic/isometric-kit/<pack>/<group>`).
  - Use `placeNextTo`, `rowLayout`, `gridLayout`, `zoneAround`, `connect`, `wirePins`, `pinLabel`, and `labelFor`.

### 4. Validate and fix before delivering

Always validate the scene before returning the final SVG or code:
- MCP: `validate_scene({ scene, checkElectrical: true })` then `render_scene({ scene, theme: "light", outPath: "..." })`
- CLI: `npx -y @ai-rustic/isometric-kit render diagram.json -o diagram.svg --theme light --validate`
- JS: `validateScene(items, { checkElectrical: true })`

Fix every error and unintended warning:
- **`solid-overlap`**: increase `gap` in `nextTo` (standard cloud/embedded footprint is `56 × 56`; gaps of `48–72` keep labels and arrows clear).
- **`label-overlap`**: move one label to `position: "top"` or adjust `offset`.
- **`wire-over-under-pin`**: pins with `under: true` sit below their board; declarative `kind: "wire"` and `wirePins()` auto-set `layer: "ground"`, or pass `layer: "ground"` explicitly to `wire()`.
- **Electrical short warning (`checkElectrical: true`)**: verify power (`5V`/`3V3`/`Vcc`) is never wired directly to `GND`.

## Coordinate quick reference

- `+x`: down-right on screen
- `+y`: down-left on screen
- `+z`: straight up
- Visible faces: `top (+z)`, `left (+y)`, `right (+x)`
- `1` world unit ≈ `1` screen px
