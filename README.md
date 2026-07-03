# html生成 — Codex Skill

PM 原型生成器：Figma 设计稿 + 流程图 → 可交互 HTML 原型

## 功能

- 支持 Figma 截图/链接、流程图（选填）、PRD（选填）
- 自动解析设计稿，提取页面结构、组件、配色
- 2 轮断言式澄清（≤5+3 题），AI 给出判断而非裸问
- 输出单文件 HTML，用户可选 CSS 框架（Pico CSS / Tailwind / Bootstrap / 纯手写）
- 交互深度可选：A 多页面跳转 / B 单页深度 / C 全交互
- HTML 底部附带 AI 假设清单，所有猜测可审计

## 安装

将此仓库的 `.codex/` 目录复制到你的项目或用户目录：

```bash
# 项目级（仅在当前项目生效）
cp -r .codex/ ~/my-project/

# 用户级（全局生效）
cp -r .codex/skills/html生成 ~/.codex/skills/
```

## 使用

在 Codex 中调用：

```
@html生成 把 Figma 截图生成交互 HTML
```

输入 Figma 截图/链接后，Codex 会自动：
1. 解析设计稿和流程图
2. 做断言式提问（≤5 题，不废话）
3. 生成可双击打开的 HTML 原型

## 作者

[@baotong](https://github.com/baotong)
