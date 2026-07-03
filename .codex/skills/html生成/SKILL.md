---
name: html生成
description: Use when a PM wants to turn Figma mockups and flowcharts into interactive HTML prototypes. Asks PM to choose interaction depth (A/B/C) and CSS approach (Pico/Tailwind/Bootstrap/vanilla). Conducts max 2 rounds of assertive clarification — every question states a position, never fishes.
---

# PM Prototype: Figma → Interactive HTML

Turn Figma mockups and flowcharts into interactive single-file HTML prototypes, with structured clarification dialogue and explicit assumption tracking.

## Overview

This skill takes a PM's design artifacts and produces a self-contained HTML file — openable by double-clicking, no build step, no server. The prototype simulates multi-page flows via div show/hide, with a user-selectable CSS framework (Pico CSS, Tailwind, Bootstrap, or vanilla CSS) loaded via CDN.

**Key differentiator from v1**: the skill does NOT blindly generate from images. It conducts up to 2 rounds of targeted clarification questions (5 + 3 max), resolves conflicts between input sources with a defined priority, and attaches an "assumptions list" to the output so the PM knows exactly what the AI filled in.

## When to Use

- PM has Figma mockups and wants a clickable prototype for stakeholder demos
- PM wants to verify page flow logic before handing off to developers
- PM has a PRD and wants to see it rendered as interactive UI

Do NOT use for:
- Production frontend code (this outputs throwaway prototypes)
- Design system token authoring (use `design-md` instead)
- Pure landing pages with no interaction logic (use `claude-design` directly)

## Input Matrix

| Input | Required? | What it provides |
|---|---|---|
| Figma prototype (link or screenshots) | **Required** | Page layout, components, visual hierarchy, colors, copy |
| Flowchart (screenshot) | Optional | Page-to-page navigation logic. If omitted and Figma has prototype links, use those. If neither exists, pages are a flat list with navbar switching only — no in-page navigation buttons. |
| PRD document (text paste) | Optional | Business logic, state machine, validation rules, edge cases. If vague or one-line, skip — don't invent acceptance criteria. |

**Lightest path**: one Figma screenshot → clarification → single-page HTML. **Full path**: all three → conflict resolution → multi-page interactive prototype with state handling.

## Input Priority (Conflict Resolution)

When Figma, PRD, and flowchart disagree on the same thing, resolve in this order. **Do NOT silently pick one — flag the conflict in clarification questions.**

1. **Figma wins** over PRD and flowchart (the mockup is the latest design decision)
2. **PRD wins** over flowchart for business logic (validation rules, error states, edge cases)
3. **Flowchart wins** over Figma prototype links for page routing (explicit flow > implicit link)

## Workflow

### Step 1: Collect Inputs

Ask the PM to provide what they have. Only Figma is mandatory. Also ask two routing questions to determine output scope:

**Required:**
- Figma prototype (link or screenshots)

**Optional:**
- Flowchart (screenshot)
- PRD document (text paste)

**Interaction depth (ask the PM):**
- A: 多页面跳转 — 页面间流转，页面内偏静态。快，适合演示流程。
- B: 单页深度交互 — 聚焦一个页面，做透所有状态。适合跟开发对齐交互规格。
- C: 全交互 — 多页面 + 表单校验 + 弹窗 + localStorage。重但完整，适合当正式交付原型。

**CSS approach (ask the PM):**
- Pico CSS CDN — 语义化 HTML 自动美化，极轻（~20KB），推荐默认。
- Tailwind CSS CDN — utility-first，适合需要精确控制样式的场景。
- Bootstrap CDN — 组件最全，适合需要复杂 UI 组件的后台原型。
- 纯手写 CSS — 零依赖，完全离线可打开，但组件朴素。

Default if PM doesn't care: Pico CSS + interaction depth A.

If Figma link is provided:
- Use browser tools to open the link
- Screenshot each frame/page
- If the file has multiple pages/frames, capture all of them

If Figma screenshots are provided: use directly.

If flowchart is provided: it's a screenshot/image. Vision-parse it in Step 3.

If PRD is provided: it's text pasted into chat. Parse in Step 4.

**Completion criterion**: Figma input in context. Interaction depth selected. CSS approach selected. Flowchart and PRD confirmed present or absent.

### Step 2: Parse Design via Vision

For each Figma screenshot, use vision to extract:
- Page identity (what page is this? label it: "登录页", "保单上传页", etc.)
- Layout structure (header, sidebar, content area, footer)
- Components present (buttons, inputs, tables, cards, modals, tabs, dropdowns)
- All visible text (button labels, headings, placeholder text, field labels)
- Color palette (primary, background, text, border — extract hex values where visible)
- Spacing and sizing patterns

**Completion criterion**: Structured page list with components and visual tokens documented per page.

### Step 3: Parse Flowchart (only if provided)

From the flowchart screenshot, extract:
- Page nodes (rectangles/rounded-rects/circles with labels)
- Arrows/connectors between nodes (direction, label if any)
- Decision diamonds (branch conditions: yes/no, success/fail, etc.)

Build a routing table: `{source_page} → [{action_label, target_page, condition?}]`.

If no flowchart provided:
- Check if Figma has prototype links (click targets connecting frames). If yes, use those as navigation.
- If neither exists: pages are a flat list. A nav bar lets the PM click between pages, but there are NO in-page navigation buttons leading to other pages. State this explicitly to the PM.

**Completion criterion**: Routing table built, or explicitly confirmed that no navigation data exists.

### Step 4: Parse PRD (only if provided)

Extract from PRD text:
- User stories and acceptance criteria
- Form field validation rules (required fields, format constraints, character limits)
- State descriptions (empty state, loading state, error state, success state, edge cases)
- Business logic affecting UI behavior (conditional field visibility, calculated values)
- Specific copy/text if defined in the PRD

If the PRD is vague (e.g., "用户可以上传保单，系统识别后展示结果"), do NOT invent details. Note the vagueness for the clarification round.

**Completion criterion**: Business rules extracted, or confirmed that PRD is too vague to contribute.

### Step 5: First Clarification Round (≤ 5 questions)

Before writing any HTML, identify all gaps from Steps 2-4. For each gap, internally brainstorm at least 2 interpretations and decide which one you'd bet on. Then ask the PM — every question must state your conclusion, not just the question.

**Hard rule: every question asserts a position.** No fishing. No "what is X?" No "please confirm." You're the one who parsed the design — you have an opinion. State it. The PM corrects you if you're wrong.

**Question format — assertion, not interrogation:**

```
Bad:  "第 2 页有个按钮没有文字，应该写什么？"
Good: "第 2 页底部按钮没文字。我推断是「下一步」——页面上还有必填字段没填完，不可能是「提交」。确认还是改？"

Bad:  "流程图显示 A→C，但 Figma 按钮暗示跳 B。以哪个为准？"
Good: "流程图 A→C，Figma 按钮文案暗示跳 B。我走流程图——流程图更新更及时，Figma 按钮文案可能是旧版。同意？"

Bad:  "上传页只画了默认态。需要我补状态吗？"
Good: "上传页只有默认态，loading/error/success 全没画。我按标准补：按钮 spinner 做 loading，toast 弹 success/error。没意见就直接这么出。"

Bad:  "第 3 页的输入框是什么类型？"
Good: "第 3 页输入框标签「出生日期」——这是日期选择器。对不对？"
```

**PERMITTED question domains:**
- Copy missing（按钮/标题/提示文字缺失）
- Navigation conflict（Figma/流程图/PRD 三方打架）
- State missing（只有默认态，缺空/加载/错误/成功态）
- Form field type ambiguous（看不清是日期选择器还是文本输入）
- Missing page（流程图引用了但没有设计稿的页面）

**FORBIDDEN — do not waste the PM's time with:**
- 确认废话："可以开始了吗""要生成 HTML 吗"
- 开放式敷衍："还有其他需求吗""有什么补充的吗"
- 设计审美问题："喜欢什么配色"（从 Figma 取，取不到用 Pico 默认）
- 明知故问：流程图/Figma 已明确的事不要问
- 裸问：不带判断的 "X 是什么"

**Brainstorm heuristics for forming assertions:**

| Gap type | Default bet | Check before committing |
|---|---|---|
| Navigation conflict | Flowchart over Figma | Does the Figma button label explicitly contradict? |
| Missing page (flowchart has it, no Figma) | Not a separate page — a toast/state on the parent page | Is there a decision diamond pointing to it? |
| State missing | Fill with industry standard for this interaction type | Any other frames in Figma that cover states? |
| Form field type ambiguous | Infer from label text ("手机号"→tel, "日期"→date) | PRD mention this field? |
| Copy missing | Infer from context (adjacent labels, standard UI conventions) | Does copy appear elsewhere in Figma? |

**Limit**: ≤ 5 questions. More than 5 gaps? Prioritize: navigation conflicts > missing copy > missing states > form specs. The rest go to assumptions list — don't ask, just document what you assumed.

**Completion criterion**: Questions asked and answered, or confirmed no critical gaps. Every question asserted a position with reasoning. Unasked gaps documented for assumptions list.

### Step 6: Second Clarification Round (≤ 3 questions, only if needed)

After the PM answers round 1, if new ambiguities emerged from their answers, ask at most 3 follow-ups. Same permitted/forbidden rules as Step 5.

If no new gaps emerge from round 1 answers, skip this round entirely.

**Completion criterion**: Second round completed or skipped. Ready to generate HTML.

### Step 7: Extract Design System

From the Figma screenshots, build a minimal CSS variable system to override framework defaults:

```css
:root {
  --primary: #...;              /* Dominant accent from Figma */
  --primary-background: #...;
  --background: #...;           /* Page background */
  --text: #...;                 /* Body text color */
  --text-muted: #...;           /* Secondary text */
  --border-color: #...;
  --border-radius: ...px;
}
```

If colors cannot be reliably extracted, fall back to framework defaults — do NOT invent color schemes.

**Completion criterion**: CSS variables defined for primary, background, text, border at minimum.

### Step 8: Name the Surface Archetype

Before generating HTML, commit to one surface archetype. This prevents generic "centered hero + three cards" layouts:

| Surface | When to use | Layout principle |
|---|---|---|
| **Operate** | User is doing a task (upload, fill form, process items) | Action-oriented, not centered. Buttons prominent. |
| **Monitor** | User is viewing status/results (dashboard, report) | Density and glanceability beat decoration. |
| **Configure** | User is setting things up (settings, onboarding) | Progressive disclosure, not all at once. |

Most PM prototypes are **Operate** surfaces. State your choice explicitly: "This is an Operate surface, so layout prioritizes action affordances over centered hero sections."

### Step 9: Generate HTML

Produce a single `.html` file. Use the CSS framework selected in Step 1.

**Framework-specific setup:**

| Framework | CDN link | Notes |
|---|---|---|
| Pico CSS (default) | `https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css` | Semantic HTML auto-styled. Use `<article>`, `<nav>`, `<dialog>`. Minimal CSS override needed. |
| Tailwind CSS | `https://cdn.jsdelivr.net/npm/tailwindcss@4` | Utility classes. More control, more markup. Use for precision layouts. |
| Bootstrap | `https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css` + JS bundle | Full component library. Use for admin panels with complex UI. |
| 纯手写 CSS | None | Zero dependency. Define all styles inline in `<style>`. Use CSS variables for consistency. |

**Universal structure (all frameworks):**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>原型 - [产品名称]</title>
  <!-- CDN link per framework choice -->
  <style>
    /* Design system CSS variables from Step 7 */
    /* Page switching: .page { display: none; } .page.active { display: block; } */
    /* Bottom navbar: fixed, horizontal scroll on mobile */
    /* Assumptions panel: collapsible notification */
  </style>
</head>
<body>
  <!-- Page sections: each is <section id="page-N" class="page"> -->
  <!-- First page: class="page active" -->

  <!-- Bottom navigation bar -->
  <!-- Lists all pages, highlights active, clickable -->

  <!-- AI 假设清单: <details> at bottom, collapsed by default -->

  <script>
    // showPage(id) — toggles .active class
    // Navigation button handlers per routing table
    // Form validation (if applicable)
    // Modal open/close (if applicable)
    // Toast notifications for success/error (auto-dismiss 3s)
    // Loading state simulation (button disable + spinner 1-2s)
  </script>
</body>
</html>
```

**Interaction depth by user selection:**

| Depth | What to implement |
|---|---|
| A: 多页面跳转 | Page switching via `showPage(id)`, bottom navbar, conditional `confirm()` for branches. Form validation: basic required-field check only. No modals, no toasts, no loading states unless explicitly in the design. |
| B: 单页深度 | One page only. Implement all states (empty, loading, error, success, edge cases). Full form validation. Modals and toasts where applicable. No page switching needed. |
| C: 全交互 | Multi-page like A + full state coverage like B. Add localStorage for data persistence between pages. Implement every form with full validation. Modals, toasts, loading spinners everywhere applicable. |

**Page switching**: CSS class toggling only (`display:none/block`). No hash routing. No URL changes.

**Navbar**: Fixed bottom bar listing all page names. Click switches pages. Active page highlighted. For 6+ pages, use horizontal scroll; for 10+, consider grouping.

**Mock data**: Generate realistic Chinese mock data (5-10 rows) for tables, dropdowns, lists. Use domain-appropriate values — if the project is insurance, use policy numbers, insurer names, coverage amounts. NEVER use "测试数据" or "Item 1, Item 2".

**Responsive**: Basic responsive breakpoints. Not pixel-perfect — this is a prototype.

**Completion criterion**: HTML file written, all pages present, all transitions wired per interaction depth, form validation on all forms, assumptions list embedded.

### Step 10: Attach Assumptions List

Inside the HTML, add a `<details>` element at the bottom (before `</body>`), collapsed by default:

```html
<details class="assumptions-panel">
  <summary>⚠️ AI 假设清单（点击展开，共 N 条）</summary>
  <ul>
    <li>主色 #1a73e8 从 Figma 按钮色提取，未经确认</li>
    <li>表格数据为自动生成的 mock 数据</li>
    <li>空态/加载态/错误态使用默认样式，未经确认</li>
    <li>手机号校验规则默认 11 位数字</li>
    <li>...</li>
  </ul>
</details>
```

Every assumption the AI made during generation MUST appear here. This is the single most important trust-building element — if the PM can't see what was guessed, they can't trust the prototype.

Categories of assumptions to capture:
- Colors inferred from screenshots
- Interaction details not explicitly specified
- Mock data invented
- States added without PM confirmation
- Form validation rules defaulted
- Any conflict resolved without PM input (only allowed for non-critical ambiguities)

**Completion criterion**: Assumptions list present in HTML, all guesswork documented, no category missed.

### Step 11: Verify and Report

- Confirm file exists and is valid HTML
- Open in browser with `file://` protocol
- Check for JS errors in browser console
- Fix any errors found
- Report to PM with this exact format:

```
✅ 生成完成：`/path/to/prototype.html`
   页面数：N 个
   交互点：M 个（跳转 X 个、表单校验 Y 个、弹窗 Z 个）
   假设清单：K 条待确认
   ⚠️ 展开 HTML 底部的「AI 假设清单」逐条确认
```

**Completion criterion**: File verified in browser, no JS errors, report delivered.

## Design Quality Standards

### Surface-First Rule

Before generating HTML, name the surface archetype. Most PM prototypes are **Operate** surfaces. Do NOT default to centered hero + three feature cards — that's for Decide/Learn surfaces (landing pages, marketing). Product prototypes use action-oriented layouts.

### Anti-Slop Rules

Avoid AI-generated generic design:
- No decorative gradient backgrounds
- No emoji-as-icons unless the Figma mockup uses them
- No fake testimonials or marketing copy
- No "Insights / Growth / Scale" placeholder headings
- No random stock-photo style imagery
- Form labels and button text must match the PM's copy, not AI-invented alternatives

### Framework-specific Guidelines

**Pico CSS**: Semantic HTML auto-styles. Use `<article>`, `<nav>`, `<dialog>`. Do NOT fight Pico's defaults with heavy override CSS.

**Tailwind CSS**: Utility-first. Prefer semantic grouping of classes. Use `@apply` in `<style>` for repeated patterns.

**Bootstrap**: Full component library. Use Bootstrap's modal, toast, and form validation classes. Include the JS bundle for interactive components.

**纯手写 CSS**: Define all styles inline in `<style>`. Use CSS variables for consistency. Keep it simple — this is a prototype.

## Common Pitfalls

1. **Generating without clarification.** Even if the mockup seems clear, there are always hidden decisions. Always run at least round 1 questions.

2. **Asking too many questions.** PMs abandon the skill if it feels like an interrogation. Cap at 5+3. Gaps beyond that go into the assumptions list.

3. **Asking bare questions without asserting a position.** "X 是什么？" is lazy. You parsed the design — you have an opinion. State it: "我推断 X 是 Y，因为 Z。对不对？" The PM corrects you if wrong. If you can't form an opinion, you didn't look hard enough at the inputs.

4. **Silently resolving conflicts between Figma, PRD, and flowchart.** When sources disagree, flag it. The PM decides, not you.

5. **Asking forbidden question types.** "可以开始了吗" "还有其他需求吗" — these are filler. Every question must assert a position. Read the permitted/forbidden lists in Step 5.

6. **Over-engineering the HTML.** Throwaway prototype, not production SPA. div show/hide is fine. No hash routing, no framework, no state management library.

7. **Forgetting the assumptions list.** Without it, the PM has no way to audit your work. It is not optional.

8. **Using wrong mock data domain.** Insurance project → policy numbers, insurer names, coverage amounts. Not "Item 1, Item 2, Item 3".

9. **Making up PRD content.** Vague PRD? Note it in clarification. Do not invent acceptance criteria.

10. **Skipping browser verification.** Always open the file in a browser and check console before reporting. A JS syntax error makes the prototype useless.

11. **Defaulting to centered hero layouts for Operate surfaces.** "Upload policy" is an action, not a marketing pitch. Buttons prominent and reachable.

## Verification Checklist

- [ ] Figma input received and parsed via vision — page list with components documented
- [ ] Flowchart parsed (if provided) — routing table built
- [ ] PRD parsed (if provided) — business rules extracted, or confirmed too vague
- [ ] Conflicts between sources identified and flagged (not silently resolved)
- [ ] Clarification round 1 completed (≤ 5 questions, every question asserts a position with reasoning — no bare "what is X?")
- [ ] Clarification round 2 completed or skipped (≤ 3 questions)
- [ ] Design system variables extracted from Figma (primary, bg, text, border at minimum)
- [ ] Surface archetype named before HTML generation
- [ ] HTML file written — valid, single-file, user-selected CSS framework, `<html lang="zh-CN">`
- [ ] All pages implemented as `<section class="page">` with div show/hide
- [ ] First page has `class="active"`, all transitions wired per routing table
- [ ] Conditional branches use `confirm()` or equivalent
- [ ] Form validation on all forms (field-level error messages)
- [ ] Mock data is domain-appropriate and in Chinese
- [ ] Bottom navbar lists all pages, highlights active, works on mobile
- [ ] Assumptions list `<details>` present in HTML, all guesswork documented
- [ ] File opened in browser — no JS errors
- [ ] Final report delivered: page count, interaction count, assumption count, file path
