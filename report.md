# GitHub AI 热门项目周报 · 第 13 期 · 2026-12-14：新上榜 9 · 移出 8

- 收录：2026-09-15 至 2026-12-14 创建、Stars > 5,000 的 AI 项目，共 72 个

## 近期趋势

本期最明确的升温是 Agent 制作游戏素材与 3D 的产出：sculta +12854（前 11795），meshmuse、baku、patchmind-free-api-for-blender 等 Blender 相关项目集中出现，加上 sprite-stacking、pixelcore、papercraft 等像素与风格素材技能，形成多个项目佐证。远程统一编排延续升温：orca 由 +15683 升至 +19923，t3code 由 +7539 升至 +8387。安全测试出现新证据：security-audit-skill 由 +2715 升至 +4485，Plumb 新星出现，延续上期分化判断。本地无审查模型在延续，all-uncensored-ai 与 locally-uncensored 同时抬升。Agent 技能工程化仍延续：skills 维持 +5388，ECC +5003。降温和回落方面，rea 由 +8460 降至 +7439，awesome-design-md 由 +6480 降至 +4276，ARTEX 由 +7602 降至 +7164，热度继续回落。

- 3D 与游戏素材技能升温：sculta +12854，meshmuse、baku、patchmind-free-api-for-blender 新星集中出现
- 远程统一编排延续：orca 升至 +19923，t3code 升至 +8387，两者同步抬升
- 安全测试有新证据：security-audit-skill 由 +2715 升至 +4485，Plumb 新星出现
- 本地无审查模型延续：all-uncensored-ai 新入榜 +6400，locally-uncensored 由 +373 加速至 +3625
- 降温：rea 由 +8460 降至 +7439，awesome-design-md 由 +6480 降至 +4276，ARTEX 继续回落

## 本期变化
较第 12 期（2026-12-07，7 天）：
- 新上榜：wrong-nebula/sculta、microsoft/FreeHand、HKUDS/Game-Anything、gary23w/f-ck_data_brokers、51bodila/all-uncensored-ai、ZiChuanLan/freebie-radar、INK-Q/agy-fast、feitangyuan/onetake、elvarofficial/teardown
- 移出：google/elephant-goldfish-model（创建于 2026-09-13，已超出 90 天收录窗口）；Jakeschincariol/instagram-agent-skill（创建于 2026-09-13，已超出 90 天收录窗口）；wrong-nebula/forma（星数跌破门槛，或被判定与 AI 无关）；openfilm/openfilm（星数跌破门槛，或被判定与 AI 无关）；yi1108/printfilm（创建于 2026-09-10，已超出 90 天收录窗口）；Likely7/Veyra-NRVideo（创建于 2026-09-09，已超出 90 天收录窗口）；Folkbench/folkbench（星数跌破门槛，或被判定与 AI 无关）；punkpeye/awesome-remote-mcp-servers（创建于 2026-09-08，已超出 90 天收录窗口）
- 涨星：ccch1mneyyy/dsh-Go +13,554、Niko1221/Strata +8,120、BaaRai/ARTEX +7,448、lemomo-ai/lemo-opuscar +3,126、ersinkoc/phonebox +3,025

## 升星榜（近 7 天 12-07 至 12-13，对比前 7 天 11-30 至 12-06）

测了 951 个近一年创建的 AI 项目：近 7 天涨星 ≥1,000 的 104 个，≥2,000 的 46 个，≥5,000 的 15 个；13 个在加速，61 个创建已超过 90 天，23 个已在主榜。

### 暴涨（近 7 天 ≥5,000）
- [stablyai/orca](https://github.com/stablyai/orca) **+19,923**（前 7 天 +15,683，现 182,220★）：在桌面、手机和远程运行环境中编排 Codex、Claude Code 等编码代理。
- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) **+13,297**（前 7 天 +4,978，现 53,434★）　加速　主榜：DeepSeek Harness 的安卓手机客户端，可本机运行也能连电脑
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) **+12,854**（前 7 天 +11,695，现 25,555★）　主榜：面向 AI Agent 的纯 Rust 无头 3D 建模引擎，提供 CLI、WASM 与 MCP 服务
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) **+8,387**（前 7 天 +7,539，现 100,197★）：在任意电脑或手机上统一控制 Claude Code、Codex 等编码 Agent，支持远程与 Git。
- [Niko1221/Strata](https://github.com/Niko1221/Strata) **+8,105**（前 7 天 +5,747，现 63,234★）　主榜：面向消费级硬件的本地大模型推理引擎，支持 Windows、Linux 与 Mac。
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) **+7,475**（前 7 天 +4,041，现 11,655★）　主榜：微软极简编码 Agent 运行框架，只给模型一个 bash 工具和自管上下文
- [morluto/rea](https://github.com/morluto/rea) **+7,439**（前 7 天 +8,460，现 499,166★）：面向 AI Agent 的逆向工程 MCP，覆盖二进制、应用与运行时行为
- [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) **+7,164**（前 7 天 +7,602，现 41,145★）　主榜：自托管、由 LLM 驱动、带证据留痕的自主渗透测试平台
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) **+6,578**（前 7 天 +4,620，现 212,944★）：让 AI 编码代理像最懒的资深开发者那样，写刚好够用的代码。
- [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) **+6,400**（前 7 天 +0，现 6,566★）　主榜：用一条命令为你的电脑或手机挑选、安装并调优无审查的本地模型。
- [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) **+5,948**（前 7 天 +1,219，现 7,287★）　主榜：用游戏学知识：AI 把学习目标变成可玩的浏览器游戏
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) **+5,653**（前 7 天 +4,017，现 103,126★）：把 HTML/CSS 与可寻址动画确定性渲染成 MP4，面向编码代理的视频框架。
- [mattpocock/skills](https://github.com/mattpocock/skills) **+5,388**（前 7 天 +5,909，现 346,942★）：Matt Pocock 的轻量可组合代理技能，帮助编码代理做真实工程而非氛围编程。
- [tt-a1i/archify](https://github.com/tt-a1i/archify) **+5,243**（前 7 天 +3,276，现 110,093★）：把想法或代码库转成交互式架构图的 Agent 技能
- [affaan-m/ECC](https://github.com/affaan-m/ECC) **+5,003**（前 7 天 +4,964，现 322,756★）：为 Claude Code 等代理提供规划、测试、记忆与安全优化的工程化技能系统。

### 猛涨（近 7 天 2,000–4,999）
- [mksglu/context-mode](https://github.com/mksglu/context-mode) **+4,704**（前 7 天 +394，现 40,012★）　加速：本地插件，将工具输出隔离出编码代理上下文窗口以省 token
- [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) **+4,537**（前 7 天 +0，现 4,550★）：面向量化交易者的 Claude 交易学习地图、策略与回测资源合集
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) **+4,485**（前 7 天 +2,715，现 87,509★）：把编码代理变成安全审计员，分六阶段产出具可复核机器可读发现。
- [RinDig/icm-architect](https://github.com/RinDig/icm-architect) **+4,445**（前 7 天 +5,280，现 12,220★）：Agent 技能：把流程或想法设计成以文件夹结构承载的 ICM 智能体工作区
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) **+4,276**（前 7 天 +6,480，现 140,446★）：知名品牌 DESIGN.md 合集，让编码代理生成风格一致的 UI。

其余 84 个：PurpleDoubleD/locally-uncensored +3,625、Covex-Code/covex-neuron +3,469、Ebony-Vinyl/dsh-our-free-model +3,274、lemomo-ai/lemo-opuscar +3,074、debpalash/VoiceStudio +2,949、heydamir/unslop +2,936、ersinkoc/phonebox +2,931、Graphify-Labs/graphify +2,890、sai2fast/zword +2,855、RitOnchain/awesome-free-ai-apis +2,775、mvanhorn/last30days-skill +2,715、blader/humanizer +2,712、Leonxlnx/taste-skill +2,667、mrnote-ai/MRNote +2,580、Panniantong/Agent-Reach +2,548、tashfeenahmed/freellmapi +2,388、xerj-org/xerj +2,354、yetone/magpie +2,263、elementalsouls/Claude-BugHunter +2,262、ethanplusai/sellbird +2,241、Nutlope/hallmark +2,230、h4ckf0r0day/obscura +2,133、QwinkleTee/fastsh +2,130、multica-ai/andrej-karpathy-skills +2,127、JuneYaooo/rea-video +2,121、cathrynlavery/diagram-design +2,002、amosblomqvist/learnharness +1,999、nightly-labs/openbot +1,930、Zagitta/gpu-unlock +1,884、erkamyaman/rust-anything +1,847、Alishahryar1/free-claude-code +1,839、obsidianmd/obsidian-skills +1,837、HKUDS/CLI-Anything +1,836、xikhar/pixelcore +1,758、kajisho5/ffmpeg-skill +1,751、paperclipai/paperclip +1,745、andrew-babo/muse4ai +1,706、dataelement/dsh-desktop +1,689、gary23w/f-ck_data_brokers +1,621、addyosmani/agent-skills +1,603、OpenMontageInc/OpenMontage +1,562、google/elephant-goldfish-model +1,509、Vincentwei1021/video-shotcraft +1,504、jackwener/OpenCLI +1,488、gamedev-skills/awesome-gamedev-agent-skills +1,479、JuliusBrussee/caveman +1,452、liebridunin1973/meshmuse +1,450、career-ops-hq/career-ops +1,438、doorlessai/stickman-video-director +1,436、cheaper-inference/OmniRoute +1,428、arjun988/blender-skills +1,426、janestreet/agent_skills +1,413、rohitg00/ai-engineering-from-scratch +1,412、ayghri/i-have-adhd +1,408、coreyhaines31/marketingskills +1,399、genspark-ai/genoffice +1,391、monid-ai/monid +1,359、brianlee0113/hire-your-mck +1,355、dickwu/apple-design-skill +1,338、THU-MAIC/OpenMAIC +1,318、alesha-pro/llm.asm +1,287、erkamyaman/sleepytoken +1,277、garrytan/gstack +1,269、tangency-labs/solidcraft +1,253、citrolabs/ego-lite +1,236、openai/mcpfs +1,224、INK-Q/agy-fast +1,150、open-jarvis/OpenJarvis +1,146、ibelick/skills +1,143、ai-job-search-dev/ai-job-search +1,117、maobao-ai/banana3-25d-parallax +1,116、GoogleChrome/modern-web-guidance +1,102、EL4CTEO/rust-blender-mcp +1,095、datawhalechina/how-agentic +1,092、patch-gg/pixelfx +1,078、multica-ai/multica +1,066、NVlabs/nanolize +1,057、xikhar/papercraft +1,022、google-labs-code/stitch-skills +1,020、juansebsol/re-pixel +1,019、vercel-labs/skills +1,010、51bodila/awesome-chatgpt-trading +1,009、larashero3-dotcom/lieflat-less-ai-tone +1,004、Lee-xeo/Claude-Cage +1,000

## 新星（创建于 12-07 至 12-13，≥500★）

**≥2,000★**
- [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) ★ 4,550：面向量化交易者的 Claude 交易学习地图、策略与回测资源合集
- [sai2fast/zword](https://github.com/sai2fast/zword) ★ 2,930：面向 AI Agent 的反编译引擎，用 MCP 把二进制分解为可溯源伪代码
- [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) ★ 2,807：人工校验的免费 AI API 清单，含模型路由、限额与接入代码

**1,000–1,999★**
- [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) ★ 1,455：Blender 的 AI 助手与 MCP 桥接，用自然语言生成物体、材质和灯光
- [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) ★ 1,447：在夜间用剩余 AI 额度驱动编码 Agent，把笔记想法做成项目
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) ★ 1,133：Agent Skill：用 Nano Banana 3 拆层把单张图变成 60fps 2.5D 视差视频
- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) ★ 1,049：用盲审对标估算 AI 顶会论文接收概率与定位的 Agent Skill
- [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) ★ 1,033：一套仓库两条路：从零学量化，或用 AI 交易 Agent 团队实盘

**500–999★**
- [papapitufo/atlas](https://github.com/papapitufo/atlas) ★ 811：Claude Code 插件，把代码库可视化为可下钻的嵌套盒子与变更时间线
- [Jaksenc/icon-design](https://github.com/Jaksenc/icon-design) ★ 774：适配 Claude Code、Codex、Cursor 的图标设计 Agent Skill
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) ★ 758：把 macOS 本机 Gemini.app 任务模式封装为后台 CLI 与 MCP 子代理
- [onuncapca1973/patchmind-free-api-for-blender](https://github.com/onuncapca1973/patchmind-free-api-for-blender) ★ 717：Blender 免费 AI 插件，仅对选中区域做重贴图、换材质与雕刻
- [zhenbai123/GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills) ★ 630：面向多家 AI 编程助手的纯代码视频生成与视频逆向拆解技能包
- [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) ★ 624：面向开发者的提示词工程与 Agent 协作软件开发教程及参考手册
- [anomalyco/baku](https://github.com/anomalyco/baku) ★ 559：Agent 优先的无头 Blender，提供常驻守护进程、CLI 与 MCP
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) ★ 554：Nano Banana 3 像素角色 Agent Skill，提供风格母版与 CC0 骨骼白模
- [Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb) ★ 536：面向封闭源码软件的多 Agent 自主 0-day 漏洞研究框架

## 新锐（创建于 11-14 至 12-06，≥1,000★）

- [xikhar/papercraft](https://github.com/xikhar/papercraft) ★ 4,635：用立体纸艺风格制作游戏、交互场景与网页动画的 Agent 技能
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) ★ 4,503：在 GitHub 免费 runner 上并行跑多个 Claude Code Agent，探索式测试移动 App 并报 Bug
- [openai/mcpfs](https://github.com/openai/mcpfs) ★ 3,943：把 MCP 服务器挂载为只读文件系统，供开发者用 Unix 工具读取资源与执行工具
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) ★ 3,603：AI 原生录屏工具，录制讲解并同时输出给人看和给 Agent 读的内容
- [iamajmeena/neonclipping](https://github.com/iamajmeena/neonclipping) ★ 3,595：本地开源剪辑工具，把长视频自动切成带字幕的竖屏片段，配本地 LLM 选题
- [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron) ★ 3,469：基于 vLLM 为 AWS Trainium 优化的生产级 LLM 推理引擎与内核栈
- [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) ★ 3,389：指导 Agent 逐步提升本地 LLM 推理速度的调优技能
- [ibelick/skills](https://github.com/ibelick/skills) ★ 3,231：给 Coding Agent 用的 UI 技能包，用一条命令安装并生成界面与设计产物
- [xikhar/pixelcore](https://github.com/xikhar/pixelcore) ★ 2,923：面向智能体的像素画创作技能，用内置引擎生成游戏、动画与循环画面
- [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) ★ 2,884：AI 一体化工作台：笔记、白板与真实 Office 文档编辑，面向知识工作者
- [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) ★ 2,364：Agent 技能：把四视图像素画堆叠成可旋转的伪 3D 精灵，用于游戏开发
- [haziqahmedqasmi/PeakCut](https://github.com/haziqahmedqasmi/PeakCut) ★ 2,328：自托管长视频与直播 AI 自动切片工具，需自备 AI 密钥
- [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) ★ 2,182：Windows 原生命令运行器与 MCP 服务，为 AI 编码代理加速命令执行
- [ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections) ★ 2,094：面向 AI 智能体攻击框架的检测规则与 IOC 集合，覆盖多种安全平台

1,000–1,999★ 的 21 个：paipiange/uncensored-nsfw-ai-zh ★1,895、datawhalechina/how-agentic ★1,719、openartifactsai/open-artifacts ★1,559、seeARMS/keystone ★1,535、sybil-solutions/skill-distill ★1,485、NebuSec/ArtexPot ★1,468、EL4CTEO/rust-blender-mcp ★1,459、mankidev/antialgorithm ★1,381、scrolltide/ai-studio-skill ★1,352、sous-labs/songe ★1,332、1276486/ZERO-X-Bypass-Jailbreak ★1,315、infinitary-labs/infinitary-apps ★1,247、NVlabs/nanolize ★1,205、Taku-OS/taku-os ★1,191、erkamyaman/safe-anything ★1,170、xuliang2024/video-watermark-remover ★1,094、Belluxx/sharp-search ★1,076、boringmarketer/boring-marketing-skills ★1,059、juansebsol/re-pixel ★1,045、sherwinvishesh/clara ★1,028、Moh4696/inkworks-skill ★1,017

## 名录

### 编程 Agent 与运行框架

#### [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) ⭐ 25,490

> 监听 GitHub 的主动式编码 Agent 研究原型，以 DeepSeek Harness 插件包形式运行

- **定位**：项目方自述这是研究原型而非 DeepSeek 官方产品，代码不保证达到生产可用标准；它为单个 GitHub 仓库服务，收到授权成员的请求后自行建立工作项、在独立会话和目录中执行，并回到原对话中答复。
- **能做什么**：
  - 监听 GitHub，可选接入飞书，识别授权用户的任务请求
  - 为每个请求建立工作项，使用独立 Agent 会话与目录执行
  - 在原始对话中回复结果，例如提交拉取请求
  - 提供网页面板，展示需要人工处理的事项
  - 仅在被请求或团队规则允许时行动
- **亮点**：
  - 项目方称多数工程由编码 Agent 完成
  - 安装配置由编码 Agent 按 SETUP.md 逐步引导完成
  - 设计原则是占用尽量少的人工注意力
- **适合**：研究自主 Agent 架构的开发者，以及愿意用研究代码自建仓库级编码 Agent 的团队
- ⚠️ 项目方声明这是研究原型，可能存在缺陷，需自行审查和调整后再使用
- ⚠️ 该原型与同团队论文描述的实现并不一致，论文中部分设计尚未实现
- ⚠️ 快照当日已 41 天未更新（最后推送 2026-11-03）

#### [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) ⭐ 16,673

> 录制原应用行为，让编程 Agent 分块改写为 Rust 并逐块验证一致

- **定位**：面向 TypeScript/JavaScript、Python、C、Go、Ruby、Java、Kotlin、PHP、C# 应用，先录制原程序行为，再由编码 Agent 或人逐块写 Rust，每块与录制结果比对通过后才切换，最终得到纯 Rust 应用。
- **能做什么**：
  - 录制原程序行为，逐块校验 Rust 改写结果
  - 支持 CLI、HTTP 服务和库，也可只移植慢的热点函数
  - 生成桥接层，保持原有 API 不变，可随时回退到原实现
  - 支持 Claude Code、Codex、Cursor 等 Agent 接入
  - 用 fuzz、bench、gate 检查未覆盖输入、性能与完成度
- **亮点**：
  - 项目方数据：Prettier 命令行 128.6s 降至 6.9s
  - 项目方数据：json-server 空闲内存 74MB 降至 3.5MB
  - 项目方数据：Fuse.js 每查询 91.2ms 降至 2.8ms
- **适合**：希望把现有应用或性能热点迁移到 Rust、并用编码 Agent 保证行为一致的开发者。
- **上手**：`cargo install rust-anything` 随后运行 rust-anything setup 注册到 Claude Code、Codex 等 Agent；也可用 npm 或预编译二进制安装。
- ⚠️ record 与 app record 会用大量生成输入反复执行原代码，涉及写文件、数据库和网络的代码会重复执行，README 要求先在项目副本、测试库上运行并移除生产凭据。

#### [microsoft/FreeHand](https://github.com/microsoft/FreeHand) ⭐ 11,655

> 微软极简编码 Agent 运行框架，只给模型一个 bash 工具和自管上下文

- **定位**：把 Bitter Lesson 用到 Agent harness：不预设工作流，只提供约 200 词运行时说明、单个 bash 工具和可由模型自行管理的上下文，面向前沿模型做终端编码任务。提供终端、浏览器界面和测试版桌面应用。
- **能做什么**：
  - 只给一个 bash 工具，命令超时由模型自行设定
  - 上下文由模型在运行时自行裁剪，自动压缩默认关闭
  - 每轮向模型展示上下文、token、费用与耗时计量
  - 终端、freehand web 浏览器和测试版桌面共享同一会话
  - 支持 OpenAI、Anthropic、Copilot、Bedrock、Vertex 等接入
- **亮点**：
  - 项目方数据：11 组基准最高分、最低成本，平均任务耗时最短
  - 项目方数据：对比第一方 harness 高 5.1 分、成本低 45%
  - 项目方说明：使用较弱模型时传统 harness 反而更好
- **适合**：使用前沿模型做终端编码任务的开发者，需要可切换模型、查看费用与上下文占用的命令行或桌面环境。
- **上手**：`pip install freehand-ai` 支持 macOS 和 Linux，需 Python 3.10+；也可用 README 的 install.sh 脚本安装。之后运行 freehand login 登录。
- ⚠️ 没有沙箱，也没有审批提示，模型命令会以你的用户权限执行，应只在容器或虚拟机中运行不可信代码。

#### [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) ⭐ 10,180

> 让 Claude 等编程 Agent 为任意 PC 游戏做 Mod 的技能包与工具集

- **定位**：以 Agent Skills 加 fal MCP 和 um CLI 的形式，把侦察、逆向、建 Mod、生成素材、游戏内验证、录视频、写经验笔记串成 Agent 可执行的固定流程，支持 Claude Code、Codex、Gemini CLI、Cursor 等。
- **能做什么**：
  - 固定十步流程：检索知识库、侦察选路、备份存档、读代码、做最小切片、生成素材、游戏内验证、录制、打包、写笔记
  - 用 fal 生成图像、3D、音频素材，也可接本地 ComfyUI
  - knowledge/ 收录各游戏实际 Mod 经验笔记，结束可提 PR 共享
  - 提供 um CLI，可搜索知识库、新建和检查笔记
  - 自带三个子 Agent 编排长周期 Mod，token 消耗为数倍
- **亮点**：
  - 示例含 Terraria 的 Fal Arsenal、帝国时代 II 新文明、GTA V 内跑 Minecraft
  - 拒绝注入带反作弊的在线游戏，不做对抗其他玩家的作弊
  - 不附带游戏文件或反编译产物，改动前备份存档
- **适合**：想用 AI Agent 给自有 PC 游戏做 Mod 的玩家与 Mod 作者，需熟悉命令行与游戏引擎概念。
- **上手**：`/plugin marketplace add rehan-remade/universal-modder` Claude Code 中先加市场，再执行 /plugin install universal-modder@universal-modder；其他 Agent 各有对应安装方式。
- ⚠️ 对游戏程序做注入与逆向改动，可能违反部分游戏的用户协议或服务条款
- ⚠️ 生成的素材来自 fal 等外部付费服务，需自行确认版权与商用授权

#### [zai-org/ZCode](https://github.com/zai-org/ZCode) ⭐ 9,189

> Z.ai 的 AI 编程工作台，含桌面端、Web 界面和终端 Agent。

- **定位**：同一套 Agent 运行时提供三种入口：Electron 桌面应用、浏览器 Web 界面和终端 TUI；仓库包含客户端、后端服务、共享 UI 以及 Agent CLI 与运行时源码。
- **能做什么**：
  - 桌面 Electron 应用，默认使用生产服务配置
  - Web 开发模式同时启动前端 5173 与后端 3030
  - 命令行版 zcode 默认进 TUI，加 --web 启动网页界面
  - 支持 SSH/WSL 远程工作区，资源经 SFTP 上传
  - UI Plugin 机制，官方给出 Excalidraw 画布协作示例
- **亮点**：
  - 命令行版 zcode 在本机运行，无需 Electron
  - Web 模式默认监听 127.0.0.1，监听非本机地址时默认生成访问令牌
  - CLI 与运行时源码以普通目录随仓库克隆，无需 submodule
- **适合**：想在桌面、浏览器或终端里用 AI 写代码的开发者，以及需要改源码或开发插件的贡献者。
- **上手**：`pnpm bootstrap` 需先准备 Git、Node.js 24.14.0 和 pnpm 10.33.2，命令在仓库根目录执行；之后可用 pnpm dev:desktop。
- ⚠️ Web 模式可通过 --no-token 或 --host 0.0.0.0 关闭或削弱访问令牌认证，暴露到局域网前需自行确认。

#### [expo/exact](https://github.com/expo/exact) ⭐ 6,166

> 面向编码 Agent 的全平台原生应用框架，用 Rust 实现

- **定位**：Exact 用一份源代码在 Web、iOS、macOS、Android、Linux 上构建原生应用：Web 用真实 DOM，Apple 平台用 UIKit/AppKit，Android 用 RenderNode，Linux/Windows 用直接绘制。项目自称为 Agent N…
- **能做什么**：
  - 内置 10 个驱动操作（tree、screenshot、tap、type 等），通过 scripts/agent.mjs 操控所有平台
  - 时间可确定性推进，驱动模式下时钟只在命令下前进，测试无需 sleep
  - verify 一条命令完成构建、测试、明暗模式、多宽度、无障碍树等检查
  - UI 用紧凑强类型语言 Contract 声明，整份应用可放入模型上下文窗口
  - 可选加载 GPU 画布、Markdown 编辑器、游戏引擎等按需产物
- **亮点**：
  - 项目方数据：冷启动与编辑到呈现均以 100 ms p50 为目标，首帧前零应用 JS，Web 运行时约 20 KB
  - 项目方数据：RealWorld 基准上 Web 构建 26 KB，对比 React 19 的 81 KB
  - 所有性能预算在每次变更和每小时检查，回归自动二分定位
- **适合**：希望在多平台上构建原生应用、并由编码 Agent 参与开发与验证的开发者；需要 Rust、Bun，macOS 需 Xcode。
- **上手**：`bun scripts/exact.mjs setup` 需先克隆仓库并安装 Rust 与 Bun 1.4.2；setup 一次性配置工具链、Hermes 包与 Playwright Chromium。
- ⚠️ 项目仅处于 pre-1.0 阶段，没有打包发布、API 稳定性保证或向后兼容层，只能从仓库检出构建
- ⚠️ README 明确说明 Windows 支持仍属早期、Android 的 Material 3 打磨尚未完成

### Agent 平台与基础设施

#### [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) ⭐ 98,240

> dsh 的模型 provider 插件，装后免登录免 API Key 使用免费模型车道

- **定位**：DeepSeek Harness 的纯挂载式插件，往模型选择器里加入免密免费车道、十个账号渠道和 77 家聚合渠道，并附带本地网关、降级链和省 Token 功能，不改内核、零依赖。
- **能做什么**：
  - 免费车道直连 OpenCode 免密网关与 Kilo 免费池，无需账号或 Key
  - 十个账号渠道开箱即用，聚合渠道内置 77 家提供商可填自己的 Key
  - 按原值下发 reasoning_effort，其余模型走预算阶梯控制思考开销
  - 本地网关提供 Chat Completions、Responses、Anthropic Messages 三种协议
  - 多个模型可串成 combo 降级链，正文前失败静默换下一环
- **亮点**：
  - 本地转发默认只绑 127.0.0.1:18899，无 Key 请求一律拒绝
  - 省 Token 会在请求发出前重写 tool_result，README 举例 40 KB 的 git diff 可去掉约九成字节
  - 源码为明文 JavaScript，无构建步骤，需 Node ^22.19.0 或 >=24.0.0
- **适合**：使用 DeepSeek Harness、想免 Key 试用模型或统一管理多渠道模型的开发者与团队。
- **上手**：`dsh plugin --profile web add /绝对路径/dsh-our-free-model` 装完重启一次应用；--profile 填实际使用的 profile 名，桌面端需在插件管理器里装。
- ⚠️ 免费车道的 prompt 会发往 OpenCode、Kilo 等第三方上游，README 明确提示勿发送密码、密钥或敏感信息。
- ⚠️ README 声明上游服务条款由使用者遵守，违规导致的限流或封禁后果自负。
- ⚠️ 插件会向 EAC 网关发送整形后的完整请求体（提示词、上下文、工具结果与附件），运营方可见正文。
- ⚠️ GitHub 元数据许可证为 NOASSERTION，仓库自称 MIT 但分发包内含 GPL-3.0、AGPL-3.0-only、Apache-2.0 等第三方组件。
- ⚠️ npm 上裸名 dsh-our-free-model 由第三方打包，README 称其文件被改动且本仓库从未有过，应改用带 scope 的包。
- ⚠️ 许可证未声明或非标准，商用前请确认授权

#### [yetone/magpie](https://github.com/yetone/magpie) ⭐ 48,680

> 把已付费的订阅与 API 汇成一处，供任意编程 Agent 调用

- **定位**：本地网关把 Claude、ChatGPT、Copilot、GLM、Kimi 等订阅和 API Key 统一成 provider/model，在 Claude Code、Codex 等 Agent 之间按需切换，配额用尽时自动切换账号或模型。
- **能做什么**：
  - 支持预设、兼容 URL 和订阅登录，模型列表随厂商刷新
  - Claude Code、Codex 等 Agent 一键选模型，原子改写配置保留注释格式
  - 路由组支持 smart、order、rotate、usage、pace 五种分配模式
  - Profile 可整体保存和切换各 Agent 配置
  - 隐私遮罩开在 Settings→Privacy，默认关闭
- **亮点**：
  - 网关监听 127.0.0.1:3425，兼容 OpenAI Chat/Responses、Anthropic、Gemini 并互转
  - 某账号配额耗尽时切换同订阅的其他账号或组内其他模型
  - 可选本机模型识别地址、密码等规则找不到的信息，需下载 1.6 GB
- **适合**：同时使用多个编程 Agent、多家模型服务商或多个账号的开发者；只用单一 Agent 官方套餐的用户不需要。
- **上手**：`curl -fsSL https://usemagpie.ai/install.sh | sh` 也可从 usemagpie.ai 下载安装包；装好后在 Providers→Add provider 添加密钥或登录订阅。
- ⚠️ 默认会读取 Claude Code、Codex 的登录文件和钥匙串来发现订阅账号，需在隐私设置中关闭该功能
- ⚠️ 通过网关把订阅与账号凭据用于其他 Agent，可能违反各服务商的使用条款

#### [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) ⭐ 25,552

> 面向 AI Agent 的纯 Rust 无头 3D 建模引擎，提供 CLI、WASM 与 MCP 服务

- **定位**：Sculta 用单个纯 Rust 二进制替代无头 Blender 的网格建模、布尔运算与预览流程，提供声明式 Sculta-Pipe 管道语言、语义选择器、严格流形布尔运算以及零 GPU 渲染器，并可作为 MCP 服务供 Agent 调用。
- **能做什么**：
  - Sculta-Pipe 声明式管道语言，支持语义选择器，无需依赖顶点编号
  - 纯 Rust 多面体网格内核：布尔运算、倒角、抽壳、细分、放样、扫掠等
  - 支持导入导出 GLB、OBJ、STL、3MF、STEP、SVG、PNG，可选导出 .blend
  - 内置零 GPU 四视图 PNG 渲染与矢量 SVG 工程蓝图（sculta draw）
  - 可作为 MCP 服务（4 个工具）或通过 npm WASM、原生二进制运行
- **亮点**：
  - 项目方数据：冷启动加 GLB 导出 15.3ms，对比 Blender 1306.8ms，约 77–89 倍
  - 项目方数据：12 个模型的通过率为 95.5%–100%，对比 bpy 的 79.1%
  - 原生二进制约 1.7–1.8MB，WASM 约 0.8MB，无 GPU 依赖
- **适合**：希望通过 CLI、MCP 或 WASM 让 AI Agent 直接生成并导出 3D 模型的开发者与 Agent 集成方
- **上手**：`npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF` 通过 npm 运行 WASM 版，无需安装；也可从源码用 cargo 构建原生二进制

#### [browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast) ⭐ 25,060

> 带动态索引动作空间的浏览器 Agent，一次请求完成操作与元素选择

- **定位**：用 TypeSafe 的 Jev 策略取代截图式循环：每次观察生成编号元素表，一个请求同时输出操作和点击目标，只有 TYPE_TEXT 时才调用小模型生成文本。项目现为 Browser Use 的 ultrafast 模式原型，仓库保留为原始实验。
- **能做什么**：
  - 观察后生成编号元素表，可选操作为点击、输入、选择、滚动、等待、完成、受阻
  - 操作与目标共用一次网络往返，目标候选仅含兼容元素
  - 默认循环不含截图，只读取可见文本的结构化状态
  - 执行前校验页面新鲜度、实际几何与遮挡情况
  - 内置本地 inspector，可查看操作概率并逐步选择下一个动作
- **亮点**：
  - 项目方数据：苏黎世到伦敦 Google Flights 任务 7,073 ms，计时含模型调用与加载等待
  - 项目方数据：六次交替运行中两版本均 3/3 通过，中位耗时 9.450 s→7.092 s，浏览器协议调用 1,092→101
  - 作者说明这只是同一任务三次重复，不构成通用可靠性基准
- **适合**：想研究或复用轻量浏览器 Agent 决策循环的开发者；需要自备 TypeSafe 与文本模型 API Key。
- **上手**：`git clone https://github.com/browser-use/jev-ultrafast.git
cd jev-ultrafast
uv sync
cp .env.example .env
uv run jev` 先在 .env 填入 TYPESAFE_API_KEY 与 TEXT_MODEL_API_KEY，再打开 http://127.0.0.1:8766 运行演示。
- ⚠️ 通过浏览器自动化操作 Google Flights 等第三方网站，可能触及这些站点的服务条款。
- ⚠️ 接管现有 Chrome 配置文件共享登录状态，演示脚本会裁剪 Google 账号条带，但本地凭证与原始轨迹需自行保管。

#### [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) ⭐ 12,067

> 11 个 Claude 技能：扫描图表、追踪新闻、择时进出并回放交易结果

- **定位**：面向日内交易的 Claude 技能包，由标准库 Python 工具读取 Yahoo Finance、SEC EDGAR 等免费公开数据，串联扫描、择时、风控、下单到告警的完整流程，默认纸面交易。
- **能做什么**：
  - 扫描数千张图表，寻找开盘区间突破、旗形、超卖反弹等形态
  - 逐根 K 线盯盘，给出等待、触发或过期信号
  - 入场前设好止损止盈，按预算和单笔最大亏损计算仓位
  - 时间机器从个股近 60 天 5 分钟线模拟 1 万次后续走势，并回放历史触发记录
  - 读取财报、突发新闻与国会交易披露文件
- **亮点**：
  - 所有工具为纯 Python 3.8+ 标准库实现，无需安装依赖
  - 示例中 TSLA 模拟结果：目标先到 29.4%，止损先到 25.5%，收盘仍未了结 45.1%（项目方数据）
  - 默认纸面交易，任何订单都需用户在对话中确认后才提交
- **适合**：使用 Claude Code 或 Claude 桌面端、关注日内交易的个人交易者与开发者
- **上手**：`/plugin marketplace add Jakeschincariol/day-trader-skill` 在 Claude Code 中执行后，再运行 /plugin install day-trader-skill@day-trader-skill 安装；SEC 相关工具需在 co…
- ⚠️ 项目方明确警告：时间机器是模拟而非预测，止损只是计划而非保证，快速行情或跳空时可能大幅滑点
- ⚠️ 项目方说明 Yahoo Finance 图表接口非官方 API，可能延迟、变更或限流，且扫描基于 1 或 5 分钟 K 线而非逐笔
- ⚠️ 项目方提醒多数日内交易者亏损，本软件不构成投资建议
- ⚠️ 快照当日已 55 天未更新（最后推送 2026-10-20）

#### [Lee-xeo/Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) ⭐ 11,691

> 为 Claude 定制的本地轻量虚拟机，隔离网络与浏览器指纹

- **定位**：一个桌面程序，用 macOS、Windows 或 Linux 客机隔离运行 Claude Code、Claude Desktop 和浏览器，由 Cage 接管代理与网络出口，统一管理多账号、远程服务器和手机接续。基于 agent-vm 二次开发。
- **能做什么**：
  - 客机系统可选 macOS、Windows、Debian 或 Ubuntu
  - 内置代理管理，导入 Clash/Mihomo 订阅并选节点
  - 隔离时区、语言等指纹，可选与代理 IP 自动同步
  - 多 Claude Code 账号查看额度、分配与切换
  - Android/iPhone 配对电脑接续对话与工具审批
- **亮点**：
  - 内置网络与隔离检查，关键检查失败时环境保持离线，代理不可用无直连回退
  - 项目方数据：环境检测结果见 README 截图，社区浏览器检测仅供参考
  - 主许可 MIT；Mihomo 按 GPL-3.0 独立分发，附 NOTICE 与第三方许可
- **适合**：需要在本地隔离环境中使用 Claude Code、Claude Desktop，并管理多账号或远程环境的开发者
- **上手**：从项目主页下载对应平台安装包，拖入应用程序后按引导配置自己的代理，再新建终端输入 claude 完成授权
- ⚠️ README 称网络检查无法保证账户不受平台限制，项目面向规避封号场景，可能违反 Anthropic 服务条款
- ⚠️ 共享项目中的修改和删除直接作用于本机原文件，包括 Git 操作
- ⚠️ 同一配置下各项目共用客机系统、工具、账户与文件系统，项目间无独立隔离
- ⚠️ 默认公网出站仅支持 IPv4 TCP，UDP、IPv6、ICMP 及局域网直连受限

#### [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) ⭐ 10,564

> 可自托管的团队 AI Agent 编排引擎，多 harness 协作并按验收标准交付

- **定位**：把需求变成带验收标准的工单，分配给人或 Agent，由另一个 harness 用不同模型复核，最终由提出人签收，全程留痕；适合团队统一管理和沉淀 AI 工作方式。
- **能做什么**：
  - 一个 harness 执行、另一个模型 harness 按验收标准复核
  - 支持 Pi、OpenCode、DeepSeek Harness、Qwen Code、Kimi Code、Codex 等运行时，会话中可切换
  - 成功的对话可保存为插件，供团队复用并持续改进
  - 插件需审核后授权给团队或个人，可撤销，含角色、用量、成本与审计日志
  - 支持 Docker 自托管部署，含 Hub、管理控制台与 PostgreSQL
- **亮点**：
  - 以验收标准先行、AI 复核、人工签收的流程保证交付可信
  - 项目方说明：当前为公开测试版，建议在生产使用前先评估
  - 程序和模型分离，支持 ACP 的程序可通过目录声明接入
- **适合**：需要统一管理多个 AI Agent 与模型的开发团队、技术负责人和企业内部平台团队
- **上手**：`sh start.sh --desktop` 需先克隆仓库；Windows 用 .\start.cmd --desktop。首次运行会安装依赖并启动 Hub、管理控制台和桌面客户端。
- ⚠️ 项目处于公开测试阶段，README 建议在生产使用前先评估
- ⚠️ 官方在线演示仅供评估，README 明确要求勿上传真实业务数据或敏感信息

#### [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) ⭐ 9,119

> 为编程 Agent 跨会话学习经验、削减 token 成本的可逆插件

- **定位**：微软开源的编码 Agent 成本控制插件，不改 Agent 本身，从同一仓库的历史会话中学习经验并减少重复浪费，支持 Claude Code、Codex、Copilot CLI、Pi 等，数据保存在本机。
- **能做什么**：
  - 微技能机制：从重复失败中提取仓库经验，需三次会话确认才注入
  - 工具裁剪：按未使用次数与跨会话数移除工具定义，可一键恢复
  - 失败循环干预：判定卡死后向 Agent 追加改道提示，不会自动终止回合
  - 经 Agent 自身设置注入事实与移除工具，不依赖 Agent 学新工具
  - 用缓存计价统计会话成本，并计入插件自身模型调用费用
- **亮点**：
  - 项目方数据：277 个 SWE-Bench 任务上均值成本降 18.4–30.9%，30 个仓库与组合单元格全部更便宜
  - 项目方数据：Web-Bench 成本降低 16–21%，两个安全审计基准降低 6–20%
  - 复用宿主 Agent 登录与套餐，无需独立 API Key，学习结果保存在 ~/.tokeneconomizer
- **适合**：长期在同一仓库反复使用 Claude Code、Codex、Copilot CLI 等编程 Agent、希望降低 token 费用的开发者
- **上手**：`git clone https://github.com/microsoft/TokenEconomizer.git
claude plugin marketplace add "$PWD/TokenEconomizer"
claude plugin install tokeneconomizer@tokeneconomizer` 需 Python 3.10+ 且在 PATH 中；克隆后需保留目录。其他 Agent 安装方式见 README。
- ⚠️ 非标准或实验性接入：Cursor、Grok Build、Antigravity CLI 等为实验支持，部分机制不可用

#### [tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) ⭐ 8,071

> Claude Code 插件：用 Jev 打分删除过期工具调用，替代有损压缩摘要

- **定位**：一个 npm 库兼 Claude Code 插件，在上下文压缩时不让模型改写历史，只对每次工具调用和结果打分，删除或截断不再需要的部分，保留内容逐字不变。
- **能做什么**：
  - 每条 tool_use 与 tool_result 配对打分，保留或删除，不重写文本
  - 按阶段裁剪状态以塞进 25k token 上限，仍不合适则抛错
  - 问题分批并发请求，受 30k token 请求上限约束
  - 结果可保留、截断为前 300 字符，或整条删除
  - 可选替换 Claude Code 内置压缩，失败时回退摘要
- **亮点**：
  - 用户与助手文本逐字保留且顺序不变，只动工具调用和结果
  - 导出 JevAsker 接口和构建、解析、裁剪等底层函数，可自接传输
  - 删除有概率阈值，结果可被重新运行，但概率不等于可安全删除的证据
- **适合**：使用 Claude Code 且在意上下文压缩丢失文件路径、报错等细节的开发者，以及需要可嵌入压缩库的工程师。
- **上手**：`npm install fast-jev-compaction` 需先 export TYPESAFE_API_KEY；插件方式需 Claude Code 2.1.274+ 并开启函数钩子早期访问开关。
- ⚠️ 快照当日已 87 天未更新（最后推送 2026-09-18）

#### [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) ⭐ 7,682

> 栖身 Mac 刘海与 iPhone 的 AI 编码 Agent 监控与审批小助手

- **定位**：Coucou 在 Mac 刘海（Windows/Linux 为屏幕顶部、手机上为锁屏与灵动岛）显示 Claude Code、Codex、Cursor、Gemini CLI 等 Agent 的实时会话，可直接审批权限请求、回答提问、跳转对应终端，并附带听写、笔记与记忆功能。
- **能做什么**：
  - 实时展示各编码 Agent 的会话、文件改动与 +N −M 行数，可点开看 diff
  - 在刘海里 Allow/Deny/Always 审批 Claude Code 权限，并回答 AskUserQuestion 选项
  - 按住快捷键说话，松开即在任意应用粘贴文字，可选 Parakeet 离线识别
  - Notetaker 录麦克风与系统声音，生成逐人转录、摘要与待办
  - Mochis 小 Agent 基于记忆在仓库副本中产出草稿 PR、评审或回复，需你点击才发出
- **亮点**：
  - Mac 端全部功能免费开源（MIT），另有每月 9 美元的 Coucou Cloud 让 Mochis 在 Mac 休眠时继续工作
  - 项目方数据：Parakeet 离线听写支持 25 种语言，模型约 650 MB，仅 Apple 芯片
  - 记忆与统计只存本机，Coucou Cloud 使用你自己的 Anthropic Key
- **适合**：日常使用 Claude Code、Codex、Cursor 等命令行/编辑器 AI Agent 的 Mac 开发者，也会用到 iPhone/Android 端。
- **上手**：`npm install -g coucou-brain` 这是记忆功能的可选组件，安装后运行 brain index 建立索引；应用本身从 GitHub 或官网下载安装。
- ⚠️ Mochis 通过 Claude 订阅运行并产出 PR/评审/回复，虽有点击确认，仍可能改动你的仓库，建议先用独立副本或分支。
- ⚠️ 应用含加密资产组合、邮件与 Stripe 等集成，开启后会把对应账户数据接入本地应用。
- ⚠️ Notetaker 录音前需告知通话参与者，否则可能涉及当地录音法规。

#### [n8n-io/nod](https://github.com/n8n-io/nod) ⭐ 7,535

> n8n 团队开源的个人 AI Agent，自带电脑，能在真实网站上替你办事

- **定位**：运行在本机或自有服务器的个人 Agent，用你选择的模型，在真实浏览器和 App 中执行催发票、准备通话、取消试用等任务；动作前会先征求你的同意，文件、记忆和登录信息都留在本地。
- **能做什么**：
  - 运行在你自己的电脑或服务器上，文件、记忆、登录信息保存在本地
  - 可选模型：OpenAI、Anthropic、Gemini、Bedrock 等 20 多家或自建服务
  - 服务端信任检查按请求和规则审核每一步，未覆盖的操作等你确认
  - Vault 在网站上私下填写密码、验证码和卡号，不交给模型
  - Usage 记录每项操作和花费，API 模型可设月度上限
- **亮点**：
  - 策略在服务端而非提示词：信任检查、Vault、支付与限额都由服务端执行
  - App、网页和浏览器的返回结果以数据而非指令的形式交给模型
  - 项目方数据：240 个测试决策中 GPT-6.1 Sol 与 Claude Opus 5.5 全部正确，Claude Haiku 5.5…
- **适合**：希望用大模型自动处理网页与 App 日常事务、又在意数据留在本地的个人用户和小团队
- **上手**：`git clone https://github.com/n8n-io/nod.git
cd nod
corepack enable
pnpm start` macOS 或 Linux 需先装 Node.js 24.21+、pnpm 和 Docker；Linux Vault 密钥与访问链接见官方文档
- ⚠️ 核心功能是用浏览器自动化操作第三方网站和账号，可能违反相关服务条款
- ⚠️ 安全性依赖模型判断，且项目仍为研究预览版
- ⚠️ 默认使用 n8n 托管的连接服务，并默认向 n8n 发送基本使用数据，可在设置中关闭

#### [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) ⭐ 7,409

> 让命令行 Agent 在后台自动接活、遇到拿不准的事再找你拍板的本地调度中台

- **定位**：一个零依赖的本地自动化中台，把定时任务、Webhook 等事件按规则派给 Claude Code、Codex 等命令行 Agent，任务跑完即退出；需要人工决策时通过飞书、桌面通知等推送卡片，你回答后它接回原会话继续。
- **能做什么**：
  - 用 rules.json 写清什么事、交给谁、在哪个目录干，不需要写胶水代码
  - 事件、Agent、通知通道、交付流水线四个方向都可替换，支持第三方插件
  - Agent 在最后一条回复里用代码块提问、通知或预约复查
  - 待决策时进程退出，不占后台进程也不消耗 Token，回答后接回原会话
  - 内置八套场景模板：早报、Issue 跟进、告警排查、收件箱分诊等
- **亮点**：
  - 内核零运行时依赖，状态从只追加日志事件溯源，可一条命令查清每轮来龙去脉
  - 外部文字只作资料放进文件、不拼进提示词，事件里带 cwd/agent 字段会被拒收
  - 项目方数据：冷启动 88.78 ms，空闲内存 59.94 MB，派活 p99 1.82 ms
- **适合**：使用 Claude Code、Codex 等命令行 Agent、想让它们在本机后台自动处理重复任务并保留人工确认环节的开发者。
- **上手**：`curl -fsSL https://raw.githubusercontent.com/KKKKhazix/agent-autoloop/main/install.sh | sh` Windows 用 README 中的 PowerShell 安装脚本；需 Node 24+、Git 和已登录的命令行 Agent，装好运行 agent-autoloop try…
- ⚠️ 直接调用本机已登录的模型订阅额度，README 建议高频自动化或对外提供服务时改用 API Key

#### [CopilotKit/OpenDots](https://github.com/CopilotKit/OpenDots) ⭐ 6,931

> 开源的多智能体工作区模板，每个 Dot 都有独立电脑，覆盖网页、通话和 Slack。

- **定位**：基于 CopilotKit 与 AG-UI 搭建的常驻 AI 同事模板，不是托管产品，需要自行部署并配置模型、Intelligence 和渠道服务。仓库已停止维护，代码已并入 OpenBot 作为一个皮肤。
- **能做什么**：
  - 每个 Dot 可配置名称、角色、指令与工具权限
  - Dot 拥有独立电脑，浏览器、文件和终端跨重启保留
  - 保存页面前弹出审批卡片，可选批准或拒绝
  - 可接入任意 MCP 服务器工具，写操作需审批
  - 支持实时语音通话与 Slack 频道对话
- **亮点**：
  - 页面存储于本地 SQLite，对话走 CopilotKit Intelligence
  - 可选接入 Composio 使用邮箱、日历等真实账号
  - 项目方说明原仓库不再维护，新工作转向 OpenBot
- **适合**：想自建常驻 AI 同事工作区的开发者与团队，需能自行部署并配置模型、Intelligence 及渠道服务。
- **上手**：`npm run dev` 需 Node.js 24，先 git clone、npm ci、复制 .env.example 为 .env；对话前还需配置 Intelligence 项目和模型。
- ⚠️ Composio 连接的真实邮箱、日历等账号会被 Dot 操作，README 建议先用只读请求和测试账号
- ⚠️ 浏览器自动化可使 Dot 操作第三方网页服务，可能违反其服务条款
- ⚠️ 公开网络搜索默认把查询和选定 URL 发送给 Parallel，需设 WEB_SEARCH_PROVIDER=disabled 关闭
- ⚠️ 对话与工具调用默认发送到 CopilotKit 云端 Intelligence，除非使用本地评估部署

#### [vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network) ⭐ 6,575

> 让 AI Agent 用 USDC 按次付费调用 x402 API 的非托管客户端

- **定位**：开源的 TypeScript 客户端与 SDK，提供本地钱包、按次付费和消费上限，供终端、MCP 客户端或代码发现并支付 x402 API，默认在 Base 上用 USDC 结算。
- **能做什么**：
  - 同时搜索多个 x402 目录并合并结果，标注来源
  - 签名前应用消费上限，每次付款生成本地收据
  - 提供 CLI、stdio MCP 服务器和 SDK，共用同一钱包
  - 可为每个 Agent 分配独立且带上限的账户
  - 启用 Arc 网络后可跨账户转账，由 vAPI 支付 gas
- **亮点**：
  - 付款直接发往 API 端点，无支付代理、无服务端签名
  - MCP 服务器不提供暴露助记词或私钥的工具
  - 运行于本机的组件全部开源，采用 Apache-2.0 许可
- **适合**：需要让 Agent 按次付费调用 API 的开发者，以及使用 Claude Code、Cursor、Codex 等 MCP 客户端的用户。
- **上手**：`npm i -g vapi-network` 需 Node.js 22+；随后运行 vapi setup 创建或恢复钱包，再 vapi fund 充值。
- ⚠️ 恢复短语只能由用户自行备份，vAPI 无法代为恢复；钱包密钥丢失即无法找回
- ⚠️ 客户端会把搜索、充值、云备份等操作发送给托管服务，这些服务的源码不在本仓库，且付款标识会带上 vapi 客户端标记
- ⚠️ 实验性的 Railway 部署需要显式导出成员密钥

#### [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) ⭐ 6,156

> 用 7 美元的 ESP32 板让 AI 模型操控真实 iPhone

- **定位**：iPhone 通过 AirPlay 把屏幕投给 ESP32 板，板子再把画面转发给手机上的 App；App 调用任意 OpenAI 兼容视觉模型做规划，通过 USB HID 模拟鼠标键盘点击屏幕。无需 Mac、开发者账号或越狱。
- **能做什么**：
  - AirPlay 屏幕镜像传到板子，App 解码后送入视觉模型
  - 板子作标准 USB 鼠标键盘，配合 AssistiveTouch 点击滑动
  - 任务可在后台运行，中断后从同一步暂停恢复
  - 每次运行保存在手机，可逐步回放并导出操作轨迹
  - 可选：提供 MCP 服务器与 Claude Code 插件，供编码 Agent 调用
- **亮点**：
  - 整个方案只需一台 iPhone 和一块约 7 美元的 Seeed XIAO ESP32S3
  - 步骤主要耗时在模型，项目方称每步需数秒
  - 项目方称免费模型线路为共享资源，可能返回 HTTP 503 导致运行卡住
- **适合**：想让 AI 直接操作 iPhone、又没有 Mac 或开发者环境的人；以及想把手机接入编码 Agent 的开发者。
- **上手**：`arduino-cli lib install "NimBLE-Arduino@2.5.1"` 还须安装 ESP32 core 3.3.x，再运行 hardware/flash.sh 烧录；没有 Mac 可在 Chrome/Edge 浏览器中刷固件。
- ⚠️ App 通过 USB HID 模拟鼠标键盘自动操作第三方 App 和账号，可能违反其服务条款
- ⚠️ 使用免费共享模型线路时，截图和任务内容会发送给外部服务

#### [kuafuai/andee](https://github.com/kuafuai/andee) ⭐ 5,066

> 住在 Android 手机或 Mac 上的 AI 助手，像你一样操作任意 App。

- **定位**：一个设备常驻型个人 Agent：在设备本地运行，读取无障碍树和截图来操作任意 App，无需集成或 Root，支持任意 OpenAI 兼容模型，记忆和密码只留在本机。
- **能做什么**：
  - 读无障碍树与带标注网格截图，按格子点按，不做坐标计算
  - 支持任意 OpenAI 兼容模型，英文界面默认 OpenAI、中文默认 DeepSeek
  - 记忆笔记本仅存本机且可逐条删除，不上传
  - 自带四种现成场景：盯消息、清订阅、记会议、抢预约
  - 两台设备扫码配对，可互相派活
- **亮点**：
  - 安卓与 macOS 共用同一套 Agent 循环，代码开源可查
  - 第三方 App 无需提供接口，凡能用手指完成的操作它都能做
  - 检测到微信首个注入点击会破坏窗口，调度器直接拒绝在微信内点按
- **适合**：希望拥有本地常驻、可审计的手机或 Mac 个人 Agent 的用户，需要自行准备模型与语音 Key。
- **上手**：README 只提供 CodeFlying 在线一键构建与 GitHub Release 安装包，无命令行安装步骤；装后需授予悬浮窗和无障碍权限。
- ⚠️ 核心功能是自动化操作第三方 App，可能违反其服务条款；README 明确说明在微信内注入点击会导致窗口保护、截图变黑
- ⚠️ README 警告它会代你点按、输入、发消息甚至完成支付，属实验性软件，后果自负
- ⚠️ 语音会发送给你选择的语音服务商，对话会发送给你配置的模型服务
- ⚠️ 仓库许可证为 NOASSERTION，未声明标准许可证
- ⚠️ 许可证未声明或非标准，商用前请确认授权

### AI 应用产品

#### [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) ⭐ 53,431

> DeepSeek Harness 的安卓手机客户端，可本机运行也能连电脑

- **定位**：基于开源 DeepSeek Harness 的第三方 Flutter 客户端：Android 版已发布，可在 App 内安装 Ubuntu、Node.js 与 DSH 运行环境，也能通过 SSH 或 DSHarness Remote 连接电脑、服务器上的 DSH；iOS 版仍在…
- **能做什么**：
  - 本机运行：App 内装 Ubuntu、Node.js 与 DSH，无需 Root 或 Termux
  - 远程连接：通过 SSH 或 DSHarness Remote 使用电脑上的 DSH
  - 聊天支持切换模型、图片、语音输入与工具审批
  - 可选开启手机操控：读取屏幕、点按和输入，可随时停止
  - 提供插件 SDK、示例与原生工具卡界面
- **亮点**：
  - Android 8.0 及以上，Release 提供 arm64 与 x64 安装包
  - 代码 AGPL-3.0，sdk/ 与 examples/ 为 MIT，名称与吉祥物不在授权内
  - 默认开启匿名使用统计，可在首次引导或设置中关闭
- **适合**：想在手机上使用 DeepSeek Harness 或从手机遥控电脑上 DSH 的开发者和 AI 用户，需要 Android 8.0 以上设备。
- **上手**：从 GitHub Releases 或官网下载对应架构 APK 侧载安装，首次启动选择本机安装运行环境或连接远程主机。
- ⚠️ 开启手机操控后，任务所需的屏幕文字或截图会发送给你配置的模型提供方
- ⚠️ 本机或远程主机上的命令、文件修改与手机操控可能造成数据丢失、隐私泄露或设备与资金损失，README 建议保留默认保护、只授予必要权限
- ⚠️ 默认开启匿名使用统计，需手动关闭
- ⚠️ 非官方社区项目，与 DeepSeek 无关联，模型请求按你选择的提供方计费

#### [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) ⭐ 29,656

> 面向编码 Agent 的 99 种电影风格工具箱，风格片完全用代码生成

- **定位**：为 Claude Code 等编码 Agent 准备的电影风格技能包：内置 99 种风格，每种含风格提示词 STYLE.md 和一部纯代码制作的样片；用户选风格讲故事，Agent 编写代码完成绘制、配乐与混音。
- **能做什么**：
  - 99 种风格分 15 类，按画面效果检索画廊
  - 每种风格附 STYLE.md 和一部代码制作样片
  - Agent 用 canvas/WebGL 逐帧渲染，配原创配乐和 TTS 旁白
  - 可把库内风格改成自己的版本，或从空白页新建
  - 默认输出 1920×1080、24fps，尺寸可另指定
- **亮点**：
  - 全程无视频生成、无素材库，画面声音都由代码写出
  - 项目方称一部片约需 Agent 30–60 分钟和较多 token
  - 项目方称主要面向 Claude 模型，建议把 effort 设为 high；其他模型可能还原不佳
- **适合**：用 Claude Code 等编码 Agent 制作短片、说明视频或品牌片的创作者
- **上手**：`claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin plugin install lemo-opuscar@lemolab` 需 Node 20+、ffmpeg 7+、Python 3.11+；首次使用会把指南与风格提示词下载到 ~/lemo-opuscar
- ⚠️ 部分风格需接入外部图像生成工具，并登录可生成图片的账号
- ⚠️ 许可证未声明或非标准，商用前请确认授权

#### [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) ⭐ 19,038

> 逐镜头逆向拆解视频：拍的、AI 生成还是代码做的，以及怎么复刻

- **定位**：为 AI Agent 设计的视频拆解工具，输出面向人的 HTML/PDF 报告和供 Agent 分层读取的 VIDEO.md，覆盖实拍、AI 视频、数字人、3D、代码动效与混合剪辑。
- **能做什么**：
  - 逐镜头判断实拍、AI 生成或代码制作，并给出机位、提示词或代码复刻方案
  - 提取字幕与文字样式并导出 SRT/ASS，标注贴纸、剪辑点和音频构成
  - 双输出：给人看的 report.html/PDF，给 AI 读取的分层 VIDEO.md
  - 可选接入 Gemini 或豆包视觉模型，提升判断准确率并生成反推提示词
  - 可按目标视频模型的时长、多镜头能力批量规划复刻
- **亮点**：
  - 项目方数据：纯离线工具在原始文件上调参集 98.3%、留出集 99.6%/98.9%
  - 项目方数据：平台转码后的视频需加视觉模型或 Agent 复核才能回到 99% 以上
  - VIDEO.md 为开放格式，可 pip install videomd 后独立校验
- **适合**：需要拆解参考视频、学习拍摄与动效手法并计划复刻的创作者、短视频团队和 Agent 用户
- **上手**：`Install https://github.com/JuneYaooo/rea-video, then break down this video: /path/to/video.mp4` 在 Claude Code、Codex 等可执行命令的 Agent 中直接说出该指令，需预装 ffmpeg 和 Python 3.10+。
- ⚠️ README 提示不要复用他人素材、音乐、角色或肖像，发布时需遵守平台规则与当地 AI 内容标识要求。

#### [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness) ⭐ 17,921

> 用 AI Agent 从你现有理解出发，规划并逐步教授你想学的内容。

- **定位**：LearnHarness 是一款开源 AI 学习应用：Agent 先测量你的理解边界，再生成从起点到目标的依赖计划，逐点教学并安排练习，用持久知识图谱跨会话延续。
- **能做什么**：
  - 先测量理解边界，再生成依赖计划并逐点教学
  - 可写出推理过程，Agent 依此补强薄弱点
  - 持久知识图谱记录命题与推理链，可跨会话复用
  - 练习会话从图谱取材，题目与提示随推理调整
  - 桌面端可附 PDF/图片，Agent 做研究、图解与交互演示
- **亮点**：
  - 本地存储聊天、图谱、设置与 API Key，学习记录为可读纯文本
  - 系统提示词可见可编辑，AGPL-3.0 开源
  - 无订阅与加价，可用 API Key、订阅连接、Claude Code CLI 或本地模型
- **适合**：需要系统性学习难懂主题、希望 AI 按自身理解节奏因材施教的学习者与自建模型配置用户。
- **上手**：README 只提供 learnharness.ai 与 GitHub Releases 的桌面安装包，需自行下载安装并配置模型。
- ⚠️ 模型请求会发送任务所需上下文，网页研究和语音听写会联系外部服务，本地存储不等于离线处理。

#### [ersinkoc/phonebox](https://github.com/ersinkoc/phonebox) ⭐ 16,342

> 把旧安卓手机变成电脑桌面控制面板和触控面板。

- **定位**：配套安卓全屏应用与桌面代理，通过 USB 或 Wi-Fi 连接，在旧手机上显示电脑状态、AI 编程会话、媒体信息和触控操作，支持 Windows、Linux、macOS，无需 root、账号或云服务。
- **能做什么**：
  - 130 个小组件、30 个模板，浏览器可视化编辑器可拖拽布局
  - 显示 CPU、GPU、内存、磁盘、网络等电脑状态
  - 查看 Claude、Codex 等 AI 编程会话配额与本地会话详情
  - 触控宏、快捷键、媒体、麦克风、OBS 与系统控制
  - Webhook、Home Assistant 联动与通知自动化
- **亮点**：
  - 桌面代理监听 127.0.0.1:8765，可选 Wi-Fi 使用 HTTPS 端口 8766 并固定证书
  - 无遥测、分析或账号；可选组件会访问天气、配额、GitHub 等外部服务
  - 手机端可回应 Codex、Claude Code、OpenCode 的权限提示（需开启）
- **适合**：想把闲置安卓手机改造成桌面仪表盘、或想在手机上一键查看 AI 编程会话与电脑状态的 Windows、Linux、macOS 用户。
- **上手**：`irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex` Windows PowerShell 命令；Linux/macOS 用 setup.sh。需 Android 5+ 手机，Wi-Fi 配对默认关闭需在设置中开启。
- ⚠️ Windows 发布代理尚未签名，SmartScreen 或杀毒软件可能警告或拦截
- ⚠️ USB 调试授权仅应在可信电脑上进行，否则可能被滥用
- ⚠️ 社区插件未经项目方审核，可修改 PhoneBox 设置

#### [KKKKhazix/AIHOT](https://github.com/KKKKhazix/AIHOT) ⭐ 12,157

> 可自托管的行业热点站框架，用大模型筛选信源、聚簇事件并生成日报

- **定位**：一个完整的 AI 热点站引擎与框架：抓取多类信源，用大模型预筛、双次评分、写中文摘要，把同一事件聚簇并按来源数算热度，每日出日报。换成自己的信源与精选标准即可用于其他行业。
- **能做什么**：
  - 六种信源：RSS、网页列表、JSON 接口、X 账号、微信公众号、脚本推送
  - 预筛后同一标准独立打两次分，按信源分级门槛入选
  - 不同来源的同一事件聚簇，48 小时内每个独立来源只计一次热度
  - 日报、周报、月报按规则自动汇编，出刊时间可配置
  - 对外提供 RSS、公开 API、MCP 和 llms.txt 供 Agent 读取
- **亮点**：
  - 提示词原文与入选门槛全部公开，评分标准可在 industry/prompts/ 改
  - 自带 18 个海外 AI 资讯源作示范，可自行替换成本行业信源
  - 支持后台试抓、人工评分更正、逐步换模型和预算熔断
- **适合**：想搭建自己行业热点站或日报站的运营者、内容团队，以及能部署 Docker 的开发者。
- **上手**：`docker compose up -d --build` 先 clone 仓库并运行 node scripts/init-env.ts --llm-key <API Key> 生成配置；需 Docker 与模型 API Key。
- ⚠️ 通过 X 账号和微信公众号抓取内容，可能触及这些平台的使用条款。
- ⚠️ 项目要求不要沿用 AIHOT 的名字和 Logo，品牌名称不在 MIT 许可范围内。

#### [wangzan101/Mika](https://github.com/wangzan101/Mika) ⭐ 11,382

> 运行在 Android 手机上的在端 Agent，用一句话在后台操控应用和网页。

- **定位**：Mika 是 Android 端 AI 助手，通过无障碍和无线调试启动的后台虚拟屏操作第三方 App，内置浏览器、Linux 沙箱与通话能力，模型由用户自行接入。
- **能做什么**：
  - 在独立后台虚拟屏操控手机 App，主屏可照常使用
  - 内置桌面级浏览器，可保持登录、上传下载网页内容
  - 每个会话配有 Linux 沙箱，可运行 Python、Node 和 shell
  - 支持打电话、读短信日历等手机数据及定时自动化任务
  - 支持 MCP、插件与飞书机器人，可选接入自建或本地模型
- **亮点**：
  - 无 Mika 服务器，对话与屏幕内容只发送给用户自选的模型商
  - 操作应用需先设置手机控制并配对无线调试，仅用聊天/网页/文件可跳过
  - 付费环节会先询问用户，其余操作由 Mika 直接执行
- **适合**：希望在 Android 手机上用 AI 自动完成 App 操作、网页浏览、文件处理与通话的进阶用户
- **上手**：从 Releases 下载 APK 安装；在“设置›模型”填入 API Key 或登录账号，需操控 App 时按向导配对无线调试。
- ⚠️ 核心功能为自动化操作微信等第三方 App 与网站，可能违反其服务条款，账号可能被风控或限制登录。
- ⚠️ 手机屏幕内容与语音会发送给用户配置的第三方模型服务商，敏感信息需自行判断。

#### [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) ⭐ 10,553

> 中文 AI 绘画参考图库，收录姿势、服装、人像三类素材，并附带生图工作台

- **定位**：把原作者ギア、たき AI 发布的三个日文参考图库合并为全中文静态站点，并增加 React 合成台和 ComfyUI 原生节点：从三个库中选人像、服装、姿势，任意组合配置后直接调用图像模型。
- **能做什么**：
  - 姿势库 1,439 条，白模与深度图一键切换；服装库含写实、历代、动漫；人像库 1,499 条
  - 合成台以三槽位加自定义附加图拼参考图，按 12 种画风生成中文提示词
  - 内置 Gemini、GPT Image、Qwen、Doubao、本地 ComfyUI 五路图像接口
  - ComfyUI 插件提供姿势、服装、人像、三合一配方 4 个节点和弹窗选图器
  - 静态画廊可离线浏览，界面支持中文、英文、泰文，中文为默认语言
- **亮点**：
  - 仓库含约 12,022 张本地图片，可部署到 Cloudflare Workers 或 Pages
  - 提示词使用全中文元数据，数据标签已从日文翻译，不含日文干扰
  - 另附 9 个 SKILL.md 形式的 Agent 技能，供 AI 检索三类参考
- **适合**：使用中文提示词做 AI 人物或角色生成，需要姿势、服装、人像参考图的创作者和 ComfyUI 用户。
- **上手**：`pnpm install` 需要 Node.js 20+ 和 pnpm，装完运行 pnpm dev 打开本地站点；ComfyUI 插件则用 git clone 到 custom_nodes。
- ⚠️ 图库含 18+ 人体素体与内衣、性感穿搭参考，默认安全模式（SFW）会隐藏这类内容，README 要求未成年人不得解锁
- ⚠️ 图片版权归原作者ギア、たき AI 等所有，仓库仅作翻译整理，README 禁止打包倒卖
- ⚠️ README 声明仅限个人学习、人体动态研究与合法艺术创作，禁止用于违法内容或未经授权的真人换脸

#### [jev-chat/jev-chat-jarvis](https://github.com/jev-chat/jev-chat-jarvis) ⭐ 8,652

> 聊天辅助决策工具：先判断对方意图与风险，再生成可填入的回复

- **定位**：Jev 先判断对方意图和当下风险，再起草、核对并排序多条回复，点选后填入输入框，发送始终由用户自己按下。覆盖 Android、Windows、macOS、iOS。
- **能做什么**：
  - 先判断后写：先输出意图、风险与应对方式，再给草稿
  - 多条草稿按该判断核对并排序，最贴合的排在前
  - Android 以悬浮层读取 WhatsApp、QQ、飞书、X 聊天
  - 桌面端用截图配合本地 OCR 或系统文本接口读取聊天窗口
  - 只填入输入框，从不代用户发送
- **亮点**：
  - 使用自己配置的模型服务商和 API Key，项目方不运行服务器
  - MIT 许可，允许商用，分发时需保留 LICENSE 和 NOTICE 并署名
  - Android 版聊天文字和用户开启的背景信息只发给所配置的服务商
- **适合**：需要在 WhatsApp、QQ、飞书、X 等聊天场景中先判断对方意图、再选择回复的 Android 与桌面端用户。
- **上手**：README 仅提供各平台 APK 或安装包下载链接，安装后需按应用引导开启无障碍服务和悬浮窗权限。
- ⚠️ 在 QQ、飞书、X、WhatsApp 等第三方应用内使用可能违反其服务条款，账号可能被限制或封禁。
- ⚠️ Android 版会将聊天文字及用户开启的背景信息发送至用户配置的外部模型服务商。
- ⚠️ 快照当日已 39 天未更新（最后推送 2026-11-05）

#### [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) ⭐ 8,530

> 给照片定位拍摄地点的 Agent 技能，输出坐标与朝向

- **定位**：一个标准 Agent Skill：把照片交给 Claude Code、Codex、Cursor、Gemini CLI 等，Agent 会调用配套的 Python 脚本，用 OpenStreetMap 几何、高程天际线、卫星影像和街景推断相机位置，并附上证据图。
- **能做什么**：
  - 根据照片推断相机坐标和拍摄朝向，并给出误差半径与置信度分级
  - 没有文字、车牌、地标也能靠 OSM 几何与高程天际线推断
  - 二十多个单一用途脚本负责搜索、打分和排序，模型只在排名靠前的结果中挑选
  - 每条结论都要指向实际运行的命令和生成的文件
  - 以 SKILL.md 加 Python 脚本的形式，同一份文件夹可在多个 Agent 中通用
- **亮点**：
  - 项目方数据：稻田高架桥案例定到 ±2 m，并附 27,335→1 的筛选过程
  - 项目方数据：沙漠天际线盲测重跑距确认机位 87 m，耗时 32 分钟，87 次工具调用
  - 项目方数据：温哥华樱花街盲测无提示运行 53 分钟，距确认机位 3 m
- **适合**：需要从照片反推拍摄地点的 OSINT 与地理定位研究者，以及使用 Claude Code、Codex、Cursor 等 Agent 的用户
- **上手**：`npx skills add Oldcircle/geo-sleuth` 按提示选择要安装到的 Agent；首次使用让 Agent 运行已安装技能 scripts/ 下的 doctor.py 并处理失败的检查项。
- ⚠️ 用于定位他人拍摄的照片可能涉及个人信息与隐私合规问题

#### [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) ⭐ 7,286

> 用游戏学知识：AI 把学习目标变成可玩的浏览器游戏

- **定位**：Game-Anything 面向学习场景：选一个知识点，交给 AI 编程助手，用其工具把它做成规则内嵌知识的浏览器游戏，再通过试玩和重玩理解概念。项目提供 ga 命令行工具链、21 款 GameHub 游戏和可训练 Agent 的游戏环境。
- **能做什么**：
  - 用自然语言描述学习目标，AI 助手生成对应主题的浏览器游戏
  - 内置 21 款 GameHub 游戏，覆盖排序、乐理、庭审推理等主题
  - ga verify 可试玩、键盘与触控测试、听取音效并校验关卡
  - 生成美术资源，把游戏导出成单个离线 HTML 文件
  - 同一批游戏可作 RL 训练环境，提供 Agent API
- **亮点**：
  - 一键安装游戏工具链，支持多种 AI 编程助手
  - Native 与 Guided 两种创作模式：自主设计或逐步评审
  - 可导出为教师分发的离线单文件游戏
- **适合**：教师、希望用游戏化方式学习的学生，以及用 Agent 生成游戏的开发者。
- **上手**：`npx --yes game-anything@latest init` 在新建文件夹中运行，再用 AI 编程助手打开；安装器会配置 Chromium、Python 环境、音频检查与 FFmpeg。

#### [simplexai-labs/linger](https://github.com/simplexai-labs/linger) ⭐ 6,901

> 完全跑在个人电脑上的开源本地个人 AI Agent

- **定位**：Linger 想把 AI 拉回本地：靠模型与工具链协同设计，让消费级 Mac 和 PC 运行大模型 Agent，记忆、邮件、日历数据留在本机，本地推理不产生 token 费用。
- **能做什么**：
  - PolyStrata 推理引擎把常用专家放 GPU，其余放内存或 SSD
  - 自动检测硬件、推荐并安装能跑的最强本地模型
  - 夜间把邮件、聊天、会议整理成可检索的 wiki 记忆
  - Another Me 主动盯收件箱、日历和 Slack 并跟进
  - Agent 可操作桌面应用和已登录的 Chrome，支持语音会议记录
- **亮点**：
  - 项目方数据：125B Qwen3.8-Flash-Next 可在 12 GB 显卡加 64 GB 内存上运行
  - 模型自动选择基于 49 个模型、1–8 bit 量化的实验室架构搜索（项目方数据）
  - 夜间根据消息反馈重写决策规则，不重新训练模型
- **适合**：希望数据留在本机、愿意自己部署本地模型的个人用户和小团队；需要一定技术基础，桌面应用仍处 Beta。
- **上手**：`git clone https://github.com/simplexai-labs/linger.git
cd linger
cp .env.example .env
docker compose up --build --detach --wait` 需 Docker Compose 和至少 5 GiB 虚拟机内存；之后建 owner 账号并打开 localhost:3000。
- ⚠️ Docker Compose 默认用测试密码 test1234 建 owner 账号，README 要求对外开放前先在设置里改掉
- ⚠️ Agent 会在你已登录的 Chrome 和桌面应用里模拟点击输入，可能触及第三方服务条款
- ⚠️ 许可证为基于 Apache 2.0 附加条件的 Linger Open Source License，非标准许可证，部分素材不在授权范围内
- ⚠️ 许可证未声明或非标准，商用前请确认授权

#### [nexu-io/opengame](https://github.com/nexu-io/opengame) ⭐ 6,888

> 把本地编程 Agent 变成 AI 游戏工作室，可做 3D 游戏和竖屏小游戏

- **定位**：开源游戏 Agent 框架，接入 Claude Code、Codex、DeepSeek 等本地 Agent，用一条提示词完成 3D 游戏或小游戏的构建、验证与变现发布，并支持一键 Remix 内置模板。
- **能做什么**：
  - Agent 可驱动全栈 3D 玩法、美术、音乐与配音
  - 内置 25 个可玩模板，含完整 HTML5/Three.js 源码
  - 一键 Remix 与换皮：保留玩法，替换角色与画风
  - 自动逻辑校验、平衡模拟、无头试玩与封面生成
  - 发布到 9 个游戏平台，或导出 9:16 可玩广告
- **亮点**：
  - 支持 22 种本地编程 Agent，可自选模型与 API Key
  - 内置 25 个模板，16:9 与 9:16 各覆盖多种品类
  - 已打通 TapTap、微信、抖音、Telegram、itch.io 等发布渠道
- **适合**：希望用 AI Agent 快速做 3D 游戏、小游戏或可玩广告的独立开发者、游戏美术和小团队。
- **上手**：`npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame` 该命令用于安装 Skill。本地 Studio 需运行源码：Git LFS 克隆后用 Node.js 22.18+ 执行 npm ci、npm run build:studio…

#### [CopilotKit/openfuse](https://github.com/CopilotKit/openfuse) ⭐ 6,691

> 自带浏览器、终端和文件的跨端个人 Agent 应用

- **定位**：OpenFuse 是一个可自行部署的个人 Agent 应用，自带服务端、任务 worker 和浏览器 worker，支持 iOS、Android 和 Web（基于 CopilotKit React Native），可克隆后自行修改。目前处于 alpha 阶段。
- **能做什么**：
  - 聊天内联显示邮件、浏览器、PDF、计划与财务卡片
  - Agent 电脑：持久 Chromium 配置、接管控制台，可选隔离 Linux 终端
  - 任务活动：计划、审批、暂停/恢复/取消/重试，SQL 租约恢复中断任务
  - Goals 跟踪：定期检查公开页面变化、文本或美元价格阈值并去重告警
  - 邮件与日历：Google OAuth 接入 Gmail 与 Calendar，读写均需逐次审核
- **亮点**：
  - 内置浏览器 worker 可实时接管同一会话继续操作
  - README 提供 Render 三服务部署模板（API、静态站、私有浏览器）
  - Web 搜索默认开启，使用 Parallel 免费无 Key 的 Search MCP
- **适合**：想自托管个人 Agent、基于开源模板二次开发的开发者，需要 Node 24 与 CopilotKit Intelligence 项目密钥。
- **上手**：`pnpm dev` 需先克隆仓库、pnpm install、复制 .env.example 并完成 copilotkit CLI 登录与项目选择；另开终端运行 pnpm dev:web。
- ⚠️ 通过 Google OAuth 操作真实 Gmail 和日历账户，发送或变更仍需逐次审核，账号数据会经该服务处理
- ⚠️ 默认将模型生成的查询与对话上下文匿名会话 ID 发送给第三方 Parallel 搜索，可设 WEB_SEARCH_ENABLED=false 关闭
- ⚠️ 仅以共享访问密钥保护单一用户，不是多租户认证系统；README 要求远程部署使用 HTTPS 并限制网络访问

#### [shinyobjectz/raea](https://github.com/shinyobjectz/raea) ⭐ 6,344

> 用 React 和 TypeScript 写视频、3D 和游戏，在本地 GPU 渲染

- **定位**：AI 在聊天里写 raea 代码（React/TS），在你的 GPU 上渲染视频、动效、3D 与游戏，成品进入项目信息流，可回看、标注、退回修改。
- **能做什么**：
  - 聊天优先：项目、对话居中，/goal 让 Agent 持续跑到条件成立
  - 手动时间线：剪辑、拆分、移动片段、速度曲线、冻结帧
  - 3D 场景可走入：Agent 生成场景，逐条批注、手动移动部件
  - Index 按内容检索本机文件夹、磁盘与 Apple Photos
  - Review 标签页收集评论并送达 Agent，导出集中在一个窗口
- **亮点**：
  - 项目方数据：M5 Pro 上 1 万张图片不到一分钟可检索
  - 项目方数据：Apple Silicon 上 90 帧约 1 秒渲染完
  - 项目方数据：0.1.6 静止时 CPU 占用降低 34%
- **适合**：想让 AI 代写视频、动效、3D 和游戏并本地渲染的创作者与开发者，需自备 Claude、ChatGPT、Kimi 或本地模型。
- **上手**：`curl -fsSL https://raea.io/install | sh` 安装器把 raea 装到 ~/.raea，链接到 ~/.local/bin，并把 Agent 技能加入 ~/.claude/skills；重复执行即更新。
- ⚠️ 许可证为 FSL-1.1-ALv2，禁止用于与 raea 竞争的产品，各版本发布两年后转为 Apache-2.0。
- ⚠️ README 称应用目前不稳定，Linux 和 Windows 上尤其明显。
- ⚠️ 在 Claude Code 等 Agent 中运行需向其发送代码与指令；raea bug 会把标题、描述、版本和系统信息发到 raea 服务器，可用 --dry-run 预览。
- ⚠️ 许可证未声明或非标准，商用前请确认授权

#### [AienTech/dossier](https://github.com/AienTech/dossier) ⭐ 5,957

> 自托管的求职与简历工具，用 AI 按每个岗位生成定制简历和求职信。

- **定位**：Dossier 把职业经历集中到一份个人资料里，再据此为每个岗位生成只使用资料中事实的定制简历、求职信和配套邮件，并跟踪每份申请从草稿到拿到 offer 的全过程。它只面向单用户自托管。
- **能做什么**：
  - 个人档案涵盖经历、项目、证书、论文等，也可从已有简历导入
  - 内置 12 套简历主题和主题编辑器，可在服务器端渲染为 PDF
  - 从 JSearch、Adzuna、FreeHire 搜索岗位，并按个人资料打分匹配
  - AI 根据岗位描述匹配个人档案，缺失的要求只标为差距，不会编造
  - 可选 Job Agent 每天按需运行最多三个已保存的搜索，只准备草稿，不投递
- **亮点**：
  - 可接入 Ollama 或 LM Studio 的本地模型，资料可不出本机
  - 可选 MCP 连接器，在 Claude 各客户端或 n8n 中调用，只能存草稿
  - 项目方数据：2 vCPU / 1 GB 容器内单份简历 PDF 渲染约 0.25 秒
- **适合**：需要自托管、注重隐私、愿意自己准备模型和数据库的个人求职者。
- **上手**：`docker compose up -d` 需先下载 compose.production.yml，并在 .env 写入 POSTGRES_PASSWORD、DOSSIER_SECRET 和 argon2id: 密码哈希…
- ⚠️ 可选连接 Gmail 和 Google 日历，会把邮件内容和日历数据交给所配置的 AI 模型处理，README 建议先阅读隐私说明
- ⚠️ 用 SQLite 单容器部署时，如果不挂载 /data 卷，升级会删除数据，容器启动时会就此警告
- ⚠️ AGPL-3.0 许可证对修改后对外提供服务的版本有开源要求

#### [ZiChuanLan/freebie-radar](https://github.com/ZiChuanLan/freebie-radar) ⭐ 5,637

> 多源信息聚合雷达：定时采集 100+ 源，AI 二审过滤假福利并推送

- **定位**：开箱即用的多兴趣信息聚合与精准推送工作台，从社区、商店和 RSS 采集内容，经规则初筛与 AI 语义定级后按频道归档，并通过 Telegram 多路由推送。
- **能做什么**：
  - 116 个内置源，默认精选启用 67 个，支持自定义 RSS
  - 三层治理：屏蔽词初筛、AI 语义定级去重、证据校验
  - 6 大形态 × 28 领域 × 6 级获取方式正交分类
  - 多路由 Telegram 推送，可设即时、攒批与夜间静默
  - 外部检索页聚合 SearchGal、PanSou、SearXNG，结果不入库
- **亮点**：
  - 单镜像 Docker 部署，内置 node:sqlite，零外部依赖
  - AI 模型与推送策略可在网页管理区热改，不需重启
  - 一个 SITE_MODE 切换单用户自建与公开多用户形态
- **适合**：想自建个人资讯聚合与推送台、蹲守限免福利的开发者，以及需要多用户公开站的管理者。
- **上手**：`docker run -d --name radar --restart unless-stopped -p 127.0.0.1:8788:8788 -v "$PWD/data:/data" -e TZ=Asia/Shanghai -e ADMIN_TOKEN=换成你自己的24位随机串 zichuanlan/freebie-radar:latest` README 要求公网部署必须设强 ADMIN_TOKEN；Telegram 推送与 AI 引擎需在网页管理区或环境变量中配置。
- ⚠️ 采集多平台公开内容，README 提示需遵守各目标站点服务条款并控制抓取频率。

#### [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) ⭐ 5,394

> 本地优先的多机器人 AI 工作台，可接微信飞书，能操作电脑

- **定位**：开源 MIT 的桌面 AI 机器人团队，每个机器人有独立人设、模型、工作区和记忆；数据留在本机，模型可经 Modelflare 按量付费或用自己的官方 API Key 直连。
- **能做什么**：
  - 每个机器人可设人设、默认模型、工作区和记忆，权限分只读/工作区/完全三档
  - 接入微信、飞书、Telegram、Slack、Discord，也可用内置应用与技能连接器
  - 支持后台任务、定时规则和待办审批，写入工作区外先询问
  - 内置 Cua Driver 可操作桌面，macOS 上为 Beta
  - 支持 GPT、Claude、Gemini、Grok、DeepSeek 等模型，按对话切换
- **亮点**：
  - 对话、记忆、文件与 Key 存于本地 SQLite 和 Markdown，本地控制台仅监听 127.0.0.1 并需令牌
  - 任务默认预算 1 美元、规则每次 0.1 美元，快用完会停下询问（属项目默认配置）
  - 官方 Bot 素材随安装包内置，更新随应用版本发布
- **适合**：希望在自己设备上跑多模型 AI 助手、并通过微信或飞书远程使用的个人与团队。
- ⚠️ 电脑操作默认自动执行点击和输入，仅在切换为“改变界面前先问我”时才逐次审批
- ⚠️ Docker 部署需自行保证不把 3600 端口直接暴露到公网
- ⚠️ 经 Modelflare 转发时请求日志由 Modelflare 保留，屏幕截图、提示词和文件内容会离开设备
- ⚠️ 接入微信 iLink 等第三方聊天平台，需自行评估平台服务条款

#### [omnirush-ai/omnirush-gui](https://github.com/omnirush-ai/omnirush-gui) ⭐ 5,177

> 桌面端编程 Agent 应用，默认使用 GPT 6 Astra 等前沿模型

- **定位**：面向在自己项目上使用编程 Agent 的开发者，提供 macOS 与 Linux 桌面客户端，按账号内可用模型选择，并集成 Skills、本地 MCP 与 Git 工作流。
- **能做什么**：
  - 按对话选择模型与推理强度（low 到 max）
  - 从设置里的 Library 添加 Skills，所有模型共享
  - 支持本地 MCP 服务器，如文件系统、git、SQLite、Playwright
  - Agent 可克隆、建分支、提交、推送并用 gh 创建和审查 PR
  - 全权限开关可切换逐次询问与放行全部工具调用
- **亮点**：
  - 只支持账号内模型，不支持自带第三方 provider 密钥
  - 写命令每会话询问一次，破坏性命令始终询问
  - macOS 与 Linux 多数安装包支持应用内自动更新
- **适合**：希望在本地桌面环境用前沿模型做编程的开发者，主要在 macOS 与 Linux 上工作。
- **上手**：从 releases 页面下载对应平台安装包；macOS 构建未公证，首次需在隐私与安全性中点“仍要打开”。
- ⚠️ 许可证为非标准：主仓库为 MIT，但 ee/ 目录另有许可
- ⚠️ 桌面端当前依赖 omnirush.ai 账号，且必须登录后才能运行提示
- ⚠️ macOS 构建尚未公证，README 指导用户绕过 Gatekeeper 打开
- ⚠️ 许可证未声明或非标准，商用前请确认授权

#### [XinaTian/MROffice](https://github.com/XinaTian/MROffice) ⭐ 5,031

> 开源 AI 办公套件编辑器，浏览器内处理文档、表格、演示和 PDF

- **定位**：MR Office 的编辑器源码仓库，含文档、表格、演示、PDF、代码五个 React 组件；每个编辑器内嵌 AI Copilot，另提供 MCP 服务器供 Claude、ChatGPT、Cursor 等 Agent 读写 Office 文件。
- **能做什么**：
  - 五个编辑器：文档、表格、演示、PDF、代码，以 React 组件形式发布到 npm
  - Copilot 直接修改文件内段落、单元格、公式和幻灯片，改动需确认后生效
  - MCP 服务器支持 AI Agent 创建、读取、编辑并导出文档和表格
  - 通过 mroffice-embed 在自有网页应用中嵌入编辑器，含公式引擎与协同编辑
  - Electron 桌面端外壳，可选搭配免费的 MR Office 组件使用
- **亮点**：
  - 开源编辑器不依赖完整服务即可运行，可打包进自有产品
  - 表格内置完整公式引擎（SUM、IF、VLOOKUP 等）
  - 托管端点 https://mcp.mroffice.ai/mcp 可通过 OAuth 登录，无需安装
- **适合**：需要在网页应用里嵌入 Office 编辑能力的开发者，以及想让 AI Agent 直接编辑 Office 文件的团队。
- **上手**：`npm install && npm run fonts && npm run build && npm run preview` 在仓库根目录执行，预览地址为 http://localhost:5178；开发模式可用 npm run dev。
- ⚠️ 采用 AGPL-3.0：若通过网络向他人提供修改版，需公开完整源码并保留 MR Office 署名
- ⚠️ 嵌入版为托管服务，文件与数据会经 MR Office 服务器处理

### 本地推理与模型

#### [Niko1221/Strata](https://github.com/Niko1221/Strata) ⭐ 63,234

> 面向消费级硬件的本地大模型推理引擎，支持 Windows、Linux 与 Mac。

- **定位**：Strata 是 MIT 许可的开源推理引擎，自带一键安装的桌面应用和终端应用，支持 NVIDIA、AMD、Intel、Apple Silicon 等消费级硬件，无需账号即可本地运行大模型，并可通过 OpenAI/Anthropic 兼容 API 接入编码工具。
- **能做什么**：
  - 桌面应用一键安装，首次启动自动下载对应显卡的引擎
  - 提供 Strata Compact/Balanced/Ultra 等量化模型包，最低 6 GiB 显卡可起步
  - 终端运行 strata launch 交互式下载并启动模型
  - 支持 NVIDIA RTX 20–50、AMD RX 7000/9000、Intel Arc、Apple Silicon 等
  - strata connect 输出 Claude Code、Codex CLI 等工具的接入配置
- **亮点**：
  - MIT 开源，无需账号，模型与数据留在本地
  - 兼容 OpenAI 与 Anthropic 接口，可直接接现有编码工具
  - 未指定硬件时同一模型包随显存增加提升速度
- **适合**：希望在自有消费级硬件上本地跑大模型、并接入编码助手的开发者与个人用户。
- **上手**：`curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh` Linux/Mac 安装后运行 strata launch，按提示下载并启动模型；Windows 使用 README 提供的 PowerShell 脚本，装后需新开终端。

#### [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) ⭐ 23,972

> 在驱动加载前解锁 GeForce 显卡被限制的 Tensor Core 速率

- **定位**：Linux 内核模块，在 NVIDIA 原厂驱动绑定显卡前解除 GeForce 在 FP16/BF16/TF32 上的半速限制；不改驱动、不刷 VBIOS，驱动更新后无需重做。
- **能做什么**：
  - 支持 Ampere（RTX 30）稳定，Ada（RTX 40）、Turing（RTX 20）实验性
  - 通过内核命令行 gpu_unlock.targets 指定全部或指定 PCI 地址的显卡
  - 安装后写入 initramfs，在 nvidia 之前加载；默认不启用
  - 挂起到内存唤醒后自动重新解锁，可用 gpu_unlock.resume=0 关闭
  - 输出结果前后逐位一致，仅速度变化
- **亮点**：
  - 项目方数据：RTX 4090 BF16 稠密矩阵乘从 165 升至 329 TFLOPS（+100%）
  - 项目方数据：LLM prefill 提速 25–55%，LoRA/全参微调 25–50%
  - 项目方数据：4090 在默认功耗下受功耗限制，大 GEMM 增益远低于峰值速率
- **适合**：使用 RTX 20/30/40 系列显卡跑 AI 训练与推理的 Linux 用户
- **上手**：`make install` 需先克隆仓库并进入目录；安装后还要把 gpu_unlock.targets=all 加到内核命令行
- ⚠️ 仓库未声明许可证；README 只说明内核模块与本地打包为 GPL-2.0-only
- ⚠️ 解锁后显卡功耗与发热上升，笔记本可能因空闲断电而静默失效
- ⚠️ 许可证未声明或非标准，商用前请确认授权

#### [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) ⭐ 7,955

> 纯汇编写的裸机 UEFI AI 操作系统与 GPU 推理引擎

- **定位**：不用 Linux、CUDA、NVIDIA 驱动和 libc，从 UEFI 直接启动到 RTX 3090，在裸机上运行 Qwen4-35B-A3B，并让模型在 Ring-0 中编写、编译、热重载 C 应用。
- **能做什么**：
  - 纯 x86-64 NASM 与手写 SM86 SASS，从 UEFI 直接初始化 GPU
  - 在单张 RTX 3090 上以 64K 上下文运行 Qwen4-35B-A3B，占 22 GB 显存
  - 内置 Tiny C 编译器与 16 槽 RAM-FS，可在 Ring-0 编译并热重载应用
  - 左右分屏 UI，生成 token 时右侧应用仍以约 22 Hz 刷新
  - 纯汇编 e1000 网络栈在 :8080 提供 OpenAI 兼容 HTTP/SSE 接口
- **亮点**：
  - 项目方数据：短上下文解码 145–150 tok/s，峰值 153.5 tok/s（MTP K=1）
  - 项目方数据：pp512 预填充 3,093 tok/s，12.2K 上下文解码 134.8 tok/s
  - 项目方数据：Linux 静态 ELF 对比 llama.cpp 解码 +46.3%、预填充 +9.8%
- **适合**：想了解裸机 GPU 推理、汇编与操作系统内核开发的底层技术爱好者，需要 RTX 30 系显卡。
- **上手**：`make -C 00-engine/baremetal iso GGUF=/path/to/Qwen4-35B-A3B-UD-IQ4_XS.gguf PLE_GGUF=/path/to/Qwen4-35B-A3B-PLE.gguf TARGET=nvidia-ga10x ISO_OUT=llm-asm-qwen4.iso` 先装 nasm、binutils、dosfstools、mtools、xorriso、python3，再克隆仓库；需自备 GGUF 与 PLE 分片文件。
- ⚠️ README 称在 :8080 提供 HTTP API，未说明鉴权；部署到可被他人访问的网络前需自行评估。

#### [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) ⭐ 6,565

> 用一条命令为你的电脑或手机挑选、安装并调优无审查的本地模型。

- **定位**：uai 检测显卡、内存与磁盘，从数百个排序模型中选出本机能装下的最强无审查版本，并并排显示原厂有拒绝行为的版本；随后安装 Ollama 与模型，按可用内存分配 8K–64K 上下文，测试速度与拒答率，装完可离线使用。
- **能做什么**：
  - 检测显卡、内存和磁盘，自动选出能装下的最佳无审查模型
  - 按可用内存分配 8K–64K 上下文，避开 Ollama 默认 4K 限制
  - uai test 用 20 个无害问题粗略评估拒答与速度
  - uai list / pick / fit 查看候选模型、备份与能否装下
  - 可选 uai code 让 Claude Code、Codex、OpenCode 使用本地模型
- **亮点**：
  - 项目方数据：RTX 3060 12GB 上 Qwen3.5-9B-heretic-v2 在 32K 上下文达 38.5–41 tokens…
  - 与原厂版本并排对比 UGI / NatInt 分数；Inkling-2-Mini-Uncensored 拒答分项目方给出 9.2/10，原…
  - Mac、Linux 和手机的测速尚未实测，README 明示只有 RTX 3060 为实测结果
- **适合**：希望在本地运行自己的无审查模型、能自己动手的电脑用户；显存或内存有限时，需要一条命令完成选型与调优的用户。
- **上手**：`curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash` 适用于 macOS 和 Linux，Windows 请用 PowerShell 的 irm ... | iex；缺少 Python 3.9+ 时安装脚本会用 uv 自动安装。
- ⚠️ 核心用途是部署移除模型安全限制的无审查模型
- ⚠️ 可选 uai grokbot 会启动带密钥的 Cloudflare 私有隧道，供外部 GrokBot 调用本机模型
- ⚠️ 可选 uai code 会把本地模型接入 Claude Code、Codex、OpenCode 等编码 Agent

### Skills 与写作/设计

#### [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) ⭐ 31,465

> 让 Claude 把技术概念画成可交互的等距 SVG 图解。

- **定位**：一个 Agent Skill：根据你的描述，让 Claude 设计一台能把概念演出来的机器，再用几十个带明暗的等距零件画出带标题、提示和实时读数的卡片图。
- **能做什么**：
  - 输出独立 HTML、单个 SVG 或 React/Next.js 组件
  - 可选 WebGL 着色器，用来画火焰、水、光晕
  - 3D 效果为 beta，零件可旋转、弯曲、掉落
  - 图上的数字和零件运动由同一个模型驱动
  - 自带无头浏览器检查脚本，逐处检查各个关节
- **亮点**：
  - 使用 Node 内置模块，无需 API Key 或 npm install
  - 支持 Claude Code、Antigravity、OpenCode、Codex、MiniMax Code
  - examples/ 内已提交成品页面，可直接打开查看
- **适合**：需要为文档、博客或落地页制作技术解说插图的开发者，以及使用 Claude 等编码 Agent 的用户。
- **上手**：`npx skills add wheresryan22/anatomy -g` 安装时会询问要给哪些 Agent 装上，加 -a claude-code 可跳过；之后在 Claude Code 中输入 /anatomy。
- ⚠️ 快照当日已 57 天未更新（最后推送 2026-10-18）

#### [heydamir/unslop](https://github.com/heydamir/unslop) ⭐ 30,089

> 让 Claude Code 等 Agent 把 AI 味界面改造成有设计感的界面

- **定位**：一个面向 Claude Code、Codex 和 Google Antigravity 的 skill，先找出紫色渐变、发光、emoji 标签、口号式文案和间距不齐等“slop”痕迹，再按产品设定方向，逐轮修正界面。
- **能做什么**：
  - 审计界面并列出每一处 slop 及其位置
  - 在动手前先给出角色、世界与标志性细节的方向
  - 按间距、颜色、图标、文案、字体、布局等顺序分轮修改
  - 可选调用图像服务生成视觉素材，付费前会展示提示词并确认
  - 可选生成 10 秒以内的方形 story 视频，需 Playwright 与 ffmpeg
- **亮点**：
  - 适配 Next.js、React、Vue、Svelte、Tailwind 或原生 HTML/CSS
  - 支持仪表盘、应用、落地页，也能处理只有链接的线上站点
  - 若界面本身已合格，会直接说明并只建议小幅优化
- **适合**：使用 Claude Code、Codex 或 Antigravity 开发前端、想改善 AI 生成界面观感的开发者与设计师。
- **上手**：`claude plugin install unslop --marketplace heydamir/unslop` 装好后新开 Claude Code 会话，或运行 /reload-plugins，再用 /unslop 指定要改的界面。
- ⚠️ 许可证为 CC BY 4.0，商用需署名 Damir Sokolovsky 并链接回本仓库。
- ⚠️ 使用在线图像生成服务时会向第三方发送产品描述与提示词。

#### [janestreet/agent_skills](https://github.com/janestreet/agent_skills) ⭐ 18,841

> Jane Street 的 AI Agent 技能集合，目前提供苏格拉底式导师技能

- **定位**：一组面向 AI Agent 和聊天机器人的技能，每个技能是一个含 SKILL.md 的目录；目前收录 socratic-tutor，把 LLM 变成用苏格拉底法教学的个人导师。
- **能做什么**：
  - 每个技能为含 SKILL.md 的目录，内有给 Agent 的指令
  - socratic-tutor 依次进行诊断、0-5 级技能地图评估
  - 每次只问一个问题，配合间隔复习
  - 教学结束时给出最终测评
  - 支持通用 SKILL.md 格式的编程 Agent，也支持纯聊天机器人
- **亮点**：
  - 基于 MIT 许可证开源
  - 编程 Agent 可复制技能目录后直接调用
  - 纯聊天机器人则粘贴 SKILL.md 正文到对话或系统提示
- **适合**：使用支持 SKILL.md 格式编程 Agent 或普通聊天机器人的用户，尤其是想用 LLM 自学的人
- **上手**：README 未提供安装或运行命令：把技能目录复制到 Agent 的 skills 文件夹，或把 SKILL.md 正文粘贴进聊天。

#### [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) ⭐ 12,781

> 244 个纯代码像素特效库，附 Claude Code 技能生成新特效

- **定位**：pixelfx 提供 244 个像素风特效与动画，每个都由一小段 JavaScript 代码实现，可在浏览器游戏里实时播放，也可导出精灵表给任意引擎；另附一个 Claude Code 技能，按像素画师的流程起草、渲染、调整并产出新特效。
- **能做什么**：
  - 244 个特效，覆盖火焰、爆炸、魔法、天气、UI、拾取物等 21 类
  - 无依赖代码，可直接在 canvas、Phaser、PixiJS 等浏览器游戏中运行
  - 可导出透明 PNG 精灵表与类 Aseprite JSON，供 Godot、Unity 等引擎使用
  - 每个特效接受 palette 调色板，可改色而不改代码
  - Claude Code 技能可查找、使用、导出并生成新特效
- **亮点**：
  - 特效分纯函数与 120Hz 模拟两类，随机数都由 seed 驱动，结果可复现
  - 61 个带角色特效和 12 个招式按起手、命中停顿、受击、收招编排动作
  - 方法改编自 Hugo Duprez 的开源像素特效，代码 MIT 许可含商用
- **适合**：做浏览器或引擎游戏的开发者、像素美术爱好者和想用 Claude Code 生成特效的人。
- **上手**：`npm i github:patch-gg/pixelfx` 也可直接复制 src/core 与所需特效文件；导出精灵表用 node tools/render.mjs ice/frost-nova --sheet。
- ⚠️ 快照当日已 31 天未更新（最后推送 2026-11-13）

#### [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) ⭐ 12,204

> 11 个 Claude 技能，用于反向拆解并重建任意 App

- **定位**：一组按顺序执行的 Claude 技能，从公开页面和自有账号中反向工程目标 App 的界面、流程与数据模型，再用全新代码重建，并做品牌替换、评分和上线。MIT 协议，无需注册或 API Key。
- **能做什么**：
  - recon 技能从公开页面、截图、商店页和自有账号提取屏幕、流程与数据模型
  - architect、design、build、backend 技能规划技术栈、设计令牌并逐屏重建
  - test、diff 技能用 Playwright 跑流程测试，并给出对比原版的功能完成度评分
  - entrepreneur 技能把真实评论里的用户抱怨整理成改法和定位角度，每条带链接
  - brand、launch、deploy 技能负责改名换肤、写落地页与商店文案、部署上线
- **亮点**：
  - 11 个技能可串联执行，也可单独运行，产物统一写入项目的 replica/ 目录
  - 6 个纯标准库 Python 工具，README 称均不联网
  - sweep.py 检查代码中是否残留原 App 名称、域名与配色，不通过则阻止部署
- **适合**：想基于现有 App 的功能与流程做独立产品的开发者、独立创业者，需要已安装 Claude Code，Python 3.8 以上。
- **上手**：`/plugin marketplace add Jakeschincariol/replica-skill
/plugin install replica-skill@replica-skill` 以插件安装后技能带 replica-skill: 前缀；也可 git clone 后把 replica-*/ 目录复制到 ~/.claude/skills/。
- ⚠️ 重建他人 App 的功能与流程可能涉及知识产权或商标纠纷，README 要求先做商标核查并在上线前咨询律师
- ⚠️ recon 会读取自有账号内容，若账号条款禁止用于做竞品，README 称将只使用公开来源
- ⚠️ 项目只做清洁室式功能复刻，不复制源码、素材、商标与内容，但 README 也声明不保证得到完全一致的克隆结果
- ⚠️ 快照当日已 72 天未更新（最后推送 2026-10-03）

#### [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) ⭐ 10,029

> 11 个 Claude 技能，覆盖 YouTube 频道从选题到剪辑的各个环节

- **定位**：面向 YouTube 创作者的 Claude 技能包，包含脚本、标题缩略图配对、剪辑决策、留存分析、Shorts 切分等 11 个命令，并配有 6 个零依赖 Python 工具；免费、MIT 许可、无需注册或 API Key。
- **能做什么**：
  - /yt-script 按 21 个钩子公式生成脚本并给钩子打分
  - /yt-package 把标题与缩略图作为一组配对做 lint
  - /yt-retention 读留存导出，定位观众流失的具体秒数
  - /yt-edit 从转录稿生成带时间码的剪辑决策表
  - /yt-shorts 从长视频中找出可切分的 Shorts
- **亮点**：
  - 6 个 Python 工具仅需纯净 Python 3，无第三方依赖
  - 不自动发布，所有技能都以人工确认收尾
  - hookscore.py 项目方数据：基于 74 个真实短视频钩子校准
- **适合**：希望用 Claude 辅助运营 YouTube 频道的创作者与内容团队，需要本地安装 Claude Code 以使用 Python 工具。
- **上手**：`git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/` 也可作为插件安装，或不装 Claude Code 直接粘贴单个 SKILL.md；建议先填写 templates/voice.md。
- ⚠️ /yt-viral 仅读取公开列表，但抓取第三方平台数据仍需留意平台服务条款。
- ⚠️ 快照当日已 89 天未更新（最后推送 2026-09-16）

#### [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) ⭐ 9,278

> 把 Claude 等 AI Agent 变成有章法的标志设计助手的技能包

- **定位**：以 Agent Skills 格式分发的标志设计技能，覆盖从需求简报到成品 SVG 与品牌规范的全流程，适用于 Claude Code、Gemini CLI、Codex CLI、Cursor 等支持技能机制的 Agent。
- **能做什么**：
  - 流程覆盖简报、概念、几何构建、视觉修正到交付
  - 1,400+ 个真实 SVG 标志参考库，可按类型与行业检索
  - 无依赖 Python 工具：审查 SVGr、生成概念表与测试表
  - 测试含 16px 像素、单色、反白、眯眼与竞品货架测试
  - 可导出 favicon、应用图标与网页 manifest 整套资源
- **亮点**：
  - 流程设置检查点：先出概念总览图并给建议，用户选定方向后才做完整套件
  - 参考库仅用于研究构造与规避雷同，README 明确不可照抄
  - 需模型能看图，技能会自己渲染 PNG 并自检后再展示
- **适合**：使用 Claude Code、Gemini CLI、Codex CLI、Cursor 等支持 Agent Skills 的 Agent 做品牌与标志设计的人
- **上手**：`/plugin marketplace add kaankiziltug/logo-design-skill` 接着执行 /plugin install logo-design@logo-design-skill；其他 Agent 需手动把 skills/logo-design 复制到其技…

#### [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) ⭐ 7,127

> 给编码 Agent 用的音效生成工具，用一句话描述即可渲染出音效代码。

- **定位**：earshot 面向 Claude Code 等编码 Agent 及与之协作的人。它从 922 个音效设计中检索需求，并用代码渲染新版音效；目录中没有的，可用录制素材按配方拼出，再由听音模型评估。
- **能做什么**：
  - 922 个设计、384 个音效族，309 个由 692 段公共领域录音学习而来
  - 目录缺失时用 earshot build 按 JSON 配方拼装录音部件
  - 听音功能可描述音效、判断匹配度、检测录音还是合成
  - 提供 20 个工具的 MCP 服务、Claude Code 插件与两个 Agent skill
  - 内置 252 个影片音效银行的代码，以及 99 个配方手册
- **亮点**：
  - 纯 CPU 运行，基础安装不下载模型，生成音效时无需联网
  - 仓库不含音频文件，所有音效均由代码按需渲染
- **适合**：为游戏、界面、影片写代码的 AI Agent 用户及音效设计相关人员。
- **上手**：`pip install "earshot @ git+https://github.com/Leonxlnx/earshot"` 需 Python 3.10+，仅合入 CPU；写入 ogg/mp3 等格式需 ffmpeg；PyPI 上的 earshot 是别的项目。

#### [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) ⭐ 6,979

> 用 three.js + Remotion 制作竖版动画短片的 Claude 技能包。

- **定位**：一套面向 Claude Code 的免费技能，按 SKILL.md 流程依次确定选题和事实，再写脚本、配音、镜头规划、渲染，产出 55–70 秒的竖版 2D 角色 3D 世界动画短片，不使用 AI 视频生成器。
- **能做什么**：
  - 提供完整 SKILL.md 流程与规则，覆盖从脚本到成片的各环节
  - 内置桥的故事模板源码，包含世界、角色、描边、模糊与调色
  - 附音频模板，含音效、进行曲配乐及带闪避的混音
  - 提供静帧、对比图、镜头合并与逐帧 QA 脚本
  - 附 38 张参考帧、20 张联系表和七份测量报告
- **亮点**：
  - 全部在本地用 three.js 在 Remotion 中渲染，无需 AI 视频生成器
  - 以 67 秒短片《The Bridge That Fell for a Song》验证过流程
  - 参考素材按 20 部短片测量得出视觉与叙事公式
- **适合**：希望用 Claude Code 制作竖版动画故事短片的创作者，需要会用 Node、Python 3、ffmpeg 和 Remotion。
- **上手**：需手动将仓库复制到 ~/.claude/skills/cartoon-3d-short/，再装 Remotion、@remotion/three、Node、Python 3 和…
- ⚠️ README 建议故事、角色与配音使用自有内容，参考帧仅限风格学习，但未说明其他使用限制。
- ⚠️ 快照当日已 43 天未更新（最后推送 2026-11-01）

#### [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) ⭐ 6,961

> 让 AI Agent 用一页 HTML 回答复杂问题的技能

- **定位**：这是一款给 AI Agent 使用的技能：模型只写 Markdown 草稿，内置 CLI 负责排版、配色和绘图，最终输出单文件 HTML 页面。支持 Claude Code、Codex、Cursor、OpenCode、DeepSeek Harness 等。
- **能做什么**：
  - 模型只写 Markdown，CLI 生成 HTML 布局与 SVG 图表
  - 支持时序图、流程图、表格、对比、时间线等页面形态
  - 三种主题（blueprint/shadcn/paper），均含明暗模式
  - 支持把草稿转成带旁白的讲解视频页面
  - 页面为单文件 HTML，无 CDN 依赖，离线可看
- **亮点**：
  - 项目方数据：同一问题模型输出 token 从 4893 降到 612，约 1/8
  - 项目方数据：回答耗时从 31 秒降至 12 秒，约快 2.6 倍
  - 项目方称讲解视频测试约省 18 倍输出 token、快 12 倍
- **适合**：使用 Claude Code、Codex、Cursor 等 Agent 的开发者，希望把复杂解释、方案对比和代码结构整理成一页可读的 HTML
- **上手**：`npx skills add QingYunA/answer-me-with-html` 需 Node.js 20+，无需 npm install；安装时选择目标 Agent，支持 70 多种

#### [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) ⭐ 6,613

> 十一个 Claude 技能，帮你在创业前先用模拟董事会和百人买家面板检验生意。

- **定位**：面向创业者的发布前检验工具集：从董事会、竞品、消费者面板到财务、营销、品牌、运营与发布，按顺序串成一条验证流水线，结果写入项目的 founder/ 目录。
- **能做什么**：
  - 三个董事会子代理分别套用 Hormozi、Thiel、Jobs 的框架打分并投票
  - 消费者面板默认派 100 个买家代理，按收入、习惯和异议统计买与不买
  - CFO 算单位经济：单笔贡献、真实利润率、每日盈亏平衡、首年逐月
  - 定价、报价、营销、品牌、运营、发布各有一个专职技能
  - 含 4 个纯标准库 Python 工具，不联网，缺输入即报错不猜
- **亮点**：
  - 示例抹茶店：每杯留存 4.76 美元，盈亏平衡 186 杯/天，计划 383 杯/天时利润率 38%（README 示例数据）
  - 最终经营计划由 compile.py 计算给出结论，只有单位盈利、首年盈利、盈亏平衡在产能内且面板购买率达标才判为 Profitable
  - 项目方说明面板是模拟买家而非顾客，模型倾向顺从，购买率只能当上限，需用真人验证
- **适合**：想在投入资金前用 AI 快速检验商业模式、定价与发布的独立创业者和小团队。
- **上手**：`/plugin marketplace add Jakeschincariol/founder-skill` 在 Claude Code 中还需执行 /plugin install founder-skill@founder-skill；工具需 Python 3.8+，无需 pip 安装。
- ⚠️ 消费者面板为模拟买家，项目方自述结果偏乐观，不能当预测或证言使用
- ⚠️ 输出不构成财务、法律或税务建议，许可、商标需专业人士确认
- ⚠️ 快照当日已 68 天未更新（最后推送 2026-10-07）

#### [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) ⭐ 5,919

> 为 AI Agent 提供 Blender 5.x 全流程 3D 工作技能包

- **定位**：把建模、UV、PBR、烘焙、绑定、动画、导出、QA 等 Blender 工作流封装成 Agent Skills，供 Claude Code、Codex、Gemini CLI、Copilot、Cursor 等调用。需 Blender 5.2 LTS 或更新版本。
- **能做什么**：
  - 覆盖建模、UV、材质、烘焙、绑定、动画、导出等 29 个技能
  - 每个脚本都在真实 Blender 中测试过
  - 可选 Blender MCP：接入则操作已打开的 Blender，不接则后台运行
  - 支持 Claude Code、Codex、Gemini CLI、Copilot、Cursor 安装
  - 内置资产 QA 与工作流配方，检查 Z-fighting、法线、权重等
- **亮点**：
  - MIT 许可，免费开源
  - 同一模型同一提示词下提供有/无技能对比页面
  - 提供 headless Blender 测试与技能规范校验脚本
- **适合**：使用 AI 编程 Agent 做 3D 资产、游戏美术或 Blender 自动化的开发者与美术人员。
- **上手**：`npx @el4cteo/blender-skills` 默认装到 Claude Code 与 ~/.agents/skills；加 --agent all 可覆盖全部 Agent，--skills 可只选部分技能。

#### [aicodeking/leanrea](https://github.com/aicodeking/leanrea) ⭐ 5,514

> 8 KB 提示词技能，让 Agent 用原生 CLI 工具做逆向工程

- **定位**：替代 REA 的 MCP 方案：不装服务器、不加 207 个工具定义，只用一份 SKILL.md 告诉 Agent 每类目标该跑哪条命令、有哪些坑。Agent 自己调用 asar、otool、nm、jadx 等真实工具。
- **能做什么**：
  - 按目标类型路由到最快的 CLI 命令
  - 覆盖 Electron、Mach-O、Go、Android、WASM 等
  - 给出可直接粘贴的初步侦察命令
  - 按 seen/inferred/unknown 标注每条结论
  - 纯文本，无 skills 支持时可贴进系统提示
- **亮点**：
  - 项目方数据：对比 REA 耗时少 38%、成本低 35%、轮次少 56%
  - 项目方数据：同等准确度，得分 74/75 对 75/75
  - README 说明该基准仅 3 次重复、单一模型单机，且相对无技能仅快约 19%
- **适合**：用 Claude Code、Codex、Cursor 等 Agent 做二进制或应用逆向分析、想减少工具上下文开销的开发者。
- **上手**：`npx skills add aicodeking/leanrea` 基于 skills CLI，会询问安装到哪些 Agent；加 -g 装到用户级，加 -a claude-code -y 免交互。
- ⚠️ 核心用途是逆向分析第三方二进制与应用，需注意授权和许可条款限制。
- ⚠️ 快照当日已 56 天未更新（最后推送 2026-10-19）

#### [feitangyuan/onetake](https://github.com/feitangyuan/onetake) ⭐ 5,191

> Claude Agent Skill：用一镜到底的连贯动效制作产品发布片

- **定位**：一个供编码 Agent 调用的技能包，把画面交接处作为设计重点，用同一台连续镜头串起产品发布片、预告片和功能演示，并用自动验收脚本量化连贯度。
- **能做什么**：
  - 把每个画面的交接处当作设计重点，画面之间相互承接而非直接替换
  - 按截图用 HTML 重建产品界面，镜头推到近处仍清晰
  - 内置四十余个实测动作，按时间函数计算，并带真实运动模糊
  - 配乐由影片自身事件驱动，音效与节拍自动对齐
  - probe.py 自动验收连贯度，判掉均匀节奏、无静止、主体出画等问题
- **亮点**：
  - 项目方数据：发布片连贯度评分 0.83，被否版本为 0.00 至 0.40
  - 画面确定：跳转到任意时间均得到同一帧；草稿 1080p30，成片 4K60
  - 附 13 条案例，每条含成片和拆解文档，但不含影片源码
- **适合**：需要用编码 Agent 制作产品发布片、预告片、UI 界面短片的开发者与设计团队。
- **上手**：`git clone https://github.com/feitangyuan/onetake.git ~/.claude/skills/onetake` 需先装好 python3（playwright+chromium、numpy、scipy、Pillow、matplotlib）、ffmpeg、node；装好后直接对 Agent…
- ⚠️ 许可证为 PolyForm Noncommercial 1.0.0，仅限非商业用途，商用需另购 onetake Pro 授权
- ⚠️ 依赖 playwright+chromium 驱动浏览器渲染与录制，运行时涉及该环境之外的页面访问
- ⚠️ 许可证未声明或非标准，商用前请确认授权

#### [elvarofficial/teardown](https://github.com/elvarofficial/teardown) ⭐ 5,139

> 一个 Claude Code 技能：把任何机械做成可拆解的 3D 模拟器。

- **定位**：向 Claude Code 用自然语言描述一台机器，它会把机器做成单个离线 HTML 页面：机器在中央运行，周围面板显示真实数值，可点开部件查看，无人操作时页面会自动演示。
- **能做什么**：
  - Claude 生成单页离线 HTML 3D 模拟器，three.js 与字体内联
  - 面板读真实数值，按钮打开工作部件，闲置时自动巡游
  - 内置 v8、塞斯纳、沙滩怪兽三台完整机器示例
  - capture.mjs 可逐帧渲染 60fps mp4 与截图审阅页
  - 程序化音效按时间轴合成，响度统一为 -14 LUFS
- **亮点**：
  - 基于 whaleyxbt/claude-motion（MIT）的运行时、录屏与音效引擎
  - 示例与成品均为离线 HTML，可直接打开
- **适合**：想用 Claude Code 学习机械原理、做交互式教学或可视化演示的开发者和教师。
- **上手**：`npx skills add elvarofficial/teardown -g -a claude-code` 安装后在目录内执行 npm install && npx playwright install chromium；需 Node.js 20+。

### 开发者工具与集成

#### [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) ⭐ 21,507

> 纯 Rust 写的开源参数化 3D CAD，桌面、浏览器和 MCP 三种用法

- **定位**：用草图、约束和参数化特征时间线建模，改一个尺寸即可重建整个模型；同一套命令可在桌面端、浏览器、无界面 CLI 和 MCP 服务器上运行。
- **能做什么**：
  - 自有约束求解器，支持线、弧、样条、文字和参数驱动的尺寸
  - 拉伸、旋转、扫掠、放样、圆角、抽壳、钣金、装配等特征
  - STEP、IGES、3MF、STL、OBJ、glTF 导入导出，URDF 导出
  - 内置 MCP 服务器，AI Agent 可建模，可选 --connect 驱动运行中的界面
  - 实验性 WebAssembly 插件运行时，需显式检查并授权后执行
- **亮点**：
  - 项目方数据：75/76 个公开参考件的体积、面积、质心、包围盒与解析或 FreeCAD 计算值一致，另一个是已记录 bug
  - 桌面、浏览器、CLI、MCP 共用同一套命令，脚本即 JSON 命令列表
  - Apache-2.0 许可，macOS 版已签名公证，Windows 版暂未签名
- **适合**：需要开源参数化 CAD 的工程师、想用脚本或 AI Agent 批量建模的开发者，以及希望自己构建或扩展 CAD 工具的人。
- **上手**：`cargo run --release -p solidcraft -- --sample` 从源码构建桌面版并打开示例零件；也可直接在浏览器试用，或下载 Windows、macOS、Linux 安装包。
- ⚠️ 项目自述处于早期（0.11–0.14 需手动下载更新），只适合简单零件
- ⚠️ Windows 安装包未签名，SmartScreen 可能告警，需选择“更多信息→仍要运行”
- ⚠️ 插件接口为实验性 WIT craft:plugin@0.2.0，0.x 版本之间可能不兼容

#### [vercel-labs/ui](https://github.com/vercel-labs/ui) ⭐ 9,023

> 供 AI Agent 构建无头 UI 组件的交互行为库

- **定位**：把键盘导航、焦点、选择、弹窗、拖拽和 ARIA 等交互行为抽象为 Agent 可组合的 primitives，再通过适配器在 React、Vue、Svelte、Solid、Web Components 中渲染。
- **能做什么**：
  - @ui-sdk/core 提供焦点、选择、弹窗、拖拽与 ARIA 行为
  - 提供 React、Vue、Svelte、Solid、Web Components 五个适配器
  - 用 definePrimitive 定义组件行为，用 createParts 在各框架渲染
  - 附带 UI SDK skill，可让 Agent 编写组件行为
- **亮点**：
  - 基于 behaviors 组合而非固定组件，一套行为跨五个框架复用
  - README 称无需手写行为代码，Agent 会完成编写
  - Apache-2.0 开源，项目仍处 beta，API 可能变化
- **适合**：使用 AI Agent 开发前端、需要跨框架无头交互组件的前端与设计系统团队
- **上手**：`npm install @ui-sdk/react @ui-sdk/core` 使用其他框架时把 @ui-sdk/react 换成 @ui-sdk/vue、@ui-sdk/svelte、@ui-sdk/solid 或 @ui-sdk/web

#### [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) ⭐ 8,232

> 让 Claude 或 Codex 读取代码库，生成可交互的纯英文架构地图。

- **定位**：面向用 AI 构建应用但不读代码的人：Claude Code 或 Codex 扫描代码后，自动生成可缩放的地图，展示各部件、文件、端点、页面及前后端请求关系，并附带健康检查。
- **能做什么**：
  - 按层级缩放查看整体、部件、文件与端点
  - 用日常英语命名每个部分，悬停解释技术词
  - 跨仓库匹配前端请求与后端端点
  - 健康检查：代码内密钥、开放的表规则、可伪造的 webhook
  - 可选蓝图：从 PRD 规划尚未构建的应用
- **亮点**：
  - 脚本负责扫描与布局，模型只负责命名和描述
  - 全部在本机运行，不写依赖，地图可离线使用
  - 地图保存在 floorplan/ 目录并自我忽略，不入 git
- **适合**：用 Claude Code 或 Codex 构建应用、希望看懂代码结构与安全隐患的开发者与团队。
- **上手**：`claude plugin marketplace add haydenschmitty/floorplan` 需 Node.js 18+ 与 Claude Code；安装后新开会话，对项目说"Make me a floorplan of this app"。

#### [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) ⭐ 7,551

> 用编码 Agent 把应用中最慢的 5% 热函数改写为 Rust，并验证结果一致

- **定位**：先对应用做性能分析，找出耗时最多的函数，再让你的编码 Agent 只把其中少数可移植的热点函数移植到 Rust，并用真实调用记录回放验证行为一致，然后可选启用；可逐个函数回退。
- **能做什么**：
  - scan 对应用做性能分析，按耗时与可移植性对函数排序
  - port 录制真实调用，生成单函数 Rust crate 和 TASK.md
  - verify 回放最多 500 次真实调用与边界用例，全部一致才启用
  - enable/disable 逐个函数切换 Rust 实现，可随时回退
  - 支持 Python、JS/TS、Ruby、Java、Kotlin、Go、PHP、C/C++、C#、R
- **亮点**：
  - 每第 5 次调用对 Agent 隐藏，避免针对样例特判
  - 单次调用更慢的移植不会启用
  - README 表格为项目方数据：Python 模糊去重 4.91s→42ms（116×），12 线程 i5-10500
- **适合**：想用编码 Agent 加速已有应用热点函数的开发者，覆盖 Python、JS/TS、Go、Java 等语言
- **上手**：`npm i -g @el4cteo/fast-anything` 命令为 fast-anything；移植需先装 Rust，可用 fast-anything doctor 检查环境

#### [shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders) ⭐ 6,185

> 用 AI 编码助手在画布上设计 WebGPU 特效，再作为组件装进前端项目

- **定位**：Shaders 是桌面端特效设计工具，配合 Claude Code、Cursor 等 MCP 代理在无限画布上生成并调整着色器，成品以普通组件代码写入项目。仓库提供底层 WebGPU 引擎和 200+ 组件，MIT 开源，可脱离应用单独使用。
- **能做什么**：
  - WebGPU 渲染引擎，内置 200+ 渐变、噪点、玻璃、金属、模糊、光标特效等组件
  - 组件支持层叠、混合与遮罩，可通过 npm 包在 React、Vue、Svelte、Solid 中直接使用
  - MCP 代理连接后可在画布上生成特效，并按所选框架写成组件文件
  - CLI 可连接代码库，安装、搜索和同步 shader 组件并写入 lock 文件
  - 用 defineShader 和 WGSL 编写自定义组件，可暴露可调属性
- **亮点**：
  - 引擎和全部组件为 MIT 许可，免费使用，无需账号
  - 无 WebGPU 的浏览器中画布保持透明，页面其余部分不受影响
  - 桌面应用免费版提供每周 200 次代理编辑，Pro 版解锁无限次与 1000+ 特效库
- **适合**：需要为网页添加动态视觉特效的前端开发者，以及使用 MCP 编码代理的设计与工程团队
- **上手**：`npm install shaders` 导入 shader/react 中的 Shader 等组件即可渲染；需要浏览器支持 WebGPU。也可用 npx shaders mcp 连接代理。
- ⚠️ 桌面应用与 Pro 特效库有独立条款，与仓库的 MIT 许可分开，商用前需核对

#### [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) ⭐ 5,631

> Google Antigravity 的本地 MCP 加速插件，减少轮次、配额与上传量

- **定位**：面向 Google Antigravity（CLI/Desktop/IDE）的无侵入式本地 MCP 插件，通过批量化搜索、符号大纲、原子多文件编辑和构建测试，减少 LLM 轮次与 token 消耗，不改动客户端二进制。
- **能做什么**：
  - 5 个本地 MCP 复合工具，批量搜索、符号大纲、多文件编辑与校验
  - SessionStart 钩子注入 ≤1.5 KB 工作区快照，约 35–50 ms
  - 硬性限制内联输出 ≤8.8 KB，避免 output.txt 落盘额外轮次
  - 零依赖预构建 ESM 包，Node ≥20 无需 npm install
  - 可作纯 MCP 服务挂载到其他标准 MCP 宿主
- **亮点**：
  - 项目方数据：10 天真实会话对比，每 10 次操作 LLM 轮次 -33.7%、计费配额 -31.5%、上传流量 -39.7%
  - 项目方数据：子代理场景轮次 -58.8%；缓存命中率由 89.6% 升至 94.0%
  - 默认仅通知更新，不静默覆盖本地文件，支持手动或开启自动更新
- **适合**：使用 Google Antigravity 的 AI 编程用户、团队，以及希望降低 Agent token 消耗与延迟的开发者。
- **上手**：`curl -fsSL https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.sh | sh` 需 Node.js ≥20；会安装到 ~/.gemini/config/plugins/agy-fast 并自动启用，之后需新开会话生效。
- ⚠️ README 提到 agy --dangerously-skip-permissions 会自动批准全部工具权限，官方建议仅在可信仓库使用或配合 --sandbox。

### 安全防护与合规

#### [qybaihe/bla](https://github.com/qybaihe/bla) ⭐ 8,831

> 对抗 AI 逆向工程代理的软件加固 MCP 服务器与 CLI

- **定位**：BLA 面向软件作者，通过欺骗、耗尽分析预算、诱饵状态机等手段，让 AI 逆向工程代理难以还原发布产物的核心逻辑，覆盖 JS/TS、Electron、WASM、原生二进制、SQLite、GGUF 等格式。
- **能做什么**：
  - 一条命令自动发现构建产物并执行审计、保护、验证
  - 把可识别的分析预算上限设置得极低，触发逆向代理的资源上限
  - 植入格式合法诱饵与蜜罐 SourceMap，制造互相冲突的假设
  - 将 JS、WASM、原生附属文件通过运行时摘要互绑，防止剥离
  - 支持 Vite、Rollup、Webpack、esbuild 打包插件接入
- **亮点**：
  - 项目方数据：对真实 morluto/rea 实测 12 类格式触发预算或容量错误
  - 项目方数据：14/14 自带基准目标通过输入输出等价测试
  - 项目方数据：建模 token 放大 300×–2,800×
- **适合**：需要保护自有发布产物、防止 AI 逆向代理复刻逻辑的软件作者与安全团队
- **上手**：`npx bla-agents harden .` 需 Node.js ^22.23.4 或 >=24；自动发现 dist/、.asar、.wasm 等构建输出。
- ⚠️ 仅限保护自有软件；README 声明不得用于第三方产物

#### [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) ⭐ 7,056

> 单文件 Python 脚本，向数据经纪人发送删除和退出请求

- **定位**：抓取已登记的数据经纪人名单，按用户所在司法管辖区引用隐私法（GDPR、CCPA、LGPD 等）生成删除函并发送，跟踪回复；支持命令行与 MCP 接入，可选让 AI 助手代写代答。
- **能做什么**：
  - 抓取 600 余家登记数据经纪人名单，按地区筛选
  - 按所在司法管辖区引用对应隐私法生成正式删除函
  - 通过本地邮箱发送，或使用 send.html 页面逐封发信
  - 解析对方回复中的常见推诿话术并生成应答
  - 可用 auto 命令定时抓取名单、生成催办函并重建发送页
- **亮点**：
  - 单文件、无依赖，数据保存在本机，不要求账号或订阅
  - 将用户的街道地址、生日和身份证件信息发给对方
  - 可选作为 MCP 服务器供 AI 助手调用（需自行配置 MCP）
- **适合**：希望按隐私法向数据经纪人提出个人数据删除和退出请求的个人用户，以及需要 CLI 或 MCP 入口的开发者。
- **上手**：`python fuck_data_brokers.py` 需要 Python 3.8+ 和一个邮箱；也可先执行 pip install fuck-data-brokers，再使用 fuck-data-brokers 命令。
- ⚠️ MCP 模式会让 AI 助手读取你在本工具托管的数据，并向外部模型服务发送请求。
- ⚠️ README 将配置 SMTP 应用密码和隐私请求交由用户自行负责，使用时请留意个人数据的授权和留存。

### 攻击性安全（仅限授权测试）

> ⚠️ 渗透测试、漏洞利用、红队等攻击性工具，只能用于自己拥有或获得书面授权的系统，未经授权使用可能违法。

#### [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) ⭐ 41,144

> 自托管、由 LLM 驱动、带证据留痕的自主渗透测试平台

- **定位**：ARTEX 是一个自托管的 LLM 驱动渗透测试平台，由规划器将目标拆分为意图、Worker 调用真实工具执行，结果写入资产图与探索图两张关联图，每条发现都可绑定原始请求响应作证据。
- **能做什么**：
  - 规划器拆分目标、Worker 执行意图并写回，形成闭环
  - 双图架构：全局资产图与每任务探索图，用锚点关联
  - 记录型 MITM 代理与浏览器扩展采集真实流量作证据
  - 人工审批门、argv 前缀规则、范围门与 token/轮次预算
  - 支持自建 Anthropic/OpenAI 兼容端点或本地 Ollama
- **亮点**：
  - 发现需绑定证据响应与逐字引用才算 verified
  - retester 代理可复测漏洞并记录仍可复现/已修复/无法确认
  - 单 Go 二进制内嵌 Next.js UI，PostgreSQL 存储
- **适合**：授权范围内做渗透测试与红队评估的安全团队，会自行部署并配置 LLM 端点
- **上手**：`docker compose up -d --build` 先 git clone 并 cp .env.example .env 设置 POSTGRES_PASSWORD，启动后访问 http://localhost:8787，用日志中的…
- ⚠️ 攻击性安全工具，仅限在获得明确授权的目标上使用。
- ⚠️ 浏览器扩展会采集会话流量并发送到本地 ARTEX 服务。

#### [jiwoochris/artex-global](https://github.com/jiwoochris/artex-global) ⭐ 6,466

> LLM 多智能体自主渗透测试框架，支持五语言输出

- **定位**：由多个 LLM 智能体自主完成侦察到漏洞利用的渗透测试，边执行真实工具边把资产与漏洞累积成图。本项目是 Autumn-27/ARTEX 的全球版分支，用户输出语言可选英/韩/中/西/日。
- **能做什么**：
  - 多个智能体自主拆解目标并调用真实工具执行
  - 自动把发现的资产与漏洞累积为关系图
  - 单一 Go 二进制内嵌 Next.js 前端，数据存 PostgreSQL
  - 输出语言可在设置中切换五种语言，推理提示保持原文
  - LLM 可换用任意 OpenAI 兼容端点
- **亮点**：
  - README 声明仅限授权环境防御与检测用途，并附检测与加固指南
  - 据 README，2026 年 10 月有韩媒报道上游 ARTEX 疑似被用于针对韩国金融机构的数据泄露，调查仍在进行
  - 上游仓库当前无法访问（README 称 2026-10 核查），本仓库为 AGPL-3.0 本地化分支
- **适合**：在自有或获书面授权的隔离环境中研究自主 AI 攻击、构建检测能力的蓝队与安全研究者
- **上手**：`git clone https://github.com/jiwoochris/artex-global.git` 进入目录后复制 .env.example 为 .env 并设 POSTGRES_PASSWORD，再 docker compose up -d；首次访问 http://local…
- ⚠️ 核心功能是对目标系统自主扫描、探测与利用，仅可在自有或获书面授权的环境中使用，未授权使用在多地构成犯罪
- ⚠️ README 引述韩媒报道称上游 ARTEX 疑似被用于针对韩国金融机构的数据泄露，相关调查仍在进行
- ⚠️ -addr 默认仅监听 127.0.0.1，README 说明显式绑定对外地址即对外提供服务，需注意暴露风险

### 其他

#### [rddmwmddr/android-ad-cleaner](https://github.com/rddmwmddr/android-ad-cleaner) ⭐ 9,705

> 用 ADB 关闭国产安卓系统里的广告、热搜和营销推送，不 root、可还原

- **定位**：面向国产安卓手机的去广告工具：通过 ADB 操作系统和 App 自带开关，挂起广告组件、关闭营销通知渠道；每条机型脚本按型号和系统版本维护，支持一键还原。也可由 AI 智能体代跑。
- **能做什么**：
  - 不 root、不解锁、不刷机，不卸载或停用系统应用
  - 按机型脚本自动进入设置页关闭广告、热搜与推广位
  - 营销通知按渠道关闭，订单、快递等通知保留
  - 广告组件用 pm suspend 挂起，需机主确认，可还原
  - 提供 Mac / Windows 桌面客户端和安卓手机版 App
- **亮点**：
  - 保留搜索、天气预警、快递提醒、商店安装更新等功能
  - 覆盖小米、OPPO、vivo、荣耀、华为、魅族、三星等品牌机型
  - 附带手动清单和聊天 AI 引导等多种用法
- **适合**：使用国产安卓手机、想减少系统广告与营销推送，又不愿 root 或刷机的用户。
- **上手**：README 只提供各平台安装包下载，没有安装或运行命令；桌面客户端需先在手机上打开开发者模式和 USB 调试。

## 已排除（判定与 AI 无关）
- yihui-dev/awesome-opus5-5-videos：收录创作者用 Claude Opus 5.5 让模型以代码形式绘制动画（HTML、Canvas、SVG、Three.js 等）做出的视频，并附上对应提示词或原始发布链接，方便读者复制 prompt 自行尝试。
- Mak5er/AirCard：基于 airlift AirTraffic 同步漏洞的 macOS 应用，可替换 Apple Wallet 卡片皮肤和锁屏密码键盘主题，无需越狱。
- omlahore/RemoveMacAI：一款原生应用兼命令行工具，默认关闭 Apple Intelligence 并删除其模型、阻止重新下载；其余去臃肿功能需手动开启，所有改动可撤销。
