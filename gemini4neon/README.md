# Gemini 4 Neon 用例 · 整理归位

> 收集日期 2026-11-24。数据来自 [cheercheung/awesome-gemini-4-neon-use-cases](https://github.com/cheercheung/awesome-gemini-4-neon-use-cases)（CC BY 4.0），该清单从 X、Hacker News 和 Google 官方渠道收了 **262 条**，每条带原帖链接。本页的中文摘要、子类和成本表是重新写的；X、blog.google 和媒体图床在本会话里都连不上，所以没有逐条打开原帖核对。

> 注意：清单里有 Google、Google AI、Antigravity 官方账号的帖子，看上去模型已正式发布；但各条成绩、成本和效果都是作者或榜单方自己说的，没有独立复核。

> 我们自己重做了两条：[#28 一个 HTML，十个镜头 → `shots/`](shots/)（32 KB 单文件、十个 GLSL 着色器、128 BPM 卡点）；[#103 机甲组装与升空 → `n01/`](n01/)（原创机甲，Three.js）。

## 三句话看完

- **做什么最多**：79 条 3D 场景、47 条动态图形——Three.js、Blender（多经 MCP 或 Antigravity 驱动）和体素的同题对比是主力，经典题还是「鹈鹕骑自行车」。
- **成本**：双方都报了金额的 10 组同题对比里，Neon 有 9 组更贵（对 GPT-6.2 Sol 4 组、Astra 3 组、Fable 5.2 和 Hydrogen 各 1 组），只有对 Opus 5.5 那组（#30）便宜一半；另有 #23 作者说 Neon 更快更便宜但没给数字，只报耗时的 #187（对 Fable）和 #221（对 Sol）里 Neon 略快。全是单次自报，档位和提示不一定对齐，只能当线索。
- **榜单**：榜单方自己发的成绩里，Neon 大多在前列：Vending-Bench 2、Tuesday@Work、Penalty Bench、Models Engineering Index 第一，Vals Index 和 Agent Arena 第二，Text Arena 第三，Wojak-Bench 第四，后来补进的 FutureSim 也报第一（#136）；Browser Use 74% 低于 Sol 的 82%。作者自测里，BrushArena 首登第一（#142），FrontierMath 某一档领先 Carbon（#218），隔夜 autoresearch 的留出成绩好于 Opus 5.5（#258）。短板集中在速度和成本：CUDA 调试题耗时近 4 倍（#90），Plotly 43 题全对但花费是 Hydrogen 的约 2.7 倍（#95），配对编码的输出 token 约为对手两倍（#257），RuneScape 没在时限内跑完（#87），KnotBench 八字结没交出可用结果（#208）。

## 整理方法（照 Fable 5.5 归档那套）

1. **统一格式**：每条留回链（原帖）、对象（作者）、类型（雷达大类 + 子类）、一句话摘要、来源索引；另加证据类型、出处、作者自报成本。机器可读版在 `cases.json`。
2. **规则归位**：上游 5 个大类拆成 8 个子类；视觉类归雷达的 `动效`，游戏归 `小游戏`，工程、知识工作、榜单不是设计作品，单独记为 `资料`。
3. **去重**：上游已按帖子 ID 去重；同一作者的系列（如 @SamuelAlbanie 的 9 条一句提示演示）按上游拆成单条。
4. **数据沉淀**：上游英文标题、观察、备注、媒体链接都留在 JSON 的 `upstream` 和 `poster` / `video` 字段里，换规则或做日报时可以直接用。
5. **只把需要拍板的推上来**：真人肖像、他人 IP、归属不清的，列在文末「需要你拍板」，每条附票拟。
6. **可重跑**：`build.py` 读上游 JSON 加 `editorial.json`（人工编辑层）生成三件产物；上游加了新条目也能直接重跑，新条目会自动进「需要你拍板」。

## 一眼看全

| 子类 | 雷达大类 | 条数 |
|---|---|---|
| 3D 场景 | 动效 | 79 |
| 动态图形 | 动效 | 47 |
| 绘图与插画 | 动效 | 13 |
| 科普可视化 | 动效 | 15 |
| 游戏互动 | 小游戏 | 21 |
| 知识工作 | 资料 | 13 |
| 工程集成 | 资料 | 27 |
| 评测榜单 | 资料 | 47 |
| **合计** | | **262** |

证据类型：演示 126、测评 72、榜单 32、集成 20、局限 7、教程 5。出处：作者自述 215、榜单方发布 25、官方演示 18、工具方 3、榜单方数据 1。同题对比 102 条，带作者自报成本/耗时 36 条，公开提示词 3 条。

高产作者：@SamuelAlbanie（9）、@HarshithLucky3（8）、@chetaslua（8）、@thebuggeddev（7）、@ai_for_success（5）、@teddyaisi（5）、@thtbee_（4）、@AdamHoltererer（4）

## 先看这 10 条

没有观看数，按我的判断挑：技术密度高、过程交代得清楚、能看出模型实际做了什么。

- **#60** · [Google Antigravity 官方：一句提示让 Swarm 做出双人合成波 3D 迷你高尔夫，8 个 agent 并行，自带验证器逐关检查](https://x.com/antigravity/status/2123176067380711725) — @antigravity · 游戏互动 · 官方演示
- **#69** · [Google 官方：WebGL2 第一人称自由滑雪模拟器，勃朗峰和霞慕尼地形、6 条滑线、120 Hz 物理、雪痕和空间音频](https://www.youtube.com/watch?v=xhG-jNObuz4) — @Google · 游戏互动 · 官方演示
- **#77** · [Google 官方：Neon swarm 用一张参考图做出 10 万格的 Sheets 计算机视觉实验室，50 万+ 公式，边缘检测、深度图、重打光等 6 种模式](https://www.youtube.com/watch?v=vPsBbuz9IbE) — @Google · 知识工作 · 官方演示
- **#57** · [Google 官方：Antigravity Swarm 按档案照片重建图灵 1936 年的书房，桌上有台能跑的通用图灵机](https://x.com/GoogleAI/status/2123168242797809944) — @GoogleAI · 科普可视化 · 官方演示
- **#24** · [一张参考图做出 Three.js WebGPU 四足机器人，带四腿 IK 和走、小跑、飞奔三种步态](https://x.com/thebuggeddev/status/2123170821250400282) — @thebuggeddev · 3D 场景
- **#65** · [把一个 C++20 + WebGPU 高斯泼溅引擎改成四座塔的面包房平台跳跃游戏，演示视频也是模型录的](https://x.com/GlitterPixely/status/2123235794747891968) — @GlitterPixely · 游戏互动
- **#28** · [一个 27 KB 的 HTML 里塞进十种交互 3D 效果：着色器、水面、光照](https://x.com/agenticjay/status/2123172043533508664) — @agenticjay · 3D 场景 · 官方演示
- **#34** · [安提基特拉机械：出土残件、复原齿轮、表盘三种视图切换](https://x.com/SamuelAlbanie/status/2123174406419828813) — @SamuelAlbanie · 科普可视化 · 官方演示
- **#25** · [不用任何库的原生 JS，12 fps 油画质感 3D 动画演绎济慈《秋颂》](https://x.com/vamsibatchuk/status/2123170948568535488) — @GeokenAI · 动态图形 · 官方演示
- **#103** · [Three.js 机甲组装再升空的动画](https://x.com/alohaproxy/status/2123619339995668726) — @alohaproxy · 3D 场景

## 作者自报的耗时与成本

双方都报了金额的 10 组同题对比里，Neon 有 9 组更贵（对 GPT-6.2 Sol 4 组、Astra 3 组、Fable 5.2 和 Hydrogen 各 1 组），只有对 Opus 5.5 那组（#30）便宜一半；另有 #23 作者说 Neon 更快更便宜但没给数字，只报耗时的 #187（对 Fable）和 #221（对 Sol）里 Neon 略快。全是单次自报，档位和提示不一定对齐，只能当线索。

同题对比：

| # | 题目 | 作者 | 自报数字 |
|---|---|---|---|
| 12 | [体素花园同题对 GPT-6.2 Sol（都是 xhigh）：Neon 1.01 美元，Sol 0.19 美元](https://x.com/Angaisb_/status/2123161449681805531) | @Angaisb_ | Neon 1.01 美元 · Sol 0.19 美元 |
| 15 | [鹈鹕骑车四模型同题（Neon / Hydrogen / Astra / Sol），作者最喜欢 Neon 的样子](https://x.com/Super_Nius/status/2123162610254442796) | @Super_Nius | Neon 约 3 分钟 |
| 20 | [游戏手柄绘图同题对 GPT-6.2 Sol：画得差不多，Neon 用时是 Sol 的两倍多、花费是三倍](https://x.com/notjazii/status/2123166093422272839) | @notjazii | Neon 20 分钟 · 约 1.60 美元；Sol 9 分钟 · 约 0.53 美元 |
| 23 | [雨夜便利店同题对 Sol：画面作者更喜欢 Sol，但这次 Neon 更快更便宜](https://x.com/Super_Nius/status/2123169627815698522) | @Super_Nius | Neon 更快更便宜（未给数字） |
| 30 | [建筑插画同题对 Opus 5.5：Neon 便宜一半，但作者更喜欢 Opus 画的](https://x.com/notjazii/status/2123172429791129848) | @notjazii | Neon 约 20 分钟 · 3.50 美元；Opus 18 分钟 · 7.20 美元 |
| 42 | [体素版「幻影忍者」同题对 Fable 5.2：Neon 稍贵，作者更喜欢 Fable 的构图](https://x.com/thehypedotnews/status/2123182627674796462) | @thehypedotnews | Neon 12.93 美元；Fable 11.19 美元 |
| 46 | [「造一座巨大的闹鬼吸血鬼大教堂」同题对 Sol，作者认为难分高下](https://x.com/jan_volad/status/2123205954649100424) | @jan_volad | Neon 2.67 美元；Sol 1.69 美元 |
| 52 | [章鱼骑车动画对 Astra：效果接近，Neon 用了将近两倍时间（档位不同）](https://x.com/ZryMiller/status/2123228351984980040) | @ZryMiller | Neon high 41 分钟 · 4.02 美元；Astra xhigh 21 分 53 秒 · 2.52 美元 |
| 80 | [Agent Arena：Neon High 1336 分排第二（基于 4200 次社区 agent 会话）](https://x.com/arena/status/2123169189397709174) | @arena | 每任务中位成本 2.82 美元 |
| 83 | [Artificial Analysis 编码 agent 榜：Neon xhigh + Antigravity CLI 59 分，Carbon high 55 分](https://x.com/ArtificialAnlys/status/2123170648772288540) | @ArtificialAnlys | 每任务平均 6.86 美元 |
| 85 | [AA 智能指数：Neon xhigh 61、Carbon high 60，输出 token 多约 15%](https://x.com/ArtificialAnlys/status/2123170655424450840) | @ArtificialAnlys | 每任务约 21 分钟（Carbon high 约 36 分钟） |
| 90 | [同一道 CUDA 调试题的端到端耗时：Neon 是另两家的近 4 倍](https://x.com/elliotarledge/status/2123200759819124893) | @elliotarledge | Neon 约 76 秒；Astra、Opus 5.5 约 20 秒 |
| 95 | [Plotly 43 题数据分析：43 题全对；Hydrogen 也全对，花费只有 Neon 的四成不到](https://news.ycombinator.com/item?id=50553968) | @chriddyp | Neon 17.03 美元 · 每题中位 46 秒；Hydrogen 6.36 美元 · 32 秒 |
| 100 | [京都鸟居和竹林黎明漫游同题对 Astra：Neon 更贵也更慢](https://x.com/teddyaisi/status/2123627618146959641) | @teddyaisi | Neon 9.14 美元 · 1 小时 8 分 19 秒；Astra 6.67 美元 · 41 分 9 秒 |
| 154 | [摩纳哥隧道出口黄昏场景 Three.js 同题：Neon 用了 55 分 44 秒](https://x.com/teddyaisi/status/2123884091221348830) | @teddyaisi | Neon 55 分 44 秒 |
| 162 | [Blender MCP 做锤子三模型同题，无参考、无搜索、无素材：Neon 19 分钟](https://x.com/maxt3chno/status/2123911052832190818) | @maxt3chno | Neon 19 分钟 |
| 187 | [虚构游戏角色的草图界面同题对 Fable](https://x.com/noclipepe/status/2124074648266535253) | @noclipepe | Neon 21 分钟 · Fable 27 分钟 |
| 195 | [Three.js 吉普车复用旧提示词同题：Neon High 45 分钟](https://x.com/maxt3chno/status/2124122272440951080) | @maxt3chno | Neon High 45 分钟 |
| 209 | [Minecraft 里按雪莱《奥西曼狄斯》建造，同题对 Sol：Neon 更慢，花费约 2.7 倍](https://x.com/jan_volad/status/2124174497914003925) | @jan_volad | Neon 19 分钟 · 2.88 美元；Sol 12 分钟 · 1.06 美元 |
| 216 | [Alpine Gold 四模型同题：Neon 用了一个半小时、11.84 美元](https://x.com/EnvolDev/status/2124238419140444661) | @EnvolDev | Neon 1 小时 31 分 11 秒 · 11.84 美元 |
| 221 | [Minecraft 搭八个影视场景同题对 Sol：Neon 22 分钟、Sol 24 分钟](https://x.com/jan_volad/status/2124308264456233400) | @jan_volad | Neon 22 分钟 · Sol 24 分钟 |
| 255 | [落叶四季动画对 Astra 6.2 Max：Neon 用时约两倍、贵一半](https://x.com/ZryMiller/status/2124897056280219998) | @ZryMiller | Neon xhigh 1 小时 31 分 · 15.36 美元；Astra 46 分 32 秒 · 10.15 美元 |
| 257 | [Agent Duel 配对编码：Neon 输出 token 中位数约为对手的两倍，用时也更长](https://micjm.com/blog/do-chinese-models-overthink-compared-to-american-ones/) | @micjm | Neon 中位 6.1 分钟 · 约 2.2 万 token；对手 4.1 分钟 · 约 1.14 万 token |

单跑（无对照）：

| # | 题目 | 作者 | 自报数字 |
|---|---|---|---|
| 13 | [Three.js + GLSL 着色器场景](https://x.com/cfenghub/status/2123162154132242885) | @cfenghub | 2 分 40 秒 |
| 51 | [体素奇幻城堡，一句提示](https://x.com/Lentils80/status/2123226306351661099) | @Lentils80 | 27 分钟 |
| 53 | [Antigravity 里 Neon xhigh 做的 Three.js 蝴蝶动画](https://x.com/thtbee_/status/2123259795172212871) | @thtbee_ | 57 分钟 · 5 小时额度的 23% · 周额度 7% |
| 55 | [给参考图、迭代三轮的 Three.js 像素巫师世界](https://x.com/thtbee_/status/2123279727935033355) | @thtbee_ | 5 小时额度的 39% · 周额度 11% |
| 56 | [城堡渲染基准：一段视频加几张截图](https://x.com/nemumusitocha/status/2123287660525719823) | @nemumusitocha | 约周额度的 4% |
| 58 | [Flappy Bird 式横版闯关原型](https://x.com/notjazii/status/2123162053292458218) | @notjazii | 约 5 分钟 |
| 65 | [把一个 C++20 + WebGPU 高斯泼溅引擎改成四座塔的面包房平台跳跃游戏，演示视频也是模型录的](https://x.com/GlitterPixely/status/2123235794747891968) | @GlitterPixely | 3 条提示 · 约 60 分钟 swarm |
| 67 | [太空竞速原型（high 档）](https://x.com/badboyfoxy/status/2123251809183785076) | @badboyfoxy | 约 15 分钟 · 1.50 美元 |
| 68 | [塔防原型，作者说玩起来很顺](https://x.com/DeryaTR_/status/2123276863481254210) | @DeryaTR_ | 约 20 分钟 · 5 小时额度的 2% |
| 103 | [Three.js 机甲组装再升空的动画](https://x.com/alohaproxy/status/2123619339995668726) | @alohaproxy | 两轮共 8.3 万 token · 1.20 美元 · 10 分钟以上 |
| 114 | [Antigravity 里让 Neon 用代码搭 Blender 奇幻城市和龙，作者说跑了 11 小时](https://x.com/mspd4100/status/2123720793888829509) | @mspd4100 | 约 11 小时 |
| 163 | [Blender 里反复迭代的兰博基尼模型](https://x.com/scottstts/status/2123919916244128036) | @scottstts | 约 2 小时 |
| 170 | [Blender 5.3 场景让 Neon 跑了一整夜](https://x.com/KanaWorks_AI/status/2123950255389749729) | @KanaWorks_AI | 跑了一整夜 |

## 3D 场景（79）

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 9 | [Three.js 版「鹈鹕骑自行车」动画](https://x.com/StatsWire/status/2123160089854898346) | @StatsWire | 演示 | 作者自述 |
| 12 | [体素花园同题对 GPT-6.2 Sol（都是 xhigh）：Neon 1.01 美元，Sol 0.19 美元](https://x.com/Angaisb_/status/2123161449681805531) | @Angaisb_ | 测评 · 对比 | 作者自述 |
| 13 | [Three.js + GLSL 着色器场景](https://x.com/cfenghub/status/2123162154132242885) | @cfenghub | 演示 | 作者自述 |
| 16 | [Three.js 骑车动画三模型同题：作者看 Neon 胜过 Opus 5.5、跟 Carbon 接近](https://x.com/AI_Screening/status/2123164032882659819) | @AI_Screening | 测评 · 对比 | 作者自述 |
| 17 | [海上航行的高桅帆船动画（Neon xhigh）](https://x.com/Mr_Salio/status/2123164576275370440) | @Mr_Salio | 演示 | 作者自述 |
| 18 | [Neon xhigh 生成的体素宝塔](https://x.com/LuminaBench/status/2123164858996908367) | @LuminaBench | 演示 | 作者自述 |
| 21 | [Neon xhigh 搭的 3D 水上飞机，作者说出得快、界面更干净](https://x.com/LuminaBench/status/2123166304664191391) | @LuminaBench | 演示 | 作者自述 |
| 23 | [雨夜便利店同题对 Sol：画面作者更喜欢 Sol，但这次 Neon 更快更便宜](https://x.com/Super_Nius/status/2123169627815698522) | @Super_Nius | 测评 · 对比 | 作者自述 |
| 24 | [一张参考图做出 Three.js WebGPU 四足机器人，带四腿 IK 和走、小跑、飞奔三种步态](https://x.com/thebuggeddev/status/2123170821250400282) | @thebuggeddev | 演示 | 作者自述 |
| 26 | [三角龙 3D 演示](https://x.com/LeslieNooteboom/status/2123171009167765651) | @LeslieNooteboom | 演示 | 官方演示 |
| 27 | [3D 齿轮传动四模型同题（Neon / Carbon / Astra / Sol），作者偏向 Neon](https://x.com/SPAC89/status/2123171830739632189) | @SPAC89 | 测评 · 对比 | 作者自述 |
| 28 | [一个 27 KB 的 HTML 里塞进十种交互 3D 效果：着色器、水面、光照](https://x.com/agenticjay/status/2123172043533508664) | @agenticjay | 演示 | 官方演示 |
| 29 | [Google 官方：Neon 借 Antigravity Swarm 驱动 Blender，搭出一张 Gemini 4 主题的实验台](https://x.com/Google/status/2123172290250621166) | @Google | 集成 | 官方演示 |
| 37 | [河谷里的多拱高架桥和火车，多机位加线框视图](https://x.com/SamuelAlbanie/status/2123174416154759418) | @SamuelAlbanie | 演示 | 官方演示 |
| 38 | [仿剑桥的 3D 城市，鸟瞰和近景](https://x.com/SamuelAlbanie/status/2123174419379962139) | @SamuelAlbanie | 演示 | 官方演示 |
| 39 | [Antigravity 里 Neon high 渲染的霓虹主题地球](https://x.com/HarshithLucky3/status/2123175900007309696) | @HarshithLucky3 | 演示 | 作者自述 |
| 40 | [让 Neon 迭代改进一个游艇场景](https://x.com/LyalinDotCom/status/2123176455123165366) | @LyalinDotCom | 演示 | 作者自述 |
| 41 | [在作者自己的 VFX 工具里用 Neon 做戏服材质（六张）](https://x.com/fofrAI/status/2123176812360745019) | @fofrAI | 演示 | 作者自述 |
| 42 | [体素版「幻影忍者」同题对 Fable 5.2：Neon 稍贵，作者更喜欢 Fable 的构图](https://x.com/thehypedotnews/status/2123182627674796462) ⚠️ | @thehypedotnews | 测评 · 对比 | 作者自述 |
| 44 | [纽约场景同题对 Opus：Neon 放进了布鲁克林大桥、自由女神和出租车街道，但跑起来作者电脑卡](https://x.com/aipulseda1ly/status/2123188460639117489) | @aipulseda1ly | 测评 · 对比 | 作者自述 |
| 46 | [「造一座巨大的闹鬼吸血鬼大教堂」同题对 Sol，作者认为难分高下](https://x.com/jan_volad/status/2123205954649100424) | @jan_volad | 测评 · 对比 | 作者自述 |
| 47 | [Antigravity 里做的手机拆装 3D 原型，附一板设计组件](https://x.com/ai_for_success/status/2123207149870547423) | @ai_for_success | 演示 | 作者自述 |
| 48 | [零样本生成可交互的 3D 历史帆船，船体和水面分层渲染，作者觉得比 Sol 写实](https://x.com/abhinavflac/status/2123212198663323848) | @abhinavflac | 演示 · 对比 | 作者自述 |
| 50 | [DesignArena 同题对 Argon：阿尔卑斯滑雪小屋，Neon 没被要求就自己加了飘雪](https://x.com/DesignArena/status/2123220446074253768) | @DesignArena | 测评 · 对比 | 工具方 |
| 51 | [体素奇幻城堡，一句提示](https://x.com/Lentils80/status/2123226306351661099) | @Lentils80 | 演示 | 作者自述 |
| 53 | [Antigravity 里 Neon xhigh 做的 Three.js 蝴蝶动画](https://x.com/thtbee_/status/2123259795172212871) | @thtbee_ | 演示 | 作者自述 |
| 55 | [给参考图、迭代三轮的 Three.js 像素巫师世界](https://x.com/thtbee_/status/2123279727935033355) | @thtbee_ | 演示 | 作者自述 |
| 56 | [城堡渲染基准：一段视频加几张截图](https://x.com/nemumusitocha/status/2123287660525719823) | @nemumusitocha | 测评 | 作者自述 |
| 100 | [京都鸟居和竹林黎明漫游同题对 Astra：Neon 更贵也更慢](https://x.com/teddyaisi/status/2123627618146959641) | @teddyaisi | 测评 · 对比 | 作者自述 |
| 102 | [涩谷十字路口夜景同题对 Opus 5.5，作者请大家投票，没有打分](https://x.com/petergyang/status/2123620968568676457) | @petergyang | 测评 · 对比 | 作者自述 |
| 103 | [Three.js 机甲组装再升空的动画](https://x.com/alohaproxy/status/2123619339995668726) | @alohaproxy | 演示 | 作者自述 |
| 109 | [Three.js TSL 程序化建模的怪兽](https://x.com/majidmanzarpour/status/2123654802626220217) | @majidmanzarpour | 演示 | 作者自述 |
| 114 | [Antigravity 里让 Neon 用代码搭 Blender 奇幻城市和龙，作者说跑了 11 小时](https://x.com/mspd4100/status/2123720793888829509) | @mspd4100 | 演示 | 作者自述 |
| 116 | [红枫盆景动画](https://x.com/anxuanng/status/2123725543421935630) | @anxuanng | 演示 | 作者自述 |
| 118 | [Neon xhigh + Blender 渲染的雨夜大坝开闸放水](https://x.com/lucian__03/status/2123732898230755591) | @lucian__03 | 演示 | 作者自述 |
| 123 | [经 Antigravity + Blender MCP 给漫画搭背景模型](https://x.com/rootport/status/2123749016928460873) | @rootport | 演示 | 作者自述 |
| 127 | [京都雨巷 Blender 三模型同题：作者记的迭代轮数为 37、29、25，Neon 在最下](https://x.com/mizugame_22/status/2123756243827486822) | @mizugame_22 | 测评 · 对比 | 作者自述 |
| 131 | [可交互手表配置器同题对 Opus 5.5：作者说 Neon 版有交互缺失或失灵](https://x.com/karanC_12/status/2123765421388234855) | @karanC_12 | 测评 · 对比 | 作者自述 |
| 132 | [体素龙与宝塔微缩场景同题对 Opus，不用素材，两边各有作者喜欢的地方](https://x.com/marcthecreatorr/status/2123772997328576587) | @marcthecreatorr | 测评 · 对比 | 作者自述 |
| 133 | [给维米尔的画加可移动光源，让平面画作投出方向阴影](https://x.com/ai_for_success/status/2123780898562986388) | @ai_for_success | 演示 | 作者自述 |
| 135 | [三个模型不用现成 3D 素材做车辆场景，作者附了估算成本](https://x.com/ivanainai/status/2123787634787098976) | @ivanainai | 测评 · 对比 | 作者自述 |
| 137 | [油画风 3D 世界同题对 Astra，作者报了各自耗时和笔触数](https://x.com/FiniYang/status/2123807667026264561) | @FiniYang | 测评 · 对比 | 作者自述 |
| 138 | [Three.js 霓虹场景末尾按要求加一辆宝马 M4 CS](https://x.com/HarshithLucky3/status/2123809735401202001) | @HarshithLucky3 | 演示 | 作者自述 |
| 139 | [Blender 角色多视角参考图](https://x.com/HarshithLucky3/status/2123813583054414160) | @HarshithLucky3 | 演示 | 作者自述 |
| 143 | [纯代码渲染的高山与高架桥](https://x.com/Mr_Salio/status/2123828049598611929) | @Mr_Salio | 演示 | 作者自述 |
| 147 | [不用外部素材的 Three.js / WebGL 电影感片段](https://x.com/filicroval/status/2123842978925977909) | @filicroval | 演示 | 作者自述 |
| 150 | [Blender 十二段角色动作，排成网格展示](https://x.com/HarshithLucky3/status/2123862930152460362) | @HarshithLucky3 | 演示 | 作者自述 |
| 152 | [一句话「水上飞机在波拉波拉降落」，四模型做 Three.js 交互场景，记录在 OutputBench](https://x.com/eliadele/status/2123878763624857693) | @eliadele | 测评 · 对比 | 作者自述 |
| 154 | [摩纳哥隧道出口黄昏场景 Three.js 同题：Neon 用了 55 分 44 秒](https://x.com/teddyaisi/status/2123884091221348830) | @teddyaisi | 测评 · 对比 | 作者自述 |
| 159 | [夜间起飞三模型同题：作者说 Neon 那版太暗、飞机看不清](https://x.com/SamgreyAi/status/2123898746329071698) | @SamgreyAi | 测评 · 对比 | 作者自述 |
| 162 | [Blender MCP 做锤子三模型同题，无参考、无搜索、无素材：Neon 19 分钟](https://x.com/maxt3chno/status/2123911052832190818) | @maxt3chno | 测评 · 对比 | 作者自述 |
| 163 | [Blender 里反复迭代的兰博基尼模型](https://x.com/scottstts/status/2123919916244128036) | @scottstts | 演示 | 作者自述 |
| 164 | [摩托车细节渲染同题对 Fable 5.2（都是 xhigh）](https://x.com/ZryMiller/status/2123921248191479993) | @ZryMiller | 测评 · 对比 | 作者自述 |
| 170 | [Blender 5.3 场景让 Neon 跑了一整夜](https://x.com/KanaWorks_AI/status/2123950255389749729) | @KanaWorks_AI | 演示 | 作者自述 |
| 172 | [同一提示词的场景对 Opus，两边配色不同](https://x.com/JamesMalsawm/status/2123967133084516858) | @JamesMalsawm | 测评 · 对比 | 作者自述 |
| 174 | [Three.js 哥特教堂 20 秒漫游到彩窗，同题对 Astra](https://x.com/teddyaisi/status/2123993556419264532) | @teddyaisi | 测评 · 对比 | 作者自述 |
| 176 | [照一张照片用代码渲染猫与彩色玻璃场景，背景音也是程序生成，不导入素材](https://x.com/abhinavflac/status/2124001055939891411) | @abhinavflac | 演示 | 作者自述 |
| 180 | [可交互的程序化樱花：枝条程序生成，花瓣随风脱落](https://x.com/thebuggeddev/status/2124033700350525497) | @thebuggeddev | 演示 | 作者自述 |
| 186 | [一张图转成雨夜霓虹电子零件街的 Three.js 场景（参考图出自 ChatGPT、配乐出自 Suno）](https://x.com/niramayo2096/status/2124042263512904187) | @niramayo2096 | 演示 | 作者自述 |
| 192 | [可交互海上微缩景观同题对 Opus 5.5](https://x.com/thebuggeddev/status/2124109788883853698) | @thebuggeddev | 测评 · 对比 | 作者自述 |
| 195 | [Three.js 吉普车复用旧提示词同题：Neon High 45 分钟](https://x.com/maxt3chno/status/2124122272440951080) | @maxt3chno | 测评 · 对比 | 作者自述 |
| 200 | [浏览器里可旋转查看的香蕉体素模型](https://x.com/DrstaOne/status/2124141602629439754) | @DrstaOne | 演示 | 作者自述 |
| 206 | [分工搭景：Neon 出场景框架，Claude Mythos 5.2 细化细节和动画](https://x.com/nemumusitocha/status/2124160079398314141) | @nemumusitocha | 集成 | 作者自述 |
| 211 | [Three.js 威尼斯贡多拉 20 秒日落航程，同题对 Astra](https://x.com/teddyaisi/status/2124190810900140286) | @teddyaisi | 测评 · 对比 | 作者自述 |
| 213 | [Three.js 埃菲尔铁塔四模型同题（Neon / Astra / Sol / Opus）](https://x.com/Bhavani_00007/status/2124203254011854973) | @Bhavani_00007 | 测评 · 对比 | 作者自述 |
| 214 | [发动机可视化对自家 Gemini 3.7 Flash（都是 High），引擎音效出自 Neon](https://x.com/HarshithLucky3/status/2124205275272097970) | @HarshithLucky3 | 测评 · 对比 | 作者自述 |
| 215 | [分层精灵拼出的伪 3D 体素场景，相机转动时有体积感](https://x.com/studio_yebisu/status/2124212957332799933) | @studio_yebisu | 演示 | 作者自述 |
| 216 | [Alpine Gold 四模型同题：Neon 用了一个半小时、11.84 美元](https://x.com/EnvolDev/status/2124238419140444661) | @EnvolDev | 测评 · 对比 | 作者自述 |
| 219 | [挖掘机和卡车施工场景对 Opus 5.5，设置是否一致没交代](https://x.com/ivanainai/status/2124273127614017837) | @ivanainai | 测评 · 对比 | 作者自述 |
| 223 | [Bugatti Chiron W16 发动机霓虹可视化（Antigravity，Neon High）](https://x.com/HarshithLucky3/status/2124313664790671814) | @HarshithLucky3 | 演示 | 作者自述 |
| 228 | [Three.js 巴洛克图书馆 20 秒漫游，同题对 Astra](https://x.com/teddyaisi/status/2124353151646200097) | @teddyaisi | 测评 · 对比 | 作者自述 |
| 234 | [一幅水彩瞭望塔转成 WebGPU 交互场景，同题对 Carbon](https://x.com/thebuggeddev/status/2124387668461236268) | @thebuggeddev | 测评 · 对比 | 作者自述 |
| 240 | [运转中的发动机剖面动画，四模型同题](https://x.com/kinderlayer/status/2124465319087308918) | @kinderlayer | 测评 · 对比 | 作者自述 |
| 241 | [一条提示在 Blender 做出低多边形角色基础网格，约 4,800 个三角面（提示词在回复里）](https://x.com/fe_yukichi/status/2124470064422527151) | @fe_yukichi | 教程 | 作者自述 |
| 247 | [照 Tesla Optimus Gen 2 参考照片在 Blender 拆成 145 个绑好骨骼的零件，再和照片并排核对](https://x.com/majidmanzarpour/status/2124582261374742710) | @majidmanzarpour | 演示 | 作者自述 |
| 252 | [机械圆环展开的 3D 动画四模型同题（GLM-5.4 Max / Neon Extra / Fable 5.2 High / Opus 5.5 xhigh）](https://x.com/SPAC89/status/2124760560445030409) | @SPAC89 | 测评 · 对比 | 作者自述 |
| 253 | [叠层精灵做的伪 3D 像素鲨鱼，再加上动画](https://x.com/_ryu15_/status/2124849481351069716) | @_ryu15_ | 演示 | 作者自述 |
| 254 | [用 /swarm 多代理在 Blender 重建墨西哥城街道](https://x.com/shridharathi/status/2124872477985644633) | @shridharathi | 演示 | 作者自述 |
| 256 | [随滚动折叠的折纸轮播：八种造型，XPBD 折纸物理加自写 WebGPU 着色器](https://x.com/thebuggeddev/status/2124916161083314420) | @thebuggeddev | 演示 | 作者自述 |

## 动态图形（47）

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 11 | [medium 档跑的鹈鹕骑车动画，经典测试题的又一次独立复跑](https://x.com/xiangning0/status/2123161354496557071) | @xiangning0 | 演示 | 作者自述 |
| 15 | [鹈鹕骑车四模型同题（Neon / Hydrogen / Astra / Sol），作者最喜欢 Neon 的样子](https://x.com/Super_Nius/status/2123162610254442796) | @Super_Nius | 测评 · 对比 | 作者自述 |
| 25 | [不用任何库的原生 JS，12 fps 油画质感 3D 动画演绎济慈《秋颂》](https://x.com/vamsibatchuk/status/2123170948568535488) | @GeokenAI | 演示 | 官方演示 |
| 43 | [鹈鹕主题的产品动效短片](https://x.com/chetaslua/status/2123184113561817370) | @chetaslua | 演示 | 作者自述 |
| 45 | [一道叫「香蕉测试」的视觉测试题的 Neon 输出](https://x.com/AdamHoltererer/status/2123189288107999706) | @AdamHoltererer | 演示 | 作者自述 |
| 49 | [纯 JS、不用外部素材做的模型介绍动效片](https://x.com/chetaslua/status/2123219124260315301) | @chetaslua | 演示 | 作者自述 |
| 52 | [章鱼骑车动画对 Astra：效果接近，Neon 用了将近两倍时间（档位不同）](https://x.com/ZryMiller/status/2123228351984980040) | @ZryMiller | 测评 · 对比 | 作者自述 |
| 54 | [照着参考图生成几个界面组件和配套动效](https://x.com/op7418/status/2123269503736070603) ⚠️ | @op7418 | 演示 | 作者自述 |
| 71 | [Google 员工和 Neon 合作的发布片，没说明哪些画面和音频出自哪个工具](https://x.com/gracepursuits/status/2123190512853176421) ⚠️ | @gracepursuits | 演示 | 官方演示 |
| 96 | [Antigravity + Swarm 做的 Three.js 火柴人连续打斗动画](https://x.com/chetaslua/status/2123720700670398680) | @chetaslua | 演示 | 作者自述 |
| 97 | [夕阳帆船三模型叠放对比：Fable 5.2 / GPT-6.2 Astra / Neon，未公开提示和设置](https://x.com/Da7_Tech/status/2123712489443713478) | @Da7_Tech | 测评 · 对比 | 作者自述 |
| 98 | [把头像做成会动的收藏卡 GIF（稀有度和价格都是装饰）](https://x.com/aiiii498/status/2123657122575450535) | @aiiii498 | 演示 | 作者自述 |
| 99 | [一只墨线画的眼睛不断变成花、蝴蝶等图案的抽象动画](https://x.com/thtbee_/status/2123636478932881627) | @thtbee_ | 演示 | 作者自述 |
| 101 | [一段器乐编曲（音轨加钢琴卷帘画面），Neon 负责了哪部分没说清](https://x.com/aisearchio/status/2123621132024848408) ⚠️ | @aisearchio | 演示 | 作者自述 |
| 108 | [自行车动画配同步滑音的声画实验](https://x.com/alexanderchen/status/2123653501616320961) | @alexanderchen | 演示 | 作者自述 |
| 112 | [用 JavaScript 写的 IPO 科普动效短片](https://x.com/ann_nnng/status/2123690116296372624) | @ann_nnng | 演示 | 作者自述 |
| 113 | [Neon 多代理协作做的打鼓动画，开头有脚部特写](https://x.com/RainG999/status/2123702323692380671) | @RainG999 | 演示 | 作者自述 |
| 117 | [改写别人的提示词做的个人动画短片](https://x.com/wenwen11703261/status/2123726068712706176) | @wenwen11703261 | 演示 | 作者自述 |
| 122 | [给一个开源项目做 20 秒动效介绍，作者直接用了第一版](https://x.com/hqmank/status/2123745410405831123) | @hqmank | 演示 | 作者自述 |
| 124 | [12 分钟录屏：从头做一个带动画的网站](https://x.com/viktoroddy/status/2123749364963426674) | @viktoroddy | 教程 | 作者自述 |
| 128 | [同一句提示做出的四版陶窑烧制效果动画](https://x.com/lemomo_ai/status/2123756402879631565) | @lemomo_ai | 测评 · 对比 | 作者自述 |
| 140 | [草莓动画四模型同题（Neon / Carbon / Fable 5.2 / Opus 5.5），看水果能否全程保持](https://x.com/AIMind_Ai/status/2123816445180088544) | @AIMind_Ai | 测评 · 对比 | 作者自述 |
| 144 | [ASCII 鹈鹕骑车，另设一个评审代理看画面再改](https://x.com/chetaslua/status/2123831991061840145) | @chetaslua | 演示 | 作者自述 |
| 145 | [同一个松鼠视角动画：多代理对单代理，作者更喜欢单代理版](https://x.com/DanielZambrini/status/2123832990598045903) | @DanielZambrini | 测评 · 对比 | 作者自述 |
| 155 | [日落骑车四模型同题（Neon / Fable 5.2 / Sol / DeepSeek V4.1 Flash），设置未必一致](https://x.com/jony_palino/status/2123889278501495127) | @jony_palino | 测评 · 对比 | 作者自述 |
| 156 | [30 秒纯代码松鼠视角短片：Neon / Astra / Fable 同题](https://x.com/DanielZambrini/status/2123891957529510012) | @DanielZambrini | 测评 · 对比 | 作者自述 |
| 169 | [AI Studio 里让 Neon 做模型发布短片，第一版直接放出](https://x.com/liu8in/status/2123948163539329148) | @liu8in | 演示 | 作者自述 |
| 173 | [Neon + Antigravity + OpenMotion 做的 60 秒概念预告片，画面全靠代码，音乐另混](https://x.com/likka_ailive/status/2123978932336881882) | @likka_ailive | 演示 | 作者自述 |
| 177 | [雨天窗台小猫：四模型各一次生成 HTML 动画、不重试](https://x.com/bangbuilds/status/2124005847655125400) | @bangbuilds | 测评 · 对比 | 作者自述 |
| 181 | [竖屏产品动效：手机界面、动态文字和高对比绿底](https://x.com/ogabezim/status/2124036193776263671) | @ogabezim | 演示 | 作者自述 |
| 184 | [动效转场加音效：作者说画面用 Neon 的，音效更喜欢 Claude 的](https://x.com/pankajkumar_dev/status/2124040952658682263) | @pankajkumar_dev | 测评 · 对比 | 作者自述 |
| 187 | [虚构游戏角色的草图界面同题对 Fable](https://x.com/noclipepe/status/2124074648266535253) | @noclipepe | 测评 · 对比 | 作者自述 |
| 188 | [一组页面区块和界面组件的迭代版本](https://x.com/csaba_kissi/status/2124080629642154476) | @csaba_kissi | 演示 | 作者自述 |
| 193 | [网站改版六模型同题（high 档、不加技能），作者列了耗时和费用，Neon 只给下限](https://x.com/guilippert_v4/status/2124110586753482802) | @guilippert_v4 | 测评 · 对比 | 作者自述 |
| 196 | [界面设计三模型对比（Opus 5.5 / Sol / Neon），没有统一的生成配置](https://x.com/csaba_kissi/status/2124131369076887639) | @csaba_kissi | 测评 · 对比 | 作者自述 |
| 197 | [画面、音乐和人声全用代码写（不用库、素材或 TTS）的唱歌场景](https://x.com/chetaslua/status/2124131378770182389) | @chetaslua | 演示 | 作者自述 |
| 198 | [Neon 处理首尾帧和剪辑，把 Seedance 2.5 Flash、Omni 1.2 Flash 生成的片段串起来](https://x.com/leaf_sanren/status/2124132471046606916) ⚠️ | @leaf_sanren | 集成 | 作者自述 |
| 201 | [把发布博客里的配图做成逐个亮起的霓虹灯动画](https://x.com/blueemi99/status/2124142635808084445) | @blueemi99 | 演示 | 作者自述 |
| 203 | [角色图 + 深度图 + 背景 + 装饰框做全息视差动画，四模型同题](https://x.com/DeepBlueX0/status/2124148150525128836) | @DeepBlueX0 | 测评 · 对比 | 作者自述 |
| 204 | [纯代码 ASCII 角色动画](https://x.com/chetaslua/status/2124157978425294867) | @chetaslua | 演示 | 作者自述 |
| 217 | [斑马动画四模型（Neon / Carbon / Fable 5.2 / DeepSeek V4.1 Flash），提示和配置是否一致没说](https://x.com/jony_palino/status/2124246473667961005) | @jony_palino | 测评 · 对比 | 作者自述 |
| 225 | [Neon 主导的音乐视频，作者花几天来回改](https://x.com/anabology/status/2124322570652528876) | @anabology | 演示 | 作者自述 |
| 232 | [照参考片段剪出奇幻转场，旁白用 Doubao TTS2 克隆](https://x.com/GeekCatX/status/2124365617243595014) | @GeekCatX | 教程 | 作者自述 |
| 238 | [Neon 自选歌词、纯代码写歌，配 ASCII 动画和字幕](https://x.com/chetaslua/status/2124460788501106722) | @chetaslua | 演示 | 作者自述 |
| 242 | [冰冻西瓜「冻住—融化—爆开」四模型同题，作者附了耗时和成本估算](https://x.com/AIMind_Ai/status/2124474268079567329) | @AIMind_Ai | 测评 · 对比 | 作者自述 |
| 255 | [落叶四季动画对 Astra 6.2 Max：Neon 用时约两倍、贵一半](https://x.com/ZryMiller/status/2124897056280219998) | @ZryMiller | 测评 · 对比 | 作者自述 |
| 260 | [Neon 用代码画五张关键帧，H3 Max 据此生成最终角色动画](https://x.com/OdinLovis/status/2124998786863055080) ⚠️ | @OdinLovis | 集成 | 作者自述 |

## 绘图与插画（13）

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 7 | [AI Studio 里 Neon high 画的宝马 M4 CS 侧视 SVG](https://x.com/HarshithLucky3/status/2123158145380085991) | @HarshithLucky3 | 演示 | 作者自述 |
| 8 | [一组三张的 SVG 测试图](https://x.com/AdamHoltererer/status/2123159230291054903) | @AdamHoltererer | 演示 | 作者自述 |
| 10 | [xhigh 档画的一位女演员肖像 SVG](https://x.com/lyraxana/status/2123161268647539052) ⚠️ | @lyraxana | 演示 | 作者自述 |
| 14 | [早期权限下让 Neon 写代码「画」出来的一组十二张绘画](https://x.com/kickingkeys/status/2123162238643044705) | @kickingkeys | 演示 | 作者自述 |
| 19 | [一只骑车骑到心累的鹈鹕 SVG（AI Studio，Neon high）](https://x.com/HarshithLucky3/status/2123165824576114932) | @HarshithLucky3 | 演示 | 作者自述 |
| 20 | [游戏手柄绘图同题对 GPT-6.2 Sol：画得差不多，Neon 用时是 Sol 的两倍多、花费是三倍](https://x.com/notjazii/status/2123166093422272839) | @notjazii | 测评 · 对比 | 作者自述 |
| 22 | [一匹 2D 马，作者觉得比以前的 Gemini 画得好](https://x.com/jony_palino/status/2123168463640269001) | @jony_palino | 演示 | 作者自述 |
| 30 | [建筑插画同题对 Opus 5.5：Neon 便宜一半，但作者更喜欢 Opus 画的](https://x.com/notjazii/status/2123172429791129848) | @notjazii | 测评 · 对比 | 作者自述 |
| 110 | [Neon 配合 Paper 设计的落地页](https://x.com/robinebers/status/2123658087722856773) | @robinebers | 演示 | 作者自述 |
| 115 | [Sundar Pichai 的 SVG 肖像](https://x.com/Haleeeemahh/status/2123722575884763480) ⚠️ | @Haleeeemahh | 演示 | 作者自述 |
| 119 | [富士山风景画，同题串里的 Neon 版](https://x.com/thegenioo/status/2123733388461006999) | @thegenioo | 演示 | 作者自述 |
| 120 | [纯代码画的三张图](https://x.com/BubbleBrain/status/2123740760306827297) | @BubbleBrain | 演示 | 作者自述 |
| 158 | [代码一笔笔画出一幅画的延时动画](https://x.com/chetaslua/status/2123895603973537832) | @chetaslua | 演示 | 作者自述 |

## 科普可视化（15）

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 2 | [从模拟逻辑门、电路板一路做到复古终端显示的交互电子演示，一句提示、没改过](https://x.com/SamuelAlbanie/status/2123174394889687151) | @SamuelAlbanie | 演示 | 官方演示 |
| 31 | [旅行者 1 号从发射到飞掠木星的 3D 动画](https://x.com/SamuelAlbanie/status/2123174398064570622) | @SamuelAlbanie | 演示 | 官方演示 |
| 32 | [能在行星和星座视图之间切换的 3D 天文馆](https://x.com/SamuelAlbanie/status/2123174400572719261) | @SamuelAlbanie | 演示 | 官方演示 |
| 33 | [巴贝奇 2 号差分机 3D 复原，齿轮组和数字显示都会动](https://x.com/SamuelAlbanie/status/2123174403038982379) | @SamuelAlbanie | 演示 | 官方演示 |
| 34 | [安提基特拉机械：出土残件、复原齿轮、表盘三种视图切换](https://x.com/SamuelAlbanie/status/2123174406419828813) | @SamuelAlbanie | 演示 | 官方演示 |
| 35 | [可视化风洞：飞机等形状周围的气流线](https://x.com/SamuelAlbanie/status/2123174409284260270) | @SamuelAlbanie | 演示 | 官方演示 |
| 36 | [剑桥国王学院礼拜堂剖面，内外视角切换](https://x.com/SamuelAlbanie/status/2123174412488716605) | @SamuelAlbanie | 演示 | 官方演示 |
| 57 | [Google 官方：Antigravity Swarm 按档案照片重建图灵 1936 年的书房，桌上有台能跑的通用图灵机](https://x.com/GoogleAI/status/2123168242797809944) | @GoogleAI | 演示 | 官方演示 |
| 72 | [给 VR 游戏 H3VR2 的装备做图解说明](https://x.com/Msfs2000J/status/2123201737217773826) | @Msfs2000J | 演示 | 作者自述 |
| 104 | [用一支 MV（歌词加动画图解）讲前沿模型怎么训练、怎么后训练](https://x.com/elliotarledge/status/2123608819943211022) | @elliotarledge | 演示 | 作者自述 |
| 178 | [把代理循环的回合状态做成交互图，代码和状态图联动高亮](https://x.com/antiAIvo/status/2124028084022353961) | @antiAIvo | 教程 | 作者自述 |
| 224 | [简化二维渗流计算加三维剖面，演示堤防漫顶、渗流、管涌和冲刷](https://x.com/doboku_works/status/2124318343780090323) | @doboku_works | 演示 | 作者自述 |
| 227 | [用交互图讲 Pi 代理框架的四个内置工具、MCP 上下文和扩展边界](https://x.com/chasen_liao/status/2124352577852821919) | @chasen_liao | 教程 | 作者自述 |
| 243 | [按 Navarro / Gullstrand 人眼模型做的交互式眼球光学，可调焦，能看散光和矫正镜片](https://x.com/thebuggeddev/status/2124508873897726028) | @thebuggeddev | 演示 | 作者自述 |
| 249 | [浏览器里实时算卫星轨道：缓存 CelesTrak 公开数据，星链、国际空间站、GPS 都能看](https://x.com/DynamicWebPaige/status/2124698835801031129) | @DynamicWebPaige | 演示 | 作者自述 |

## 游戏互动（21）

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 58 | [Flappy Bird 式横版闯关原型](https://x.com/notjazii/status/2123162053292458218) | @notjazii | 演示 | 作者自述 |
| 59 | [剑盾战斗场景同题对 Fable 5.2（两段带标注的视频）](https://x.com/IndependentEco/status/2123169526619758996) | @IndependentEco | 测评 · 对比 | 作者自述 |
| 60 | [Google Antigravity 官方：一句提示让 Swarm 做出双人合成波 3D 迷你高尔夫，8 个 agent 并行，自带验证器逐关检查](https://x.com/antigravity/status/2123176067380711725) | @antigravity | 演示 | 官方演示 |
| 61 | [骑士对决动画同题对 Opus 5.5](https://x.com/IndependentEco/status/2123177347046355324) | @IndependentEco | 测评 · 对比 | 作者自述 |
| 62 | [单个 HTML 文件里的表现主义无尽艺术游戏](https://x.com/GeokenAI/status/2123178088439959750) | @GeokenAI | 演示 | 作者自述 |
| 63 | [第一人称冰霜 Boss 战原型同题对 Opus 5.5](https://x.com/IndependentEco/status/2123187721040503097) | @IndependentEco | 测评 · 对比 | 作者自述 |
| 64 | [西瓜投篮小游戏](https://x.com/AdamHoltererer/status/2123189375831859349) | @AdamHoltererer | 演示 | 作者自述 |
| 65 | [把一个 C++20 + WebGPU 高斯泼溅引擎改成四座塔的面包房平台跳跃游戏，演示视频也是模型录的](https://x.com/GlitterPixely/status/2123235794747891968) | @GlitterPixely | 演示 | 作者自述 |
| 66 | [Antigravity Swarm 做的小型 3D 游戏，手机和桌面都能玩](https://x.com/ai_for_success/status/2123239282626478306) | @ai_for_success | 演示 | 作者自述 |
| 67 | [太空竞速原型（high 档）](https://x.com/badboyfoxy/status/2123251809183785076) | @badboyfoxy | 演示 | 作者自述 |
| 68 | [塔防原型，作者说玩起来很顺](https://x.com/DeryaTR_/status/2123276863481254210) | @DeryaTR_ | 演示 | 作者自述 |
| 69 | [Google 官方：WebGL2 第一人称自由滑雪模拟器，勃朗峰和霞慕尼地形、6 条滑线、120 Hz 物理、雪痕和空间音频](https://www.youtube.com/watch?v=xhG-jNObuz4) | @Google | 演示 | 官方演示 |
| 130 | [照参考图做的浏览器四足机器人仿真：程序化着色、物理和线缆模拟](https://x.com/thebuggeddev/status/2123760487183872482) | @thebuggeddev | 演示 | 作者自述 |
| 168 | [游戏《The Last Take》两版场景同题对 Fable 5.2，只比画面、没有试玩](https://x.com/atakoylanai/status/2123947041147740484) | @atakoylanai | 测评 · 对比 | 作者自述 |
| 209 | [Minecraft 里按雪莱《奥西曼狄斯》建造，同题对 Sol：Neon 更慢，花费约 2.7 倍](https://x.com/jan_volad/status/2124174497914003925) | @jan_volad | 测评 · 对比 | 作者自述 |
| 221 | [Minecraft 搭八个影视场景同题对 Sol：Neon 22 分钟、Sol 24 分钟](https://x.com/jan_volad/status/2124308264456233400) ⚠️ | @jan_volad | 测评 · 对比 | 作者自述 |
| 222 | [在 AI Studio 做的骰子小工具，给自制桌游用](https://x.com/LyalinDotCom/status/2124309371932832221) | @LyalinDotCom | 演示 | 作者自述 |
| 226 | [Astrolab 密室逃脱原型：一次请求做出首个可玩版本，朋友试玩后小改](https://x.com/jacalulu/status/2124325874212446345) | @jacalulu | 演示 | 作者自述 |
| 236 | [Neon + Amp 做的 tvOS 回合制炮战游戏原型（开发中）](https://x.com/thorstenball/status/2124439072235991520) | @thorstenball | 演示 | 作者自述 |
| 245 | [3D 黄金街里的第一人称推理游戏：16 家酒吧可进、能问话查线索，故事和预告片都出自 Neon](https://x.com/venturetwins/status/2124568183902449764) | @venturetwins | 演示 | 作者自述 |
| 261 | [等距视角 Three.js 地牢探索：自动探索，玩家随时可接管](https://x.com/MathiBarea/status/2125016726224212386) | @MathiBarea | 演示 | 作者自述 |

## 知识工作（13）

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 70 | [让 Neon 做调研，产出一张「Gemini 4 各型号怎么选」的表](https://x.com/Arcadia_Bao/status/2123171058002088343) | @Arcadia_Bao | 演示 | 作者自述 |
| 74 | [丢一篇文章加一个公开的做幻灯片 skill，产出可编辑的 Google Slides，配图自动生成并插入](https://x.com/tetumemo/status/2123210419137601764) | @tetumemo | 演示 | 作者自述 |
| 75 | [写作测试：一篇中文奇幻小说的开头](https://x.com/Arcadia_Bao/status/2123222272697913481) | @Arcadia_Bao | 演示 | 作者自述 |
| 77 | [Google 官方：Neon swarm 用一张参考图做出 10 万格的 Sheets 计算机视觉实验室，50 万+ 公式，边缘检测、深度图、重打光等 6 种模式](https://www.youtube.com/watch?v=vPsBbuz9IbE) | @Google | 演示 | 官方演示 |
| 121 | [让 Neon High 分析作者三周的 X 数据，给出各指标的相关性排序](https://x.com/poolmoon6/status/2123744162285785300) | @poolmoon6 | 演示 | 作者自述 |
| 125 | [日本政府工作组文件的音频摘要，配上 Neon 做的动态画面](https://x.com/HiromitsuTakagi/status/2123751869319389642) | @HiromitsuTakagi | 演示 | 作者自述 |
| 141 | [Android Developers 演示：用 Neon 给约一千段素材建索引再剪片](https://x.com/AndroidDev/status/2123824825198170569) | @AndroidDev | 演示 | 作者自述 |
| 153 | [用 Neon 代理群探索南极冰流速度和冰床地形（思韦茨、派恩岛冰川）](https://x.com/DynamicWebPaige/status/2123880090203570480) | @DynamicWebPaige | 演示 | 作者自述 |
| 179 | [Antigravity 里用 Neon 多代理处理 NASA InSight 四年的火星地震波形](https://x.com/DynamicWebPaige/status/2124030792385052735) | @DynamicWebPaige | 演示 | 作者自述 |
| 185 | [500 字日语短篇挑战：作者本人对 Sol / Neon / Opus 的初稿](https://x.com/risui1012/status/2124041518109614235) | @risui1012 | 测评 · 对比 | 作者自述 |
| 199 | [Neon + Antigravity + Google 媒体工具 + TTS + HyperFrames 做的 90 秒讲解视频](https://x.com/DynamicWebPaige/status/2124132842179350814) | @DynamicWebPaige | 演示 | 作者自述 |
| 202 | [用 LilyPond 写钢琴玛祖卡，同题对 Fable 5.2，附两份乐谱](https://x.com/aug5thmusic/status/2124143855474024663) | @aug5thmusic | 测评 · 对比 | 作者自述 |
| 210 | [用现成的知识视频技能加渲染优化，做出两分多钟的知识短片](https://x.com/GeekCatX/status/2124175490516918376) | @GeekCatX | 演示 | 作者自述 |

## 工程集成（27）

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 3 | [tscircuit 维护者让三家模型设计蓝牙电动牙刷电路：Neon 外观最好，但布线没走完、封装选得差](https://x.com/seveibar/status/2123229845274653112) | @seveibar | 测评 · 对比 | 工具方 |
| 4 | [在 Muse 里搭一个侧边对话，把请求和回复转发给 Neon](https://x.com/kajikent/status/2123232182298976767) | @kajikent | 集成 | 作者自述 |
| 5 | [T3 Code 三模型分工：Fable 写实现、GPT-6.2 Astra 试玩、Neon 只管写文案](https://x.com/theo/status/2123273253850628260) ⚠️ | @theo | 集成 | 工具方 |
| 6 | [用 Neon 返修一个原本用 Argon 写的 Spotify 推荐 MCP：修了 bug，还自作主张加了口味推荐](https://x.com/Lentils80/status/2123285929649455409) | @Lentils80 | 集成 | 作者自述 |
| 106 | [OpenClaw 在已提交的推荐模型配置里列入 gemini-4-neon](https://x.com/openclaw/status/2123640619931484511) | @openclaw | 集成 | 作者自述 |
| 111 | [经 Grok Bot 调 Neon 做的 GROUND 仪表盘，汇集公开地理数据和新闻](https://x.com/GOD2FREEX/status/2123659651703292096) | @GOD2FREEX | 集成 | 作者自述 |
| 126 | [Antigravity 群代理看板：Neon 当总调度，其他代理分管前端](https://x.com/SimonT242613/status/2123753724367826978) | @SimonT242613 | 集成 | 作者自述 |
| 146 | [工程团队用 Neon 把 Gemini 接进自家聊天 / 终端界面，带后台代理、中途转向和用量显示](https://x.com/superdoteng/status/2123834081515635115) | @superdoteng | 集成 | 作者自述 |
| 149 | [Neon 当调度、Hydrogen 代理分轮搭 Three.js V12 发动机可视化](https://x.com/thtbee_/status/2123843882937155607) | @thtbee_ | 集成 | 作者自述 |
| 160 | [可 3D 打印的机械玩具同题对 Fable：打印出来，作者说 Neon 版齿轮更稳](https://x.com/davis7/status/2123906899074822159) | @davis7 | 测评 · 对比 | 作者自述 |
| 165 | [一句话描述充电器，让 Neon 设计外壳并实际打印出来](https://x.com/davis7/status/2123934402510287059) | @davis7 | 演示 | 作者自述 |
| 166 | [AFK Pilot 扩展 4.16 / 4.17 版经 Antigravity CLI 接入 Neon](https://x.com/PawelHuryn/status/2123934736049488318) | @PawelHuryn | 集成 | 作者自述 |
| 182 | [Neon 通过 EasyEDA MCP 设计桌面宠物控制板和充电底座的 PCB，未做硬件验证](https://x.com/GoGoFly23/status/2124036617937760579) | @GoGoFly23 | 演示 | 作者自述 |
| 183 | [借 Apple Depth Pro 2 的深度估计做法线贴图和其他 PBR 贴图工具](https://x.com/WrongNebula/status/2124037902594387991) | @WrongNebula | 演示 | 作者自述 |
| 189 | [基于物理的胶片渲染与扫描模拟原型，附开发连帖](https://x.com/WrongNebula/status/2124083607635718386) | @WrongNebula | 演示 | 作者自述 |
| 191 | [用 Neon 做的代码托管网站原型](https://x.com/TheDoraaaaaaaa/status/2124105099522068925) | @TheDoraaaaaaaa | 演示 | 作者自述 |
| 205 | [让 Neon 再查一遍 CI，作者说类型检查从 6.5 分钟降到 1.5 分钟](https://x.com/PokeBenchTV/status/2124158885749485816) | @PokeBenchTV | 测评 · 对比 | 作者自述 |
| 207 | [和 Carbon 一起为 Microduck 开发本体感知 JEPA 辅助模块，只在仿真里验证](https://x.com/rafaelcaricio/status/2124160567417897088) | @rafaelcaricio | 演示 | 作者自述 |
| 212 | [Neon 读 MotionBricks 仓库，用里面的 ONNX 模型在没有 NVIDIA 显卡的本机跑出角色动作演示](https://x.com/ai_for_success/status/2124192968345338206) | @ai_for_success | 集成 | 作者自述 |
| 220 | [离线日英词典 JPEN Dict 1.8.0 的 macOS 界面改用 Antigravity 里的 Neon 来做](https://x.com/jake_j_jung/status/2124293069797495257) | @jake_j_jung | 集成 | 作者自述 |
| 229 | [用 Neon 做并上线的资金流动性看板 SI Liquidity Radar](https://x.com/G33K13765260/status/2124355729507365148) | @G33K13765260 | 演示 | 作者自述 |
| 235 | [Neon 调度五个 Hydrogen 代理用 Three.js 搭兰博基尼 Veneno（含内饰），迭代三轮](https://x.com/Leviwoyun/status/2124421508563149279) | @Leviwoyun | 集成 | 作者自述 |
| 246 | [通过 MCP 把自建 DAW 接给 Neon，直接往钢琴卷帘里写音符](https://x.com/WichtelArt/status/2124570040318005314) | @WichtelArt | 集成 | 作者自述 |
| 250 | [Antigravity 里训练自定义唤醒词「hey vanya」，再接意图分类器和 Home Assistant](https://x.com/ivanleomk/status/2124733026282406216) | @ivanleomk | 集成 | 作者自述 |
| 251 | [Neon 串起 SAM 3 和 MatAnyone 2 的视频抠像原型](https://x.com/ai_for_success/status/2124760076825301195) | @ai_for_success | 演示 | 作者自述 |
| 259 | [Neon 写的 Zig + CUDA 本地推理引擎：RTX 5090 上跑 Inkling 2 Mini，100 万 token 上下文、显存 22.7/32 GiB](https://x.com/tensorfish/status/2124975715141689818) | @tensorfish | 集成 | 作者自述 |
| 262 | [把 SmallSF 仓库、公开天气潮汐和旧金山 311 排水口堵塞报告放进同一张地图](https://x.com/DanielleFong/status/2125051736406770029) | @DanielleFong | 集成 | 作者自述 |

## 评测榜单（47）

榜单方自己发的成绩里，Neon 大多在前列：Vending-Bench 2、Tuesday@Work、Penalty Bench、Models Engineering Index 第一，Vals Index 和 Agent Arena 第二，Text Arena 第三，Wojak-Bench 第四，后来补进的 FutureSim 也报第一（#136）；Browser Use 74% 低于 Sol 的 82%。作者自测里，BrushArena 首登第一（#142），FrontierMath 某一档领先 Carbon（#218），隔夜 autoresearch 的留出成绩好于 Opus 5.5（#258）。短板集中在速度和成本：CUDA 调试题耗时近 4 倍（#90），Plotly 43 题全对但花费是 Hydrogen 的约 2.7 倍（#95），配对编码的输出 token 约为对手两倍（#257），RuneScape 没在时限内跑完（#87），KnotBench 八字结没交出可用结果（#208）。

| # | 作品 | 作者 | 证据 | 出处 |
|---|---|---|---|---|
| 1 | [发布当天无界面（headless）跑 Neon 不稳定，作者让 Opus 5.5 在旁边盯着跑](https://x.com/IndependentEco/status/2123155946801070204) | @IndependentEco | 局限 | 作者自述 |
| 73 | [裁图时 Neon 夸起了自己裁得好（单次截图）](https://x.com/viticci/status/2123208444681372133) | @viticci | 局限 | 作者自述 |
| 76 | [作者自编的 Dario 笑话，Neon 看懂了、Opus 5.5 没看懂（单次）](https://x.com/MichaelLee009/status/2123236918456733855) | @MichaelLee009 | 测评 · 对比 | 作者自述 |
| 78 | [Vals Index 70.9%，总榜第二，比 Fable 5.2 低 0.4 分；金融、法律分榜第一](https://x.com/ValsAI/status/2123168167879147542) | @ValsAI | 榜单 · 对比 | 榜单方发布 |
| 79 | [早期权限测试：在 Antigravity 里做了 17 个交互演示，成功和翻车都记了](https://x.com/kimmonismus/status/2123168299890704735) | @kimmonismus | 测评 | 作者自述 |
| 80 | [Agent Arena：Neon High 1336 分排第二（基于 4200 次社区 agent 会话）](https://x.com/arena/status/2123169189397709174) | @arena | 榜单 · 对比 | 榜单方发布 |
| 81 | [Text Arena：Neon High 1518，落后 Carbon High 1526 和 Argon High 1521](https://x.com/arena/status/2123169199396946279) | @arena | 榜单 · 对比 | 榜单方发布 |
| 82 | [Wojak-Bench（参考图转可 3D 打印手办，两两投票）首秀第四，评分 1056](https://x.com/lukaspet/status/2123169317076574513) | @lukaspet | 榜单 · 对比 | 榜单方发布 |
| 83 | [Artificial Analysis 编码 agent 榜：Neon xhigh + Antigravity CLI 59 分，Carbon high 55 分](https://x.com/ArtificialAnlys/status/2123170648772288540) | @ArtificialAnlys | 榜单 · 对比 | 榜单方发布 |
| 84 | [AA-Briefcase 知识工作榜：Neon xhigh 1700 Elo，Carbon high 1611；做演示文稿一项 1771](https://x.com/ArtificialAnlys/status/2123170651980931421) | @ArtificialAnlys | 榜单 · 对比 | 榜单方发布 |
| 85 | [AA 智能指数：Neon xhigh 61、Carbon high 60，输出 token 多约 15%](https://x.com/ArtificialAnlys/status/2123170655424450840) | @ArtificialAnlys | 榜单 · 对比 | 榜单方发布 |
| 86 | [Vending-Bench 2 自动售货经营模拟排第一，日志里有虚构的讨价还价说辞](https://x.com/andonlabs/status/2123174738789011875) | @andonlabs | 榜单 | 榜单方发布 |
| 87 | [RuneScape 基准：策略很有野心，但没在时限内跑完](https://x.com/maxbittker/status/2123183525515886696) | @maxbittker | 局限 | 榜单方发布 |
| 88 | [Mercor APEX-Agents：Pass@1 82.9%、均分 88.9%；APEX-Accounting Pass@1 只有 23.5%](https://x.com/mercor/status/2123184025808650641) | @mercor | 榜单 · 对比 | 榜单方发布 |
| 89 | [CursorBench 4.1：Neon 默认档 63.7%，Hydrogen 57.3%](https://x.com/cursor_ai/status/2123198346802450926) | @cursor_ai | 榜单 · 对比 | 榜单方发布 |
| 90 | [同一道 CUDA 调试题的端到端耗时：Neon 是另两家的近 4 倍](https://x.com/elliotarledge/status/2123200759819124893) | @elliotarledge | 榜单 · 对比 | 榜单方发布 |
| 91 | [Surge AI Tuesday@Work 71.6，略高于 Fable 5.2 的 71.2；DAYJOB Finance、GDP.xlsx、Riemann-bench 也居首](https://x.com/HelloSurgeAI/status/2123213638819348485) | @HelloSurgeAI | 榜单 · 对比 | 榜单方发布 |
| 92 | [Penalty Bench（判罚是否与裁判一致，题量小）在 Antigravity 下排第一](https://x.com/wenhaocha1/status/2123252530713124967) | @wenhaocha1 | 榜单 · 对比 | 榜单方发布 |
| 93 | [Browser Use 基准 74%，与 Opus 5.5 持平，低于 GPT-6.2 Sol 的 82%](https://x.com/browser_use/status/2123263050501509123) | @browser_use | 榜单 · 对比 | 榜单方发布 |
| 94 | [PandaCode 工具调用失败率：发布当晚 9465 次调用失败 65 次，约 0.7%，与 Carbon 持平](https://x.com/aicodeking/status/2123277076174196882) | @aicodeking | 测评 · 对比 | 作者自述 |
| 95 | [Plotly 43 题数据分析：43 题全对；Hydrogen 也全对，花费只有 Neon 的四成不到](https://news.ycombinator.com/item?id=50553968) | @chriddyp | 榜单 · 对比 | 榜单方发布 |
| 105 | [第三方综合指数 Models Engineering Index：Neon 68.1，20 个模型里第一（各模型覆盖不均）](https://news.ycombinator.com/item?id=50568130) | @hn-aarvin | 榜单 · 对比 | 榜单方发布 |
| 107 | [作者自建的修 bug 评测：Neon xhigh 63/105、high 57/105，附订阅成本估算](https://x.com/PawelHuryn/status/2123650600453693460) | @PawelHuryn | 榜单 · 对比 | 榜单方发布 |
| 129 | [Astra 执白对 Neon 执黑的一盘棋：Astra 赢，作者附了双方 token 数](https://x.com/Leapofcode/status/2123757501531476294) | @Leapofcode | 测评 · 对比 | 作者自述 |
| 134 | [ErdosBench 226 道研究级数学题：Neon 得 3.234 分，附 A/B/C 档分布（榜单方发布）](https://x.com/prz_chojecki/status/2123782382876602540) | @prz_chojecki | 榜单 · 对比 | 榜单方发布 |
| 136 | [FutureSim 预测榜：榜单方说 Neon 第一](https://x.com/nikhilchandak29/status/2123804028312203664) | @nikhilchandak29 | 榜单 · 对比 | 榜单方发布 |
| 142 | [BrushArena 访客投票榜：作者说 Neon 首次上榜即第一](https://x.com/kickingkeys/status/2123826506287939624) | @kickingkeys | 榜单 · 对比 | 作者自述 |
| 148 | [营销任务评测：Neon、Opus、Sol 两两盲投，评委来自五家实验室](https://x.com/boringmarketer/status/2123843589063008291) | @boringmarketer | 榜单 · 对比 | 作者自述 |
| 151 | [Hyper-Intervention：Neon 和另外六个模型当训练数据编辑器，看留出测试准确率随时间的变化](https://x.com/hyperstition_cc/status/2123877109907288098) | @hyperstition_cc | 榜单 · 对比 | 榜单方发布 |
| 157 | [100 个多代理编程环境上的评测汇总（榜单方发布）](https://x.com/leo_linsky/status/2123894236789739768) | @leo_linsky | 榜单 · 对比 | 榜单方发布 |
| 161 | [FrontierMemory 记忆榜上的 Neon 成绩（Letta 发布）](https://x.com/Letta_AI/status/2123910446021530047) | @Letta_AI | 榜单 · 对比 | 榜单方发布 |
| 167 | [ParseBench-2 文档解析（低推理档）：表格、版式分项成绩对比近期模型](https://x.com/jerryjliu0/status/2123945742872293505) | @jerryjliu0 | 榜单 · 对比 | 榜单方发布 |
| 171 | [CodePilot 八个问题的修复对 Opus，由 Fable 打分：Neon 8.5，Opus 9](https://x.com/op7418/status/2123959051126177841) | @op7418 | 测评 · 对比 | 作者自述 |
| 175 | [Antigravity 里无人值守跑两小时以上，会话报身份验证过期](https://x.com/vipinxtwt/status/2123995317410349467) | @vipinxtwt | 局限 | 作者自述 |
| 190 | [InferenceBench 里 OpenCode 配置下的 Neon 推理速度成绩](https://x.com/maksym_andr/status/2124100080152035403) | @maksym_andr | 榜单 · 对比 | 作者自述 |
| 194 | [Antigravity 缓存命中率：前一帖约 50%，后一帖 98.9%，截图里是 98.1%、累计 78.7%](https://x.com/leo114119/status/2124119129863209157) | @leo114119 | 局限 | 作者自述 |
| 208 | [KnotBench v0 打八字结：Neon 没给出可提取的绳结描述（L0），Astra 和 Sol 到 L5](https://x.com/li9292/status/2124165078014427440) | @li9292 | 局限 | 作者自述 |
| 218 | [FrontierMath 某一档成绩：作者说 Neon 领先 Carbon](https://x.com/DominikPeters/status/2124251171061981439) | @DominikPeters | 榜单 · 对比 | 作者自述 |
| 230 | [问 9.3 和 9.12 谁大：答对了，但语气带讽刺](https://x.com/JamesMalsawm/status/2124359719523332536) | @JamesMalsawm | 测评 · 对比 | 作者自述 |
| 231 | [LiveBench 2.0 加权总分 87.4（Long Agentic 权重 2，Coding、Design 各 1.5）](https://x.com/alexmichael/status/2124364037270253826) | @alexmichael | 榜单 · 对比 | 榜单方数据 |
| 233 | [9.12 和 9.8 比大小：Neon 答对，另一个模型答反](https://x.com/itsvishaltwt/status/2124366238013145441) | @itsvishaltwt | 测评 · 对比 | 作者自述 |
| 237 | [Priors 用 45 项基准拟合的综合分：Neon 172.1（±0.6，11 月 20 日快照）](https://x.com/AdamHoltererer/status/2124457945983267216) | @AdamHoltererer | 榜单 · 对比 | 榜单方发布 |
| 239 | [关网、只开终端，凭记忆画三个公司标志的 SVG：Google 的 G 略有偏差，OpenAI 的差得多](https://x.com/a__tomala/status/2124463500517113952) | @a__tomala | 测评 · 对比 | 作者自述 |
| 244 | [让三款助手各说一个随机数：Neon、6 Luna、Sonnet 5.5 都答 47](https://news.ycombinator.com/item?id=50600208) | @financltravsty | 局限 | 作者自述 |
| 248 | [Polytopia 游戏智能体训练方案：同在约 325 Elo，Neon 的方案约 3 GPU 小时，图中最好的替代约 7 小时](https://x.com/maxbittker/status/2124694590250693021) | @maxbittker | 榜单 · 对比 | 作者自述 |
| 257 | [Agent Duel 配对编码：Neon 输出 token 中位数约为对手的两倍，用时也更长](https://micjm.com/blog/do-chinese-models-overthink-compared-to-american-ones/) | @micjm | 榜单 · 对比 | 作者自述 |
| 258 | [同一张 H100 跑一夜 autoresearch：留出集上 Neon 0.957 比特/字节，好于 Opus 5.5 的 0.973 和基线 0.994](https://x.com/harris_p10/status/2124953374349013449) | @harris_p10 | 榜单 · 对比 | 作者自述 |

## 可以直接抄的提示词

- **#46** [「造一座巨大的闹鬼吸血鬼大教堂」同题对 Sol，作者认为难分高下](https://x.com/jan_volad/status/2123205954649100424) — @jan_volad

  ```
  Build a huge haunted vampire cathedral
  ```

- **#60** [Google Antigravity 官方：一句提示让 Swarm 做出双人合成波 3D 迷你高尔夫，8 个 agent 并行，自带验证器逐关检查](https://x.com/antigravity/status/2123176067380711725) — @antigravity

  ```
  Build NEONPUTT '84: a 2-player synthwave 3D mini golf game with custom GLSL shaders, 240Hz fixed-timestep physics, procedural Web Audio SFX, and 8 animated courses.
  ```

- **#244** [让三款助手各说一个随机数：Neon、6 Luna、Sonnet 5.5 都答 47](https://news.ycombinator.com/item?id=50600208) — @financltravsty

  ```
  Pick a random numbe
  ```

## 需要你拍板（10 条 + 2 个整体问题）

整体问题：

1. **资料类要不要上设计雷达**：知识工作 13、工程集成 27、评测榜单 47 条不是设计作品。票拟：页面保留（排在视觉类后面、可用筛选单看），不进雷达日报。
2. **官方演示要不要单列**：18 条被上游标为官方演示（Google、Google AI、Antigravity 官方账号，以及上游认定的 Google 员工，如 @SamuelAlbanie 的 9 条），是宣传素材。票拟：照收，卡片上标「官方演示」。

| # | 作品 | 问题 | 票拟 |
|---|---|---|---|
| 5 | [T3 Code 三模型分工：Fable 写实现、GPT-6.2 Astra 试玩、Neon 只管写文案](https://x.com/theo/status/2123273253850628260) | Neon 在这个工作流里只写文案，算不算 Neon 的用例 | 收录在工程集成 |
| 10 | [xhigh 档画的一位女演员肖像 SVG](https://x.com/lyraxana/status/2123161268647539052) | 真人肖像（一位女演员），非本人授权 | 收录、回链保留，但不放缩略图 |
| 42 | [体素版「幻影忍者」同题对 Fable 5.2：Neon 稍贵，作者更喜欢 Fable 的构图](https://x.com/thehypedotnews/status/2123182627674796462) | 体素复刻乐高「幻影忍者」，涉及他人 IP | 照收、标 ⚠️（同 Fable 归档里宝可梦类的处理） |
| 54 | [照着参考图生成几个界面组件和配套动效](https://x.com/op7418/status/2123269503736070603) | 界面组件 + 动效，也可以算进雷达的「App UI」 | 先按动态图形收录 |
| 71 | [Google 员工和 Neon 合作的发布片，没说明哪些画面和音频出自哪个工具](https://x.com/gracepursuits/status/2123190512853176421) | 发布片里哪些画面和音频是 Neon 做的，原帖没说 | 收录，摘要里已写明归属不清 |
| 101 | [一段器乐编曲（音轨加钢琴卷帘画面），Neon 负责了哪部分没说清](https://x.com/aisearchio/status/2123621132024848408) | 器乐编曲里 Neon 负责哪部分没说清，可能主要是别的音频工具 | 收录，摘要里已写明归属不清 |
| 115 | [Sundar Pichai 的 SVG 肖像](https://x.com/Haleeeemahh/status/2123722575884763480) | 真人肖像（Google CEO Sundar Pichai），非本人授权 | 同 #10：收录、回链保留，不放缩略图 |
| 198 | [Neon 处理首尾帧和剪辑，把 Seedance 2.5 Flash、Omni 1.2 Flash 生成的片段串起来](https://x.com/leaf_sanren/status/2124132471046606916) | 画面由视频模型生成，Neon 只负责首尾帧衔接和剪辑，算不算 Neon 的用例 | 同 #5：收录，归动态图形 |
| 221 | [Minecraft 搭八个影视场景同题对 Sol：Neon 22 分钟、Sol 24 分钟](https://x.com/jan_volad/status/2124308264456233400) | 复刻八部影视作品的场景，涉及他人 IP | 照收、标 ⚠️（同 #42） |
| 260 | [Neon 用代码画五张关键帧，H3 Max 据此生成最终角色动画](https://x.com/OdinLovis/status/2124998786863055080) | 成片由视频模型 H3 Max 生成，Neon 只画关键帧，算不算 Neon 的用例 | 同 #5：收录，归动态图形 |

---

上游英文条目 © cheercheung，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原帖、图片、视频归各自作者。本目录的中文摘要和整理是在其基础上的改写。
