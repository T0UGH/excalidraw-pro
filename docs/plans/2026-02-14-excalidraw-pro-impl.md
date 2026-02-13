# excalidraw-pro Skill 实现计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 创建 excalidraw-pro Claude Code Skill，实现端到端的 Excalidraw 图表生成、校验、PNG 转换能力。

**Architecture:** 分层文档架构。SKILL.md 包含工作流指令和快速参考（<500行），references/ 目录下放完整属性参考和示例模板。通过 `npx excalidraw2png` 命令实现校验和转换。

**Tech Stack:** Claude Code Skill (SKILL.md + references/)，npx excalidraw2png CLI

---

### Task 1: 编写 SKILL.md

**Files:**
- Modify: `excalidraw-pro/SKILL.md`

**Step 1: 编写 SKILL.md 完整内容**

用以下内容替换 `SKILL.md` 的全部内容。核心设计原则：
- frontmatter description 必须详尽（这是触发机制）
- body < 500 行
- 从 cc-excalidraw-skill 精简提取关键知识，去掉冗余
- 加入 excalidraw2png 的校验/转换工作流

```markdown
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
```

**Step 2: 验证行数不超过 500 行**

Run: `wc -l excalidraw-pro/SKILL.md`
Expected: < 500

**Step 3: Commit**

```bash
git add SKILL.md
git commit -m "编写 SKILL.md 核心文档"
```

---

### Task 2: 编写 references/element-reference.md

**Files:**
- Create: `excalidraw-pro/references/element-reference.md`

**Step 1: 编写完整属性参考**

从 cc-excalidraw-skill 的 element-reference.md (399行) 精简到 ~200 行。保留：
- Common Properties 表格
- 每种元素类型的特有属性（rectangle、ellipse、diamond、text、arrow、line）
- Binding 机制（boundElements、containerId、startBinding/endBinding）
- Groups 机制
- 去掉 freedraw、image、frame（excalidraw2png 不支持）
- 去掉冗余的代码示例（只保留表格和关键 JSON 片段）

```markdown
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
```

**Step 2: 验证行数**

Run: `wc -l excalidraw-pro/references/element-reference.md`
Expected: ~130-180 行

**Step 3: Commit**

```bash
git add references/element-reference.md
git commit -m "添加元素属性参考文档"
```

---

### Task 3: 编写 references/examples.md

**Files:**
- Create: `excalidraw-pro/references/examples.md`

**Step 1: 编写 3 个精选示例**

从 cc-excalidraw-skill 的 examples.md (1365行) 精选 3 个最有代表性的示例。这些示例必须是完整可用的 JSON（可以直接粘贴到 excalidraw.com 验证）：

1. **流程图** — 展示 ellipse(Start) → diamond(Decision) → rectangle(Yes/No) + 箭头绑定 + 文本绑定
2. **三层架构图** — 展示 rectangle 分组 + groupIds + 双向箭头 + 协议标签
3. **序列图** — 展示参与者 + 虚线生命线 + 消息箭头 + 返回虚线箭头

直接复用 cc-excalidraw-skill/examples.md 中的 3 个示例 JSON（Simple Flowchart、Architecture Diagram、Sequence-Style Diagram），它们已经是完整可用的。

文件开头加目录：

```markdown
# Examples

Complete working `.excalidraw` JSON examples. Copy and adapt as templates.

## Table of Contents
- [Flowchart](#flowchart)
- [Architecture Diagram (3-Tier)](#architecture-diagram-3-tier)
- [Sequence Diagram](#sequence-diagram)

## Flowchart

A yes/no decision flowchart demonstrating: ellipse (start), diamond (decision), rectangles (process), arrow bindings, text bindings, and branch labels.

[粘贴 cc-excalidraw-skill/examples.md 中 Simple Flowchart 的完整 JSON]

## Architecture Diagram (3-Tier)

Client → Server → Database architecture demonstrating: grouped components, bidirectional arrows, protocol labels, and color-coded tiers.

[粘贴 cc-excalidraw-skill/examples.md 中 Architecture Diagram 的完整 JSON]

## Sequence Diagram

User authentication flow demonstrating: participant rectangles, dashed lifelines, numbered messages, and dashed return arrows.

[粘贴 cc-excalidraw-skill/examples.md 中 Sequence-Style Diagram 的完整 JSON]
```

**Step 2: 用 excalidraw2png 验证每个示例**

分别将 3 个示例保存为临时文件，用 `npx excalidraw2png validate` 验证：

```bash
# 提取并验证每个示例（手动操作或用脚本）
npx excalidraw2png validate /tmp/test-flowchart.excalidraw --json
npx excalidraw2png validate /tmp/test-arch.excalidraw --json
npx excalidraw2png validate /tmp/test-sequence.excalidraw --json
```

Expected: 所有示例 `valid: true`（或只有 L3 warning，无 L1/L2 error）。如果有错误，根据 fix 字段修正。

**Step 3: Commit**

```bash
git add references/examples.md
git commit -m "添加 3 个精选示例模板"
```

---

### Task 4: 添加权限配置

**Files:**
- Create: `excalidraw-pro/.claude/settings.local.json`

**Step 1: 创建权限文件**

```json
{
  "permissions": {
    "allow": [
      "Bash(npx excalidraw2png:*)"
    ]
  }
}
```

**Step 2: Commit**

```bash
mkdir -p .claude
git add .claude/settings.local.json
git commit -m "添加权限配置"
```

---

### Task 5: 清理和打包

**Files:**
- 删除不需要的模板目录

**Step 1: 删除无用文件**

确认以下模板文件已被删除（Task 0 可能已经做了）：
- `scripts/` 目录
- `assets/` 目录
- `references/api_reference.md`

```bash
rm -rf scripts/ assets/
rm -f references/api_reference.md
```

**Step 2: 验证最终目录结构**

```bash
find . -not -path './.git/*' -not -path './.git' | sort
```

Expected:
```
.
./SKILL.md
./.claude
./.claude/settings.local.json
./docs
./docs/plans
./docs/plans/2026-02-14-excalidraw-pro-design.md
./docs/plans/2026-02-14-excalidraw-pro-impl.md
./references
./references/element-reference.md
./references/examples.md
```

**Step 3: 用 package_skill.py 打包验证**

```bash
python3 /Users/bytedance/.claude/plugins/cache/luna_server_marketplace/server-dev/0.3.6/skills/skill-creator/scripts/package_skill.py /Users/bytedance/code/github/excalidraw-pro
```

Expected: 验证通过，生成 `excalidraw-pro.skill` 文件。

**Step 4: Commit**

```bash
git add -A
git commit -m "清理模板文件，完成 skill 打包"
```

---

### Task 6: 端到端测试

**Step 1: 安装 skill 到 Claude Code**

告知用户如何安装：
- 方式 A: `claude install-skill /Users/bytedance/code/github/excalidraw-pro`（本地目录）
- 方式 B: 推送到 GitHub 后 `claude install-skill https://github.com/T0UGH/excalidraw-pro`

**Step 2: 测试画图工作流**

在 Claude Code 中测试：
```
用户: "画一个简单的流程图，包含开始、判断、两个分支"
```

Expected:
1. Claude 生成 .excalidraw 文件
2. 自动运行 `npx excalidraw2png validate`
3. 如有错误自动修复
4. 运行 `npx excalidraw2png convert` 生成 PNG
5. 输出 .excalidraw + .png 两个文件

**Step 3: 测试只生成 excalidraw**

```
用户: "画一个架构图，只要 excalidraw 文件就行"
```

Expected: 只生成 .excalidraw 文件，不调用 validate/convert。
