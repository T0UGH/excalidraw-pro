---
name: excalidraw-pro
description: >
  Create, validate, and convert Excalidraw diagrams to PNG. Use when the user asks to
  create diagrams, flowcharts, architecture diagrams, sequence diagrams, ERDs, mind maps,
  wireframes, or any visual drawings in Excalidraw format. Generates .excalidraw JSON,
  validates with excalidraw2png, auto-fixes errors, and converts to PNG. Supports:
  (1) Creating new diagrams from descriptions, (2) Editing existing .excalidraw files,
  (3) Validating .excalidraw format, (4) Converting .excalidraw to PNG images.
---

# Excalidraw Pro

Create, validate, and render Excalidraw diagrams to PNG — all in one workflow.

## Workflow

Default behavior when user asks to create a diagram:

1. **Generate** — Write `.excalidraw` JSON to file
2. **Validate** — Run `npx excalidraw2png validate <file> --json`
3. **Auto-fix** — If errors exist, read `errors[].fix` field, correct JSON, re-validate (max 3 rounds)
4. **Convert** — Run `npx excalidraw2png convert <file> -o <file>.png --scale 2`
5. **Output** — Keep both `.excalidraw` and `.png` files

If user explicitly says "only excalidraw file" or "don't convert", skip steps 2-4.

### Validate Command

```bash
npx excalidraw2png validate diagram.excalidraw --json
```

Returns JSON with `errors[]` and `warnings[]`. Each error has:
- `path`: JSONPath (e.g. `$.elements[3].strokeStyle`)
- `got`: current value
- `expected`: valid values
- `fix`: human-readable fix instruction

Exit code: 0 = valid, 1 = has errors.

### Convert Command

```bash
npx excalidraw2png convert diagram.excalidraw -o output.png --scale 2
```

Options: `--scale <n>` (default 1), `--no-background`, `--dark-mode`, `--padding <n>` (default 10).

L1 errors (structural) block conversion. L2 errors (element-level) warn but proceed.

## File Format

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [],
  "appState": { "viewBackgroundColor": "#ffffff", "gridSize": null },
  "files": {}
}
```

## Element Types

| Type | Use For | Key Extra Properties |
|------|---------|---------------------|
| `rectangle` | Boxes, containers | `roundness: { "type": 3 }` for rounded |
| `ellipse` | Circles, ovals | width = height for circle |
| `diamond` | Decision points | — |
| `text` | Labels | `fontSize`, `fontFamily`, `textAlign`, `containerId` |
| `arrow` | Connections with direction | `points`, `startBinding`, `endBinding`, arrowheads |
| `line` | Connectors without heads | `points` (same as arrow) |

### Common Properties (all elements)

```json
{
  "id": "unique-id",
  "type": "rectangle",
  "x": 0, "y": 0, "width": 100, "height": 100,
  "angle": 0,
  "strokeColor": "#1e1e1e",
  "backgroundColor": "transparent",
  "fillStyle": "solid",
  "strokeWidth": 2,
  "strokeStyle": "solid",
  "roughness": 1,
  "opacity": 100,
  "seed": 12345,
  "version": 1,
  "versionNonce": 12345,
  "isDeleted": false,
  "groupIds": [],
  "boundElements": null,
  "link": null,
  "locked": false
}
```

### Text Element

Additional properties: `text`, `fontSize`, `fontFamily` (1=Virgil, 2=Helvetica, 3=Cascadia), `textAlign` ("left"/"center"/"right"), `verticalAlign` ("top"/"middle"), `containerId` (ID of parent shape or null), `originalText` (same as text), `autoResize: true`, `lineHeight: 1.25`.

### Arrow/Line Element

Additional properties: `points` (array of [x,y] relative to element origin, first point always [0,0]), `startArrowhead`/`endArrowhead` (null, "arrow", "bar", "dot", "triangle"), `startBinding`/`endBinding` (`{ "elementId": "id", "focus": 0, "gap": 5 }` or null).

### Connecting Elements

To bind an arrow to shapes:
1. Set arrow's `startBinding`/`endBinding` with target `elementId`
2. Add `{ "id": "arrow-id", "type": "arrow" }` to target shape's `boundElements` array

To put text inside a shape:
1. Set text's `containerId` to shape's ID
2. Add `{ "id": "text-id", "type": "text" }` to shape's `boundElements` array

## Style Reference

### Colors

| Semantic | Background | Stroke |
|----------|-----------|--------|
| Blue (info) | `#a5d8ff` | `#1971c2` |
| Green (success) | `#b2f2bb` | `#2f9e44` |
| Yellow (warning) | `#ffec99` | `#f08c00` |
| Red (error) | `#ffc9c9` | `#e03131` |
| Purple (external) | `#d0bfff` | `#9c36b5` |
| Gray (neutral) | `#e9ecef` | `#868e96` |
| Cyan | `#99e9f2` | `#1098ad` |

### Enums

| Property | Values |
|----------|--------|
| `fillStyle` | `"solid"`, `"hachure"`, `"cross-hatch"` |
| `strokeStyle` | `"solid"`, `"dashed"`, `"dotted"` |
| `strokeWidth` | `1` (thin), `2` (medium), `4` (bold) |
| `roughness` | `0` (precise), `1` (default), `2` (sketchy) |
| `fontFamily` | `1` (Virgil/hand), `2` (Helvetica), `3` (Cascadia/code) |

### Font Sizes

Title: 28-36, Header: 24, Label: 20, Description: 16, Annotation: 14.

### Layout

- Space elements on 50px grid
- 100px between major elements, 50px between related items
- Use `roughness: 0` + `fontFamily: 2` for formal/technical diagrams
- Use `roughness: 1` + `fontFamily: 1` for casual/hand-drawn look

### Arrow Conventions

- Solid arrow = primary flow / action
- Dashed arrow = response / async / return
- Dotted arrow = optional / reference

## Diagram Patterns

### Flowchart
- Start/End: ellipse (green `#b2f2bb`)
- Process: rectangle (blue `#a5d8ff`)
- Decision: diamond (yellow `#ffec99`)
- Flow: top-to-bottom, label Yes/No on decision arrows

### Architecture
- Group by tier with colors: frontend (blue), backend (green), data (purple)
- Label arrows with protocols (HTTP, gRPC, SQL)
- Use `groupIds` for related components

### Sequence Diagram
- Participants: rectangles at top
- Lifelines: vertical dashed lines (`type: "line"`, `strokeStyle: "dashed"`, `roughness: 0`)
- Messages: horizontal arrows, numbered
- Responses: dashed arrows pointing back
- Spacing: 200px between participants, 50-80px between messages

### Mind Map
- Center node largest (28-36px font, 180x100)
- Branches get smaller outward
- Each branch a different color

### ERD
- Entities: rectangles with key fields as text
- Relationships: lines with cardinality labels (1:N, M:N)

## References

- **[element-reference.md](references/element-reference.md)** — Complete property reference for all element types, binding mechanisms, groups
- **[examples.md](references/examples.md)** — Full working JSON examples: flowchart, architecture diagram, sequence diagram
