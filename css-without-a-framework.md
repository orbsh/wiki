# 框架该做的事，CSS 已经做了

> **语言：** [English](css-without-a-framework-en.md) · 中文
>
> Flex UI 的样式层：组合、零构建，不需要预处理器，也不需要 CSS 框架。

## 定位

这套样式层有两个实现：Flex UI 的样式仓库（代号 `ydncf`，即 "You Don't Need a CSS Framework"）与 fluxen 渲染器自带的 `core.css`。两者解决的问题相同——服务端驱动的 UI，如何在不引入构建步骤、不引入 CSS 框架的前提下，得到一层完整、静态、宿主可配置的样式。

立场不是"Tailwind 不好"。Tailwind 是给手写页面的前端团队准备的好工具。本文记录的是渲染器为什么自带一份样式表，以及这份样式表为什么是现在这个样子。`core.css` 不是缩小版的 Tailwind，它回答的是另一个问题。

它与 Flex UI 的渲染架构同源：封闭的组件集 + 确定性的渲染，样式也是确定性的、可组合的，而不是每个组件一堆全局 class。风格层面的哲学与组件层面一致——把创意决策固定成有限可组合的词汇表，而不是每次重新发明样式。

## 组合是原则

`core.css` 里没有 `.card`。一张卡片是 `.box` 加 `.is-card`——表面与它的边框，而布局、间距与强调各自是独立的类：结构用 `.flex`、`.grid`、`.tiles`，间距用 `gap-*` 与 `pad-*`，高度用 `.is-shadow`，颜色用 `.tone-*` 与 `.accent`，状态用 `.is-*`。每个类只表达一个属性、一个值，没有任何一个类携带着别人必须先去战胜的外观。

组合是契约，不是便利。想要方一点的宿主改 `--round`，组合照旧成立；不想要阴影的页面省掉 `.is-shadow`，别的什么都不动；工具类从不需要压过一个组件包，因为没有包——它只是加一个特性，剩下由层序决定。

现代 CSS 让这套组合是安全的。原生嵌套把一条特性关在给它意义的容器里：六个 flex 旋钮（`ac`、`ai`、`as`、`jc`、`ji`、`js`）与方向子类（`col`、`rev`、`wrap`）都写在 `:where(.flex)` 里，只有容器是 flex 容器时才生效；`.grid` 写在 `.flex` 之后，同时带着两者的容器按 grid 读。单独没有意义的类不是错误——它的意义是它嵌套在哪个容器里，而不是页面要记住的一条规则。

这也是工具类为什么是后缀形状而不是语义名：`gap-md` 只是 gap，`pad-y-md` 只是上下内边距（`pad-x-*` 管左右），`text-md` 只是字号。一个维度一个前缀，两个类连起来是一句话，而不是一个要猜的组合。

## 变量是 trait 之间的媒介

`ydncf` 把样式组织成一组正交的 trait 类，通过变量作为传递媒介，在 HTML 上组合出具体形态。颜色类与视觉类正交组合：

```css
.border { border: var(--border-width) var(--border-style) var(--border-color); }

.accent {
  &.text      { color: var(--accent); }
  &.is-border { --border-color: var(--accent); }  /* 覆写变量 */
  &.is-shadow { --shadow-color: var(--accent); }
  &.is-highlight:hover { background-color: var(--accent); }
}
```

`.accent.is-border` 不是两条独立规则叠加，而是 `.accent` 内部通过嵌套把 `--border-color` 覆写成 accent 色，被 `.border` 的 `border` 消费。变量是 trait 之间的传递媒介——颜色类改写变量，视觉类读取变量。于是颜色轴（accent/primary/secondary/warn/error）× 视觉轴（text/is-border/is-shadow/is-highlight）构成二维正交，组合任意。

令牌在 `:root` 定义一次：主题色、排版色与装饰旋钮；边框消费点直接拼 `--border-width`、`--border-style`、`--border-color`（`--border` 简写已删除，局部改 `--border-color` 才到得了边）。颜色全部用 oklch（可感知均匀），并支持相对颜色语法从单一基准色派生透明变体：

```css
box-shadow: 0 0 0 var(--focus-width) oklch(from var(--shadow-color) l c h / calc(alpha - .2));
```

## 零构建是要求，不是偏好

Tailwind 的词汇不是手写的，是由预处理器产出的：构建期扫描模板字符串，把用到的类名生成出来。渲染器的布局是随协议到达的，没有模板可扫——构建期没见过的一种组合，就是一个不存在的类，页面按规则从未写过那样渲染。

`core.css` 是一个静态文件。浏览器直接加载它；协议到像素之间没有 Node、没有 PostCSS、没有任何管线。没有任何东西按部署生成，也就没有东西会缺失。

## 现代 CSS 是不用编译器的前提

零构建能成立，是因为浏览器接手了构建步骤与运行期脚本原本要干的活。下面每一条都只为一件事：在运行期从单一来源推导出一个值，而不是在构建期把它枚举出来。

自定义属性就是主题化机制。一个令牌定义一次、到处读取；预处理器变量在构建期就被替换掉，宿主事后无法覆盖。二十九旋钮（见下节）靠的是这一点，而不是绕开它。

`color-mix()` 与 `oklch(from …)` 从这些令牌推导其余：表面色、悬停水波、阴影与焦点环是算出来的，不是列出来的。一份皮肤是几个值，不是一张调色板。

`@property` 给需要类型的令牌加上类型，坏值在定义处就失败，而不是往下游扩散。

原本要在 JavaScript 里量的几何，现在是声明式的：`subgrid` 把一份轨道表借给表头和它的每一行，`aspect-ratio` 让色块保持方形，`100dvh` 让外壳在移动端工具栏出现时仍是真实视口高度，`max()` 与 `minmax()` 定焦点环与瓦片的轨道。

引擎仍有差异时，差异是声明出来的，而不是探测出来的：`scrollbar-color` 与 `scrollbar-width` 是标准写法，一个 `@supports not selector(::-webkit-scrollbar)` 块携带 WebKit 写法——一个意图，两种拼写，没有特性检测脚本。

共同点：变量、嵌套、颜色函数、主题成对——每一样原本都是预处理器的工作，现在都归平台，而且是在层叠这一层归平台，宿主能覆盖。现代 CSS 加进来的每一样特性，都是让人直接用的；今天还用预处理器，就是在为浏览器已经做完的事付一次构建。

这也是这个立场最锋利的一句：一个仍然需要预处理器的框架，不能证明 CSS 不够用——CSS 已经长出了那个能力。它证明的是框架没有从自己的权宜手段里走出来；而在这个权宜手段本不需要的场合选了它，是使用者的判断。失败从来不在 CSS 这边。

## 二十九旋钮，分主题、排版、装饰、动效四块

Tailwind 的自由度就是它的产品：成百上千个阶梯，每一步都有一个颜色。对白标宿主来说，这份自由度是负担——接管皮肤意味着覆写一整套词汇，而不是几个变量；结果与原版漂移，而不是替换它。

`core.css` 在 `@layer semantic` 的语义基础段里只暴露二十九个选项，分四块：

- **主题**（十三个颜色角色）：`--primary`/`--on-primary`、`--secondary`/`--on-secondary`、`--accent`/`--on-accent`、`--disabled`/`--on-disabled`、`--warn`/`--on-warn`、`--error`/`--on-error`、`--border-color`。
- **排版**：`--fg`/`--bg`（文字与背景端点，缺省成对 `light-dark()`）、`--font-size`、`--font-family`、`--line-height`、`--indent`、`--pad`（留白）。
- **装饰**：`--round`、`--input-round`、`--border-width`、`--border-style`、`--focus-width`、`--shadow-opacity`、`--blur`。装饰只读主题/排版颜色，不自有颜色字面量。
- **动效**：`--motion-duration`、`--motion-easing`——效果特质的缺省时间参数；`--motion-fast` / `--motion-slow` 由时长派生。

其余全部由它们推导：`--surface`、`--muted-fg`、`--wash`、`--ring`、`--ink`、`--gloss`、`--shadow-color`、`--shadow-ink`、`--pad-sm`/`--pad-md`、五个字号台阶与两档动效时长。宿主覆写少数几个值，剩下的跟着变；它从不需要为某个组件单独挑颜色。

这些旋钮同时是一套运行期 API，而不是构建期的主题。自定义属性可以由脚本写入，宿主的设置页能在页面运行时改 `--primary`，所有派生表面在下一帧跟着变——不需要重新编译，选择还能按设备存。编译进 CSS 的主题只能靠重建它来改。

## 暗黑是令牌的属性，不是第二套类名

在 Tailwind 里，暗黑模式是一个变体：每条声明都要配一条 `dark:` 孪生，协议也不得不携带它本不该关心的颜色决定。

这里用 `color-scheme: light dark` 与 `light-dark()`，让每个令牌在定义处就是一对；`@media (prefers-color-scheme: dark)` 只切换基础 `--fg`/`--bg`，其余所有 token 都从这两个派生。组件只声明语义角色（`.box`、`.text.muted`、`.is-shadow`），由浏览器翻转。没有按主题多出来的一套类名，页面层级也从不出现颜色，因此一套样式自动适配明暗。

## 层的顺序终结优先级战争

五个层，在 import 之前声明——顺序由首次出现决定：`semantic` < `reset` < `components` < `utilities` < `custom`。高层永远压过低层，与选择器权重无关；所以工具类不需要 `!important`，也不需要靠堆类名取胜。

组件包在 `:where()` 里，初始权重为零。宿主的 `custom.css` 用一个普通选择器就能覆盖组件，不需要先去赢过它。

## 组件，不是像素

Tailwind 没有组件。带参考线的树、步进器、开关、刻度选择器——每一个都是几十层嵌套元素加工具类，每个团队都要重写一遍。

这里的原语是协议的词。`.tree` 从 `--depth` 画出自己的参考线，`.stepper`、`.switch`、`.interval` 是自带结构的控件；`.tiles.cols` 用 CSS 子网格：一份轨道表声明一次，表头与每一行自动对齐，不需要 JavaScript 去量任何东西。

## 间距是排版的，不是容器的

全面禁用 `margin`。`padding` 只属于排版：文字、包裹成排版壳的图标+文字组合、输入框的文字编辑区；容器留白由 `--pad` 驱动（`.box` 的缺省，`pad-x-*` 与 `pad-y-*` 两轴类别都从它派生；`.is-card` 只画表面与圆角，不带内边距；导航栏和其下方的 body 容器各自用 `pad-x-lg` 给左右留白，根 shell 不带内边距，链接底色上下贯通）。媒体节点（图片、图表、视频）单独存在时没有内边距，直接占满可用空间并保持宽高比；和文字同处一个壳时才共享文字的留白。`.fg-host` 把内边距归零，因为 canvas 的几何按这个盒子量。

没有文字的布局只用布局原语：flex/grid 的 `gap` 管兄弟间距，居中用对齐，点击热区用最小尺寸，滚动条用 `scrollbar-gutter`。滚动容器为露出外阴影或焦点环所需的 inset 归“滚动”特质自己，不借排版的 padding；安全区 `env(safe-area-inset-*)` 归环境/视口特质；浮层偏移归定位（`inset`、`top: calc(100% + gap)`），不算间距。表格不在这套词汇里：fluxen 的 accrete 层已经删掉 table 一族，数据布局用 grid/tiles；需要无障碍表格内容时输出 Markdown，不做 HTML table。

## style 是 unsafe

给节点传 `style` 映射，等于在线协议里写 `unsafe`：它越过层序、令牌、主题与特质词汇，而且不能组合——下游没有任何类能继承或覆盖它。正常代码只组合类；缺一个特质就在 `core.css` 补一次（例如 `.span-all` 让网格项占满所有轨道），所有节点共用。生产端只写变体名，宿主把变体映射为类；`style` 一旦开口，这个圈定的词汇表就漏了。唯一保留的用法是类拼不出的运行期绑定（设置页色片按当前令牌写 `background: var(--<token>)`），并注释原因；写死几何值不是例外。

这套词汇也决定 flex 与 grid 的分工。卡片墙直接用 grid：`display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); align-items: start`。宽度归轨道，各列等宽；窗口不够宽时轨道数减少，多出的卡片自动流到下一行，卡片本身不写 `width` 或 `flex-basis`。flex wrap 也能换行，但前提是每个子项自己声明 basis——当初给商品卡写 `flex: 0 0 180px; width: 180px` 就是因为走了 flex，结果宽度被冻住、按钮高度被拉伸成 39–127 px 不等。flex wrap 适合子项有固有尺寸的条带（标签、工具栏）；网格状卡片墙用 grid。

## 类型，让坏值无处可漏

没有注册的自定义属性什么都收：`--depth: hgih` 会当作字符串继承，`calc()` 算出无意义的结果，`--leave-ms: 350` 永远不会有过渡，而且没有任何东西报警。

这里用 `@property` 注册带类型的单值——两个 `<integer>`、一个 `<time>`、两个 `<color>`、七个 `<length>`、两个 `<number>`。坏值在计算值阶段被拒绝，并在定义处回退到初始值，而不是带着另一层含义往下游的树里传。

## 与 Flex UI 的关系

两个层面都是"封闭词汇表 + 确定性"：Brick 是组件的封闭集，样式层是 trait 与旋钮的封闭集；都刻意不允许无限扩展，靠有限组合覆盖大多数场景。

样式从生产者手里拿走：与 Flex UI "AI/业务只管内容和结构，样式交给框架锁死"一致——同样的结构 class 组合永远渲染成同样的样式，不漂移。

无需预处理器：现代 CSS 原生的嵌套与自定义属性取代了 Sass/Less/PostCSS，减少一层构建复杂度。样式层因此可以独立成仓库（`~/world/ydncf`）单独演进，由 Flex UI 与渲染器引用。

## 什么时候 Tailwind 是对的答案

| 场景 | Tailwind | 这套方案 |
|---|---|---|
| 静态页面、以像素交付的设计稿、自己拥有标记的团队 | 正解 | 不合适 |
| 服务端驱动的 UI、零构建、白标宿主 | 沉重，且需要预处理器 | 就是为它做的 |

一句话：Tailwind 是画页面的笔，`core.css` 是渲染协议的排版引擎。

## 交叉引用

- **[flex-ui.md](flex-ui.md)**：Flex UI 框架整体，本文是其样式层。
- **[projects/fluxora-architecture.md](projects/fluxora-architecture.md)**：CSS 方案的原出生地，「CSS 策略」一节（变量/嵌套/@layer、trait 组合、无预处理器）。
- 实现仓库：`~/world/ydncf`（独立，CSS 单独演进）；渲染器侧样式表在 `~/world/fluxen`。