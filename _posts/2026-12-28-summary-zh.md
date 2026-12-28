---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其内部 AI 已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 9.0/10
2. [Anthropic 承认 Claude 桌面版内置设备检查模块并已关闭](#item-tech-news-2) ⭐️ 8.0/10
3. [SHA-512 遭碰撞攻击研究进展](#item-tech-news-3) ⭐️ 8.0/10
4. [JSON Huang：在 GPU 上解析 JSON 的算法](#item-tech-news-4) ⭐️ 8.0/10
5. [Asahi Linux 发布 7.4 版本进展报告](#item-tech-news-5) ⭐️ 8.0/10
6. [特朗普拒绝签署但放弃否决，《2026 年出口管制现代化法案》将成法](#item-tech-news-6) ⭐️ 8.0/10
7. [M4 Max 运行 Linux 可实现显著更低的待机功耗与续航提升](#item-tech-news-7) ⭐️ 7.0/10
8. [英伟达 AI 芯片占全球 EUV 产能份额升至 6% 至 9%](#item-tech-news-8) ⭐️ 7.0/10
9. [Google DeepMind 开始为 Gemini 模型部署密码分析防护](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [特朗普称美联储为美国最危险的敌人并呼吁降息](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其内部 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 宣布其内部 AI 系统已证明了千禧年大奖难题之一的伯奇和斯温纳顿-戴尔（BSD）猜想的更强形式，相关结果已发布在 GitHub 上。该证明距离其于 12 月 19 日提出较弱形式的证明仅隔 6 天，并且在过程中模型还独立提出了两个新数学理论。这些成果目前仍处于预发布阶段，需要数学界的独立审查和验证。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔（BSD）猜想是数学界著名的七大千禧年大奖难题之一，关乎数论与椭圆曲线的研究。此前在 12 月 19 日，该 AI 曾被报道提出了该猜想较弱形式的证明。

**「影响」** 如果该证明经独立同行评审确认无误，将宣告这一数学难题取得重大突破，并可能改变人工智能在高级纯数学理论探索与自我改进研究中的应用前景。

**标签**: `#Artificial Intelligence`, `#Mathematics`, `#OpenAI`, `#Research Breakthrough`

---

<a id="item-tech-news-2"></a>
### [Anthropic 承认 Claude 桌面版内置设备检查模块并已关闭](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Anthropic 确认其在 Windows 版 Claude Desktop 中曾内置名为 Umber Finch 的设备检查模块，用于针对部分账号进行防滥用测试。离线测试表明该模块会执行大量系统查询并收集硬件及环境特征信息。Anthropic 表示该测试未读取聊天内容，目前相关功能已关闭，未来若纳入防滥用机制将进一步说明。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 随着各大 AI 厂商对 API 访问和高级桌面客户端防滥用的需求增加，如何平衡安全检测与用户隐私始终是技术界讨论的焦点。此类桌面或命令行工具通常运行在用户本地环境中，具备较高的系统访问权限。

**「影响」** 该事件引发了开发者对 AI 桌面客户端软件透明度、加密二进制文件及隐私收集边界的强烈担忧。

**「社区讨论」** 社区讨论主要集中在客户端内置加密二进制文件且缺乏本地解密密钥的做法上，部分用户认为这种不透明的 telemetry 行为加剧了对 AI 厂商安全实践的信任危机，也有评论质疑其数据采集的透明度与实际必要性。

**标签**: `#artificial intelligence`, `#software engineering`, `#security`, `#industry`, `#privacy`

---

<a id="item-tech-news-3"></a>
### [SHA-512 遭碰撞攻击研究进展](https://eprint.iacr.org/2026/3595) ⭐️ 8.0/10

新学术研究展示了针对简化轮次 SHA-512（最多 38 步）的实用碰撞攻击，计算成本已降至 2^53.58 次压缩操作。尽管该算法共有 80 步且完整的完整版 SHA-512 尚未被破解，但这一进展表明密码分析技术在近年来取得了显著提升，相关方法亦适用于 38 至 39 步的 SHA-256。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是属于 SHA-2 家族的密码学哈希函数，完整版本包含 80 步迭代。通过对简化轮次的哈希函数进行密码分析，研究人员能够评估其内部结构和安全裕度，从而追踪其抗碰撞能力的理论边界。

**「社区讨论」** 评论指出，虽然 38 步攻击的计算成本已大幅下降且暴露出 38 步到 39 步之间的“断崖式”难度激增，但由于完整版的 80 步 SHA-512 距离被实际破解仍有相当大差距，因此这并非对完整算法的直接威胁。

**标签**: `#Cryptography`, `#SHA-512`, `#Security`, `#Cryptanalysis`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

作者推出了一项名为 JSON Huang 的 GPU JSON 解析算法及实现，旨在利用并行前缀和（parallel prefix sum）以及计算图分析来实现大数据集和批处理的高吞吐量与高能效。该工作与开源项目 pleasant 相关联，目前作者正致力于在原始吞吐量和能效上超越高性能 CPU 解析器 simdjson。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统 JSON 解析通常依赖 CPU 进行串行或 SIMD 加速处理。而将这类任务迁移到 GPU 上需要克服复杂的控制流和内存传输开销，通常依赖并行前缀和等并行原语来处理非结构化数据。

**「影响」** 对于处理大规模数据集和批处理任务的开发者而言，该算法提供了一种将 JSON 解析卸载至 GPU 的新途径。不过，实际收益取决于数据规模和传输开销，小型文档可能因 GPU 开销而无法获得性能提升。

**「社区讨论」** 社区成员对该算法的并行前缀和实现表示赞赏，但同时指出，如果不将数据传输开销计算在内，小型文档很难从 GPU 解析中获益。此外，有讨论提及类似的技术也被应用于其他 GPU 加速方案中。

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance optimization`, `#systems engineering`

---

<a id="item-tech-news-5"></a>
### [Asahi Linux 发布 7.4 版本进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 项目发布了 7.4 版本进展报告，详细介绍了针对 Apple Silicon 硬件支持、系统工程以及 Linux 移植工作的技术深度解析。报告重点阐述了对 Apple 硬件（如 Taptic Engine 触觉引擎和触控板）逆向工程与底层驱动的最新进展。该项目持续推进在复杂 Apple 硬件架构上的 Linux 适配工作。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一个旨在将 Linux 操作系统移植到搭载 Apple Silicon 芯片的 Mac 计算机上的开源项目。由于 Apple 硬件缺乏公开文档，该项目长期依赖逆向工程来逐步实现对 GPU、音频、电源管理及各类外设的原生驱动支持。

**「社区讨论」** 社区用户对报告中关于 Apple 触控板和 Taptic Engine 运作原理的深度技术剖析给予了高度评价，认为其信息极为丰富。同时，也有用户表示在 Touch ID 等功能完全支持之前，仍会选择继续观望。

**标签**: `#Linux`, `#Apple Silicon`, `#Hardware Reverse Engineering`, `#Operating Systems`, `#Open Source`

---

<a id="item-tech-news-6"></a>
### [特朗普拒绝签署但放弃否决，《2026 年出口管制现代化法案》将成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普尽管拒绝签署《2026 年出口管制现代化法案》并批评其损害美中关系，但也表示不会行使否决权，该法案将于 2027 年 1 月 1 日自动生效。新法案将此前主要依赖商务部行政规章的对华芯片限制升级为联邦法律，不仅明确禁止英伟达 Blackwell 等顶级 AI 芯片出口、限制云端算力和半导体制造设备及维护服务，还将 AI 模型蒸馏行为纳入国家安全打击范围并大幅提高违规罚款上限。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华半导体及人工智能技术的出口管制主要由商务部通过行政规则实施，总统和行政部门在设定性能门槛、审批许可及调整政策时拥有较大的自由裁量权。

**「影响」** 受此影响，未来美国对华芯片出口及相关云服务、设备维护的管控将失去行政松绑空间，相关企业必须适应更严格的国会监督、逐笔许可证审批以及高达 120 万美元或交易金额 4 倍的单次违规罚款。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#geopolitics`, `#industry policy`

---

<a id="item-tech-news-7"></a>
### [M4 Max 运行 Linux 可实现显著更低的待机功耗与续航提升](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

近期报告与讨论指出，在 M4 Max MacBook 上运行 Linux 能够显著降低待机功耗并延长电池续航。实测数据显示其待机功耗可降至 2.56W，而 macOS 下则为 4.78W，实现约 46% 的降幅以及更长的理论待机时间。测试在较低屏幕亮度与短采样周期下进行，且静态桌面可实现零 GPU 唤醒，后台任务交由能效核心处理。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** 苹果的 M4 Max 芯片采用复杂的异构核心架构，其硬件电源管理与节能特性在官方系统 macOS 中有特定优化。由于 Apple Silicon 缺乏公开的完整技术文档，在其硬件上运行 Linux 通常需要社区进行大量的逆向工程与底层驱动开发。

**「影响」** 对于希望在苹果顶级硬件上获得更灵活开发环境的技术人员而言，Linux 在功耗控制上的突破使其成为更具吸引力的开发者笔记本方案。

**「社区讨论」** 社区成员认为，如果这些能效数据能够持续保持，将极大增强 MacBook 作为 Linux 开发机的吸引力。同时有讨论指出，运行 Linux 还有望绕过 macOS 对硬件总存储排序（TSO）仅限 Rosetta 使用的限制。

**标签**: `#Linux`, `#Apple Silicon`, `#Hardware`, `#Battery Life`, `#Power Management`

---

<a id="item-tech-news-8"></a>
### [英伟达 AI 芯片占全球 EUV 产能份额升至 6% 至 9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的数据显示，英伟达占全球极紫外（EUV）光刻机产能的份额已从 2023 年的 1% 激增至 6% 到 9%。这一变化凸显了人工智能硬件规模化扩展对半导体供应链和制造资源带来的巨大消耗。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外（EUV）光刻是目前制造高精度先进半导体处理器所必需的关键生产工艺。由于技术壁垒极高，全球目前仅有极少数企业能够提供相关设备，因此该环节长期被视为芯片供应链的核心瓶颈。

**「社区讨论」** 社区成员讨论了芯片制造高度依赖单一荷兰供应商所带来的供应链脆弱性。此外，也有人对未来计算瓶颈可能从芯片制造转向能源与散热，以及中国未来在芯片制造技术上的追赶进展表达了看法。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#nvidia`, `#supply chain`

---

<a id="item-tech-news-9"></a>
### [Google DeepMind 开始为 Gemini 模型部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 已开始为其最新的 Carbon 和 Neon Gemini 模型部署专门的密码分析防护，并更新了生成式 AI 禁止使用政策，明确禁止利用模型削弱广泛使用的加密方案。DeepMind 预计该防护仅会影响极少数特定请求，开发者仍可正常进行后量子加密的代码迁移、安全审查以及教学和数学证明生成。公司承认新防护可能会产生误报并拒绝合法请求，目前正在进行改进以降低误报率。

telegram · zaihuapd · 12月27日 16:20

**「背景」** 随着人工智能生成代码和处理复杂技术任务的能力不断增强，其在网络安全领域的潜在双重用途引发了监管和安全关注。此前美国相关机构于 12 月 2 日呼吁加快向后量子加密技术迁移，促使 AI 厂商开始在模型层面采取针对性的安全限制与防护措施。

**「影响」** 依赖 Gemini 进行密码学相关开发的工程师和研究人员在处理底层加密算法时可能会遇到误报拦截，但在迁移后量子加密和常规安全审计等合规场景下仍可继续使用该模型。

**标签**: `#Artificial Intelligence`, `#Cybersecurity`, `#Google DeepMind`, `#Encryption`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普称美联储为美国最危险的敌人并呼吁降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 7.0/10

美国总统唐纳德·特朗普将美联储称为该国最危险的敌人，并在美联储于 2026 年 12 月 9 日将联邦基金利率上调至 4.00%至 4.25%后，再度施压要求降低利率。

rss · CNBC Finance · 12月28日 02:29

**「背景」** 美联储负责制定美国的货币政策，通过调整利率来控制通货膨胀和促进经济增长，其基准利率直接影响全社会的借贷成本。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#U.S. Economy`, `#Politics`

---
{% endraw %}
