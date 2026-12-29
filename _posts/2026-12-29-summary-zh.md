---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 43 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible 官方 Galaxy 仓库遭入侵，需校验近期下载的集合](#item-tech-news-2) ⭐️ 8.0/10
3. [莫里斯蠕虫原始源代码在 38 年后被找回](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [Humane 硬件创业复盘：尽早验证被锁定的假设](#item-tech-blog-1) ⭐️ 6.0/10

**AI 创作者雷达**
1. [Sand.ai 开源 MAGI-2 视频模型权重与推理代码](#item-ai-creator-1) ⭐️ 7.0/10
2. [《人工智能法（草案）》提请全国人大常委会初次审议](#item-ai-creator-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据邮件列表公告，Linux man-pages 项目因缺乏资金而失去维护。该项目是 Linux 手册页的主要上游来源，其页面被开发者、发行版和在线文档站点广泛引用。公告未说明具体资金缺口、维护者安排或后续接替计划，因此目前只能确认维护状态的变化，无法判断现有页面会如何更新。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** 手册页（man page）是 Unix 及类 Unix 系统中常见的软件文档形式，通常通过 man 命令查阅。Linux man-pages 项目提供 Linux 手册页的 HTML 渲染版本，并汇集其他自由软件项目的页面。社区评论提到，该项目曾由 Michael Kerrisk 在 2004 年至 2021 年间维护，此后由继任者接手。

**「影响」** 依赖上游手册页的发行版和文档站点可能面临页面更新停滞的问题，开发者查阅系统调用、接口行为等说明时也需要留意文档是否仍与当前内核或工具链一致。由于公告未给出替代维护安排，受影响方目前无法据此确定后续更新由谁负责。

**「社区讨论」** 有评论者认为，技术写作岗位受 AI 冲击最严重，并担心营利性公司裁减文档工程师后，开源文档的维护会由谁承担。另有评论者强调，即使大量使用模型，也不应让模型撰写供人阅读或作为设计依据的文档，并指出维护良好的手册页写作风格难以复制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**标签**: `#linux`, `#documentation`, `#open-source`, `#funding`, `#community`

---

<a id="item-tech-news-2"></a>
### [Ansible 官方 Galaxy 仓库遭入侵，需校验近期下载的集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方 Galaxy 仓库遭到入侵，攻击据称发生在 12 月 7 日。Lava 的安全报告建议，自 12 月 7 日起从 Ansible Galaxy 下载过集合（collections）的组织——无论是直接下载，还是经由镜像或缓存获取——都应校验这些内容的完整性。目前公开信息尚未说明攻击的具体机制，因此受影响范围仍不明确。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是团队下载共享 Ansible 自动化代码的公共仓库。据 Lava 的报告，攻击者利用一个零日漏洞入侵了 Galaxy 的生产基础设施；StepSecurity 的分析则称，攻击者上传了可在 Galaxy 服务器上运行并窃取凭据的集合。

**「影响与应对」** 自 12 月 7 日起下载过 Galaxy 集合的用户需要核查本地已安装集合的版本、来源和下载时间，并校验其完整性；通过镜像或缓存获取的内容同样在建议核查范围内。

**「社区讨论」** 有评论者认为包管理器仓库目前风险最高，并指出自托管服务暴露在公网上的做法值得重新评估，考虑改用 VPN 收窄暴露面。另有评论者提到，其此前关于如何查看已安装集合与角色及其来源的说明已失效，因此将相同内容转发到了 Ansible 论坛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting Users...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source`, `#security-incident`, `#package-registry`

---

<a id="item-tech-news-3"></a>
### [莫里斯蠕虫原始源代码在 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一篇调查文章记录了在 1988 年事件发生 38 年后，追查并找回莫里斯蠕虫（Morris Worm）原始源代码的过程，并附有恢复文件的存档。文章称，该代码包约有 300 个文件，包括蠕虫的原始二进制文件、伯克利反编译版本、加密文件、程序、文章和信件，以及罗伯特·莫里斯（Robert Morris）留下的六个蠕虫版本备份。文章还提到，这些代码曾为莫里斯的审判而获取，随后被认定过于危险而遗失；作者与相关方合作，首次将原始源代码、二进制文件和文件发布到 archive.org。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫是 1988 年 11 月 2 日出现的自我复制程序，影响了运行 4.2 和 4.3 Berkeley UNIX 代码的 VAX 计算机和 SUN-3 工作站。据文章所述，其源代码曾为罗伯特·莫里斯的审判而获取，之后被认定过于危险并遗失，直到此次恢复才首次公开。

**「社区讨论」** 有评论者指出，文章提到的约 300 个文件并不全是蠕虫代码，其中还包括二进制文件、反编译版本、加密文件、文章和信件，因此“缺失”的文件可能只是未公开，而蠕虫本身似乎已在其中。另有评论者质疑作者是否联系过罗伯特·莫里斯本人，并认为文章存在 AI 生成内容过多的问题；还有人直接给出了 archive.org 上的源代码存档链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>

</ul>
</details>

**标签**: `#security`, `#malware-history`, `#source-code-recovery`, `#systems`, `#archives`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Humane 硬件创业复盘：尽早验证被锁定的假设](https://www.yanirnulman.com/humane) ⭐️ 6.0/10

hackernews · jxmorris12 · 12月29日 01:13 · [社区讨论](https://news.ycombinator.com/item?id=51097400)

**「背景」** Humane 的 AI 别针试图回应智能手机对注意力的持续占用，但产品发布过早、完成度不足，最终以失败收场。作者以亲历者视角复盘这段经历，试图从中提炼可迁移的硬件创业教训。

**「方案」** 作者的核心洞察是：一旦开始制造硬件，就会锁定一批直到下一代产品才能更改的假设，因此必须尽早用真实反馈验证这些假设。他承认产品本身的质量确实没有到位——设备过热、运行缓慢、难以使用——并认为原型制作的价值正在于在投入量产前暴露问题。社区讨论则提供了更严厉的补充：有评论者指出发布后数月内退货量超过购买量，Humane 随后关停云服务，使已售设备沦为电子垃圾；也有人认为这篇复盘淡化了商业失败的严重程度，回避了真正的失败原因。另有评论者肯定其尝试解决注意力问题的雄心，同时批评软件像是仓促写成、续航糟糕，以及激光投影分辨率低、人体工学欠佳。

**「启示」** 硬件创业的关键不在于事后总结，而在于在制造锁定假设之前就用真实用户反馈加以验证；同时，诚实地承认产品与商业上的实际失败，才是改进的前提。

**标签**: `#hardware-startups`, `#post-mortem`, `#product-development`, `#prototyping`, `#consumer-hardware`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [Sand.ai 开源 MAGI-2 视频模型权重与推理代码](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973949&amp;idx=1&amp;sn=ce6a6cc814c2c989744e39899d6bcab0) ⭐️ 7.0/10

Sand.ai 于 2026 年 12 月 29 日开源旗舰视频生成模型 MAGI-2 的基础模型权重及推理代码，模型为 4820 亿参数，支持文生视频、首帧图生视频及图片、视频、音频参考生成，可输出 540P 或 720P 有声视频（25FPS 与 12.5FPS）。按官方参考配置，生成 540P、25FPS 有声视频需 8 张约 288GB 显存 GPU，单卡推理峰值显存占用 210GB，BF16 主模型权重约 965GB。开源首日已有芯片、算力、推理框架及视频应用等十余家伙伴完成或推进适配，实际可运行人群集中在研究机构与算力充足的团队。

rss · 量子位 · 12月29日 04:31

**「为何值得关注」** MAGI-2 正式版于 11 月 25 日发布，此次开放的是完整权重与推理代码，而非此前 8 月开放的 114B 参数 Preview 版；在 AA 图生视频榜前十中，排在它之前的均为闭源模型。开源后，量化、蒸馏与芯片适配等成本优化工作可由外部团队接手，但能否显著降低实际推理成本尚未证实。

**「内容角度」** 可做角度：从“965GB 权重、8 卡 288GB 显存”的部署门槛出发，梳理开源首日芯片厂商、推理框架与服务平台各自适配了什么，以及量化、少步蒸馏、并行策略三条降本路线在 MAGI-2 上还有哪些未验证的问题。

**标签**: `#开源模型`, `#视频生成`, `#MAGI-2`, `#推理成本`, `#国产AI`

---

<a id="item-ai-creator-2"></a>
### [《人工智能法（草案）》提请全国人大常委会初次审议](https://aihot.news/daily/2026-12-29) ⭐️ 7.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，草案共 6 章 81 条，被称为我国人工智能领域的基础性、综合性立法。草案从发展、治理和国际合作等方面作出规定，包括建立人工智能协调机制、分级分类治理机制和全生命周期安全风险防治体系，并对关键人工智能治理和安全责任作出规定，同时为各行业应用预留制度空间。目前仅为初次审议，条文细节与生效时间尚未确定。

rss · AIHOT 日报 · 12月29日 00:00

**「为何值得关注」** 这是中国 AI 领域基础性、综合性立法首次进入全国人大常委会审议程序，草案已明确 6 章 81 条及分级分类治理、全生命周期风险防治等框架，对开发者与普通用户的合规预期有实质影响；但当前仍处初次审议阶段，具体条文和生效时间未定。

**「内容切入角度」** 可做角度：从草案已披露的“分级分类治理”和“全生命周期安全风险防治”两项机制出发，梳理它们分别对应哪些开发与应用环节，并说明在初次审议阶段哪些内容仍属框架性表述、尚待后续条文明确。

**标签**: `#AI立法`, `#中国AI监管`, `#分级分类治理`, `#合规风险`, `#政策动态`

---
{% endraw %}
