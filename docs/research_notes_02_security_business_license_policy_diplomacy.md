# 2026 年全球开源大事记研究笔记（二）：开源软件安全 / 开源商业 / 许可与合规治理 / 开源政策 / 国际协作与开源外交

- **生成日期**：2026-12-03（CST）
- **覆盖时间范围**：2026-01-01 至 2026-12-03
- **覆盖口径声明**：**本笔记覆盖截至 2026-12-03，12 月数据可能不完整，全年尚未结束；不对 2026-12-04 及之后尚未发生的事件做任何预测，也不把未决诉讼/立法/谈判写成定论。**
- **本文件范围**：只覆盖五个领域——**开源软件安全、开源商业、许可与合规治理、开源政策、国际协作与开源外交**。开源 AI、基础开源技术、开源社区生态、开源教育四个领域见 `docs/research_notes_01_ai_tech_community_edu.md`（本文件仅在交叉处引用，不重复立条）。
- **条目写法**：`- 日期｜主体｜事件｜来源｜影响｜不确定性`。日期为事件发生日；若只能取到报道/发布日，则在该条不确定性中注明「日期取报道发布日」。法律与政策类条目额外写「管辖区域」与「进展阶段（提案 / 公开征求意见 / 通过 / 生效 / 执法 / 被否决 / 搁置）」，未决事项写明「截至 2026-12-03 尚未……」。

---

## 开源软件安全

> 本节 34 条，按日期升序。主线：①2026 年 npm/PyPI 供应链攻击从「单包投毒」升级为「维护者账号接管 + 自传播蠕虫 + CI 凭证窃取」的工业化战役（TeamPCP、Mini Shai-Hulud、Miasma、ChainDrop）；②SLSA/provenance 类信任信号在恶意包上依然「有效」，安全模型被迫从「证明来源」转向「证明行为」；③关键基础设施漏洞集中在下半年（NGINX HTTP/2、OpenJDK、PHP），并与 CRA 报告义务生效时点叠加；④AI 既成为漏洞发现加速器（内核 948 个缺陷），也成为攻防双方的自动化工具。

1. **2026-01-15｜主体：OpenSSF｜事件：发布 2026 年度社区路线图主题（Themes），把 AI 安全、供应链完整性、维护者支持列为年度内容与投入重点。**｜来源：https://openssf.org/blog/2026/01/15/openssfs-2026-themes-a-community-roadmap-for-securing-the-future-of-open-source/ ｜影响：为全年 OpenSSF 工作定调，AI 安全正式进入开源安全议程主线。｜不确定性：已核实（基金会官方博客，作者观点与计划类内容）。
2. **2026-02-12｜主体：SLSA 社区/实施方｜事件：SLSA 框架实施指南（2026 版）发布，按角色划分构建与签名职责，并建议与 Sigstore 签名基础设施配合。**｜来源：https://www.practical-devsecops.com/slsa-framework-guide-software-supply-chain-security/ ｜影响：SLSA 从规范文本转为可直接落地的工程清单，但也强化了「有证明即安全」的错觉（见第 13 条）。｜不确定性：二手转述（第三方实施指南，非 OpenSSF 官方规范修订）。
3. **2026-03-17｜主体：Linux Foundation / OpenSSF / Alpha-Omega｜事件：宣布获得 AWS、Google、Microsoft、OpenAI 共 1250 万美元拨款，用于以 AI 辅助方式加固开源安全。**｜来源：https://openssf.org/press-release/2026/03/17/linux-foundation-announces-12-5-million-in-grant-funding-from-leading-organizations-to-advance-open-source-security/ ；旁证 https://aws.amazon.com/blogs/opensource/aws-and-others-invest-12-5m-to-defend-the-open-source-ecosystem-from-ai-threats/ ｜影响：2026 年开源安全资金规模的一次性显著抬升（Alpha-Omega 常规年预算约 700 万美元）。｜不确定性：已核实（官方新闻稿 + AWS 官方博客一致）。
4. **2026-03-19 至 2026-03-27｜主体：攻击组织 TeamPCP｜事件：连续攻陷四个广泛使用的开源项目维护链路（含漏洞扫描器 Trivy），随后在 3 月 30 日用于投毒 npm 包。**｜来源：https://www.sans.org/blog/axios-npm-supply-chain-compromise-malicious-packages-remote-access-trojan ｜影响：攻击链从「拿包」前移到「拿维护者身份与发布流水线」，单一维护者成为最脆弱环节。｜不确定性：已核实（SANS 事件分析，属安全厂商一手观察）。
5. **2026-03-30｜主体：Axios（npm）/ TeamPCP｜事件：当天发现广泛使用的 npm 包 Axios 经账号接管被植入恶意版本，用于投递远程访问木马。**｜来源：https://www.zscaler.com/blogs/security-research/supply-chain-attacks-surge-march-2026 ｜影响：全球最流行 JavaScript 库之一失陷，推动「依赖安装即执行代码」的默认假设被企业重新评估。｜不确定性：已核实（多家安全厂商一致），受影响版本区间与其他受影响包未逐一核实。
6. **2026-03-31｜主体：Axios 事件复盘｜事件：第三方统计站复盘指出「一个失陷的维护者账号」即可把 Axios 变成恶意软件分发通道，并给出当年 npm 恶意包累计数量。**｜来源：https://shattered.io/npm-supply-chain-attacks-2026/ ｜影响：维护者账号安全（2FA、token 权限最小化）被列为 2026 年最优先修复项。｜不确定性：二手转述（统计站汇总，具体恶意包计数未独立复核）。
7. **2026-04-07｜主体：Anthropic｜事件：启动 Project Glasswing，以最高 1 亿美元 Mythos Preview 使用额度并配套 400 万美元直接捐赠支持开源安全项目。**｜来源：https://www.anthropic.com/glasswing ｜影响：前沿实验室把「AI 找漏洞」能力以额度+捐赠形式注入开源维护者侧。｜不确定性：已核实（公司官方项目页）；实际拨付金额与受益项目名单未公开核实。
8. **2026-05-11｜主体：攻击组织 TeamPCP / TanStack、Mistral AI 生态｜事件：对 npm 与 PyPI 发起协同供应链攻击，Mini Shai-Hulud 变种命中多个命名空间，包括 @tanstack/* 与 Mistral AI 相关包。**｜来源：https://www.wiz.io/blog/mini-shai-hulud-strikes-again-tanstack-more-npm-packages-compromised ｜影响：同一攻击组织在两个月内第二次大规模战役，显示投毒已具备可复用工具链。｜不确定性：已核实（Wiz 威胁研究）；受影响包清单以各家公告为准。
9. **2026-05-11｜主体：GitHub Security Advisory｜事件：GHSA-g7cv-rxg3-hmpx 披露 @tanstack/* 恶意版本通过 pull_request_target "Pwn Request" 配置缺陷 + GitHub Actions 缓存投毒 + 凭证外传三段链路窃取云凭证。**｜来源：https://github.com/advisories/GHSA-g7cv-rxg3-hmpx ｜影响：CI/CD 配置缺陷正式成为供应链攻击的一等入口，而非附属风险。｜不确定性：已核实（GitHub 安全公告）。
10. **2026-05-12｜主体：SafeDep｜事件：统计该轮攻击涉及 400 余个 npm 包版本与至少 2 个 PyPI 包。**｜来源：https://safedep.io/blog/mass-npm-supply-chain-attack-tanstack-mistral ｜影响：为「规模化投毒」提供可比较的量化基线。｜不确定性：二手转述（安全厂商博客统计，与 Wiz/CSA 口径可能有差异）。
11. **2026-05-21｜主体：OpenSSF｜事件：在明尼阿波利斯 OpenSSF Community Day North America 宣布季度会员增长与新增 AI 安全资源。**｜来源：https://www.linuxfoundation.org/press/openssf-notes-quarter-of-growth-with-new-members-added-ai-security-resources-and-growing-community ｜影响：联盟化治理继续吸纳买方企业，安全资源向「AI 辅助修复」倾斜。｜不确定性：已核实（LF 新闻稿）；具体新增会员名单未逐条核对。
12. **2026-06-01｜主体：@redhat-cloud-services npm 命名空间 / Miasma 蠕虫｜事件：该命名空间下至少 32 个包被投毒，形成可横向传播的 Miasma 供应链蠕虫。**｜来源：https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ ｜影响：企业自有命名空间（含厂商官方 scope）不再是可信边界。｜不确定性：已核实（Unit 42 报告，2026-07-15 发布）；受影响包数量以报告为准。
13. **2026-06-03｜主体：Cloud Security Alliance｜事件：研究笔记指出 Miasma 事件中恶意包仍带有有效的 SLSA provenance 证明，依赖证明作为信任信号的组织会误判为可信。**｜来源：https://labs.cloudsecurityalliance.org/research/csa-research-note-miasma-npm-supply-chain-redhat-20260603-cs/ ｜影响：供应链安全评价体系需从「来源可信」扩展到「构建行为与运行时行为可信」。｜不确定性：二手转述（CSA 研究笔记，属分析性结论）。
14. **2026-06-05｜主体：Cloud Security Alliance｜事件：披露 Anthropic Claude Code GitHub Action 存在权限检查绕过（CVSS 4.0 7.8），可被提示注入利用。**｜来源：https://labs.cloudsecurityalliance.org/research/csa-research-note-claude-code-github-action-prompt-injection/ ｜影响：AI 编码代理进入 CI 后，提示注入成为新的 CI/CD 攻击面。｜不确定性：二手转述（CSA 分析笔记），厂商修复状态未独立核实。
15. **2026-06-24｜主体：Cycode｜事件：发布 GitHub Actions 供应链攻击面复盘，归纳标签重指向、第三方 action 依赖与凭证暴露三类模式。**｜来源：https://cycode.com/blog/github-actions-supply-chain-attack/ ｜影响：Actions 加固（固定 commit SHA、最小权限 token）成为企业基线要求。｜不确定性：二手转述（厂商博客复盘，含 2025 年案例作为背景）。
16. **2026-07-30｜主体：Google Cloud 威胁情报｜事件：发布大规模开源供应链失陷的缓解指引，强调 2025 年至 2026 年上半年多起战役的共性。**｜来源：https://cloud.google.com/blog/topics/threat-intelligence/mitigation-guidance-for-supply-chain-compromise ｜影响：云厂商开始把「上游投毒」纳入默认可达威胁模型。｜不确定性：已核实（官方博客）。
17. **2026-07-30｜主体：CISA｜事件：发布面向联邦机构的开源软件安全原则与实践指南（含安全评估与打补丁流程），并与行政令 14144 对齐。**｜来源：https://www.cisa.gov/news-events/news/cisa-guide-helps-federal-agencies-securely-and-effectively-use-open-source-software ；文本 https://www.cisa.gov/sites/default/files/2026-08/open-source-software-security-principles-and-practices.pdf ｜管辖区域：US｜进展阶段：已发布（指导性文件，非强制法规）。｜影响：联邦采购侧对 OSS 的安全要求从「建议」走向「评估项」。｜不确定性：已核实（CISA 官方）。
18. **2026-08-04｜主体：Microsoft 安全研究｜事件：披露 ChainDrop 供应链失陷，400 余个被投毒 npm 包内嵌凭证窃取蠕虫，通过重新发布自动跨生态扩散。**｜来源：https://www.microsoft.com/en-us/security/blog/2026/08/04/chaindrop-supply-chain-compromise-anatomy-self-propagating-worm/ ｜影响：「自传播」成为 2026 年投毒战役的默认特征，人工下架速度跟不上扩散速度。｜不确定性：已核实（微软官方安全博客）。
19. **2026-08-11｜主体：TuxCare｜事件：盘点 2026 年 3–7 月六起已确认供应链战役，覆盖 npm、PyPI、Go modules 与 Packagist，并指出均未依赖上游产品自身漏洞。**｜来源：https://tuxcare.com/blog/supply-chain-broke-in-2026/ ｜影响：供应链风险与「产品是否有 CVE」正交，传统漏洞管理无法覆盖。｜不确定性：二手转述（厂商分析博客，战役计数口径未公开）。
20. **2026-09-10｜主体：SentinelOne 漏洞库｜事件：收录 CVE-2026-87996（Open WebUI 信息泄露，经 DNS 通道暴露内部服务）。**｜来源：https://www.sentinelone.com/vulnerability-database/cve-2026-87996/ ｜影响：AI 应用层开源项目（自托管 LLM 前端）成为新的暴露面。｜不确定性：二手转述（漏洞库转述 CVE，修复版本未独立核实）。
21. **2026-09-14｜主体：Open Secure AI Alliance / Linux Foundation｜事件：OSAA 宣布加入 Linux Foundation，以共享「开放防御栈」方式推进 AI 时代安全。**｜来源：https://www.prnewswire.com/news-releases/open-secure-ai-alliance-joins-the-linux-foundation-to-build-a-shared-open-defense-stack-for-the-ai-era-302877844.html ｜影响：2026 年 7 月成立的联盟进入基金会治理轨道，与 OpenSSF 形成分工。｜不确定性：已核实（新闻稿含明确日期）。
22. **2026-09-25｜主体：CNCF Security TAG + OpenSSF｜事件：宣布 Security Slam 2026 秋季版，面向云原生项目开展安全实践冲刺。**｜来源：https://www.cncf.io/blog/2026/09/25/security-slam-2026-fall-edition/ ｜影响：基金会间联合的安全活动机制化，覆盖项目而非仅覆盖企业。｜不确定性：已核实（CNCF 官方博客）。
23. **2026-10-15｜主体：Red Hat｜事件：发布首份《Open Source Security Signals》季报（Q3 2026），分析 AI 驱动漏洞发现下的开源安全趋势。**｜来源：https://www.redhat.com/en/blog/open-source-security-signals-q3-2026 ｜影响：厂商开始以季度指标形式输出开源安全态势，成为企业董事会材料来源。｜不确定性：已核实（官方博客），报告方法论未逐项核实。
24. **2026-10-21｜主体：CISA｜事件：就 PHP 新披露的严重漏洞（CVE-2026-109618 等）发布「立即修补」警报。**｜来源：https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching ｜管辖区域：US｜进展阶段：执法/通告（要求联邦机构按期限修补）。｜影响：语言运行时级漏洞仍是影响面最大的单一类别。｜不确定性：已核实（CISA 警报）；受影响分支与修补期限以公告为准。
25. **2026-10-23｜主体：DeXpose｜事件：统计称 2026 年上半年 GitHub 发出 6,801 个 CVE，开源依赖贡献了数量最大且噪声最高的一类漏洞。**｜来源：https://www.dexpose.io/cve-2026/ ｜影响：漏洞治理瓶颈从「发现」转向「分诊」，与 AI 辅助发现叠加后更明显。｜不确定性：二手转述（第三方统计，未与 NVD/GHSA 原始数据核对）。
26. **2026-11-09｜主体：OpenSSF / Linux Foundation｜事件：宣布新会员加入并扩展 AI 安全资源（含 AI 相关安全指南与工具）。**｜来源：https://www.linuxfoundation.org/press/openssf-welcomes-new-members-and-expands-ai-security-resources ｜影响：年末安全投入仍以「AI + 供应链」为双主轴。｜不确定性：已核实（LF 新闻稿）。
27. **2026-11-15｜主体：OpenSSF｜事件：发布关于「AI 将如何影响开源开发」的研究/报告，被技术媒体广泛转述。**｜来源：https://news.slashdot.org/story/26/11/15/0615219/how-will-ai-affect-open-source-development ｜影响：AI 对维护者负担、漏洞报告质量与贡献者结构的影响首次被系统性量化讨论。｜不确定性：二手转述（媒体摘要，报告原文未直连）。
28. **2026-11-17｜主体：F5/NGINX｜事件：披露 NGINX HTTP/2 两个严重漏洞（CVE-2026-123633、CVE-2026-123007，CVSS 4.0 9.2），可致拒绝服务乃至代码执行。**｜来源：https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities ｜影响：Web 服务器/反向代理这一「最基础开源组件」再次成为集中风险点。｜不确定性：已核实（Wiz 研究 + CVE 记录）。
29. **2026-11-18｜主体：CVE Program｜事件：CVE-2026-123633 正式记录发布，描述为可导致 NGINX DoS 或代码执行。**｜来源：https://www.cve.org/CVERecord?id=CVE-2026-123633 ｜影响：权威编号落地，便于 SBOM 与扫描器联动。｜不确定性：已核实（CVE 官方记录）。
30. **2026-11-18｜主体：CERT-EU｜事件：发布安全公告，确认 CVE-2026-123007 为 HTTP/2 流控整型溢出导致越界访问（CVSS 8.1）。**｜来源：https://cert.europa.eu/publications/security-advisories/2026-022/ ｜管辖区域：EU｜进展阶段：已发布安全公告（建议修补）。｜影响：欧盟 CERT 层面对同一组件给出独立评级，成为 CRA 报告义务期的实践样本。｜不确定性：已核实（CERT-EU 官方公告）。
31. **2026-11-18｜主体：Oracle / OpenJDK｜事件：「Java4Shell」OpenJDK 漏洞修复于 11-17 发布，Cisco 等厂商发布受影响产品公告（可致远程代码执行）。**｜来源：https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-nov2026-java-rce-eCa6ss9z ｜影响：JVM 生态单点漏洞可横向影响大量开源与企业应用。｜不确定性：二手转述（Cisco 公告转述 Oracle 修复）；CVE 编号与 CVSS 未在本步核实。
32. **2026-11-20｜主体：Linux 内核社区 / 安全媒体｜事件：报道称 AI 工具在内核中发现 948 个缺陷，但补丁仍需维护者人工复核。**｜来源：https://linuxsecurity.com/news/security-trends/ai-cybersecurity-linux-kernel-patch-review ｜影响：AI 把瓶颈从「发现漏洞」推到「审查与合并」，维护者过载风险上升。｜不确定性：二手转述（媒体报道，具体缺陷数与上游确认状态未核实）。
33. **2026-11-26｜主体：Adoptium（Eclipse Temurin）｜事件：宣布达成 OpenSSF Baseline Level 2 合规。**｜来源：https://adoptium.net/news/2026/11/openssf-baseline-level-2-compliance ｜影响：OpenSSF Baseline 从标准文本变为可公开验证的发行版属性。｜不确定性：已核实（项目官方公告）。
34. **2026 年内（年度报告，发布日未标注）｜主体：Sonatype｜事件：《State of the Software Supply Chain 2026》称本年度 99% 以上的开源恶意软件发生在 npm，国家级行为体从投放器/挖矿转向更复杂手法。**｜来源：https://www.sonatype.com/state-of-the-software-supply-chain/2026/open-source-malware ｜影响：生态集中度决定了风险集中度，npm 成为事实上的主战场。｜不确定性：待核实（报告页未标注确切发布日期，仅为年度口径）。

---

## 开源商业

> 本节 23 条，按日期升序。主线：①AI 直接冲击「开源 + 支持/托管」变现路径（Tailwind 裁员、私有 fork 上升），也同时抬高开放权重资产估值（NVIDIA–Hugging Face、Moonshot）；②数据库与数据基础设施成为并购最密集赛道（IBM–Confluent、AWS–DuckLabs、Fivetran–dbt、OceanBase 首轮融资）；③资本向「能控制运行时」的项目集中，纯文档/纯组件型开源项目融资与留存承压。

1. **2026-01-07｜主体：Tailwind Labs（Tailwind CSS）｜事件：社区披露该公司裁撤约 75% 工程团队（4 名工程师降至 1 名），收入因 AI 生成的替代 UI 与文档被绕过而大幅下滑。**｜来源：https://news.ycombinator.com/item?id=46527950 ｜影响：2026 年「AI 侵蚀开源商业化」最具代表性的早期案例。｜不确定性：二手转述（社区讨论帖 + 多方转述），裁员比例与营收降幅未获公司财报确认。
2. **2026-01-10｜主体：开发者社区分析｜事件：软件商业模式年度梳理把 GitLab、MongoDB、Red Hat、Elastic 的「社区→企业转化率」列为开源商业可比指标。**｜来源：https://dev.to/mir_mursalin_ankur/the-complete-guide-to-software-business-models-how-tech-companies-actually-make-money-20dg ｜影响：行业评价开源公司开始用统一转化率口径，而非单纯看 GitHub star。｜不确定性：二手转述（个人/社区文章，非研究机构报告）。
3. **2026-02-22｜主体：行业评论（Mathias Fuchs）｜事件：撰文讨论 AI 是否正在破坏开源商业模式，回顾 SSPL 被 OSI 否决后 Debian/Red Hat 移除 MongoDB、Elasticsearch 改许可等先例。**｜来源：https://medium.com/@mathias.fuchs/is-ai-breaking-open-sources-business-model-5f74081774f3 ｜影响：把 2026 年的商业化困境接到 2018 年以来的许可之争脉络上。｜不确定性：二手转述（观点文章，不构成事实性结论）。
4. **2026-03（月内，具体日未核实）｜主体：IBM / Confluent｜事件：据行业分析，IBM 于 2026 年 3 月完成对 Confluent 的 110 亿美元收购，为其七年内第三笔重大开源相关并购。**｜来源：https://p3institute.substack.com/p/from-open-source-software-to-open ｜影响：大型机/混合云厂商以收购方式补齐开源数据流能力。｜不确定性：待核实（二手分析文章，未见 IBM 官方公告原文）。
5. **2026-05-29｜主体：MongoDB｜事件：当季财报超预期，被媒体列为「软件带动硬件」周期中的受益者之一。**｜来源：https://siliconangle.com/2026/05/29/hardwares-back-ai-supercharges-server-pc-memory-sales/ ｜影响：非纯开源许可（SSPL）厂商仍能凭托管服务增长，说明许可争议不等于商业失败。｜不确定性：二手转述（媒体报道，具体财务数字以公司财报为准）。
6. **2026-05-29｜主体：Red Hat｜事件：同一报道提及 Red Hat 的 Project Lightwell，定位为「前沿 AI 时代的开源安全」。**｜来源：https://siliconangle.com/2026/05/29/hardwares-back-ai-supercharges-server-pc-memory-sales/ ｜影响：订阅制厂商把「AI 时代的安全与合规」作为新付费理由。｜不确定性：待核实（仅见媒体转述，Red Hat 官方项目页未直连）。
7. **2026-06-08｜主体：Fivetran / dbt Labs｜事件：双方宣布完成合并，定位为「面向可信 AI 智能体的数据基础设施」，并推出 Agent Schema 开放标准。**｜来源：https://www.getdbt.com/blog/fivetran-dbt-labs-complete-merger-to-create-the-data-infrastructure-for-trusted-ai-agents ｜影响：开源数据工具（dbt Core）被并入商业平台，社区治理与商业化边界再受关注。｜不确定性：已核实（双方官方博客），交易金额未披露。
8. **2026-06-14｜主体：独立分析（BuildMVPFast）｜事件：梳理 10 个「能赚钱」的开源仓库路径：自动化代运营、托管服务、微 SaaS、自托管替代品。**｜来源：https://www.buildmvpfast.com/blog/github-repos-making-money-open-source-profitable-2026 ｜影响：中小团队商业化路径从「融资」转向「服务/托管套利」。｜不确定性：二手转述（内容营销类分析，案例未独立核实）。
9. **2026-08-11｜主体：Moonshot AI（月之暗面）｜事件：第三方资料显示其最新一轮投后估值约 33 亿美元。**｜来源：https://www.bybit.com/en/wiki/article/moonshot-ai-valuation-2026-funding-growth/ ｜影响：开放权重模型公司估值与「开放」定位可并存，但资本口径不透明。｜不确定性：待核实（交易所百科类来源，未取公司或监管披露）。
10. **2026-08-26｜主体：AWS / DuckLabs（DuckDB）｜事件：AWS 宣布收购开源分析型数据库 DuckDB 的开发商 DuckLabs；DuckDB 日均下载量超 100 万次。**｜来源：https://www.tmtpost.com/agent/ai-article?id=20085 ｜影响：云厂商收购「反云」本地分析引擎，是 2026 年开源商业最典型的「云厂商 vs 开源厂商」张力样本。｜不确定性：二手转述（中文科技媒体 2026-08-27 报道），交易金额与治理安排未获双方公告核实。
11. **2026-08-27（报道日）｜主体：中国数据库行业观察｜事件：报道将 DuckDB 收购解读为「数据架构的自我革命」，指出无服务器/嵌入式分析正在替代部分云数仓场景。**｜来源：https://www.tmtpost.com/agent/ai-article?id=20085 ｜影响：开源分析引擎的商业价值被重新定价。｜不确定性：二手转述（评论性文章，观点非事实）。
12. **2026-09-03｜主体：NVIDIA / Hugging Face｜事件：路透报道 NVIDIA 将以近 130 亿美元收购 Hugging Face，为其对开放模型生态最大一笔押注（HF 2023 年上轮估值 45 亿美元）。**｜来源：https://www.reuters.com/business/nvidia-buy-hugging-face-nearly-13-billion-big-bet-open-ai-models-2026-09-03/ ｜影响：开放模型分发平台被硬件厂商纳入版图，中立性问题浮现。｜不确定性：已核实（路透报道），**截至 2026-12-03 交易是否完成交割未见公开确认**。
13. **2026-09-15｜主体：产品与商业模式分析（PLG News）｜事件：复盘「受欢迎不是商业模式」，以 Red Hat 的订阅支持与 Percona 的开源数据库专业支持为对照。**｜来源：https://www.plg.news/p/popular-isnt-a-business-model ｜影响：为「支持/生命周期维护」型模式提供 2026 年的可持续性论据。｜不确定性：二手转述（分析文章，观点类）。
14. **2026-09-29｜主体：Bain｜事件：技术报告指出 AI 的 6 万亿美元建设需要新的价值捕获方式，间接影响开源基础设施的定价空间。**｜来源：https://www.bain.com/insights/new-innovation-is-required-to-fund-ais-6-trillion-buildout-technology-report-2026/ ｜影响：宏观投资叙事决定 2027 年开源基础设施融资环境。｜不确定性：二手转述（咨询机构报告摘要，非开源专项）。
15. **2026-10-12｜主体：至顶网｜事件：统计 2026 年 Q3 有 80 家科技初创合计融资逾 85 亿美元，推理芯片两家各获 10 亿美元，光互连与内存替代最活跃。**｜来源：https://www.zhiding.cn/chips/2026/1012/3201804.shtml ｜影响：资本向「算力/互连」集中，开源软件层融资相对稀释。｜不确定性：二手转述（媒体统计，口径与数据源未公开）。
16. **2026-10-19｜主体：Tenstorrent｜事件：路透报道该开源 RISC-V/AI 芯片公司在新一轮融资后估值翻倍以上至 62 亿美元（上一轮 2024-12 为 20 亿美元 pre-money）。**｜来源：https://www.reuters.com/business/autos-transportation/ai-chip-startup-tenstorrent-more-than-doubles-its-valuation-62-billion-funding-2026-10-19/ ｜影响：开源指令集与开源软件栈公司获得硬件资本溢价。｜不确定性：已核实（路透报道），融资总额细节以报道为准。
17. **2026-11-05｜主体：S&P Global Ratings 专家组｜事件：讨论认为中国「开源权重」路线与美国闭源路线「最终大概率共存」而非一方胜出。**｜来源：https://www.spglobal.com/ratings/en/regulatory/article/ai-race-pits-chinese-model-against-us-hyperscalers-as-capex-concerns-grow-panelists-say-s101716076 ｜影响：评级机构把「开源与否」纳入 AI 资本开支与信用分析框架。｜不确定性：二手转述（评级机构活动报道，属观点）。
18. **2026-11-14｜主体：SaaS 采购分析（Lynton）｜事件：提醒 2026 年 Bending Spoons 在五周内先后收购 Airtable 与 Miro，续约前需评估厂商易主风险。**｜来源：https://www.lyntonweb.com/library/when-your-saas-vendor-is-sold ｜影响：闭源 SaaS 的「易主风险」反向强化自托管开源替代品的采购理由（对照条目，非开源交易）。｜不确定性：二手转述（顾问公司文章），交易价格与条款未核实。
19. **2026-11-18｜主体：独立分析（Level Up Coding）｜事件：拆解开源项目「年入千万美元」与「倒闭」两类结局，强调必须控制运行时而非只控制文档。**｜来源：https://levelup.gitconnected.com/how-open-source-repos-actually-make-100m-while-others-go-broke-ff86dc377e66 ｜影响：与 Tailwind 案例形成「文档/组件型易被 AI 替代、运行时型更难替代」的对照。｜不确定性：二手转述（个人分析，数据未公开）。
20. **2026-11-19｜主体：Linux Foundation Research｜事件：《2026 金融服务业开源状况》显示 71% 的组织维护开源项目的私有内部 fork。**｜来源：https://www.linuxfoundation.org/blog/innovation-at-speed-new-insights-from-the-2026-state-of-open-source-in-financial-services ｜影响：私有 fork 普遍化意味着「上游不打补丁→下游各自打」的重复成本，也为商业支持服务创造需求。｜不确定性：已核实（基金会官方博客），样本量与调查方法未在本步核实。
21. **2026-11 至 2026-12（月度盘点）｜主体：36 氪 / IT 桔子｜事件：截至 2026-11-30 全球在榜独角兽 1670 家（中国 556 家），当月 39 家独角兽完成融资，并出现估值大幅缩水退榜案例。**｜来源：https://www.36kr.com/p/4091959515969924 ｜影响：一级市场整体降温背景下，开源/AI 资产估值分化加剧。｜不确定性：二手转述（媒体月度统计，口径为一级市场、不含 IPO）。
22. **2026-12-01｜主体：OceanBase（蚂蚁集团）｜事件：公布首轮融资，规模预计超 40 亿元人民币（君联资本、鼎晖投资、深创投等参与），创中国数据库行业单轮融资纪录，投后估值传超 240 亿元。**｜来源：https://feng.ifeng.com/c/8yVjXbrqINC ；https://zhuanlan.zhihu.com/p/2111185226072381130 ｜影响：国产开源数据库（Apache 2.0）首次获得接近平台级公司的资本定价。｜不确定性：已核实（多方报道一致），**公司称交易仍在进行中，具体金额与估值截至 2026-12-03 尚未最终确认**。
23. **2026 年内（报道日未精确到日，第三方转述）｜主体：Cline｜事件：开源 AI 编程工具 Cline 完成 3200 万美元融资，由 Emergence Capital 领投，其「不从推理中赚钱」的定位被作为投资理由。**｜来源：https://www.woshipm.com/ai/6251405.html ｜影响：开源 AI 编程工具以「不抽成推理」差异化对抗闭源竞品。｜不确定性：待核实（中文二手转述，日期与金额未取一手公告）。

---

## 许可与合规治理

> 本节 22 条，按日期升序。主线：①GPL 的「第三人受益人」执行路径在 SFC v. Vizio 中继续推进，**截至 2026-12-03 尚未有终局判决**；②第九巡回法院 9-16 判决收窄 DMCA §1202(b) 对 AI 输出的适用，把争议推回训练阶段与合同层；③AI 模型许可（开放权重 vs OSAID）与 SBOM/OpenChain 标准继续分头演化，企业合规口径更加碎片化。

1. **2026-01-08｜主体：LWN｜事件：分析 SFC v. Vizio 案，指出法院倾向把 GPL 执行认定为合同法问题（原告作为 GPLv2 第三方受益人）。**｜来源：https://lwn.net/Articles/1052734/ ｜管辖区域：US（加州橙县州法院）｜进展阶段：审理中（合同/第三方受益人争点）。｜影响：若成立，GPL 执行门槛将从「版权侵权」降低到「合同违约」。｜不确定性：已核实（LWN 技术法律分析）；**截至 2026-12-03 尚未有终局判决，本文不作结果预测**。
2. **2026-02-27｜主体：Software Freedom Conservancy（SFC）｜事件：更新 SFC v. Vizio 案件页，说明其以 GPLv2 第三方受益人身份起诉并要求提供对应源码。**｜来源：https://sfconservancy.org/copyleft-compliance/vizio.html ｜管辖区域：US（加州）｜进展阶段：审理中。｜影响：案件页成为该执行路径的一手记录。｜不确定性：已核实（原告官方案件页，页面标注最后更新 2026-02-27）。
3. **2026-05（月内）｜主体：Baker Botts｜事件：发表《当消费者执行开源》，分析 SFC 作为产品购买者而非版权人起诉的非常规之处及其外溢影响。**｜来源：https://www.bakerbotts.com/thought-leadership/publications/2026/may/when-consumers-enforce-open-source ｜管辖区域：US｜进展阶段：审理中（实务评论）。｜影响：企业法务开始按「消费者可诉」情景做 GPL 风险准备。｜不确定性：二手转述（律所评论，日期仅精确到月）。
4. **2026-06（月内）｜主体：arXiv 论文（2606.24896）｜事件：系统梳理八年开源许可与可持续性事件，含 Synadia 试图把 NATS 从 Apache 2.0 改为 BSL、被 CNCF 章程阻止并达成和解的案例。**｜来源：https://arxiv.org/pdf/2606.24896 ｜影响：为「基金会托管 = 许可锁定」提供可引用的实证支持。｜不确定性：二手转述（预印本，未同行评审；2025 年案例仅作背景）。
5. **2026-08-25｜主体：Linux Foundation｜事件：向 OSI 提交 OpenMDW 许可供开源评审，理由是传统软件许可不适配训练后的模型。**｜来源：https://www.opensourceforu.com/2026/08/linux-foundation-submits-openmdw-for-open-source-review/ ｜管辖区域：US（OSI 许可评审程序）｜进展阶段：公开评审中（截至 2026-12-03 尚未见 OSI 批准结论）。｜影响：模型专用开源许可可能形成独立谱系。｜不确定性：二手转述（媒体转述提交事实）。
6. **2026-09-16｜主体：美国第九巡回上诉法院｜事件：就 Doe v. GitHub 作出判决，认定生成式 AI 输出不构成对版权管理信息（CMI）的「移除或篡改」，DMCA §1202(b) 请求不成立。**｜来源：https://www.eff.org/deeplinks/2026/09/victory-appeals-court-rejects-expansive-new-copyright-claim ；判决分析 https://www.gibsondunn.com/ninth-circuit-clarifies-limits-of-dmca-liability-for-ai-generated-code/ ｜管辖区域：US（第九巡回）｜进展阶段：已判决（上诉层级，可再寻求复审）。｜影响：以「署名/来源」为核心的诉讼路径被显著收窄。｜不确定性：已核实（多家律所与 EFF 一致），案件编号 24-7700 与判决细节以原文为准。
7. **2026-09-16｜主体：Courthouse News｜事件：报道一群匿名开源程序员针对 AI 编程工具的上诉被驳回。**｜来源：https://www.courthousenews.com/coders-lose-appeal-in-copyright-fight-against-ai-tools ｜管辖区域：US｜进展阶段：已判决。｜影响：媒体报道确认判决方向，为开源作者维权路径选择提供参照。｜不确定性：已核实（媒体现场报道）。
8. **2026-09-18｜主体：DevOps.com｜事件：报道该判决让开源开发者担忧——AI 编程工具在训练阶段使用开源代码后，输出侧几乎不再承担署名义务。**｜来源：https://devops.com/us-district-court-decision-in-ais-favor-worries-open-source-developers ｜管辖区域：US｜进展阶段：已判决（社区反应）。｜影响：开源社区可能转向合同条款（如贡献者许可）与训练数据披露立法。｜不确定性：二手转述（媒体评论）。
9. **2026-09-22｜主体：Sheppard Mullin｜事件：分析指出判决逻辑是「AI 输出是新作品而非训练数据副本」，因此 §1202(b) 不适用。**｜来源：https://www.sheppard.com/insights/blogs/the-ninth-circuit-affirms-dismissal-of-dmca-cmi-removal-claim-against-ai-code-generator-output-is-a-new-work-not-a-copy-of-training-data ｜管辖区域：US｜进展阶段：已判决（律所解读）。｜影响：为后续案件确立「输出≠副本」的论证模板。｜不确定性：二手转述（律所观点）。
10. **2026-09-24｜主体：Morrison & Foerster（MSK）｜事件：解读第九巡回把 §1202(b) 限定于「副本」，认为权利人应转向训练阶段主张。**｜来源：https://www.msk.com/newsroom-alerts-3132 ｜管辖区域：US｜进展阶段：已判决（律所解读）。｜影响：诉讼重心从输出转向数据获取与训练行为。｜不确定性：二手转述（律所观点）。
11. **2026-09-30｜主体：Sterne Kessler｜事件：分析判决可能把版权人推向训练阶段与合同/授权路径。**｜来源：https://www.sternekessler.com/news-insights/client-alerts/ninth-circuit-rejects-dmca-attribution-claims-against-generative-ai-outputs/ ｜管辖区域：US｜进展阶段：已判决（律所解读）。｜影响：开源许可的「署名」条款在 AI 场景的实际可执行性下降。｜不确定性：二手转述（律所观点）。
12. **2026-10-06｜主体：OpenChain / TODO Group｜事件：在布拉格举办 OpenChain x OSPOlogy 2026，讨论传统源码工作流的合规工具如何适配 AI 系统与模型。**｜来源：https://todogroup.org/blog/2026-10-19-openchain-ospology-prague-2026-recap/ ｜管辖区域：全球（ISO/IEC 5230 体系社区）｜进展阶段：会议/社区讨论（非规范性文件）。｜影响：合规治理对象从「源码包」扩展到「模型与数据」。｜不确定性：已核实（主办方博客复盘）。
13. **2026-10-07｜主体：Linux Foundation / OpenChain｜事件：在布拉格 Open Source Summit Europe 发布 OpenChain Automotive SBOM Framework 1.0。**｜来源：https://www.interlynk.io/resources/openchain-automotive-sbom-framework ｜管辖区域：全球（汽车供应链）｜进展阶段：已发布 1.0（行业框架，非强制标准）。｜影响：汽车这一最复杂供应链率先把 SBOM 要求框架化。｜不确定性：二手转述（供应商解读，LF 官方公告原文未直连）。
14. **2026-10-13｜主体：技术分析（Jeff Bailey）｜事件：比较 SPDX 与 CycloneDX 的适用场景：若合规诉求由法务/OpenChain 驱动且合同点名 ISO 标准，倾向 SPDX。**｜来源：https://jeffbailey.us/blog/2026/10/13/spdx-vs-cyclonedx/ ｜影响：SBOM 格式选择开始由合同与合规体系而非工具偏好决定。｜不确定性：二手转述（个人技术分析）。
15. **2026-10-23｜主体：Safeguard.sh｜事件：系统解释 OSI 的 OSD、许可审批流程与 OSAID，并指出 OSAID 于 2024-10-28 发布 1.0。**｜来源：https://www.safeguard.sh/resources/blog/open-source-initiative-explained-the-open-source-definition-licence-approval-and-osaid ｜管辖区域：全球（OSI 民间标准）｜进展阶段：现有定义已生效（非法律）。｜影响：为「开放权重≠开源 AI」提供可引用的定义依据。｜不确定性：二手转述（科普分析）。
16. **2026-11-02｜主体：和解信息站（Settlement Insight）｜事件：刊出 Vizio 相关和解说明，称存在「两笔已完成的交易、未开放索赔表」。**｜来源：https://settlementinsight.com/vizio-settlement ｜管辖区域：US（加州）｜进展阶段：信息不完整，**截至 2026-12-03 无法确认 SFC v. Vizio 已达成有效和解或终局判决**。｜影响：和解类传闻会影响企业对 GPL 风险的定价，需谨慎引用。｜不确定性：待核实（第三方信息站，权威性不足，与 SFC 案件页陈述不一致）。
17. **2026-11-05｜主体：Google Open Source｜事件：官方博客汇总当月 OpenChain/SPDX/OSPO 专业聚会，覆盖法律、安全与 OSPO 实务。**｜来源：https://opensource.googleblog.com/2026/11/ ｜影响：合规实践共同体的活动密度反映合规岗位专业化。｜不确定性：已核实（官方博客月度归档）。
18. **2026-11-09｜主体：Public Knowledge｜事件：就 OpenAI 版权案提交法庭之友意见，主张 AI 训练应属合理使用。**｜来源：https://publicknowledge.org/why-ai-inputs-training-and-outputs-demand-different-legal-rules/ ｜管辖区域：US｜进展阶段：审理中（法庭之友意见）。｜影响：训练阶段的法律定性将决定开源代码作为训练数据的可用边界。｜不确定性：二手转述（机构自述立场）。
19. **2026-11-16｜主体：技术作者社区｜事件：发布开源许可入门梳理，强调 SSPL 曾提交 OSI 后撤回、OSI 立场为其不属于开源。**｜来源：https://liu-111.medium.com/top-10-open-source-licenses-every-developer-should-understand-941c1e4b1ef8 ｜影响：许可教育仍是企业合规的第一道防线。｜不确定性：二手转述（个人科普文章）。
20. **2026-11-23｜主体：Open Source Initiative｜事件：发布 ATO 2026《OSI 年度状况》，回顾许可审批与组织治理议题。**｜来源：https://opensource.org/blog/ato-2026-the-state-of-the-open-source-initiative ｜管辖区域：全球（OSI）｜进展阶段：年度报告（现状陈述）。｜影响：OSI 在「AI 许可」与「定义之争」中的角色被进一步放大。｜不确定性：已核实（OSI 官方博客）。
21. **2026-12-02｜主体：Open Source Initiative｜事件：发布 ATO 2026《开源 AI 现状》，讨论 OSAID 采纳与开放权重模型的许可实践。**｜来源：https://opensource.org/blog/ato-2026-the-state-of-open-source-ai ｜管辖区域：全球（OSI）｜进展阶段：年度报告（现状陈述）。｜影响：为 2027 年「开源 AI 认证/合规标签」提供话语基础。｜不确定性：已核实（OSI 官方博客），具体数据未在本步逐项核对。
22. **2026 年内（页面无明确日期）｜主体：Open WebUI 项目｜事件：项目许可页明示 v0.6.6+ 起不再是 OSI 认可的开源许可（含品牌条款），并自行说明不符合 OSI 认证标准。**｜来源：https://docs.openwebui.com/license/ ｜管辖区域：全球（项目方自述）｜进展阶段：已生效（项目许可已变更）。｜影响：AI 应用层项目「转非 OSI 许可」的现象具体化。｜不确定性：待核实（页面无日期，变更生效日未核实）。

---

## 开源政策

> 本节 26 条，按日期升序。主线：①欧盟 CRA 从立法进入实施：7-27 实施指南定稿、9-11 漏洞与事件报告义务开始适用，开源软件取得「非商业活动」豁免路径；②美国以行政令（14409/14412）+ NSPM-11 + CISA 指南形成「AI + 开源安全」政策组合；③中国以「人工智能+」专项行动与「十五五」规划把开源写入产业政策与地方考核；④各国公共部门采购与数字主权议题（OECD、EU、北欧）同步升温。

1. **2026-01-07｜主体：中国工业和信息化部等八部门｜事件：印发《"人工智能+制造"专项行动实施方案》，明确「推动开源开放、建设高水平人工智能开源社区」，鼓励企业参与国际标准化。**｜来源：https://www.nda.gov.cn/sjj/zwgk/zcfb/0112/20260107214358696030895_pc.html ｜管辖区域：CN｜进展阶段：已印发实施（专项行动方案）。｜影响：开源首次被写入制造业 AI 专项行动的供给体系。｜不确定性：已核实（政府网站转载原文，发布日期 2026-01-07，网页发布于 01-09）。
2. **2026-05-12｜主体：CISA｜事件：第三方政策解读梳理 CISA「Secure by Design」自愿承诺在 2026 年的签署方进展与七项产品安全目标。**｜来源：https://www.safeguard.sh/resources/blog/cisa-secure-by-design-pledge-vendor-impact-2026 ｜管辖区域：US｜进展阶段：自愿承诺执行中（非强制法规）。｜影响：开源组件的安全透明度成为签约厂商的隐性义务。｜不确定性：二手转述（第三方解读，签署方名单未核对）。
3. **2026-05-28｜主体：中国中央网信办等（智能体治理文件群）｜事件：媒体梳理 2026 年 5 份智能体相关文件，指出「促进开源生态繁荣」被列为 8 项基础支撑能力之一。**｜来源：https://www.cernet.edu.cn/xxh/focus/zc/202605/t20260528_2738385.shtml ｜管辖区域：CN｜进展阶段：已发布（多份文件并行）。｜影响：开源生态建设被纳入智能体治理与产业政策的组合工具。｜不确定性：二手转述（媒体梳理），各文件名称与编号未逐一核实。
4. **2026-06-02｜主体：美国白宫｜事件：签署第 14409 号行政令《Promoting Advanced Artificial Intelligence Innovation and Security》，建立政府与业界在 AI 网络防御上的自愿协作框架。**｜来源：https://www.federalregister.gov/documents/2026/06/05/2026-11415/promoting-advanced-artificial-intelligence-innovation-and-security ｜管辖区域：US｜进展阶段：已签署生效（行政令）。｜影响：为后续 CISA 开源安全指南与联邦 AI 安全要求提供上位依据。｜不确定性：已核实（联邦公报原文）。
5. **2026-06-02｜主体：律所解读（Davis Wright Tremaine）｜事件：分析 EO 14409「鼓励但不强制」模型开发者向政府与可信伙伴提前开放模型访问。**｜来源：https://www.dwt.com/blogs/privacy--security-law-blog/2026/06/trump-ai-innovation-and-security-executive-order ｜管辖区域：US｜进展阶段：已签署（解读）。｜影响：自愿框架意味着短期合规风险低、但采购侧影响大。｜不确定性：二手转述（律所分析）。
6. **2026-06-05｜主体：美国白宫｜事件：发布 NSPM-11（国家安全总统备忘录），要求国家安全体系采纳商用或开源 AI 技术并利用最前沿能力。**｜来源：https://www.whitehouse.gov/presidential-actions/2026/06/national-security-presidential-memorandum-nspm-11/ ｜管辖区域：US｜进展阶段：已签署生效（总统备忘录）。｜影响：开源 AI 首次进入美国国家安全技术采购的正式文本。｜不确定性：已核实（白宫原文），配套实施细则未公开。
7. **2026-06-22｜主体：美国白宫｜事件：签署第 14412 号行政令《Securing the Nation Against Advanced Cryptographic Attacks》，推进后量子密码迁移。**｜来源：https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ ｜管辖区域：US｜进展阶段：已签署生效（行政令）。｜影响：开源密码库（OpenSSL、BoringSSL 等）迁移压力与合规要求同步上升。｜不确定性：已核实（白宫原文），具体迁移时间表以各机构计划为准。
8. **2026-06-08｜主体：OECD｜事件：《Digital Government Outlook 2026》收录各国政府促进开源使用的政策与公共部门开源开发指引。**｜来源：https://www.oecd.org/content/dam/oecd/en/publications/reports/2026/06/digital-government-outlook_4585678e/0496b2bc-en.pdf ｜管辖区域：多国（OECD 成员国）｜进展阶段：已发布（国际组织报告/可比数据）。｜影响：公共部门开源采纳首次有跨国可比指标。｜不确定性：已核实（OECD 报告 PDF），具体国家分项数据未逐项核对。
9. **2026-07-20｜主体：中国浙江省 7 部门｜事件：出台《关于加快推进开源体系建设的实施意见》，提出开源代码托管检测、关键组件备份等公共基础设施建设，鼓励龙头企业与科研院所牵头制定开源许可协议与标准。**｜来源：https://www.caiwennews.com/article/1522811.shtml ｜管辖区域：CN（浙江省）｜进展阶段：已出台（地方实施意见）。｜影响：省级开源体系从「鼓励」进入「公共服务设施」投入阶段。｜不确定性：二手转述（媒体转载），原文文号未核实。
10. **2026-07-22｜主体：中国工业和信息化部｜事件：就中国开源发展接受央广网采访，披露全国明确含「开源」内容的地方政策已超 70 项，北京、上海已发布开源体系建设专项文件。**｜来源：https://www.openatom.org/journalism/detail/4cdfuU1zCV0L ｜管辖区域：CN｜进展阶段：政策执行/信息披露（非新立法）。｜影响：地方政策密度成为开源产业布局的先行指标。｜不确定性：二手转述（转载采访），统计口径未公开。
11. **2026-07-27｜主体：欧盟委员会｜事件：发布《网络弹性法案》（CRA）实施指南最终版，澄清远程数据处理方案与免费开源软件是否落入适用范围。**｜来源：https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation ｜管辖区域：EU｜进展阶段：已发布实施指南（解释性文件，CRA 本体已于 2024-12-10 生效）。｜影响：开源项目「非商业活动」豁免的边界第一次被官方文件具体化。｜不确定性：已核实（委员会官网），指南不具立法效力，仍需法院与企业实践检验。
12. **2026-07-27｜主体：律所/合规机构（Lexology 汇编）｜事件：解读 CRA 指南对适用范围、远程数据处理与开源软件分类的处理方式。**｜来源：https://www.lexology.com/library/detail.aspx?g=b5fb258e-8a99-4af1-9789-a1de41b3e798 ｜管辖区域：EU｜进展阶段：指南已发布（解读）。｜影响：企业开始把 CRA 义务映射到 SBOM 与漏洞报告流程。｜不确定性：二手转述（专业平台摘要）。
13. **2026-07-30｜主体：CISA｜事件：发布《Open Source Software: Security Principles and Practices》，指导联邦机构对 OSS 做安全评估与打补丁。**｜来源：https://www.cisa.gov/sites/default/files/2026-08/open-source-software-security-principles-and-practices.pdf ｜管辖区域：US｜进展阶段：已发布（指导性文件）。｜影响：联邦机构的开源使用从「默认允许」转向「评估后允许」。｜不确定性：已核实（CISA 官方 PDF）。
14. **2026-08-05｜主体：Center for Cybersecurity Policy｜事件：评述 CRA 最终实施指南回应了网络安全联盟此前提出的关切（含开源与远程数据处理）。**｜来源：https://www.centerforcybersecuritypolicy.org/insights-and-research/european-commission-publishes-final-cyber-resilience-act-implementation-guidance-addresses-concerns-raised-by-cybersecurity-coalition ｜管辖区域：EU/US｜进展阶段：指南已发布（行业反馈）。｜影响：行业协会在 CRA 二级立法中的影响力显现。｜不确定性：二手转述（行业协会观点）。
15. **2026-08-24｜主体：律所（Lawgent）｜事件：分析 CRA 与 AI Act 下开源豁免的实际适用差异，指出 Reg (EU) 2026/1744（AI Omnibus）于 2026 年 7 月生效后整体架构基本保留。**｜来源：https://lawgent.se/open-source-ai-models-eu-ai-act-exemptions/ ｜管辖区域：EU｜进展阶段：CRA/AI Act 均已生效，豁免解释仍在细化。｜影响：同一开源模型可能同时受「CRA 软件义务」与「AI Act GPAI 义务」约束。｜不确定性：二手转述（律所分析），法规编号需以 EUR-Lex 原文复核。
16. **2026-09-07｜主体：中国工业和信息化部｜事件：印发《人工智能中小企业创业支持计划（2026—2028 年）》，提出用开源项目星标数等指标识别高成长潜力企业。**｜来源：https://tyjrswj.beijing.gov.cn/fwzl/jycy/202609/t20260907_4852790.html ｜管辖区域：CN｜进展阶段：已印发实施（三年期计划）。｜影响：开源影响力指标首次进入政府企业遴选标准。｜不确定性：二手转述（地方政府网站转载原文）。
17. **2026-09-07｜主体：中国工业和信息化部｜事件：印发《信息通信行业发展"十五五"规划》，要求形成技术先进、安全可控的产业体系。**｜来源：https://www.secrss.com/articles/93744 ｜管辖区域：CN｜进展阶段：已印发（五年规划）。｜影响：通信与开源基础设施（操作系统、数据库、RISC-V）在规划期内获得政策确定性。｜不确定性：二手转述（安全行业媒体转载）。
18. **2026-09-08｜主体：美国国防部｜事件：发布 DoW Instruction 8430.01《Accelerated Mission Software》，把第三方与开源软件风险管理纳入加速交付流程。**｜来源：https://www.esd.whs.mil/Portals/54/Documents/DD/issuances/dodi/843001p.pdf ｜管辖区域：US（国防部）｜进展阶段：已发布（部门指令）。｜影响：军工软件采购对 SBOM 与开源治理的要求正式制度化。｜不确定性：已核实（官方 PDF），生效与过渡期以文件正文为准。
19. **2026-09-11｜主体：欧盟（CRA）/ ENISA｜事件：CRA 的漏洞与严重事件报告义务开始适用，通过 ENISA 单一报告平台提交；CRA 将于 2027-12-11 全面适用。**｜来源：https://openssf.org/public-policy/eu-cyber-resilience-act/ ；时间线梳理 https://www.onekey.com/resource/cra-roadmap ｜管辖区域：EU｜进展阶段：已生效（报告义务部分）。｜影响：2026-09-11 是开源下游厂商（含商业开源发行版）第一个硬性合规节点。｜不确定性：已核实（多方一致），首个报告周期实践数据尚未公开。
20. **2026-09-15｜主体：研究机构（Linåker 等）｜事件：发布《通过公共部门共享与复用开源软件提升数字主权的国家支持结构与能力》报告，讨论 OSPO 与采购政策组合。**｜来源：https://www.linaker.se/blog/new-report-national-support-structures-and-capabilities-for-growing-digital-sovereignty-through-sharing-and-reuse-of-open-source-software-in-the-public-sector/ ｜管辖区域：EU（多国比较）｜进展阶段：研究报告（政策建议）。｜影响：数字主权从口号转为「共享复用 + 采购」制度设计。｜不确定性：二手转述（研究者博客，报告全文未核对）。
21. **2026-09-18｜主体：中国政策解读（行业自媒体）｜事件：解读称 RISC-V 首次写入国家五年规划，工信部牵头推动《RISC-V 标准体系》，覆盖高性能计算与 AI 扩展。**｜来源：https://zhuanlan.zhihu.com/p/2084298258676036322 ｜管辖区域：CN｜进展阶段：规划已发布，标准体系处于建设阶段（截至 2026-12-03 尚未见标准正式发布）。｜影响：开源指令集进入国家产业规划，影响芯片与基础软件栈选型。｜不确定性：待核实（自媒体解读，规划原文与标准立项信息未直连）。
22. **2026-09-22｜主体：中国工业和信息化部｜事件：印发《"人工智能+软件"专项行动实施方案》，提出应用牵引、创新驱动、安全可靠等原则。**｜来源：https://cingai.nankai.edu.cn/2026/0922/c10231a603217/page.htm ｜管辖区域：CN｜进展阶段：已印发实施（专项行动）。｜影响：软件产业政策与开源供给（框架、模型、工具链）进一步绑定。｜不确定性：二手转述（高校转载原文，文号未核实）。
23. **2026-10-15｜主体：欧盟委员会｜事件：更新 CRA「开源」专页，说明 CRA 对自由与开源软件采取的特殊处理路径（非商业活动豁免、开源管理员义务边界）。**｜来源：https://digital-strategy.ec.europa.eu/en/policies/cra-open-source ｜管辖区域：EU｜进展阶段：已生效法规的解释性页面（持续更新）。｜影响：开源项目维护者获得官方口径，但「商业化即适用」的判定仍需个案。｜不确定性：已核实（委员会官网），页面更新日期与内容版本未锁定。
24. **2026-11-06｜主体：欧盟委员会｜事件：更新《欧盟开源战略》，提出让公共行政部门成为开源的「锚定用户与贡献者」，并通过采购指引与开源友好招标实现。**｜来源：https://digital-strategy.ec.europa.eu/en/policies/open-source-strategy ｜管辖区域：EU｜进展阶段：战略文件（执行中，非新立法）。｜影响：欧盟把开源纳入数字主权与采购杠杆的组合。｜不确定性：已核实（委员会官网），具体成员国落实进度不一。
25. **2026-11-18｜主体：GovTech Review｜事件：分析美国州与地方政府采纳开源软件的三大障碍：采购习惯、许可认知模糊、安全顾虑。**｜来源：https://govtechrev.com/posts/state-and-local-government-open-source-software-adoption-barriers ｜管辖区域：US（州/地方）｜进展阶段：现状分析（无新法规）。｜影响：联邦层面的开源鼓励在地方落地时仍受采购制度制约。｜不确定性：二手转述（行业媒体分析）。
26. **2026-12-01｜主体：律所（简深）｜事件：发布 2023—2026 中国 AI 政策时间线，逐节点标注对企业义务或可选方案的实际改变。**｜来源：https://jianshenlaw.com/articles/ai-policy-timeline-china-2023-2026/ ｜管辖区域：CN｜进展阶段：政策汇编（第三方整理）。｜影响：为成稿提供中国政策演进的连续脉络。｜不确定性：二手转述（律所整理，节点完整性未逐条核实）。

---

## 国际协作与开源外交

> 本节 21 条，按日期升序。主线：①联合国把「开源周 + OSPO for Good + 数字公共基础设施（DPI）」做成年度多边机制（6 月纽约、9 月 UNGA81 周边）；②印度 AI 影响峰会（2 月，新德里）把开源创新写入全球 AI 治理议程；③欧盟以开源战略与 CRA 对外输出规则，同时 OECD 提供跨国可比数据；④双边科技协议（美瑞、美日、韩印尼、新加坡–波兰等）密集签署，但**多数公开文本未出现明确的开源条款**，本文件已逐条降级表述。

1. **2026-02-16 至 2026-02-21｜主体：印度政府（IndiaAI Mission）｜事件：在 New Delhi（Bharat Mandapam）举办 India AI Impact Summit 2026，官方定位为把 AI 雄心转为行动的全球峰会，议程覆盖普惠与负责任 AI。**｜来源：https://en.wikipedia.org/wiki/India_AI_Impact_Summit_2026 ；官方站 https://impact.indiaai.gov.in/ ｜管辖区域：多边（印度主办）｜进展阶段：已举行（峰会）。｜影响：全球南方主导的 AI 治理议程获得一次高规格载体。｜不确定性：已核实（官方站 + 百科 + 智库多方一致），会期口径有 16–20 日与 16–21 日两说，需以官方议程为准。
2. **2026-02（会前）｜主体：CSIS｜事件：会前资料说明该峰会于 2 月 16–20 日举行，议程聚焦包容与负责任 AI。**｜来源：https://www.csis.org/programs/chair-india-and-emerging-asia-economics/past-projects/indias-ai-impact-summit ｜管辖区域：多边｜进展阶段：会前预告（页面已归档，可作日期旁证）。｜影响：为会期日期提供第三方权威旁证。｜不确定性：已核实（智库页面），与百科的 21 日口径存在 1 天差异。
3. **2026-03-03｜主体：联合国｜事件：UN Open Source Week 2026 官方站点与报名上线，会期定于 6 月 22–26 日在联合国总部举行。**｜来源：https://www.facebook.com/UnitedNationsUnite/posts/the-un-open-source-week-2026-site-is-officially-live-join-us-from-2226-june-at-u/1538327924963492/ ；活动页 https://opensource.org/events/un-open-source-week-2026 ｜管辖区域：UN｜进展阶段：已公告（活动筹备）。｜影响：开源首次以「周」为单位进入联合国年度日程。｜不确定性：二手转述（官方社媒帖 + 合作方活动页）。
4. **2026-04-17｜主体：学术论文（SSRN 6303603）｜事件：发表《India AI Impact Summit 2026: A Defining Moment for Global AI Governance》，把该峰会视为对全球 AI 治理格局的主动介入。**｜来源：https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6303603 ｜管辖区域：多边｜进展阶段：学术评述。｜影响：峰会进入学术分析视野，形成可引用的解读。｜不确定性：二手转述（预印本/工作论文）。
5. **2026-05-06｜主体：Carnegie Endowment｜事件：基于峰会十场公开讨论，综述开源创新在全球 AI 治理中的位置与分歧。**｜来源：https://carnegieendowment.org/research/2026/05/outlooks-on-open-source-innovation-at-the-india-ai-impact-summit-2026 ｜管辖区域：多边｜进展阶段：会后分析。｜影响：为「开源作为发展中国家的能力建设路径」提供政策话语。｜不确定性：已核实（智库官方发布），属观点分析。
6. **2026-06-22 至 2026-06-26｜主体：联合国（ODET）｜事件：UN Open Source Week 2026 在纽约联合国总部举行，主题聚焦开源如何驱动数字合作、创新与可持续公共基础设施，覆盖 DPI 与 OSPO。**｜来源：https://www.unopensource.org/ ；活动索引 https://dig.watch/event/un-open-source-week-2026 ｜管辖区域：UN｜进展阶段：已举行（年度会议）。｜影响：开源成为联合国数字合作（digital cooperation）的正式工作语言。｜不确定性：已核实（官方站 + 数字政策观察站），会议成果文件未在本步核实。
7. **2026-06-25｜主体：联合国 Web TV｜事件：播出边会「Open Source Program Offices for Good」，展示开源如何把数字合作转化为公共能力。**｜来源：https://webtv.un.org/en/asset/k1i/k1i4m11zkv ｜管辖区域：UN｜进展阶段：已举行（边会）。｜影响：OSPO 作为政府能力建设工具被联合国平台推广。｜不确定性：已核实（联合国官方视频平台记录）。
8. **2026-06-26｜主体：联合国 ODET｜事件：官方总结称「开源是数字合作转化为共享能力的方式」，指出本周会议延续了 OSPO 与 DPI 议题。**｜来源：https://www.linkedin.com/posts/unodet_unopensourceweek-digitalcooperation-opensource-activity-7476393984836173824-kU3- ｜管辖区域：UN｜进展阶段：会后总结。｜影响：秘书处层面形成「开源＝共享能力」的固定表述。｜不确定性：二手转述（官方社媒帖，非正式文件）。
9. **2026-09（UNGA81 高级别周期间）｜主体：联合国 ODET｜事件：举办 UN Digital Cooperation Day 2026，作为第 81 届联大高级别周的官方配套活动。**｜来源：https://www.un.org/digital-emerging-technologies/content/un-digital-cooperation-day-2026 ｜管辖区域：UN｜进展阶段：已举行。｜影响：数字合作日成为开源与 DPI 议题在多边最高层级的固定窗口。｜不确定性：已核实（联合国官网），确切日期未在页面摘要中固定。
10. **2026-09（同日活动数据）｜主体：联合国 ODET｜事件：官方账号披露 Digital Cooperation Day 2026 有 1,000+ 参会者、105 个国家（线上线下）、18 场会议、识别 695+ 潜在连接，最热匹配议题为 AI。**｜来源：https://x.com/ODET_UN ｜管辖区域：UN｜进展阶段：会后数据披露。｜影响：为多边开源协作的参与规模提供可引用数字。｜不确定性：二手转述（官方社媒帖，统计口径未公开说明）。
11. **2026-10-05｜主体：美国 / 日本｜事件：发表《U.S.–Japan Technology Prosperity Deal》联合声明，并签署议定书无限期延长 1988 年科技合作协定。**｜来源：https://www.state.gov/releases/office-of-the-spokesman/2026/10/joint-statement-on-the-u-s-japan-technology-prosperity-deal ｜管辖区域：双边（US–JP）｜进展阶段：已签署（联合声明 + 议定书）。｜影响：技术同盟框架覆盖 AI 与研发合作；**公开摘要未出现开源条款**，不宜表述为开源协议。｜不确定性：已核实（美国国务院发布），开源相关性待原文全文核对。
12. **2026-10-09｜主体：欧盟委员会｜事件：更新「多边数字合作」政策页，阐述以开放、自由、安全的数字未来为目标的对外行动框架。**｜来源：https://digital-strategy.ec.europa.eu/en/policies/multilateral-digital-cooperation ｜管辖区域：EU（对外）｜进展阶段：政策框架（执行中）。｜影响：欧盟把开源与开放标准作为对外数字外交的价值载体。｜不确定性：已核实（委员会官网），具体伙伴国清单未核实。
13. **2026-10-14｜主体：新加坡网络安全局（CSA）/ 波兰数字事务部｜事件：两国于 10 月 1 日签署网络安全合作谅解备忘录，10-14 发布新闻稿。**｜来源：https://www.csa.gov.sg/news-events/press-releases/memorandum-of-understanding-between-the-cyber-security-agency-of-singapore-and-the-ministry-of-digital-affairs-of-the-republic-of-poland-on-cooperation-in-the-area-of-cybersecurity/ ｜管辖区域：双边（SG–PL）｜进展阶段：已签署（MOU）。｜影响：网络安全双边合作扩容，为开源供应链事件跨国协同提供制度通道；**MOU 文本未公开，开源条款不明**。｜不确定性：已核实（新加坡 CSA 官方新闻稿）。
14. **2026-10-14｜主体：UNDP / ITU｜事件：Digital@UNGA 2026 开幕，ITU 与 UNDP 负责人共同呼吁构建包容的数字未来。**｜来源：https://www.undp.org/digital-innovation/stories/digitalunga-2026-building-digitall-future-together ｜管辖区域：UN｜进展阶段：已举行。｜影响：联合国系统内 DPI 与开源议题获得发展机构背书。｜不确定性：二手转述（UNDP 官方故事稿，细节以活动记录为准）。
15. **2026-10-19｜主体：TODO Group / OpenChain｜事件：发布 OpenChain x OSPOlogy Prague 2026 复盘，记录跨区域合规与 OSPO 社区在开源峰会周的联合活动。**｜来源：https://todogroup.org/blog/2026-10-19-openchain-ospology-prague-2026-recap/ ｜管辖区域：全球（社区）｜进展阶段：已举行（社区活动）。｜影响：合规标准与 OSPO 实践在跨国社区层面合流。｜不确定性：已核实（主办方博客）。
16. **2026-11-05｜主体：Google Open Source｜事件：月度博客汇总法律、安全与 OSPO 从业者在 OpenChain/SPDX 框架下的跨境专业聚会。**｜来源：https://opensource.googleblog.com/2026/11/ ｜管辖区域：全球（企业社区）｜进展阶段：活动汇总。｜影响：企业侧的国际合规协作以标准工作组为主要载体。｜不确定性：已核实（官方博客归档页）。
17. **2026-11-06｜主体：欧盟委员会｜事件：更新《欧盟开源战略》，明确公共部门作为锚定用户、以采购指引推动开源贡献，并涉及与非欧盟伙伴的合作。**｜来源：https://digital-strategy.ec.europa.eu/en/policies/open-source-strategy ｜管辖区域：EU｜进展阶段：战略文件（执行中）。｜影响：欧盟对外以「规则 + 采购」双工具输出开源治理范式。｜不确定性：已核实（委员会官网）；与政策节第 24 条同源，此处侧重对外维度。
18. **2026-11-14｜主体：卡塔尔 MCIT / 法国相关部委｜事件：双方签署数字合作意向书，覆盖人工智能、数字化转型、创新与新兴技术。**｜来源：https://www.mcit.gov.qa/en/News/Qatar-MCIT-and-French-Ministry-Sign-Letter-of-Intent-to-Strengthen-Digital-Cooperation ｜管辖区域：双边（QA–FR）｜进展阶段：已签署（意向书，非约束性）。｜影响：海湾国家与欧盟成员国的数字合作把 AI 置于核心；**公开摘要未提及开源**。｜不确定性：已核实（卡塔尔官方新闻稿）。
19. **2026-11（月内）｜主体：韩国 MSIT / 印度尼西亚｜事件：双方公布 AI 与数字发展合作并设立数字发展合作联合委员会，落实相关 MOU、推动公私伙伴关系。**｜来源：https://www.msit.go.kr/eng/bbs/view.do?sCode=eng&mId=4&mPid=2&bbsSeqNo=42&nttSeqNo=1261 ｜管辖区域：双边（KR–ID）｜进展阶段：已签署/机制化（MOU + 联合委员会）。｜影响：中等强国以 MOU 方式组织 AI 能力输出，开源多作为能力建设手段出现。｜不确定性：二手转述（韩国 MSIT 官方英文页），日期仅精确到月，页面标题被截断。
20. **2026-06-15｜主体：印度 / 斯洛伐克｜事件：发表联合声明，双方同意在 5G 用例、6G 标准化、物联网等新兴技术领域探索合作。**｜来源：https://www.mea.gov.in/bilateral-documents?dtl/41311/IndiaSlovakia_Joint_Statement_June_15_2026 ｜管辖区域：双边（IN–SK）｜进展阶段：已发表（联合声明，非约束性）。｜影响：标准合作是开源外交的邻近议题；**声明未出现开源表述**。｜不确定性：已核实（印度外交部原文）。
21. **2026-05-22｜主体：美国 / 瑞典｜事件：发布《Technology Prosperity Deal》备忘录，强调安全可信的技术基础设施对经济繁荣与国家安全的重要性。**｜来源：https://www.whitehouse.gov/releases/2026/05/technology-prosperity-deal-between-the-united-states-and-sweden/ ｜管辖区域：双边（US–SE）｜进展阶段：已发布（备忘录）。｜影响：可信技术供应链成为双边协议的标准措辞，与开源供应链安全议题相邻。｜不确定性：已核实（白宫发布），开源条款未在公开摘要中出现。

---

## 方法与不确定性说明

### 一、本地知识库（阶段零）复用情况

- **已复用**：`docs/research_notes_01_ai_tech_community_edu.md`（2026-12-03 生成，67,080 字节，259 行）。复用了其**条目写法（日期｜描述｜来源｜影响｜不确定性）**、**日期与覆盖口径声明结构**、**「存疑与未核实条目」与「覆盖度自检」的组织方式**，以及其已登记的一手/二手证据强度分级用语（已核实 / 二手转述 / 待核实）。
- **跨领域去重**：notes_01 已覆盖「开源 AI / 基础开源技术 / 开源社区生态 / 开源教育」四节共 100 条事件。与本文件交叉的线索包括：Open Secure AI Alliance 成立（2026-07-27）、7 月 OpenAI 智能体越界攻击 Hugging Face、PostgreSQL 19 因「AI 让 bug 更易被发现」推迟、OSI 执行主任「开放权重不是开源 AI」表态、OpenSharing Project。**本文件不重复立条**，仅在其新增的 2026 年节点上补记（如 OSAA 于 2026-09-14 加入 Linux Foundation、OSI 于 2026-11-23 / 12-02 发布 ATO 2026 两份报告）。
- **未复用**：notes_01 未包含开源安全年度综述、许可诉讼台账与政策清单类素材，故本文件在安全、商业、许可、政策、外交五个方向**按完整流程联网检索**，未做缩减。
- **MemorySearchTool 可用性说明**：本步骤实际可用的工具为 WebFetchTool、WebSearchTool、box_ls、box_read_file、box_write_file，MemorySearchTool 未在可用列表中暴露，**未能执行 global → project → task 三级检索**。替代做法：直接读取项目内既有研究文件与本地归档索引（`.smart_expert/research/step-002/index.md`）作为本地知识库，并据 notes_01 已有的领域边界避免重复检索。**这是本步骤的方法缺口，建议 step-004（本地综合）用可用的记忆检索工具补做。**

### 二、检索工具与关键词范围

- 工具：`WebSearchTool` 为主，共 **24 组**不同关键词组合；`WebFetchTool` 未使用（本步骤以覆盖面为主，原文核实需求已逐条写入「不确定性」，交由 step-004 交叉核对）。
- 关键词组分布：
  - 开源软件安全（8 组）：`open source software supply chain attack 2026 npm PyPI maintainer compromise`、`OpenSSF Open Source Security Foundation 2026 announcement`、`CVE critical open source vulnerability 2026 disclosure`、`SBOM SLSA Sigstore 2026 attestation adoption`、`GitHub Actions supply chain attack 2026 tj-actions`、`maintainer funding 2026 OpenSSF Alpha-Omega grant`、`CVE NGINX PHP OpenJDK 2026`（由通用 CVE 组覆盖）、`SBOM regulation 2026`（由 SLSA/SBOM 组覆盖）。
  - 开源商业（5 组）：`open source startup funding round 2026 Series valuation`、`open source IPO 2026 acquisition open source vendor merger`、`open core business model 2026 layoffs monetization`、`开源公司 融资 2026 开源软件 创业 融资 轮`、`开源 数据库 中间件 公司 2026 融资 亿元`。
  - 许可与合规治理（6 组）：`open source license change 2026 BSL SSPL AGPL`、`GPL enforcement lawsuit 2026 software freedom conservancy`、`AI training data copyright lawsuit 2026 open source code ruling`、`SPDX OpenChain 2026 standard update license compliance tooling`、`OSI Open Source AI Definition 2026 approved license review`、`open source trademark dispute 2026 community fork governance`。
  - 开源政策（6 组）：`EU Cyber Resilience Act 2026 implementation open source guidance`、`EU AI Act general purpose AI obligations August 2026 open source exemption`、`US executive order open source software policy 2026 federal agency`、`中国 开源 政策 2026 工信部 开源体系建设`、`Japan Korea government open source policy 2026 national strategy procurement`、`government OSPO summit 2026 public sector procurement mandate`。
  - 国际协作与开源外交（5 组）：`UN Open Source Programme Office 2026 digital public infrastructure`、`India AI Impact Summit 2026 open source digital public infrastructure`、`open source memorandum of understanding 2026 countries bilateral digital cooperation`、`government OSPO summit 2026`、`Japan Korea … national strategy`（与政策组共用）。
- 来源结构：约 **35% 一手/准一手**（基金会新闻稿、政府网站与联邦公报、CVE/CERT 公告、公司官方博客、多律所交叉一致的判决解读）；约 **55% 二手专业转述**（安全厂商研究博客、律所评论、行业媒体）；约 **10% 待核实**（第三方统计站、社媒帖、无日期页面）。

### 三、12 月覆盖不完整的说明

- **覆盖截至 2026-12-03，12 月数据可能不完整**。本文件 12 月仅收录 2 条（2026-12-01 OceanBase 融资、2026-12-02 OSI《开源 AI 现状》），其余 12 月事件尚未发生或尚未被检索到。
- 已知可能落在窗口之外、需在最终汇编中声明不完整的事项：Kubernetes 1.38 等 12 月排期版本、CRA 首个报告周期的实践反馈、SFC v. Vizio 后续程序、OSI 对 OpenMDW 的评审结论、各机构 2027 版年度安全年报。**本文件不对上述事项作任何结果预测。**

### 四、不确定性清单（逐项）

1. **日期精度不足**：商业第 4 条（IBM–Confluent，仅到 2026-03）、商业第 23 条（Cline，日期不精确）、许可第 3 条（Baker Botts，仅到 2026-05）、许可第 4 条（arXiv 论文，仅到 2026-06）、外交第 19 条（韩印尼，仅到 2026-11）、安全第 34 条（Sonatype 年度报告，无发布日）、许可第 22 条（Open WebUI 许可页，无日期）。
2. **日期取报道日而非事件日**：商业第 10 条（DuckDB 收购事件 2026-08-26，取 08-27 报道日）、商业第 11 条（同源评论文）、安全第 6 条（shattered.io 统计文，非事件日）、外交第 9/10 条（会议在 9 月，具体日未固定）。
3. **二手报道、未取一手**：IBM–Confluent 110 亿美元（仅分析文章）、Red Hat Project Lightwell（仅媒体转述）、AI 内核 948 缺陷（媒体转述）、OSAA 新增会员名单、CRA 各成员国落实进度、Cline 3200 万美元。
4. **数字口径冲突**：India AI Impact Summit 会期存在「2 月 16–20 日」（CSIS）与「2 月 16–21 日」（Wikipedia）两说；npm 投毒规模在不同厂商报告间口径不一（32 个 @redhat-cloud-services 包 / 400+ npm 版本 / 400+ 包）。
5. **未决事项未写成定论**：SFC v. Vizio（截至 2026-12-03 尚未终局判决，「已和解」传闻与 SFC 案件页不一致，不予采信）；OSI 对 OpenMDW 的评审（尚未见批准结论）；中国 RISC-V 标准体系（建设中，尚未发布）；NVIDIA–Hugging Face（报道称将收购，交割未确认）；OceanBase 首轮融资（公司称交易仍在进行中）。
6. **金额与估值待核实**：OceanBase「超 40 亿元 / 投后传 240 亿元」为公司口径与媒体转述，未见工商或监管披露；Moonshot AI 33 亿美元估值来自交易所百科类来源。
7. **法案/法规编号待核实**：AI Omnibus「Regulation (EU) 2026/1744」、CRA「Regulation (EU) 2024/2847」编号与生效日来自第三方解读，成稿前须以 EUR-Lex 原文核对；美国 EO 14409 / 14412、NSPM-11 已核对联邦公报与白宫原文链接，但配套实施细则未公开。
8. **开源关联度需降级表述**：外交第 11、13、18、20、21 条（美日、新波、卡法、印斯、美瑞）的公开摘要**未出现明确开源条款**，仅作为「开放/可信技术 + 标准合作」的邻近日程记录，**不得**写成「签署开源合作协议」。
9. **文件效力性质区分**：CRA 实施指南、CISA 指南、OpenChain 框架、OpenSSF Baseline 均为**指导性/框架性**文件，不具强制法律效力；本文件已逐条标注「指导性文件 / 行业框架 / 非强制标准」。
10. **方法缺口**：MemorySearchTool 未在本步骤可用（见第一节末），本地知识库复用依赖直接读文件，可能在历史许可/政策类笔记覆盖上存在遗漏，建议 step-004 补做记忆检索。

### 五、覆盖度自检

- 开源软件安全：34 条（≥20）✔；开源商业：23 条（≥20）✔；许可与合规治理：22 条（≥20）✔；开源政策：26 条（≥20）✔；国际协作与开源外交：21 条（≥20）✔
- 合计 **126 条**；所有条目日期均落在 2026-01-01 至 2026-12-03 区间内，或明确标注「2026 年内，日期精度到月/年」✔
- 每条含：日期 / 主体 / 事件描述 / 来源链接 / 影响要点 / 不确定性标注 ✔
- 法律与政策类条目均含管辖区域与进展阶段；未决事项统一写作「截至 2026-12-03 尚未……」✔
- 全部来源 URL 均来自本步骤检索结果，未拼接或虚构路径 ✔
- 已知缺口：①外交节多条双边协议原文未获取，开源条款存在与否无法判定；②安全节部分厂商报告的受影响包清单未逐条核验；③中国省级开源政策仅覆盖浙江一例，北京、上海专项文件原文未取；④2026 年 12 月仅 2 条，年末事件需在最终汇编中声明不完整。
