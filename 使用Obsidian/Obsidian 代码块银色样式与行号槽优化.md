---
created: 2026-12-29T10:47
---

---

> [!NOTE] 优化目标
> 将 Monokai 浅色模式下的深黑代码块改为**银色背景 + 细边框 + 浅底高对比语法高亮**，收窄并居中 `code-styler` 行号槽，并尽量避免列表内代码块遮挡竖向连接线。同步生效于全部 6 个仓库（`Collection`、`English`、`Exam`、`Read`、`Study`、`Work`）。

### 1. 修改了哪些文件

- 新增 CSS 代码片段（6 个仓库内容完全一致）
	
  - `.obsidian/snippets/codeblock-style.css`
	  
- 启用代码片段（6 个仓库）：
	
  - `.obsidian/appearance.json` → `enabledCssSnippets` 中加入 `"codeblock-style"`
	  
- 示例笔记列表缩进修复（`Study`）：
	
  - `编程面试及项目/项目/Macando项目/工程部分/500 错误排查与私有库组网方案.md` 第 75–80 行（` ```sql ` 代码块原本顶格写 0 空格，前后空行却是 4 空格，补齐 4 空格缩进以归属到列表项内）

### 2. 核心实现与踩坑记录

#### (1) 银色背景与浅底语法高亮

- **原因**：`Monokai/theme.css` 在 `.theme-light` 下依然将 `--code-background` 设为 `#2c292d`、`--code-normal` 设为 `#ffffff`，而 `code-styler` 插件默认回退读取这两个变量。
	
- **改法**：在 `body.theme-light` 中覆盖 `--code-*` 与 `--code-styler-codeblock-*` / `--code-styler-gutter-*` 变量（不改动 `--code-styler-inline-*`，避免影响 `inline-code-style.css` 的行内代码胶囊）：
	
  - 代码块背景：`#ebedf0`
	  
  - 行号槽背景：`#e3e6ea`
	  
  - 标题栏背景：`#e2e5ea`
	  
  - 细边框：`#d0d5dc`
	  
  - 浅底语法高亮（GitHub Light 风格）：深炭正文 `#24292f`、关键字 `#cf222e`、字符串 `#116329`、数字 `#953800`、运算符/类型 `#0550ae`、函数 `#6f42c1`、注释 `#6e7781`。
	  
  - 同时覆盖阅读模式 Prism（`pre[class*="language-"] .token.*`）与实时预览 CM6（`.HyperMD-codeblock span.cm-*`）。
	  
  - 深色模式 `body.theme-dark` 保留暗底配色（`#1f1f1d` / `#191917`）。

#### (2) 行号槽收窄并水平居中

- **原因**：`code-styler` 默认 `min-width: 32.67px` 加左右内边距共 `44.5px` 宽，且 `text-align: right`、`direction: rtl`、`box-sizing: content-box`，导致数字偏右且底部多出 `2px` 溢出边框。
	
- **改法**：

  - 定义 `--cb-gutter-width: 28px`，强制 `width` / `min-width` 为 `28px`、`padding: 0`、`box-sizing: border-box`、`text-align: center`、`direction: ltr`。
	  
  - 同步把实时预览代码正文左距改为 `calc(var(--cb-gutter-width) + var(--language-border-width, 0px) + 12px)`。
	  
  - 若以后经常有 100+ 行的代码块觉得紧凑，将 `--cb-gutter-width` 调为 `34px` 即可。

#### (3) 列表竖向连接线与 4 个踩坑

1. **顶层代码块内的缩进代码（如 ASCII 架构图）被误判为列表缩进**：

   - 最初使用了 `:has(.cm-indent)` 选择器，结果像 `        │` 这种**代码内容自身的缩进**在 CM6 里也带 `.cm-indent`，导致顶层代码块出现锯齿状右移和多余竖线。
	   
2. **只匹配 `.cm-hmd-list-indent` 时，只有首行右移、中间行没右移**：
	
   - Obsidian Live Preview 只在**列表内代码块的首行（`.HyperMD-codeblock-begin`）**标记 `.cm-hmd-list-indent` / `padding-inline-start`，而正文行和结束行只有 `.cm-indent`（且内部多出一条灰线）。
	   
   - **最终修复**：严格锚定在带列表缩进的首行 `.HyperMD-codeblock-begin`，再用相邻兄弟链 `+ .HyperMD-codeblock:not(.HyperMD-codeblock-begin):not(.HyperMD-codeblock-end)` 逐行匹配到 `.HyperMD-codeblock-end` 立即终止（支持最长 21 行），并隐藏内部 `.cm-indent::before`。既能完整右移列表内代码块，又绝不误伤任何顶层代码块（无论在上方还是下方）。
	   
3. **结束行 ` ``` ` 凸出 & 竖线水平错位 `2px`**：
	
   - 通过像素对比，`margin-left: 24px` 时左侧补线应设为 `left: -8px`（而非 `-10px`），才能与上下原始竖线完全齐平。
	   
4. **竖线每行交界处的深色小节**：
	
   - 若所有行都写 `top: -1px; bottom: -1px;`，半透明的 `--indentation-guide-color` 会在相邻行重叠 `2px` 导致颜色叠深。
	   
   - **修复**：中间行改为 `top: 0; bottom: 0;`，仅首行 `top: -1px`、末行 `bottom: -1px` 分别跨过上下 `1px` 边框衔接原始竖线。

### 3. 如何快速调整或回退

- **调银色深浅 / 边框颜色**：修改 `.obsidian/snippets/codeblock-style.css` 顶部的 `--cb-bg`、`--cb-gutter-bg`、`--cb-border`。
	
- **调行号槽宽度**：修改 `--cb-gutter-width`（默认 `28px`）。
	
- **生效方式**：Obsidian → **设置 → 外观 → CSS 代码片段** 点刷新按钮。
	
- **回退**：在 **设置 → 外观 → CSS 代码片段** 中关闭 `codeblock-style` 即可立即恢复原样式。
