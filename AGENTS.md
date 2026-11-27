# AGENTS.md - typora-theme 项目协作上下文

> Matoujie Typora 主题（纯 CSS）。

## 架构

- 主题本体 `matoujie.css`：@font-face（unicode-range 中西文隔离）→ `:root` 变量层 → `#write` 排版 → 各元素段。无 JS。
- 2026-09-28 参考开源主题借鉴三项（纯 CSS，已落地）：按钮链接、PDF 导出优化。语法见 `Matoujie Demo.md` 第 13~14 节。分栏排版已于 2026-10-05 整体移除（见下）。
- 2026-09-28 二期：`matoujie-plugin.txt`（自研轻量 JS，源文件即分发文件，自带 `<script>` 包裹）提供两项导出增强：代码块复制按钮、长代码折叠（阈值在插件顶部 CONFIG）。接入 = 复制全文粘贴到 Typora 导出设置「在 </body> 中添加」。见 `Matoujie Demo.md` 第 15 节。页签组（`*tab*` 标记）已于 2026-11-27 从 CSS 与插件 JS 整体移除，README / 展示页同步。
- **REMOVED** 分栏排版（2026-10-05 整体移除）：原语法「N 个 --- + N+1 个连续引用块 = 2~5 栏」（inline-block 排版）。2026-10-05 曾完成等高改造（双轨：基线 inline-block + @supports container-type 匿名表格 table-cell，成员宽度 cqw、触发 hr display:none、非组首透明 border 承担栏间距、彩条/描边 inset shadow 分支绘制），布局数据在编辑器与导出端均验证通过，但 callout 类型卡片样式与等高机制的视觉冲突经多轮修补仍未收敛，用户决定放弃并整体移除。完整等高实现存档于 `docs/columns-equal-matoujie.css.bak`（复制到主题目录即可重新启用）；`theme-demo.md` 章节已重排（原 14~16 → 13~15），`theme-demo.html` 快照内联旧 CSS 仍含分栏渲染，仅作历史参考。
- 编辑器内代码复制/折叠：自研 `matoujie-editor.js`（源码在主题仓库，部署副本在 `D:\Typora\resources\`，2026-11-27 实测注册表 InstallLocation 并核对 SHA256 与仓库源一致；旧记录的 `D:\Typora_A` 已不存在），window.html 注入 `<script src="./matoujie-editor.js" defer>`（备份在 resources/window.html.bak）。原理：MutationObserver 扫 `#write pre.md-fences`（CodeMirror 行结构，只碰外层），右上角悬浮按钮组（复制 + 超 20 行默认折叠），样式复用 matoujie.css 的 .mj-code-copy / pre.mj-folded。
- **REJECTED** obgnail/typora_plugin（2026-09-28）：46 个模块默认全开导致 Typora 启动明显变慢，用户只需要 2 个功能 → 整体撤除（resources/plugin/ 已删，可从回收站恢复；已还原 window.html 并改注入自研脚本）。教训：编辑器增强优先自研轻量脚本。
- **REJECTED** 导出 HTML 面包屑（2026-09-28）：已实现过底部胶囊 scrollspy，用户不需要此形态，从插件/CSS/文档全部移除。别再提。
- **页签移除后作废的旧坑**：原「initCode 的 wrapper 包裹会使 pre 失去页签面板候选身份 → initTabs 必须先于 initCode」。页签逻辑已删，boot 只调 initCode，别再按旧顺序找问题。
- **Callout 颜色变量链（2026-11-27 踩）**：`--callout-*` 是语义源；卡片实际读 `--card-*-border` / `--card-*-bg`。曾因 `--card-caution-border: #c93030` 硬编码，交换 `--callout-warning/caution` 后 WARNING 与 CAUTION 同为红色。改卡片配色前先跑变量链解析，别只改 `:root` 的 callout token。
- **真实导出 DOM 事实**：行内公式不是 `.md-math-inline`（真实为 `.md-inline-math-container` / `mjx-container`，不走 code 样式）；块级公式才是 `.mathjax-block` / `[mdtype="math_block"]`。图表容器为 `.md-diagram-panel.md-fences-adv-panel`。
- **手写夹具结构**：`#write` 必须是 body 的**后代**（真实导出件为 `<div id="write">`）。写成 `<body id="write">` 会让所有 `body #write ...` 规则静默失效，验证结论全假。
- **多层引用勿用 `opacity`**：会叠加作用于整棵子树，三层正文衰减到约 0.64。2026-11-27 定为方案 C「纸叠层」：嵌套层去圆角/阴影、底色逐级加深（`#efe3d3` → `#e8d9c4`）、竖线 Clay → 深琥珀；色值全在 `:root` 的 `--quote-*`。
- **嵌套引用内的行内代码必须反相处理（2026-11-27 算过）**：引用内 code 底是半透明琥珀 `#d8a06f26`，与纸叠层的暖米底同色系，WCAG 底色对比度单层 1.102 → 二级 1.086 → 三级 1.070，越深越糊。故二级规则里覆写 `--mj-code-bg: #fffdfacc` / `--mj-code-border: #d977574d`（解法 ②），三级及更深继承，对比度升到 1.196 / 1.286。把底色改成「逐级变浅」无效（三级仍约 1.109），别再试这个方向。
- **纯 CSS 只能稳定区分到第三层**：`blockquote blockquote blockquote` 是后代选择器，会命中第三层及更深的所有嵌套引用，≥3 层共用三级底色，不会无限加深。
- **导出 HTML 代码块是 CodeMirror 结构**：外层 `pre.md-fences`，内部每行一个 `pre.CodeMirror-line`——initCode 必须只选 `pre.md-fences`，用 `pre` 会把每行都包 wrapper 挂按钮，结构全碎。
- **Typora「在 </body> 中添加」插入的是 HTML 片段**：粘贴裸 JS 不会执行且以纯文本显示在页面底部，必须用 `<script>` 包裹（参考的开源主题的分发文件自带包裹，容易想当然）。
- typora_plugin 的 auto_number 默认开启且其 CSS 会进导出 HTML → 文档手写编号时导出双重编号。typora_plugin 已撤除，此坑随之消失；若将来重新引入，在 settings.user.toml 写 `[auto_number] ENABLE=false`。

## 仓库收录范围（2026-11-27 约定）

- GitHub 只收主题本体与工程相关文件：`matoujie.css` / 插件 / 编辑器脚本 / Demo / `index.html` / README / `AGENTS.md` / 测试夹具 / `docs/` 存档 / 字体。
- 过程性文档不入库：需求建议草稿（`修改建议*.md`）、优化记录（`优化日志*.md`）等，`.gitignore` 已按模式排除；2026-11-27 已从仓库移除并归档到本机 `%TEMP%\mj-docs-archive-20261127\`（含 `SHA256.txt`）。`.workbuddy/` 与 `.mj-color-preview/` 同样只留本地。
- 已推送过的文件即便从当前版本删除，历史提交里仍可查到；彻底清除需改写历史并强推，属高风险操作，须先确认。

## 关键坑（勿重复踩）

- **特异性**：基础引用块样式是 `body #write blockquote` (0,1,2)，覆盖它的新规则必须带 `body` 前缀；`:is()` 取参数中最高特异性（`.md-hr` 是 class）。
- **`:has()` 只能向后看（2026-10-05 踩）**：`:has(+ X)` 是「**后继**兄弟是 X」，想表达「**前置**是 X」必须用前缀组合器 `:is(X) + el`。曾写 `el:...:not(:has(+ X))` 当「前置非 X」守卫，语义完全反向（守卫实际过滤的是后继），导致整组规则失效——用 `el.matches()` 逐层拆解定位（组件各自匹配、拼接后不匹配即语义错位）。此教训对本主题任何兄弟关系选择器都适用。
- **导出 DOM 结构事实**：Callout 导出为 `<div class="md-alert md-alert-note note">`（**不是** blockquote，且比编辑器多一个短类名 `note`/`tip` 等），`.md-alert-text` 是 `p > span`；分割线导出为 `<hr />`；`#write` 属性用单引号；导出把整套主题 CSS 与插件 script 内联进单个文件。卡片选择器靠 `:is(blockquote, .md-alert)` 同时命中两态。
- **编辑器 ≠ 导出 DOM（关键）**：Typora 编辑器里 `**粗体**`/`*斜体*` 渲染为 `span[md-inline=strong/em]`（无 strong/em 元素），链接外层还有 `span.md-link` 包裹，行内 HTML 可能再套 `span[md-inline=html]`；导出 HTML 才是干净的 em/strong/a。涉及这两类元素的规则必须双套选择器（编辑器 span[md-inline] / 导出干净 em/strong/a）。
- **按钮居中 quirk**：`:has()` 看不见纯文本节点，按钮与裸文字混排会被误居中；规避 = 文字用 `<span>` 包裹（参考的开源主题同样存在）。
- **打印**：`pre` 必须 `page-break-inside: auto` + `white-space: pre-wrap`，否则长代码横向溢出被裁切；长表格 `break-inside: auto` + `thead { display: table-header-group }` 实现表头逐页重复。
- **导出插件 script 内联陷阱（2026-10-05 修，插件自 9/28 起在导出件从未生效过）**：`matoujie-plugin.txt` 的注释/字符串里**严禁出现 `<script` 或 `</script>` 字样**——Typora 原样嵌入导出 HTML 后，注释里的 `<script>` 会成为真实开标签把脚本拦腰截断，后半段以注释残段开头触发语法错误，**且编译期失败不一定进 console.error**（用户侧完全静默）。修法：注释里的「script 标签包裹」等描述一律不带尖括号。另：**CodeMirror 行数统计必须数 `.CodeMirror-line` 元素**（`textContent` 无换行符，`split('\n')` 恒为 1，折叠阈值永远不触发）——editor.js 与 plugin 的行数/复制取文本都用元素拼接（lineText 同款）。
- **排查导出件插件是否生效**：headless 探针必须**异步**读数（setTimeout 800ms+ 配合 --virtual-time-budget），同步探针会在 DOMContentLoaded 之前执行导致误判「插件失效」；插件按钮在 pre 的父级 wrapper（.mj-code）里而非 pre 内，检测位置别查错。

## 验证方法（无 Typora 自动化时）

1. Python 查 CSS 括号配平（先剥注释和字符串）；JS 用 `node --check`。
2. 手写模拟 Typora DOM 的测试 HTML（引用 matoujie.css，注意 `<kbd>` 结构：`[<kbd>x</kbd>](url)` 渲染为 `<a><kbd>`，`*[...](url)` 为 `<em><a><kbd>`，粗体为 `<strong><a><kbd>`）。
3. 无头 Edge 截图核对：`"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless --disable-gpu --screenshot=out.png --window-size=WxH file:///...`；布局数值用注入 JS + fixed 定位 HUD 读 getBoundingClientRect（--dump-dom 会截断不可靠）。
4. **headless 截图只拍 load 同步状态**：setTimeout/rAF/scroll 事件里的 DOM 变化都拍不到（--virtual-time-budget=N 可推进虚拟时间让 debounce/rAF 跑完）；纯逻辑算法提取到 Node 里单测，DOM 注入与样式靠同步截图。
5. **优先用真实导出件当夹具**：`Matoujie Demo.html` 是仓库内保存的 Typora 导出快照（内联当时的整套 CSS + 插件；旧快照 theme-demo.html 已随分栏移除删除），比手写模拟 DOM 可信。做法：复制一份 → 在**最后一个** `</body>` 前追加探针 `<pre>` + `<script>`（第一个 `</body>` 在内联插件 JS 的字符串里，插错位置会静默破坏脚本、探针不跑且无报错）→ `--dump-dom --virtual-time-budget=8000` → 正则取回探针文本。**换新 CSS 验证时的坑（2026-10-05）**：主题 CSS 在导出件里是**两个 style 块**——开头的 `:root` 变量块是**导出模板自带**的（保留不动），含 `/** Matoujie Theme` 注释头的大块才是主题本体（整块换成 `<link href="matoujie.css">`）；换错块会导致旧主题规则残留在 link 之后，同特异性下把新规则全部覆盖、表现为新 CSS"没生效"。探针读插件产生的 DOM 必须**异步**读数（setTimeout 配合 --virtual-time-budget），同步读会在插件执行前读数而误判失效。
6. 布局断言看 `getBoundingClientRect`：同组元素 `top` 相同 = 同行，`top` 变大 = 折行；配合 `visibility`/`height` 判断分割线是否被吞。
