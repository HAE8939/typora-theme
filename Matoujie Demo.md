# Matoujie Demo

## 1. 文本 / Text

这是一段正文内容样式，以下是不同文本样式效果：**这是加粗文本样式**（Medium 500），<u>这是下划线样式</u>，*这是斜体字样式*，[这是超链接](https://github.com/)（注意链接图标），`This is a single line code style`，~~这是删除线效果样式~~，==这是文字高亮效果==，上下标样式：$\LaTeX$，X^2^，H~2~O，键盘键样式：<kbd>Command+Q</kbd>

This is a text content style and the following are the effects of different text styles: **This is a bold text style** (Medium 500), [This is a hyperlink style](https://github.com) (notice the link icon), *This is the italic font style*, ~~This is the strikethrough effect style~~, <u>This is the underline style</u>, `This is a single line code style`, keyboard key style: <kbd>Command+Q</kbd>, $\LaTeX$ X^2^ H~2~O, ==This is the text highlighting effect==

> 一段引用文本
> A blockquote for testing.

---

## 2. 字体系统 / Font System

**Inter** — 英文正文 / UI（Regular 400）
The quick brown fox jumps over the lazy dog. Good typography is invisible, but great typography is memorable.

**Noto Sans SC** — 中文正文（Light 300，视觉重量与 Inter Regular 对齐）
这是一段示例文字。信息、美感与秩序，是好的排版永恒追求的三件事。简洁，并不意味着简单。

**JetBrains Mono** — 代码块（Regular 400，含连字）
```javascript
const theme = {
  primary: "#d97757",   // Clay
  bg: "#faf9f5",        // Ivory
  font: "Inter",        // English
};
```

---

## 3. 标题层级 / Headings

### 三级标题 / H3

#### 四级标题 / H4

##### 五级标题 / H5

###### 六级标题 / H6

---

## 4. 代码块 / Code Blocks

单行代码样式 / Inline code：`README`

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ.get("OPENAI_API_KEY"))

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Write a haiku about Hokkaido."},
    ],
)

print(resp.choices[0].message.content)
```

---

## 5. 数学公式 / Math

设数据样本 $x_0\sim q(x_0)$，扩散模型的前向过程逐步加入高斯噪声：

$$
q(x_t \mid x_{t-1})=\mathcal N\bigl(x_t;\sqrt{1-\beta_t}\,x_{t-1},\,\beta_t\mathbf I\bigr),\quad t=1,\dots,T
$$

---

## 6. 引用 / Blockquotes

> 单层引用：读书破万卷，下笔如有神。
> Single quote: "Read ten thousand books, write as if inspired."

> 多层引用 / Nested:
> > 二级引用 / Level 2
> > > 三级引用 / Level 3

---

## 7. Callout 卡片 / Alert Cards

> [!NOTE]
>
> **Info Card** — 信息卡片，象牙色背景，暖色边框。适用于补充说明、背景知识。
>
> `this is code style`

> [!TIP]
>
> **Tip Card** — 提示卡片，绿色语义。适用于小贴士、最佳实践与正面建议。
>
> 导出 PDF 前先用当前主题预览一遍，可提前发现分页与配色问题。

> [!IMPORTANT]
>
> **Feature Card** — 深色卡片，Clay 强调色。适用于重要特性、核心概念。
>
> This is a Feature card with dark surface and warm accent color.

> [!WARNING]
>
> **Warning Card** — 警告卡片，琥珀色语义。适用于潜在风险、需注意或易出错的事项。
>
> 该操作会影响已导出的历史文件，执行前请先备份。

> [!CAUTION]
>
> **Danger Card** — 警告卡片，红色边框。适用于错误提示、危险操作提醒。
>
> 此操作不可逆，请确认后执行。

---

## 8. 列表 / Lists

### 8.1 无序列表 / Unordered

- 苹果 / Apple
- 香蕉 / Banana
  - 青香蕉 / Green banana
  - 熟香蕉 / Ripe banana
- 樱桃 / Cherry

### 8.2 有序列表 / Ordered

1. 第一步 / Step one
2. 第二步 / Step two
3. 第三步 / Step three

### 8.3 任务列表 / Task Lists

- [ ] 待办事项 / Todo item
- [x] 已完成事项 / Done item
- [ ] 另一个任务 / Another task

---

## 9. 表格 / Tables

| 项目 / Item | 数量 / Qty | 备注 / Note |
|:-:|:--:|:--:|
| 铅笔 / Pencil | 2 | HB |
| 橡皮 / Eraser | 1 | 白色 / White |
| 笔记本 / Notebook | 3 | A5 |

---

## 10. 链接图标 / Link Icons

以下链接会自动显示图标（钉）：

- [GitHub](https://github.com/)
- [Google](https://google.com)
- [Typora 官网](https://typora.io/)

锚点链接不显示图标：[跳转到顶部](#matoujie-demo)

---

## 11. 图表 / Diagrams

```mermaid
flowchart LR
  A[开始 / Start] --> B{判断 / Decide}
  B -->|是 / Yes| C[执行 / Do]
  B -->|否 / No| D[结束 / End]
```

```mermaid
sequenceDiagram
  participant U as 用户 / User
  participant A as 应用 / App
  U->>A: 打开文件 / Open file
  A-->>U: 渲染主题 / Render theme
```

---

## 12. 键盘标签

键盘标签：请使用 <kbd>Ctrl</kbd> + <kbd>C</kbd> 来复制文本。

## 13. 按钮标签


按钮标签：点击[<kbd>按钮</kbd>](可选，放置链接)查看详情。

其他按钮效果：*[<kbd>使用`*`改变样式</kbd>](可选，放置链接)*

其他按钮效果：**[<kbd>使用`**`改变样式</kbd>](可选，放置链接)**


独立一行只有按钮时自动居中：

[<kbd>按钮</kbd>](可选，放置链接)

独立一行只有按钮时取消居中：

<span>[<kbd>按钮</kbd>](可选，放置链接)</span>

---

## 14. 页签标签

每个面板第一行若是独立加粗行，会自动作为页签标签。
导出后点击页签切换，或用 Tab / Shift+Tab 键轮换。
不足两个面板时标记会被自动移除，不影响正文。

*tab*

> **页签一 / First**
>
> 每个面板第一行若是独立加粗行，会自动作为页签标签。

> **页签二 / Second**
>
> 导出后点击页签切换，或用 Tab / Shift+Tab 键轮换。

> **页签三 / Third**
>
> 不足两个面板时标记会被自动移除，不影响正文。

---

## 15. PDF 导出优化 / Print

打印 / 导出 PDF 时的行为（`@media print`）：

- 长代码块**自动换行并允许跨页**，不再横向溢出裁切
- 长表格允许跨页，**表头每页自动重复**，单行不断开
- 标题不落单（标题不会成为页面最后一个元素）
- 图片、表格行、列表项、引用块尽量不跨页
- 链接图标打印时自动隐藏

---

## 16. 代码块增强 / Code Blocks

> 需配合 `matoujie-plugin.txt`，**导出 HTML 后生效**。

- 每个代码块右上角有**复制按钮**（悬停显示），点击后反馈「✓ 已复制」
- 超过 20 行的长代码**默认折叠**，点击「展开全部」查看（阈值可在插件顶部 `CONFIG` 修改）
- 打印 / 导出 PDF 时自动全部展开、隐藏按钮

```
// MT-Deck 示例：读取并筛选本地 Prompt 卡片
const promptCards = [
  {
    id: 1,
    title: "室内效果图优化",
    category: "Interior",
    tags: ["写实", "灯光", "材质"],
    favorite: true
  },
  {
    id: 2,
    title: "小红书爆款标题",
    category: "Content",
    tags: ["小红书", "标题", "营销"],
    favorite: false
  },
  {
    id: 3,
    title: "产品需求分析",
    category: "Product",
    tags: ["PRD", "分析", "产品"],
    favorite: true
  }
];

function searchCards(keyword, cards) {
  if (!keyword.trim()) {
    return cards;
  }

  const query = keyword.toLowerCase();

  return cards.filter(card => {
    const searchableText = [
      card.title,
      card.category,
      ...card.tags
    ].join(" ").toLowerCase();

    return searchableText.includes(query);
  });
}

function getFavorites(cards) {
  return cards.filter(card => card.favorite);
}

async function loadPromptCards() {
  try {
    const response = await fetch("./prompts/index.json");

    if (!response.ok) {
      throw new Error(`加载失败：${response.status}`);
    }

    const data = await response.json();
    console.log(`成功加载 ${data.length} 张 Prompt 卡片`);

    return data;
  } catch (error) {
    console.error("无法读取 Prompt 数据：", error);
    return [];
  }
}

const results = searchCards("室内", promptCards);
const favorites = getFavorites(promptCards);

console.table(results);
console.log("收藏数量：", favorites.length);
```

