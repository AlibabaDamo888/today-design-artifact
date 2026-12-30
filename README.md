# today-design-artifact

```yaml
skill: design-artifact
repo: https://github.com/AlibabaDamo888/today-design-artifact
for: Today (todayai.cn) local skill
category: design
what: "HTML 产出的设计底子：先给 brief 掂量分量，再定配色、字体搭配、版式、主题与暗色模式，含编辑风、出版物风、报告风的做法。"
use_when:
  - "页面配色、字体、版式拿不定主意"
  - "想要「编辑/杂志」那种质感"
  - "做 HTML 前先定视觉方向"
not_for:
  - "具体模板（用 html 相关子技能）"
  - "纯前端架构问题"
triggers:
  - "这个页面配色怎么选"
  - "网页怎么做好看"
  - "定个视觉风格"
  - "编辑风格怎么做"
skill_path: ~/.today/skills/user/design-artifact/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-design-artifact.git ~/.today/skills/user/design-artifact
commands:
  - "读 references/upstream-skill.md 的完整流程（plannotator/effective-html）"
input: "页面类型与需求"
output: "设计方向 + CSS 变量"
runtime: "纯提示词"
upstream: https://github.com/plannotator/effective-html
upstream_stars: "4511"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [plannotator/effective-html](https://github.com/plannotator/effective-html)（2026-12-28：4511 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-design-artifact.git ~/.today/skills/user/design-artifact
```

「我要做个报告页，先帮我定视觉方向」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
agents/openai.yaml
references/upstream-skill.md
```

## 致谢

- 上游：[plannotator/effective-html](https://github.com/plannotator/effective-html)

## 许可证

MIT，见 `LICENSE`。
