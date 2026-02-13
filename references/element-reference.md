# Element Reference

## Table of Contents
- [Common Properties](#common-properties)
- [Rectangle](#rectangle)
- [Ellipse](#ellipse)
- [Diamond](#diamond)
- [Text](#text)
- [Arrow](#arrow)
- [Line](#line)
- [Bound Elements](#bound-elements)
- [Groups](#groups)

## Common Properties

Every element must include these properties:

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Unique identifier (use descriptive names: `"header-box"`, `"arrow-1"`) |
| `type` | string | Element type |
| `x` | number | X coordinate (left edge) |
| `y` | number | Y coordinate (top edge) |
| `width` | number | Width in pixels |
| `height` | number | Height in pixels |
| `angle` | number | Rotation in radians (0 = no rotation) |
| `strokeColor` | string | Border/line color (hex) |
| `backgroundColor` | string | Fill color (hex or `"transparent"`) |
| `fillStyle` | string | `"solid"`, `"hachure"`, `"cross-hatch"` |
| `strokeWidth` | number | `1` (thin), `2` (medium), `4` (bold) |
| `strokeStyle` | string | `"solid"`, `"dashed"`, `"dotted"` |
| `roughness` | number | `0` (precise), `1` (default hand-drawn), `2` (very sketchy) |
| `opacity` | number | 0-100 (100 = fully opaque) |
| `seed` | number | Random seed for hand-drawn rendering (each element needs unique seed) |
| `version` | number | Element version (start at 1) |
| `versionNonce` | number | Random nonce for version |
| `isDeleted` | boolean | Soft delete flag (`false`) |
| `groupIds` | array | IDs of groups this element belongs to |
| `boundElements` | array/null | Elements bound to this (arrows, text) |
| `link` | string/null | URL link attached to element |
| `locked` | boolean | Prevent editing (`false`) |

## Rectangle

| Property | Type | Description |
|----------|------|-------------|
| `roundness` | object/null | `{ "type": 3 }` for rounded corners, `null` for sharp |

## Ellipse

No extra properties. Set `width` = `height` for a perfect circle.

## Diamond

No extra properties. Rendered as a rotated square — useful for decision nodes.

## Text

| Property | Type | Values |
|----------|------|--------|
| `text` | string | Displayed text (supports `\n` for newlines) |
| `fontSize` | number | Common: `14`, `16`, `20`, `24`, `28`, `36` |
| `fontFamily` | number | `1` (Virgil/hand), `2` (Helvetica), `3` (Cascadia/code) |
| `textAlign` | string | `"left"`, `"center"`, `"right"` |
| `verticalAlign` | string | `"top"`, `"middle"` |
| `containerId` | string/null | ID of container shape (for bound text) |
| `originalText` | string | Same as `text` |
| `autoResize` | boolean | Auto-resize container to fit (`true`) |
| `lineHeight` | number | Line spacing multiplier (default: `1.25`) |

## Arrow

| Property | Type | Description |
|----------|------|-------------|
| `points` | array | Array of `[x, y]` relative to element origin. First point always `[0, 0]` |
| `startArrowhead` | string/null | `null`, `"arrow"`, `"bar"`, `"dot"`, `"triangle"` |
| `endArrowhead` | string/null | Same options as startArrowhead |
| `startBinding` | object/null | `{ "elementId": "id", "focus": 0, "gap": 5 }` |
| `endBinding` | object/null | Same structure as startBinding |

### Arrow Points Examples

```json
// Horizontal (200px right)
"points": [[0, 0], [200, 0]]

// Vertical (150px down)
"points": [[0, 0], [0, 150]]

// L-shaped
"points": [[0, 0], [100, 0], [100, 100]]
```

**Important:** `width`/`height` should match the bounding box of points.

### Binding

`focus`: -1 to 1, position along the edge (0 = center).
`gap`: pixels gap between arrow tip and shape.

## Line

Same as arrow but default arrowheads are both `null`. Used for connectors without direction.

## Bound Elements

### Text inside a shape

Shape side:
```json
{ "boundElements": [{ "id": "text-1", "type": "text" }] }
```

Text side:
```json
{ "containerId": "shape-1" }
```

### Arrow connected to a shape

Shape side:
```json
{ "boundElements": [{ "id": "arrow-1", "type": "arrow" }] }
```

Arrow side:
```json
{ "startBinding": { "elementId": "shape-1", "focus": 0, "gap": 5 } }
```

A shape can have multiple bound elements:
```json
{
  "boundElements": [
    { "id": "text-1", "type": "text" },
    { "id": "arrow-1", "type": "arrow" },
    { "id": "arrow-2", "type": "arrow" }
  ]
}
```

## Groups

Give elements matching `groupIds` to group them:
```json
{ "groupIds": ["group-1"] }
```

Nested groups (innermost first):
```json
{ "groupIds": ["inner-group", "outer-group"] }
```
