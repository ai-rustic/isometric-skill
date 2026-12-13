# Isometric Diagram Examples

## 1. AWS Serverless Architecture (Declarative JSON)

Save as `aws-api.json` and render with `npx -y @ai-rustic/isometric-kit render aws-api.json -o aws-api.svg --theme light --validate` (or pass directly to MCP `render_scene`):

```json
{
  "title": "Serverless API",
  "options": {
    "theme": "light",
    "grid": true,
    "background": true,
    "idPrefix": "serverless-api"
  },
  "nodes": [
    { "id": "client", "asset": "character", "x": 0, "y": 0, "props": { "preset": "user" }, "label": "Client" },
    { "id": "api", "asset": "aws-networking-api-gateway", "nextTo": { "node": "client", "direction": "+x", "gap": 64 }, "label": "API Gateway" },
    { "id": "fn", "asset": "aws-compute-lambda", "nextTo": { "node": "api", "direction": "+x", "gap": 64 }, "label": "Lambda" },
    { "id": "db", "asset": "aws-databases-dynamodb", "nextTo": { "node": "fn", "direction": "+y", "gap": 64 }, "label": "DynamoDB" }
  ],
  "zones": [
    { "wrap": ["api", "fn", "db"], "label": "AWS CLOUD", "tone": "teal", "margin": 24 }
  ],
  "links": [
    { "kind": "arrow", "from": "client", "to": "api", "flow": true },
    { "kind": "arrow", "from": "api", "to": "fn", "flow": true },
    { "kind": "arrow", "from": "fn", "to": "db", "flow": true }
  ]
}
```

## 2. ESP32 + HC-SR04 Ultrasonic Sensor Wiring (Declarative JSON)

Use `checkElectrical: true` to catch accidental power-to-ground shorts. Pins with `under: true` are automatically routed on `layer: "ground"`.

```json
{
  "title": "ESP32 Ultrasonic Edge Node",
  "options": {
    "theme": "light",
    "grid": true,
    "background": true,
    "idPrefix": "esp32-hcsr04",
    "checkElectrical": true
  },
  "nodes": [
    { "id": "esp32", "asset": "embedded-boards-esp32", "x": 0, "y": 0, "label": "ESP32" },
    { "id": "sensor", "asset": "embedded-sensors-ultrasonic-sensor", "nextTo": { "node": "esp32", "direction": "+x", "gap": 56 }, "label": "HC-SR04" }
  ],
  "zones": [
    { "wrap": ["esp32", "sensor"], "label": "EDGE NODE", "tone": "teal", "margin": 22 }
  ],
  "links": [
    { "kind": "wire", "from": { "node": "esp32", "pin": "5V" }, "to": { "node": "sensor", "pin": "Vcc" }, "tone": "red" },
    { "kind": "wire", "from": { "node": "esp32", "pin": "IO5" }, "to": { "node": "sensor", "pin": "Trig" }, "tone": "blue" },
    { "kind": "wire", "from": { "node": "esp32", "pin": "IO18" }, "to": { "node": "sensor", "pin": "Echo" }, "tone": "yellow" },
    { "kind": "wire", "from": { "node": "esp32", "pin": "GND2" }, "to": { "node": "sensor", "pin": "GND" }, "tone": "charcoal" }
  ]
}
```

## 3. Tree-Shakeable JS/TS Composition

```js
import { toSVG, validateScene } from "@ai-rustic/isometric-kit/core";
import { placeNextTo, wirePins, labelFor, zoneAround } from "@ai-rustic/isometric-kit/layout";
import { embeddedEsp32 } from "@ai-rustic/isometric-kit/embedded/boards";
import { embeddedUltrasonicSensor } from "@ai-rustic/isometric-kit/embedded/sensors";

const board = embeddedEsp32({ x: 0, y: 0, id: "esp32" });
const sensor = placeNextTo(board, embeddedUltrasonicSensor, { direction: "+x", gap: 56, props: { id: "hcsr04" } });

const items = [
  zoneAround([board, sensor], { label: "EDGE NODE", tone: "teal" }),
  board,
  sensor,
  wirePins(board, "5V", sensor, "Vcc", { tone: "red" }),
  wirePins(board, "IO5", sensor, "Trig", { tone: "blue" }),
  labelFor(board, "ESP32"),
  labelFor(sensor, "HC-SR04"),
];

const report = validateScene(items, { checkElectrical: true });
if (!report.ok) throw new Error(JSON.stringify(report.errors));

export const svg = toSVG(items, { theme: "light", grid: true, background: true, idPrefix: "edge-node" });
```
