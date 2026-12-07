[王一帅](https://www.codefather.cn/user/1697067765011161089)
2026-12-05 10:54

阅读 238

最初规划 QuireKit 时，PPT 并不在计划里。但做到后面发现，只提供一个 DOCX 编辑器满足不了很多日常场景，于是决定先把 PPTX 补上来。市面上在线 PPT 和 AI PPT 已经很多了，既然做了，按 QuireKit 一贯的习惯还是想做出差异化。

平时天天和 AI 协作，我一直想追求的是**AI 占大头的人机协同**：人定方向、做取舍，重活交给 AI。既然 AI 扛大头，它就不能只是往模板框里填字的工具，而是得有审美、有设计思路、有自己的风格。

先看 QuireKit 0.3.0 原生 PPTX 编辑器（`@quirekit/pptx-editor`）在**零内置模板**下，按不同题材即场画出来的效果（在线体验：[https://quirekit.com/demo/pptx-editor/](https://quirekit.com/demo/pptx-editor/) · 文档：[https://docs.quirekit.com/pptx](https://docs.quirekit.com/pptx) ）：

![无内置模板：QuireKit AI PPT 按 6 种不同题材即场生成的原生 OOXML 幻灯片](https://pic.code-nav.cn/post_picture/1697067765011161089/550eIBPTItC6lZ2X.webp)

这些不是压平的图片或网页截图，而是标准原生 OOXML。每个文本框、矢量图形、表格和柱状图都能在浏览器里直接改，导出到 PowerPoint 或 WPS 照样可继续编辑。

## 一、删掉 26 套模板后，我用三条思路拆解“AI 设计能力”

最初做第一版时，我也试过内置 26 套好看模板配一个 `composeSlide` 自动套版命令。用下来很快发现问题：不管什么主题的 PPT，最后套出来的都是同一套壳子，根本不管风格和内容匹不匹配，非常死板，看两遍就腻。

把这 26 套模板全删掉后，我意识到一个问题：到底什么才是好的 PPT？以前看过许岑讲 PPT 的短视频，听过他在锤子科技做发布会的经历，再回想苹果、小米这些发布会，好的 PPT 背后其实有大量设计判断，设计师才是好 PPT 的灵魂。所以决定不再靠纯模板硬套，而是给 AI 引入“设计师”这个角色，按三条思路重做了一套体系：

|设计思路|解决的核心问题|落地机制|
|---|---|---|
|**1. 先建“设计大脑”**|解决“只会往框里填字，没有内容判断和节奏”|设计总纲（一页一结论、按内容选构图、3–5 页一强拍）+ 5 个按需场景技能 + 10 任务评测集 `window.pptxEval`，用结构和指标衡量好坏|
|**2. 拆解千份商业封面**|解决“版式能变，但画面素、缺底层视觉资产”|受限于拿不到完整商业 `.pptx`，我们按固定词表拆解了近 **1,000 张商业 PPT 首页封面**，光首页就包含足够丰富的视觉信号，用来分析好作品的共性，反推要设计哪些底层元素、质感效果和绘图工具（同时抛弃商业模板里占九成的单调版式）|
|**3. 先定设计语言，建 L0–L8 体系**|解决“放开自由画布后风格漂移、坐标失控”|延续我们做 QuireKit Design（先定设计语言、再做组件库）的思路，结合 Atomic Design、W3C Design Tokens、格式塔与 CRAP 原则沉淀八层可组装架构；再按真实样本做减法，把 22 张风格卡精简为 **16 张样本风格卡**、回退死板比例、移除易引起歧义的放射线装饰|

## 二、用设计系统替代固定模板，直接看四组实测

把一张空白画布直接丢给模型让它凭空设计，本质上还是在抽卡赌胜率。为了在模型还不够强的时候也能保住效果下限，我借了[前端](https://www.mianshiya.com/bank/1860931478862618626)写组件库、设计师沉淀组件资产的思路：不写死整页模板，而是在底层内置好可复用的版面网格、组件、参数化矢量元素和质感效果，让 AI 既能直接调用组装，也能照着这些资产去仿和变形。

具体落到代码里，就是五层可自由组合的设计资产：**16 张样本风格卡**（只给明度、留白与字号阶梯范围）、**OKLCH 感知色板**（直接复用 QuireKit Design / `@quirekit/ui` 自研的 OKLCH 色彩与对比度算法 `quireSrgbToOklch` / `quireContrastRatio`，保持色相自动推演色阶，正文按 7:1、辅助字按 4.5:1 对比度兜底）、**12 列语义版面网格**（`area: { columns, rows, band, bleed }`，引擎统一算边距与卡片换行对齐）、**16 个可换皮组件**（`bento`、`matrix`、`pyramid`、`layers`、`timeline`、`mock-email`/`phone`/`browser` 等），以及 **19 种参数化矢量装饰**（点阵、光晕、HUD 圆环、山脉、印章、细线框等原生可编辑图元）。

**同题换风**：同一份“全员数据安全培训”，切到 `tech-glow`、`flat-illustration`、`type-poster` 三张风格卡，连里面的钓鱼邮件模拟组件 `mock-email` 都跟着整套视觉自动换皮：

![同一全员数据安全培训题材在科技光效、扁平插画与瑞士网格三种风格下的原生输出](https://pic.code-nav.cn/post_picture/1697067765011161089/kk2JYd83Qe6ocwn1.webp)

**库外即场定制**：风格库里没有“旧报纸”，实测只给一句“按旧报纸头版风格做城市更新口述史读书会分享”，模型直接提炼风格卡，现场排出报头、双线分栏、方章和红圈批注：

![自然语言指定旧报纸头版风格生成的 4 页城市更新口述史原生幻灯片](https://pic.code-nav.cn/post_picture/1697067765011161089/JLq9g5IU0JWncCeN.webp)

**原生数据表图**：银行三季报不贴死图，沿用主题色板渲染原生 OOXML 账簿式表格和焦点高亮柱状图，导回 PowerPoint 双击柱状图照样能改数：

![商业银行三季报实测：封面、大数 KPI、账簿式原生表格与焦点高亮原生柱状图](https://pic.code-nav.cn/post_picture/1697067765011161089/dxSKljbGjQjDUwY3.webp)

**双轨配图**：开生图时共享角色锚点并行调 Qwen-Image，12 页《乌鸦喝水》画风一致、识字页自动切回卡片；关生图时模型自绘原生 SVG 矢量（自动补 Office 位图兜底）：

![乌鸦喝水课件双轨配图对比：开启 Qwen-Image 并行文生图与关闭生图后的模型自绘矢量 SVG](https://pic.code-nav.cn/post_picture/1697067765011161089/MLe1UWUKTeLQAnHm.webp)

## 三、为固定模板也预留了套用方案

不内置模板，不代表排斥固定版式。遇到学校、企业等有固定模板规范的场景，QuireKit 支持直接导入一份 `.pptx` 作为模板套用，并预留了模板来源接口（`PptxTemplateSource`），后续也可以扩展为专属或在线模板库。绑定模板后，引擎会在浏览器里自动解析示例页与母版（归类页面角色，提取各槽位字数上限、重复项与安全自由区），自动屏蔽 `drawSlide`、`setDeckDesign` 等重设计命令，让 AI 切到 `addTemplatePage` 按原模板合规填页。

## 四、六阶段共创：把拍板权留给人

我想追求的是人机协同，所以交互不做“输一句话盲抽 15 页”的黑盒，而是把方向拍板权留给人，每一步决策直接存进文件：

![流程图：QuireKit AI PPT 六阶段共创流程：把决定权还给人](https://pic.code-nav.cn/post_picture/1697067765011161089/nbK8xfOBwhjCqlDE.webp)

两个关键细节：一是挑方向用用户的真实标题渲染 2–3 套样稿，展示前先跑约 **17ms** 静态排版测量，直接滤掉溢出和重叠；二是把 `QuireKit.Brief / Plan / Theme / Directions` 写入标准 `.pptx` 自定义属性，外部软件打开无感，回到 QuireKit 随时恢复大纲，改第 4 页只局部重绘第 4 页，不冲掉手改页和已生成的配图。

## 五、不只是从零生成：AI 能像真人一样操作整套原生 PPTX

设计思路和风格卡别人都可以借鉴，但很多 AI PPT 工具的短板在于“只能一次性重画整页，没法真正在编辑器里细改”。QuireKit 直接把底层编辑器的 **42 个原生 OOXML 命令**开放给 AI，让它不只是生成器，而是能像真人一样动手改稿：

|操作维度|AI 可直接执行的原生操作|
|---|---|
|**精细排版与对象编辑**|单独或按语义单元整体移动缩放（`moveShapes` / `setShapeBounds`）、对齐、叠放层级、旋转翻转、拆组合、改字号字体对齐与多级缩进、调填充描边|
|**原生表格与图表原位改数**|保留单元格原格式直接改某个格子的内容（`setTableCellText`）、原位替换柱状图/折线图的分类与系列数值（`setChartData`），以及插入表格、图表与图示|
|**原生动画与页面切换**|按现场演讲或自动播放节奏批量配动画（`applyMotion`），也能给单个元素或成组卡片精确增删进入/强调/退出动画，并设置页面切换（`setSlideTransition`）|
|**页面、备注与模板填页**|增删复制隐藏页、写演讲者备注、切换母版版式（`setSlideLayout`），以及固定模板模式下的合规填页（`addTemplatePage`）|

这些操作延续了我们从 Classic（DOCX 编辑器）就开始设计的**命令自描述机制**：通过 `@quirekit/extension-authoring` 的 `defineCommand`，每条命令本身就自带面向 AI 的说明、参数 Schema 和校验规则，覆盖同名命令时连同描述一起替换，如今已经作为 QuireKit 通用的产品语言复用在各个编辑器里。所有操作与人工点工具栏走同一条事务和撤销栈，一次 AI 批量调用对应一步可撤回的历史记录。

## 六、撑住这套效果的四条工程原则

![流程图：AI 核心与编辑器解耦架构：人、脚本与 AI 共用同一套能力](https://pic.code-nav.cn/post_picture/1697067765011161089/dS4KrVOPtDzJtCrK.webp)

1. **AI 核心统一收口 + 自描述解耦**：用 `pnpm ai:boundary:check` 做自动化约束，凡是模型可见的工具、视图和系统说明全归 `@quirekit/ai-runtime`，功能包只靠自描述命令声明能力，不私自塞 tool 和 prompt。无论底层扩充多少组件和命令，模型面对的始终是最小 3 工具（`document_read / edit / help`）+ `slide_look` + 按需 `skill_read`。
2. **同一套命令表面 + 接住模型自然写法**：工具栏、业务脚本和 AI 走同一份命令注册表和撤销栈。`document_edit` 支持同批次引用新建页，并兼容模型常见的参数别名与省略写法，拿 41 次真实对话里曾被拒的 182 条操作回放，通过率拉到了 **152 / 182**。
3. **结构体检 + 看图 + 三方合并回退**：先用 `parseSlideStructure` 按格式塔规则把散落形状聚成语义树，确定性标出重叠、溢出和连接线压字；多模态模型可通过 `slide_look` 在完稿前看一眼实际画面和生成图；在已有 `.pptx` 上拒绝 AI 修改时，`@quirekit/office-kit-pptx-editor/merge` 按 OOXML 节点做三方合并，不会抹掉用户等待期间的并发手改。
4. **用真模型评测砍掉“看似聪明”的优化**：拿 10 任务评测集跑完多轮回归后，我们直接关掉了原本以为更快的并行子助手（上游按账号串行排队，并行 **9 分钟**反比串行 **8.3 分钟**慢）；验证了不能关深度思考（关掉后 98 秒撞 48 轮上限只出 5 页重叠稿，开启后 41 轮出 16 页）；并保持消息严格只追加、仅页头变动时重报页头，保住约 **196k token** 的前缀缓存。

## 七、开源与商业边界

QuireKit 底层核心（165+ npm 包）全部 **MIT 开源**，包含 OOXML 读写与预览编辑底座 `@quirekit/office-kit-pptx`、`@quirekit/office-kit-pptx-preview`、`@quirekit/office-kit-pptx-editor`（衍生自 Yuichiro Yamashita 的 MIT 项目 `office-kit/pptx`），以及完整的 `@quirekit/ai-*` 运行时。

上层开箱即用的完整编辑器与 AI 工作台 **`@quirekit/pptx-editor`** 为商业组件，可直接 npm 安装，开发与内部评估免费，仅未授权生产部署显示轻量水印。我们目前的商业目标主要面向企业集成，也不靠向大家收 AI 费用盈利：QuireKit 所有产品线都内置了 AI 智能体面板，直接配置自己的模型 API Key 就能用；对于普通用户，官网上的在线工具全部授权无水印、免费开放，后续我们也会面向个人用户封装更好用的独立工具，帮大家省下一些常见办公软件的会员费。

- QuireKit 官网：[https://quirekit.com](https://quirekit.com/)
- PPTX 在线体验：[https://quirekit.com/demo/pptx-editor/](https://quirekit.com/demo/pptx-editor/)
- 开发文档：[https://docs.quirekit.com/pptx](https://docs.quirekit.com/pptx)
- GitHub（MIT 核心）：[https://github.com/quirekit/quirekit](https://github.com/quirekit/quirekit)

后续会有文章拆解我们在开发 PPTX 编辑器和 AI 能力时解决的底层技术问题，有感兴趣的细节欢迎留言告诉我。