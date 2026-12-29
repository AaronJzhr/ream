# Ream AI 上下文包（单文件版 · v0.13.0）

> 这是给 AI 的「Ream 笔记生成说明书」，不是一篇要渲染的笔记。请完整读取本文件后再开始生成。
> 本文件由 `npm run ai:resources` 从 `src/lib/uiSchemaData.ts` 自动生成；当前支持 45 种声明式节点、88 个图标。

## 0. 硬性规则

1. 先设计教学表达再选实现：知识正文用普通 Markdown（标题/列表/表格/公式/代码/图片/引用），涉及结构、原理、波形、状态变化时必须配可视化，不要默认堆基础控件。
2. 声明式 UI 现在支持 45 种节点：基础 UI、复合节点（tabs/accordion/table/quiz）、repeat 循环、12 种 SVG 绘图节点（svg / svg-rect / svg-circle / svg-ellipse / svg-line / svg-polyline / svg-polygon / svg-path / svg-text / svg-g / svg-arrow / svg-grid）以及 v0.13 的 7 种本地定义/复用节点（svg-defs / svg-linearGradient / svg-radialGradient / svg-stop / svg-clipPath / svg-symbol / svg-use）；svg 子节点也接受容器内别名 rect/circle/ellipse/line/polyline/polygon/path/text/g/arrow/grid；简单结构图、电路图、框图、坐标系/波形优先用声明式 svg 节点并绑定 state/表达式，支持坐标/尺寸/颜色/透明度/文字/旋转/动态 path 与 points/渐变/裁剪/符号复用/虚线流动与 visibleWhen。
3. 能计算就不要预生成：电压/电流/功率/占空比/位运算/波形坐标等用 derived 派生状态或 { expr: "..." } 表达式动态计算；列表/历史/排序过滤用 append/concat/slice/removeAt/setAt/setProp/map/filter/sort/join/split/history（返回新值、容量受限、共享表达式预算）；重复结构（40 引脚、16 位寄存器、波形采样、LED 阵列）用 repeat 按 count 或 data 生成，在 {expr} 中用 index/item 局部变量；不要逐个抄几十个几乎相同的 JSON 节点或写有限档位映射表。
4. 受限表达式只支持白名单运算/函数（见表达式清单），禁止任意 JS、eval、new Function、宿主访问；绑定对象 { state|expr, true?, false?, map?, prefix?, suffix?, digits? } 只能二选一；v0.13 统一绑定规则：min/max/step/disabled/尺寸/布局/选项值/文本等可绑定字段见节点文档，不支持绑定的字段（如 iconPosition、inputType、align、justify、options、name）会在校验期被明确拒绝，不要强行写绑定对象；表达式里字符串拼接用 +，数组/对象取值用下标/成员访问或 pick/keys/values/contains/len。
5. 状态机/协议/任务调度可用对象字面量转移表 + derived + pick/setProp + 条件动作 when/if + batch 原子多状态更新 + clock 逻辑时钟/timers 表达；v0.13 动作支持 when 条件、if/then/else 分支、batch 批量（整批成功才提交，失败整批回滚）、clock（play/pause/toggle/step/reset）、状态路径（a.b、items[0].x）；连续模拟优先用顶层 clock + clock 动作 + 速度/暂停/单步/重置，而不是把 timers 当高精度硬件时钟；简单颜色/位置/透明度视觉过渡用 transition，虚线流动用 dashFlow（两者都是纯 CSS 动画，不推进逻辑时间）。
6. v0.13 图形交互：drag 兼容旧单轴 { state, axis:"x"|"y" }，新增轴 "xy" + { xState, yState, xMin/xMax/yMin/yMax/xStep/yStep, speed } 与 mode "delta"（默认，起点锚定相对位移）|"absolute"（写入指针 SVG 局部坐标）；坐标统一用 getScreenCTM 逆矩阵从浏览器坐标转到 SVG 局部坐标，缩放/平移后仍准确；svg.zoom 支持 anchor:"center"（默认）|"pointer"（指针锚点缩放，必须写 centerX/centerY 状态路径保存视图中心）；svg.pan { xState, yState, speed?, minX/maxX/minY/maxY? } 拖动背景平移 viewBox 中心，与 pointer zoom 组合时共享 centerX/centerY；事件/拖拽/缩放只修改 state，不执行任意代码。
7. 声明式 svg 只支持白名单 svg-* 节点与属性，属性/范围/动作都严格校验：禁止 script、foreignObject、style、外部资源、任意事件属性与任意 JS；v0.13 新增本地定义：必须放在 svg-defs 内——svg-linearGradient（x1/y1/x2/y2 + 1–20 个 svg-stop）/svg-radialGradient/svg-clipPath/svg-symbol；通过 fill/stroke:"url(#id)"、clipPath:"url(#id)"、svg-use.ref:"#id" 引用本地 id（字母开头、≤64、同组件唯一），禁止外部 url/滤镜/mask/pattern；定义内节点不直接渲染交互，事件/拖拽写在 svg-use 或普通图形上；符号内不允许 svg-use/svg-defs 递归；dashFlow 仅用于可绘制图形/箭头。不支持参数化专业组件（chip/register/waveform 等），复杂静态插图可画成 assets/*.svg 用 Markdown 图片引用，复杂动态仿真用本地 HTML 沙箱组件。
8. 动态电路、电平/时序/协议、状态切换：简单场景优先用声明式 svg + state/表达式绑定 + repeat + derived/数据操作 + clock 或 timers/tick + transition/dashFlow + 图形 onClick/onHover/drag/zoom/pan；需要 Canvas 动画/算法仿真时用本地 HTML 沙箱组件：提供完整 components/<id>/manifest.json + index.html，用内联 SVG/Canvas + 原生 JS 实现，并让按钮/开关/滑块直接改变图形（线路/开关/颜色/波形/数值）。
9. 所有按钮/开关/滑块/选择器必须绑定 state、动作或 JS 事件，不要放无功能的装饰按钮；图形应标注信号、电压、单位、方向和状态。
10. 节点、字段、svg-* 子节点名、图标名、组件名必须来自本清单与 icons 文件，不要编造不存在的节点（如 waveform / bitfield / chip）；不确定就查本文件或直接说明不支持。
11. 避免触发资源预算：嵌套 repeat 的实际渲染节点总数不要超过 2500（会截断并报 RENDER_NODE_BUDGET_EXCEEDED）；表达式计算保持简洁，每次事件派发动作不超过 128 个、复合动作（if/batch/clock/tick）递归深度 ≤4；数据函数容量数组 ≤500 项、对象 ≤60 键、字符串 ≤4000、history ≤200；组件出错时按错误卡/诊断里的 kind、code、path、property 修复，不要把失败表达式当作会写入 state；batch 任一子动作失败会整批回滚。
12. 普通文字、表格、公式、声明式 svg、assets/*.svg 与 HTML 沙箱交互组件合理混合，避免为了交互而交互；生成后按“教学笔记可视化规范”逐项自检。

### 0.1 教学笔记可视化规范（必须遵守）

**总原则**：先做教学内容设计，再选实现方式：知识讲解的目标是让读者看懂原理，不要默认生成 card + text + switch + alert 的纯文字控件；交互必须服务于观察原理。

**声明式 UI 的边界**：声明式 UI 包含基础 UI/复合节点和 SVG 绘图/定义节点（svg 容器 + svg-rect/circle/ellipse/line/polyline/polygon/path/text/g/arrow/grid/use，以及 svg-defs 内的 linearGradient/radialGradient/stop/clipPath/symbol，svg 内也接受无前缀别名）；可以画芯片结构、框图、电路和坐标系并用 state/表达式绑定颜色/坐标/尺寸/透明度/文字/旋转、条件显隐、动态 path/points；v0.13 可用 repeat 批量生成、derived/受限表达式与数据操作计算、条件动作/批量动作、统一逻辑时钟做连续/单步模拟、XY 拖拽与画布平移/指针锚点缩放、本地受限渐变/裁剪/符号复用与虚线流动动画；SVG 属性严格白名单与范围校验，禁止 script/foreignObject/href/style/外部资源和任意事件；但仍没有参数化专业组件（chip/pinout/register/waveform/state-machine 等），也没有脚本、滤镜、逐帧动画

**静态图（结构 / 电路 / 框图 / 流程）**：涉及硬件结构、内部原理、模块关系、数据流向、电路图、框图、流程图时，优先用声明式 svg 节点绘制（可随主题/状态变化、可直接交互）；较复杂的静态插图也可以画成 SVG 文件保存到文档同目录 assets/，正文用 Markdown 图片语法 ![说明](./assets/xxx.svg) 引用；图中标注信号名、元件、方向、单位和状态。

**动态图（电平 / 时序 / 状态 / 仿真）**：涉及电平变化、时序、通信协议、开关通断、状态切换、引脚复用、寄存器位域等动态原理时，简单场景优先用声明式 svg + 状态/表达式绑定（fill/stroke/opacity/坐标/尺寸/文字/d/points/visibleWhen）、repeat 循环生成重复结构、derived/数据操作动态计算（含 map/filter/sort/history 等）、统一逻辑时钟 clock + clock 动作（play/pause/step/reset 与倍速）或 timers + tick 做时间推进、transition 做平滑视觉过渡、XY 拖拽/画布平移/指针缩放做交互、svg-defs 渐变/裁剪/符号复用与 dashFlow 表现流动信号；操作入口可用图形 onClick/onHover/onHoverOut/drag、条件动作 if/batch 原子更新多状态、控件或按钮触发白名单动作；需要复杂动画/Canvas 逐帧/算法仿真时用本地 HTML 沙箱组件：<文档目录>/components/<id>/manifest.json + index.html，内联 SVG/Canvas + 原生 JS 绘制；两者都要让操作直接改变图形本身（线路通断、颜色、电平、波形、数值），而不是只切换说明文字。

**混合排版**：普通正文、表格、代码、公式、声明式 svg、静态 SVG 文件、动态 HTML 沙箱组件、声明式控制面板/Quiz 合理混合；静态图能用声明式 svg 表达就不必做 HTML 动画，避免为了交互而交互。

**反模式（不要这样写）**：
- 用 card + text + switch + alert 讲推挽/开漏、上拉下拉、按键消抖等需要电路图或波形的原理
- 交互组件只改变文字、标签或卡片颜色，不改变图形本身
- 把本应画成结构图、电路图、框图、流程图、时序图的章节全部写成文字或表格
- 编造不存在的 svg-* 节点/属性，或试图用声明式 svg 做任意脚本、滤镜、逐帧动画（复杂仿真请用 HTML 沙箱）
- 应该用 repeat + {expr} 生成 40 个引脚/16 位寄存器/波形坐标，却逐个复制几十个几乎相同的 JSON 节点
- 应该用 derived/表达式计算电压、电流、占空比、位运算，却把答案预生成成有限档位映射表
- 为了“可交互”把普通表格或说明硬改成按钮列表；静态图可以说明时不必做动态组件
- 把逻辑时钟当成高精度硬件时钟，或用 CSS transition / dashFlow 代替真正的状态模拟推进
- 在 svg-defs 定义节点上写交互事件，或引用外部 url(#) 以外的资源（渐变/裁剪/符号必须本地 id）

**生成后自检**：
- 每个需要图示的知识点是否有对应的声明式 svg、assets/*.svg 或 HTML 沙箱动态图？
- 交互组件的操作是否真的改变图形（路径、开关、颜色、波形、位置、数值），而不只是换文案？
- 所有图形是否标注了信号名、电压、单位、方向、引脚名和当前状态？
- 重复结构是否用 repeat 生成、动态量是否用 derived/{expr} 计算，避免预生成大量静态节点或映射表？
- 需要自动运行/单步/连续变化时是否使用 clock（逻辑时钟）+ clock 动作、或 timers + tick + transition（复杂场景用 HTML 沙箱）？
- 多状态联动是否用 batch 原子更新或 if 条件分支，避免中间态错误？重复计算是否用数据操作（map/filter/sort/history）与表达式而不是预生成静态数据？
- SVG 定义（渐变/裁剪/符号）是否放在 svg-defs、只引用本地 id、事件写在可见图形/svg-use 上？需要任意脚本/滤镜时是否改用 HTML 沙箱？
- 静态图、交互图、正文、表格、代码与 Quiz 是否合理混合，避免为了交互而交互？

## 1. 渲染模式与结构

- **预览**（`mode=preview`）：渲染 Markdown、公式、代码高亮、表格、本地图片与交互组件
- **编辑**（`mode=edit`）：Milkdown 实时渲染单页反向编辑，已支持行内源码纯文本与 HTML 块
- **源码**（`mode=source`）：纯文本 Markdown 源码编辑

- **声明式 UI**（围栏 `ream-ui`，declarative）：同一围栏块里写 { "type": "card", ... } 的受限 JSON；由宿主 React 用 --ui-* 设计 token 渲染；包含基础 UI、复合节点（tabs/accordion/table/quiz）、SVG 图形节点（12 种基础绘图 + svg-defs/linearGradient/radialGradient/stop/clipPath/symbol/use 共 45 种节点；svg 子节点接受无 svg- 前缀别名）与 repeat 循环；v0.13 支持统一动态绑定（min/max/step/disabled/尺寸/布局/文本等，字段不支持绑定时明确拒绝）、受限表达式与数据操作（append/concat/slice/removeAt/setAt/setProp/map/filter/sort/join/split/history）、derived 派生状态、条件动作 when / if-else / batch 原子批量 / clock 统一逻辑时钟、状态路径更新、timers/tick、transition、SVG 单轴/XY 拖拽（delta 相对位移或 absolute 指针 SVG 局部坐标）、画布平移、指针锚点缩放、本地受限渐变/裁剪/符号复用/虚线流动；禁止 script/foreignObject/外部资源/任意 JS 与任意事件
- **本地 HTML 沙箱组件**（围栏 `ream-ui`，local-html）：同一围栏块里写 { "component": "目录名", "props": {...} }；读取文档同目录 components/<id>/manifest.json + index.html，在 sandbox="allow-scripts" 的隔离 iframe 中运行

## 2. 声明式 UI 协议

- 围栏：使用 `ream-ui` 围栏包裹合法 JSON（双引号、无注释、无尾随逗号）。
- 根节点通常用 `card`；顶层可带 `state` 初始状态对象、`derived` 派生状态对象（值 → 受限表达式字符串）、`timers` 定时器数组、`clock` 统一逻辑时钟对象。
- 不能同时写 `component` 和 `type`。
- 声明式节点分为基础 UI、复合节点（`tabs` / `accordion` / `table` / `quiz`）、`repeat` 循环、12 种 SVG 绘图节点：`svg`（容器，必填 `viewBox`，4 个数字且宽高 > 0）、`svg-rect`、`svg-circle`、`svg-ellipse`、`svg-line`、`svg-polyline`、`svg-polygon`、`svg-path`、`svg-text`、`svg-g`（分组）、`svg-arrow`（便捷箭头，头部自动生成）、`svg-grid`（辅助网格），以及 v0.13 的 7 种本地定义/复用节点：`svg-defs`、`svg-linearGradient`、`svg-radialGradient`、`svg-stop`、`svg-clipPath`、`svg-symbol`、`svg-use`。**推荐使用 `svg-*` 规范名**；在 `svg` / `svg-g` 的子节点里也接受容器内别名：`rect` / `circle` / `ellipse` / `line` / `polyline` / `polygon` / `path` / `text` / `g` / `arrow` / `grid`（校验前会自动归一化；在卡片等其他容器里 `text` / `grid` 仍是正文和布局节点）。
- SVG 容器的 `children` 可放 `svg-*` 可绘制图形（含 `svg-use`）、`svg-defs` 定义、`repeat` 或上述容器内别名（不支持 HTML 节点、图标、`script`、`foreignObject`、图片/外部引用或嵌套 `svg`）；SVG 内 `repeat.template` 只能包含可绘制图形节点（不能生成 defs/gradient/符号定义）；`svg-g` 可嵌套可绘制图形或 `svg-defs`；`svg-defs` 只能放渐变/裁剪/符号（1–40 个）；渐变只能放 `svg-stop`（1–20 个）；`svg-clipPath` 与 `svg-symbol` 只能放可绘制图形（symbol 支持 repeat，不能放 `svg-use`/`svg-defs`）。
- 白名单属性（v0.13）：坐标/尺寸 `x/y/cx/cy/r/rx/ry/x1/y1/x2/y2/width/height`、`points`、`d`、`viewBox`、`fill`、`stroke`、`strokeWidth`、`strokeDasharray`、`strokeLinecap`、`strokeLinejoin`、`opacity`、`fillOpacity`、`strokeOpacity`、`transform`、`rotate`（角度，默认绕图形中心）、`rotateX` / `rotateY`、`clipPath`（本地 `"url(#clipId)"` 或绑定）、`dashFlow`（可绘制图形/箭头专用虚线流动）、`text`、`fontSize`、`fontWeight`、`fontFamily`、`textAnchor`、`dominantBaseline`、`headSize`、`dashed`、`columns`、`rows`、`label`、`preserveAspectRatio`、`transition`、`drag`、`onHover`、`onHoverOut`、`onClick`（或 `action`）、`visibleWhen`；`svg` 容器另支持 `zoom` 与 `pan`；定义类节点字段：渐变 `id/x1/y1/x2/y2/gradientUnits/spreadMethod`、`stop` 的 `offset/stopColor/stopOpacity`、`clipPath` 的 `id`、`symbol` 的 `id/viewBox`、`use` 的 `ref/x/y/width/height` 等。**所有属性都做白名单与范围校验**：未知字段、`href`/`style`/`class`、`onLoad` 等任意事件、外部 `url(...)` 都会被拒绝（只允许本地 `url(#id)` 且必须引用已定义的渐变/裁剪；`stopColor` 不允许 url）；`opacity` 等透明度 0–1，`strokeWidth` 0–100，`fontSize` 1–400，网格 `columns/rows` 1–100，`rotate` ±3600。
- 属性既可写静态值，也可写状态/表达式绑定对象（`{ "state": "led", "true": "#22c55e", "false": "#64748b" }`、`{ "state": "mode", "map": {...} }`，或 `{ "expr": "(odr >> (15 - i)) & 1", "true": "#6a57f2", "false": "var(--ui-surface-2)" }`）；绑定对象 `state` 与 `expr` 二选一，只允许 `state | expr` / `map` / `true` / `false`，文字类可再加 `prefix` / `suffix` / `digits`（数值/颜色类不接受 prefix/suffix）。SVG 中 `path.d` 与 `points` 也可写绑定对象表达式动态生成。v0.13 统一动态绑定：slider/input/progress 的 `min/max/step/value/unit/maxLength/placeholder/showValue/disabled`、button/icon/badge/alert 的 `variant/size/fullWidth/disabled/strokeWidth/text`、row/column/grid 的 `gap/wrap/columns`、divider.orientation、switch/checkbox 的 `checked/disabled`、select/segmented/tabs 的 `value/disabled`、statistic 的 `value/prefix/suffix` 等支持绑定；`iconPosition`、`inputType`、`align`、`justify`、`options`、`name` 等不支持动态绑定，写了绑定对象会被校验器明确拒绝。
- 声明式 SVG 不支持 script、滤镜（filter）、mask、pattern、marker、SMIL/逐帧动画和参数化专业组件（chip / pinout / register / waveform / state-machine 等）；v0.13 的本地受限渐变/裁剪/符号复用（`svg-defs`）与 `dashFlow` 虚线流动、动态 `path/points` 已支持，复杂场景用 `assets/*.svg` 静态图或本地 HTML 沙箱组件，不要编造不存在的节点名。
- 状态绑定：控件用 `bind: "state键名"`；非控件用 `value` / `checked` 初始值。数组/对象可放在 state 中，被 `repeat.data`、`table.rows: { "state": "rows" }`、表达式下标/成员访问、`keys/values/contains/pick` 与 v0.13 数据函数使用。
- 复合节点：`tabs` / `accordion` / `table` / `quiz` 由宿主直接提供结构和交互；`tabs` / `accordion` / `quiz` 的内部状态会自动保存在组件 state 中（键形如 `root.0:tab`、`root.0:acc:0`、`root.0:quiz:sel`），不需要手写 bind；`reset` 动作会连同这些内部状态一起复位。
- 动作白名单：`set` / `toggle` / `add` / `reset` / `tick` / `if` / `batch` / `clock`。set 写值（value 可为 { expr }；state 支持 a.b / items[0].x 局部状态路径）；toggle 翻转布尔；add 数字加减可带 min/max；reset 恢复初始 state（带 state 可重置键或路径）；tick 手动单步执行 timers 的 onTick（value 可选定时器下标；不能嵌套在任何 timers.onTick 内）；v0.13 复合动作——when：任何动作可带条件（布尔或 visibleWhen 条件对象/expr），false 静默跳过、求值失败记诊断并跳过；if：{ op:"if", when, then:[...], else?:[...] } 分支；batch：{ op:"batch", actions:[...] } 在草稿状态上顺序执行子动作，全部成功才一次性提交，任一失败/预算中止则整批回滚；clock：{ op:"clock", command:"play"|"pause"|"toggle"|"step"|"reset", value? } 控制统一逻辑时钟（step 可带正数 0–100000 或 {expr} 逻辑毫秒）；顺序动作数组逐个执行，后面的动作看到前面成功后的最新状态；复合嵌套深度 ≤4（含 tick/batch/if 递归），每次派发 ≤128 动作且共享动作表达式预算；动作表达式失败/返回 undefined/非有限数字时失败动作保留原状态并记录诊断
- 受限表达式（不是任意 JS）：可写在 `{ "expr": "..." }`、`visibleWhen.expr`、动作 `when.expr`、`derived` 值、`map/filter/sort` 子表达式和动作 `value: { "expr": "..." }` 中。支持数字/字符串/布尔/`null`、数组字面量 `[]`、对象字面量 `{ "key": value }`（表达式里键可不加引号，如 `{ start: 'RUN' }`）、成员/下标 `obj.key`、`arr[i]`、`arr.length`、算术 `+ - * / % **`、比较、逻辑 `&& ||`、位运算 `& | ^ ~ << >>`、三元 `?:`；基础函数白名单：`sin cos tan asin acos atan atan2 sqrt abs pow exp log log10 floor ceil round sign min max clamp lerp hypot sum avg average len format keys values contains pick range`；v0.13 数据函数（返回新值、不改原数组/对象）：`append(arr,...items)`、`concat(...arrs)`、`slice(arr|str,start,end?)`、`removeAt(arr,idx)`、`setAt(arr,idx,val)`、`setProp(obj,key,val)`、`map(arr,itemName,exprStr)`、`filter(arr,itemName,exprStr)`、`sort(arr,itemName,keyExprStr)`（按 keyExpr 计算数字或字符串键并稳定升序排序）、`join(arr,sep?,limit?)`、`split(str,sep?,limit?)`、`history(arr|undefined,value,limit?)`；常量 `pi/e`。表达式里可用 state、derived 和 repeat 局部变量（index/item）以及高阶函数子表达式里的 itemName；字符串拼接用 `+`；不使用 `eval` / `new Function`，禁止任意 JS/宿主访问；所有求值共享步数/次数预算，非有限结果抛 `EXPR_NONFINITE`。
- 派生状态 `derived`：如 `"derived": { "iMa": "u / r * 1000", "nextTable": "{ start: { IDLE: 'RUN' }, RUN: 'RUN' }", "evens": "filter(nums, 'v', 'v % 2 == 0')" }`；按依赖自动求值，不能与 state 重名，禁止循环依赖；单个派生失败只影响该键及依赖它的键。
- 循环 `repeat`：`{ "type": "repeat", "count": 20, "index": "i", "template": [ { "type": "svg-rect", "y": { "expr": "20 + i * 9" }, ... } ] }`；`count` 与 `data` 二选一（`data` 可为状态键名字符串或 `{state}/{expr}` 绑定，数组或对象按值遍历）；`template` 与 `children` 二选一（单节点或 1–50 个节点数组）；`index` 默认 `i`，`item` 默认 `item`；最多 500 项。SVG 内 repeat 的 template 只能是可绘制图形节点（不能是 defs/渐变/裁剪/符号定义）。
- 定时器与单步 `timers` / `tick`：顶层 `"timers": [ { "interval": 200, "runWhen": { "state": "running" }, "onTick": { "op": "toggle", "state": "led" } } ]`；`interval` 为 50–60000ms 或 `{state}/{expr}` 绑定；`runWhen` 可为布尔或条件对象（只写 `{state:"running"}` 按布尔真值判断，也支持 `{expr:"..."}`）；`onTick` 为动作对象/数组，**任何层级都不能再包含 `tick`**（包括 if/batch 分支内）；最多 12 个定时器；组件卸载/切换模式自动清理。按钮写 `onClick: { "op": "tick" }` 可手动单步执行所有定时器 `onTick`（忽略 `runWhen`），`{ "op": "tick", "value": 1 }` 或 `{ "expr": "..." }` 只执行指定 0 起始下标定时器。timers 是粗粒度 UI 回调，不是高精度硬件时钟。
- 统一逻辑时钟 `clock`（v0.13）：顶层 `"clock": { "time": "t", "running": "run", "dt": "dt", "speed": "speed", "interval": 16, "maxDelta": 100, "step": 16 }`；`time`（逻辑时间）与 `running`（运行开关）必填并在 `state` 声明；`dt/speed` 若写也必须在 state 中；`time/running/dt/speed` 不能指向同一个键；运行时用 `performance.now()` 实测 elapsed，按速度倍率缩放并 clamp `maxDelta`，先更新 `time`（与 `dt`），再推进其他模拟（如 timers/物理量）；`clock` 动作 `{ "op":"clock", "command":"play"|"pause"|"toggle"|"step"|"reset", "value"?: 正数或 {expr} }` 控制开始/暂停/切换/单步（step 默认用 clock.step 毫秒）/重置（清零 time/dt，不改 running）。逻辑模拟与视觉过渡分离：clock 驱动逻辑状态，`transition`/`dashFlow` 只是纯 CSS 视觉动画，不推进逻辑时间，三者不可互相替代。
- 条件与批量动作（v0.13）：任意动作可加 `"when": { "state":"ready", "equals":true }` 或 `{ "expr":"count > 0" }`（也可布尔）；false 静默跳过；求值失败记录诊断并跳过该动作。`if`：`{ "op":"if", "when": {...}, "then": [动作...], "else": [动作...] }`（then 必填，else 可选）。`batch`：`{ "op":"batch", "actions":[ ... ] }` 在草稿状态上顺序执行，全部成功才一次提交，任一子动作失败/条件求值失败/预算中止则**整批回滚**到批量前状态。普通动作数组是顺序语义：后面动作看到前面成功后的最新状态，单个普通动作失败只跳过它并保留之前已成功的修改。复合动作（if/batch 嵌套，以及 tick 递归）总深度 ≤4，含子动作每次派发总数 ≤128。状态字段 `state` 支持局部路径：`"a.b"`、`"items[0].x"`、`"items[2]"`（对象缺失自动创建，数组中间容器/下标越界失败；`reset` 缺失初始值时只支持对象属性删除）。
- 过渡动画 `transition`（SVG 节点，纯视觉）：`{ "duration": 150, "easing": "ease", "delay": 0, "properties": ["fill", "stroke-width"] }`；duration/delay 毫秒，easing 为 linear/ease/ease-in/ease-out/ease-in-out；未写 properties 默认 all；常用于 LED 颜色、线路变色、透明度、transform 平滑变化。
- 图形交互（v0.13）：`onHover` / `onHoverOut`（指针移入/移出执行白名单动作，支持 when/if/batch/clock）；`drag` 兼容旧单轴 `{ "state": "pos", "axis": "x", "min": 10, "max": 240, "step": 1, "speed": 1 }`，新增 XY 双轴 `{ "axis": "xy", "xState": "x", "yState": "y", "xMin": 0, "xMax": 200, "yMin": 0, "yMax": 120, "xStep": 1, "yStep": 1, "speed": 1, "mode": "delta" | "absolute" }`；`mode:"delta"`（默认）按指针 SVG 局部坐标相对起点的位移 × speed 累加并取整/夹边界，`mode:"absolute"` 直接把指针局部坐标取整/夹边界写入状态（absolute 禁止写 speed）；坐标统一用 `getScreenCTM()` 逆矩阵换算，缩放/平移后仍准确，pointerup/cancel/blur/卸载自动清理。`svg.zoom`: `{ "state": "zoom", "min": 0.5, "max": 4, "step": 0.5, "anchor": "center" | "pointer" }`；`anchor:"pointer"` 时还必须写 `"centerX":"viewX","centerY":"viewY"`（状态路径），以鼠标所在 SVG 局部点为中心缩放；默认 center 围绕当前视图中心。`svg.pan`: `{ "xState": "viewX", "yState": "viewY", "speed": 1, "minX": -100, "maxX": 100, "minY": -100, "maxY": 100 }` 拖动 SVG 背景平移视图中心（忽略带 `data-md-ui-drag` 的图形）；与 pointer zoom 组合时必须共享同一对 centerX/centerY 状态。
- SVG 本地定义、裁剪、符号复用与虚线流动（v0.13）：定义统一放 `svg-defs`（在 `svg` 的 children 中）；渐变引用 `fill/stroke: "url(#g1)"` 或绑定对象；裁剪引用 `clipPath: "url(#c1)"` 或绑定对象；符号用 `svg-symbol` 定义 `id`，在可见处用 `{ "type":"svg-use", "ref":"#s1", "x":..., "y":..., "width":..., "height":... }` 复用，事件/拖拽/过渡写在 `svg-use` 上；id 必须字母开头、≤64 字符、同组件唯一；禁止外部 url、filter、mask、pattern；定义容器内节点不直接渲染交互。`dashFlow`: `{ "duration": 800, "distance": 20, "reverse": false, "easing": "linear", "running": true }`（`running` 可写 state/expr 绑定），给虚线描边加 CSS `stroke-dashoffset` 流动动画，仅可绘制图形/箭头支持，纯视觉不推进逻辑时间；`prefers-reduced-motion` 时自动停止。
- 文本绑定：字符串/数字/布尔，或 `{ "state": "键名", "map": {...}, "true": "...", "false": "...", "prefix": "...", "suffix": "...", "digits": 2 }`，或 `{ "expr": "...", ... }`。
- 条件显隐：`"visibleWhen": { "state": "键名", "equals": ..., "notEquals": ..., "in": [...], "truthy": true/false, "falsy": true/false }` 或 `{ "expr": "mode > i" }`；动作 `when` 也接受布尔值。
- 限制：最多 800 个静态节点、嵌套 ≤ 30 层；定时器 ≤ 12 个、间隔 50–60000ms；repeat 最多 500 项、模板最多 50 个节点；表达式最多 600 字符；本地 HTML 组件名 ≤ 80 字符、manifest ≤ 131072 字节、html ≤ 4194304 字节。
- 运行时预算：运行时预算（按实际渲染/执行计数）：每个声明式组件实际渲染节点 ≤ 2500 个（嵌套 repeat 展开后超限会截断并报 RENDER_NODE_BUDGET_EXCEEDED）；每次渲染表达式求值 ≤ 4000 次 / ≤ 300000 步；每次派发动作 ≤ 128 个、复合动作嵌套深度 ≤ 4（含 tick/if/batch 递归）、动作表达式 ≤ 256 次 / ≤ 120000 步；逻辑时钟 interval 16–2000ms、maxDelta 1–5000ms；数据操作数组 ≤ 500 项、对象 ≤ 60 键、字符串 ≤ 4000 字符、history ≤ 200、高阶函数遍历 ≤ 500 项；诊断最多保留 24 条、显示 8 条。
- 错误诊断与局部隔离：错误分四类：protocol（协议校验）、expression（表达式/派生语法与依赖）、runtime（运行时求值/动作/定时器等）、resource（预算超限）。错误卡/诊断面板包含 kind、code、message 与可选 path（如 $.children[0].text.expr、derived.bad、actions[0]、timers[0].interval）、property（如 expr、value、onMouseOver）；derived 单个派生失败只标记该键及其依赖，不影响无关派生；动作表达式失败/返回 undefined/非有限数字时保留原 state 并记录诊断；条件动作/if 分支失败只保留失败前已成功的修改；batch 批量中任一子动作失败则整批回滚到批量前状态；clock 无配置/非法速度/非法步长记录诊断不崩溃；组件渲染异常由局部 ErrorBoundary 隔离；嵌套 repeat 超过实际渲染节点预算时截断后续节点并报 RENDER_NODE_BUDGET_EXCEEDED，不拖垮整篇文档。常见错误码：INVALID_JSON / ROOT_NOT_OBJECT / COMPONENT_AND_TYPE / INVALID_TYPE；EXPR_SYNTAX / EXPR_UNKNOWN_VAR / EXPR_CYCLE / EXPR_EVAL / EXPR_NONFINITE / EXPR_BUDGET；ACTION_UNDEFINED_VALUE / ACTION_NONFINITE_VALUE / ACTION_INVALID_INCREMENT / ACTION_BUDGET_EXCEEDED / ACTION_DEPTH_EXCEEDED / ACTION_TICK_OUT_OF_RANGE；ACTION_INVALID_STATE_PATH / ACTION_MISSING_BRANCH / CLOCK_NOT_CONFIGURED / CLOCK_INVALID_SPEED / CLOCK_INVALID_STEP / CLOCK_INVALID_CONFIG；TIMER_INVALID_INTERVAL / RENDER_NODE_BUDGET_EXCEEDED / RENDER_EXCEPTION。
- 禁止：任意 JS 代码、eval、`new Function`、模板字符串执行、`formatter` 函数、网络请求、`__proto__` / `constructor` / `prototype` 等危险键。

### 2.1 节点字段表

#### `card`（布局）
带细边框和轻微阴影的卡片容器，是整个声明式组件的常用根节点

  - `title`（text）：卡片标题（支持状态绑定文本）
  - `description`（text）：卡片副标题 / 说明
  - `children`（nodes）：卡片内容子节点数组

#### `row`（布局）
横向弹性布局容器

  - `children`（nodes）：子节点数组
  - `gap`（any）：间距，如 8 或 "12px"、"8px 16px"，支持状态/表达式绑定
  - `align`（string）：交叉轴对齐：start/center/end/stretch/baseline（静态）
  - `justify`（string）：主轴对齐：start/center/end/between/around/evenly（静态）
  - `wrap`（boolean）：是否允许换行，支持布尔绑定

#### `column`（布局）
纵向弹性布局容器

  - `children`（nodes）：子节点数组
  - `gap`（any）：间距，如 10 或 "12px"，支持绑定
  - `align`（string）：交叉轴对齐：start/center/end/stretch/baseline（静态）
  - `justify`（string）：主轴对齐：start/center/end/between/around/evenly（静态）
  - `wrap`（boolean）：是否允许换行，支持布尔绑定

#### `grid`（布局）
等宽网格布局容器

  - `children`（nodes）：子节点数组
  - `columns`（number）：列数，1–6，默认 2，支持数值/表达式绑定
  - `gap`（any）：间距，如 10 或 "12px"，支持绑定

#### `divider`（布局）
分割线（横向或纵向）

  - `orientation`（string）：horizontal（默认）或 vertical，支持状态/表达式绑定；可选值：`horizontal` / `vertical`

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
  - `variant`（string）：default/secondary/outline/success/warning/danger/accent，支持状态/表达式绑定；可选值：`default` / `secondary` / `outline` / `success` / `warning` / `danger` / `accent`

#### `icon`（基础动作）
Lucide 线性图标；只允许 docs/generated/ream-icons.json 中列出的静态图标名

  - `name`（iconName（必填））：图标名（kebab-case，例如 "cpu"、"circuit-board"）
  - `size`（size）：xs/sm/md/lg，默认 md，支持状态/表达式绑定；可选值：`xs` / `sm` / `md` / `lg`
  - `color`（iconColor）：语义色（静态，不支持动态绑定）；可选值：`default` / `muted` / `primary` / `accent` / `success` / `warning` / `danger`
  - `strokeWidth`（number）：线宽 1–3，默认 1.75，支持数值/表达式绑定
  - `label`（text）：无障碍名称；不写则视为装饰图标（aria-hidden）

#### `button`（基础动作）
可点击按钮，通过 onClick/action 执行白名单动作

  - `text`（text）：按钮文字（支持状态绑定文本）
  - `variant`（string）：default/secondary/outline/ghost/destructive，支持状态/表达式绑定；可选值：`default` / `secondary` / `outline` / `ghost` / `destructive`
  - `size`（size）：sm/md/lg，默认 md，支持状态/表达式绑定；可选值：`sm` / `md` / `lg`
  - `icon`（iconName）：可选：图标名（如 "power"，静态）
  - `color`（iconColor）：可选：按钮图标语义色（静态）；可选值：`default` / `muted` / `primary` / `accent` / `success` / `warning` / `danger`
  - `strokeWidth`（number）：可选：按钮图标线宽 1–3，支持数值/表达式绑定
  - `iconPosition`（string）：图标位置 left（默认）或 right（静态，不支持动态绑定）；可选值：`left` / `right`
  - `fullWidth`（boolean）：是否占满整行，支持布尔绑定
  - `disabled`（boolean）：是否禁用，支持布尔绑定（{ state } / { expr }）
  - `onClick`（actions）：点击执行的动作为动作对象或动作数组（也兼容 action）

#### `switch`（基础动作）
开关，绑定布尔状态

  - `label`（text）：左侧标签
  - `bind`（string）：绑定的 state 键名（布尔）
  - `checked`（boolean）：未绑定时的初始值或绑定默认值
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：切换后的额外动作

#### `checkbox`（基础动作）
复选框，绑定布尔状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（布尔）
  - `checked`（boolean）：未绑定时的初始值或绑定默认值
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：切换后的额外动作

#### `slider`（输入）
滑块，绑定数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（数字）
  - `value`（number）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `min`（number）：最小值，默认 0，支持数值/表达式绑定
  - `max`（number）：最大值，默认 100，支持数值/表达式绑定
  - `step`（number）：步长，默认 1，支持数值/表达式绑定
  - `unit`（string）：数值后缀，如 "%" 或 " °C"，支持状态/表达式绑定
  - `showValue`（boolean）：是否显示当前值，默认 true，支持布尔绑定
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：改变后的额外动作

#### `input`（输入）
单行输入框，绑定字符串或数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `inputType`（string）：text（默认）/number/password（静态，不支持动态绑定）；可选值：`text` / `number` / `password`
  - `placeholder`（string）：占位提示，支持状态/表达式绑定
  - `min`（number）：number 类型的最小值，支持绑定
  - `max`（number）：number 类型的最大值，支持绑定
  - `step`（number）：number 类型的步长，支持绑定
  - `maxLength`（number）：最大输入长度（1–100000），支持绑定
  - `unit`（string）：输入框右侧单位，支持绑定
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：输入后的额外动作

#### `select`（输入）
下拉选择框，绑定选中项的值

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `options`（options）：选项数组：字符串/数字/布尔，或 { label, value, disabled }（label 支持绑定文本；options 本身不支持绑定）
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：选择后的额外动作

#### `segmented`（输入）
分段选择器，绑定选中项的值

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `options`（options）：选项数组：字符串/数字/布尔，或 { label, value, disabled }（label 支持绑定文本）
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：切换后的额外动作

#### `progress`（状态）
进度条，可绑定数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（数字）
  - `value`（number）：当前值，默认 0，可写状态/表达式绑定
  - `max`（number）：最大值，默认 100，支持数值/表达式绑定
  - `showValue`（boolean）：是否显示百分比，默认 true，支持布尔绑定

#### `alert`（状态）
提示框，支持 info/success/warning/danger 四种语义

  - `variant`（string）：info（默认）/success/warning/danger，支持状态/表达式绑定；可选值：`info` / `success` / `warning` / `danger`
  - `title`（text）：标题
  - `text`（text）：正文（支持状态绑定文本）
  - `children`（nodes）：可选子节点

#### `statistic`（数据摘要）
统计数值展示卡片

  - `label`（text）：指标名称
  - `value`（any）：数值或绑定对象（也兼容 text 字段）
  - `bind`（string）：绑定的 state 键名（优先于 value）
  - `prefix`（string）：数值前缀，支持状态/表达式绑定
  - `suffix`（string）：数值后缀，如 " V"、" %"，支持状态/表达式绑定

#### `tabs`（复合节点）
标签页：点击切换显示不同子节点内容（内部状态用 path 键自动保存在组件 state 中，无需外部 state）

  - `tabs`（any（必填））：标签页数组：{ label: string|绑定文本, value?: string|number, children?: 节点数组 }；value 缺省用下标
  - `bind`（string）：可选：把当前标签的 value 绑定到外部 state 键名（不写则用内部状态）
  - `value`（any）：未绑定时的初始激活标签 value，可写状态/表达式绑定作为默认值
  - `onChange`（actions）：切换标签后的额外动作

#### `accordion`（复合节点）
折叠面板：点击标题展开/收起子节点内容

  - `items`（any（必填））：折叠项数组：{ title: string|绑定文本, children?: 节点数组, defaultOpen?: boolean }
  - `multiple`（boolean）：是否允许多项同时展开，默认 false（每次只展开一项）

#### `table`（复合节点）
声明式数据表格：表头对齐 + 行数据，支持状态绑定单元格

  - `headers`（any（必填））：表头数组：字符串或 { label: string, align?: "left"|"center"|"right" }
  - `rows`（any）：二维数组（每行单元格为字符串/数字/布尔或状态绑定文本对象），或数据绑定对象 { state: "rows" } / { expr: "[[...]]" }（表达式也可返回二维数组）
  - `caption`（text）：可选表格标题/说明

#### `quiz`（复合节点）
单项选择题：选择选项、提交判分、显示正确答案与解析，可重新作答

  - `question`（text（必填））：题干文字（支持状态绑定文本）
  - `options`（options（必填））：2–8 个字符串选项（按顺序自动标 A/B/C…）
  - `answer`（number（必填））：正确答案的 0 起始选项下标，如 0 表示 A
  - `explanation`（text）：可选：答对/答错后显示的解析文字

#### `svg`（SVG 绘图）
SVG 绘图容器：viewBox 必填（4 个数字，宽高必须 >0），children 可放 SVG 图形节点、svg-defs 定义和 repeat（也接受容器内别名）；响应式缩放并跟随 --ui-* 主题变量；支持滚轮缩放（默认中心/可选指针锚点）与画布平移；禁止 script/foreignObject/style/外部资源/任意事件（局部定义 id 与本地渐变/裁剪引用除外）

  - `viewBox`（string（必填））：坐标系，4 个数字字符串，如 "0 0 320 200"（宽高必须 >0）
  - `label`（text）：无障碍说明（aria-label），可选
  - `preserveAspectRatio`（string）：默认 "xMidYMid meet"；可选 none / xMidYMid meet / xMinYMin slice 等
  - `zoom`（any）：可选滚轮缩放：{ state: 缩放状态键, min?, max?, step?, anchor?: "center"|"pointer" }；anchor=pointer 时还必须写 centerX/centerY（保存 viewBox 中心的状态路径），以鼠标所在 SVG 局部坐标为中心缩放；默认 anchor=center 围绕当前视图中心缩放
  - `pan`（any）：可选画布平移：{ xState, yState, speed?, minX?, maxX?, minY?, maxY? }，拖动 SVG 背景时按 SVG 局部坐标反向修改 viewBox 中心（与 anchor=pointer 的 zoom 组合时需共享同一对 centerX/centerY 状态）
  - `children`（nodes（必填））：SVG 子节点数组（图形节点、svg-defs、svg-use、repeat 循环或容器内别名；repeat 的 template 只能是可绘制图形节点，不能生成 defs）

#### `svg-rect`（SVG 绘图）
矩形（芯片外壳、模块框、寄存器位格等）

  - `x`（any）：左上角 x（数字或绑定）
  - `y`（any）：左上角 y
  - `width`（any）：宽
  - `height`（any）：高
  - `rx`（any）：圆角半径 x，可选
  - `ry`（any）：圆角半径 y，可选
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-circle`（SVG 绘图）
圆形（LED、节点、定位点等）；颜色/半径可绑定状态

  - `cx`（any）：圆心 x
  - `cy`（any）：圆心 y
  - `r`（any）：半径
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-ellipse`（SVG 绘图）
椭圆

  - `cx`（any）：中心 x
  - `cy`（any）：中心 y
  - `rx`（any）：水平半径
  - `ry`（any）：垂直半径
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-line`（SVG 绘图）
直线（连线、引脚、分割线）；颜色/虚线/流动效果可绑定状态

  - `x1`（any）：起点 x
  - `y1`（any）：起点 y
  - `x2`（any）：终点 x
  - `y2`（any）：终点 y
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-polyline`（SVG 绘图）
折线（连线路径、波形折线）；points 支持状态/表达式绑定

  - `points`（any（必填））：点列表："x,y x,y ..." 字符串、[x,y] 数组或数字数组，也支持 { state } / { expr } 动态绑定（如 "0,0 10,10 " 表达式拼接）
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-polygon`（SVG 绘图）
多边形（MOS 管、箭头头部、芯片定位缺口等）；points 支持动态绑定

  - `points`（any（必填））：点列表："x,y x,y ..." 字符串、[x,y] 数组或数字数组，也支持 { state } / { expr } 动态绑定
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-path`（SVG 绘图）
任意路径（芯片定位缺口、自定义符号、曲线）；d 支持状态/表达式动态生成，只允许 SVG path 命令与数字，必须以 M/m 开头

  - `d`（any（必填））：SVG path d 属性：静态字符串（必须以 M/m 开头）或 { state } / { expr } 动态路径表达式，如 "M10 10 H60 V40 Z"
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-text`（SVG 绘图）
SVG 图中文字标注；text 支持状态绑定文本；fontFamily 可写字体族或 var(--ui-font-family)

  - `x`（any）：文字 x（数字或绑定）
  - `y`（any）：文字 y（基线位置，数字或绑定）
  - `text`（text（必填））：文字内容（字符串/数字/布尔或状态绑定对象，支持 prefix/suffix）
  - `fontSize`（any）：字号 1–400，默认 13，支持绑定
  - `fontWeight`（any）：字重 100–900 或 normal/bold/bolder/lighter，支持绑定
  - `fontFamily`（any）：字体族，如 "Microsoft YaHei" 或 var(--ui-font-family)，支持绑定
  - `textAnchor`（any）：水平对齐：start（默认）/middle/end，支持绑定
  - `dominantBaseline`（any）：垂直对齐：auto/alphabetic/middle/central/hanging 等，支持绑定
  - `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
  - `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
  - `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
  - `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
  - `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
  - `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
  - `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
  - `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
  - `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
  - `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
  - `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
  - `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
  - `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
  - `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
  - `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
  - `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
  - `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件

#### `svg-g`（SVG 绘图）
SVG 图形分组：children 放多个 svg-* 图形，可统一 fill/stroke/strokeWidth/opacity/transform/rotate，可整体绑定点击动作

  - `children`（nodes（必填））：分组内的 SVG 子节点数组（只能是 svg-* 节点或容器内别名）
  - `fill`（any）：整组填充色，可绑定
  - `stroke`（any）：整组描边色，可绑定
  - `strokeWidth`（any）：整组线宽 0–100，可绑定
  - `strokeDasharray`（any）：整组虚线样式，如 "5 4"，可绑定
  - `opacity`（any）：整组透明度 0–1，可绑定
  - `transform`（any）：整组变换，如 "translate(20,10)"，可绑定
  - `rotate`（any）：整组旋转角度（度），可绑定
  - `rotateX`（any）：整组旋转中心 x（可选）
  - `rotateY`（any）：整组旋转中心 y（可选）
  - `clipPath`（any）：可选：整组裁剪引用 "url(#clipId)" 或状态/表达式绑定
  - `onClick`（actions）：可选：点击整组执行白名单动作（含条件/if/batch/clock）
  - `onHover`（actions）：可选：指针移入整组时执行白名单动作
  - `onHoverOut`（actions）：可选：指针移出整组时执行白名单动作
  - `transition`（any）：可选：CSS 过渡动画对象 { duration, easing?, delay?, properties? }
  - `drag`（any）：可选：受控拖拽对象（单轴 state/axis x|y 或 XY xState/yState；mode delta|absolute；详见协议说明）

#### `svg-arrow`（SVG 绘图）
便捷箭头组件：从 (x1,y1) 指向 (x2,y2)，自动生成箭头头部；颜色/坐标/旋转可绑定状态

  - `x1`（any）：起点 x（数字或绑定）
  - `y1`（any）：起点 y
  - `x2`（any）：终点 x
  - `y2`（any）：终点 y
  - `stroke`（any）：箭头颜色（颜色字符串/var(--ui-*)/本地渐变 url(#id)/绑定对象）
  - `color`（any）：stroke 的别名（箭头颜色）
  - `strokeWidth`（any）：线宽 0–100，默认 2，可绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4"，可绑定
  - `opacity`（any）：透明度 0–1，可绑定
  - `headSize`（any）：箭头头部大小 1–200，默认 10，可绑定
  - `dashed`（boolean）：是否虚线（5 4）
  - `transform`（any）：变换字符串（translate/scale/rotate/skewX/skewY/matrix），可绑定
  - `rotate`（any）：旋转角度（度），可绑定；默认绕中点旋转
  - `rotateX`（any）：旋转中心 x（可选）
  - `rotateY`（any）：旋转中心 y（可选）
  - `clipPath`（any）：可选：裁剪引用 "url(#clipId)" 或绑定
  - `onClick`（actions）：可选点击动作（白名单 set/toggle/add/reset/tick/if/batch/clock）
  - `onHover`（actions）：可选：指针移入时执行白名单动作
  - `onHoverOut`（actions）：可选：指针移出时执行白名单动作
  - `transition`（any）：可选：CSS 过渡动画对象
  - `drag`（any）：可选：受控拖拽对象（单轴或 XY、delta 或 absolute）
  - `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }

#### `svg-grid`（SVG 绘图）
绘图辅助网格：在 svg 内画竖线/横线背景，可配合 svg-line/polyline 画波形或坐标图

  - `x`（any）：网格左上 x，默认 0（数字或绑定）
  - `y`（any）：网格左上 y，默认 0
  - `width`（any）：网格宽度 0–100000，默认 320
  - `height`（any）：网格高度 0–100000，默认 200
  - `columns`（any）：列数（整数 1–100，默认 10）
  - `rows`（any）：行数（整数 1–100，默认 8）
  - `stroke`（any）：网格线颜色（颜色/var(--ui-*)/绑定），默认 var(--ui-border-strong)
  - `strokeWidth`（any）：网格线宽 0–100，默认 1
  - `opacity`（any）：网格透明度 0–1，默认 0.45
  - `transform`（any）：网格变换字符串，可绑定
  - `rotate`（any）：网格旋转角度（度），可绑定
  - `rotateX`（any）：旋转中心 x（可选）
  - `rotateY`（any）：旋转中心 y（可选）
  - `clipPath`（any）：可选：裁剪引用 "url(#clipId)" 或绑定
  - `transition`（any）：可选：CSS 过渡动画对象
  - `drag`（any）：可选：受控拖拽对象（单轴或 XY、delta 或 absolute）
  - `onHover`（actions）：可选：指针移入时执行白名单动作
  - `onHoverOut`（actions）：可选：指针移出时执行白名单动作

#### `svg-defs`（SVG 绘图）
SVG 本地定义容器：放渐变（svg-linearGradient/svg-radialGradient）、裁剪（svg-clipPath）与可复用符号（svg-symbol），不直接绘制；引用只用本地 url(#id) 或 svg-use.ref="#id"，禁止外部资源

  - `children`（nodes（必填））：定义节点数组：svg-linearGradient / svg-radialGradient / svg-clipPath / svg-symbol，至少 1 个

#### `svg-linearGradient`（SVG 绘图）
受限线性渐变定义（必须放在 svg-defs 内，仅本地使用）：通过 fill/stroke: "url(#渐变id)" 引用；至少 1 个 svg-stop

  - `id`（string（必填））：渐变唯一 id（字母开头，仅字母数字 _ -，≤64 字符）
  - `x1`（any（必填））：起点 x，支持数字（0–1 或用户坐标）或百分比字符串 "0%"
  - `y1`（any（必填））：起点 y
  - `x2`（any（必填））：终点 x
  - `y2`（any（必填））：终点 y
  - `gradientUnits`（string）：可选：objectBoundingBox（默认）或 userSpaceOnUse；可选值：`objectBoundingBox` / `userSpaceOnUse`
  - `spreadMethod`（string）：可选：pad（默认）/reflect/repeat；可选值：`pad` / `reflect` / `repeat`
  - `children`（nodes（必填））：svg-stop 数组（1–20 个）

#### `svg-radialGradient`（SVG 绘图）
受限径向渐变定义（必须放在 svg-defs 内，仅本地使用）：通过 fill/stroke: "url(#渐变id)" 引用；至少 1 个 svg-stop

  - `id`（string（必填））：渐变唯一 id（字母开头，≤64 字符）
  - `cx`（any）：圆心 x（默认 0.5 或 "50%"）
  - `cy`（any）：圆心 y
  - `r`（any）：半径
  - `fx`（any）：焦点 x，可选
  - `fy`（any）：焦点 y，可选
  - `gradientUnits`（string）：可选：objectBoundingBox（默认）或 userSpaceOnUse；可选值：`objectBoundingBox` / `userSpaceOnUse`
  - `spreadMethod`（string）：可选：pad（默认）/reflect/repeat；可选值：`pad` / `reflect` / `repeat`
  - `children`（nodes（必填））：svg-stop 数组（1–20 个）

#### `svg-stop`（SVG 绘图）
渐变色标（只能作为 svg-linearGradient / svg-radialGradient 的子节点）

  - `offset`（any）：色标位置：0–1 数字或百分比字符串 "0%"–"100%"
  - `stopColor`（any）：颜色（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、var(--ui-*)，不允许 url()），支持状态/表达式绑定
  - `stopOpacity`（any）：透明度 0–1，支持绑定

#### `svg-clipPath`（SVG 绘图）
受限裁剪区域定义（必须放在 svg-defs 内，仅本地使用）：图形等通过 clipPath: "url(#裁剪id)" 引用；裁剪形状不直接渲染

  - `id`（string（必填））：裁剪唯一 id（字母开头，≤64 字符）
  - `children`（nodes（必填））：裁剪形状数组（1–100 个可绘制图形；不能放 svg-use/svg-defs）

#### `svg-symbol`（SVG 绘图）
可复用局部图形符号定义（必须放在 svg-defs 内）：定义一次图形，通过 svg-use 引用；符号内不能嵌套 svg-defs/svg-use 防止递归；符号内节点不直接响应事件，交互写在 svg-use 或普通图形上

  - `id`（string（必填））：符号唯一 id（字母开头，≤64 字符）
  - `viewBox`（string）：可选：符号自身坐标系 "minX minY width height"（宽高必须 >0）
  - `children`（nodes（必填））：符号内容图形节点数组（1–200 个；支持 repeat；不能放 svg-defs/svg-use）

#### `svg-use`（SVG 绘图）
复用 svg-symbol：在可见位置引用一个本地符号，可设置 x/y/width/height、填充描边、透明度、变换、裁剪、过渡、事件与拖拽

  - `ref`（string（必填））：要引用的 svg-symbol id：写 "#symbolId" 或 "symbolId"（必须存在于同一个 svg-defs 中）
  - `x`（any）：放置 x（默认 0，可绑定）
  - `y`（any）：放置 y（默认 0，可绑定）
  - `width`（any）：可选宽度（正数），可绑定
  - `height`（any）：可选高度（正数），可绑定
  - `fill`（any）：填充色/本地渐变/绑定，可选
  - `stroke`（any）：描边色/本地渐变/绑定，可选
  - `strokeWidth`（any）：线宽 0–100，可绑定
  - `opacity`（any）：透明度 0–1，可绑定
  - `fillOpacity`（any）：填充透明度 0–1，可绑定
  - `strokeOpacity`（any）：描边透明度 0–1，可绑定
  - `transform`（any）：变换字符串，可绑定
  - `rotate`（any）：旋转角度（度），可绑定
  - `rotateX`（any）：旋转中心 x（可选）
  - `rotateY`（any）：旋转中心 y（可选）
  - `clipPath`（any）：可选：裁剪引用 "url(#clipId)" 或绑定
  - `onClick`（actions）：可选：点击实例执行白名单动作（含 if/batch/clock）
  - `onHover`（actions）：可选：指针移入实例时执行白名单动作
  - `onHoverOut`（actions）：可选：指针移出实例时执行白名单动作
  - `transition`（any）：可选：CSS 过渡动画对象
  - `drag`（any）：可选：受控拖拽对象（单轴或 XY、delta 或 absolute）

#### `repeat`（逻辑 / 循环）
循环渲染：按数量 count 或数据源 data 重复渲染 template（或 children）；可在普通容器或 svg 容器中使用（在 svg 内 template 必须是 svg-* 图形节点）；每个实例通过 index/item 局部变量可在 {expr} 中计算坐标、内容等；局部变量只读

  - `count`（any）：重复次数（0–500 整数），数字或 { state } / { expr } 绑定；与 data 二选一
  - `data`（any）：数据源：数组或对象（对象按值遍历）；状态键名字符串或 { state } / { expr } 绑定；与 count 二选一
  - `template`（nodes（必填））：要重复的节点模板：一个节点对象或 1–50 个节点数组（SVG 容器内 repeat 的 template 只能是 svg-* 节点）
  - `children`（nodes）：template 的别名（与 template 二选一，不能同时写）
  - `index`（string）：当前下标局部变量名，默认 "i"（不能与 item 同名或使用保留字）
  - `item`（string）：当前项局部变量名，默认 "item"（data 模式下为当前值，count 模式下等于 i）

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

### 5.5 常用 SVG 控制模式（AI 生成时优先复用这些写法）

1. **按钮/开关控制颜色与文字**：`state` 定义 `on:false`；`svg-circle.fill`、`svg-line.stroke` 写状态绑定，HTML `button` / `switch` 用 `onClick:{ "op":"toggle", "state":"on" }`；标签用绑定文本。

```json
{ "type": "svg-circle", "cx": 100, "cy": 80, "r": 16, "fill": { "state": "on", "true": "#22c55e", "false": "#64748b" }, "onClick": { "op": "toggle", "state": "on" } }
```

2. **条件显隐（上拉/模式通路）**：`visibleWhen` 可放在任意 `svg-*` 节点上；例如按下按键显示闭合杠杆、切换模式显示不同方向的 `svg-arrow`：

```json
{ "type": "svg-line", "visibleWhen": { "state": "pressed", "equals": true }, "x1": 90, "y1": 156, "x2": 90, "y2": 190, "stroke": "#22c55e", "strokeWidth": 2.5 }
```

3. **滑块控制 PWM 占空比**：让 viewBox 里一个周期恰好占 100 单位（如 x=20..120），高电平脉冲 `svg-rect` 的 `width` 直接绑定 `duty`（0–100）；再加一条 `slider`（`min:0,max:100,step:5,unit:"%"`）绑定 `duty` 并显示读数。

```json
{ "type": "svg-rect", "x": 20, "y": 40, "width": { "state": "duty" }, "height": 40, "fill": "none", "stroke": "#61afef", "strokeWidth": 2.5 }
```

4. **可点击 16 位寄存器**：`state` 定义 `b15`…`b0`（布尔）和 `last`（数字）；每个位格用 `svg-g` 包裹一个 `svg-rect` + `svg-text`，`onClick` 写动作数组同时翻转该位并记录 `last`；矩形 `fill` 与文字绑定对应 `bN`。

```json
{
  "type": "svg-g",
  "onClick": [{ "op": "toggle", "state": "b8" }, { "op": "set", "state": "last", "value": 8 }],
  "children": [
    { "type": "svg-rect", "x": 185, "y": 46, "width": 23, "height": 48, "rx": 4, "fill": { "state": "b8", "true": "#6a57f2", "false": "var(--ui-surface-2)" } },
    { "type": "svg-text", "x": 196.5, "y": 76, "text": { "state": "b8", "true": "1", "false": "0" }, "textAnchor": "middle", "fontSize": 15, "fontWeight": 700 }
  ]
}
```

5. **旋转与文字**：`rotate` 绑定角度（默认绕图形中心），`svg-text` 用 `text` 绑定字符串（需要拼接数字时用 `{ "state":"angle", "prefix":"旋转 ", "suffix":"°" }` 或 `{ "expr":"'角度 ' + angle", "suffix":"°" }`），`fontFamily` 可写字体族或 `var(--ui-font-family)`。
6. **表达式 + 派生状态（动态计算）**：`derived` 写公式，例如 `"derived": { "iMa": "u / r * 1000" }`；文本/属性用 `{ "expr": "iMa", "digits": 2, "suffix": " mA" }`；动作值也可写 `{ "op": "set", "state": "odr", "value": { "expr": "odr ^ (1 << (15 - i))" } }`。
7. **repeat 批量生成（引脚/位格/波形）**：`"type": "repeat", "count": { "expr": "pinCount" }, "index": "i", "template": [ { "type": "svg-rect", "y": { "expr": "20 + i * 12" }, "width": 20, "height": 6 } ]`；数据源写法 `"data": "values", "index": "i", "item": "v", "template": [...]`（表达式里可用 `v`、`i`）。SVG 容器里的 `repeat` 模板只能是 `svg-*` 节点。
8. **定时闪烁/流水灯 + 单步**：
   - 顶层：`"timers": [ { "interval": 200, "runWhen": { "state": "running" }, "onTick": { "op": "toggle", "state": "led" } } ]`；`interval` 也可写 `{ "expr": "speed" }`。
   - 按钮：开始 `{ "op": "set", "state": "running", "value": true }`；暂停 `{ "op": "set", "state": "running", "value": false }`；单步 `{ "op": "tick" }`（只走指定定时器用 `{ "op": "tick", "value": 0 }`）。
   - 过渡：LED 圆/线加 `"transition": { "duration": 150, "properties": ["fill", "stroke-width"] }`。
9. **拖拽/缩放/悬停**：图形 `drag` 绑定数字状态（如 `pos`）驱动 `x`；`svg` 容器 `zoom` 绑定 `zoom` 状态；`onHover`/`onHoverOut` 做悬停高亮。对象字面量转移表 + `pick` 可做状态机：`"nextTable": "{ start: { IDLE: 'RUN', RUN: 'RUN' } }"`，按钮 `value: { "expr": "pick(nextTable.start, mode, 'DONE')" }`。
10. **v0.13 动态绑定**：`"min": 0, "max": { "state": "limit" }, "step": { "expr": "stepSize" }, "disabled": { "expr": "locked" }`；`row.gap: { "expr": "tight ? '4px' : '12px'" }`；不支持的字段不要写绑定对象（会被明确拒绝）。
11. **v0.13 数据操作与历史**：`"derived": { "minScore": "sort(items, 'it', 'it.score')[0].score", "evens": "filter(nums, 'v', 'v % 2 == 0')", "names": "join(map(users, 'u', 'u.name'), '、')" }`（sort 仅升序；需要降序时可取负数键，如 `sort(items, 'it', '0 - it.score')`）；记录历史用按钮 `{ "op":"set", "state":"samples", "value": { "expr":"history(samples, reading, 30)" } }`；更新数组项用 `{ "op":"set", "state":"items[1].done", "value": true }`。
12. **v0.13 条件/批量动作与状态路径**：`onClick: [ { "op":"if", "when": { "state":"on" }, "then": [{ "op":"batch", "actions":[ { "op":"toggle", "state":"on" }, { "op":"set", "state":"log.count", "value": { "expr":"log.count + 1" } } ] }], "else": { "op":"set", "state":"warn", "value": true } } ]`；batch 整批成功才提交，任一失败回滚整批。
13. **v0.13 统一逻辑时钟**：顶层 `"state": { "t":0, "run":false, "dt":0, "speed":1 }`, `"clock": { "time":"t", "running":"run", "dt":"dt", "speed":"speed", "interval":16, "maxDelta":100, "step":16 }`；按钮 `{ "op":"clock", "command":"play" }` / `pause` / `step` / `reset`；图形进度用 `{ "expr":"clamp(t / 1000, 0, 1) * 200", ... }`，速度用滑块绑定 `speed`（0–4）。`transition` 仍是纯视觉 CSS 过渡，不推进 `t`。
14. **v0.13 XY 拖拽/平移/指针缩放**：图形 `"drag": { "axis":"xy", "xState":"px", "yState":"py", "xMin":0, "xMax":200, "yMin":0, "yMax":120, "xStep":1, "yStep":1, "mode":"absolute" }` 时 `px/py` 直接是指针的 SVG 局部坐标（可用于放置元件或读取坐标）；`svg` 写 `"pan": { "xState":"viewX", "yState":"viewY", "speed":1 }` 与 `"zoom": { "state":"zoom", "min":0.5, "max":4, "step":0.5, "anchor":"pointer", "centerX":"viewX", "centerY":"viewY" }`，两者共享视图中心状态，背景拖动平移、滚轮围绕鼠标局部点缩放。
15. **v0.13 本地渐变/裁剪/符号/虚线流动/动态路径**：在 `svg.children` 放 `{ "type":"svg-defs", "children":[ { "type":"svg-linearGradient", "id":"wire", "x1":"0%", "y1":"0%", "x2":"100%", "y2":"0%", "children":[ {"type":"svg-stop","offset":"0%","stopColor":"var(--ui-accent)"}, {"type":"svg-stop","offset":"100%","stopColor":"var(--ui-warning)"} ] }, { "type":"svg-clipPath", "id":"frame", "children":[ {"type":"svg-rect","x":10,"y":10,"width":120,"height":60} ] }, { "type":"svg-symbol", "id":"ledsym", "viewBox":"0 0 24 24", "children":[ {"type":"svg-circle","cx":12,"cy":12,"r":8,"fill":"var(--ui-surface-2)","stroke":"var(--ui-text)"} ] } ] }`；图形 `fill:"url(#wire)"`、`clipPath:"url(#frame)"`、`{ "type":"svg-use", "ref":"#ledsym", "x":40, "y":40, "width":24, "height":24, "onClick":{"op":"toggle","state":"on"} }`；流动信号线 `svg-path` 加 `"dashFlow": { "duration": 900, "distance": 24, "running": { "state":"running" } }`；动态轨迹用 `svg-path` 的 `"d": { "expr": "'M 10 100 L ' + px + ' ' + py" }` 或 `points` 绑定 `{ "expr":"'0,100 ' + px + ',' + py" }`（d 必须以 M/m 开头；数组数据可用 `join(map(...), ' ')` 拼接）。

### 5.6 教学可视化组合示例（静态 SVG + 动态沙箱 + 自检 Quiz）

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
- 声明式 SVG 不支持 script、滤镜（filter）、mask、pattern、marker、animate 等复杂特性；渐变/裁剪/符号只支持本地 svg-defs 受限定义，箭头用 svg-arrow、辅助网格用 svg-grid，复杂动画用 HTML 沙箱
- 逻辑时钟 clock 是基于 setInterval + performance.now 实测 elapsed 并使用 maxDelta 钳制的模拟时基，不是高精度硬件时钟；速度/暂停/单步只驱动逻辑状态，不等同于硬件计时或 CSS 过渡
- 尚无非声明式脚本/逻辑：所有逻辑只能使用受限表达式与数据操作、白名单动作（含 if/batch/clock）、repeat、timers 与派生状态组合
- 尚无专门的 state-machine / waveform / chart / memory-layout 参数化模板节点；可用对象字面量转移表 + pick + visibleWhen + timers 组合状态机，或用 SVG 基础节点 + repeat + derived 组合
- 尚无 Tree / Stepper / Timeline / Flashcards / Chart 等其他复合节点
- 尚无 Mermaid / WaveDrom / ECharts 围栏渲染（规划中）

## 7. 生成后检查

1. 所有 `ream-ui` 围栏必须是合法 JSON，节点名、字段名、图标名都在本文件中。
2. 每个交互控件必须真正改变 state、动作或图形状态；不要放无功能按钮，也不要用只换文字的卡片冒充教学仿真。
3. 需要图示的知识点是否有对应的声明式 `svg-*` 图、`assets/*.svg` 或 HTML 沙箱动态图？图形是否标注信号、电压、单位、方向和状态？
4. 动态组件的操作是否真的改变图形（线路/开关/颜色/波形/指针/数值），而不仅是切换文案？
5. 声明式 SVG 是否只用了白名单 `svg-*` 节点与属性，图形属性/文字是否正确绑定 state/表达式？重复结构是否用 repeat 生成、动态量（含 path.d/points、数据列表）是否用 derived/表达式/数据函数计算？渐变/裁剪/符号是否放在 `svg-defs` 且只引用本地 id？
6. 需要自动运行/单步/连续变化时是否优先使用 `clock` 逻辑时钟（play/pause/step/reset、speed）或 timers + tick，配 transition/dashFlow 做视觉过渡；复杂动画/仿真是否改用 HTML 沙箱？拖动（单轴/XY、delta/absolute）、平移、缩放是否只修改 state、共享视图中心、没有写任意事件代码？
7. 多状态联动是否使用 batch 原子提交或 if 条件分支；是否会因任一失败导致半更新？可绑定属性是否只在节点文档标注支持绑定的字段上使用绑定对象？
8. 复杂仿真才用 HTML 沙箱，且必须随 `.md` 提供完整 `components/<id>/` 文件；不能联网。
9. 声明式 UI 只在预览模式渲染；同一组件不同实例状态隔离；刷新/切模式会重置；clock 与 timers 卸载/暂停会自动清理。
10. 完整机器可读文件（如 AI 能读多个文件）：`docs/generated/ream-capabilities.json`、`ream-ui.schema.json`、`ream-icons.json`。
