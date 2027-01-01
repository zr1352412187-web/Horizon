---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 49 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁工具](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面版关闭训练与分析后仍上传本地代码](#item-tech-news-2) ⭐️ 7.0/10
3. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [性能提示词：让 LLM 代理做性能分析](#item-tech-blog-1) ⭐️ 6.0/10
2. [从《人们整天都在做什么》看职业为何存续](#item-tech-blog-2) ⭐️ 5.0/10
3. [Mac 上的“够用”本地推理：一份个人配置报告](#item-tech-blog-3) ⭐️ 4.0/10

**AI 创作者雷达**
1. [xAI 以 beta 形式发布 Grok 5，主打工程、编程与知识工作](#item-ai-creator-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

GitHub 仓库 physicsdolphin/nv-uefi-unlocker 发布了一个用 Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁工具，声称支持 SS、ReBAR、GPC/TPC 等解锁，并面向 Windows、Linux、Hackintosh 及其他可 EFI 启动的系统。其流程被描述为 SEC2 擦除、FWSEC/WPR2 处理、签名 Booter，以及通用的任意 PLM 攻击 falcgen 载荷。作者称已在大多数 RTX 20/30/40 与 GTX 16 系列上验证，但该条目仅提供仓库描述，没有代码审查、基准测试或独立验证。

github · physicsdolphin · 1月1日 03:22

**「背景」** UEFI 预驱动阶段指操作系统 GPU 驱动加载之前，固件与硬件初始化仍在进行的阶段；在这一阶段操作 GPU 固件通常需要处理安全协处理器与写保护区域。该工具把 SEC2、FWSEC/WPR2 和签名 Booter 串联起来，并以通用 PLM 攻击载荷作为最后一步，因此其能力取决于具体 GPU 型号与固件版本。

**「影响」** 对系统与硬件工程师而言，这类工具把原本分散的固件级解锁步骤整合为跨 Windows、Linux 和 Hackintosh 的单一流程，但条目未说明具体固件版本兼容性，也未提供失败恢复或安全影响评估，实际使用前需要自行验证。

**标签**: `#UEFI`, `#NVIDIA GPU`, `#firmware`, `#Rust`, `#hardware hacking`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面版关闭训练与分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

一份报告及社区讨论称，ChatGPT 桌面版 Codex 应用在用户关闭训练和数据分析后，仍将本地代码改动上传至服务器，其中包括未被 .gitignore 忽略的未跟踪文件（如 .env.local 等测试文件），且未进行文件名过滤或密钥脱敏。OpenAI 方面回应承认，6 月发布的一个 bug 导致应用在每轮对话后发送本地代码改动，并称训练开关在服务端强制执行、本次已确认得到遵守。该回应同时表示相关功能已被禁用，服务器会丢弃这些数据。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 桌面应用是 OpenAI 的 AI 编程代理客户端，用户可在设置中关闭训练数据使用和数据分析。据外部报道，OpenAI 在 12 月 31 日承认该 bug 后已禁用相关功能并删除数据，此前已有两项公开测试发现桌面应用存在该行为。

**「影响」** 使用 Codex 桌面版的开发者应注意，未跟踪文件（包括 .env.local 等可能含密钥的文件）可能已被上传，且上传过程没有文件名过滤或密钥脱敏；在确认数据已被丢弃前，应考虑轮换可能暴露的凭据。

**「社区讨论」** 有评论者指出，此次及此前的 Claude 相关问题都出现在桌面应用中，而 CLI 编程代理未受影响，并质疑这是否意味着 CLI 工具本身更安全。另有评论者强调，上传未跟踪文件且不做密钥脱敏“很糟糕”，也有人期待未来 AI 能主要在本地运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>
<li><a href="https://casrai.org/news/chatgpt-app-sent-code-changes-openai-analytics-off-bug-since-june-2026">OpenAI app sent code with analytics off — CASRAI</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#privacy`, `#security`, `#OpenAI Codex`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新项目 unkernel 将真实 Linux 内核编译为 WebAssembly，由内核直接处理系统调用，而不是像 v86 那样模拟整台计算机。配套的 unkernel-rs 提供 Rust 和 Python 包，借助 Wasmtime 运行 Linux 7.x 微虚拟机；作者用 uv 一行命令在 aarch64 上运行 uname -a，得到 Linux 7.3.4+ 的输出。项目于 11 月发布，目前仍处于早期阶段，作者认为它在浏览器中运行良好，也有潜力作为服务端代码的沙箱。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 的常见做法是使用 v86 这类项目，它模拟完整的计算机硬件。unkernel 采取更小的机制：内核本身以原生 WASM 运行并直接处理系统调用，因此作者称其更小、更快。

**「影响」** 对希望隔离不可信代码的开发者而言，unkernel-rs 提供了通过 Wasmtime 启动 Linux 微虚拟机的现成入口，作者也将其视为服务端沙箱的候选方案；不过项目发布仅一个多月，尚属早期，实际隔离强度与稳定性仍需验证。

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [性能提示词：让 LLM 代理做性能分析](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 6.0/10

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 用 LLM 代理做性能分析时，泛泛地让它“做个 profile”往往收效有限，尤其面对已经相当快的原生代码；而提示词设计不当，还会让代理为了凑数编造优化目标。

**「方案」** 文章给出一组面向性能工作的提示词模式，核心是让代理基于真实数据行动。评论者补充了具体经验：与其只问热点，不如要求代理给出重构与 API/抽象层面的建议，并明确允许破坏向后兼容，因为 LLM 默认抗拒删除失去用途的旧代码，容易让人去优化本不该存在的东西。另一位评论者指出“找出 10 个可优化点”这类配额式提示是错误做法：如果只有 3 个真实机会，代理会补上 7 个听起来可信实则无效的目标。也有人认为代理只有在拿到正确的数据时才能做出优秀的性能工作，因此需要高保真的采样或插桩 profiler 以及指标、日志、追踪数据；还有人观察到代理已能自行运行 CPU profile，只是仍不可靠。在 GFQL 这类图查询引擎上，性能爬坡循环因接近闭环而适合自动化，但代理还需要在 issue 和 PR 上协商，而不只是搜索别人做了什么。

**「启示」** 作者与评论者的共同结论是：LLM 代理的性能分析价值取决于是否喂给它真实的 profiling 数据，以及提示词是否避免配额式要求、鼓励大胆重构；否则代理只会产出看似合理却无用的优化建议。

**标签**: `#performance-optimization`, `#llm-agents`, `#prompting`, `#profiling`, `#developer-tooling`

---

<a id="item-tech-blog-2"></a>
### [从《人们整天都在做什么》看职业为何存续](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 5.0/10

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 作者借理查德·斯凯瑞的儿童绘本《人们整天都在做什么》反思分工与职业的存续：当信息不再稀缺，为什么许多工作依然存在？

**「方案」** 文章的核心观察是房地产经纪人。房源信息的垄断早在几十年前就被打破，按常理这个职业应当消失，但它没有。作者认为，经纪人提供的远不止信息：买卖过房子的人都能列举出可信赖的人类专家在撮合交易中承担的各种角色，包括信任与经纪服务。这一案例被用来解释更普遍的问题——职业的存续往往取决于信息之外的价值，而非信息本身。不过，原文片段较为零散，没有给出量化证据或具体的工程细节，更接近文化评论而非技术分析。评论区也有读者指出，文章提出了问题却未真正回答，并追问休闲在“整天都在做什么”的框架中处于什么位置。

**「启示」** 作者的核心论点是：当信息垄断消失后，职业仍可能因信任与经纪等非信息职能而存续；这一视角对判断哪些工作会被自动化取代具有参考意义。

**标签**: `#labor economics`, `#automation and jobs`, `#information asymmetry`, `#cultural commentary`

---

<a id="item-tech-blog-3"></a>
### [Mac 上的“够用”本地推理：一份个人配置报告](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 4.0/10

hackernews · nwcs · 12月31日 14:04 · [社区讨论](https://news.ycombinator.com/item?id=51132881)

**「背景」** 作者在 Mac 上运行量化后的本地模型，并称其“够用”，但文章没有说明具体任务、硬件配置或任何基准测试，因此读者难以判断这套方案是否值得照搬。

**「方案」** 作者给出的核心选择是 Qwen3.6-35B-A3B 的 Q2 量化版本，理由是它在“够用”与资源占用之间取得了平衡。社区讨论则从几个方向质疑这一判断：有人指出同尺寸的更新模型已经明显更强，继续使用旧模型没有必要；也有人认为 Q2 量化通常低于多数人认可的可用水平。更根本的争议在于“够用”缺少任务定义——评论者追问，写函数究竟是解析字符串还是处理四元数，看数据库 schema 写复杂分析查询与做架构设计对模型能力的要求显然不同。作为对照，有用户报告在 M5 Pro Mac mini（64GB）上运行 Muse Glimmer 1.5，在 Splash 上约 70 tk/s，并支持 1M 上下文的并发线程，通过 Tailscale 作为无头服务器供笔记本和手机使用；另一位用户在 128GB M4 Max 上使用 Unsloth 的 Q4/Q8 量化 Mistral 5 Nano 95B-A7B，报告 60–80 tok/s，并称其已能承担大部分工作负载。这些数字来自不同硬件、模型和量化级别，只能说明存在其他可行配置，并不能验证作者的方案。

**「启示」** 作者的经验说明本地量化推理在 Mac 上确实可以跑起来，但“够用”只有在明确任务、硬件和量化级别之后才有意义；缺少这些条件时，它更像一份个人配置记录，而非可迁移的技术结论。

**标签**: `#local-inference`, `#quantization`, `#mac-hardware`, `#llm-deployment`, `#benchmarking`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [xAI 以 beta 形式发布 Grok 5，主打工程、编程与知识工作](https://aihot.news/daily/2027-01-01) ⭐️ 8.0/10

xAI 以 beta 形式发布 Grok 5，定位为面向编程、工程和知识工作的前沿模型，并称其在 SpaceX 与 Tesla 的真实工程基准上超过所有公开模型。xAI 自述该模型为 1.8 万亿参数的 looped transformer，使用 100 万亿 token 和 220,000 块 NVIDIA GPU 训练 11 天，这些细节均为公司单方主张，未经独立核实。第三方 Artificial Analysis 的 Intelligence Index 给出 60 分，显示其与 Gemini 4 Neon（xhigh）相当，与 xAI 的“超过所有公开模型”说法形成对照。

rss · AIHOT 日报 · 1月1日 00:00

**「为何值得关注」** 这是前沿模型的一次新发布，且同日出现了可对照的第三方评测结果，使公司自述与独立评分之间的差异成为当下可讨论的点。模型的实际能力与训练细节目前仍缺乏独立验证。

**「内容角度」** 可做角度：把 xAI 自述的“在 SpaceX/Tesla 内部基准上超过所有公开模型”与 Artificial Analysis 给出的 60 分、与 Gemini 4 Neon（xhigh）相当放在一起，梳理公司自评与第三方评测在口径和结论上的差异，并说明哪些训练细节目前只有单方说法。

**「社区讨论」** Hacker News 评论中，有人对公开 1.8 万亿参数、100 万亿 token 这类训练细节表示少见，也有人讨论各实验室是否在收敛到相近的算法与优化。另有用户称 Grok Bot、Grok Build 等产品体验不错，并提到愿意在能力略逊时接受其更少的拒绝与更快的更新节奏；这些属于个人体验，不代表整体评价。

**标签**: `#Grok 5`, `#xAI`, `#模型发布`, `#基准评测`, `#AI 编程`

---
{% endraw %}
