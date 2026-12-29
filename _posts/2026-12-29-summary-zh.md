---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [Ansible 官方注册表 Ansible Galaxy 发生重大安全漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux 手册页项目因缺乏资金停止维护](#item-tech-news-2) ⭐️ 9.0/10
3. [OpenSSH 10.7 发布：引入抗量子密码学起步措施与大量修复](#item-tech-news-3) ⭐️ 9.0/10
4. [Anthropic 从 Claude 桌面端移除了防欺诈测试](#item-tech-news-4) ⭐️ 8.0/10
5. [Starlink 用户终端遭黑客攻破与 SpaceX 漏洞修复纪实](#item-tech-news-5) ⭐️ 8.0/10
6. [中国首部人工智能法草案提请全国人大常委会审议](#item-tech-news-6) ⭐️ 8.0/10
7. [Cacti 存在严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-7) ⭐️ 8.0/10
8. [OpenAI 推出可直接在 iPhone 上构建与预览 iOS 应用的功能](#item-tech-news-8) ⭐️ 8.0/10
9. [摩尔线程发布夸娥 3.0 十万卡智算集群支持超大规模训练](#item-tech-news-9) ⭐️ 8.0/10
10. [深度学习工程师的心态与行业观察](#item-tech-news-10) ⭐️ 7.0/10
11. [时隔 38 年莫里斯蠕虫原始源代码终被找回](#item-tech-news-11) ⭐️ 7.0/10
12. [检查 Claude Desktop 是否在您的电脑上运行了隐藏的设备检查](#item-tech-news-12) ⭐️ 7.0/10
13. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-13) ⭐️ 7.0/10
14. [谷歌工程师用 Rust 语言实验性重写 Chrome 顶部界面](#item-tech-news-14) ⭐️ 7.0/10

**科技博客**
1. [vime v0.4.0 增强跨硬件平台的强化学习训练性能与可靠性](#item-tech-blog-1) ⭐️ 9.0/10
2. [vLLM-Omni 对 MAGI-2 模型的首日支持与推理优化](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [2026 年华尔街市场回顾](#item-finance-news-1) ⭐️ 8.0/10
2. [特朗普称美联储为美国最大敌人并施压降息](#item-finance-news-2) ⭐️ 8.0/10
3. [美国国防部将长鑫存储移出涉军名单](#item-finance-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible 官方注册表 Ansible Galaxy 发生重大安全漏洞](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Ansible Galaxy 官方注册表遭到了重大安全漏洞攻击，自 12 月 7 日以来下载过相关集合的组织必须验证其完整性。此次攻击影响了软件供应链安全，导致官方基础设施受到影响。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是一个用于共享 Ansible 自动化角色和集合的官方社区平台。安全研究人员发现该生产基础设施遭遇攻击，促使社区领导层展开应急响应。

**「影响」** 自 12 月 7 日起通过直接下载、镜像或缓存获取过 Ansible Galaxy 集合的组织，需要立即清查并验证其系统上安装的组件和版本完整性。

**「社区讨论」** 社区成员指出，当前的软件包管理器仓库正处于极高风险之中，并讨论了如何在 Ansible 论坛上检查系统上安装的集合、版本及来源路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#ansible`, `#supply chain`, `#vulnerability`, `#devops`

---

<a id="item-tech-news-2"></a>
### [Linux 手册页项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

核心 Linux 手册页（man-pages）项目因缺乏资金已停止维护。这一变动直接影响了这一被全球开发者和操作系统广泛依赖的权威技术文档的持续更新与维护。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** 手册页是 Unix 及类 Unix 操作系统中不可或缺的软件文档形式，长期为开发者提供系统调用、库函数及命令的详细参考。该项目此前曾由 Michael Kerrisk 长期维护。

**「影响」** 由于失去积极维护，Linux 系统管理员和开发者在未来查阅内核接口、系统调用及标准库函数的最新技术细节时，可能面临文档滞后或缺失的风险。

**「社区讨论」** 社区成员对这一消息深感惋惜，并回顾了该项目长久以来的重要价值。部分评论者还讨论了当前技术文档领域面临的资金困境以及 AI 工具在编写文档时的局限性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Open Source`, `#Documentation`, `#Operating Systems`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 发布：引入抗量子密码学起步措施与大量修复](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 版本现已发布，在历时两个半月的时间里集成了该项目有史以来数量最多的代码变更与漏洞修复。该版本标志着 OpenSSH 项目正式开始应对经典密码学（特别是有限域密码学以及 256 位素数字段的椭圆曲线密码学）日益面临的不确定性。这是该项目针对后量子密码学威胁采取的初步技术回应。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是连接远程服务器最广泛使用的安全外壳协议实现，此前长期依赖基于有限域和椭圆曲线的传统经典密码算法来保障通信安全。随着量子计算理论与相关数学进展的不断推进，传统非对称密码算法正面临未来被量子计算机破解的潜在风险。

**「社区讨论」** 社区讨论对 OpenSSH 转向抗量子密码学表示欢迎，并对该协议终于开始剥离压缩功能等具有潜在密码学风险的历史特性给予了积极评价。此外，部分用户还探讨了有关 Ubuntu 系统的早期抗量子 PPA 预览包及底层随机数生成器的运作保障。

**标签**: `#OpenSSH`, `#Security`, `#Post-Quantum Cryptography`, `#Software Release`, `#Cryptography`

---

<a id="item-tech-news-4"></a>
### [Anthropic 从 Claude 桌面端移除了防欺诈测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 从 Claude 桌面端中移除了一个此前引发争议的防欺诈测试。该测试于 2026 年 12 月 15 日至 27 日期间在 Free、Pro、Max 和 Ultra 账户中运行，影响了少于 10% 的用户，并在被用户发现及引发广泛的隐私担忧后被叫停。Anthropic 表示已删除了测试期间收集的数据。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** Claude 桌面端是 Anthropic 推出的一款允许用户在本地桌面上与 Claude 进行交互的应用程序。此前，该应用因在未明确告知用户的情况下收集设备数据而遭到社区用户的强烈批评。

**「社区讨论」** 社区讨论普遍批评 Anthropic 缺乏道歉和对错误行为的承认，认为其撤下该功能纯粹是因为行为败露。评论者还对官方未明确说明所收集数据的完整范围以及“影响不到 10% 用户”的说法表达了不信任与担忧。

**标签**: `#artificial intelligence`, `#security`, `#privacy`, `#industry news`, `#anthropic`

---

<a id="item-tech-news-5"></a>
### [Starlink 用户终端遭黑客攻破与 SpaceX 漏洞修复纪实](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

一项技术演示详细披露了针对 Starlink 用户终端的安全渗透过程，其中包括利用 TFTP 守护进程中的漏洞。SpaceX 在收到报告的同一天便完成了漏洞修复，并向研究人员发放了 10 万美元奖金，随后邀请他们前往 Redmond 协助加固安全堆栈。这一快速响应和漏洞协同修复流程展现了高效的工程应对能力。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 卫星互联网用户终端作为直接部署在用户侧的复杂嵌入式硬件设备，通常集成了专用的片上系统、复杂的固件以及地面网络通信协议栈。对其进行安全逆向分析需要深入理解其底层硬件架构和启动引导机制。

**「影响」** 使用早期固件版本的 Starlink 终端用户面临硬件级安全漏洞带来的潜在风险，建议及时更新系统以应用官方推送的安全补丁。

**「社区讨论」** 评论者普遍赞赏 SpaceX 在同一天内迅速修复 TFTP 守护进程漏洞的高效作风，并指出其与物联网及路由器厂商的迟钝反应形成鲜明对比。此外，还有讨论关注了研究人员向厂商而非特定军事使用者披露漏洞的选择。

**标签**: `#security`, `#hardware`, `#networking`, `#reverse-engineering`

---

<a id="item-tech-news-6"></a>
### [中国首部人工智能法草案提请全国人大常委会审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

中国首部《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。该草案共 6 章 81 条，从人工智能发展、治理与国际合作等方面作出规定，并要求统筹发展和安全，建立全生命周期的安全风险防治体系、分级分类治理机制及动态适应的监管体系。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 在此之前，中国针对人工智能治理主要通过出台生成式人工智能服务管理暂行办法以及深度合成、算法推荐等配套规定进行局部规范。此次提请审议的人工智能法则是一部综合性、基础性的专门立法，旨在将相关的治理原则与监管机制上升为全国人大常委会审议的正式法律。

**「影响」** 相关行业的企业和开发者需要密切关注草案后续审议进展及最终法律对安全义务与法律责任的具体要求，及时调整合规体系以适应分级分类治理与全生命周期风险防范。

**标签**: `#artificial intelligence`, `#ai regulation`, `#china`, `#policy and ethics`, `#technology law`

---

<a id="item-tech-news-7"></a>
### [Cacti 存在严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

网络监控工具 Cacti 被曝出一个评分为 9.8 的严重漏洞，影响 1.2.0 至 1.2.31 版本。在 nginx 未先检查文件是否存在即交由 PHP-FPM 处理的特定配置下，攻击者可利用该漏洞无需登录即可创建永久管理员账户。目前该漏洞尚无官方修复版本，但概念验证代码已公开，且暂无 CVE 编号，正通过 GHSA-qpc4-4j9q-wc9g 进行跟踪。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款广泛使用的开源网络监控和图表绘制工具，通常与 Web 服务器和 PHP 环境配合部署。当 Web 服务器对动态脚本请求的路径处理不当时，常会引发此类未授权访问或权限绕过漏洞。

**「影响」** 受影响的系统管理员应立即采取缓解措施，包括限制访问权限、为 PHP 处理位置添加文件存在检查、设置 cgi.fix\_pathinfo=0，并仔细审查现有账户与 SNMP 字符串。

**标签**: `#security`, `#vulnerability`, `#cacti`, `#nginx`, `#systems administration`

---

<a id="item-tech-news-8"></a>
### [OpenAI 推出可直接在 iPhone 上构建与预览 iOS 应用的功能](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI 宣布用户现可通过 Codex Cloud 在 iPhone 上直接构建、预览和迭代 iOS 应用，全程无需配置 Xcode。用户只需在端侧描述应用需求，即可在对话旁查看实时预览并修改代码逻辑。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统的 iOS 应用开发通常严重依赖 macOS 桌面端的 Xcode 环境进行代码编写、编译与模拟器预览。Codex Cloud 则将部分开发和构建流程转移至云端，试图打破移动端设备的开发限制。

**「影响」** 这使得开发者和非专业用户无需本地配置复杂的开发环境，即可直接在移动设备上快速原型化和迭代 iOS 软件。

**标签**: `#OpenAI`, `#iOS Development`, `#Cloud Tools`, `#Artificial Intelligence`, `#Software Engineering`

---

<a id="item-tech-news-9"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群支持超大规模训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布了夸娥 3.0 十万卡超级智算集群。官方称该集群支持 10 万亿参数以上的 AI 训练，拥有 240 EFLOPS 的 AI 算力、25PB 系统内存及 350PB 存储。系统采用十万卡单体液冷超节点设计，官方公布的运行稳定性在 95%以上，系统功率为 185MW，并配套发布了包含 KUAE Insight 和 SimuMax 等工具的 AI 训练套件。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 随着大语言模型与多模态 AI 向万亿参数及更大规模演进，单机算力已无法满足需求，构建包含数万张加速卡的超大规模智算集群成为行业提升训练吞吐与稳定性的关键技术路线。

**「影响」** 该集群的发布为国内超大规模 AI 模型训练提供了新的国产硬件基础设施选项，配合配套的训练套件，有助于开发者在强化学习等复杂场景下开展 10 万亿参数模型的高效训练。

**标签**: `#artificial intelligence`, `#hardware`, `#computer systems`, `#china tech`, `#ai infrastructure`

---

<a id="item-tech-news-10"></a>
### [深度学习工程师的心态与行业观察](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一篇关于深度求索（DeepSeek）工程师视角的分析文章引发了广泛关注，展现了非西方技术中心现代人工智能开发的文化背景与心理状态。讨论主要围绕文章的基调、翻译准确性以及其中流露出的地缘政治背景下的行业压力展开。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 随着人工智能技术的快速演进，全球各大实验室的工程师在不同文化、资源和政策环境下承担着高强度的工作压力，这促使外界开始审视不同地区开发者的心境与大模型发展路线的差异。

**「社区讨论」** 社区讨论集中在原文的翻译细节及其反映出的心理状态上。有评论指出，原话中关于“人类黄金时代”的中文表达带有“错觉”的暗色调，比部分流传的译文更为悲观；另有读者对这种迥异于西方 AI 工程师的视角表示惊讶或反思。

**标签**: `#artificial intelligence`, `#deepseek`, `#machine learning`, `#industry analysis`, `#software engineering`

---

<a id="item-tech-news-11"></a>
### [时隔 38 年莫里斯蠕虫原始源代码终被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

研究人员在时隔 38 年后，成功追踪并找回了历史上著名的莫里斯蠕虫（Morris Worm）的原始源代码。此前，由于种种原因，研究人员从未直接审阅过其最初的源码。目前该代码已公开发布，供安全研究与历史分析使用。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫于 1988 年 11 月 2 日被释放到互联网上，是计算机安全史上最早且最具影响力的恶意软件之一。尽管过去有许多关于该蠕虫的技术报告和分析文章，但其最初的完整源代码长期以来未曾公开面世。

**「影响」** 源代码的公开为计算机安全史研究人员和开发人员提供了直接分析该基础恶意软件实现细节的机会，但由于其恶意属性，相关人员在处理或运行该代码时仍需采取严格的安全防范措施。

**「社区讨论」** 社区讨论了作者在搜寻过程中是否曾联系过罗伯特·莫里斯本人，同时有网友分享了包含该源代码的存档链接，并提醒注意潜在的安全防护限制。

**标签**: `#security`, `#history`, `#malware`, `#open source`

---

<a id="item-tech-news-12"></a>
### [检查 Claude Desktop 是否在您的电脑上运行了隐藏的设备检查](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

一款新发布开源工具允许用户检查 Claude Desktop 是否在其计算机上执行了未公开的设备检查。该工具的出现引发了社区对软件遥测技术和用户隐私保护的强烈讨论。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** Claude Desktop 是 Anthropic 推出的官方桌面端应用，可让用户在本地计算机上与 Claude AI 助手进行交互。桌面应用程序有时会包含用于遥测、设备指纹识别或反滥用检查的后台程序。

**「影响」** 受影响的用户可以使用该开源工具自行检查本地系统，以确认是否存在未明确告知的设备检查行为。

**「社区讨论」** 评论区对这种隐藏行为是否违法以及它与常规“回传遥测”（call-home telemetry）的区别产生了争论。部分用户批评 Anthropic 的隐私透明度不足，另一些用户则认为现代操作系统上的多数应用程序都会收集类似信息。

**标签**: `#artificial intelligence`, `#software engineering`, `#security`, `#privacy`, `#open source`

---

<a id="item-tech-news-13"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

12 月 28 日，宇树在 X 宣布完全开源 Dex5-S 灵巧手的转笔与视觉遥操作技能，相关代码已托管至 GitHub。其中，视觉遥操作功能通过摄像头捕捉手部骨架，可将动作实时映射至 22 自由度机器手，实测反馈延迟在 2 至 3 毫秒之间，并支持校准、暂停、录制以及切换摄像头等操作。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 人形机器人与仿生灵巧手通常需要复杂的底层控制算法来实现高精度的手部操作。视觉遥操作与动态技能（如转笔）是机器人具身智能研究中的关键难点，以往多依赖高成本的专用外设或闭源系统。

**「影响」** 此举为机器人研究人员和开发者提供了低延迟、易上手的开源控制方案，有助于降低灵巧手视觉遥操作及动态操作技能的开发与测试门槛。

**标签**: `#Robotics`, `#Open Source`, `#Hardware`, `#Artificial Intelligence`

---

<a id="item-tech-news-14"></a>
### [谷歌工程师用 Rust 语言实验性重写 Chrome 顶部界面](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师在 Chromium 代码评审中提交了两份独立的 Rust 界面原型，正尝试用 Rust 重写 Chrome 浏览器包括标签页、地址栏和工具栏在内的顶部界面。这些原型覆盖 Windows、macOS、Linux 和 ChromeOS 平台，工具栏原型默认关闭，且两者均未合入正式版本。与此同时，谷歌也在探索使用 HTML、CSS 和 TypeScript 实现顶层界面，而核心的 Blink 引擎与 V8 引擎并不在此次重写范围内。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 浏览器的核心架构长期基于 C++ 开发，而浏览器顶层界面与底层渲染引擎的解耦为引入新语言和技术栈提供了可能。随着内存安全性在大型系统软件中日益受到重视，大厂正逐步在部分模块中探索 Rust 等现代语言的应用。

**「影响」** 早期测试表明，使用新方案重写后的标签页在启动时会慢约 13 至 14 毫秒。由于相关原型尚未合入且存在多种技术路线评估，普通用户暂不会受到直接影响。

**标签**: `#Rust`, `#Chrome`, `#Chromium`, `#Software Engineering`, `#Browser Architecture`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vime v0.4.0 增强跨硬件平台的强化学习训练性能与可靠性](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在大语言模型强化学习（RL）训练中，随着模型规模和 rollout 集群的扩展，流水线中的重量同步、请求调度以及 rollout 效率往往会成为整体训练的严重瓶颈。传统的全量同步和单一调度方式难以适应复杂的分布式多节点环境，亟需更高效的异步架构与通信优化。

**「方案」** 作者介绍的 vime v0.4.0 引入了分布式全异步 rollout，通过全局调度器在 Ray 节点间分摊请求调度，并利用 PipelineRL 在权重同步期间暂停解码并保留 KV 缓存，从而使 rollout 时间缩短 15.15%、端到端吞吐量提升 19.22%。在权重更新方面，vime 借助 vLLM 原生 Weight Transfer 框架解耦了协调与传输，并通过稀疏增量同步机制比对分片位图，仅传输变更的数值与索引，使平均有效载荷大幅降低 99.33%，同步时间缩短 60.2%。此外，该版本支持在线投机解码（如 DSpark 和 EAGLE3），其实验表明在线更新使草稿模型能更好地跟进演进中的策略，显著提升了生成速度与接受率。最后，通过 Weight Checker、Trace Replay 等一致性诊断工具以及针对 Ascend NPU 和 AMD ROCm 的原生硬件支持，进一步保障了跨平台训练的可靠性与稳定性。

**「启示」** vime v0.4.0 表明，通过分布式异步调度、稀疏增量同步以及在线投机解码的深度协同，能够有效突破大模型强化学习训练中的基础设施瓶颈。这为在多样化硬件平台上实现高效、稳定的分布式 RL 训练提供了切实可行的架构范例。

**标签**: `#reinforcement learning`, `#distributed systems`, `#llm inference`, `#speculative decoding`, `#model optimization`

---

<a id="item-tech-blog-2"></a>
### [vLLM-Omni 对 MAGI-2 模型的首日支持与推理优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 随着 Sand.ai 推出包含 482B 参数的混合专家（MoE）扩散模型 MAGI-2，如何高效运行这一支持视频与立体音频同步生成的超大规模模型成为了系统工程的一大挑战。由于传统架构在处理海量参数、多模态长序列以及高带宽内存需求时往往捉襟见肘，因此需要专门针对硬件加速和内存占用的优化方案。

**「方案」** vLLM-Omni 团队通过引入多项底层与架构级优化实现了对 MAGI-2 的首日支持。作者指出，通过 Ulysses 并行策略将专家层按路由头进行分片，使得各工作节点能够本地选择专家并合并输出，从而有效降低了通信开销。在精度优化方面，利用 FlashInfer 后端将路由专家从原生 BF16 切换至 MXFP8 或 NVFP4 格式，大幅压减了峰值 GPU 内存占用，同时保持了相近的生成耗时。此外，针对注意力计算与显存传输的瓶颈，文章探讨了稀疏注意力机制（如 Sol-Attn 与 EagleQBSA）以及分布式层级卸载（DLO）等策略，在不同硬件平台上实现了显著的吞吐提升与延迟缩减。

**「启示」** 该文章表明，通过组合运用量化精度、专家并行分片以及稀疏注意力等系统级优化，能够让超大规模 MoE 扩散模型在现代硬件集群上高效落地。这些工程实践为未来多模态大模型的分布式推理和内存优化提供了极具价值的参考范例。

**标签**: `#Diffusion Models`, `#Mixture of Experts`, `#vLLM`, `#Model Inference`, `#Hardware Acceleration`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年华尔街市场回顾](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

华尔街在 2026 年经历了人工智能热潮起伏、地缘政治引发的能源危机以及美联储货币政策转向等重大挑战。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2 年初爆发的伊朗战争导致全球能源运输受阻，同时由于通货膨胀率持续高于 2%的目标，美联储在 9 月重启加息，将基准隔夜借贷利率上调至 4.00%至 4.25%的目标区间。

**标签**: `#Stock Market`, `#Artificial Intelligence`, `#Energy Markets`, `#Federal Reserve`, `#Macroeconomics`

---

<a id="item-finance-news-2"></a>
### [特朗普称美联储为美国最大敌人并施压降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统特朗普将美联储称为该国“最危险的敌人”，并在此前美联储于 2026 年 12 月 9 日将联邦基金利率上调 25 个基点至 4%至 4.25%之后，再次公开施压要求降低利率。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 美联储作为负责制定美国货币政策的中央银行，在 11 月通胀率录得 3.7%且高于 2%目标的情况下，以通胀过高为由进行了加息，引发了行政部门对借贷成本高企的强烈不满。

**「影响」** 白宫与负责维持物价稳定的独立中央银行之间持续升级的政治冲突，加剧了市场对美国货币政策独立性及未来借贷成本走向的不确定性。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Inflation`, `#U.S. Economy`

---

<a id="item-finance-news-3"></a>
### [美国国防部将长鑫存储移出涉军名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 8.0/10

美国国防部宣布将中国芯片制造商长鑫存储移出依据第 1260H 条设立的“中国军事企业”名单。此次调整是根据美国联邦上诉法院今年 8 月的一项法院判决作出的。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 被列入该名单的企业通常会面临声誉受损及潜在的商业限制。国防部表示，此次移除是为遵循法院在相关案件中的判决，但不妨碍其未来以其他理由重新将其列入名单。

**标签**: `#US-China Relations`, `#Semiconductors`, `#Regulatory Policy`, `#CXMT`

---
{% endraw %}
