---
name: h3-comfyui-director
description: 创作或修订 MiniMax H3 短剧、产品宣传剧本和 ComfyUI 双语分镜。适用于黄金三秒开场、冲突升级、高潮和段尾钩子设计，以及分组 Markdown、参考图挂载、音画提示词、剪辑时长和工作台导入，也支持纯文本和首尾帧模式。
---

# H3 导演台分镜

把剧本交给本技能，即可按目标入口输出分镜。下文内置导演台规范、H3 提示词工作流以及两份完整英文模式指南。所有编写规则和示例都在本页。需要实际使用的剧本、人物图和设备图由当前项目提供。

## 黄金三秒开场

从创意起稿时即使用本技能。只要剧本时，把钩子落进第一场；需要导演台分镜时，把同一个钩子落实在成片剪辑表、第一组英文画面与声音、紧随其后的中文对照中。

开场直接给出核心冲突、紧迫处境、预期反转或一个具体悬念。成片 0–3 秒内，观众应能从动作、声音或首句对白看懂哪件事突然变了。若用对白或旁白开场，第一句就把冲突或疑问抛出。空景、片名、品牌介绍、人物背景移到钩子成立后。首镜写清谁正在做什么、什么打断了他，以及观众此刻想追问什么。

产品题材从目标观众熟悉的处境入戏。让一项真实功能提供推动决策的信息，把功能写成人物收到什么、因此采取什么动作、结果怎样得到验证。产品名可以随真实界面或道具自然出现，具体型号、能力与参数以该产品资料为依据。

交稿时单看前三秒，检查能否跟上人物并产生一个具体疑问。产品题材再检查观众能否从实际操作和结果看懂哪项功能改变了人物的做法。保留对白和反应所需的实际时间。

按**成片时间**找到首个动作、打破预期的瞬间和第一次功能揭晓的位置。遮住第 3 秒之后的内容，观众应能说出「刚才发生了什么，为什么值得往下看」。再放到揭晓处，应能从一次具体操作或结果看懂原因。若钩子到第 3 秒仍需片头或旁白解释，把能建立疑问的动作前移，并重新核对台词时长。例：值班员拿起尚未拨号的听筒，门口维修员已说出站名；第 3 秒切到他手机上先到的故障推送。

## 短剧的冲突、高潮和段尾钩子

- 起稿先定主角这次非要办成的事、阻力、拖延或选错的后果，以及最终凭什么扭转局面。让主角用具体判断和动作推动结果。对立角色用立场、目标和行为写出区别。道具和伏笔须在后面有用，砍掉无法改变局势、关系或情绪的支线和长解释。对白用短句，长度按实际表演核算。
- 逐段检查局势有没有变化。以 8 秒左右一组为例，每 1–2 组至少让观众得到一个推进或兑现，如发现新证据、选项被堵住、计划奏效、人物态度改变。前一段的结果应给下一段留下具体问题。较大的反转用前面埋过的线索触发，让原先可行的做法失效或改变人物的选择。安静的反应也可以推进关系、显露代价或承接伏笔。
- 主高潮设成一场能拍出来的戏。把压力推到最高，让主角在两个有后果的选项之间作决定，拍出动作和可观察的结果。尽量让压力、决策和后果出现在同一场或相邻镜头，通过表演、道具、可见状态或现场声证实。水利灾情可以用现场险情与系统信息冲突逼出决定，家庭题材可以用关系险些失去时的一次回应完成反转。产品功能按资料写，由人物作判断和执行。
- 每个叙事段末给观众一个下一段会跟进的问题，可用行动未落地、新信息、预期落空或未说完的回应。单集结尾兑现开场的问题，并用人物反应、道具或一句话收住情绪。连载在本集兑现之后可留下一集的具体疑问。冲突通过后果、误会和选择呈现，遵守本项目的内容限制，使用原创或已授权的改编素材。
- 用户要求交付网文改编章节时，按本次约定执行单章 800–1000 字、约每 80 字一个小兑现、约每 200 字一个大兑现及段尾留钩。H3 视频剧本按秒数与可拍事件验收，节奏和篇幅随题材及时长调整。
- 交稿前独立检查三处，记录 `0–3 秒的具体钩子`、`主高潮的组号或时间及压力→选择→行动→结果`、`各段尾问题和兑现位置`，并说清结尾兑现的内容。有缺项先在剧本里补齐，再写分镜。转分镜时，把同一组事件及出场顺序落实到剪辑表、英文生成提示词和中文对照。对白仍按 H3 音画要求写入对应字段。

## 选择交付方式

- 使用自动化工作台时，先确认参考素材及其用途。走下文的 Ref2VA 六字段与中文组标题格式。六个字段名独占一行；附录 B 示例中的字段冒号在工作台导入稿中省略。对照、剪辑点及后期屏幕文字放在英文围栏之外。
- 手动投喂时按输入选择模式。纯文本与首尾帧用附录 A；需要用素材锁定人物、场景或声音时用附录 B。仅有素材名称时注明待挂，未提供任何参考且希望直接生成时走 T2VA。
- 分镜时长跟随本次剧本。下文的 24 fps、帧网格、模板名和 Markdown 解析方式来自这套优化版工作流。换工作流时按目标入口核对。生成时长和成片时长分别计数。
- 屏幕、设备、人物或声音出错时，先定位实际发生问题的镜头、时刻和可见动作。台式工作站用鼠标操作时，右手移动实体鼠标使单一指针停稳，食指按下并松开左键后才反馈。需要拆镜时依次取纯屏就位、手与鼠标按键、同机位纯屏反馈。只有剧本指定触摸屏时才安排触屏。
- 下文的成片抽查适用于已生成视频；只交写作稿时，核对格式、旁白与对白来源、图槽、帧数和剪辑接点即可。是否提交渲染由当前任务决定。

## 项目落盘

- 新项目先审剧本，再建项目。先在对话中给出剧情或剧本供用户审阅，有修改就继续改稿。用户确认剧本并要求制作后，再处理项目目录和生成范围。已提前给出的路径留到建项时使用。
- 到建项阶段，若用户尚未指定位置，按产品、家庭等类别读取本技能 `.local/project-roots.json` 中的 `project_roots`，查看同级项目并给出完整建议路径。用户确认目录后再创建文件夹，按约定范围写入剧本、分镜或素材。
- 用户这次已明确项目路径，或指定了父目录、要求按固定目录新建时，沿用其选择。一部剧本一个文件夹。产品类未指定子目录的新项目统一使用阿拉伯数字编号，例如 `5` 后创建 `6`，不加前缀或补零。核对父目录的现有编号后从最大已用编号顺延。历史中文编号按对应数值计入，写入前检查目标编号没有重复。其他类别沿用该父目录现有的命名方式。修订已确认的项目沿用该项目目录，用户最新指定的位置优先。
- 目录与生成范围分别尊重本次要求。「只写剧本」只交付剧本；需要确认生成范围时可与目录合并为一次提问。
- 新交付的 Markdown 文件统一用「已确认片名_文件类型.md」命名。剧本、分镜、素材提示词分别为 `片名_剧本.md`、`片名_分镜.md`、`片名_提示词.md`，例如 `先别拆箱_分镜.md`。取剧本标题里确认的片名，去掉书名号，文件名含系统禁用字符时替换为下划线。同一项目的三个文件使用同一个片名前缀。
- 视频目录沿用相同片名前缀，分别命名为 `片名_片段/` 与 `片名_成品/`。建立正式项目时同时创建两个目录，即使这次还未生成视频。参考图目录固定叫 `素材/`。
- 整套新项目使用以下目录。工作台选 `片名_分镜.md` 导入，素材库指向 `素材`。修订已导入的项目时，先定位当前使用的分镜文件；用户要求重命名时，同步更新文件间链接与工作台使用的分镜路径。新图、导入稿和已生成的视频各按当前任务范围交付。

```text
项目目录/
├── 片名_剧本.md
├── 片名_分镜.md
├── 片名_提示词.md
├── 素材/
│   ├── 人物/
│   ├── 场景/
│   └── 道具/
├── 片名_片段/
└── 片名_成品/
```

- 列出每组需要的角色、场景和道具。核对用户指定可沿用的素材及其服装、光线、背景和道具连续性，生成缺失的参考图，再把成品保存到对应分类。挂图名称使用实际文件名的主干，`片名_提示词.md` 记录资产用途、出图提示词与素材相对路径。镜头只挂会用到的图。
- 用户要求生成或归档视频时，按分镜顺序把工作台为各组记录的最终可用视频保存到 `片名_片段/`，例如 `01.mp4`、`02.mp4`。一组若由导演台一次生成并导出成一个视频，就归档这一个文件。以工作台对当前项目记录的最终输出为准，等重跑和质检完成后再选定版本。预览、精修前文件和被淘汰的重跑版本各保留在生成端。
- 生成后检查项目的 `片名_片段/` 是否已有本次最终输出。有的平台先写入 ComfyUI 自己的输出目录，此时按项目任务记录的组号、子目录与文件名，将原视频逐组复制到 `片名_片段/`。复核文件可读、组数、顺序和音视频轨道。已有同名同内容时复用，同名内容不同则保留旧版本并为新文件加版本号。交付时区分已生成并归档的组与尚未生成或仍待质检的组。
- 用户要求合成、剪辑导出或归档整片时，将验收后的整片放入 `片名_成品/`。只完成剧本、分镜或逐组生成时，成品目录可以留空。修订历史项目并应用户要求统一目录名时，按同一片名迁移已有片段和成品，并检查有关文件路径。
- 交付前核对 Markdown 组数、帧数、剪辑时长和各槽文件，能访问目标工作台解析器时离线验证。缺图时指出缺失的文件和组号。实际提交视频生成按用户本次要求执行。

## DeepSeek 交接

仅在用户要求把 H3 剧本、分镜、参考图或相关修订交给 DeepSeek 时，读取 [AI 自动化剧本规范](references/ai自动化剧本规范.md)。派发时提供该参考文件的实际绝对路径、已确认剧本或现稿、项目路径及本次交付范围。跟进到返回实际文件，按交接规范验收制作结果。其他常规创作沿用本技能正文。

# MiniMax H3 导演台 · ComfyUI 分镜总控指令

**V1.9｜2026-11-27｜剧本转分镜、英文投喂与中文对照**

## 一、接到剧本后怎么做

调用本技能并提供剧本。先读完整剧本，登记故事时段、人物与说话者、服装、场景、道具状态、台词原文、动作结果、参考素材和交付时长，再按场景与剧情节拍拆组。用户已完成的镜头以实际导出为准，续拍时从第一条未完成的镜头接起，给出新旧组号对应关系。

保持原剧本的剧情、人物关系、动作因果和台词。剧本只给出成片目标时，可按素材生成时长另列剪辑保留区间。用户没指定总时长但剧本有完整时间表时，按剧本时间表执行。确实缺少成片目标时先按剧情自然估时并明确是暂定值；只有成片时长会实质影响任务且无法推断时再询问。用户提供素材名称但未给实际文件时，可先交付按名称绑定的分镜，标明待挂素材。用户整个项目未提供参考素材且希望直接生成时，使用 T2VA。

分镜交付为一个 Markdown 文件。每组先给**可投喂的英文提示词**，紧接着给**中文对照**。对白、歌词和经授权的画内原文保留原语言。另附剪辑表和逐组挂图。调度备注、后期录音、业务数据及中文翻译均在英文提示词代码块之外。

## 二、选模式与遵循格式

以本文内置的附录 A、B 为字段、标记和对齐语法的依据。本文件补充的是镜头写法、ComfyUI 挂载、故障规避和交付排版。

| 模式 | 何时选 | 英文投喂字段 |
| --- | --- | --- |
| T2VA | 纯文本生成 | `integrated_multimodal_description` → `overall_soundscape` → `non_diegetic_music` |
| I2VA | 图片是实际首帧 | 指南的首帧对齐句 → 上述三字段 |
| FL2VA | 明确首帧与尾帧 | 指南的首尾帧对齐句 → 上述三字段 |
| L2VA | 图片是实际尾帧 | 指南的尾帧对齐句 → 上述三字段 |
| Ref2VA | 用图、视频或音频锁外观、动作、空间、音色或剪辑关系 | `subject_definitions` → `summary` → `retention_analysis` → `detailed_description` → `overall_soundscape` → `non_diegetic_music` |

T2VA 没有图像对齐句。首尾帧模式从实际帧对应的构图和状态出发，对齐句和末镜时间按 Appendix A 的原格式填写。Ref2VA 用 Appendix B 的六段结构，`retention_analysis` 使用指南里的英文值，如 `partially_preserved`。画内参考对象需要复用时，用 `<Subject N>` 绑定实际 `<Picture N>`。需要复制构图或关键帧时，直接标明哪张图对应哪一镜、哪一帧。

组内从零开始。`[Shot 1]` 是起始镜，标签后直接描述开场。后续硬切用 `[Shot N] At MM:SS.mmm, …`。镜内动作或发声可写局部时间。镜头时间只用于导演调度。若钟点应在画面上可读，在剪辑表单独注明后期 OSD。

官网云 API 支持 4–15 秒整数，本机 ComfyUI 导演台与自动化入口的实际时长另见下节。云端 API 字段与素材限制以官网为准。 [MiniMax 官方视频生成指南](https://platform.minimax.io/docs/guides/video-generation) · [MiniMax H3 发布页](https://www.minimax.io/blog/minimax-h3)

## 三、ComfyUI 时长与分组

- 以实际交付为准，优先在语义完整的台词、动作落点、机位切换或换人处拆组。单组优先一个连续镜头。连贯短动作可以同镜分拍；确有叙事价值的切镜可用 H3 的 `[Shot N]`。每组时长应覆盖所有动作与对白，最后留出短暂收势。
- 本机 `optimized_base` 是保留 H3 音画生成的一采模板。全片批跑或长段优先用它验证。当前项目要求“每段小于 10 秒”时，以 **24 fps 下最多 226 帧，约 9.417 秒**执行。本机帧网格是 `17k+5`，常用帧数为 107、124、141、158、175、192、209、226，对应约 4.458、5.167、5.875、6.583、7.292、8.000、8.708、9.417 秒。按实际帧数校验，手填 10 秒可能向上对齐。正式云 API 用合法整数，如严格小于 10 秒则最多 9 秒。
- 生成素材总时长按帧累计。组标题使用累计边界及其差值，保留三位小数；组内英语描述以本组相对时间为准。成片另列实际截取区间，剪辑接缝和撞音不占重复时长。
- 本机曾在 345 帧的一采成功后，于二次放大和精修时显存不足并导致进程退出。长段加重显存压力。遇到 OOM 应核对日志中的阶段、输入输出尺寸、帧数、二采和人脸精修开关。先验证仅一采与单组导出。107 帧只是旧项目的一种短样本设置，时长本身不能保证静音。
- 自动化工作台当前的 `h3_markdown` 入口接收 Ref2VA 六字段，每组一个 `text` 代码块，中文组号一到九十九。T2VA 与首尾帧三字段版交付为导演台手动粘贴稿，除非目标导入器另有对应支持。改稿后，已导入的项目需重新导入或替换对应提示词，已有排队任务不会读取新文件。

## 四、画面、人物和连续性

1. **先写开场画面，再写动作路径和结束状态。** 明确谁从画面哪一侧、哪个空间锚点开始，朝哪里走，经过什么，最后停在哪。每个镜头有新动作、新反应或新信息。以可见动作表现情绪，如目光锁定屏幕、手停在鼠标上。
2. **人物和参考图按出镜范围锁定。** 标注入镜者、站位、人数、每人的动作及是否留在画面。人物换镜需延续身份、发型、统一服装的颜色／款式、徽章或其他辨识物、衣物开合和干湿状态。角色或物件用稳定 `<Subject N>`；`<Picture N>` 是每组实际图槽，按当前挂载顺序重排。占位素材与实挂素材分别标清，每组只挂会起作用的资产。
3. **避免人物克隆、闯镜及返场。** 单独人物镜只指定该角色出现一次。三视图用于锁身份，注明生成画面只呈现这一个人的当前视角。单人镜优先使用干净单人参考。纯屏幕、场景空镜和设备特写只挂对应图，场景图避免带入不需要的人脸、倒影、屏内人像或群像。人物已出门的后续房间空镜，从房间空置状态开始；同一个动作只执行一次。多人必须明确各自位置及走位，群像只用于确实需要人群的镜头。
4. **机位、屏幕、出入口可见性写实。** 规定镜头在哪一侧、人物和屏幕面朝哪里。屋内撤离，先让人物出现在屋内，固定机位看着人物跨门槛到室外并继续远离。抱孩子撤离时，先把被子折回床上，再双手托抱、双脚可见，收尾复核被子留在床上。关键道具规定起始位置、接触动作、持有者和结束位置。写清一次主要运镜，人物走位和机位变化各自明确。
5. **夜景逐组写进可投喂块。** 室内允许台灯、顶灯和屏幕照亮人物，窗外与门外保持深夜；室外以局部路灯、手电和雨水反光组织明暗。带亮窗的参考图优先换夜景或清理亮窗。只有剧本规定的清晨镜头切换为灰冷的初光。昼夜、光向、视线、人物位置和道具状态随组承接。
6. **段间引导按接缝决定。** 同场同动作且确实需要承接可启用。上段有对白／广播、本段空镜或无台词，关闭「引用上段」，以免尾音带入。可改用干净尾帧做图像参考，环境音在后期对接。换场、换主体、刻意硬切默认关闭。需要同任务内的运动／声音引导时，在导演台确认两组同批及前段存在。独立提交时先核对工作台是否会使用尾帧，而非把「开」当作一定会带入完整上下文。

## 五、对白、声源与字幕

### 默认做法｜同一镜头内分行

- 在 `detailed_description` 或 `integrated_multimodal_description` 的对应 `[Shot N]` 先写画面、机位和可见动作。随后另起一行写声音、发声者、局部起止时间和原文。每句只放一次，以 `<d>[Chinese] …</d>` 之类的语言标签承载原话。角色绑定稳定的 `(S1)`、`(S2)`。Ref2VA 发言者可写 `<Subject N> (S1)`。音色、标准普通话、语速和情绪放在 `<d>` 外。
- 把你提出的模态声明写成**同一镜头里的自然语言**。例如 `The following line is audible only. The character’s natural lip motion is its only visual expression. Keep the picture free of dialogue captions and transcriptions.` 然后绑定发声者和时间。画面叙述、summary、声景总结不复述对白或歌词。只在所选主描述字段里、对应该镜头出现原文。
- 用户提出的 `=== AUDIO SECTION (NOT VISIBLE ON SCREEN) ===` 可以作为内部稿或实验对照备注。即使要测语义隔离，在官方格式交付中也将声音段落留在对应镜头的主描述字段内。整条提示词末尾新增字段或把所有台词堆到 `non_diegetic_music` 后面，会破坏目前使用的结构及发声者和时间绑定。
- 有画内说话人时锁定朝向、可见位置、自然口型和说完后的收势。旁白或人物画外音用指南的 `says in an off-screen voiceover`，对应画内人物如适用保持嘴唇闭合。本镜没有授权旁白就不新增。设备广播的声源是墙上或桌面的终端、对讲机或扬声器；人物只做相应的听觉反应。长台词按意思和自然语速拆，保留原语言。确有跨镜同一句时按技能用 `<scenetrans>` 等标记；跨独立任务优先用同一轨音频后期连续剪接。
- 普通话对白、画外应答、对讲与旁白在各自发声点标明 `standard Putonghua (Standard Mandarin), clear standard pronunciation and tones, no regional accent`。保留角色的轻声、喊话、紧张和虚弱。广播按原剧本分配语言，像《三分钟》的方言红色预警只给指定设备广播，后续转播尽量复用原录音。它不会改变其他人物的普通话设置。

### 无台词、终端播报与串音

- 空镜按镜头列出实际环境与动作声，雨声、水流、开门或鼠标点击等。无人空镜不挂角色参考；有人但无台词，写具体动作和嘴部闭合状态。空镜默认不写 `<d>`，也不在动作中提到并未实际发声的广播、谈话或旁白。
- 终端亮灯、显示器变化或人物接收信息是视觉动作。镜头只需要亮灯时，写灯闪、外壳反光和真实环境底。不要用“终端正在播报”“广播启动”代替红灯或动作说明。需要实际播报时，要么在主描述中精确绑定设备声源及 `<d>`，要么把原文和起止写进后期表。设备播报与人物对白相邻时，分清声源和结束点。
- 现有模板不用在可投喂块拼入一串“负面提示词”。简短模态说明可与正向构图并用。`no subtitles`、模态声明和默认无台词都不保证零字幕或零人声。出现问题先看已导出视频及字幕流，再对照一采和精修版本，检查参考图、画面动作和声音上下文。失效时按下面的屏幕策略调整，避免反复堆同义禁令。
- 对必须无字幕的高风险镜头，可以让画面提示词只描述开口动作，完整台词放到后期配音表。显示器和说话人也可分别生成。已有运镜、列表和表演满意的成片，优先定位字幕出现的几秒，跟踪局部补片或局部视频修复，避开口型、胸牌和显示器。有关静音模式的可用性以本机工作流为准，去掉音轨无法移除已经写入图像的字幕。

## 六、显示器、列表与字的控制

- **先决定观众必须读到什么。** 字幕是画幅上的对白转写。真实屏幕内的列表、业务数据和告警是场景内容，两者有不同的出现区域和时间。需要列表外观时，可以保留细行结构、轻微滚动或固定告警。用户在《三分钟》第 19 组实测过以下表述，保留了滚动和红色高亮，并在该次生成中控制了字幕：

  > The display screen shows a scrolling list graphic, one row lights up red.

- 列表必须可读时，可用固定列表或红色告警卡。把阅读镜头和人物发言分开，固定近正视机位、让显示器四角可见。默认在剪辑表给出精确标题、数值、单位、时段与位置，后期做屏幕跟踪。用户决定测试 H3 直出文字时，只指定实际要读的几行、限制在实体屏幕边框内、给读字时间，切到人物后不再让屏幕或文字继续占画面。抽查中文、数字和单位。静态列表与中文对白放进同一次生成仍可能烧字幕，字幕敏感时优先拆成两个独立生成组。
- **可选备注**：必须完全无可辨 UI 且列表用语持续引出额外文字时，才试把 `list / row` 进一步改成无字光条、色块、位移和亮度变化，并限制文字、数字、标签、图标。纯图形只是 A/B 对照或无字空镜的选项。保留用户偏好的监控列表质感时，优先使用上一条实测写法。
- 参考图中有字幕和角标，优先换干净素材；清理窗景、屏幕文字或人像时只改有干扰的区域。即使参考图干净，模型也可能从列表、滚动播报、引用了声源或音画同生成的语义中补出文字。字幕试跑以实际视频帧为准。

## 七、每组交付与中英对照

全片先给剪辑表。字段建议使用「组｜镜头内容｜成片时间｜组内截取（秒）｜后期补字和声音」。组号列用两位阿拉伯数字，组标题按当前工作台用中文组号。每组按下面顺序交付：

1. 组标题用 `【分组一｜0.000–5.875秒｜5.875秒】`，下一行 `-----`。另起一段写 `**本组挂图** 1=素材名、2=素材名。**引用上段** 关。`。图、视频、音频分别说明槽位和用途，附在代码块外。
2. **英文在上**。挂图行后空一行，只用一个 `text` 代码块装本组全部可投喂正文。Ref2VA 六字段分别独占一行，保持下例的顺序和拼写。三字段模式按技能原语法输出。剪辑表、帧数提示、段间理由、中文翻译都不粘贴进 ComfyUI。
3. **中文在下**。紧贴英文代码块后，标「**中文对照｜用于审稿**」。按同样字段和镜头顺序逐项翻译，图槽、角色号、说话者号、台词、时间和进出画方向一一对应。英文原文的中文对白照录一次供校对；中文说明不另套一个 `text` 围栏。若先改中文，交付前把改动同步到英文并重新校对，英文块才是提交版本。带实际台词的中文对照始终在英文块外。
4. 非末组在中文对照后附段间引导建议与理由。当前工作台组的实际开关写在挂图一行，理由供人审阅。

### Ref2VA 双语示例｜值班员

【分组一｜0.000–5.875秒｜5.875秒】
-----

**本组挂图** 1=值班员角色照、2=值班室。**引用上段** 关。

```text
subject_definitions
<Subject 1> is the duty officer from <Picture 1>, wearing a dark navy uniform.
<Subject 2> is the office from <Picture 2>, with a wooden desk and a window.

summary
[reference generation] A live-action close shot of one duty officer during a night rainstorm.

retention_analysis
<Subject 1> (appears in [Shot 1]): partially_preserved - retain the officer's face and uniform.
<Subject 2> (appears in [Shot 1]): partially_preserved - retain the desk and window layout, with deep-night light outside.

detailed_description
Restrained live action with cool ceiling light. Rain slides across the dark window.
[Shot 1] The camera stays inside the room at a three-quarter angle. <Subject 1> sits alone at the desk and looks down at the log. He lowers the pen and opens his mouth briefly, then returns his eyes to the log.
From 00:01.500 to 00:03.500, <Subject 1> (S1) speaks softly in standard Putonghua with clear pronunciation, <d>[Chinese] 全站正常。</d> The words are heard only. His natural lip motion is the sole visual expression of his speech, and the picture stays free of captions.

overall_soundscape
Soft rain through the window and the quiet tap of the pen on the desk. The line is spoken once.

non_diegetic_music
None.
```

**中文对照｜用于审稿**

- **主体定义**　<Subject 1> 来自 <Picture 1>，穿深藏青制服。<Subject 2> 来自 <Picture 2>，包含木桌和窗。
- **概要**　深夜雨中，单人值班近景，真人写实。
- **参考保留**　镜头一保留值班员的脸和制服，保留值班室桌窗布局，窗外按深夜处理。
- **镜头一**　冷色顶灯照亮室内，雨痕沿暗窗滑落。镜头在屋内取侧前方角度，值班员独坐桌边看日志，放低笔，短暂开口后视线回到日志。01.500–03.500 秒，值班员（S1）用清晰标准普通话轻声说「全站正常。」台词只从音轨听到，画面只表现自然口型。
- **整体声景**　轻柔窗雨和笔触桌面的轻响。这句只说一次。
- **配乐**　无。

### T2VA 字段示例

```text
integrated_multimodal_description: [Shot 1] A locked interior view faces an open doorway at deep night. Two residents start beside the table, walk right across the threshold and continue away into the rain-dark yard.

overall_soundscape: Roof rain and footsteps moving from dry flooring to wet ground.

non_diegetic_music: None.
```

**中文对照｜用于审稿**

- **镜头一**　深夜，固定机位在屋内对着开门。两名住户开场站在桌边，向画面右侧跨过门槛，继续向湿暗的院子深处走。
- **整体声景**　屋顶雨声，脚步从干燥室内地面移到湿地上。
- **配乐**　无。

## 八、交付前核对

- **格式**　模式、字段、图槽、组号、时长与对应技能一致。每组一个英文投喂块，中文对照在下方，工作台能从中提取预期组数。三字段版手动投喂，Ref2VA 可按已验证入口导入。
- **镜头**　每组有明确起止、时段、站位、方向、机位和必要的动作落点。跨组服装、道具、出入口和声音连续。换镜不会把同一个人复制到画面中或把已完成的动作重演。
- **音画**　画内说话、画外对白、旁白和设备声各自有发声者、起止和口型处理。无声源的组不写播报语义。逐句校对台词；普通话与明确方言角色各守原设定。后配音只在剪辑表安排。
- **画面文字**　字幕与画内数据分开验。使用实际输出抽帧检查角色说话期间、画幅底部及参考图文字；核对提示中列表、终端播报、时钟等是否有意触发屏内文字。业务数值及 OSD 时间逐字核对。
- **工程**　按素材实际帧数复核每组时长和总成片。首次批量前，先生成包含说话人、屏幕和纯环境声的代表组，复核一采落盘、口音、声源、字幕、人物重复与显存。自动对白质检的时长值只验证时长，口音、台词准确性及字幕靠实看实听。固定机位也要核对局部动作，不能只靠全帧变化量判断卡帧。
- **使用入口**　下次提供剧本并调用 `$h3-comfyui-director` 即可。可附目标时长、每组时长、参考素材和已经做好的镜头；收到后输出可投喂英文、逐组中文对照、挂图和剪辑表。

---

# H3 Prompt Writing

## Workflow

1. Identify the input mode: T2VA, I2VA, FL2VA, L2VA, or full-reference Ref2VA.
2. For base text/keyframe modes, read Appendix A and follow its final prompt structure.
3. For full-reference mode, read Appendix B and follow its six-section rewrite format.
4. Preserve the exact field names, section order, labels, and timing notation from the selected guide.

## Base Modes

- T2VA: build the full audiovisual timeline from text.
- I2VA: start from the first frame and develop forward from it.
- FL2VA: describe the continuous path between the first and last frames.
- L2VA: infer a plausible opening and converge to the supplied last frame.

Use `integrated_multimodal_description`, `overall_soundscape`, and `non_diegetic_music` in the order shown in Appendix A.

## Full-Reference Mode

Ref2VA rewrites use `subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape`, and `non_diegetic_music` in that order. Reference labels stay consistent across all sections.

Read Appendix B for label rules, retention analysis, and complete examples.

## Output Rules

- Write rewrite sections in English; preserve dialogue, lyrics, and visible scene text in their original language.
- Describe each shot by composition, subjects, environment, actions, camera, sound, and the exact point where referenced content appears.
- Avoid plot summaries, unresolved reference labels, and timing that does not match the requested duration.
## Tips for Better Results
- Always match the total duration of the description to the requested video length (4–15 seconds).
- Keep reference labels consistent (e.g. `<Picture 1>`, `<Video 1>`, `<Audio 1>`) across every section.
- Prefer concrete visual and audio details over abstract words like "cinematic" or "beautiful".
- When using keyframes (I2VA / FL2VA / L2VA), clearly state how the first and/or last frame connects to the timeline.

---

## Appendix A · 文本与首尾帧模式完整指南

# Video Prompt Writing Guide (T2VA / I2VA / FL2VA / L2VA)

## 1. Task Overview

- **T2VA**: Builds a complete audiovisual timeline from text.
- **I2VA**: T2VA body + first-frame instruction + a visual path that develops forward from the first frame.
- **FL2VA**: T2VA body + first-and-last-frame instruction + a continuous path from the first frame to the last frame.
- **L2VA**: T2VA body + last-frame instruction + a path that converges from a plausible preceding state to the last frame.

## 2. Final Prompt Structure

### 2.1 Part One Is the Instruction

**T2VA** has no image-alignment instruction and begins directly with the three core fields.

**I2VA** always uses:

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
```

**FL2VA** always uses:

```text
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.
```

**L2VA** always uses:

```text
How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.
```

Here, `N` is the index of the actual final shot, and `S.SS` is the effective video duration formatted to exactly two decimal places. The instruction must be the first line of the final prompt, followed by one blank line before the core fields.

### 2.2 Part Two Contains the Three Core Fields

```text
integrated_multimodal_description: [Shot 1] ...

overall_soundscape: ...

non_diegetic_music: ...
```

- **integrated_multimodal_description**: Describes visuals, actions, shots, speakers, dialogue, singing, and diegetic audio along the timeline.
- **overall_soundscape**: Summarizes ambient sound, physical action sounds, and non-verbal human sounds across the entire video.
- **non_diegetic_music**: Describes background music that the characters cannot hear and only the audience can hear.

## 3. How to Incorporate Keyframes into the Multimodal Description

### 3.1 I2VA: Begin from the Image and Develop Forward

`<Picture 1>` is the actual first frame of the video at 0.00 seconds and belongs to `[Shot 1]`. The description should first establish the style, subjects, composition, and scene anchors in the image, then describe the next action. Character identity, clothing, colors, key objects, and spatial relationships should remain consistent.

Recommended structure: **first-frame anchor → action onset → continuous development → result or reaction**.

### 3.2 FL2VA: Describe the Path Between the First and Last Frames

Picture 1 is the opening, and Picture 2 is the ending. Focus on how the subject moves, how poses change, how objects are manipulated, how the composition evolves, and how the scene or lighting transitions.

FL2VA generally favors a single shot so the model can interpolate continuously from the first frame to the last frame. Use multiple shots only when they are explicitly specified. The last frame must be reached by the final `[Shot N]` at the end of the video.

Recommended structure: **first-frame state → observable intermediate changes → progressively narrowing differences → last-frame state**.

### 3.3 L2VA: Infer the Opening and Land on the Image at the End

`<Picture 1>` is the final frame of the video and belongs to the last `[Shot N]`; it does not inherently belong to Shot 1. Infer a plausible earlier state from the user's intent and the last frame, then describe how the characters, objects, camera, and scene gradually approach the reference image.

Recommended structure: **plausible preceding state → explicit action and transition path → gradual convergence in the final shot → last-frame landing**.

## 4. How to Write the Three Shared Core Sections

### 4.1 Develop the Multimodal Description Along the Timeline

`integrated_multimodal_description` is the main body of the rewritten prompt. Every detail should correspond to something visible or audible: visual style, initial composition, subject appearance and position, scene and key props, actions and reactions, shot changes, spoken language, and synchronized diegetic sound.

At the beginning of `[Shot 1]`, state the overall style and initial composition. Common styles include `Cinematic`, `live-action`, `2D-animated`, `3D CG`, `claymation`, `watercolor`, and `vintage film`. For keyframe tasks, derive the style from the reference image; for T2VA, select it from the user's text.

```text
[Shot 1] Live-action, cinematic, a medium-wide shot frames...
```

### 4.2 Shots and Cuts

Do not add a timestamp to the first shot. Use sequential shot numbers for later shots, and begin each one with a strictly increasing cut time that falls within the video duration:

```text
[Shot 2] At 00:03.500, the camera cuts to...
```

For ordinary cuts, use `the camera cuts to`, `the shot cuts to`, `the shot transitions to`, `the shot changes to`, or `the shot switches to`. When explicitly requested by the user, cross-dissolve, fade, or wipe may also be used. A cut should introduce new information about the subject, space, state, viewpoint, or time. If only the distance or a slight angle needs to change, prefer camera motion.

### 4.3 Camera Motion: Motion Type + Amplitude + Speed

A complete camera-motion expression has three dimensions: the **motion type** defines how the camera moves, **amplitude** defines the range of compositional change, and **speed** defines the pacing of that change. Add amplitude and speed only when they are meaningful; medium amplitude and normal speed are usually omitted.

| Dimension | Available Expression | Description |
|-|-|-|
| Motion type | `Zoom In / Zoom Out` | The focal length changes while the camera body remains stationary |
| Motion type | `Push In / Pull Out` | The camera moves forward / backward |
| Motion type | `Pan Left / Pan Right` | The camera remains in place while the lens pivots horizontally |
| Motion type | `Truck Left / Truck Right` | The camera translates horizontally |
| Motion type | `Tilt Up / Tilt Down` | The camera remains in place while the lens pivots vertically |
| Motion type | `Pedestal Up / Pedestal Down` | The entire camera moves upward / downward |
| Motion type | `Arc Shot` | The camera moves in an arc around the subject |
| Motion type | `Tracking Shot` | The camera follows a moving subject |
| Motion type | `Static Shot` | The camera position and lens remain still |
| Motion type | `Shake Slightly / Shake Strongly` | Slight / strong camera shake |
| Motion type | `POV` | The subject's point of view |
| Motion type | `Roll Clockwise / Roll Counterclockwise` | The camera rolls clockwise / counterclockwise around the lens axis |
| Amplitude | `with small amplitude` | Small-range change |
| Amplitude | `with large amplitude` | Large-range change |
| Speed | `at slow speed` | Slow movement |
| Speed | `at fast speed` | Fast movement |

Camera motion should be written as a natural English action within the shot, rather than stacked as separate labels at the end of a sentence:

```text
The camera pushes in with small amplitude at slow speed toward the folded letter in her hands.
The camera pans right with large amplitude at fast speed, revealing the open doorway.
The camera holds a static shot as the runner exits the frame.
```

### 4.4 Speakers, Dialogue, and Singing

Subjects who speak, sing, or produce an off-screen human voice use stable IDs such as `(S1)` and `(S2)`. When multiple already-numbered speakers speak or sing together, use a compound ID such as `(S1,S2)`. A speaker keeps the same ID across shots; characters who never vocalize receive no speaker ID.

When a speaker first appears, provide enough information from the visual and audio context to establish a stable identity, such as character type, age, gender, whether the person is on-screen, pitch, timbre, speaking rate, or accent. Place the speaker's identifying phrase, ID, action, and delivery outside `<d>`. Inside `<d>`, include only the language tag and the actual user-provided spoken content. Preserve every original word and punctuation mark verbatim; do not translate or rewrite them.

```text
The young woman with a quiet, breathy voice (S1) says: <d>[English] I get off at the next station.</d>
The two children (S1,S2) shout together, <d>[English] Wait for us!</d>
```

For voiceover, use the exact phrase `says in an off-screen voiceover`. Immediately after every voiceover `<d>` block, state that the corresponding on-screen character's lips remain closed:

```text
The man (S1) says in an off-screen voiceover: <d>[English] I still remember that road.</d> while his lips remain completely closed.
```

When the same line of dialogue or lyrics crosses a cut, use `<scenetrans>` at the connecting points in both parts and explicitly state that the audio continues across the cut. Use `<cutoff>` when speech is truncated by the end of the video. Continuity may be expressed with `continues seamlessly across the cut`, `continues uninterrupted into the next shot`, `carries over from the previous shot`, or `remains audible across the transition`.

### 4.5 On-Screen Text

Place any banner, sign, label, subtitle, or neon text that is actually visible on screen in English double quotation marks. Preserve the original text and punctuation verbatim, without translation.

```text
A red neon sign reading "营业中" glows above the doorway.
```

### 4.6 overall_soundscape

Use 1–4 English sentences in one continuous paragraph to summarize the ambient sound, physical action sounds, and non-verbal human sounds across the full video, such as wind, rain, traffic, footsteps, fabric movement, impacts, breathing, laughter, or panting. Dialogue, singing, and diegetic music already belong in the multimodal description and should not be repeated here. Use `N/A` only when the user explicitly requests complete silence throughout the video.

```text
overall_soundscape: Steady rain taps against the café windows while low room ambience continues underneath. The entrance bell rings once, followed by wet footsteps and the soft scrape of a chair.
```

### 4.7 non_diegetic_music

Use 1–3 English sentences to describe background music that the characters cannot hear and only the audience can hear. Focus on instrumentation, speed, rhythm, and dynamic changes; do not use abstract mood words or explain the emotional function of the score. Singing, instruments, radio, television, or phone music audible to the characters are diegetic events and should appear in the multimodal description. Use `N/A` when there is no non-diegetic music.

```text
non_diegetic_music: Sparse piano notes at a slow tempo, joined by sustained low strings that gradually increase in volume before fading out.
```

## 5. Cases

### Case 1: T2VA

With no reference image, construct the complete timeline directly from the text. You may add scene, character, action, and sound details that remain consistent with the user's intent.

```text
integrated_multimodal_description: [Shot 1] Live-action, cinematic, a medium-wide shot frames a baker opening the shutters of a small street bakery before sunrise. The camera pushes in with small amplitude at slow speed as the middle-aged baker with a calm, slightly raspy voice (S1) places a fresh loaf on the wooden counter and says: <d>[English] First batch of the morning.</d> [Shot 2] At 00:05.000, the camera cuts to a close-up of steam rising from the sliced bread while the baker's final words carry over from the previous shot.

overall_soundscape: Wooden shutters scrape open over a quiet street as trays clink softly inside the bakery. The doorbell rings once, followed by light footsteps and the crisp sound of bread being sliced.

non_diegetic_music: A soft acoustic-guitar pattern at a moderate tempo, joined by sparse upright-bass notes and a gentle fade at the end.
```

### Case 2: I2VA

Write the first-frame instruction first, then use the subject, composition, and scene in Picture 1 as the starting point of Shot 1 before describing how the scene continues to develop.

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, the young woman shown in <Picture 1> remains beside the rain-covered train window, preserving her appearance, clothing, seat position, and the carriage layout. The camera trucks right with small amplitude at slow speed as she lifts her gaze from the folded letter toward the passing city lights. Her reflection moves across the glass while the quiet, breathy young woman (S1) says: <d>[English] I get off at the next station.</d> She folds the letter along its existing crease.

overall_soundscape: The train wheels produce a steady metallic rhythm beneath a low ventilation hum. Rain ticks against the window while paper rustles softly in her hands.

non_diegetic_music: Sustained cello notes at a slow tempo with widely spaced piano tones, gradually decreasing in volume.
```

### Case 3: FL2VA

The two images anchor the opening and ending respectively. The body should not repeat two static image descriptions; instead, it should supply the motion path that connects them. The following example is an eight-second single shot.

```text
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot 1) aligns with the 8.00-second mark of the target video.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, a rain-soaked cyclist begins in the position and framing established by Picture 1, holding a closed black umbrella beside a silver bicycle. The camera pulls out with small amplitude at slow speed as she releases the bicycle handle, raises the umbrella above her shoulder, and presses the runner upward until the canopy opens. Water rolls from the expanding fabric while she steps beneath it, rotates the handle into the final angle, and settles into the pose, spacing, and composition established by Picture 2 at the end of the shot.

overall_soundscape: Rain falls steadily on the pavement, followed by the metallic click of the umbrella runner and the soft snap of the canopy opening. Water drips from the bicycle frame as distant traffic passes.

non_diegetic_music: N/A
```

### Case 4: L2VA

The image anchors only the final moment. First establish a compatible earlier state, then let the actions, object states, and composition gradually land on Picture 1 in the final shot. The following example is a six-second single shot.

```text
How the reference pictures align with the target video — <Picture 1> (from [Shot 1]) aligns with the 6.00-second mark of the target video.

integrated_multimodal_description: [Shot 1] Live-action, cinematic, a close shot begins with an intact drinking glass near the edge of a dark wooden table, while the same hand and sleeve visible in <Picture 1> approach from the right. The camera pushes in with small amplitude at slow speed as the fingertips strike the rim. The glass tips, falls, and hits the floor with a sharp impact; cracks spread through it as fragments slide outward. Toward the end, the moving pieces lose momentum and settle into the exact broken arrangement, hand position, camera angle, lighting, and final composition established by <Picture 1>.

overall_soundscape: Fingertips tap the glass before it scrapes across the tabletop, falls, and breaks with a sharp crash. Small fragments scatter and gradually stop sliding across the floor.

non_diegetic_music: A low electronic pulse at a slow tempo, ending immediately after the glass breaks.
```

---

## Appendix B · 全参考模式完整指南

# Full-Reference Mode Rewrite Output Format Guide

This guide explains how rewrite outputs are organized and written in full-reference mode.

Write all six rewrite sections in English. Preserve the original language only for dialogue and lyrics inside `<d>` and for text visibly present in the scene.

**Description detail:** Make `detailed_description` as detailed and explicit as possible. For each shot, clearly establish the current composition, subject appearance and position, environment and lighting, actions and state changes, camera movement, current sound, and the points where referenced content actually appears or takes effect. Avoid reducing the description to a plot summary or a list of reference relationships.

> The basic formats for shots, camera movement, speakers, dialogue, and ordinary sound are shared with the Video Prompt Writing Guide (T2VA / I2VA / FL2VA / L2VA). This guide focuses on the reference labels, analysis sections, and format differences specific to full-reference mode.

## 1. Overall Structure

A complete rewrite output consists of six sections in the following order:

| Section | Purpose |
| --- | --- |
| `subject_definitions` | Defines referenced content and its reference labels |
| `summary` | Summarizes the task type, target video, and main reference relationships |
| `retention_analysis` | Describes how referenced content is preserved, transferred, or reused |
| `detailed_description` | Describes visuals, actions, shots, sound, and dialogue in playback order |
| `overall_soundscape` | Summarizes ambience and physical sounds |
| `non_diegetic_music` | Describes background music audible only to the audience |

## 2. Reference Labels and Definitions (`subject_definitions`)

Full-reference rewrites use four types of labels to identify the source and role of referenced content:

| Label | Meaning |
| --- | --- |
| `<Subject N>` | Visible content abstracted from reference assets that can be reused or modified in the target video |
| `<Picture N>` | A reference image used as a concrete target frame or shot-planning anchor |
| `<Video N>` | A reference video that provides an editing source, continuation starting point, or whole-video temporal structure |
| `<Audio N>` | An audio signal that is copied or referenced |

> Once a reference label is assigned to a piece of content, it keeps the same meaning across `subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, and the audio sections.

`subject_definitions` defines each piece of referenced content that must be tracked separately later, such as a person, an environment, a source video's structure, or an audio track. Give each item its own line and explain what its label denotes, its reference role, and the main features to follow; name the corresponding source asset when its provenance needs to be made explicit. If `<Picture N>` or `<Video N>` only identifies the source of another referenced item and will not be analyzed or used separately later, cite it inside that item's definition without adding a separate line. `retention_analysis` records where each referenced item appears and whether it is fully preserved, partially preserved, transferred, or reused.

### 2.1 `<Subject N>`

`<Subject N>` is used for reusable visible content, including:

- People, animals, or objects
- Scenes, backgrounds, or environments
- Clothing, props, interfaces, or visual effects
- Styles, actions, expressions, or poses

It represents a content unit that will actually be used in the target video, rather than the source file itself. One subject may be defined by multiple reference assets, and one reference asset may provide multiple subjects.

```text
<Subject 1> is the young woman in <Picture 1>, with long dark hair, a blue cardigan, and a thin silver necklace.
```

When the same subject comes from multiple assets, combine the sources and state what each asset provides:

```text
<Subject 1> is the woman whose appearance comes from <Picture 1> and whose walking motion comes from <Video 1>.
```

### 2.2 `<Picture N>`

Use a standalone `<Picture N>` when the reference image itself serves as a shot's first frame, keyframe, last frame, edited keyframe, or composition anchor:

```text
<Picture 2> is the first frame of [Shot 1], showing a woman seated beside a café window.
```

If an image is used only to define a character, scene, costume, or style, do not create a standalone picture entry. Instead, cite the image source inside the corresponding `<Subject N>` definition.

When an image acts as a storyboard or shot-planning reference, state which shots it maps to and what planning information it provides:

```text
<Picture 3> is a storyboard reference for [Shot 1] and [Shot 2], defining their viewpoint, subject placement, and shot order.
```

### 2.3 `<Video N>`

`<Video N>` is reserved for whole-video relationships, such as:

- Editing an original video
- Continuing from the end of an original video
- Referencing the original video's camera movement, cuts, rhythm, or temporal structure

```text
<Video 1> is the source video for the target video edit.
```

If a person, object, scene, action, or effect from a reference video is reused as visible content, it still belongs under `<Subject N>`. `<Video N>` identifies the asset or structural source and does not replace subject labels.

### 2.4 `<Audio N>`

`<Audio N>` represents a standalone audio asset or an enabled synchronized audio track from a reference video. Common uses include:

- Copying all or part of an audio signal
- Referencing a background-music style
- Referencing a speaker's voice timbre and delivery
- Using dialogue, lyrics, or sound effects from the original audio
- Referencing beat, rhythm, or audio continuity

When an `<Audio N>` explicitly corresponds to a target speaker, reuse that speaker's global ID in the definition: write `<Subject N> (Sx)` when the speaker maps to a defined subject, or use a stable voice description followed by `(Sx)` otherwise. The ID comes from the target video's global speaker order and is not independently assigned or renumbered in the audio definition. See Section 5.4 for the speaker-numbering rules:

```text
<Audio 1> is the voice-timbre reference for <Subject 1> (S1).
```

When one audio asset serves multiple roles, describe those roles in one natural sentence rather than creating additional subsections.

### 2.5 Visual and Audio Tracks from the Same Reference Video

`<Video N>` and `<Audio N>` are numbered independently. Each index indicates only the label's order within its own category and does not encode a pairing between the two categories. The same reference video may therefore correspond to `<Video 1>` and `<Audio 2>`; different indices do not prevent them from coming from the same source asset.

An ordinary reference video does not create `<Audio N>` merely because the file contains sound.

An `<Audio N>` definition primarily states the audio's role and does not have to name the `<Video N>` it comes from. State the shared source only when needed to remove provenance ambiguity, for example:

```text
<Video 1> is the source video for the target video edit.
<Audio 2> is the synchronized audio track of <Video 1> and is reused in the target video.
```

## 3. `summary`

This section uses one short English paragraph to summarize the target video and its reference relationships. It begins with a square-bracketed task-type prefix:

```text
[reference generation] ...
[video editing + reference generation + audio reuse] ...
```

Choose task types according to the actual role each reference asset plays in the target video:

| Task type | When to use it |
| --- | --- |
| `keyframe completion` | An image serves as the target video's first frame, keyframe, last frame, edited keyframe, or another concrete frame anchor |
| `reference generation` | An image, video, or audio asset provides generation guidance for a character, scene, style, action, camera movement, storyboard, and so on, without serving as a concrete frame or as the source video being edited or continued |
| `video editing` | An existing source video is directly modified; editing an image or generating between still keyframes does not belong to this type |
| `video continuation` | New content continues, extends, resumes, or transitions from an existing source video |
| `audio reuse` | The same audio signal is reused in full or in part |
| `audio reference` | The audio signal is not copied directly; only its music style, timbre, dialogue or lyric content, sound-effect texture, beat, or continuity is referenced |

When a task satisfies multiple relationships, combine the task types with ` + ` and do not repeat a type. For example, continuing from a source video while using an image as the last frame is written as `[video continuation + keyframe completion]`. Editing a source video while retaining its original audio may be written as `[video editing + audio reuse]`.

The mere presence of video or audio does not automatically create a corresponding task type. If a reference video provides only camera movement, cuts, or rhythm, it normally belongs to `reference generation`. Use `video editing` or `video continuation` only when that video is directly edited or continued.

When editing a source video, use `audio reuse` as well if its original audio remains audible. When continuing a source video without directly copying the audio signal, use `audio reference` if the new audio only continues the original track's audible characteristics.

The summary uses the previously defined `<Subject N>`, `<Picture N>`, `<Video N>`, and `<Audio N>` labels to describe the main subjects, shot flow, and roles of the reference assets. Do not introduce new reference labels in this section.

For video-editing tasks, begin the summary after the task-type prefix with:

```text
The target video is an edited version of <Video 1>.
```

## 4. `retention_analysis`

This section describes how each piece of referenced content is preserved, transferred, copied, or referenced in the target video. Use one line for each reference label and preserve the meaning established in `subject_definitions`.

### 4.1 Visible Content

`<Subject N>`, `<Picture N>`, and `<Video N>` use the following relationship markers. These markers are fixed English values in the output format:

| Relationship marker | Meaning |
| --- | --- |
| `fully_preserved` | The defined role of the referenced content is fully preserved |
| `partially_preserved` | The referenced content is still used, but some defined characteristics are changed or only partially retained |
| `attribute_transfer` | Referenced characteristics are transferred to a different identifiable target subject |
| `weak_reference` | Only broad similarity in style, category, composition, or atmosphere is retained |

Subject entry:

```text
<Subject 1> (appears in [Shot 1], [Shot 3]): fully_preserved - ...
```

Picture entry:

```text
<Picture 2> ([Shot 1] first frame): fully_preserved - ...
```

Video-structure entry:

```text
<Video 1> (cut and pacing structure): weak_reference - ...
```

### 4.2 Audio

`<Audio N>` uses the following relationship markers:

| Relationship marker | Meaning |
| --- | --- |
| `fully_copy` | The complete source audio serves as the target video's complete final audio track |
| `partially_copy` | Only part of the timeline or selected audio layers are copied, or other sounds are added, removed, or replaced after copying |
| `reference` | The signal is not copied directly; only timbre, rhythm, music style, dialogue content, or sound texture is referenced |
| `weak_reference` | Only broad similarity in category or atmosphere is retained |

```text
<Audio 1>: fully_copy - <Audio 1> is reused 1:1 as the target video's complete final audio track.
```

```text
<Audio 2>: reference - the target speaker follows <Audio 2>'s voice timbre and measured delivery without copying the original signal.
```

Choose each relationship marker only within the reference role already defined for that label in `subject_definitions`. Do not treat newly added actions, backgrounds, or plot events in the target video as losses of reference fidelity.

## 5. `detailed_description`

This is the main body of a full-reference rewrite. It describes visuals, actions, sound, and dialogue shot by shot in target-video playback order and inserts reference labels where they apply.

### 5.1 Basic Format

The basic format follows the Video Prompt Writing Guide (T2VA / I2VA / FL2VA / L2VA):

- Write the body in English. Preserve the original language of dialogue, lyrics, and visible text.
- `[Shot 1]` marks the opening shot and has no timestamp. Later shots use `[Shot N] At MM:SS.mmm, ...` to mark cut times.
- Write camera movement as natural English within the current shot, including movement type, amplitude, and speed when they need to be expressed.
- Give vocal sources stable `(S1)`, `(S2)`, and subsequent IDs. Write dialogue and lyrics as `<d>[Language] ...</d>`.
- Use `<scenetrans>`, `<cutoff>`, and the corresponding continuity descriptions for dialogue crossing a cut, speech truncated by the video ending, and continuous audio across shots.

For complete rules and examples covering camera vocabulary, group speech, voice-over, dialogue across cuts, and visible text, see the Video Prompt Writing Guide (T2VA / I2VA / FL2VA / L2VA).

### 5.2 Full-Reference Mode Differences

| Dimension | T2VA | Full-reference mode |
| --- | --- | --- |
| Main field | `integrated_multimodal_description` | `detailed_description` |
| Style opening | Written after `[Shot 1]` | Established in one or two English sentences before `[Shot 1]` |
| Reference information | Does not use full-reference labels | Inserts `<Subject N>`, `<Picture N>`, `<Video N>`, and `<Audio N>` at their first appearance and where their roles apply |
| Audio relationships | Describes the target video's own sound | Cites `<Audio N>` in the corresponding shot or audio phase and states whether the signal is copied or referenced |

Opening example:

```text
The target video is in a cinematic, literary music-video style with soft lighting and a slightly desaturated color palette.
[Shot 1] The scene opens in a crowded urban street...
[Shot 2] At 00:09.000, the shot cuts to an extreme close-up...
```

For generation tasks, `detailed_description` is normally 350-500 English words. Dialogue-dense content prioritizes fitting the complete spoken timeline rather than mechanically reaching a word count. Video-editing descriptions scale with the complexity of the source video and do not have to follow the generation-task range. A single shot does not automatically justify a shorter description; distribute detail across multiple shots according to their information load.

### 5.3 Using Reference Labels in Shots

At the first clear appearance of an important `<Subject N>`, describe its referenced characteristics, position in the frame, and current action within what is actually visible in the shot. Continue using the same label in later shots without redefining what the label represents.

Use natural phrasing for concrete frame anchors:

```text
the shot begins from <Picture 1>
the shot's keyframe corresponds to <Picture 2>
the shot ends on <Picture 3>
```

When editing or continuing an original video, cite `<Video N>` naturally where its source state, structure, or continuation relationship applies. Cite `<Audio N>` in the shot or semantic phase where the audio relationship is active.

### 5.4 Speakers, Audio Sources, and Dialogue

The basic speaker-ID and `<d>` formats follow T2VA. When a referenced subject physically speaks, retain both the visual reference label and the speaker ID:

```text
<Subject 2> (S1) turns toward the woman and says, <d>[English] Last summer, I went to my grandfather's house. He talked about you.</d>
```

`<Subject N>` identifies the referenced subject, while `(Sx)` identifies the actual speaker. When the subject speaks, write `<Subject N> (Sx)`. If the same subject speaks off-screen, keep the same form and mark it as `off-screen`. When the speaker does not correspond to a defined subject, use a stable voice description followed by `(Sx)`.

When verbal content is only a cue within a directly reused BGM or complete soundtrack, and no person, character, narrator, or other independent vocal source physically produces it, use `<Audio N>` as the audible source and do not invent an additional `(Sx)`. If a concrete person, character, narrator, or other independent vocal source produces the voice, assign and reuse `(Sx)` for that source:

```text
When <Audio 1> reaches the phrase <d>[English] I'm lonely lonely lonely lonely lonely I'm lonely</d>, <Subject 1> performs the corresponding hand gesture without becoming a separate speaker source.
```

When dialogue, narration, or lyrics from reference audio are directly reused, or when the input prompt explicitly requests their reperformance, preserve the exact source words and original language inside `<d>`. Write `[unclear]` for unintelligible spans instead of guessing or paraphrasing them. Standardize punctuation to the basic written marks needed to express the sentence, such as `,`, `.`, `?`, and `!`; remove repeated tildes, emoji, bullets, and repeated or decorative punctuation. End complete statements, questions, and exclamations with `.`, `?`, or `!` respectively before `</d>`.

When only timbre, rhythm, emotion, or delivery is referenced, do not carry the original dialogue from the reference audio into the target video.

Assign `(Sx)` once according to the order of actual vocal events in the target video. Reuse the corresponding ID at every actual vocal event in `detailed_description`; an `<Audio N>` definition bound to a target speaker in `subject_definitions` also reuses the same `(Sx)` but never assigns a new one independently. Do not write `(Sx)` in `retention_analysis`. Verbal cues that exist only within a directly reused BGM or complete soundtrack use `<Audio N>`; voices physically produced by a concrete person, character, narrator, or other independent vocal source use `(Sx)`.

## 6. `overall_soundscape` and `non_diegetic_music`

The definitions of these two sound categories follow the Video Prompt Writing Guide (T2VA / I2VA / FL2VA / L2VA).

`overall_soundscape` summarizes ambience and physical sounds across the full video. Dialogue, singing, and sound events synchronized to a particular shot remain in `detailed_description`:

```text
overall_soundscape: Quiet indoor room tone and a low ventilation hum continue throughout the video.
```

`non_diegetic_music` describes background music that the characters cannot hear and that is audible only to the audience. When music is present, state its instrumentation, tempo, and dynamic development:

```text
non_diegetic_music: A restrained solo-piano score at a slow tempo, with sustained low cello underneath and no swell.
```

When reference audio is used, state its copy or reference relationship only in the section that matches the audible layer: ambience and sound effects belong in `overall_soundscape`, while audience-only score belongs in `non_diegetic_music`. If the same audio provides both kinds of content, describe the corresponding relationship in each section:

```text
overall_soundscape: The copied ambience layer from <Audio 1> continues throughout the target video.
non_diegetic_music: <Audio 2> is directly reused as the complete audience-only score.
```

Write complete dialogue and lyrics only inside `<d>` in `detailed_description`; do not repeat them in these two sections.

## 7. Complete Example

<details>
<summary>Show the complete example</summary>

```text
subject_definitions:
<Subject 1> is the coffee-shop environment in <Picture 1>, featuring an exposed brick wall, an orange tufted sofa with patterned pillows, a neon sign, and a wooden coffee table.
<Subject 2> is the fluffy white Samoyed in <Picture 2>, <Picture 3>, and <Picture 4>, with thick white fur, pointed ears, a dark nose, and a curved tail.
<Subject 3> is the young blonde woman in <Video 1>, with long blonde hair and a light-pink button-down shirt with rolled-up sleeves.
<Subject 4> is the young man in <Video 2>, with short wavy brown hair and a dark-grey hoodie with drawstrings.
<Audio 1> is the voice-timbre reference for <Subject 3> (S1), containing a spoken English vocal layer.

summary:
[reference generation + audio reference] The target video shows <Subject 3> eating a cookie in <Subject 1>. <Subject 4> enters with <Subject 2>, which lunges toward the cookie. The three-shot exchange uses <Audio 1> as the voice-timbre reference for <Subject 3> and ends with a canned audience laugh.

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 2], [Shot 3]): fully_preserved - the exposed brick wall, orange tufted sofa, patterned pillows, neon sign, and wooden coffee table are retained.
<Subject 2> (appears in [Shot 1], [Shot 2]): fully_preserved - the Samoyed's thick white fur, pointed ears, dark nose, and curved tail are retained.
<Subject 3> (appears in [Shot 1], [Shot 2], [Shot 3]): fully_preserved - the blonde woman's identity, long hair, and light-pink shirt are retained.
<Subject 4> (appears in [Shot 1], [Shot 2]): fully_preserved - the young man's short wavy brown hair and dark-grey hoodie are retained.
<Audio 1>: reference - its vocal timbre guides the dialogue delivery of <Subject 3> without copying the original signal.

detailed_description:
The target video uses a realistic multi-camera sitcom style with warm indoor lighting.
[Shot 1] A medium shot establishes <Subject 1>, the coffee shop with its exposed brick wall, orange tufted sofa, patterned pillows, neon sign, and wooden coffee table. <Subject 3> (S1), the young woman with long blonde hair and a light-pink button-down shirt with rolled-up sleeves, sits on the sofa holding a chocolate-chip cookie. From the left, <Subject 4>, the young man with short wavy brown hair and a dark-grey hoodie with drawstrings, enters holding the leash of <Subject 2>, the thick-furred white Samoyed with pointed ears, a dark nose, and a curved tail. The dog lunges toward the cookie and pulls the leash taut. <Subject 3> (S1) jerks her hand back and, using the clear youthful voice timbre referenced from <Audio 1>, exclaims with light annoyance, <d>[English] Hey! Watch your dog!</d> She closes her lips and guards the cookie while <Subject 4> pulls the dog back.
[Shot 2] At 00:03.000, the shot cuts to a close-up of <Subject 4> (S2), the young man in the dark-grey hoodie from Shot 1, sitting beside <Subject 3> on the sofa and holding <Subject 2> securely in his arms. <Subject 4> (S2) says in a casual young male voice with a playful tone and an easy conversational pace, <d>[English] He just likes cookies more than me.</d> He closes his mouth into an apologetic smile and strokes the dog's thick white fur.
[Shot 3] At 00:05.000, the shot cuts to a close-up of <Subject 3> (S1), the blonde woman in the light-pink shirt from Shot 1. Her annoyance softens as she looks toward the Samoyed. <Subject 3> (S1) replies in the same clear youthful voice referenced from <Audio 1> with an amused cadence, <d>[English] Well, he has good taste at least.</d> She smiles and raises the cookie in a small toast-like gesture. A classic canned audience laugh begins immediately after the line and continues through the final frame.

overall_soundscape:
Soft indoor coffee-shop room tone continues throughout the scene.

non_diegetic_music:
N/A
```

</details>
