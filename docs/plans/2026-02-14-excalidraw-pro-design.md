# excalidraw-pro Skill 设计文档

## 目标

创建一个 Claude Code Skill，能端到端地生成 Excalidraw 图表：生成 .excalidraw JSON → 校验 → 自动修复 → 转换 PNG。

## 背景

- **cc-excalidraw-skill**：现有开源 skill，纯文档驱动，只管生成 .excalidraw JSON，不校验不渲染。文档 2500+ 行，信息密度低。
- **excalidraw2png**：已发布的 npm CLI 工具（`npx excalidraw2png`），支持 validate 和 convert 命令。

## 设计决策

### 1. 独立 Skill 仓库

不修改 cc-excalidraw-skill，创建新的独立 skill 仓库 `excalidraw-pro`。

### 2. 分层文档架构（方案 B）

对比原版 2500+ 行的 4 个文档，压缩到 ~700 行的 3 个文件：

| 文件 | 职责 | 目标行数 |
|-----|------|---------|
| SKILL.md | 元数据 + 工作流指令 + 快速参考 | <500 |
| references/element-reference.md | 元素属性 + 颜色 + 布局 | ~200 |
| references/examples.md | 3-5 个精选示例 | ~300 |

不需要 `scripts/`（用 npx excalidraw2png）、不需要 `assets/`。

### 3. 智能工作流

默认全自动（生成 → 校验 → 修复 → PNG），保留 .excalidraw 原始文件。用户可以选择只要 .excalidraw。

## 仓库结构

```
excalidraw-pro/
├── SKILL.md
├── references/
│   ├── element-reference.md
│   └── examples.md
└── .claude/
    └── settings.local.json
```

## 工作流

```
用户说："画一个 XXX"

1. 读取 SKILL.md 中的 format/reference
2. 如果需要复杂图表 → 读取 references/examples.md 中对应模板
3. 生成 .excalidraw JSON → Write 到文件
4. 运行: npx excalidraw2png validate <file> --json
5. 如果有错误:
   a. 解析 errors[].fix 字段
   b. 修正 JSON
   c. 重新写入文件 → 重新校验（最多 3 轮）
6. 运行: npx excalidraw2png convert <file> -o <file>.png --scale 2
7. 输出: 保留 .excalidraw + PNG

用户说："只要 excalidraw 文件" → 跳过步骤 4-6
```

## SKILL.md 结构

```yaml
---
name: excalidraw-pro
description: >
  Create, validate, and convert Excalidraw diagrams to PNG.
  Use when the user asks to create diagrams, flowcharts, architecture
  diagrams, sequence diagrams, ERDs, mind maps, wireframes, or any
  visual drawings. Generates .excalidraw JSON, validates with
  excalidraw2png, auto-fixes errors, and converts to PNG.
---
```

Body 按 Workflow-Based 模式组织：
1. Overview
2. Workflow（核心行为指令）
3. Excalidraw File Format（JSON 骨架 + 必填字段）
4. Element Quick Reference（6 种元素核心属性表）
5. Style Defaults（颜色板、字体、间距）
6. References（指向详细文档）

## 权限配置

```json
{
  "permissions": {
    "allow": ["Bash(npx excalidraw2png:*)"]
  }
}
```

## 内容来源

- 图表生成知识：从 cc-excalidraw-skill 精简提取
- 校验/转换流程：基于 excalidraw2png CLI 接口
- 元素属性参考：从 cc-excalidraw-skill/element-reference.md 压缩
- 示例：从 cc-excalidraw-skill/examples.md 精选 3-5 个
