---
theme: default
title: 生成式 UI · Generative UI
info: 从「模型吐 token」到「模型给界面」——机制、可靠性、成本与治理
layout: cover
class: text-center
highlighter: shiki
lineNumbers: false
transition: slide-left
mdc: true
colorSchema: light
canvasWidth: 1000
duration: 30min
timer: countdown
---
<div><span class="gu-pill">🌿 内部技术分享 · 生成式 UI</span></div>

# 生成式 UI

### 从「模型吐一个字」到「模型给一个界面」

<div style="margin-top:1.3rem"><span class="gu-credit">分享人：俞波 · 2026</span></div>

<!--
我们都在做 AI 相关的产品，早晚会撞上同一个问题：模型除了回一段文字，能不能直接把界面给出来。

好，我们开始。
-->

---
layout: center
---
# 先看一个你见过的场景 🐣

<div class="gu-grid g2" style="margin-top:0.6rem">
  <div class="gu-card is-bad">
    <h4>以前 · 只能回文字</h4>
    <div style="display:flex;gap:0.7rem;align-items:center;margin-top:0.45rem">
      <div class="gu-shot" style="flex:0 0 12rem"><img src="./images/compare-left-text.jpg" alt="以前：只能回一大段文字" /></div>
      <p class="gu-small" style="margin:0">「帮我对比三种云存储方案」→ 回你<strong>一大段 Markdown</strong>：加粗、项目符号、密密麻麻。要表格？自己复制到 Excel。</p>
    </div>
  </div>
  <div class="gu-card is-accent">
    <h4>现在 · 可以直接给界面</h4>
    <div style="display:flex;gap:0.7rem;align-items:center;margin-top:0.45rem">
      <div class="gu-shot" style="flex:0 0 12rem"><img src="./images/compare-right-ui.jpg" alt="现在：直接给一个能点的界面" /></div>
      <p class="gu-small" style="margin:0">同样的问题 → 直接给你<strong>一个能点的界面</strong>：表格能排序、有图表、有按钮、甚至有表单。</p>
    </div>
  </div>
</div>

<div class="gu-quote" style="margin-top:0.9rem">
从「说给你听」到「做给你用」—— 这就是<strong>生成式 UI</strong> 想解决的问题。
</div>

<!--
我们从大家可能都有过的体验说起。屏幕左右这两张是示意图，不是我们产品的截图。

以前你在 AI 里问一句"帮我对比三种云存储方案"，它回你一大段文字——加粗、项目符号、密密麻麻排一屏。你想要个表格？自己复制到 Excel 里再排一遍。

现在的情况变了：同样一句话，它直接给你一个能点的界面。表格能排序、有图表、有按钮，甚至能填表单。
-->

---
layout: default
---
# 原理：模型只能「写字」，画不了界面 🧩

<div class="gu-flow" style="margin-top:0.15rem">
  <div class="gu-node"><b>输入</b>你的提问<br/><span class="gu-small">一串文本</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node is-accent"><b>唯一出口</b>在词表里挑 token<br/><span class="gu-small">没有别的通道</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node"><b>输出</b>一长串文本<br/><span class="gu-small">含结构也是文本</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node"><b>宿主</b>解析、校验、挂组件<br/><span class="gu-small">这里才第一次有界面</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node is-violet"><b>上屏</b>像素、布局、交互<br/><span class="gu-small">全由你的代码决定</span></div>
</div>

<p class="gu-small" style="margin-top:0.45rem">输出空间 = 词表里的几万个 token，一次一个 —— 它<b>没有</b>「画一个按钮」这种动作，也没有第二个输出通道。</p>

<div style="margin-top:0.55rem">
<table>
<thead><tr><th>界面需要的东西</th><th>模型能给什么</th><th>谁真正把它做出来</th></tr></thead>
<tbody>
<tr><td>像素、颜色、圆角</td><td class="gu-muted">没有这个通道</td><td>浏览器 / 渲染器</td></tr>
<tr><td>布局、尺寸、栅格</td><td>文字里的一句「用表格」</td><td>你的 CSS 与设计系统</td></tr>
<tr><td>点击、排序、提交</td><td class="gu-muted">没有这个通道</td><td>你的组件与状态</td></tr>
<tr><td>真实数据</td><td>JSON 里的一段字段</td><td>你的接口与接口鉴权</td></tr>
</tbody>
</table>
</div>

<div class="gu-quote" style="margin-top:0.6rem">
模型缺的不是能力，是<strong>通道</strong>：它的出口只有词表。所以界面只能<strong>先被写成字</strong>，再由宿主把这串字变成界面 ——
<span class="gu-em">这就是「生成式 UI」唯一可行的那条路。</span>
</div>

<!--
我们先来看一下原理性的一个分析，可能大部分技术的同学都理解 到底 llm 是如何输出的

简单来讲，大模型输出只有一件事：给定上文，从词表里算下一个 token 的概率分布，抽一个，接回去，再算下一个。它的输出空间就是一张词表——几万个 token，一次一个。它没有像素，没有 DOM 节点，没有布局引擎，也没有"点一下"这个动作。所以"让模型直接画个界面"这件事，在原理上就不成立，不是能力不够，是通道没有。

屏幕上那段 JSON、那段 HTML，在模型眼里跟一段散文没有区别，都是字符序列。它能做的只是把"界面该长什么样"写得更像代码一点。

那界面是怎么来的？拆开看就三件事：像素、布局、交互。像素归渲染器，布局归你的 CSS 和设计系统，交互归你的组件和状态。模型一件都碰不到，它最多给出"用哪个组件、填什么参数"。

所以生成式 UI 不是模型学会了画界面，而是我们约定了一串能被程序读懂的字符：模型写结构，宿主把它翻译成组件。这也解释了一个现象：为什么输出越长越容易崩——每一步都是采样，前面飘一个字符，后面全在错误上文里继续写。这就是后面"填表比写方言稳"的根本原因。
-->

---
layout: default
---
# 用人话解释：它到底在干什么

<div class="gu-grid g2">
  <div class="gu-card">
    <h4>传统做法：模型是「解说员」</h4>
    <p>模型只产出文字。文字长什么样，由你的前端代码提前写死：标题、列表、代码块……<br/><br/>所以结构化信息（表格 / 图表 / 表单）只能被「描述」出来，不能被「使用」。</p>
  </div>
  <div class="gu-card is-accent">
    <h4>生成式 UI：模型是「调度员」</h4>
    <p>模型不只是写文字，而是输出一份 <strong>结构化的意图</strong>：用哪个组件、填什么数据、点了按钮做什么。<br/><br/>渲染还是你自己的组件，但「要不要出现、先出现哪块、放什么内容」交给了模型。</p>
  </div>
</div>

<div class="gu-quote" style="margin-top:1.1rem">
一句话：<span class="gu-em">生成式 UI 不是让 AI 帮你画界面，而是把界面的部分决策权交给模型。</span>
</div>

<div class="gu-grid g3" style="margin-top:1rem">
  <div class="gu-card"><h4>它不是什么</h4><p>不是让模型生成 CSS，也不是替代设计师</p></div>
  <div class="gu-card"><h4>它是什么</h4><p>一套「结构化输出 → 你的组件渲染」的约定</p></div>
  <div class="gu-card"><h4>价值在哪</h4><p>把一次性对话变成可看、可点、可复用的界面</p></div>
</div>

<!--
那我们把它说明白。它到底在干什么？

我用一个类比：以前是"说明书加配图"，现在是"乐高加图纸"。

传统做法里，模型是个解说员。它只能产出文字，而文字长什么样——标题、列表、代码块——是我们前端代码提前写死的。所以表格、图表、表单这类结构化信息，只能被描述出来，不能被使用。

生成式 UI 里，模型是个调度员。它输出的不只是文字，而是一份结构化的意图：用哪个组件、填什么数据、点了按钮做什么。渲染仍然是我们自己的组件，但"要不要出现、先出现哪块、放什么内容"，交给了模型。

这里有个关键区分，我想强调一下：模型决定的是"用哪个组件、填什么内容"，不是"组件长什么样"。所以设计系统的活一点没少，反而更重了——因为组件得能承接各种不确定的输入。

我自己最大的担心其实不在技术，在产品。同一个功能，今天给卡片、明天给表格，用户会困惑。所以"什么情况下允许它变"，得提前定好规矩。
-->

---
layout: default
---
# ChatGPT 现在用的是什么？

<div class="gu-grid g2">
  <div class="gu-card is-accent">
    <h4>公开产品层</h4>
    <p>ChatGPT 的 <strong>Intelligent UI</strong> 可以在对话里直接渲染表单、图表、地图和卡片，交互可以先在界面本地完成。</p>
    <p class="gu-small">OpenAI 有产品层说明；内部完整实现没有公开成一份架构规范。</p>
  </div>
  <div class="gu-card">
    <h4>第三方逆向观察</h4>
    <p>OpenUI 在 2026 年 10 月对 ChatGPT Web 做了逆向分析：模型写 <span class="gu-mono">DIL</span>，服务端编译成 JavaScript + JSON，客户端沙盒运行时执行，再由 ChatGPT 原生组件渲染。</p>
    <p class="gu-small gu-muted">这是第三方研究，不是 OpenAI 发布的完整内部架构文档。</p>
  </div>
</div>

<div class="gu-flow" style="margin-top:0.8rem">
  <div class="gu-node is-accent"><b>模型</b><br/><span class="gu-mono">DIL</span><br/><span class="gu-small">Markdown · JSX-like · JS</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node"><b>服务端</b><br/>编译、修复、校验<br/><span class="gu-small">JavaScript + JSON</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node"><b>客户端</b><br/>sandbox runtime<br/><span class="gu-small">状态、diff、事件</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node is-violet"><b>宿主渲染器</b><br/>ChatGPT 原生组件<br/><span class="gu-small">AppBlock 是 iframe 逃生舱</span></div>
</div>

<div class="gu-quote" style="margin-top:0.8rem">
目前最稳妥的表述：<strong>ChatGPT Intelligent UI 主要是一条宿主内置的 DIL + sandbox runtime + native renderer 链路。</strong><br/>
它和 MCP Apps 都能在对话里出现界面，但两者不是同一个协议，也不能互相代称。
</div>

<!--
这里先回答一个最容易说错的问题：ChatGPT 现在到底用什么做生成式 UI？

能确认的产品事实是，ChatGPT 有一类叫 Intelligent UI 的能力：回答里可以出现表单、图表、地图和卡片，用户可以直接操作。

实现细节要分层说。OpenAI 没有公开一份完整的内部架构规范；我们今天引用的是 OpenUI 团队 2026 年 10 月的第三方逆向分析。它观察到的链路是：模型写 DIL，DIL 混合 Markdown、JSX 风格标签和 JavaScript；服务端把半成品编译成 JavaScript 程序和 JSON 数据；客户端在隔离的 sandbox runtime 里执行；最后由 ChatGPT 自己的原生组件渲染。

这里的关键不是把逆向结果当官方源码，而是把边界说准确：这是公开观察得到的研究结论，仍然不是 OpenAI 对全部内部实现的承诺。文章还观察到，滑块、勾选框这类交互可以在 runtime 内完成，不必再次调用模型；遇到原生组件不够用的场景，ChatGPT 还有 AppBlock 这样的 iframe 路径。

所以后面看到 ChatGPT 时，我会用“Intelligent UI / DIL”这个名字，不再把它笼统写成 ChatGPT Apps 或 MCP Apps。

1. DSL 是什么？
DSL = Domain-Specific Language，中文叫领域特定语言。

它不是为了做所有事情而设计的通用编程语言，而是针对某个特定领域设计的语言。

比如：
SQL：描述数据库操作
SELECT name FROM users WHERE age > 18;


你描述想查询什么数据，而不需要手写数据库底层执行过程。


CSS：描述界面样式
.button {
  color: white;
  background: green;
}


专门描述元素的外观。


正则表达式：描述文本匹配规则
^[a-zA-Z]+$


专门描述字符串匹配模式。


它们都是 DSL 的典型例子。

与之相对，TypeScript、Python、Java 等通用编程语言可以用于开发大量不同类型的软件。
2. DIL 是什么？
在我们当前讨论的 ChatGPT 界面中，DIL 可以理解为一种用于描述和渲染 UI 的结构化语言。

例如，下面是一个简化的界面描述：
<col gap={3}>
  <title>销售数据</title>
  <Chart content={chartData} />
  <button onClick={refreshData}>
    刷新数据
  </button>
</col>


它描述了三个东西：
1. 结构：纵向布局、标题、图表、按钮。
2. 数据：图表需要展示的数据。
3. 交互：点击按钮后执行刷新操作。
渲染系统读取这些描述，再将它们变成用户真正看到的界面。

注意：这里的代码是简化示例，用于解释概念，不代表 ChatGPT 内部实现的完整代码。
3. DIL 和 DSL 到底有什么区别？
对比	DSL	DIL（这里的界面格式）
本质	一类语言的设计理念	特定的 UI 描述格式
解决什么问题	某个领域的专门问题	描述内容、布局和交互界面
语法是否固定	不固定，取决于具体 DSL	有特定的语法和组件规则
能否描述交互	取决于 DSL 的设计	可以描述受支持的交互
是否能直接显示 UI	取决于是否有对应执行器或渲染器	由配套的渲染系统处理
-->

---
layout: default
---
# 四级光谱：谁说了算

| 级别 | 谁决定长什么样 | 模型提供什么 | 你什么时候见过它 |
| --- | --- | --- | --- |
| **L0** 纯文本 | 你的前端写死 | Markdown 文字 | 最早的 ChatGPT |
| **L1** 受控组件 | **你写组件**，模型只选和填参数 | 「用天气卡片 + 温度 22°C」 | ChatGPT Intelligent UI 的原生卡片；Vercel AI SDK 演示 |
| **L2** 声明式 | 你给组件清单，**模型自己拼装** | 一段结构化 UI 描述 | Google A2UI、OpenUI Lang、Shadcn 生态的实验项目 |
| **L3** 开放式 | **模型自由生成** 或第三方预制 | 完整 HTML/JS，或预制好的 UI 资产 | Claude Artifacts（生成小应用）、v0；ChatGPT 的 AppBlock iframe |

<div class="gu-quote" style="margin-top:1.1rem">
重要：这不是「选一个框架」，而是<strong>每个功能各自选一级</strong>。同一个产品里 L1 和 L3 通常共存 —— 关键指标放 L1，创意展示放 L3。
</div>

<!--
接下来这页，是我认为最该记住的框架。它把做法分成四级，从我们全控到模型自由。

L0 纯文本，前端写死，模型只回文字，最早的 ChatGPT 就是这样。
L1 受控组件，我们写组件，模型只负责选哪个、填什么参数。你们平时在对话里看到的天气卡、商品卡，可以把它理解成这一类；ChatGPT Intelligent UI 的实现细节更复杂，公开逆向观察还包括 DIL 和客户端 runtime。
L2 声明式，我们给一份组件清单，模型自己拼装结构，比如 OpenUI（Thesys 家的生成式 UI 语言）、Google 的 A2UI（声明式界面格式）。
L3 开放式，模型自由生成完整网页，或者直接用第三方预制好的界面。

但真正有用的是这一句：这不是选一个框架的问题，而是每个功能各自选一级。

我把这个框架套到我们自己身上说一下。我们现在的指标卡、状态标签这类，就是 L1；如果哪天要做"让用户自己描述想要的报表"，那是 L2；而"生成一张临时看板"这种一次性需求，才可能用到 L3。

我还听过一个反面案例：有团队一上来全押 L3，结果同一个问题每次给不同的界面，用户投诉说"你们的产品每天都不一样"。所以 L3 的代价不是技术，是体验的一致性。

我的立场是：能 L1 就不要 L2，能 L2 就不要 L3。每往上一级，我们就多承担一层不确定性。
-->

---
layout: default
---
# 对比三种生成式 UI 形态

| | **ChatGPT Intelligent UI** | **OpenUI Lang** | **json-render** |
| --- | --- | --- | --- |
| **谁做的** | OpenAI 产品能力（实现细节参考第三方逆向） | Thesys（开源 · MIT） | Vercel Labs（Apache-2.0） |
| **属于哪级** | L1 + L3 | **L2** | **L2** |
| **模型输出什么** | **DIL**：Markdown + JSX-like 标签 + JavaScript | 紧凑的<strong>行式语言</strong> | 流式 <strong>JSONL 补丁</strong> |
| **界面从哪来** | ChatGPT<strong>原生组件目录</strong>；AppBlock 走 iframe 逃生舱 | 前端把语言解析成<strong>你的组件</strong> | 按组件目录把补丁应用成组件 |
| **运行方式** | 服务端编译 → sandbox runtime → 原生 renderer | 客户端解析并渲染 | 客户端把补丁应用成组件 |
| **跨端能力** | ChatGPT 宿主；移动端实现未被该逆向研究验证 | Web · 移动 · 邮件 | Web · 移动 · PDF · 邮件 · 视频 · 终端 · 3D |
| **实测对比** | — | **1x tokens · 4.9s** | 3x tokens · 14.2s |
| **一句话** | 生态最大、宿主协议最完整 | 最省 token、最快 | 复用 JSON 生态、端覆盖最广 |

<div class="gu-quote" style="margin-top:0.9rem">
三者其实是<strong>同一问题的三种编码方式</strong>：都要解决「模型怎么描述界面、宿主怎么安全渲染」。
但 <span class="gu-mono">MCP Apps</span> 不在这张表里：它是<strong>把完整 Web App 交付给宿主</strong>的集成机制，不是另一种 DIL / JSON 载荷格式。
</div>

<div class="gu-small" style="margin-top:0.6rem">补充：Google A2UI、Anthropic Claude Artifacts 形态相近，本次不展开。ChatGPT 细节依据 OpenUI 第三方逆向分析。</div>

<!--
市面上的方案很多，这页先放三种可以直接比较的生成式 UI 形态。A2UI、Claude Artifacts 和 MCP Apps 会在后面单独放到协议层里讲。

ChatGPT Intelligent UI：公开逆向观察到的是 DIL。模型写 Markdown、JSX 风格标签和 JavaScript，服务端编译成 JavaScript + JSON，客户端 sandbox runtime 执行，最后由 ChatGPT 原生组件渲染。这里要特别标注：这是 OpenUI 的第三方逆向分析，不是 OpenAI 发布的完整内部架构。
OpenUI Lang，Thesys 开源的：模型写的是一门紧凑的行式语言，前端把语言解析成你自己的组件。
json-render，Vercel Labs 的：模型输出的是流式 JSON 补丁，按你的组件目录打成组件。

这里有个页面上没写的事实值得知道：json-render 是 Vercel Labs 的实验项目，还在快速变化；ChatGPT Intelligent UI 是面向用户的产品能力。两者的成熟度和可观察性不是一个阶段。

表格里那个"1 倍 token、4.9 秒"和"3 倍、14.2 秒"，来源是 OpenUI 官方 benchmark（基准测试），不是我自己测的，引用一下，不必当真理。ChatGPT 的 DIL 细节则来自第三方逆向分析，不能和官方 benchmark 混为一谈。

但三家其实是同一件事的三种编码方式：都靠组件目录加流式解析，区别只在模型写什么格式，以及能渲染到哪些端。
-->

---
layout: default
---
# MCP Apps：把一个 Web App 接进对话

<div class="gu-grid g2">
  <div class="gu-card is-accent">
    <h4>它解决什么问题？</h4>
    <p>普通 MCP 工具返回文字、图片或结构化数据；MCP Apps 让工具<strong>顺带提供一个可交互的 HTML 应用</strong>，直接显示在对话里。</p>
    <p class="gu-small">适合复杂数据探索、配置表单、实时监控、多步骤审核和 PDF / 3D 等富媒体查看。</p>
  </div>
  <div class="gu-card">
    <h4>它不等于什么？</h4>
    <p>MCP Apps 不是 DIL，也不是“让模型临时写一段 UI 语言”。它是<strong>应用交付与宿主集成机制</strong>：前端应用可以由 React、Vue、Svelte 或原生 JavaScript 开发。</p>
    <p class="gu-small gu-muted">宿主支持会变化，是否支持要看各客户端的官方支持矩阵。</p>
  </div>
</div>

<div class="gu-flow" style="margin-top:0.8rem">
  <div class="gu-node is-accent"><b>MCP Server</b><br/>工具 + 业务逻辑<br/><span class="gu-small">声明 <span class="gu-mono">ui://</span> 资源</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node"><b>Host</b><br/>拉取 HTML / JS / CSS<br/><span class="gu-small">按需预加载资源</span></div>
  <div class="gu-arrow">→</div>
  <div class="gu-node"><b>Sandbox iframe</b><br/>隔离运行应用<br/><span class="gu-small">CSP 与权限由宿主控制</span></div>
  <div class="gu-arrow">↔</div>
  <div class="gu-node is-violet"><b>App Bridge</b><br/>JSON-RPC + postMessage<br/><span class="gu-small">调用工具、收数据、发事件</span></div>
</div>

<div class="gu-quote" style="margin-top:0.8rem">
例子：用户说“分析最近一个月订单”，MCP Server 查库，MCP App 在对话里展示可筛选的图表和表格；用户点日期或指标时，前端可以再次调用工具拿新数据。
</div>

<!--
上一页对比了三种生成式 UI 形态，这里再补充 MCP Apps 这种应用接入方式。它和前面讲的 ChatGPT Intelligent UI 要分开。

MCP Apps 的一句话定义是：让 MCP 工具不只返回文字和 JSON，还能在对话里打开一个真正可交互的 Web App。官方文档描述的基本流程是：工具描述里声明一个 ui:// resource，宿主从 MCP Server 拉取 HTML / JavaScript / CSS，在沙盒 iframe 里运行，然后通过 JSON-RPC 和 postMessage 与宿主通信。

它适合的场景是复杂数据探索、选项很多的配置表单、实时监控、多步骤审核，以及 PDF、3D 这类富媒体。用户不需要跳到另一个网页，应用还能通过现有的 MCP 能力继续拿数据或触发动作。

这也解释了它和 DIL 的差别。DIL 是宿主内置的界面描述与运行时链路；MCP Apps 是把一个完整 Web 应用接进宿主的交付机制。MCP App 的前端可以用 React，也可以不用框架。它的安全边界来自宿主控制的 sandbox、CSP、权限和通信桥。

支持矩阵要单独看，不能因为某个宿主支持 MCP Apps，就推断 ChatGPT 的 Intelligent UI 就是 MCP Apps。
-->

---
layout: two-cols
---
# 案例 ①：一句话生成行程界面

<div class="gu-small" style="margin-bottom:0.4rem">手机录屏 · 一个第三方行程规划 App（对话式界面）</div>

<div class="gu-card is-accent" style="margin-bottom:0.5rem">
<h4>用户只发了一句</h4>
<p class="gu-mono">「京都第一天去哪？」</p>
</div>

<div class="gu-card" style="margin-bottom:0.5rem">
<h4>返回的不是一段文字</h4>
<ul>
  <li><strong>地图</strong>：站点编号、路线连线、可展开</li>
  <li><strong>结构化行程</strong>：含时间、地点与说明</li>
  <li><strong>可点按钮</strong>：Add 4 / Not Now</li>
</ul>
</div>

<div class="gu-card is-violet">
<h4>它演示的模式（重点）</h4>
<ul>
  <li>界面<strong>不是模型现画的</strong>：地图、卡片都是 App 里早就写好的组件</li>
  <li>模型只做三件事：<strong>选哪个组件、填什么参数、什么时候出现</strong></li>
  <li>点按钮 → <strong>直接写进 App 的数据</strong>，不回到模型 → 快、稳、可审计</li>
</ul>
</div>

::right::

<div class="gu-phone">
  <div class="gu-phone-frame">
    <img src="./videos/kyoto-demo.jpg" alt="kyoto demo" />
    <video
      src="./videos/kyoto-demo.mp4"
      poster="./videos/kyoto-demo.jpg"
      autoplay
      loop
      muted
      playsinline
    ></video>
  </div>
</div>

<!--
接下来两页是真实产品的录屏，我特意挑了两个不同形态的。

第一个是手机录屏，一个第三方行程规划 App。用户只发了一句，京都第一天去哪。

播之前我先抛个问题，你们带着看：这个界面，是模型现画的，还是本来就有的？

好，答案揭晓：界面不是模型现画的。地图和卡片，都是这个 App 里早就写好的组件。模型只做了三件事，选哪个组件、填什么参数、什么时候出现。

还有一个更重要的细节：那三个按钮点下去之后，是直接写进了这个 App 自己的行程数据，完全没有再问模型。所以下次打开还在。

另外注意，用户从头到尾只发了一句话，没有填任何表单，说话即操作这条路，在这个场景里是成立的。

说明一下，这是一段第三方产品的录屏，我们只借它说明模式，不做产品评价。
-->

---
layout: two-cols
---
# 案例 ②：OpenUI 做旧金山一日游

<div class="gu-small" style="margin-bottom:0.4rem">手机录屏 · 开源项目 OpenUI（声明式语言 · L2）</div>

<div class="gu-card is-accent" style="margin-bottom:0.5rem">
<h4>同样是一句话</h4>
<p class="gu-mono">"Plan a sightseeing route in SF for a day"</p>
</div>

<div class="gu-card" style="margin-bottom:0.5rem">
<h4>它给出了什么</h4>
<ul>
  <li><strong>地图</strong>：2 个站点、编号图钉、虚线路线</li>
  <li><strong>图片轮播</strong>：3 张实景图，可横向滑动</li>
  <li><strong>动作</strong>：Expand 展开地图、点击查看详情</li>
</ul>
</div>

<div class="gu-card is-violet">
<h4>为什么值得注意</h4>
<ul>
  <li>这里模型写的是一门<strong>紧凑的行式语言</strong>，浏览器边收边解析</li>
  <li>能看到「<strong>文字先流、组件随后补上</strong>」—— 加载中的点点就是正在生成（视频第 4 秒）</li>
</ul>
</div>

::right::

<div class="gu-phone">
  <div class="gu-phone-frame">
    <img src="./videos/openui-demo.jpg" alt="openui demo" />
    <video
      src="./videos/openui-demo.mp4"
      poster="./videos/openui-demo.jpg"
      autoplay
      loop
      muted
      playsinline
    ></video>
  </div>
</div>

<!--
第二个案例是 OpenUI，一个开源项目，录屏顶部就写着它的名字。

同样是一句话，帮我在旧金山安排一天的观光路线。

放的时候请大家盯住第四秒左右。注意看，文字先一行行流出来，界面还在转圈。这就是流式。

这件事的意义可能比看起来大：用户能不能看见它在干活，直接影响他会不会狂点刷新。我们做过埋点，加载三秒和加载十五秒，用户行为完全不一样。所以流式不是炫技，是留存问题。

技术上它为什么能这么轻？因为模型写的是一段结构化文本，不是代码。浏览器不需要执行任何模型给的东西，安全性天然就高。

两个案例看完了，接下来这一段讲它背后的机制，也就是为什么有的方案稳、有的不稳。
-->

---
layout: default
---

# 案例 ③：应用在 HowOne 上的项目

<div class="gu-small" style="margin-bottom:0.5rem">同一件事，两种做法的对比</div>

<div class="gu-grid g2">
  <div>
    <div class="gu-shot is-panel"><img src="./images/tessera-openui.png" alt="做法 A" /></div>
    <div class="gu-shot-cap"><span class="gu-pill">做法 A</span> 只给了<strong>一张表</strong>（下面还有两段文字：要点、范围与假设）。</div>
  </div>
  <div>
    <div class="gu-shot is-panel"><img src="./images/tessera-compare.png" alt="做法 B" /></div>
    <div class="gu-shot-cap"><span class="gu-pill">做法 B</span> 给的是 <strong>环形图 + 带排名和占比的表</strong>，末尾还有一段「口径说明」。</div>
  </div>
</div>

<div class="gu-small" style="margin-top:0.45rem">整张界面截图：左边表结构浏览、右边 AI 面板。同一份数据、同一句提问</div>

<div class="gu-quote" style="margin-top:0.85rem">
同一份数据、同一个问题，两种架构给用户的东西不一样 —— 差别不在界面好不好看，而在<strong>谁决定界面、谁拥有数据、点击之后去哪</strong>。
</div>

<!--
这一页是我今天最想给大家看的一幕：同一份数据、同一句提问，两种做法给出的东西完全不一样。

左边做法 A 只给了一张表，后面跟两段文字。右边做法 B 给的是环形图、带排名和占比的表，末尾还多了一段口径说明。

数据是一模一样的，185 个用户、7 种注册方式，一条不差。但右边这版，运营同学扫一眼就知道：总量是多少、哪种方式占大头、尾部那几种有多小。左边那版，得自己一行一行看，还得自己在脑子里算占比。

所以这里的关键词是可读性。后台管理这类场景，用户不是来研究数据的，是来看结论的。同一份数据，能不能一眼看懂，决定了这套东西有没有人愿意用。

还有一件容易被误解的事：右边那个环形图和那张表，不是模型画的图。它做的是选择"用环形图 + 表格"这两个组件、把几个数字填进去；图表的样式、坐标轴、颜色，还是我们自己的代码。所以这不是模型学会了画图，而是它在我们给的组件里做选择。

模型只决定展示什么，怎么展示还是我们的组件说了算。同一个需求能给用户看到什么，取决于我们允许模型用哪些组件。

这一页想说明的就是这件事：数据没变、模型没变，变的只是我们给它的组件——运营同学看的界面，就这样从一张表，变成了能一眼读懂的结论。
-->

---
layout: section
---
# ✨ 02 · 机制：它是怎么跑起来的

<div class="gu-muted" style="margin-top:0.4rem">三条路径 · 为什么有的稳有的不稳 · 流式</div>

<!--
到这里，是什么、长什么样，都讲完了。

接下来这一段是最技术的部分：它到底怎么跑起来的，以及为什么有的方案稳、有的不稳。

我会尽量讲人话，但可能还是会有点快，听不懂也没关系。这一段你只需要带走两个结论：第一，模型输出什么格式，决定了可靠性；第二，生成归生成，执行归执行。其余细节听完就忘也没事。
-->

---
layout: default
---
# 模型输出怎么变成界面：三条路

<div class="gu-grid g3">
  <div class="gu-card">
    <h4>A · 让模型「填表」</h4>
    <p class="gu-small">调用一个预先定义好的工具，参数被结构模板约束</p>
    <div class="gu-mono" style="margin-top:0.35rem">render_ui({<br/>&nbsp;&nbsp;nodes: [ … ]<br/>})</div>
    <p class="gu-small" style="margin-top:0.35rem">→ 校验 → 渲染你的组件<br/><span class="gu-pill ok">最稳</span></p>
  </div>
  <div class="gu-card">
    <h4>B · 让模型「写小程序」</h4>
    <p class="gu-small">模型写一段行式描述语言，前端边收边解析</p>
    <div class="gu-mono" style="margin-top:0.35rem">root = Stack("md", [c1])<br/>c1 = Card("标题", "正文")</div>
    <p class="gu-small" style="margin-top:0.35rem">→ 增量解析 → 渲染<br/><span class="gu-pill warn">看模型水平</span></p>
  </div>
  <div class="gu-card">
    <h4>C · 让模型「写网页」</h4>
    <p class="gu-small">模型直接吐 HTML / JS，塞进沙箱跑</p>
    <div class="gu-mono" style="margin-top:0.35rem">&lt;div class="card"&gt;…&lt;/div&gt;</div>
    <p class="gu-small" style="margin-top:0.35rem">→ 沙箱 iframe<br/><span class="gu-pill bad">最自由、最难控</span></p>
  </div>
</div>

<div class="gu-quote" style="margin-top:1.1rem">
三条路的可靠性<strong>差了整整一个数量级</strong>。原因不在模型聪明不聪明，而在下一页要讲的那件事。
</div>

<!--
模型输出怎么变成界面？有三条路。

第一条，让它填表。调用一个预先定义好的工具，参数被结构模板约束。这是最稳的。
第二条，让它写方言。写一段行式描述语言，前端边收边解析。可靠性看模型水平。
第三条，让它写网页。直接吐 HTML 和 JavaScript，塞进沙箱里跑。最自由，也最难控。

用一个更直白的说法：填表、写方言、写网页。

选哪条，其实不看技术炫不炫，看我们要不要为确定性付钱。要确定性就选第一条；要一次性的惊艳效果，才考虑第三条。

举个我们自己的例子：如果做配置一个告警规则，那一定是第一条；如果做生成一张临时给老板看的图，可以试试第三条。

我的倾向很明确：我们第一批只考虑第一条。另外两条留到有明确需求时再说。

三条路的可靠性差了整整一个数量级，差别为什么这么大？下一页我把它放到整张流程图里看。
-->

---
layout: section
---
# 🧁 03 · 怎么接进现有产品

<div class="gu-muted" style="margin-top:0.4rem">组件目录的 token 成本 · 提示词里的坑</div>

<!--
原理讲完了，接下来讲落地。

接下来重点看两件事：组件目录要额外花多少 token，以及自定义提示词时怎样保住输出契约。
-->

---
layout: default
---
# 接入生成式 UI，要多花多少 token？

<div class="gu-small" style="margin-bottom:0.5rem">基线 = 一个默认的 AI SDK 项目（没写 system prompt）= <strong>0 token</strong>；下表都是「额外要多花的」</div>

| 接法 | 注入的组件目录 | 体积 | ≈ tokens |
| --- | --- | --- | --- |
| 默认 AI SDK 项目 | 没有 system prompt | 0 | **0** |
| 接 OpenUI · 只接语法 | 0 个组件，只有语法规则 | 2.9 KB | **0.6k** |
| 接 OpenUI · 全量 shadcn/ui | 61 个组件定义 | 23.2 KB | **6.4k** |
| 我们 · 整本目录都给 | **67 个契约**（60 个 UI + 7 个语义/布局） | 34.4 KB | **7.8k** |
| 我们 · 目录按需给 | 只注入这一轮用得到的组件 | 13.3 KB | **3.0k** |

<div class="gu-small" style="margin:0.7rem 0 0.35rem">「契约」= 一个组件的 props + slots 声明。同一模型 · 同一 prompt · 同一批组件，只换了<strong>目录</strong>和<strong>写法</strong></div>

<div class="gu-grid g2">
  <div class="gu-card is-bad">
    <h4>目录全给（67）· 让模型手写语言</h4>
    <div style="text-align:center;padding:0.1rem 0"><b style="font-size:1.5rem;color:var(--gu-bad)">0/2</b><div class="gu-small">失败</div></div>
    <p class="gu-small">模型不是胡说，是把参数个数写错一个，整份被拒 —— 格式约束比内容能力更早成为瓶颈。</p>
  </div>
  <div class="gu-card is-accent">
    <h4>目录全给 · 模型只填表</h4>
    <div style="text-align:center;padding:0.1rem 0"><b style="font-size:1.5rem;color:var(--gu-mint)">1/1</b><div class="gu-small">首次即通过</div></div>
    <p class="gu-small">结构由工具 schema 约束，一次输出 37 条语句，直接通过校验并渲染。</p>
  </div>
</div>

<!--
先回答一个大家一定会问的问题：接入生成式 UI，到底要多花多少 token？

先说两个词，不然表格看不懂。

第一个词是「契约」。你可以把它理解成一个组件的说明书：这个组件叫什么、有哪些参数、参数是什么类型、哪些必填、能放什么子元素。模型只能从这份说明书里选组件、填参数。我们的目录一共六十七个契约：六十个是 UI 组件，也就是 shadcn/ui（一套开源 React 组件库，我们前端用的就是它）那一层；另外七个是语义和布局契约，比如画图表的、指标卡的、列表的，还有布局根。

第二个词是「目录给多少」。全给还是按需给，是我们自己能决定的。

好，看表。第一行是基线：一个默认的 AI SDK 项目（AI SDK 是 Vercel 那套接模型的开发库，国内很多团队在用），你不写 system prompt（系统提示词，就是每次请求都要捎带上的那段设定），这块成本就是零。下面四行全部是「额外要多花的」。

第二行，接 OpenUI 但一个组件都不接，只要它那套语法规则，两千九百个字符、六百二十个 token。所以接入本身几乎不花钱。

第三行是关键数字，也是很多人真正想问的：把 shadcn/ui 的全量组件库写成 OpenUI 的定义，六十个组件加一个布局根，二十三 KB、六千四百 token，平均每个组件九十五个 token。

第四行是我们自己：把整本目录六十七个契约全给模型，三十四点四 KB、七千八百 token。

第五行是目录按需给：只把这一轮真正用得到的组件注进去，十三点三 KB、三千 token。这里要澄清一句，我们的 Host 每一轮都是按需拼目录的，固定先给两个基础的（文本和布局根），再由应用指定还需要哪些，上限是一百二十八个。OpenUI 那边没有这个机制，他们是全量注入——自己的 playground 一次就给八十二个组件。

那「能不能把六十七个全给」？能，就是上面第四行，七千八百 token，不算贵。但下面这三张卡要连着看：给全不是问题，让模型拿全量目录去手写一门语言才是问题。

所以把这几行连起来读：接入生成式 UI 的成本几乎全在组件目录上，骨架六百，目录六千到八千。

这里还有一个特别值得说的发现：同一份六十七个契约，如果我们改用 OpenUI 那种定义写法写一遍，提示词是一万七千六百 token，比我们的文本签名贵一倍多。也就是说成本主要不取决于你有多少组件，取决于你用哪种格式把组件写给模型看。

然后看下面这三张卡，这是今天最有说服力的数据。同一模型、同一 prompt、同一批组件，我们真跑过三组。

整本目录都给，两次都失败，零比二。失败的原因很有意思：模型不是胡说，是把参数个数写错了一个，整份被拒。说明格式约束比内容能力更早成为瓶颈。

只给十八个、再给一个手写示例，成功率上来了，但时败时成，不稳定。题目是改小了，可「让模型写一整门语言」这件事本身还是太重。

换成工具通道，目录只留一份四 KB 的摘要，一次就通过了，而且一次输出三十七条语句，直接过校验并渲染。

所以结论是：可靠性瓶颈不在协议本身，在「模型要写多少字」。把目录从七千八压到三千、把「写语言」换成「填表」，同一句需求就从零比二变成一比一。

最后交个底：我们跑出「一比一」的那次，工具通道用的是精简目录，不是全量。「工具通道 + 全量六十七个契约」这个组合我们还没实测过——这正好是一个可以直接补的实验，benchmark 里有现成的全量目录入口。谁有兴趣，我们可以下周一起跑一遍。

这张表的每个数字都能复现，脚本和口径都在我们仓库的笔记里，谁想核实我都可以现场跑。
-->

---
layout: default
---
# 一个必须知道的坑：提示词是替换不是追加

<div class="gu-small" style="margin-bottom:0.5rem">生成逻辑里就一行：<span class="gu-mono">先放你的开场白，没有才用默认的</span> —— 你写了什么，默认那句就没了</div>

<div class="gu-grid g2">
  <div class="gu-card is-bad">
    <h4>❌ 直接把产品人设塞进去</h4>
    <div class="gu-wire">你是一个金融助手，回答要专业严谨。<br/><br/><span class="g-del">（默认那句“整条回复必须是 UI 代码、不要 markdown”被顶掉了）</span><br/><br/>## Syntax Rules<br/>1. Each statement is on its own line …</div>
    <p style="margin-top:0.4rem">结果：模型不知道「只能输出代码」，先写一段解释再写代码 → 前端丢弃非代码部分 → <strong>界面空白或残缺</strong>。</p>
  </div>
  <div class="gu-card is-accent">
    <h4>✅ 把「人设」和「输出契约」写在一起</h4>
    <div class="gu-wire">你是一个金融助手。<span class="g-add">你的全部回复必须是 UI 代码：不要 markdown、不要解释、不要代码围栏。</span><br/><br/>## Syntax Rules<br/>1. Each statement is on its own line …<br/>## Component Signatures<br/>Stack(gap: "sm" | "md" | "lg", children: any[])<br/>Card(title: string, body?: string)<br/>…</div>
    <p style="margin-top:0.4rem">再补一句「<strong>只是闲聊时用文本回答，不要输出代码</strong>」，否则用户说「你好」也会硬生成一个界面。</p>
  </div>
</div>

<!--
这里有个必须知道的坑，我们踩过。

生成逻辑里就一行：先放你写的开场白，没有才用默认的。也就是说，你写了什么，默认那句就没了。

如果你直接把"你是一个金融助手，回答要专业严谨"塞进去，会发生什么？默认那句"整条回复必须是 UI 代码、不要 markdown"被顶掉了。模型不知道只能输出代码，于是先写一段解释再写代码；前端把非代码部分丢掉，界面就空白或者残缺。

这个坑最难的地方在于，它不报错。我们一开始查了前端、查了网络请求，最后才定位到是开场白的问题。所以接这类东西，第一件事是把输出契约写死并固定住，别把它和人设混在一起写。

再补一个体验上的坑：不加"闲聊别出界面"这句，用户说一声你好，它也会给你生成一个界面。第一次演示极容易在这里翻车。
-->

---
layout: default
---
# 🚀 04 · 未来发展方向

<div class="gu-small" style="margin-bottom:0.6rem">公开资料的共同信号：竞争重点从「能不能生成 UI」转向「能不能稳定交付 UI」</div>

<div class="gu-grid g4">
  <div class="gu-card is-accent">
    <h4>① 协议分层</h4>
    <p><span class="gu-mono">AG-UI</span> 负责 agent ↔ 前端的事件流；<span class="gu-mono">A2UI</span> 负责声明式 UI 载荷；<span class="gu-mono">MCP Apps</span> 负责把完整 Web App 交付给宿主。</p>
    <p class="gu-small gu-muted">不要把三者当成竞品，也不要把它们混成一个协议。</p>
  </div>
  <div class="gu-card is-accent">
    <h4>② 跨端渲染</h4>
    <p>A2UI 当前生产版是 <strong>v0.9.1</strong>，v1.0 仍是 candidate；同一份声明式 UI 由 Web、Flutter、原生客户端用自己的组件渲染。</p>
    <p class="gu-small gu-muted">方向：catalog、renderer、conformance 会比单一框架更重要。</p>
  </div>
  <div class="gu-card is-accent">
    <h4>③ 安全默认</h4>
    <p>MCP Apps 采用 <span class="gu-mono">ui://</span> 资源、sandbox iframe、CSP、权限和可审计的 JSON-RPC / <span class="gu-mono">postMessage</span>；UI 不可用时保留文本 fallback。</p>
    <p class="gu-small gu-muted">复杂交互可以外接，但边界、权限和回退必须先设计。</p>
  </div>
  <div class="gu-card">
    <h4>④ 我们下一步</h4>
    <p>默认继续走自己的<strong>受控 catalog + runtime</strong>；只有需要完整状态、多步骤流程或富媒体时，才评估 MCP Apps。</p>
    <p class="gu-small gu-muted">先把成功率、token、延迟、回退和审计做成持续评测。</p>
  </div>
</div>

<div class="gu-quote" style="margin-top:1rem">
未来 6–12 个月最值得押注的不是“更自由地生成页面”，而是：<span class="gu-em">更稳定的协议边界、更广的渲染目标、更可审计的交互。</span>
</div>

<div class="gu-small gu-muted" style="margin-top:0.7rem">依据：AG-UI 官方文档 · A2UI 官方规格（v0.9.1 current / v1.0 candidate）· MCP Apps 官方文档与 SEP-1865 介绍</div>

<!--
最后一部分我压成一页，只保留能指导我们决策的结论。

第一，协议开始分层：AG-UI 是 agent 和前端之间的事件流，A2UI 是声明式 UI 载荷，MCP Apps 是完整 Web App 的交付机制。它们互补，不是三选一。

第二，跨端渲染会变得更重要。A2UI 官方现在把 v0.9.1 标成 current production release，v1.0 标成 candidate；它的核心价值不是某个组件库，而是同一份声明式描述交给不同客户端，用各自的原生组件渲染。

第三，安全会成为默认门槛。MCP Apps 的公开设计已经把 ui:// 资源、sandbox iframe、CSP、权限、可审计的 JSON-RPC / postMessage 和文本 fallback 写进基本机制。复杂交互可以外接，但权限、审计和回退不能最后再补。

第四，落到我们自己：默认继续用受控 catalog + runtime。只有完整状态、多步骤流程或富媒体确实需要时，再评估 MCP Apps。下一阶段要把成功率、token、延迟、回退和审计做成持续评测。

所以我的判断不是“模型会越来越自由”，而是“协议边界会越来越清楚，渲染目标会越来越多，交互会越来越可审计”。
-->

---
layout: center
---
# 🎀 Q &amp; A

<div class="gu-grid g3" style="margin-top:1rem">
  <div class="gu-card">
    <h4>今天的判断</h4>
    <p>默认走受控 catalog + runtime；复杂状态、多步骤流程、富媒体，再评估 MCP Apps。协议分层，不做名词混用。</p>
  </div>
  <div class="gu-card">
    <h4>想讨论的问题</h4>
    <p>哪些场景值得外接完整 App？目录和 renderer 谁来维护？成功率、token、延迟、回退和审计怎么进 CI？</p>
  </div>
  <div class="gu-card">
    <h4>资料入口</h4>
    <p>OpenUI ChatGPT 逆向分析 · AG-UI 官方文档 · A2UI 官方规格 · MCP Apps 官方文档 / SEP-1865</p>
  </div>
</div>

<div class="gu-quote" style="margin-top:1rem">谢谢 · 欢迎提问</div>

<!--
我讲完了，剩下时间咱们一起聊聊。

我先抛三个问题，估计大家关心的也是这几个。

第一，哪些场景值得从受控 catalog 升级到一个完整的 MCP App？
第二，目录、renderer、协议版本和回退路径，长期谁来维护？
第三，成功率、token、延迟、审计和用户是否真的完成任务，怎么放进同一套评测？

这三个问题比“选哪个框架”更早需要想清楚。

如果大家想问别的，我们直接聊。谢谢。
-->
