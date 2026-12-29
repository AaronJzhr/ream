# Ream AI 上下文包（单文件版 · v0.11.0）

> 这是给 AI 的「Ream 笔记生成说明书」，不是一篇要渲染的笔记。请完整读取本文件后再开始生成。
> 本文件由 `npm run ai:resources` 从 `src/lib/uiSchemaData.ts` 自动生成；当前支持 37 种声明式节点、88 个图标。

## 0. 硬性规则

1. 先设计教学表达再选实现：知识正文用普通 Markdown（标题/列表/表格/公式/代码/图片/引用），涉及结构、原理、波形、状态变化时必须配可视化，不要默认堆基础控件。
2. 声明式 UI 现在支持 37 种节点：基础 UI、复合节点（tabs/accordion/table/quiz）和 12 种 SVG 绘图节点（svg / svg-rect / svg-circle / svg-ellipse / svg-line / svg-polyline / svg-polygon / svg-path / svg-text / svg-g / svg-arrow / svg-grid）；简单结构图、电路图、框图、坐标系/波形优先用声明式 svg 节点并绑定 state。
3. 声明式 svg 只支持白名单 svg-* 节点与属性，不支持脚本、滤镜、marker、逐帧动画或参数化专业组件（chip/register/waveform 等）；复杂静态插图可画成 assets/*.svg 用 Markdown 图片引用，复杂动态仿真用本地 HTML 沙箱组件。
4. 动态电路、电平/时序/协议、状态切换：简单场景优先用声明式 svg + state 绑定 + 图形 onClick（set/toggle/add/reset）；需要 Canvas 动画/算法仿真时用本地 HTML 沙箱组件：提供完整 components/<id>/manifest.json + index.html，用内联 SVG/Canvas + 原生 JS 实现，并让按钮/开关/滑块直接改变图形（线路/开关/颜色/波形/数值）。
5. 所有按钮/开关/滑块/选择器必须绑定 state、动作或 JS 事件，不要放无功能的装饰按钮；图形应标注信号、电压、单位、方向和状态。
6. 节点、字段、svg-* 子节点名、图标名、组件名必须来自本清单与 icons 文件，不要编造不存在的节点（如 waveform / bitfield / chip）；不确定就查本文件或直接说明不支持。
7. 普通文字、表格、代码、公式、声明式 svg、assets/*.svg 与 HTML 沙箱交互组件合理混合，避免为了交互而交互；生成后按“教学笔记可视化规范”逐项自检。

### 0.1 教学笔记可视化规范（必须遵守）

**总原则**：先做教学内容设计，再选实现方式：知识讲解的目标是让读者看懂原理，不要默认生成 card + text + switch + alert 的纯文字控件；交互必须服务于观察原理。

**声明式 UI 的边界**：声明式 UI 包含基础 UI/复合节点和 12 种 SVG 基础绘图节点（svg 容器 + svg-rect/circle/ellipse/line/polyline/polygon/path/text/g/arrow/grid），可以画芯片结构、框图、电路和坐标系并用 state 绑定颜色/坐标/显隐/文字；但还没有参数化专业组件（chip/pinout/register/waveform/state-machine 等），也没有脚本、滤镜、逐帧动画。

**静态图（结构 / 电路 / 框图 / 流程）**：涉及硬件结构、内部原理、模块关系、数据流向、电路图、框图、流程图时，优先用声明式 svg 节点绘制（可随主题/状态变化、可直接交互）；较复杂的静态插图也可以画成 SVG 文件保存到文档同目录 assets/，正文用 Markdown 图片语法 ![说明](./assets/xxx.svg) 引用；图中标注信号名、元件、方向、单位和状态。

**动态图（电平 / 时序 / 状态 / 仿真）**：涉及电平变化、时序、通信协议、开关通断、状态切换、引脚复用、寄存器位域等动态原理时，简单场景优先用声明式 svg + 状态绑定（fill/stroke/opacity/坐标/文字/visibleWhen）和图形 onClick 动作（set/toggle/add/reset）；需要复杂动画/Canvas 逐帧/算法仿真时用本地 HTML 沙箱组件：<文档目录>/components/<id>/manifest.json + index.html，内联 SVG/Canvas + 原生 JS 绘制；两者都要让操作直接改变图形本身（线路通断、颜色、电平、波形、数值），而不是只切换说明文字。

**混合排版**：普通正文、表格、代码、公式、声明式 svg、静态 SVG 文件、动态 HTML 沙箱组件、声明式控制面板/Quiz 合理混合；静态图能用声明式 svg 表达就不必做 HTML 动画，避免为了交互而交互。

**反模式（不要这样写）**：
- 用 card + text + switch + alert 讲推挽/开漏、上拉下拉、按键消抖等需要电路图或波形的原理
- 交互组件只改变文字、标签或卡片颜色，不改变图形本身
- 把本应画成结构图、电路图、框图、流程图、时序图的章节全部写成文字或表格
- 编造不存在的 svg-* 节点/属性，或试图用声明式 svg 做任意脚本、滤镜、逐帧动画（复杂仿真请用 HTML 沙箱）
- 为了“可交互”把普通表格或说明硬改成按钮列表；静态图可以说明时不必做动态组件

**生成后自检**：
- 每个需要图示的知识点是否有对应的声明式 svg、assets/*.svg 或 HTML 沙箱动态图？
- 交互组件的操作是否真的改变图形（路径、开关、颜色、波形、位置、数值），而不只是换文案？
- 所有图形是否标注了信号名、电压、单位、方向、引脚名和当前状态？
- SVG 节点是否使用了本清单允许的 svg-* 节点与属性？需要复杂动画/仿真时是否改用 HTML 沙箱？
- 静态图、交互图、正文、表格、代码与 Quiz 是否合理混合，避免为了交互而交互？

## 1. 渲染模式与结构

- **预览**（`mode=preview`）：渲染 Markdown、公式、代码高亮、表格、本地图片与交互组件
- **编辑**（`mode=edit`）：Milkdown 实时渲染单页反向编辑，已支持行内源码纯文本与 HTML 块
- **源码**（`mode=source`）：纯文本 Markdown 源码编辑

- **声明式 UI**（围栏 `ream-ui`，declarative）：同一围栏块里写 { "type": "card", ... } 的受限 JSON；由宿主 React 用 --ui-* 设计 token 渲染；包含基础 UI 节点、复合节点（tabs/accordion/table/quiz）与 12 种 SVG 绘图节点（svg / svg-rect / svg-circle / svg-ellipse / svg-line / svg-polyline / svg-polygon / svg-path / svg-text / svg-g / svg-arrow / svg-grid），图形属性可绑定 state
- **本地 HTML 沙箱组件**（围栏 `ream-ui`，local-html）：同一围栏块里写 { "component": "目录名", "props": {...} }；读取文档同目录 components/<id>/manifest.json + index.html，在 sandbox="allow-scripts" 的隔离 iframe 中运行

## 2. 声明式 UI 协议

- 围栏：使用 `ream-ui` 围栏包裹合法 JSON（双引号、无注释、无尾随逗号）。
- 根节点通常用 `card`；顶层可带 `state` 初始状态对象。
- 不能同时写 `component` 和 `type`。
- 声明式节点分为基础 UI、复合节点（`tabs` / `accordion` / `table` / `quiz`）和 12 种 SVG 绘图节点：`svg`（容器，必填 `viewBox`）、`svg-rect`、`svg-circle`、`svg-ellipse`、`svg-line`、`svg-polyline`、`svg-polygon`、`svg-path`、`svg-text`、`svg-g`（分支分组）、`svg-arrow`（便捷箭头，头部自动生成）、`svg-grid`（绘图辅助网格）。因已有同名基础节点 `text` / `grid`，SVG 节点统一带 `svg-` 前缀，**不要写裸 `text` / `grid` 冒充图形节点**。
- SVG 容器的 `children` 只能放 `svg-*` 图形节点（不支持 HTML 节点、图标或嵌套 `svg`）；`svg-g` 可嵌套 `svg-*` 图形节点。属性 `fill` / `stroke` / `strokeWidth` / `opacity` / 坐标 / `points` / `d` / `text` 等既可写静态值，也可写状态绑定对象（`{ "state": "led", "true": "#22c55e", "false": "#64748b" }` 或 `{ "state": "mode", "map": {...} }`）；SVG 图形可加 `onClick`（或 `action`）执行动作白名单。颜色优先用 `var(--ui-*)`（如 `var(--ui-text)`、`var(--ui-accent)`、`var(--ui-border-strong)`）或明确色值。
- 声明式 SVG 不支持 script、滤镜、marker、SMIL/逐帧动画和参数化专业组件（chip / pinout / register / waveform / state-machine 等）；这些用 `assets/*.svg` 静态图或本地 HTML 沙箱组件，不要编造不存在的节点名。
- 状态绑定：控件用 `bind: "state键名"`；非控件用 `value` / `checked` 初始值。
- 复合节点：`tabs` / `accordion` / `table` / `quiz` 由宿主直接提供结构和交互；`tabs` / `accordion` / `quiz` 的内部状态会自动保存在组件 state 中（键形如 `root.0:tab`、`root.0:acc:0`、`root.0:quiz:sel`），不需要手写 bind；`reset` 动作会连同这些内部状态一起复位。
- 动作白名单：`set` / `toggle` / `add` / `reset`。set 写值；toggle 翻转布尔；add 数字加减可带 min/max；reset 恢复初始 state（带 state 时只重置该键）
- 文本绑定：字符串/数字/布尔，或 `{ "state": "键名", "map": {...}, "true": "...", "false": "...", "prefix": "...", "suffix": "..." }`
- 条件显隐：`"visibleWhen": { "state": "键名", "equals": ..., "notEquals": ..., "in": [...], "truthy": true/false, "falsy": true/false }`
- 限制：最多 800 个节点、嵌套 ≤ 30 层；本地 HTML 组件名 ≤ 80 字符、manifest ≤ 131072 字节、html ≤ 4194304 字节。
- 禁止：JS 表达式、函数、eval、`formatter` 函数、网络请求、`__proto__` / `constructor` / `prototype` 等危险键。

### 2.1 节点字段表

#### `card`（布局）
带细边框和轻微阴影的卡片容器，是整个声明式组件的常用根节点

  - `title`（text）：卡片标题（支持状态绑定文本）
  - `description`（text）：卡片副标题 / 说明
  - `children`（nodes）：卡片内容子节点数组

#### `row`（布局）
横向弹性布局容器

  - `children`（nodes）：子节点数组
  - `gap`（any）：间距，如 8 或 "12px"
  - `align`（string）：交叉轴对齐：start/center/end/stretch/baseline
  - `justify`（string）：主轴对齐：start/center/end/between/around/evenly
  - `wrap`（boolean）：是否允许换行

#### `column`（布局）
纵向弹性布局容器

  - `children`（nodes）：子节点数组
  - `gap`（any）：间距，如 10 或 "12px"
  - `align`（string）：交叉轴对齐：start/center/end/stretch/baseline
  - `justify`（string）：主轴对齐：start/center/end/between/around/evenly
  - `wrap`（boolean）：是否允许换行

#### `grid`（布局）
等宽网格布局容器

  - `children`（nodes）：子节点数组
  - `columns`（number）：列数，1–6，默认 2
  - `gap`（any）：间距，如 10 或 "12px"

#### `divider`（布局）
分割线（横向或纵向）

  - `orientation`（string）：horizontal（默认）或 vertical；可选值：`horizontal` / `vertical`

#### `title`（文本）
小标题文本

  - `text`（text）：标题文字（也兼容 title/label 字段）

#### `text`（文本）
正文文本

  - `text`（text）：正文文字（支持状态绑定文本）

#### `label`（文本）
字段标签 / 小号粗文本

  - `text`（text）：标签文字

#### `caption`（文本）
辅助说明小字

  - `text`（text）：说明文字

#### `badge`（状态）
胶囊状态标签

  - `text`（text）：标签文字（支持状态绑定文本）
  - `variant`（string）：default/secondary/outline/success/warning/danger/accent；可选值：`default` / `secondary` / `outline` / `success` / `warning` / `danger` / `accent`

#### `icon`（基础动作）
Lucide 线性图标；只允许 docs/generated/ream-icons.json 中列出的静态图标名

  - `name`（iconName（必填））：图标名（kebab-case，例如 "cpu"、"circuit-board"）
  - `size`（size）：xs/sm/md/lg，默认 md；可选值：`xs` / `sm` / `md` / `lg`
  - `color`（iconColor）：语义色；可选值：`default` / `muted` / `primary` / `accent` / `success` / `warning` / `danger`
  - `strokeWidth`（number）：线宽 1–3，默认 1.75
  - `label`（text）：无障碍名称；不写则视为装饰图标（aria-hidden）

#### `button`（基础动作）
可点击按钮，通过 onClick/action 执行白名单动作

  - `text`（text）：按钮文字（支持状态绑定文本）
  - `variant`（string）：default/secondary/outline/ghost/destructive；可选值：`default` / `secondary` / `outline` / `ghost` / `destructive`
  - `size`（size）：sm/md/lg，默认 md；可选值：`sm` / `md` / `lg`
  - `icon`（iconName）：可选：图标名（如 "power"）
  - `iconPosition`（string）：图标位置 left（默认）或 right；可选值：`left` / `right`
  - `fullWidth`（boolean）：是否占满整行
  - `disabled`（boolean）：是否禁用；也支持 { "state": "键名" }
  - `onClick`（actions）：点击执行的动作为动作对象或动作数组（也兼容 action）

#### `switch`（基础动作）
开关，绑定布尔状态

  - `label`（text）：左侧标签
  - `bind`（string）：绑定的 state 键名（布尔）
  - `checked`（boolean）：未绑定时的初始值
  - `disabled`（boolean）：是否禁用
  - `onChange`（actions）：切换后的额外动作

#### `checkbox`（基础动作）
复选框，绑定布尔状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（布尔）
  - `checked`（boolean）：未绑定时的初始值
  - `disabled`（boolean）：是否禁用
  - `onChange`（actions）：切换后的额外动作

#### `slider`（输入）
滑块，绑定数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（数字）
  - `value`（number）：未绑定时的初始值
  - `min`（number）：最小值，默认 0
  - `max`（number）：最大值，默认 100
  - `step`（number）：步长，默认 1
  - `unit`（string）：数值后缀，如 "%" 或 " °C"
  - `showValue`（boolean）：是否显示当前值，默认 true
  - `disabled`（boolean）：是否禁用
  - `onChange`（actions）：改变后的额外动作

#### `input`（输入）
单行输入框，绑定字符串或数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值
  - `inputType`（string）：text（默认）/number/password；可选值：`text` / `number` / `password`
  - `placeholder`（string）：占位提示
  - `min`（number）：number 类型的最小值
  - `max`（number）：number 类型的最大值
  - `step`（number）：number 类型的步长
  - `maxLength`（number）：最大输入长度
  - `unit`（string）：输入框右侧单位
  - `disabled`（boolean）：是否禁用
  - `onChange`（actions）：输入后的额外动作

#### `select`（输入）
下拉选择框，绑定选中项的值

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值
  - `options`（options）：选项数组：字符串/数字/布尔，或 { label, value, disabled }
  - `disabled`（boolean）：是否禁用
  - `onChange`（actions）：选择后的额外动作

#### `segmented`（输入）
分段选择器，绑定选中项的值

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值
  - `options`（options）：选项数组：字符串/数字/布尔，或 { label, value, disabled }
  - `disabled`（boolean）：是否禁用
  - `onChange`（actions）：切换后的额外动作

#### `progress`（状态）
进度条，可绑定数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（数字）
  - `value`（number）：当前值，默认 0
  - `max`（number）：最大值，默认 100
  - `showValue`（boolean）：是否显示百分比，默认 true

#### `alert`（状态）
提示框，支持 info/success/warning/danger 四种语义

  - `variant`（string）：info（默认）/success/warning/danger；可选值：`info` / `success` / `warning` / `danger`
  - `title`（text）：标题
  - `text`（text）：正文（支持状态绑定文本）
  - `children`（nodes）：可选子节点

#### `statistic`（数据摘要）
统计数值展示卡片

  - `label`（text）：指标名称
  - `value`（any）：数值或绑定对象
  - `bind`（string）：绑定的 state 键名（优先于 value）
  - `prefix`（string）：数值前缀
  - `suffix`（string）：数值后缀，如 " V"、" %"

#### `tabs`（复合节点）
标签页：点击切换显示不同子节点内容（内部状态用 path 键自动保存在组件 state 中，无需外部 state）

  - `tabs`（any（必填））：标签页数组：{ label: string|绑定文本, value?: string|number, children?: 节点数组 }；value 缺省用下标
  - `bind`（string）：可选：把当前标签的 value 绑定到外部 state 键名（不写则用内部状态）
  - `value`（any）：未绑定时的初始激活标签 value
  - `onChange`（actions）：切换标签后的额外动作

#### `accordion`（复合节点）
折叠面板：点击标题展开/收起子节点内容

  - `items`（any（必填））：折叠项数组：{ title: string|绑定文本, children?: 节点数组, defaultOpen?: boolean }
  - `multiple`（boolean）：是否允许多项同时展开，默认 false（每次只展开一项）

#### `table`（复合节点）
声明式数据表格：表头对齐 + 行数据，支持状态绑定单元格

  - `headers`（any（必填））：表头数组：字符串或 { label: string, align?: "left"|"center"|"right" }
  - `rows`（any）：二维数组，每行单元格为字符串/数字/布尔或状态绑定文本对象
  - `caption`（text）：可选表格标题/说明

#### `quiz`（复合节点）
单项选择题：选择选项、提交判分、显示正确答案与解析，可重新作答

  - `question`（text（必填））：题干文字（支持状态绑定文本）
  - `options`（options（必填））：2–8 个字符串选项（按顺序自动标 A/B/C…）
  - `answer`（number（必填））：正确答案的 0 起始选项下标，如 0 表示 A
  - `explanation`（text）：可选：答对/答错后显示的解析文字

#### `svg`（SVG 绘图）
SVG 绘图容器：用 viewBox 定义坐标系，children 只能放 svg-* 图形节点；可画芯片结构图、框图、电路、流程图，图形属性可绑定组件 state

  - `viewBox`（string（必填））：坐标系，4 个数字字符串，如 "0 0 320 200"
  - `label`（text）：无障碍说明（aria-label），可选
  - `preserveAspectRatio`（string）：默认 "xMidYMid meet"
  - `children`（nodes（必填））：SVG 子节点数组（只能是 svg-* 图形节点）

#### `svg-rect`（SVG 绘图）
矩形（芯片外壳、模块框、寄存器位格等）

  - `x`（any）：左上角 x（数字或绑定）
  - `y`（any）：左上角 y
  - `width`（any）：宽
  - `height`（any）：高
  - `rx`（any）：圆角半径 x，可选
  - `ry`（any）：圆角半径 y，可选
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-circle`（SVG 绘图）
圆形（LED、节点、定位点等）；颜色/半径可绑定状态

  - `cx`（any）：圆心 x
  - `cy`（any）：圆心 y
  - `r`（any）：半径
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-ellipse`（SVG 绘图）
椭圆

  - `cx`（any）：中心 x
  - `cy`（any）：中心 y
  - `rx`（any）：水平半径
  - `ry`（any）：垂直半径
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-line`（SVG 绘图）
直线（连线、引脚、分割线）；颜色/虚线可绑定状态

  - `x1`（any）：起点 x
  - `y1`（any）：起点 y
  - `x2`（any）：终点 x
  - `y2`（any）：终点 y
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-polyline`（SVG 绘图）
折线（连线路径、波形折线）

  - `points`（any（必填））：点列表："x,y x,y ..." 字符串、[x,y] 数组或数字数组，也支持状态绑定
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-polygon`（SVG 绘图）
多边形（MOS 管、箭头头部、芯片定位缺口等）

  - `points`（any（必填））：点列表："x,y x,y ..." 字符串、[x,y] 数组或数字数组，也支持状态绑定
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-path`（SVG 绘图）
任意路径（芯片定位缺口、自定义符号、曲线）

  - `d`（string（必填））：SVG path d 属性，如 "M10 10 H60 V40 Z"
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-text`（SVG 绘图）
SVG 图中文字标注；text 支持状态绑定文本

  - `x`（any）：文字 x
  - `y`（any）：文字 y（基线位置）
  - `text`（text（必填））：文字内容（支持状态绑定对象）
  - `fontSize`（any）：字号，默认 13
  - `fontWeight`（any）：字重，如 600 或 "bold"
  - `textAnchor`（string）：水平对齐：start（默认）/middle/end；可选值：`start` / `middle` / `end`
  - `dominantBaseline`（string）：垂直对齐，如 middle / central / hanging
  - `fill`（any）：填充色：颜色字符串、var(--ui-*) 变量，或状态绑定对象 { state, true, false } / { state, map }
  - `stroke`（any）：描边色：颜色/变量/状态绑定对象
  - `strokeWidth`（any）：线宽，数字或状态绑定
  - `strokeDasharray`（string）：虚线样式，如 "5 4"
  - `opacity`（any）：整体透明度 0–1，数字或状态绑定
  - `transform`（string）：SVG transform，如 "translate(10,20) rotate(30)"
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset（也支持 action）

#### `svg-g`（SVG 绘图）
SVG 图形分组：children 放多个 svg-* 图形，可统一 transform/opacity，可整体绑定点击动作

  - `children`（nodes（必填））：分组内的 SVG 子节点数组（只能是 svg-* 节点）
  - `transform`（string）：整组变换，如 "translate(20,10)"
  - `opacity`（any）：整组透明度，可绑定
  - `onClick`（actions）：可选：点击整组执行白名单动作

#### `svg-arrow`（SVG 绘图）
便捷箭头组件：从 (x1,y1) 指向 (x2,y2)，自动生成箭头头部；颜色/坐标可绑定状态

  - `x1`（any）：起点 x
  - `y1`（any）：起点 y
  - `x2`（any）：终点 x
  - `y2`（any）：终点 y
  - `stroke`（any）：箭头颜色（也可用 color），支持绑定
  - `strokeWidth`（any）：线宽，默认 2
  - `headSize`（any）：箭头头部大小，默认 10
  - `dashed`（boolean）：是否虚线（5 4）
  - `opacity`（any）：透明度，可绑定
  - `onClick`（actions）：可选点击动作

#### `svg-grid`（SVG 绘图）
绘图辅助网格：在 svg 内画竖线/横线背景（不占节点数量），可配合 svg-line/polyline 画波形或坐标图

  - `x`（any）：网格左上 x，默认 0
  - `y`（any）：网格左上 y，默认 0
  - `width`（any）：网格宽度，默认 320
  - `height`（any）：网格高度，默认 200
  - `columns`（any）：列数（1–100，默认 10）
  - `rows`（any）：行数（1–100，默认 8）
  - `stroke`（any）：网格线颜色，默认 var(--ui-border-strong)
  - `strokeWidth`（any）：网格线宽，默认 1
  - `opacity`（any）：网格透明度，默认 0.45

## 3. 图标清单（共 88 个）

只允许使用下面列出的 kebab-case 名称。`icon` 节点写法：`{ "type": "icon", "name": "cpu", "size": "xs|sm|md|lg", "color": "default|muted|primary|accent|success|warning|danger", "strokeWidth": 1, "label": "可选无障碍名称" }`；`button` 可加 `"icon": "power"` 和 `"iconPosition": "left|right"`。

- **通用操作**（11）：`plus` 添加 / 加号、`minus` 减少 / 减号、`x` 关闭 / 取消、`check` 确认 / 勾选、`copy` 复制、`clipboard` 剪贴板、`trash-2` 删除、`pencil` 编辑、`save` 保存、`download` 下载 / 导入、`upload` 上传 / 导出
- **文件及目录**（9）：`file` 文件、`folder` 文件夹、`folder-open` 打开的文件夹、`file-text` 文本文档、`file-code` 代码文件、`file-json` JSON 文件、`file-image` 图片文件、`file-archive` 压缩文件、`files` 多个文件 / 目录
- **导航**（10）：`chevron-right` 向右、`chevron-down` 向下、`chevron-left` 向左、`chevron-up` 向上、`arrow-left` 左箭头、`arrow-right` 右箭头、`arrow-up` 上箭头、`arrow-down` 下箭头、`menu` 菜单、`more-horizontal` 更多
- **数据**（8）：`table` 表格、`chart-bar` 柱状图、`chart-line` 折线图、`chart-pie` 饼图、`database` 数据库、`list` 列表、`list-checks` 检查清单、`grid-2x2` 网格
- **状态**（8）：`info` 信息、`circle-check` 成功 / 已通过、`circle-alert` 警告 / 注意、`triangle-alert` 危险警告、`circle-x` 失败 / 错误、`loader-circle` 加载中、`lock` 锁定、`unlock` 解锁
- **播放与时间**（7）：`play` 播放 / 开始、`pause` 暂停、`square` 停止、`rotate-ccw` 重置 / 撤销、`refresh-cw` 刷新 / 重载、`timer` 定时器、`clock` 时钟
- **工具**（8）：`search` 搜索、`filter` 筛选、`settings` 设置、`sliders-horizontal` 参数调节、`maximize` 最大化 / 展开、`minimize` 最小化 / 收起、`link` 链接、`external-link` 外部链接
- **教学与开发**（10）：`book-open` 阅读 / 教材、`graduation-cap` 学习 / 课程、`lightbulb` 提示 / 要点、`code` 代码、`terminal` 终端、`cpu` 处理器 / MCU、`circuit-board` 电路板、`bug` 调试 / 问题、`git-branch` 分支、`binary` 二进制 / 数据
- **通信及硬件**（10）：`wifi` Wi-Fi / 无线、`radio` 射频 / 接收、`network` 网络、`usb` USB、`plug` 插头 / 连接、`zap` 电源 / 电平、`thermometer` 温度 / 传感器、`power` 电源开关、`toggle-left` 开关（左）、`toggle-right` 开关（右）
- **方向和主题**（7）：`sun` 亮色 / 太阳、`moon` 暗色 / 月亮、`monitor` 跟随系统 / 屏幕、`eye` 显示 / 查看、`eye-off` 隐藏、`panel-left` 左侧栏、`panel-right` 右侧栏

## 4. 本地 HTML 沙箱组件（复杂 SVG/Canvas/动画/仿真）

- 围栏 JSON：`{ "component": "组件目录名", "props": { ... } }`
- 文件位置：`<文档同级>/components/<组件目录名>/manifest.json` + `index.html`（单文件内联 CSS/JS）
- manifest 示例：`{ "id": "gpio-led", "name": "GPIO 输出小灯", "version": "1.0.0", "description": "说明", "height": 240, "props": { "pin": { "type": "number", "default": 13, "label": "GPIO 引脚" } } }`
- 组件通过 `window.__REAM_PROPS__`（兼容旧 `window.__MDTOOL_PROPS__`）读取合并后的 props；样式使用 `--ui-*` token（如 `--ui-background`、`--ui-surface`、`--ui-text`、`--ui-border`、`--ui-primary`、`--ui-accent`、`--ui-danger`、`--ui-radius`、`--ui-font-family`）或内联 CSS。
- 安全：sandbox: sandbox="allow-scripts"（绝不给 allow-same-origin）；csp: default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; font-src data:; media-src data: blob:; connect-src 'none'; frame-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'；themeSync: 宿主注入 --ui-* token；主题变化通过 postMessage({type:"ream:theme", tokens}) 同步（同时发旧 mdtool:theme 兼容），不重建 iframe；resize: 仅接受组件发来的 ream:resize（兼容旧 mdtool:resize）高度消息（80–1200）；localOnly: 只读取文档同目录 components/<id>/，不做联网组件库、全局组件库或 zip 管理页
- AI 输出 HTML 组件时必须同时给出 `manifest.json` 和 `index.html` 的完整内容；不能引用网络资源。
- 动态教学图（电路通断、电平波形、协议时序、状态机、寄存器位域等）：先用声明式 `svg-*` 节点 + state 绑定试着表达；声明式画不了的复杂动画、Canvas 逐帧、算法仿真才用这种沙箱组件：在 `index.html` 里用内联 `<svg viewBox="...">` 或 `<canvas>` 画主体，按钮/开关/滑块通过 JS 改变 SVG/Canvas 的路径、颜色、文字、连线或波形，而不是只切换说明文字。
- 沙箱组件的最小结构：
  ```html
  <!doctype html><html><head><meta charset="utf-8"><style>
    /* 使用 var(--ui-surface)、var(--ui-text)、var(--ui-border)、var(--ui-accent) 等 --ui-* token */
    body{margin:0;font-family:var(--ui-font-family,system-ui);color:var(--ui-text,#1f2328);background:transparent}
  </style></head><body>
    <svg viewBox="0 0 480 260" role="img" aria-label="...">...</svg>
    <button type="button" id="toggle">按下按键</button>
    <script>
      var props = window.__REAM_PROPS__ || {};
      // 监听按钮/开关，更新 SVG 的 class、路径、文字、电压/状态读数
    </script>
  </body></html>
  ```

## 5. 最小示例

### 5.1 声明式 UI（复制到 .md 的围栏块）

```ream-ui
{
  "type": "card",
  "state": { "on": false, "duty": 50 },
  "children": [
    {
      "type": "row",
      "gap": 8,
      "align": "center",
      "children": [
        { "type": "icon", "name": "cpu", "color": "accent", "label": "MCU" },
        { "type": "title", "text": "GPIO 输出控制" },
        { "type": "badge", "text": { "state": "on", "true": "HIGH", "false": "LOW" } }
      ]
    },
    { "type": "switch", "label": "点亮输出", "bind": "on" },
    { "type": "slider", "label": "PWM 占空比", "bind": "duty", "min": 0, "max": 100, "step": 5, "unit": "%" },
    { "type": "progress", "label": "输出占空比", "bind": "duty", "max": 100 },
    { "type": "button", "icon": "power", "text": "翻转电平", "onClick": { "op": "toggle", "state": "on" } }
  ]
}
```

### 5.2 复合节点示例（Tabs + Quiz）

```ream-ui
{
  "type": "card",
  "title": "GPIO 自测",
  "children": [
    {
      "type": "tabs",
      "tabs": [
        {
          "label": "概念",
          "children": [{ "type": "text", "text": "开漏输出只能主动拉低。" }]
        },
        {
          "label": "自测",
          "children": [
            {
              "type": "quiz",
              "question": "开漏输出高电平需要什么？",
              "options": ["内部下拉", "外部上拉", "引脚悬空"],
              "answer": 1,
              "explanation": "开漏输出输出高电平时是高阻态，需要外部上拉电阻。"
            }
          ]
        }
      ]
    }
  ]
}
```

### 5.3 HTML 沙箱组件调用

```ream-ui
{ "component": "gpio-led", "props": { "pin": 13, "initialOn": false } }
```

### 5.4 声明式 SVG 绘图示例（优先用于简单结构/电路/波形）

```ream-ui
{
  "type": "card",
  "title": "LED 输出电路",
  "state": { "on": false },
  "children": [
    {
      "type": "svg",
      "viewBox": "0 0 320 150",
      "label": "LED 指示灯电路",
      "children": [
        { "type": "svg-grid", "x": 10, "y": 10, "width": 300, "height": 130, "columns": 12, "rows": 6, "opacity": 0.2 },
        { "type": "svg-line", "x1": 40, "y1": 40, "x2": 250, "y2": 40, "stroke": "var(--ui-danger)" },
        { "type": "svg-rect", "x": 120, "y": 40, "width": 36, "height": 36, "rx": 5, "fill": "none", "stroke": "var(--ui-text-2)" },
        { "type": "svg-line", "x1": 138, "y1": 76, "x2": 138, "y2": 96, "stroke": "var(--ui-text-2)" },
        {
          "type": "svg-circle",
          "cx": 138,
          "cy": 114,
          "r": 16,
          "fill": { "state": "on", "true": "#22c55e", "false": "#64748b" },
          "stroke": "var(--ui-text)",
          "onClick": { "op": "toggle", "state": "on" }
        },
        { "type": "svg-arrow", "x1": 230, "y1": 72, "x2": 162, "y2": 104, "stroke": "var(--ui-accent)", "headSize": 7 },
        { "type": "svg-text", "x": 180, "y": 120, "text": { "state": "on", "true": "HIGH · ON", "false": "LOW · OFF" }, "fontSize": 12 },
        { "type": "svg-text", "x": 40, "y": 34, "text": "VDD 3.3 V", "fontSize": 11, "fontWeight": 600 }
      ]
    },
    { "type": "switch", "label": "PA5 输出", "bind": "on" }
  ]
}
```

### 5.5 教学可视化组合示例（静态 SVG + 动态沙箱 + 自检 Quiz）

文档正文中：

````md
![推挽输出与开漏输出级对比](./assets/gpio-output-stages.svg)

```ream-ui
{ "component": "gpio-button-pullup", "props": { "pin": "PA0", "vdd": "3.3 V" } }
```
````

同时交付：
- `assets/gpio-output-stages.svg`：标注 VDD / GND / 上管 / 下管 / 引脚 / 电平的静态对比图；
- `components/gpio-button-pullup/manifest.json` + `index.html`：用内联 SVG 画上拉电阻、按键和 PA0，按下按键时线路闭合、节点颜色/电压/IDR 同步变化；
- 可再用一个 `quiz` 节点做自测，但不要把 Quiz 当作原理图或波形图的替代品。

## 6. 当前未支持（不要编造）

- 声明式 UI 在编辑模式目前仍显示 JSON 代码块，不渲染交互
- 声明式组件状态目前仅存于实例内存，不持久化，切模式/重新打开会重置
- 尚无声明式参数化专业组件（chip / pinout / register / waveform / state-machine / memory-layout 等）；需要时先用 svg 基础节点组合或 HTML 沙箱组件
- 声明式 SVG 不支持 script、滤镜、marker、animate 等复杂特性；箭头用 svg-arrow、辅助网格用 svg-grid，复杂动画用 HTML 沙箱
- 尚无 Tree / Stepper / Timeline / Flashcards / Chart 等其他复合节点
- 尚无 Mermaid / WaveDrom / ECharts 围栏渲染（规划中）

## 7. 生成后检查

1. 所有 `ream-ui` 围栏必须是合法 JSON，节点名、字段名、图标名都在本文件中。
2. 每个交互控件必须真正改变 state、动作或图形状态；不要放无功能按钮，也不要用只换文字的卡片冒充教学仿真。
3. 需要图示的知识点是否有对应的声明式 `svg-*` 图、`assets/*.svg` 或 HTML 沙箱动态图？图形是否标注信号、电压、单位、方向和状态？
4. 动态组件的操作是否真的改变图形（线路/开关/颜色/波形/指针/数值），而不仅是切换文案？
5. 声明式 SVG 是否只用了白名单 `svg-*` 节点与属性，图形属性/文字是否正确绑定 state？复杂动画/仿真是否改用 HTML 沙箱？
6. 复杂仿真才用 HTML 沙箱，且必须随 `.md` 提供完整 `components/<id>/` 文件；不能联网。
7. 声明式 UI 只在预览模式渲染；同一组件不同实例状态隔离；刷新/切模式会重置。
8. 完整机器可读文件（如 AI 能读多个文件）：`docs/generated/ream-capabilities.json`、`ream-ui.schema.json`、`ream-icons.json`。
