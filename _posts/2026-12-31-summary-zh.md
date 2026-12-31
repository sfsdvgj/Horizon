---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 36 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [美国五机构呼吁加速后量子密码迁移并更新 NIST 禁用时间表](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器现已推出 Windows 阿尔法版本](#item-tech-news-2) ⭐️ 8.0/10
3. [汽车 L2 辅助驾驶首个强制性国标 GB 47955-2026 将于 2027 年实施](#item-tech-news-3) ⭐️ 8.0/10
4. [终端用户指纹识别技术：基于逃逸序列与延迟测量](#item-tech-news-4) ⭐️ 7.0/10
5. [大模型工作原理直观图解指南](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2 具身模型并实现连续作业 20 小时](#item-tech-news-7) ⭐️ 7.0/10
8. [RTX 40 系显卡开源 UEFI 工具实现免费开核](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示未来或将进一步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴十条规范](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部与市场监管总局开展汽车企业账期督导](#item-finance-news-3) ⭐️ 7.0/10
4. [三星据报向苹果提出移动内存涨价](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国五机构呼吁加速后量子密码迁移并更新 NIST 禁用时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加快向后量子密码的过渡。NIST 同日更新了加密算法迁移指南：小于 384 位的椭圆曲线算法现已被弃用，并将于 2027 年 12 月 31 日之后正式禁用；DSA、部分 Diffie-Hellman 组及配对密码被列为最脆弱算法需立即缓解，而 RSA 等算法计划在 2028 年底后弃用并在 2032 年底后全面禁用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 随着量子计算威胁的临近，美国国家标准与技术研究院（NIST）一直在推动传统公钥密码向抗量子攻击的后量子密码标准过渡，以保护长生命周期的敏感政府和商业数据。

**「影响」** 依赖 RSA 以及 P-256 和 Ed25519 等传统椭圆曲线算法的组织和开发者必须在 2027 至 2032 年的截止日期前，着手规划并将其系统迁移至 NIST 推荐的后量子密码标准。

**「社区讨论」** 社区讨论主要集中在时间表的紧迫性上：部分评论者认为 2027 年底禁用小于 384 位曲线的期限相当激进，而另一些人则质疑 RSA 迁移拖到 2032 年底是否过于缓慢。此外，有用户指出该网页底部的 JSON 链接是非常有用的实时跟踪变更监测点。

**标签**: `#cryptography`, `#security`, `#post-quantum`, `#nist`, `#compliance`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器现已推出 Windows 阿尔法版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立网页浏览器引擎 Ladybird 推出了首个面向 Windows 系统的阿尔法（alpha）版本，将其支持平台扩展至 Unix-like 系统之外。该浏览器采用完全从头构建的独立渲染引擎，主打无商业化变现与隐私保护特性。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 最初作为 SerenityOS 操作系统的配套浏览器开发，随后独立为一个跨平台的通用网页浏览器项目，旨在打破主流浏览器引擎的双头垄断。该引擎完全从零开始编写，不依赖 Blink、WebKit 或 Gecko。

**「影响」** Windows 用户和开发者现在可以在该平台上测试和评估独立网页引擎，这对推动浏览器引擎的多样性和开源生态具有重要意义。

**「社区讨论」** 社区用户对 Ladybird 在 Windows 上发布阿尔法版本表示兴奋，并对其干净的启动表现和内存释放机制给予好评，同时也有用户关注其在复杂渲染和 WebAssembly 场景下的性能表现。

**标签**: `#browsers`, `#open source`, `#windows`, `#software engineering`, `#rendering engine`

---

<a id="item-tech-news-3"></a>
### [汽车 L2 辅助驾驶首个强制性国标 GB 47955-2026 将于 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

市场监管总局于 2026 年 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将于 2027 年 1 月 1 日起正式实施。这是我国 L2 级组合驾驶辅助的首个强制性国标，系统被划分为基础单车道、基础多车道、领航驾驶辅助三类。标准同时对驾驶员状态检测与人机交互作出明确规定，并将施工区域识别、环岛通行等国内典型道路场景纳入试验场景，并设定了相应的数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 此前国内智能网联汽车的 L2 级辅助驾驶功能主要依赖行业标准或企业标准，缺乏统一且具有法律效力的国家强制性安全规范。随着相关技术的普及和复杂道路场景下安全事故的增多，行业和监管部门亟需通过统一的技术门槛来厘清责任边界并规范人机交互。

**「影响」** 车企和自动驾驶软硬件供应商在 2027 年 1 月 1 日新标准正式实施前，必须对其 L2 辅助驾驶系统的功能分类、驾驶员监控机制以及典型场景响应能力进行合规改造，以满足强制性国标的要求。

**标签**: `#autonomous driving`, `#regulation`, `#automotive`, `#artificial intelligence`, `#safety standards`

---

<a id="item-tech-news-4"></a>
### [终端用户指纹识别技术：基于逃逸序列与延迟测量](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

近期的一场会议演讲探讨了如何通过逃逸序列、延迟测量以及 Unicode 字符宽度特征来对终端模拟器进行指纹识别。该技术展示了终端软件在接收特定 crafted 逃逸序列时所泄露的软件特征与系统信息。这类探测手段引发了关于命令行环境隐私保护与自动检测可靠性的讨论。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器负责在现代图形界面中提供命令行交互环境，其通常通过特定的控制逃逸序列与应用程序通信。由于不同终端及多路复用器在实现这些序列、响应速度或字符渲染支持上存在细微差异，它们可能在不知情的情况下向宿主程序暴露底层软件特征。

**「社区讨论」** 评论者指出，利用 Unicode 宽度测量或光标位置报告（CPR）的自动响应延迟能够有效识别未主动声明身份的终端。部分参与者认为依靠启发式方法进行自动检测存在隐私侵犯的隐患，而另一些开发者则提到这类探测在某些特定场景（如精确渲染 ASCII 艺术）中有实际用途。

**标签**: `#terminal-emulators`, `#security`, `#privacy`, `#command-line`, `#systems`

---

<a id="item-tech-news-5"></a>
### [大模型工作原理直观图解指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

作者 Jonathan Huang 发布了一篇名为《How LLMs work, an intuitive and visual guide》的视觉化交互指南，通过直观的图解解释了大语言模型的核心内部机制。该文章涵盖了标记化（tokens）、注意力机制（attention）以及多层感知机与混合专家模型（MLP and MoE）等基础概念。发布后在 Hacker News 上引发了关于模型内部原理及学习资源的广泛讨论。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 理解大语言模型的工作原理有助于为模型的行为和能力提供直观认知，许多研究人员将其视为通过权重捕获文本模式、对海量文本进行压缩的算法。

**「社区讨论」** Hacker News 读者对该指南的形式给予了高度赞赏，但也有评论认为其解释相对有限，并推荐了 Stephen Wolfram 的经典文章及其他开源学习资源。此外，评论者还探讨了提示词技巧在推理模型时代的变化以及工具调用的未来方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jonathanlhuang.com/llms/">How LLMs work · Jonathan Huang</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#machine learning`, `#llms`, `#education`

---

<a id="item-tech-news-6"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布了 Qwen-Image-3.5 图像生成与编辑模型，全面支持文生图、图生图以及多轮编辑。官方宣称该模型在经历 100 轮以上的编辑后仍能保持像素级一致性，最多可参考 10 张图片，并具备原生 RGBA 透明图像输出以及数十种语言的渲染能力。定价方面，输入价格为每张 0.008 美元（1K 与 2K 同价），1K 输出为每张 0.012 美元，2K 输出为每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 在视觉生成和编辑领域，传统扩散模型往往在多轮连续修改或处理透明通道（RGBA）时容易出现画质崩坏或边缘失真，对跨语言文本渲染的支持也相对有限。

**「影响」** 使用该模型的开发者和设计人员能够以更精细的像素控制执行复杂的多轮图像修改和透明图层合成，但具体的生成效果和多轮稳定性仍有待实际业务场景的独立验证。

**标签**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#open source`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型并实现连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布了 Xiaomi-Robotics-2 具身模型，官方称其为国内首个真实场景开箱即用模型，在 48 项开放任务评测中取得了 78.1% 的平均任务进度与 54.2% 的成功率。在小米汽车工厂的拆料箱工位中，该模型驱动两台机器人完成了连续 20 小时的自主作业，累计折叠 3,294 个料箱。此外，该模型仅需上一代五分之一的微调数据即可达到其全量数据表现，小米并计划对其进行开源并提供 API 服务。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身智能（Embodied AI）是指人工智能算法通过机器人硬件在真实物理环境中进行感知、决策和交互的技术。此前机器人在复杂工业场景下的长时间自主连续作业与多任务泛化能力，一直是行业技术落地的主要难点之一。

**「影响」** 随着小米计划开源该模型并提供 API 服务，开发者和相关企业未来能够以更低的微调数据成本获取工业级具身模型的应用能力。

**标签**: `#artificial intelligence`, `#robotics`, `#embodied ai`, `#open source`

---

<a id="item-tech-news-8"></a>
### [RTX 40 系显卡开源 UEFI 工具实现免费开核](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源工具 nv-uefi-unlocker 实现了对多款 RTX 40 系显卡软屏蔽计算单元的解锁。社区实测显示，该工具可通过在 UEFI 阶段修改临时寄存器来唤醒被屏蔽的核心，无需物理改卡或刷写 VBIOS，其中 RTX 4050 移动版核心数提升 20% 达 3072 个，跑分提升 13%。该方法无法绕过物理熔断且显存无变化，使用时需要调整安全启动设置，断电后会恢复原厂状态。

telegram · zaihuapd · 12月31日 00:00

**「背景」** GPU 厂商通常会对同一架构的芯片进行物理或软件上的核心屏蔽，以区分不同的产品型号和性能等级。通过修改固件或寄存器来尝试恢复这些被屏蔽核心的操作，在硬件极客圈中常被称为“开核”。

**「影响」** 追求性价比的硬核玩家无需硬件改造即可提升部分 RTX 40 系显卡的理论性能，但由于需要调整安全启动设置且存在不稳定性，普通用户操作时需承担相应风险。

**标签**: `#hardware`, `#gpu`, `#open source`, `#reverse engineering`, `#computer systems`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示未来或将进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储公布的会议纪要显示，官员们认为未来需要进一步加息，如果通胀未能向 2%的目标取得令人信服的进展，部分官员对采取更大幅度的加息持开放态度。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 在 12 月 8 日至 9 日召开的联邦公开市场委员会（FOMC）会议上，官员们一致投票决定将基准隔夜借款利率上调至 4%-4.25%的区间，并指出持续的通胀压力依然存在。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`, `#Economy`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴十条规范](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

中国国家市场监督管理总局于 2026 年 12 月 30 日发布《外卖平台补贴行为规范十条》，规定外卖平台不得强制或变相强制商家参加补贴活动，且严禁要求商家和外卖骑手承担补贴成本。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前市场上的外卖平台通过拼补贴、拼价格和控流量等方式展开竞争，国家市场监督管理总局指出这种现象损害了商家、骑手和消费者的利益，并加剧了非理性竞争。

**「影响」** 新规限制了平台利用长期大额补贴和资本优势进行不正当竞争，有助于减轻外卖商家和骑手的成本负担。

**标签**: `#Regulation`, `#Food Delivery`, `#Anti-Monopoly`, `#Gig Economy`

---

<a id="item-finance-news-3"></a>
### [工信部与市场监管总局开展汽车企业账期督导](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工业和信息化部与国家市场监督管理总局近期联合组织专家，赴比亚迪、赛力斯等汽车和动力电池企业开展现场督导调研，督促企业落实条例、优化账期管理并及时支付供应商货款。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 为了保护中小企业免受长期拖欠账款的困扰，中国政府通过《保障中小企业款项支付条例》来规范大型企业的货款支付周期。

**「影响」** 汽车供应链中的中小型零部件供应商能够获得更及时、稳定的货款支付，从而改善现金流状况。

**标签**: `#Regulation`, `#Automotive Industry`, `#Supply Chain`, `#Policy`

---

<a id="item-finance-news-4"></a>
### [三星据报向苹果提出移动内存涨价](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星已向苹果提出将移动内存（DRAM）价格提高约 30%，预计 2027 年第一季度移动内存合约价环比最高上涨 21%。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 由于制造商将产能转向高带宽内存（HBM，一种能处理大量数据的计算机内存）和服务器内存，导致移动内存供应紧张。

**「影响」** 智能手机制造商和消费者将面临更高的移动设备存储成本。

**标签**: `#Samsung`, `#Apple`, `#Semiconductors`, `#DRAM`, `#Supply Chain`

---
{% endraw %}
