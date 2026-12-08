# English Learning Review Website

## Project Overview

小学英语复习网站，单文件 HTML 应用（无构建工具），提供听写练习、语法练习和打印功能。

## Files

| File | Purpose |
|------|---------|
| `6B_review.html` | 6B 复习网站主文件（单文件应用，包含 HTML/CSS/JS 和所有数据） |
| `7A.html` | 7A 复习专题（单文件应用；含单词/词组/句子/语法/闪卡/朗读/范文/默写卷/打印九大模块，原名 `7A单词_review.html`） |
| `7A单词/` | 7A wordlist 截图数据源（1-6.jpeg，单词 + 词组） |
| `7A句子/` | 7A Notes 截图数据源（132-139.jpeg，重点句子 + 讲解短语） |
| `7A语法/` | 7A Grammar check 截图数据源（140-148.jpeg，每单元语法讲解） |
| `7A短语/` | 7A Unit 6 重点表达截图数据源（`微信图片_20261204144010_591_1030.png`，已合并进主 DATA 的 phrases） |
| `7A默写/` | 7A 默写卷 docx 数据源（`2026 7A U1默写卷.docx`、`2025 7A U2默写卷.docx`、`7A U3默写卷(1).docx`、`7A U4默写卷.docx`、`2025 7A U5默写卷.docx`、`7A U6默写卷.docx`、`2026 7A U7默写卷.docx`，以及期中复习 `U1-4 期中复习默写卷.docx` + `U1-4 期中复习背诵卷(1).docx`，✍️ 默写卷 / 📝 范文 tab 的数据源） |
| `7A 单词录音、课文录音/` | 7A 教材配套 MP3（8 个单元子目录共 61 个文件，🎤 朗读 tab 的音频源；已提交进 git，Pages 线上可用） |

> 注：6B 的原始数据源文件（`6B知识梳理单.html/.pdf`、`6B U7/U8 知识梳理.docx`）已删除；6B 的全部数据已内嵌在 `6B_review.html` 中。

> `7A.html`（原名 `7A单词_review.html`）由 `6B_review.html` 模板裁剪而来：保留「单词听写 / 词组听写 / 句子听写 / 语法练习 / 打印练习」五个 tab 并新增「🎴 闪卡」「🎤 朗读」「📝 范文」「✍️ 默写卷」四个 tab（共九个），去掉了专项默写（dictation）与语法汇总（grammarReview）；localStorage key 为 `7a_words_review_progress`（`state.unit` 也随进度保存，重新打开页面自动恢复上次选中的单元）。数据规模：words 362 / phrases 374 / sentences 209 / grammar 69（53 选择 + 16 填空）/ readings 61 段教材录音（Unit 1-8）+ ESSAYS 8 篇单元范文（U1-4 提升版/基础版）+ DICTATION 默写卷 53 节（Unit 1-7 各 7 节，另加 Unit 1-4 各 1 节「期中复习」）。各单元语法专题：U1 be动词一般现在时 · U2 行为动词一般现在时(三单) · U3 人称代词 · U4 时间介词+频度副词 · U5 可数与不可数名词 · U6 疑问句 · U7 some-any+there be · U8 现在进行时。

### 🎤 朗读 tab（7A 独有）

- 数据为 `READINGS` 数组（61 条）：`{u, part, title, file}`，`file` 是相对 `7A 单词录音、课文录音/7A Unit{u} 单词录音、课文录音/` 的文件名（⚠️ Unit 4 Reading 文件名是双空格 + 小写 `.mp3`，源文件如此）；音频地址用 `encodeURI()` 编码。
- 每段录音一张卡片：原生 `<audio>` 播放器（0.75x/1x 调速）+ 🎙️ 录音跟读（`getUserMedia` + `MediaRecorder`，浏览器本地录音）+ 标记完成。
- 录音 Blob 只存内存（模块级 `_recs`，刷新失效，不进 localStorage）；完成一次跟读自动标记已朗读。完成状态存 `state.readings`（key `"{u}:{part}"` → true），随 `loadProgress`/`saveProgress` 持久化。

### 📝 范文 tab（7A 独有）

- 数据为 `ESSAYS` 数组（8 条：Unit 1-4 各「提升版 / 基础版」各一篇）：`{u, level, title, paras:[...]}`，数据源 `7A默写/U1-4 期中复习背诵卷(1).docx` 的「单元范文」。
- 每个单元按范文卡片展示：`🔊 朗读全文`（复用 `speak()`）、`🙈 隐藏原文` / `👁 显示原文`（隐藏状态存内存 `state.essayHidden`，不持久化）、`✅ 标记已背诵`。
- 已背诵状态存 `state.essays`（key `essay-{索引}` → true），随 `loadProgress`/`saveProgress` 持久化；按当前选中单元过滤，U5-8 显示「暂无范文」提示。

### ✍️ 默写卷 tab（7A 独有）

- 数据为 `DICTATION` 数组，每单元多个分节（数据源 `7A默写/` 下各单元 docx）：`{u, sec, label, rev, words, phrases, sentences, fill, complete}`；U1-U7 各 7 节（Welcome / Reading I / Reading II / Grammar & Pronunciation / Integration A-C / Integration D / 词组卷），另加 U1-U4 各 1 节 `sec:'midterm'` label「期中复习」（数据源 `U1-4 期中复习默写卷.docx`；U3-U7 最后一节 label 为「重点表达（背诵/默写）」）。
- 每节按原卷顺序分六组：`rev`（英译中复习，👁 点击显示中文，不录入）、`words` / `phrases` / `sentences`（看中文默写英文，输入 + 校验）、`fill`（词汇检测：英文题干 + 括号提示，填词形）、`complete`（完成句子：中文 + `given` 填空支架，答案填完整句）。条目格式 `{zh, en, alt?, given?}`：`alt` 为可接受的其他写法（`checkAnyAnswer` 任一命中即算对，主 DATA 的 words/phrases/sentences 同样支持 `alt`）；句子的 `given` 是原卷填空支架，显示为提示、答案仍是完整句。
- 进度 key `dict-{u}-{sec}-{type}-{i}`，存 `state.dictAnswers`（`{correct, userInput}` 或 `{revealed:true}`），随 `loadProgress`/`saveProgress` 持久化；重做分两级：顶部「重做本单元」（`clearDictProgress`，按当前单元清除）和每节节头的「↩️ 重做本节」（`clearDictSection`，只清该分节，有作答记录时才显示）。
- 「🖨️ 打印默写卷」按原卷版式生成可打印空白卷（Revision/Words(词性)/Phrases/Sentences/词汇检测/完成句子 分组，填空句带支架），支持 `print-grid cols-2/3/5`。
- 默写卷的知识点已同步合并进主 DATA（U1：words +age，phrases +44 条，sentences +22 条；U2：words +kite/yummy，phrases +42 条，sentences +24 条；U3：words +together，phrases +46 条，sentences +22 条；U4：words 无新增，phrases +47 条，sentences +20 条；U5：words +break，phrases +35 条，sentences +22 条；U6：words +design，phrases +39 条，sentences +20 条（另给 3 条已有句子补 alt）；U7：words 无新增（need 已在 U5 合并），phrases +37 条，sentences +19 条；期中复习卷：words +hobbies/matches/jogging/activities/videos，phrases +12 条，sentences +5 条），因此闪卡/单元听写/打印练习都能覆盖。
- **新增默写卷时必须同时合并到主 DATA**（单词/词组/句子听写），按英文规范化后去重；单词只收单个词，多词条目归入 `phrases`，`phrases` 与 `sentences` 的英文互不重叠。仅作为已有条目的词形/句式变体（如 `matches`/`match`、`be good at sport`/`be good at sports`、长句中的片段）不重复添加，可给已有条目补 `alt`。
- 合并时的两条不变量（与 U1 保持一致）：DATA.words 只放单个词（不含多词条目），且 `phrases` 与 `sentences` 的英文互不重叠——同一句中英只归入其中一个数组。

## Architecture

`6B_review.html` 是一个自包含的单文件应用，结构为三层：

1. **CSS**（`<style>` 标签内）— 响应式布局 + 打印样式
2. **HTML**（`<body>` 内）— 侧边栏导航 + 顶部标签 + 内容区容器
3. **JavaScript**（`<script>` 标签内）— 数据 → 状态管理 → 渲染引擎

### JS 代码结构（按出现顺序）

```
DATA 对象           -- 所有练习数据（words / phrases / sentences / grammar / dictation / grammarReview）
state 对象          -- 当前 UI 状态（unit / tab / mode / answers）
loadProgress()      -- 从 localStorage 恢复进度
saveProgress()      -- 持久化进度到 localStorage
selectUnit()        -- 侧边栏单元切换
selectTab()         -- 顶部标签切换
getItems(tab)       -- 按当前 unit 过滤数据
normalize()         -- 答案标准化（小写/标点/空格）
checkAnswer()       -- 答案校验（容错比较）
speak()             -- Web Speech API TTS 朗读
render()            -- 总调度，按 tab 分派到具体渲染函数
renderDictation()   -- 渲染听写卡片（单词/词组/句子共用）
submitAnswer()      -- 提交听写答案
showHint()          -- 句子提示（逐步显示首字母）
renderGrammar()     -- 渲染语法练习
submitGrammar()     -- 提交选择题答案
submitGrammarFill() -- 提交填空题答案
renderPrint()       -- 渲染打印界面
doPrint()           -- 生成练习卷并触发 window.print()
showDictationPrint()      -- 专项默写打印：勾选界面
toggleAllDictationCheckboxes() -- 全选/取消全选默写勾选框
doPrintDictation()        -- 生成专项默写练习卷并触发打印
renderGrammarReview()     -- 渲染语法汇总练习（跨 Unit 1-8 综合复习）
submitGrammarReview()     -- 提交语法汇总选择题
submitGrammarReviewFill() -- 提交语法汇总填空题
clearGrammarReviewProgress() -- 重做全部语法汇总
doPrintGrammarReview()    -- 生成语法汇总练习卷并触发打印
resetProgress()     -- 重置所有进度
```

## Data Format

### words / phrases / sentences

```js
{u: <unit_number>, en: "<english>", zh: "<chinese>"}
```

- `u`: 单元编号（整数，如 1-8）
- `en`: 英文内容（用户需要输入的答案）
- `zh`: 中文提示（显示给用户的内容）

### dictation

```js
{id: <序号>, en: "<english>", zh: "<chinese>"}
```

- `id`: 序号（整数）
- `en`: 英文句子（正确答案）
- `zh`: 中文提示（显示给用户）

专项默写是跨单元的综合句子练习，独立于 unit 分组。

### grammarReview（语法汇总）

```js
{u: <unit>, topic: "<语法专题>", type: "choice"|"fill", q: "...", opts: [...], ans: <索引或字符串>, exp: "..."}
```

跨 Unit 1-8 的综合语法复习题（数据源：`六年级下册语法归纳.doc` 的"学以致用"+各单元知识点）。
- `topic`: 语法专题标签（如"形容词与副词"、"be going to"），用于展示分组
- 字段同 grammar；通过侧边栏「📋 语法汇总」入口进入，支持在线练习和打印（仅题目）
- 进度 key 格式：`greview-<索引>`

### grammar

```js
// 选择题
{u: <unit>, type: "choice", q: "<题目>", opts: ["A", "B", "C", "D"], ans: <正确选项索引0-3>, exp: "<中文解析>"}

// 填空题
{u: <unit>, type: "fill", q: "<题目，用____表示空格>", ans: "<正确答案字符串>", exp: "<中文解析>"}
```

### DICTATION（✍️ 默写卷，仅 7A）

```js
// 每单元多个分节；rev = 英译中复习 {en, zh}；其余为 {zh, en, alt?, given?}
{
  u: <unit>, sec: "<分节id>", label: "<Welcome / Reading I / ... / 期中复习>",
  rev: [{en: "greet each other", zh: "互相问候"}],
  words: [{zh: "介绍", en: "introduce"}],
  phrases: [{zh: "在同一个班级", en: "in the same class", alt: ["..."]}],
  sentences: [{zh: "张晶准备好介绍她自己了吗？", en: "Is Zhang Jing ready to introduce herself?",
               given: "______ Zhang Jing ______ ______ ______ herself?"}],
  fill: [{zh: "The girl enjoys ____ (chat) with her classmates.", en: "chatting"}],
  complete: [{zh: "我的弟弟通常在早晨练习说英语。",
              en: "My brother practises speaking English in the morning.",
              alt: ["My brother practices speaking English in the morning."],
              given: "My brother ____ ____ ____ English ____ the morning."}]
}
```

- words / phrases / sentences / fill / complete 条目的 `alt`（可选数组）：同义写法/缩写展开任一命中即算对，主 DATA 同样支持。
- `fill` 的 `zh` 是英文题干（含 `____` 与括号提示），答案是词形；`complete` 的 `zh` 是中文、`given` 是英文填空支架、`en` 是完整答案。

## How to Add a New Semester / Book

以 7A 为例，完整步骤：

### 1. 创建新文件

复制 `6B_review.html` 为 `7A_review.html`，然后修改：

### 2. 替换 DATA 对象中的数据

在 `<script>` 标签内找到 `const DATA = {`，替换四个数组：

```js
const DATA = {
  words: [
    {u:1, en:"...", zh:"..."},
    // ...
  ],
  phrases: [
    {u:1, en:"...", zh:"..."},
    // ...
  ],
  sentences: [
    {u:1, en:"...", zh:"..."},
    // ...
  ],
  grammar: [
    {u:1, type:"choice", q:"...", opts:["A","B","C","D"], ans:0, exp:"..."},
    {u:1, type:"fill", q:"...", ans:"...", exp:"..."},
    // ...
  ]
};
```

### 3. 更新侧边栏导航

在 HTML 的 `<nav class="sidebar">` 中修改单元按钮：

```html
<h2>📖 7A复习</h2>
<button class="nav-item active" onclick="selectUnit('all')">全部单元</button>
<button class="nav-item" onclick="selectUnit(1)">Unit 1 标题</button>
<button class="nav-item" onclick="selectUnit(2)">Unit 2 标题</button>
<!-- 按需增减 -->
```

### 4. 更新页面标题和 localStorage key

- `<title>` 标签改为新名称
- 搜索 `6b_review_progress` 改为 `7a_review_progress`（避免与旧数据冲突）

### 5. 从知识梳理单提取数据的方法

数据源文件（如 `6B知识梳理单.html`）的结构规律：

- 单词在 `<h2>一、 单词</h2>` 之后的 `<p class="item">` 标签中
- 词组在 `<h2>二、 词组</h2>` 之后
- 句子在 `<h2>三、 句型</h2>` 之后
- 每个 `<p class="item">` 格式为：`<span class="num">序号.</span> 英文 中文`
- 语法说明在 `<h2>四、 语法</h2>` 或 `知识点总结` 之后（需人工编写为练习题）

提取数据时让 Claude 读取源文件并按 DATA 格式输出 JSON。语法练习题需要根据语法说明手动编写，每个语法专题建议 8-10 题（6 选择 + 2-4 填空）。

**截图数据源（7A 方式）**：若数据源是教材截图（如 `7A单词/`、`7A句子/`、`7A语法/` 中的 .jpeg），让 Claude 直接用 Read 工具读取图片转写：

- wordlist 截图：headword（单个词，含连字符词如 `paper-cutting`）归入 `words`，缩进的多词条目（如 `be good at`、`come true`）归入 `phrases`；忽略音标和页码；中文取主要释义、去掉词性缩写。
- Notes / 重点句截图：编号的核心句归入 `sentences`，讲解中明确教授的短语补入 `phrases`（需与 wordlist 已有短语去重）。
- Grammar check 截图：仅提供语法讲解，不含练习——练习题须据此手写。

转写量大时可并行派发子代理（每张图一个），返回结构化 JSON 后合并。完成后用 node 校验：DATA 可解析、单元内无重复、选择题 `ans` 索引在选项范围内、`<script>` 语法 OK。

## Conventions

- 所有内容在单个 HTML 文件中，不拆分文件
- 不使用任何外部依赖或 CDN
- CSS 变量定义在 `:root` 中
- 进度数据存储在 localStorage，key 格式为 `{book}_review_progress`
- 答案校验：大小写不敏感、忽略尾部标点、空格规范化
- 语法题的 `ans` 字段：选择题为选项索引（0-3），填空题为字符串
