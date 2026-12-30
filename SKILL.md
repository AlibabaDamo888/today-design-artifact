---
name: design-artifact
description: "HTML 产出的设计底子：先给 brief 掂量分量，再定配色、字体搭配、版式、主题与暗色模式，含编辑风、出版物风、报告风的做法。用户说「这个页面配色怎么选」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# design-artifact（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：页面配色、字体、版式拿不定主意
- **用**：想要「编辑/杂志」那种质感
- **用**：做 HTML 前先定视觉方向
- **不用**：具体模板（用 html 相关子技能）
- **不用**：纯前端架构问题

## 怎么做

1. 掂量 brief：给谁、什么场合、什么气质。
2. 选方向：配色（多少色、主色）、字体搭配（标题/正文）、版式网格、留白节奏。
3. 按场景套做法：编辑风、报告风、工具风、演示风。
4. 给出可复制的 token（CSS 变量）。

## 规则

- 先方向后细节，配色不超过需要。
- 对比度够用，正文可读。
- 不照搬模板脸。
