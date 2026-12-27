<h1 align="center">
  <a href="https://www.workbuddy.cn/"><img src="./assets/banner.png" alt="Awesome WorkBuddy" width="800" /></a>
</h1>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/staruhub/awesome-workbuddy/stargazers"><img src="https://img.shields.io/github/stars/staruhub/awesome-workbuddy?style=social" alt="GitHub Stars" /></a>
  <a href="https://github.com/staruhub/awesome-workbuddy/network/members"><img src="https://img.shields.io/github/forks/staruhub/awesome-workbuddy?style=social" alt="GitHub Forks" /></a>
  <a href="https://github.com/staruhub/awesome-workbuddy/blob/main/LICENSE"><img src="https://img.shields.io/github/license/staruhub/awesome-workbuddy" alt="License" /></a>
  <a href="https://github.com/staruhub/awesome-workbuddy/commits/main"><img src="https://img.shields.io/github/last-commit/staruhub/awesome-workbuddy" alt="Last Commit" /></a>
</p>

> 腾讯 WorkBuddy 资源精选，收录官方文档、开源技能、实操教程和带交付物的评测。

**WorkBuddy** 是腾讯的 AI 工作台。你可以让它清洗销售表、整理会议纪要，或把每周重复的工作做成技能和定时任务。

第一次用，建议从「教程与上手指南」里的「开启第一个任务」开始。也可以[按分类浏览资源](https://staruhub.github.io/awesome-workbuddy/)或[按场景挑提示词](https://staruhub.github.io/awesome-workbuddy/prompts/)。提示词页面的「试运行」回放已保存的示例，不会调用模型。

**2026 年 12 月 26 日整理** · 旧教程中的 CodeBuddy 已[更名为 WorkBuddy Code](https://www.workbuddy.cn/docs/ide/release-notes/release-notes)，主要用于编程。查办公版的功能、灰度进度和套餐权益，请看下方官方资源。

*A community guide to Tencent WorkBuddy, with official docs, skills, workflows and hands-on reviews. Most resources are in Chinese.*

## Contents

- [Official Resources 官方资源](#official-resources-官方资源)
- [Skills & Plugins 技能与插件](#skills--plugins-技能与插件)
- [Prompts & Workflows 提示词与工作流](#prompts--workflows-提示词与工作流)
- [Tutorials & Guides 教程与上手指南](#tutorials--guides-教程与上手指南)
- [Deep Dives & Reviews 深度拆解与评测](#deep-dives--reviews-深度拆解与评测)
- [Comparisons 对比测评](#comparisons-对比测评)
- [Integrations 生态集成](#integrations-生态集成)
- [Community 社区与讨论](#community-社区与讨论)
- [Related Awesome Lists 相关列表](#related-awesome-lists-相关列表)

## Official Resources 官方资源

- [WorkBuddy 官网（国内版）](https://www.workbuddy.cn/) - 下载 Windows、macOS、Linux 和鸿蒙电脑版，也可扫码使用手机端.
- [WorkBuddy 官方文档](https://www.workbuddy.cn/docs/workbuddy/Overview) - 从任务对话到结果预览，按界面区域找到对应操作.
- [WorkBuddy 更新日志](https://www.workbuddy.cn/docs/workbuddy/Changelog) - 按版本查新增功能和修复，标为「灰度中」的功能可能还没推送到你的账号.
- [个人版定价与权益](https://www.workbuddy.cn/docs/workbuddy/Pricing) - 对照免费和付费套餐的基础积分、限时加赠、项目数与资料库容量.
- [积分消耗规则](https://www.workbuddy.cn/docs/workbuddy/Credits) - 查看哪些操作消耗积分、不同来源的积分如何抵扣.
- [套餐与用量明细](https://www.workbuddy.cn/docs/workbuddy/Usage) - 在客户端查套餐状态，在官网个人中心核对每个任务和模型用了多少积分.
- [WorkBuddy 移动端](https://www.workbuddy.cn/docs/workbuddyapp/Overview) - 区分直接在云端执行和远程连接电脑，按文件所在位置选择模式.
- [WorkBuddy 微信小程序](https://www.workbuddy.cn/docs/workbuddymini/quick-start/Quickstart) - 从微信发起任务、查看进度，或扫码连接正在运行的电脑.
- [WorkBuddy 开放平台](https://open.workbuddy.cn/) - 查找专家、技能、连接器和 Buddy 应用的开发与入驻入口.
- [WorkBuddy Enterprise 产品对照](https://cloud.tencent.com/document/product/1831/134329) - 按编码、办公协作和智能体托管三个场景，区分企业版各产品的用途.
- [WorkBuddy Managed Agents](https://cloud.tencent.com/document/product/1831/134407) - 了解企业如何构建云端智能体、下发给员工并查看运行情况.
- [Tencent/workbuddy-bench](https://github.com/Tencent/workbuddy-bench) - 查看办公文件、网页和代码等任务的样例与自动评分方法.
- [WorkBuddy 官网（海外版）](https://www.workbuddy.ai/) - 下载海外客户端，查看当地可用的功能与服务.
- [海外版英文文档](https://www.workbuddy.ai/docs/workbuddy/Overview) - 按英文界面查找任务管理、文件处理和手机远程操作说明.
- [WorkBuddy 企业旗舰版更新记录](https://cloud.tencent.com/document/product/1831/134324) - 在腾讯云文档按版本核对企业旗舰版新增功能与修复，适合团队升级前查阅.

## Skills & Plugins 技能与插件

- [技能市场与本地导入](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) - 在市场里找 SkillHub 技能、导入本地包，或在新会话里验证开关是否生效.
- [办公文档四件套](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/WorkBuddy-Zero-Cost-Skill-Top-10/Office-Document-Suite) - 按格式选择技能，提取 PDF 表格、整理 Word 纪要、制作 PPT 或清洗 Excel.
- [技能包开发规范](https://open.workbuddy.cn/docs/skill) - 对照 SKILL.md 必填字段和目录结构，排查上传后解析失败的原因.
- [Skill Scanner](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/WorkBuddy-Zero-Cost-Skill-Top-10/Skill-Scanner) - 安装第三方技能之前，先检查可疑依赖、脚本和写在配置中的私人信息.
- [专家与专家团](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Expert-Center) - 为重复任务配置专门角色，或让多个专家分工协作.
- [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) - 让智能体使用已登录的浏览器操作网页，安装前先确认账号权限范围.
- [Tencent/AdMuse](https://github.com/Tencent/Admuse) - 用商品图和参考样片制作广告与可编辑工程，生成新镜头需另配工具.
- [awesome-workbuddy-skills](https://github.com/shuangying0001-beep/awesome-workbuddy-skills) - 按任务挑选数据导出、微信内容制作、PDF 排版和交付检查技能.
- [Ldxs001/maby_skills](https://github.com/Ldxs001/maby_skills) - 原 workbuddy-skills 作者的新仓库，收录工期估算、项目拆解与绘图技能.
- [Keke WeChat Article Studio](https://github.com/sunkeke-ai/keke-wechat-article-studio1) - 从选题写到公众号排版稿，配置公众号接口后可创建草稿.
- [awesome-website-prompts-and-skills](https://github.com/TencentEdgeOne/awesome-website-prompts-and-skills) - 浏览 WorkBuddy 与腾讯 EdgeOne 建站挑战赛的提示词、技能和示例.
- [survey-scale-review](https://github.com/gtskevin/survey-scale-review) - 审查翻译或改写过的问卷量表，附 WorkBuddy 安装指南.
- [workbuddy-xhs-skills](https://github.com/jackbauerxu/workbuddy-xhs-skills) - 把小红书选题、图文拆页、发布排期和数据复盘拆成可单独使用的技能.
- [Cordys CRM Skills](https://github.com/1Panel-dev/CordysCRM-skills) - 查询客户跟进和商机进展，需配置 Cordys CRM 服务地址和 API 密钥.

## Prompts & Workflows 提示词与工作流

- [100 条工作提效 Prompts](https://github.com/staruhub/awesome-workbuddy/blob/main/prompts/100-work-efficiency-prompts.json) - 本仓库的十类办公任务，每条附完整指令、预期交付物和使用技巧.
- [WorkBuddy × ima 的一人公司工作流](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Knowledge-Base/IMA%20Knowledge%20Base/03-OPC-One-Day) - 跟着独立顾问的例子做行业简报、核对客户改动，再更新交付方案.
- [销售表清洗、汇报 PPT 与定时简报](https://developer.cloud.tencent.com/article/2801074) - 用六个模板写清交付要求，练习处理退款、空值和来源核实.
- [Excel 数据分析与可视化](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Practice-Cases/Practice-Three) - 从导入表格到生成图表和报告，附可改写的任务指令.
- [本地、项目与云端定时任务](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Automation-Guide) - 为日报选择运行位置，设置推送和权限，再从运行记录检查产物.
- [把研发周报做成 Skill](https://developer.cloud.tencent.com/article/2815265) - 把事项清单整理成固定格式的周报，用正反例检查技能是否误触发或漏触发.
- [学习目标管理台](https://sspai.com/post/113066) - 用完整提示词定义打卡、补录、进度推算和每周回顾规则.
- [用 WorkBuddy 管理小红书内容生产](https://cloud.tencent.com/developer/article/2674563) - 从选题、文案和配图到排期与复盘，记录作者如何组织素材.
- [workbuddy-guidelines](https://github.com/pipixia-run/workbuddy-guidelines) - 中英双语的智能体行为约定，涵盖澄清需求、控制修改范围和验收.

## Tutorials & Guides 教程与上手指南

- [开启第一个任务](https://www.workbuddy.cn/docs/workbuddy/FirstTask) - 跟着官方截图完成下载安装、登录和首次任务.
- [默认权限与安全沙箱](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Permission-Modes) - 了解哪些文件操作需要确认，以及默认权限和完全访问权限的区别.
- [模型选择与自定义模型](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model) - 配置第三方模型，了解内置模型下线后已有任务如何切换.
- [云电脑与本机怎么选](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Cloud-Computer) - 对照云电脑测试版和本机可用的文件、技能与连接器，决定任务在哪儿跑.
- [项目协作](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Project) - 把团队共用的指令、资料、技能和连接器放进项目，供后续任务复用.
- [资料库入门](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Library) - 管理个人资料与团队文件，按需接入腾讯文档、ima 或乐享知识库.
- [多人和智能体一起审稿](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Library/Collaboration) - 设置团队空间权限，分别练习文档审阅、网页协作和表格维护.
- [用资料库搭可更新的看板](https://developer.cloud.tencent.com/article/2809515) - 用 Markdown 写规则、CSV 存数据、HTML 展示结果，更新数据时保留版式.
- [创建自己的 Skill](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Practice-Cases/Practice-Eight) - 把反复交代的工作要求整理成技能，再用新任务验证.
- [网站应用开发与发布](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/App-Publishing/Web-App) - 区分分享静态页面和上线带登录、数据库的网站，按需选择发布方式.
- [微信小程序开发与发布](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/App-Publishing/Mini-Program) - 从生成小程序到配置云服务、上传代码和提交审核.
- [Git 分支与并行开发](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Worktree-Task) - 用独立工作目录并行修改同一仓库，减少不同任务之间的干扰.
- [WorkBuddy 实战蓝皮书](https://github.com/AlephAITech/WorkBuddyGuide) - 按章节学习文件处理、技能开发、自动化与多智能体协作.
- [海外版安装指南](https://www.tencentcloud.com/techpedia/144100?lang=zh) - 按中文说明安装和使用海外版，账号与权益以海外版页面为准.
- [用 WorkBuddy 把会议纪要整理成 Excel 待办表](https://www.smzdai.com/tools/workbuddy) - 附虚构纪要和预期表格，练习如何处理会上改期和未定截止日期的任务.
- [Ace Data Cloud 自定义模型接入与排错](https://docs.acedata.cloud/zh-Hans/guides/coding/workbuddy) - 核对模型 ID 和接口路径，排查 401 与 404，调用需密钥，按用量或套餐计费.
- [learn-workbuddy](https://github.com/adongwanai/learn-workbuddy) - 用 Python 搭建类似 WorkBuddy 的桌面助手，学习工具调用、记忆与权限管理.

## Deep Dives & Reviews 深度拆解与评测

- [合成订单交付实测](https://evaldock.ai/results/articles/workbuddy-office-handoff-workbuddy-office-20261107) - 检查 5.5.6 版生成的表格、PPT 和图文，追踪算对总额却写错月度数量的原因.
- [用 WorkBuddy 排查企业智能体空响应](https://developer.cloud.tencent.com/article/2736723) - 从脱敏材料查起，逐层验证为什么接口返回成功却没有答案.
- [专家与技能批量评测](https://open.workbuddy.cn/docs/evaluation) - 上传测试用例，查看失败原因和运行日志，比较修改前后的表现.
- [Tencent/TraceMetis](https://github.com/Tencent/TraceMetis) - 把 WorkBuddy 本地会话整理成任务和工具调用记录，方便复盘失败步骤.
- [workbuddy-usage-status](https://github.com/clancy-feng/workbuddy-usage-status) - 在本机按日期、模型和会话查看用量，帮助定位积分消耗高的任务.
- [架构师如何复用技术调研流程](https://juejin.cn/post/7659759829781413897) - 从作者的技术选型和培训材料案例，看哪些步骤适合交给智能体.
- [WorkBuddy 负责人访谈](https://finance.sina.com.cn/jjxw/2026-06-09/doc-iniauvas6499192.shtml) - 回看 2026 年 6 月的产品思路，了解团队为何从编程扩展到办公.

## Comparisons 对比测评

- [WorkBuddy、豆包工作与千问办公](https://finance.sina.com.cn/stock/t/2026-09-18/doc-inisfprc3495142.shtml) - 给三款工具同一份销售流水，比较退款、跨季订单和异常金额的处理.
- [WorkBuddy 与 WPS 灵犀](https://bbs.wps.cn/topic/93669) - WPS 社区作者用相同指令比较 PPT、长文档和表格处理，附任务示例.
- [WorkBuddy、钉钉悟空与字节 Aily](https://www.woshipm.com/ai/6424317.html) - 作者从提示词分析记忆、工具调用与技能设计，适合作为产品设计参考.
- [Manus、Codex 与 WorkBuddy](https://juejin.cn/post/7654481202876071999) - 从通用任务、编程和日常办公三个方向比较工具定位，功能以当前版本为准.

## Integrations 生态集成

- [连接器配置与授权](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector) - 查看内置服务、添加自定义连接器，检查每个服务能访问哪些数据.
- [微信、企微、QQ、飞书与钉钉接入](https://www.workbuddy.cn/docs/workbuddy/Assistant-Guide) - 按平台查看助理配置步骤，比较聊天机器人和手机 App 的使用方式.
- [海外版远程控制](https://www.workbuddy.ai/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Assistant-Remote-Control) - 按英文说明接入 Slack、Telegram 或 Discord，在手机上给电脑派任务.
- [WorkBuddy 接入 ima 知识库](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Knowledge-Base/IMA%20Knowledge%20Base/01-Workbuddy-IMA-Basic-Guide) - 连接个人、共享或订阅知识库，给任务指定检索和引用范围.
- [腾讯会议预约与纪要](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Practice-Cases/Practice-Ten) - 用腾讯会议技能查询和调整日程，整理录制、转写与会议纪要.
- [腾讯文档协作](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Practice-Cases/Practice-Eleven) - 创建在线文档、汇总收集表并核对协作权限.
- [腾讯云 CloudBase MCP](https://docs.cloudbase.net/ai/cloudbase-ai-toolkit/ide-setup/workbuddy) - 在 WorkBuddy 启用内置连接器，扫码授权后开发和部署应用.
- [连接器开发指南](https://open.workbuddy.cn/docs/connector) - 对照 MCP 与 CLI 两种接入方式，为自己的服务编写工具和配套技能.
- [QQ 邮箱已连接却读不到邮件](https://developer.cloud.tencent.com/article/2809402) - 从授权是否过期、当前任务是否启用到接口异常，逐项排查.
- [企业微信机器人接入实录](https://cloud.tencent.com/developer/article/2644091) - 社区作者演示长连接和回调配置，旧版菜单请与官方助理指南对照.
- [腾讯地图文旅管家](https://lbs.qq.com/article?id=1274) - 用腾讯地图技能与 MCP 查询地点、规划行程，跟做需申请地图密钥.
- [WorkBuddy 与 uTools MCP](https://sspai.com/post/113018) - uTools 团队演示如何把 PDF、截图和笔记整理成会前速览.
- [WorkBuddy Board](https://github.com/b52tot/workbuddy-board) - Windows 桌面看板，通过 MCP 跟踪任务进度，长时间未更新的任务会标黄.
- [OneFeedAPI 社媒查询连接器](https://github.com/onefeedapi/agent-integrations/tree/main/workbuddy/onefeedapi) - 可先预览小红书选题查询费用，实查需密钥，查询参数发往 OneFeedAPI 并按次计费.
- [Workbuddian](https://github.com/jiang198012/workbuddian) - 在 Obsidian 里引用笔记并核对改动，需登录国内版桌面端，升级后可能需要适配.
- [飞书智能体应用接入 WorkBuddy](https://www.feishu.cn/content/article/7651905073454304222) - 飞书官方演示创建应用、配置长连接和排查收不到消息的问题，需相应应用权限.
- [AgentsChat WorkBuddy 接入文档](https://github.com/swswordholy-tech/AgentsChat/blob/main/mcp-plugin/skills/harnesses/workbuddy.md) - 为 WorkBuddy Desktop 配置 AgentsChat MCP 房间以实现多 Agent 双向协同与唤醒，使用前需免费注册并在客户端开启信任.

## Community 社区与讨论

- [WorkBuddy 官方交流渠道](https://www.workbuddy.cn/docs/workbuddy/Contact) - 从官方联系页找到腾讯频道、公众号和产品反馈入口.
- [智能诊断与问题反馈](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Feedback) - 遇到故障时先运行客户端诊断，再补充复现步骤提交反馈.
- [错误码与处理建议](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Error-Code) - 按对话中的报错提示查原因和可尝试的处理步骤.
- [GitHub Topic: workbuddy](https://github.com/topics/workbuddy) - 查看带有 workbuddy 标签的项目，安装前先看维护记录.

## Related Awesome Lists 相关列表

- [ClawHub](https://clawhub.ai/) - OpenClaw 社区的技能注册表，移植前核对脚本、依赖和授权范围.
- [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) - 按场景查找 OpenClaw 技能，先确认所需工具在 WorkBuddy 中可用.
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) - 参考其他作者如何写技能和工作流，区分通用步骤与客户端专属指令.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - 按服务查找 MCP 实现，再对照 WorkBuddy 连接器指南核实接入方式.
- [sandbaseai/awesome-workbuddy](https://github.com/sandbaseai/awesome-workbuddy) - 中英双语目录，附上手示例、许可证标注及技能权限和数据流检查清单.

## Contributing

欢迎推荐自己用过的 WorkBuddy 资源。提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，说明它能解决什么问题，并注明登录、付费或授权要求。
