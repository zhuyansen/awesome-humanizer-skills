# Awesome Humanizer Skills

[English](README.md)

开源的 **去 AI 味 / humanizer skill**:让 AI 写的文字、代码和界面读起来像人做的,检测 AI 腔,让 agent 守住写作风格。中英文都有。共 360 个仓库,每个都由 [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top) 读过 README 并做了安全评级。

带类型筛选的在线页面:**[https://agentskillshub.top/best/anti-slop/](https://agentskillshub.top/best/anti-slop/)** · 每 8 小时刷新

## 到底装哪个

我们实跑了其中 41 个(36 个出了结果),结论如下。[完整实测结果](#tested)在下面。

- 🥇 **英文文本: [sloptrim](https://github.com/seyedehsanhadi/sloptrim)**  
  实测里读起来最像人写的改写（4.5/5），事实全保留。和其他工具一样，它改的是措辞，不是结构。
- 🥈 **中文文本: [academic-humanizer-zh](https://github.com/zkrun/academic-humanizer-zh)**  
  中文稿 4/5，事实全保留，中文类里最好（2026-11-08 补测）。用的人最多的 op7418/Humanizer-zh 得 3 分，结尾那句「不是……而是……」原样留着。
- 🥉 **只检查不改写: [humanizer-skill](https://github.com/Aboudjem/humanizer-skill)**  
  唯一认真查结构的检测器：报出的 38 处里有 8 处是讲明的道理、整齐的结尾这类结构问题。

**别用:** AI-Text-Humanizer-App (在句首硬加连接词，越改越像 AI（1/5）).

没有一个工具改掉结构上的 AI 味：67 份改写里，讲明的道理 43/43 留着，整齐的结尾 46/46 留着。删道理、留结尾、把泛指换成具体名字，得自己动手。

*排名规则：改写类按改写稿读起来像人写的程度（1–5 分）排；检测类按报出多少结构问题排。*


## 这些 skill 能做什么

<table>
<tr>
<td align="center" valign="top" width="33%"><b>✍️ 文字去 AI 味</b><br><sub>93 个仓库</sub><br><br><a href="https://github.com/jordan-gibbs/prosode"><img src="assets/previews/jordan-gibbs__prosode.jpg" width="260" alt="jordan-gibbs/prosode"></a><br><sub>把 AI 写的文章、帖子、邮件改得像人写的。</sub><br><a href="#type-writing"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔍 AI 味检测</b><br><sub>119 个仓库</sub><br><br><a href="https://github.com/ormeilu/avoid-ai-writing-russian"><img src="assets/previews/ormeilu__avoid-ai-writing-russian.gif" width="260" alt="ormeilu/avoid-ai-writing-russian"></a><br><sub>找出并给 AI 写作痕迹打分。</sub><br><a href="#type-detector"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🀄 中文去 AI 味</b><br><sub>50 个仓库</sub><br><br><sub>专门给中文去 AI 味。</sub><br><a href="#type-chinese"><b>查看列表 →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🧹 代码去 AI 味</b><br><sub>11 个仓库</sub><br><br><a href="https://github.com/imrangadzhiev/anti-slop"><img src="assets/previews/imrangadzhiev__anti-slop.jpg" width="260" alt="imrangadzhiev/anti-slop"></a><br><sub>清理代码和注释里的 AI 痕迹。</sub><br><a href="#type-code"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>🎨 设计去 AI 味</b><br><sub>57 个仓库</sub><br><br><a href="https://github.com/yasirnoori/unslop-dashboard"><img src="assets/previews/yasirnoori__unslop-dashboard.gif" width="260" alt="yasirnoori/unslop-dashboard"></a><br><sub>让 AI 做的界面摆脱千篇一律的 AI 感。</sub><br><a href="#type-design"><b>查看列表 →</b></a></td>
<td align="center" valign="top" width="33%"><b>📏 写作规则</b><br><sub>30 个仓库</sub><br><br><a href="https://github.com/TegarTheGreat/SuperMD"><img src="assets/previews/TegarTheGreat__SuperMD.jpg" width="260" alt="TegarTheGreat/SuperMD"></a><br><sub>agent 遵守的写作规范和禁用词表。</sub><br><a href="#type-rules"><b>查看列表 →</b></a></td>
</tr>
</table>

## 目录

- [🧪 端到端实测](#tested)
- [✍️ 文字去 AI 味](#type-writing) (93)
- [🔍 AI 味检测](#type-detector) (119)
- [🀄 中文去 AI 味](#type-chinese) (50)
- [🧹 代码去 AI 味](#type-code) (11)
- [🎨 设计去 AI 味](#type-design) (57)
- [📏 写作规则](#type-rules) (30)

## 什么样的仓库能上榜

1. 它让 AI 的产出读起来像人做的,或者检测、去除文字、代码、设计里的 AI 痕迹。通用写作助手、语法检查器不算。
2. 它是能安装或运行的软件,不是链接合集或空仓库。
3. 它有 README。没有 README 就没法评级。
4. 50 星及以上只看是否切题;50 星以下还要过 README 质量线(展示效果、一条命令上手、说清产出、文档完整),并且至少 5 星。

这些问题由决策模型逐个读 README 回答,不是人工挑选。卡在线上的仓库可能判到任一边,归错了请提 issue。

<a id="tested"></a>
## 🧪 端到端实测

2026-10-07 我们实跑了其中 26 个,跑成 23 个:每个在用完即删的沙箱里改写同样的三份文本(英文文章、中文文章、短篇小说),由 Claude Code (Claude Opus 5.5) 调用,gpt-6-astra 按 StoryScope 的结构特征评审([COLM 2026](https://arxiv.org/abs/2604.03136))。按像人写的程度排序。2026-11-08 又补充了之后才出现的 15 个,测试题、agent 和评审都相同,跑成 13 个。 未测：之后新增的 7 个其他语言去 AI 味工具（印尼语 3 个，法语、日语、韩语、土耳其语各 1 个）；测试稿是英文和中文。

**发现:** 没有一个把结构上的 AI 味改掉。67 份改写里,讲明的道理 43/43 留着,整齐的结尾 46/46 留着,单线论证 67/67 没动;34 个改写类里 31 个只改了措辞。没有一份改丢事实。

| # | Skill | ★ | 像人写 | 改到哪层 | 去掉的 AI 结构 | 事实 | 检测报出 | |
|---|---|---|---|---|---|---|---|---|
| 1 | [sloptrim](https://github.com/seyedehsanhadi/sloptrim) | 212 | 4.5/5 | 措辞 | 0 | 全保留 | 6 (0) | [证据](https://agentskillshub.top/best-runs/slop/seyedehsanhadi__sloptrim.html) |
| 2 | [slop-guard](https://github.com/eric-tramel/slop-guard) | 163 | 4.0/5 | 措辞 | 0 | 全保留 | 5 (2) | [证据](https://agentskillshub.top/best-runs/slop/eric-tramel__slop-guard.html) |
| 3 | [anti-slop](https://github.com/miqdadbadjuber/anti-slop) | 4,501 | 4.0/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/miqdadbadjuber__anti-slop.html) |
| 4 | [writehuman](https://github.com/arslanr-com/writehuman) | 8 | 4.0/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/arslanr-com__writehuman.html) |
| 5 | [academic-humanizer-zh](https://github.com/zkrun/academic-humanizer-zh) | 5 | 4.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/zkrun__academic-humanizer-zh.html) |
| 6 | [native-writing](https://github.com/kane50613/native-writing) | 9 | 3.7/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/kane50613__native-writing.html) |
| 7 | [humanizer-stack](https://github.com/NulightJens/humanizer-stack) | 318 | 3.5/5 | 结构 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/NulightJens__humanizer-stack.html) |
| 8 | [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 1,781 | 3.5/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/AIScientists-Dev__academic-humanizer.html) |
| 9 | [no_ai_slop_writing_rules](https://github.com/realrossmanngroup/no_ai_slop_writing_rules) | 694 | 3.5/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/realrossmanngroup__no_ai_slop_writing_rules.html) |
| 10 | [ai-slop-detector](https://github.com/FeedHive/ai-slop-detector) | 31 | 3.5/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/FeedHive__ai-slop-detector.html) |
| 11 | [anti-slop](https://github.com/kjmagnan1s/anti-slop) | 5 | 3.5/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/kjmagnan1s__anti-slop.html) |
| 12 | [humanizer-skill](https://github.com/Aboudjem/humanizer-skill) | 264 | 3.3/5 | 措辞 | 1 | 全保留 | 38 (8) | [证据](https://agentskillshub.top/best-runs/slop/Aboudjem__humanizer-skill.html) |
| 13 | [Academic-Humanizer](https://github.com/junbolian/Academic-Humanizer) | 9 | 3.3/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/junbolian__Academic-Humanizer.html) |
| 14 | [humanizer](https://github.com/blader/humanizer) | 54,072 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/blader__humanizer.html) |
| 15 | [sepia](https://github.com/Nanako0129/sepia) | 2,970 | 3.0/5 | 结构 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/Nanako0129__sepia.html) |
| 16 | [humanize](https://github.com/harshaneel/humanize) | 515 | 3.0/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/harshaneel__humanize.html) |
| 17 | [unslop](https://github.com/MohamedAbdallah-14/unslop) | 153 | 3.0/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/MohamedAbdallah-14__unslop.html) |
| 18 | [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 18,940 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/op7418__Humanizer-zh.html) |
| 19 | [speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) | 1,027 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/Raymondhou0917__speak-human-tw.html) |
| 20 | [De-AI-Prompt-Enhancer-Writer-Booster-SKILL](https://github.com/OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL) | 848 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/OUBIGFA__De-AI-Prompt-Enhancer-Writer-Booster-SKILL.html) |
| 21 | [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | 622 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/LifelongLazyLearner__qu-ai-wei.html) |
| 22 | [stop-slop](https://github.com/hardikpandya/stop-slop) | 17,755 | 3.0/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/hardikpandya__stop-slop.html) |
| 23 | [unslop](https://github.com/mshumer/unslop) | 562 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/mshumer__unslop.html) |
| 24 | [human-readable-reports](https://github.com/SummerRiversound/human-readable-reports) | 13 | 3.0/5 | 结构 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/SummerRiversound__human-readable-reports.html) |
| 25 | [sloptrim-zh](https://github.com/ismilewolf-eng/sloptrim-zh) | 8 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/ismilewolf-eng__sloptrim-zh.html) |
| 26 | [avoid-ai-writing-cn](https://github.com/hellogit2021/avoid-ai-writing-cn) | 5 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/hellogit2021__avoid-ai-writing-cn.html) |
| 27 | [slopcop](https://github.com/JGalego/slopcop) | 5 | 3.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/JGalego__slopcop.html) |
| 28 | [work-humanizer](https://github.com/phuryn/work-humanizer) | 96 | 2.5/5 | 措辞 | 1 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/phuryn__work-humanizer.html) |
| 29 | [StealthHumanizer](https://github.com/rudra496/StealthHumanizer) | 156 | 2.3/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/rudra496__StealthHumanizer.html) |
| 30 | [humanizer-lint](https://github.com/yanstd888/humanizer-lint) | 99 | 2.3/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/yanstd888__humanizer-lint.html) |
| 31 | [patina](https://github.com/devswha/patina) | 363 | 2.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/devswha__patina.html) |
| 32 | [lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) | 2,303 | 2.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/larashero3-dotcom__lieflat-less-ai-tone.html) |
| 33 | [shuorenhua](https://github.com/MrGeDiao/shuorenhua) | 1,980 | 2.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/MrGeDiao__shuorenhua.html) |
| 34 | [AI-Text-Humanizer-App](https://github.com/DadaNanjesha/AI-Text-Humanizer-App) | 435 | 1.0/5 | 措辞 | 0 | 全保留 | - | [证据](https://agentskillshub.top/best-runs/slop/DadaNanjesha__AI-Text-Humanizer-App.html) |
| 35 | [vale-ai-tells](https://github.com/tbhb/vale-ai-tells) | 115 | - | 只检测 | - | - | 22 (2) | [证据](https://agentskillshub.top/best-runs/slop/tbhb__vale-ai-tells.html) |
| 36 | [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | 4,864 | - | 只检测 | - | - | 7 (0) | [证据](https://agentskillshub.top/best-runs/slop/conorbronsdon__avoid-ai-writing.html) |

**未能实测:** humanize-text (除 LLM key 外还要 Niutrans 翻译 key，且只输出英文。); AIWriteX (桌面应用，从热点生成新文章发公众号，不能改写给定的文件。); attention-span (改的是 Claude 自己的回话方式，而且只能由人手动敲命令启动。); dsh-prompt-polish (是另一个聊天应用（DSH）的插件，现在只压缩提示词、不改写文章；还会用写在代码里的智谱 key 或作者自己的代理发送原文。); Shelter-Humanizer (只支持俄语：规则全是俄语编辑规范，测试稿是英文和中文。)

[全部结果、提示词和脚本](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/slop-runs/RESULTS.md) · [https://agentskillshub.top/best/anti-slop/#test-results](https://agentskillshub.top/best/anti-slop/#test-results)

<a id="tested-ui"></a>
## 🧪 端到端实测：界面

2026-11-08，我们把同一个 AI 味很重的落地页交给 29 个界面类 skill：紫色渐变、发光按钮、emoji 图标、「Supercharge your invoicing」式文案，一共 65 处 AI 痕迹。每个在用完即删的沙箱里由 Claude Code（Claude Opus 5.5）调用，要求改得像人设计的、保留产品的 11 条事实、交回一个自包含文件。改完在浏览器里量还剩什么，gpt-6-astra 对比首屏。

**发现:** 不装 skill 的 Claude Code 就能做到：1.2 分钟把 65 处 AI 痕迹降到 2 处，11 条事实全保留，评审 5/5；交回页面的 27 个 skill 里也有 15 个拿到 5 分。交回来的页面全都保住了事实、删掉了 15 个营销词。不少改法换上了同一种新样子：27 个里有 9 个（还有不装 skill 的那页）改成了同样的米白「纸张」底，标题旁都放一张示意发票，多数用衬线标题。

[![Before, and after Claude Code with no skill (1.2 minutes): the first screen.](https://agentskillshub.top/best-runs/slop-ui/before-and-control.webp)](https://agentskillshub.top/best-runs/slop-ui/before-and-control.webp)

*改前，和不装 skill 的 Claude Code 改后（1.2 分钟）的首屏。*

[![All 27 skills' first screens, after the original (red) and the page made with no skill (blue).](https://agentskillshub.top/best-runs/slop-ui/first-screens.webp)](https://agentskillshub.top/best-runs/slop-ui/first-screens.webp)

*27 个 skill 改出的首屏，排在原页（红框）和不装 skill 的那页（蓝框）之后。*

| # | Skill 和它改出的首屏 | ★ | 结果 | 剩余 AI 痕迹（原 65） | 手机 | 样子 | 评审 | 耗时 |  |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [unslop](https://github.com/heydamir/unslop) | 11,485 | 守住规则 | 1 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 3.0 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/heydamir__unslop.html) |
| 2 | [unslop-design](https://github.com/marcosnovo/unslop-design) | 14 | 守住规则 | 1 | 不溢出 | 米白纸色 · 无衬线 | 5/5 | 3.5 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/marcosnovo__unslop-design.html) |
| 3 | [visant-skills-public](https://github.com/pedrojaques99/visant-skills-public) | 84 | 守住规则 | 1 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 5.3 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/pedrojaques99__visant-skills-public.html) |
| 4 | [hallmark](https://github.com/Nutlope/hallmark) | 48,536 | 守住规则 | 1 | 不溢出 | 渐变 · 无衬线 | 5/5 | 7.6 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/Nutlope__hallmark.html) |
| 5 | [impeccable](https://github.com/pbakaus/impeccable) | 105,698 | 守住规则 | 1 | 不溢出 | 白底 · 无衬线 | 5/5 | 10.1 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/pbakaus__impeccable.html) |
| 6 | [auteur](https://github.com/agiwhitelist/auteur) | 1,022 | 守住规则 | 1 | 不溢出 | 彩色底 · 无衬线 | 5/5 | 10.5 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/agiwhitelist__auteur.html) |
| 7 | [deslop-skills](https://github.com/kmaida/deslop-skills) | 10 | 守住规则 | 2 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 1.2 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/kmaida__deslop-skills.html) |
| 8 | [sumi](https://github.com/phazurlabs/sumi) | 58 | 守住规则 | 2 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 2.7 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/phazurlabs__sumi.html) |
| 9 | [anti-slop-design](https://github.com/Ferousco-dev/anti-slop-design) | 14 | 守住规则 | 3 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 2.4 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/Ferousco-dev__anti-slop-design.html) |
| 10 | [qiaomu-design](https://github.com/joeseesun/qiaomu-design) | 675 | 守住规则 | 4 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 4.8 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/joeseesun__qiaomu-design.html) |
| 11 | [landing-page-design](https://github.com/2389-research/landing-page-design) | 37 | 守住规则 | 5 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 2.0 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/2389-research__landing-page-design.html) |
| 12 | [tasteskill](https://github.com/tasteskill/tasteskill) | 245 | 守住规则 | 6 | 不溢出 | 米白纸色 · 衬线 | 5/5 | 2.0 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/tasteskill__tasteskill.html) |
| 13 | [unslop-ui](https://github.com/felipebasurto/unslop-ui) | 17 | 守住规则 | 1 | 不溢出 | 深色 · 无衬线 | 4/5 | 1.2 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/felipebasurto__unslop-ui.html) |
| 14 | [kill-ai-slop](https://github.com/yetone/kill-ai-slop) | 1,192 | 守住规则 | 1 | 不溢出 | 白底 · 无衬线 | 4/5 | 1.3 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/yetone__kill-ai-slop.html) |
| 15 | [skills](https://github.com/Gesso-Build/skills) | 91 | 守住规则 | 1 | 不溢出 | 白底 · 衬线 | 4/5 | 1.7 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/Gesso-Build__skills.html) |
| 16 | [skills](https://github.com/nickture/skills) | 21 | 守住规则 | 1 | 不溢出 | 白底 · 无衬线 | 4/5 | 1.9 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/nickture__skills.html) |
| 17 | [unmachined](https://github.com/0xNyk/unmachined) | 10 | 守住规则 | 1 | 不溢出 | 浅色底 · 无衬线 | 4/5 | 2.3 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/0xNyk__unmachined.html) |
| 18 | [ui-craft](https://github.com/educlopez/ui-craft) | 435 | 守住规则 | 1 | 不溢出 | 白底 · 无衬线 | 4/5 | 4.5 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/educlopez__ui-craft.html) |
| 19 | [oxfords](https://github.com/arhamhi/oxfords) | 26 | 守住规则 | 1 | 不溢出 | 白底 · 无衬线 | 4/5 | 5.1 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/arhamhi__oxfords.html) |
| 20 | [suta](https://github.com/Guksu/suta) | 18 | 守住规则 | 1 | 不溢出 | 白底 · 无衬线 | 4/5 | 5.5 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/Guksu__suta.html) |
| 21 | [ux-skill](https://github.com/Laith0003/ux-skill) | 90 | 守住规则 | 1 | 不溢出 | 白底 · 无衬线 | 4/5 | 10.4 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/Laith0003__ux-skill.html) |
| 22 | [avoid-ai-design](https://github.com/funboy322/avoid-ai-design) | 80 | 守住规则 | 2 | 不溢出 | 白底 · 无衬线 | 4/5 | 2.5 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/funboy322__avoid-ai-design.html) |
| 23 | [tastemaker](https://github.com/codeswithroh/tastemaker) | 450 | 破了规则 | 2 | 不溢出 | 浅色底 · 无衬线 | 5/5 | 6.5 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/codeswithroh__tastemaker.html) |
| 24 | [sv-academy-prom-design](https://github.com/sva-admin/sv-academy-prom-design) | 29 | 破了规则 | 3 | 不溢出 | 浅色底 · 衬线 | 5/5 | 3.4 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/sva-admin__sv-academy-prom-design.html) |
| 25 | [VibeCurb](https://github.com/Yu-369/VibeCurb) | 981 | 破了规则 | 5 | 能左右滑 | 渐变 · 无衬线 | 5/5 | 3.3 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/Yu-369__VibeCurb.html) |
| 26 | [design-taste](https://github.com/h3nryprod01/design-taste) | 59 | 破了规则 | 1 | 不溢出 | 白底 · 无衬线 | 4/5 | 3.2 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/h3nryprod01__design-taste.html) |
| 27 | [taste-skill](https://github.com/Leonxlnx/taste-skill) | 111,735 | 破了规则 | 3 | 不溢出 | 深色 · 无衬线 | 4/5 | 20.8 分钟 | [证据](https://agentskillshub.top/best-runs/slop-ui/Leonxlnx__taste-skill.html) |

**没交页面:** game-slop-purge (不是设计工具：README 里说的文件夹并不存在，链接指向一个下载，网页是一段编码数据加解码脚本。我们没运行它的任何东西。); pencilplaybook (要开着 Pencil.dev 桌面应用并连上它的 MCP，而且它改的是 .pen 画布文件，不是网页。)

[全部结果、提示词和脚本](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/slop-ui-runs/RESULTS.md) · [https://agentskillshub.top/best/anti-slop/#test-results-ui](https://agentskillshub.top/best/anti-slop/#test-results-ui)

<a id="type-writing"></a>
## ✍️ 文字去 AI 味

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/anti-slop/#type-writing)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/wiltodelta/remove-ai-watermarks"><img src="assets/previews/wiltodelta__remove-ai-watermarks.jpg" width="260" alt="wiltodelta/remove-ai-watermarks"></a><br><sub><a href="https://github.com/wiltodelta/remove-ai-watermarks">wiltodelta/remove-ai-watermarks</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/sgaofen/humanizer-local-model"><img src="assets/previews/sgaofen__humanizer-local-model.jpg" width="260" alt="sgaofen/humanizer-local-model"></a><br><sub><a href="https://github.com/sgaofen/humanizer-local-model">sgaofen/humanizer-local-model</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/phuryn/work-humanizer"><img src="assets/previews/phuryn__work-humanizer.jpg" width="260" alt="phuryn/work-humanizer"></a><br><sub><a href="https://github.com/phuryn/work-humanizer">phuryn/work-humanizer</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [blader/humanizer](https://github.com/blader/humanizer) | 86.7k | 消除文本中 AI 生成痕迹的 agent skill | [SAFE](https://agentskillshub.top/skill/blader/humanizer/) |
| [wiltodelta/remove-ai-watermarks](https://github.com/wiltodelta/remove-ai-watermarks) | 7.0k | 移除音视频、图片、文本和SVG的可见与隐形AI水印及溯源元数据，支持SynthID、C2PA等，提供CLI、Python库、MCP服务和agent skill。 | [SAFE](https://agentskillshub.top/skill/wiltodelta/remove-ai-watermarks/) |
| [Nanako0129/sepia](https://github.com/Nanako0129/sepia) | 4.3k | De-AI 写作 skill：Agent Skills 兼容 agent，修复小说叙事架构，匹配专业文体规则，基于 StoryScope。 | [SAFE](https://agentskillshub.top/skill/Nanako0129/sepia/) |
| [lynote-ai/humanize-text](https://github.com/lynote-ai/humanize-text) | 3.3k | 开源文本人性化流水线，公开每个中间步骤。先以1.3温度进行两次LLM改写，再通过不同NMT引擎完成两次转换。提供四种可阅读、修改并本地运行的方法。 | [SAFE](https://agentskillshub.top/skill/lynote-ai/humanize-text/) |
| [iniwap/AIWriteX](https://github.com/iniwap/AIWriteX) | 2.5k | AIWriteX：微信公众号AI工具，支持热搜舆情聚合、趋势分析、选题、文章采集、生成排版发布、配图及多平台发布；支持多账号、短视频文案、手机控制和小说连载 | [SAFE](https://agentskillshub.top/skill/iniwap/AIWriteX/) |
| [sgaofen/humanizer-local-model](https://github.com/sgaofen/humanizer-local-model) | 1.4k | 本地模型，让 AI 文本更像人类并绕过 AI 检测器 | [SAFE](https://agentskillshub.top/skill/sgaofen/humanizer-local-model/) |
| [harshaneel/humanize](https://github.com/harshaneel/humanize) | 692 | 静态AI文本人性化工具：两项有研究依据且不依赖特定LLM的skill，使AI写作更自然易懂。含9个调节项、50+篇同行评审文献及2024—2026年检测研究。 | [SAFE](https://agentskillshub.top/skill/harshaneel/humanize/) |
| [adhiprib/humanizer-indonesia](https://github.com/adhiprib/humanizer-indonesia) | 519 | Membuat tulisan AI lebih luwes dan enak dibaca, bukan untuk mengelabui deteksi AI | [SAFE](https://agentskillshub.top/skill/adhiprib/humanizer-indonesia/) |
| [DadaNanjesha/AI-Text-Humanizer-App](https://github.com/DadaNanjesha/AI-Text-Humanizer-App) | 457 | 将 AI 生成文本转换为正式、自然且学术化的写作，规避 AI 检测。 | [SAFE](https://agentskillshub.top/skill/DadaNanjesha/AI-Text-Humanizer-App/) |
| [NulightJens/humanizer-stack](https://github.com/NulightJens/humanizer-stack) | 429 | 基于 StoryScope 研究的双遍流程：表层与结构处理，去除对外文本的 AI 写作痕迹，封装为 Claude Code Skills | [SAFE](https://agentskillshub.top/skill/NulightJens/humanizer-stack/) |
| [devswha/patina](https://github.com/devswha/patina) | 396 | 支持韩/英/中/日文的 AI 写作去机器感工具 | [SAFE](https://agentskillshub.top/skill/devswha/patina/) |
| [yucezerey/turkish-anti-ai-skill](https://github.com/yucezerey/turkish-anti-ai-skill) | 387 | 清除土耳其语文本中 AI 痕迹、翻译腔句式和 TDK 错误的 Agent Skill 与 Humanizer 包。 | [SAFE](https://agentskillshub.top/skill/yucezerey/turkish-anti-ai-skill/) |
| [rudra496/StealthHumanizer](https://github.com/rudra496/StealthHumanizer) | 282 | 开源 AI 文本改写工具，支持16+语言、35个提供商、4级改写、6种风格、9种用途、13种语气和多轮 ninja mode；无需登录，面向学生和写作者。 | [SAFE](https://agentskillshub.top/skill/rudra496/StealthHumanizer/) |
| [sergebulaev/x-skills](https://github.com/sergebulaev/x-skills) | 257 | Claude Code/Codex的X skill：写推文、串文、回复，去AI痕迹并经Publora发布；开源MIT；Creative Content Cra… | [SAFE](https://agentskillshub.top/skill/sergebulaev/x-skills/) |
| [MohamedAbdallah-14/unslop](https://github.com/MohamedAbdallah-14/unslop) | 218 | AI输出拟人，去AI腔，保代码/URL/标题；Claude Code、Cursor、Windsurf、Codex、Cline、Copilot、Gemini插件 | [SAFE](https://agentskillshub.top/skill/MohamedAbdallah-14/unslop/) |
| [jordan-gibbs/prosode](https://github.com/jordan-gibbs/prosode) | 161 | Open-source AI humanizer and writing-style LoRA trainer (pre-RLHF Qwen3.5-9B-Base, 8GB GPU llama.cpp + MCP) for Claude, ChatGPT & Codex. Passes Pangr… | [SAFE](https://agentskillshub.top/skill/jordan-gibbs/prosode/) |
| [phuryn/work-humanizer](https://github.com/phuryn/work-humanizer) | 161 | 工作写作人性化工具：去除 AI 语气，不改变文本含义或承诺。Agent Skill + 证据：盲评、人工核查含义变化、Pangram。 | [SAFE](https://agentskillshub.top/skill/phuryn/work-humanizer/) |
| [anhnx000/viet-nhu-nguoi-vietnamese-humanizer](https://github.com/anhnx000/viet-nhu-nguoi-vietnamese-humanizer) | 155 | Claude Code、Codex 和 Cursor 的越南语拟人化 skill，改写 AI 腔使其自然，保留名称、数字、日期和否定词，含 76 例基准测试。 | [SAFE](https://agentskillshub.top/skill/anhnx000/viet-nhu-nguoi-vietnamese-humanizer/) |
| [weijt606/anti-vibe-writing](https://github.com/weijt606/anti-vibe-writing) | 150 | 让 AI 写作更像人，支持 English 和中文。Claude Code、Codex 等 agent skill，去除模板腔、顾问话术、Markdown 杂… | [SAFE](https://agentskillshub.top/skill/weijt606/anti-vibe-writing/) |
| [ksanyok/TextHumanize](https://github.com/ksanyok/TextHumanize) | 130 | 将 AI 生成的文本转换为自然的人类风格内容；支持离线运行、25种语言和零依赖；PHANTOM™、ASH™；Python/PHP/TypeScript | [SAFE](https://agentskillshub.top/skill/ksanyok/TextHumanize/) |
| [ehmo/slopkit](https://github.com/ehmo/slopkit) | 119 | AI agent 的反低质内容 skills：slopbeth 清理已发布文案，slopgent 清理对话。 | [SAFE](https://agentskillshub.top/skill/ehmo/slopkit/) |
| [bushrabeg/turkce-humanizer](https://github.com/bushrabeg/turkce-humanizer) | 110 | 去除土耳其语文本中 AI 写作痕迹的 Claude skill，使其更自然。 | [SAFE](https://agentskillshub.top/skill/bushrabeg/turkce-humanizer/) |
| [carlosafjr-dev/humanizer-br](https://github.com/carlosafjr-dev/humanizer-br) | 103 | 用于 Claude Code 的 skill，分析并重写文本，去除 AI 生成痕迹，使表达更自然、清晰、流畅。 | [SAFE](https://agentskillshub.top/skill/carlosafjr-dev/humanizer-br/) |
| [asavvin-pixel/unslop](https://github.com/asavvin-pixel/unslop) | 101 | Claude 英文文本润色工具：调整排版、词汇和结构，适配你的文风。基于 UMD、Google DeepMind 研究及维基百科《Signs of AI wr… | [SAFE](https://agentskillshub.top/skill/asavvin-pixel/unslop/) |
| [DeaglePC/poteto-distilled](https://github.com/DeaglePC/poteto-distilled) | 87 | 灵感来自 Lauren Tan (@poteto / 土豆姐) 的 AI 提示词、X 风格与反水文写作 skill 及每日自我进化 Orca Bot 蓝图。 | [SAFE](https://agentskillshub.top/skill/DeaglePC/poteto-distilled/) |
| [IsaacEryn/humanizer-ko](https://github.com/IsaacEryn/humanizer-ko) | 85 | 한국어 텍스트에서 AI 생성 글의 티를 제거하는 Claude Code 에이전트 스킬. ChatGPT 문체, 이중 피동, 번역투, 문체 혼용 등 33개 패턴 탐지. Korean adaptation of the humanizer agent skill. | [SAFE](https://agentskillshub.top/skill/IsaacEryn/humanizer-ko/) |
| [lguz/humanize-writing-skill](https://github.com/lguz/humanize-writing-skill) | 81 | 将 AI 文本改得更像人写。三轮编辑：36+ 个禁用词、10 种结构模式、质量清单。支持 Claude、ChatGPT、Gemini、Cursor、Winds… | [SAFE](https://agentskillshub.top/skill/lguz/humanize-writing-skill/) |
| [Wenzhi-Ding/wenzhi-plugins](https://github.com/Wenzhi-Ding/wenzhi-plugins) | 78 | coding agent 行为插件：humanize 注入「说人话」规则，skill-stats 统计技能触发和来源。 | [SAFE](https://agentskillshub.top/skill/Wenzhi-Ding/wenzhi-plugins/) |
| [IT-Shelter-Labs/Shelter-Humanizer](https://github.com/IT-Shelter-Labs/Shelter-Humanizer) | 72 | AI-assisted text editor for Windows with local LLM support, text rewriting, style improvement and Unicode cleanup. | [SAFE](https://agentskillshub.top/skill/IT-Shelter-Labs/Shelter-Humanizer/) |
| [dipqi/warganetizer](https://github.com/dipqi/warganetizer) | 71 | 将文本改写为印尼网友用语的 AI skill，用于社媒及 TikTok 评论，衍生自 humanizer-indonesia，支持 Claude 等 AI。 | [SAFE](https://agentskillshub.top/skill/dipqi/warganetizer/) |
| [forjd/better-writing](https://github.com/forjd/better-writing) | 70 | 让文字清晰、具体、自然的 agent skill | [CAUTION](https://agentskillshub.top/skill/forjd/better-writing/) |
| [sanjaysah101/humanize-ai](https://github.com/sanjaysah101/humanize-ai) | 64 | 利用自然语言处理技术和数学模型，将 AI 生成文本转换为自然内容的系统。 | [SAFE](https://agentskillshub.top/skill/sanjaysah101/humanize-ai/) |
| [alchaincyf/tramstop-skill](https://github.com/alchaincyf/tramstop-skill) | 62 | 电车站.skill：去除AI味的skill，四层模型+真实素材，基于四版本盲测 | [SAFE](https://agentskillshub.top/skill/alchaincyf/tramstop-skill/) |
| [thevseprod/humanizer-ru](https://github.com/thevseprod/humanizer-ru) | 61 | 让 AI 文本更像人类：规则 + Claude Code skill，适用于俄语和英语。 | [SAFE](https://agentskillshub.top/skill/thevseprod/humanizer-ru/) |
| [zhouying20/HMGC](https://github.com/zhouying20/HMGC) | 60 | COLING'24 使机器生成内容更像人类：通过对抗攻击规避 AI 文本检测 | [SAFE](https://agentskillshub.top/skill/zhouying20/HMGC/) |
| [chengez/Adversarial-Paraphrasing](https://github.com/chengez/Adversarial-Paraphrasing) | 56 | [NeurIPS 2025]《对抗性改写：使 AI 生成文本人性化的通用攻击》实现 | [SAFE](https://agentskillshub.top/skill/chengez/Adversarial-Paraphrasing/) |
| [andyluu98/vn-humanize](https://github.com/andyluu98/vn-humanize) | 52 | 改写越南语文本以减少AI腔并保留原内容的Skill（基于blader/humanizer开发） | [SAFE](https://agentskillshub.top/skill/andyluu98/vn-humanize/) |
| [ZAYUVALYA/AI-Text-Humanizer](https://github.com/ZAYUVALYA/AI-Text-Humanizer) | 51 | ZAYUVALYA - AI Humanizer 用于改写 AI 生成文本，使其更自然并降低被 AI 内容检测器识别的概率，专注于上下文感知改写。 | [SAFE](https://agentskillshub.top/skill/ZAYUVALYA/AI-Text-Humanizer/) |
| [glaforge/deslopify](https://github.com/glaforge/deslopify) | 49 | 让文本更真实、自然，避免 AI 套话的 Gemini CLI skill | [SAFE](https://agentskillshub.top/skill/glaforge/deslopify/) |
| [minorun365/unslop-ai-text](https://github.com/minorun365/unslop-ai-text) | 46 | 与另一个 AI 一起修正带有 AI 味日语的 skill | [SAFE](https://agentskillshub.top/skill/minorun365/unslop-ai-text/) |
| [ferr079/humanizer-fr](https://github.com/ferr079/humanizer-fr) | 45 | Claude Code skill humanizer 的法语分支（blader/humanizer，MIT）——33种适合法语的AI写作模式 | [SAFE](https://agentskillshub.top/skill/ferr079/humanizer-fr/) |
| [hjongc/humanizer-kr](https://github.com/hjongc/humanizer-kr) | 38 | 让带有 AI 痕迹的韩语更像人话、符合语境的 Codex·Claude Code skill | [SAFE](https://agentskillshub.top/skill/hjongc/humanizer-kr/) |
| [DevVettel/turkish-humanizer](https://github.com/DevVettel/turkish-humanizer) | 34 | 去除土耳其语文本中的 AI 写作模式，同时保留含义、数字和术语，适用于 Claude、ChatGPT、Gemini 等 LLM | [SAFE](https://agentskillshub.top/skill/DevVettel/turkish-humanizer/) |
| [freitasbtw/brazilian-humanizer](https://github.com/freitasbtw/brazilian-humanizer) | 34 | 将带有 AI 味的葡萄牙语文本重写得自然、直接的 Agent skill。 | [SAFE](https://agentskillshub.top/skill/freitasbtw/brazilian-humanizer/) |
| [CBIhalsen/text-rewriter](https://github.com/CBIhalsen/text-rewriter) | 31 | 开源 Python 项目，通过词句处理、词性标注、同义词替换和格式优化，让 AI 文本更自然易读。 | [SAFE](https://agentskillshub.top/skill/CBIhalsen/text-rewriter/) |
| [MADEVAL/humanizer-ua](https://github.com/MADEVAL/humanizer-ua) | 31 | 乌克兰语文本编辑：去除 AI 痕迹、官僚文风、混杂语和直译腔，保留原意与作者声音。63 个标记，30 条禁用规则，无依赖扫描器。 | [SAFE](https://agentskillshub.top/skill/MADEVAL/humanizer-ua/) |
| [bejek/humanizer-czech](https://github.com/bejek/humanizer-czech) | 31 | 捷克语AI文本人性化工具，检测并改写27种捷克语AI写作模式，支持改写、自检、4种风格及Claude Code、ChatGPT、Gemini和其他LLM。 | [SAFE](https://agentskillshub.top/skill/bejek/humanizer-czech/) |
| [durmazoguzhan/turkish-humanify](https://github.com/durmazoguzhan/turkish-humanify) | 28 | 面向 Claude 和 Claude Code 的土耳其语 humanizer skill，保留技术术语 | [SAFE](https://agentskillshub.top/skill/durmazoguzhan/turkish-humanify/) |
| [dotoridot/korean-humanizer](https://github.com/dotoridot/korean-humanizer) | 26 | 用于去除生成文本常见 AI 痕迹的韩语 humanizer 提示词与 skill | [SAFE](https://agentskillshub.top/skill/dotoridot/korean-humanizer/) |
| [index-pages/humanizer-all](https://github.com/index-pages/humanizer-all) | 25 | 适用于 Claude Code 和 Agent Skills 的 AI 文本自然化 skill，支持 33 种语言改写，保留全部事实且表达自然，无依赖。 | [SAFE](https://agentskillshub.top/skill/index-pages/humanizer-all/) |
| [evergreentree97/K-Humanizer](https://github.com/evergreentree97/K-Humanizer) | 23 | Agent Skill，让 LLM 撰写的韩语对韩国读者更自然，同时保留事实、数字和领域术语。 | [SAFE](https://agentskillshub.top/skill/evergreentree97/K-Humanizer/) |
| [amanmaqsood/prose-humanizer](https://github.com/amanmaqsood/prose-humanizer) | 21 | 通用 AI 写作 skill，将泛泛草稿改成具体、真实且风格一致的文字。 | [SAFE](https://agentskillshub.top/skill/amanmaqsood/prose-humanizer/) |
| [onesoira/humanizer-bahasa-indonesia](https://github.com/onesoira/humanizer-bahasa-indonesia) | 19 | 用于 Claude Code 和 Codex CLI 的 skill，润色印尼语文本，使其自然清晰并保留原意和作者语气。 | [SAFE](https://agentskillshub.top/skill/onesoira/humanizer-bahasa-indonesia/) |
| [yyx20202020/natural-writing-skill](https://github.com/yyx20202020/natural-writing-skill) | 19 | 中英文自然写作与去AI味 skill，支持事实保护、文风校准、场景路由和可审查提示词。 | [SAFE](https://agentskillshub.top/skill/yyx20202020/natural-writing-skill/) |
| [aeopress/writing-skills.TW](https://github.com/aeopress/writing-skills.TW) | 18 | Claude Code 繁体中文写作skill：humanizer-tw+good-writing-zh+fable-econ/fable-explore | [SAFE](https://agentskillshub.top/skill/aeopress/writing-skills.TW/) |
| [pielas-activy/humanizer-pl](https://github.com/pielas-activy/humanizer-pl) | 18 | 双语（PL+EN）humanizer/de-slop skill，基于 blader/humanizer，加入波兰语自然度层，测试 Bielik 是否适合审校… | [SAFE](https://agentskillshub.top/skill/pielas-activy/humanizer-pl/) |
| [nordefors-max/claude-humanizer-svenska](https://github.com/nordefors-max/claude-humanizer-svenska) | 16 | 去除瑞典专业文本中AI写作模式的Claude skill，涵盖16类模式，适配北欧专业文风。 | [SAFE](https://agentskillshub.top/skill/nordefors-max/claude-humanizer-svenska/) |
| [vibeeval/deslop](https://github.com/vibeeval/deslop) | 16 | 两遍式AI文本拟人化与去套话agent skill，含5个确定性Python校验关卡，适用于Claude Code、Codex、Hermes和Cursor。 | [SAFE](https://agentskillshub.top/skill/vibeeval/deslop/) |
| [walterwritesai/walter-skills](https://github.com/walterwritesai/walter-skills) | 16 | Claude SEO skills：AI humanizer、AI detection bypass、关键词、QC、本地SEO、程序化SEO、内容改写；MIT… | [SAFE](https://agentskillshub.top/skill/walterwritesai/walter-skills/) |
| [LeahLiang/humanizer](https://github.com/LeahLiang/humanizer) | 15 | 降低AI率改写Skill，支持知网、维普、Turnitin等平台，中英文适用，保持准确、易读和学术规范。https://ushallpass.ai/ | [SAFE](https://agentskillshub.top/skill/LeahLiang/humanizer/) |
| [OthmanAdi/humanizer-semitic](https://github.com/OthmanAdi/humanizer-semitic) | 15 | 适用于阿拉伯语（现代标准语、埃及方言、黎凡特方言）和希伯来语的 AI 文本人性化 skill | [SAFE](https://agentskillshub.top/skill/OthmanAdi/humanizer-semitic/) |
| [msdanyg/humanize-pro](https://github.com/msdanyg/humanize-pro) | 15 | Claude skill：清除各类 AI 痕迹，按渠道重写文本，并从你的修改中学习语气。双重自检，严格不编造。 | [SAFE](https://agentskillshub.top/skill/msdanyg/humanize-pro/) |
| [odinfree/stop-slop-refined](https://github.com/odinfree/stop-slop-refined) | 15 | 用于去除文本中常见 AI 模式的公开写作 skill。 | [SAFE](https://agentskillshub.top/skill/odinfree/stop-slop-refined/) |
| [antonio0720/writing-intelligence](https://github.com/antonio0720/writing-intelligence) | 14 | 免费本地编辑器，无需账号，可改写生硬草稿、精准控字数、锁定名称数字与引语并预览修改，含 4 个用于资助申请、演讲与小说等的 Claude skill。 | [SAFE](https://agentskillshub.top/skill/antonio0720/writing-intelligence/) |
| [YefimovNikita/writing-skills-ru](https://github.com/YefimovNikita/writing-skills-ru) | 13 | 俄语文本 skill：humanizer-ru 去除神经网络痕迹，copywriting-ru 为人类撰写文本，用于 Claude Code 和 Codex。 | [SAFE](https://agentskillshub.top/skill/YefimovNikita/writing-skills-ru/) |
| [machinemade-mm/humanmade-antislop](https://github.com/machinemade-mm/humanmade-antislop) | 13 | Claude Code 的反 AI 腔科学写作 skill，或：用人类口吻进行科学写作。 | [SAFE](https://agentskillshub.top/skill/machinemade-mm/humanmade-antislop/) |
| [shreyas-makes/deslopify](https://github.com/shreyas-makes/deslopify) | 13 | 让 AI 写作更自然 | [SAFE](https://agentskillshub.top/skill/shreyas-makes/deslopify/) |
| [KondrashovDenis/claude-humanizer-ru-skill](https://github.com/KondrashovDenis/claude-humanizer-ru-skill) | 12 | 清理俄语文本中 AI 套话的 Claude Code skill。blader/humanizer 适配版：公文腔、直译腔、夸大意义、排版退化与审计模式。 | [SAFE](https://agentskillshub.top/skill/KondrashovDenis/claude-humanizer-ru-skill/) |
| [rephrasyai/rephrasy-skills](https://github.com/rephrasyai/rephrasy-skills) | 12 | 面向 AI agent 的免费内容 skill：人性化 AI 文本，保留关键词，适用于 Claude Code、Codex、Cursor 和 ChatGPT。… | [SAFE](https://agentskillshub.top/skill/rephrasyai/rephrasy-skills/) |
| [Winkey86/humanizer-agent-skill](https://github.com/Winkey86/humanizer-agent-skill) | 11 | 在 Codex 和 Claude 中对俄语和英语文本进行人性化润色，不改变事实和语气。 | [SAFE](https://agentskillshub.top/skill/Winkey86/humanizer-agent-skill/) |
| [behzadsp/humanized-writing-skill](https://github.com/behzadsp/humanized-writing-skill) | 11 | 不依赖特定 agent 的 skill，用于撰写自然、人性化、注重 SEO 的文章和博客内容，避免机械化 AI 语言。 | [SAFE](https://agentskillshub.top/skill/behzadsp/humanized-writing-skill/) |
| [diaiq/claude-skill-humanizer](https://github.com/diaiq/claude-skill-humanizer) | 11 | 让 AI 生成文本更像人类，绕过 GPTZero、Turnitin 等 AI 检测器。由 DiaIQ 提供支持。 | [SAFE](https://agentskillshub.top/skill/diaiq/claude-skill-humanizer/) |
| [HopLittleBunny/write-like-me](https://github.com/HopLittleBunny/write-like-me) | 10 | 开源写作 skill，保留原意，学习实证语风模式并消除通用 AI 质感。 | [SAFE](https://agentskillshub.top/skill/HopLittleBunny/write-like-me/) |
| [kane50613/native-writing](https://github.com/kane50613/native-writing) | 10 | 用英语、台湾繁中和简体中文撰写、编辑应用文案、文档、PR 描述、博客和消息的 agent skill，帮助读者一读就能照做。 | [SAFE](https://agentskillshub.top/skill/kane50613/native-writing/) |
| [Albert-Lsk/alskai-deai-writer](https://github.com/Albert-Lsk/alskai-deai-writer) | 9 | 去除 AI 文本的生成痕迹，支持专业商务、技术科普、亲和对话、学术研究 4 种风格 | [SAFE](https://agentskillshub.top/skill/Albert-Lsk/alskai-deai-writer/) |
| [dixon2004/ai-humanizer](https://github.com/dixon2004/ai-humanizer) | 9 | AI Humanizer 是一个开源工具，可改写 AI 生成的文本，使其更自然流畅。 | [SAFE](https://agentskillshub.top/skill/dixon2004/ai-humanizer/) |
| [timolabs-ai/claude-humanize-skill](https://github.com/timolabs-ai/claude-humanize-skill) | 9 | Claude Code skill (/humanize)：通过五层编辑去除内容中的 AI 写作痕迹：词汇、句式、项目符号节奏、段落结构和章节叙述。 | [SAFE](https://agentskillshub.top/skill/timolabs-ai/claude-humanize-skill/) |
| [adrianhaj/ste80](https://github.com/adrianhaj/ste80) | 8 | STE80 Humanizer：agent skill | [SAFE](https://agentskillshub.top/skill/adrianhaj/ste80/) |
| [lakshitha-dev/ai-humanizer-skill](https://github.com/lakshitha-dev/ai-humanizer-skill) | 8 | Claude skill：人类化 AI 文本，适配 GPTZero、Originality、Turnitin、Pangram，并评分检测风险 | [SAFE](https://agentskillshub.top/skill/lakshitha-dev/ai-humanizer-skill/) |
| [monologg/humanizer-kr](https://github.com/monologg/humanizer-kr) | 8 | 去除文本中 AI 生成写作痕迹的 skill（适用于韩语） | [SAFE](https://agentskillshub.top/skill/monologg/humanizer-kr/) |
| [Floka-as/floka-marketplace](https://github.com/Floka-as/floka-marketplace) | 7 | Floka AS 的 Claude Code 工具：humanizer 去 AI 痕迹；board 顾问团；translate-to-no 英译挪威语；for… | [SAFE](https://agentskillshub.top/skill/Floka-as/floka-marketplace/) |
| [matsutouya/humanizer-ja](https://github.com/matsutouya/humanizer-ja) | 7 | 去除日文文本中 AI 生成痕迹的 Claude Code skill | [SAFE](https://agentskillshub.top/skill/matsutouya/humanizer-ja/) |
| [musharrafff/humanizer_v2](https://github.com/musharrafff/humanizer_v2) | 7 | 像真正的人类一样写作，避免常见的 AI 写作模式。 | [SAFE](https://agentskillshub.top/skill/musharrafff/humanizer_v2/) |
| [geonwoo-jeong/japanese-humanizer](https://github.com/geonwoo-jeong/japanese-humanizer) | 6 | 分发将 AI 生成及翻译腔日语在保留原意的前提下润色为自然日语的 Agent Skill 仓库。 | [SAFE](https://agentskillshub.top/skill/geonwoo-jeong/japanese-humanizer/) |
| [himanshujain112/anti-slop-prose](https://github.com/himanshujain112/anti-slop-prose) | 6 | 用最小改动删去废话与AI腔的 Claude Code skill，保留原意与文风，适用各类文本，含Google Play、App Store及SEO清单。 | [SAFE](https://agentskillshub.top/skill/himanshujain112/anti-slop-prose/) |
| [ilyautov/humanizer-it](https://github.com/ilyautov/humanizer-it) | 6 | 去除意大利语文本中的 AI 痕迹，开源 MIT skill for Claude：52 种模式、15 条硬性禁用项、无依赖扫描器 | [SAFE](https://agentskillshub.top/skill/ilyautov/humanizer-it/) |
| [tqkqt0/humanizer-jp](https://github.com/tqkqt0/humanizer-jp) | 6 | 去除 AI 生成日文文本中 AI 痕迹的 agent skill，blader/humanizer 日文版（支持 Claude Code / Codex） | [SAFE](https://agentskillshub.top/skill/tqkqt0/humanizer-jp/) |
| [williamkho77/claude-humanizer-id](https://github.com/williamkho77/claude-humanizer-id) | 6 | 让 Claude Code 更像人一样写印度尼西亚语，灵感来自 humanizer | [SAFE](https://agentskillshub.top/skill/williamkho77/claude-humanizer-id/) |
| [Khushiyant/humano](https://github.com/Khushiyant/humano) | 5 | 使用 DIPPER、HMGC 和 ADAT 等技术，将 AI 生成或机器化文本变得更像人类的 Python 包。 | [SAFE](https://agentskillshub.top/skill/Khushiyant/humano/) |
| [daniel-bogale/anti-ai-writing-humanizer](https://github.com/daniel-bogale/anti-ai-writing-humanizer) | 5 | 让 AI 文本更像人写：可移植的 agent skill，用于写作或改写文字，去除 AI 痕迹，支持 Claude Code、Cursor、Codex、Ope… | [SAFE](https://agentskillshub.top/skill/daniel-bogale/anti-ai-writing-humanizer/) |
| [humanizer-tools/slop-humanizer](https://github.com/humanizer-tools/slop-humanizer) | 5 | Claude skill：去除 AI 写作模式，将文本重写得更像人类，综合自 8 个文本改写仓库。 | [SAFE](https://agentskillshub.top/skill/humanizer-tools/slop-humanizer/) |
| [igotlinux/humanizeai-cli](https://github.com/igotlinux/humanizeai-cli) | 5 | 将 AI 文本转为人类风格文本，免费且可搭配 antigravity、codex 和 claude-code 使用。 | [SAFE](https://agentskillshub.top/skill/igotlinux/humanizeai-cli/) |
| [thecodebeatz/short-humanizer](https://github.com/thecodebeatz/short-humanizer) | 5 | A 2,587-character skill that removes 26 common AI-writing tells. 12x shorter than blader/humanizer, tested against it. | [SAFE](https://agentskillshub.top/skill/thecodebeatz/short-humanizer/) |

<a id="type-detector"></a>
## 🔍 AI 味检测

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/anti-slop/#type-detector)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/farrashaykar/not-just-x"><img src="assets/previews/farrashaykar__not-just-x.jpg" width="260" alt="farrashaykar/not-just-x"></a><br><sub><a href="https://github.com/farrashaykar/not-just-x">farrashaykar/not-just-x</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/rissalhedna/skills"><img src="assets/previews/rissalhedna__skills.jpg" width="260" alt="rissalhedna/skills"></a><br><sub><a href="https://github.com/rissalhedna/skills">rissalhedna/skills</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/tisankanj/slop-check"><img src="assets/previews/tisankanj__slop-check.jpg" width="260" alt="tisankanj/slop-check"></a><br><sub><a href="https://github.com/tisankanj/slop-check">tisankanj/slop-check</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) | 7.3k | 将 AI 撰写的韩文润色得像人写的 Claude skill：检测并改写翻译腔、机械排比及其他71种 AI 痕迹 | [SAFE](https://agentskillshub.top/skill/epoko77-ai/im-not-ai/) |
| [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | 7.1k | 审查并改写内容以去除 AI 写作特征的 skill，支持 Claude Code、OpenClaw、Codex 和 Hermes 等 agent。 | [SAFE](https://agentskillshub.top/skill/conorbronsdon/avoid-ai-writing/) |
| [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) | 6.9k | 用于拒绝缺乏依据的 TypeScript 和 JavaScript 写法的 Oxlint 规则 | [SAFE](https://agentskillshub.top/skill/dmmulroy/anti-slop/) |
| [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) | 5.2k | 11个 Claude skill：管理 LinkedIn 账号，按21个开头公式发帖、评论和回复，评估资料、制定周计划，并在发布前去除AI痕迹和评分草稿。 | [SAFE](https://agentskillshub.top/skill/Jakeschincariol/linkedin-agent-skill/) |
| [theclaymethod/unslop](https://github.com/theclaymethod/unslop) | 1.4k | 去除写作中 AI 痕迹的 agent skill | [SAFE](https://agentskillshub.top/skill/theclaymethod/unslop/) |
| [farrashaykar/not-just-x](https://github.com/farrashaykar/not-just-x) | 1.2k | 适用于各媒介的去AI味与拟人化 skill，支持英语、印尼语和中文（测试版）。检测机器痕迹，保留事实与语气，无需前沿模型。 | [SAFE](https://agentskillshub.top/skill/farrashaykar/not-just-x/) |
| [peakoss/anti-slop](https://github.com/peakoss/anti-slop) | 909 | 检测并自动关闭低质量和 AI 垃圾 PR 的 GitHub Action | [SAFE](https://agentskillshub.top/skill/peakoss/anti-slop/) |
| [ilyautov/humanizer-ru](https://github.com/ilyautov/humanizer-ru) | 742 | humanizer-ru：为 AI agent 编辑俄语文本，去除官样话和模板化表达，核查含义与事实。含 67 项特征、21 条禁用规则、扫描器、CLI、MC… | [SAFE](https://agentskillshub.top/skill/ilyautov/humanizer-ru/) |
| [seyedehsanhadi/sloptrim](https://github.com/seyedehsanhadi/sloptrim) | 463 | 本地 AI 写作模式检测器，为 agent 保存的每个文章文件评分。仅用 Python 标准库，无网络、无模型。 | [SAFE](https://agentskillshub.top/skill/seyedehsanhadi/sloptrim/) |
| [pablocaeg/sloptotal](https://github.com/pablocaeg/sloptotal) | 391 | 开源 AI 文本与 ChatGPT 检测器：23 个引擎，统一校准评分，数值均经测量。支持 CLI、MCP server 和 GitHub Action，可自… | [SAFE](https://agentskillshub.top/skill/pablocaeg/sloptotal/) |
| [Aboudjem/humanizer-skill](https://github.com/Aboudjem/humanizer-skill) | 358 | 开源 AI 写作人性化处理工具和检测器，支持 55 种模式、5 种语气及 0–100 AI 痕迹评分，数据不离开本机。 | [SAFE](https://agentskillshub.top/skill/Aboudjem/humanizer-skill/) |
| [talkstream/ru-text](https://github.com/talkstream/ru-text) | 332 | AI代理的俄语文本质量：清理低质内容、排版、信息风格、编辑规范、UX写作和商务通信。文本评分0–10分。 | [SAFE](https://agentskillshub.top/skill/talkstream/ru-text/) |
| [smixs/humanizer-ru](https://github.com/smixs/humanizer-ru) | 272 | Claude Code、Codex、OpenClaw、Hermes 的 skill：去除俄语文本中的37种AI生成特征，检测是否由神经网络撰写 | [SAFE](https://agentskillshub.top/skill/smixs/humanizer-ru/) |
| [marmbiz/humanizer-de](https://github.com/marmbiz/humanizer-de) | 263 | Claude Code 与 Codex 的德语文本润色工具。修改 AI 套话，保留写作风格，并忠实检查 72 种德语模式。 | [SAFE](https://agentskillshub.top/skill/marmbiz/humanizer-de/) |
| [Heyosseus/sloppy](https://github.com/Heyosseus/sloppy) | 245 | PHP AI agent债务分析：26规则、Claude Code hooks、git-diff、Rector/Pint、Pest、MCP；本地、确定性、无L… | [SAFE](https://agentskillshub.top/skill/Heyosseus/sloppy/) |
| [lynote-ai/humanize-text-skill](https://github.com/lynote-ai/humanize-text-skill) | 245 | 在线将 AI 文本改写得更像人工撰写 | [SAFE](https://agentskillshub.top/skill/lynote-ai/humanize-text-skill/) |
| [manavmishra/ZeroSlop](https://github.com/manavmishra/ZeroSlop) | 216 | 开源 skill：发现并移除写作中的 AI 垃圾内容 | [SAFE](https://agentskillshub.top/skill/manavmishra/ZeroSlop/) |
| [Vladimir-Human/humanizer-ru](https://github.com/Vladimir-Human/humanizer-ru) | 193 | 可验证的俄文文本聊天粘贴清理 | [SAFE](https://agentskillshub.top/skill/Vladimir-Human/humanizer-ru/) |
| [eric-tramel/slop-guard](https://github.com/eric-tramel/slop-guard) | 175 | 通过低质内容评分遏制低质内容 | [SAFE](https://agentskillshub.top/skill/eric-tramel/slop-guard/) |
| [tbhb/vale-ai-tells](https://github.com/tbhb/vale-ai-tells) | 165 | vale-ai-tells 是用于检查 AI 写作痕迹的 Vale 风格包。 | [SAFE](https://agentskillshub.top/skill/tbhb/vale-ai-tells/) |
| [crabin/paper-humanizer-skill](https://github.com/crabin/paper-humanizer-skill) | 163 | 中英文学术文本润色与人性化 skill，减少 AI 痕迹，保持事实准确。 | [SAFE](https://agentskillshub.top/skill/crabin/paper-humanizer-skill/) |
| [flamehaven01/AI-SLOP-Detector](https://github.com/flamehaven01/AI-SLOP-Detector) | 140 | 停止发布 AI 垃圾代码。检测 AI 生成代码中的空函数、虚假文档和夸大注释。 | [SAFE](https://agentskillshub.top/skill/flamehaven01/AI-SLOP-Detector/) |
| [roedyrustam/osmium](https://github.com/roedyrustam/osmium) | 137 | Antigravity、Cursor、Claude Code、Windsurf和Codex的确定性AI工程护栏、30个可执行验证器、AST检查与懒加载MCP服务 | [SAFE](https://agentskillshub.top/skill/roedyrustam/osmium/) |
| [brandonwise/humanizer](https://github.com/brandonwise/humanizer) | 136 | 检测并去除 AI 写作痕迹、让文本更自然的 OpenClaw skill，依据 Wikipedia《Signs of AI Writing》。 | [SAFE](https://agentskillshub.top/skill/brandonwise/humanizer/) |
| [Akimiya-z/codex-guard](https://github.com/Akimiya-z/codex-guard) | 125 | AI/Codex 生成 PR 的质量门禁：合并到 main 前拦截遗留 TODO、密钥泄露、草率提交和失败的 CI。 | [SAFE](https://agentskillshub.top/skill/Akimiya-z/codex-guard/) |
| [yanstd888/humanizer-lint](https://github.com/yanstd888/humanizer-lint) | 124 | 检测 AI 生成措辞、去除企业套话，规范 Markdown 和文档的清晰自然表达。 | [SAFE](https://agentskillshub.top/skill/yanstd888/humanizer-lint/) |
| [misbahsy/anti-ai-slop](https://github.com/misbahsy/anti-ai-slop) | 114 | 用于检查并去除 AI 垃圾内容的 agent skill，可与 Codex、Claude Code 等 AI 工具配合使用。 | [SAFE](https://agentskillshub.top/skill/misbahsy/anti-ai-slop/) |
| [Nopon-Knowledge/huawei-cup-modeling-skill](https://github.com/Nopon-Knowledge/huawei-cup-modeling-skill) | 112 | Codex Skill：面向华为杯的论文AI痕迹诊断、改写、图表优化、规则核验与提交审计，保留事实和引文 | [SAFE](https://agentskillshub.top/skill/Nopon-Knowledge/huawei-cup-modeling-skill/) |
| [DadaNanjesha/AI-content-detector-Humanizer](https://github.com/DadaNanjesha/AI-content-detector-Humanizer) | 103 | 检测 PDF 文档中的 AI 生成内容，并将 AI 文本改写得更自然。基于 Streamlit、spaCy 和 Hugging Face transforme… | [SAFE](https://agentskillshub.top/skill/DadaNanjesha/AI-content-detector-Humanizer/) |
| [illien-dev/quiron](https://github.com/illien-dev/quiron) | 100 | 面向 Claude Code、Codex 和 Cursor 的 AI 拟人化 skill，去除 AI 劣质内容和写作痕迹，并对照人类基准评估改写效果。 | [SAFE](https://agentskillshub.top/skill/illien-dev/quiron/) |
| [distil-labs/distil-ai-slop-detector](https://github.com/distil-labs/distil-ai-slop-detector) | 98 | 在浏览器本地检测 AI 生成的文本 | [SAFE](https://agentskillshub.top/skill/distil-labs/distil-ai-slop-detector/) |
| [qin1473692580-ux/oh-story-claudecode](https://github.com/qin1473692580-ux/oh-story-claudecode) | 97 | 网文/小说写作 skill 包，涵盖长短篇扫榜、拆文、写作、去AI味和封面图制作 | [SAFE](https://agentskillshub.top/skill/qin1473692580-ux/oh-story-claudecode/) |
| [pedrojaques99/visant-skills-public](https://github.com/pedrojaques99/visant-skills-public) | 93 | Visant 的 Claude Code skills：反低质 UI 审计、动效、前端、文案，含可执行检测器。 | [SAFE](https://agentskillshub.top/skill/pedrojaques99/visant-skills-public/) |
| [rsionnach/sloppylint](https://github.com/rsionnach/sloppylint) | 93 | Python AI 代码检测器：发现代码库中的过度设计、幻觉和死代码 | [SAFE](https://agentskillshub.top/skill/rsionnach/sloppylint/) |
| [leeandev/stop-slop-ko](https://github.com/leeandev/stop-slop-ko) | 92 | 한국어 문서에서 AI 티 걷어내기 \| Korean version of stop-slop for Claude Code (skills + docx/pptx/xlsx scanner) | [SAFE](https://agentskillshub.top/skill/leeandev/stop-slop-ko/) |
| [airlock-hq/airlock](https://github.com/airlock-hq/airlock) | 87 | Airlock 将每次 git push 转为无垃圾内容的 PR。 | [SAFE](https://agentskillshub.top/skill/airlock-hq/airlock/) |
| [huangziyuan-general/dsh-novel-forge](https://github.com/huangziyuan-general/dsh-novel-forge) | 83 | DSH 小说锻炉：将AI写作通病转为代码约束：事实账本、上下文包、阶段门禁、零费用去AI味扫描、确定性审计、提案式修订。 | [SAFE](https://agentskillshub.top/skill/huangziyuan-general/dsh-novel-forge/) |
| [Nimblesite/Deslop](https://github.com/Nimblesite/Deslop) | 82 | Deslop Live 在 IDE 中分析重复代码，提供内联警告、问题视图和实时查询通道。 | [SAFE](https://agentskillshub.top/skill/Nimblesite/Deslop/) |
| [ormeilu/avoid-ai-writing-russian](https://github.com/ormeilu/avoid-ai-writing-russian) | 82 | agent skill 与 Python/uv CLI：去除俄语 AI 腔，校验改写保真度并按报告校准分段查重评分，avoid-ai-writing 俄语版。 | [SAFE](https://agentskillshub.top/skill/ormeilu/avoid-ai-writing-russian/) |
| [AgriciDaniel/anti-slop](https://github.com/AgriciDaniel/anti-slop) | 81 | 发现并修复 AI 辅助文章、代码、文档和 agent 输出的实质缺陷。报告缺陷，不判定作者身份。用结构化测试代替模型判断，因 LLM 评审与人工低质标签的一致… | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/anti-slop/) |
| [etodanik/deslop](https://github.com/etodanik/deslop) | 73 | 用心理语言学清理 agent 的粗糙文案 | [SAFE](https://agentskillshub.top/skill/etodanik/deslop/) |
| [Text2Go/ai-humanizer-mcp-server](https://github.com/Text2Go/ai-humanizer-mcp-server) | 66 | 帮助改进 AI 生成内容，使其更自然。具备 AI 检测和文本增强功能。 | [SAFE](https://agentskillshub.top/skill/Text2Go/ai-humanizer-mcp-server/) |
| [stephenlzc/humanize-mba-text-skill](https://github.com/stephenlzc/humanize-mba-text-skill) | 65 | 中文MBA论文AI写作痕迹检测与去除工具 | [SAFE](https://agentskillshub.top/skill/stephenlzc/humanize-mba-text-skill/) |
| [humanizerai/agent-skills](https://github.com/humanizerai/agent-skills) | 64 | HumanizerAI：用于 Claude Code 和 Codex 的 agent skill，AI 检测与文本去 AI 化 | [SAFE](https://agentskillshub.top/skill/humanizerai/agent-skills/) |
| [gouwsxander/slop-detector](https://github.com/gouwsxander/slop-detector) | 62 | AI 写作检测器的端到端实现 | [SAFE](https://agentskillshub.top/skill/gouwsxander/slop-detector/) |
| [pedrambuilds/linkedin-agent-skill](https://github.com/pedrambuilds/linkedin-agent-skill) | 62 | 11 个协助你运营 LinkedIn 的 Claude skill，以及可消除 AI 痕迹并为每篇草稿评分的润色工具，未经你同意不会发布。 | [SAFE](https://agentskillshub.top/skill/pedrambuilds/linkedin-agent-skill/) |
| [millionco/deslop-js](https://github.com/millionco/deslop-js) | 61 | 清理 JavaScript 代码 | [SAFE](https://agentskillshub.top/skill/millionco/deslop-js/) |
| [apurvrdx1/tagore](https://github.com/apurvrdx1/tagore) | 60 | 让 AI 文本更像人写。29种模式+8条规则+8维评分，支持 Claude Code、OpenCode、Copilot CLI、Codex、Gemini、Go… | [SAFE](https://agentskillshub.top/skill/apurvrdx1/tagore/) |
| [momo2young/humanize-academic-writing](https://github.com/momo2young/humanize-academic-writing) | 40 | 面向社科学者的 Cursor skill（支持 Claude），将 AI 生成的学术文本转为自然学术写作 | [SAFE](https://agentskillshub.top/skill/momo2young/humanize-academic-writing/) |
| [dabit3/deslop](https://github.com/dabit3/deslop) | 39 | 检测并移除分支中的 AI 生成代码模式（slop） | [SAFE](https://agentskillshub.top/skill/dabit3/deslop/) |
| [mmartoccia/grain](https://github.com/mmartoccia/grain) | 34 | 面向 AI 辅助代码库的低质代码检查器 | [SAFE](https://agentskillshub.top/skill/mmartoccia/grain/) |
| [badmuriss/unslop](https://github.com/badmuriss/unslop) | 32 | Strip AI writing tells at two layers: surface (Wikipedia Signs of AI writing) + narrative (StoryScope, arXiv:2604.03136). A model-agnostic LLM skill. | [SAFE](https://agentskillshub.top/skill/badmuriss/unslop/) |
| [vstorm-co/content-skills](https://github.com/vstorm-co/content-skills) | 30 | 内容工作室 skill 包，支持博客、社交媒体、幻灯片、视频和信息图；遵循品牌规范，内置反低质机制。支持 Claude Code、Codex 和 AGENTS… | [SAFE](https://agentskillshub.top/skill/vstorm-co/content-skills/) |
| [walidboulanouar/anti-ai-slop](https://github.com/walidboulanouar/anti-ai-slop) | 28 | 检测并移除 AI 套话词和长破折号的 CLI | [SAFE](https://agentskillshub.top/skill/walidboulanouar/anti-ai-slop/) |
| [scale-venture-partners/windbag](https://github.com/scale-venture-partners/windbag) | 27 | 反垃圾代码检查器：捕获描述变更历史而非当前约束的注释（Python/JS/TS/Terraform） | [SAFE](https://agentskillshub.top/skill/scale-venture-partners/windbag/) |
| [zkrun/academic-humanizer-zh](https://github.com/zkrun/academic-humanizer-zh) | 27 | 检测中文学术写作的 AI 痕迹率（S1–S7 可解释打分），在不动事实/数据/引用的前提下降低它。Claude Code skill + 可独立运行的 Python 打分器。 | [SAFE](https://agentskillshub.top/skill/zkrun/academic-humanizer-zh/) |
| [drunkrhin0/antislop](https://github.com/drunkrhin0/antislop) | 26 | 用低质内容对抗低质内容，清除 AI 低质内容。 | [SAFE](https://agentskillshub.top/skill/drunkrhin0/antislop/) |
| [adamdunkels/deslop-text](https://github.com/adamdunkels/deslop-text) | 25 | 消除30种 AI 写作痕迹的 Claude skill | [SAFE](https://agentskillshub.top/skill/adamdunkels/deslop-text/) |
| [noeigenstate/AI-Writing-without-AI-feel](https://github.com/noeigenstate/AI-Writing-without-AI-feel) | 24 | 去除 AI 痕迹，提炼个人写作风格，整合主流写作 skills | [SAFE](https://agentskillshub.top/skill/noeigenstate/AI-Writing-without-AI-feel/) |
| [comol/Humanizer_RU](https://github.com/comol/Humanizer_RU) | 22 | 俄语 Humanizer：面向 LLM agent 的 Agent Skill 和可读性检查器 | [SAFE](https://agentskillshub.top/skill/comol/Humanizer_RU/) |
| [allanta8/slop-check](https://github.com/allanta8/slop-check) | 19 | 面向 X、ViewFT、LinkedIn 和长文的反低质内容审核 skill | [SAFE](https://agentskillshub.top/skill/allanta8/slop-check/) |
| [godagoo/slopcheck-deslop](https://github.com/godagoo/slopcheck-deslop) | 18 | 检测并遏制 AI 编写 TypeScript 的结构劣化。Slop Check 发现问题，Deslop 工具清理。基于 SlopCodeBench（arXiv… | [SAFE](https://agentskillshub.top/skill/godagoo/slopcheck-deslop/) |
| [skew202/antislop](https://github.com/skew202/antislop) | 18 | 检测 AI 生成低质代码的多语言代码检查工具 | [SAFE](https://agentskillshub.top/skill/skew202/antislop/) |
| [0xNyk/unmachined](https://github.com/0xNyk/unmachined) | 16 | 反 AI-slop agent skill：让文本像人写的、UI 像人做的，而非生成的。确定性扫描器与按严重程度分级的特征目录。 | [SAFE](https://agentskillshub.top/skill/0xNyk/unmachined/) |
| [rissalhedna/skills](https://github.com/rissalhedna/skills) | 16 | 开源 Agent Skills，用于代码库精简、零宽松 AST 门禁和反低质编辑。 | [SAFE](https://agentskillshub.top/skill/rissalhedna/skills/) |
| [ismilewolf-eng/sloptrim-zh](https://github.com/ismilewolf-eng/sloptrim-zh) | 15 | 中文去 AI 味 skill 与本地检测脚本，基于 sloptrim 汉化，参考 Humanizer-zh。 | [SAFE](https://agentskillshub.top/skill/ismilewolf-eng/sloptrim-zh/) |
| [MauroPello/stop-the-slop](https://github.com/MauroPello/stop-the-slop) | 14 | 实时识别 AI 生成的 YouTube 脚本和内容农场。支持 Chrome、Firefox 的开源浏览器扩展，提供缩略图标记和句子热力图。 | [SAFE](https://agentskillshub.top/skill/MauroPello/stop-the-slop/) |
| [SalZaki/antislop](https://github.com/SalZaki/antislop) | 14 | 带 skills 的 Claude Code 插件，用于去除写作中的 AI 生成痕迹，保留你的风格 | [SAFE](https://agentskillshub.top/skill/SalZaki/antislop/) |
| [forint573/human-copywrite](https://github.com/forint573/human-copywrite) | 14 | Claude Agent Skill：让AI营销和长文案更像人写，适用于落地页、销售页、电子书、案例和创始人笔记；去除AI痕迹与流程噪音，删掉破折号，不编造事… | [SAFE](https://agentskillshub.top/skill/forint573/human-copywrite/) |
| [pengchenghaoche51/turnitin0_skill](https://github.com/pengchenghaoche51/turnitin0_skill) | 14 | Codex / Claude Code 的 Turnitin AI 检测、相似度检查和 AI 文本自然化 skill，可在提交前获取报告，通常10分钟内完成并… | [SAFE](https://agentskillshub.top/skill/pengchenghaoche51/turnitin0_skill/) |
| [TinyFrontier/anti-slop-py](https://github.com/TinyFrontier/anti-slop-py) | 13 | 一个确定性的 Python linter，检测 AI 编程 agent 未提供依据就屏蔽类型检查器。 | [SAFE](https://agentskillshub.top/skill/TinyFrontier/anti-slop-py/) |
| [arslanr-com/writehuman](https://github.com/arslanr-com/writehuman) | 13 | Offline linter that marks LLM-sounding prose. Its statistical model is trained on 2.8B tokens of human text and 11 LLM families, with 0.96 mean AUROC… | [SAFE](https://agentskillshub.top/skill/arslanr-com/writehuman/) |
| [cglabs-ai/guardian](https://github.com/cglabs-ai/guardian) | 13 | 在 AI 垃圾代码进入你的代码库前拦截它 | [SAFE](https://agentskillshub.top/skill/cglabs-ai/guardian/) |
| [skyzer/deslop-the-copy](https://github.com/skyzer/deslop-the-copy) | 13 | 可移植的 agent skill，去除 AI 写作模式，同时保留作者文风。支持 Claude Code、Codex、OpenClaw、Cursor 等。 | [SAFE](https://agentskillshub.top/skill/skyzer/deslop-the-copy/) |
| [tisankanj/slop-check](https://github.com/tisankanj/slop-check) | 13 | git diff 中 AI 代码残留 Linter：吞掉的错误、占位代码、调试日志。CLI、GitHub Action 和 pre-commit hook。 | [SAFE](https://agentskillshub.top/skill/tisankanj/slop-check/) |
| [tomerose/stop-slop](https://github.com/tomerose/stop-slop) | 13 | 写作技能：5维评分，检测41种AI写作反模式。支持 Claude Code、Claude、Cursor、Copilot 和中英文。 | [SAFE](https://agentskillshub.top/skill/tomerose/stop-slop/) |
| [Dr-Lay/nsfc-humanizer](https://github.com/Dr-Lay/nsfc-humanizer) | 12 | 用于NSFC基金申请撰写与双语学术论文去AI化的Agent Skill，配备零依赖机械审查器。 | [SAFE](https://agentskillshub.top/skill/Dr-Lay/nsfc-humanizer/) |
| [kjmagnan1s/anti-slop](https://github.com/kjmagnan1s/anti-slop) | 12 | 检测、改写并吸收 AI 垃圾内容。以持续维护的规则替代 avoid-ai-writing、humanizer 和 stop-slop，并用保护列表保留你的风格。 | [SAFE](https://agentskillshub.top/skill/kjmagnan1s/anti-slop/) |
| [Octember/stupify](https://github.com/Octember/stupify) | 11 | 反低质代码审查工具 | [SAFE](https://agentskillshub.top/skill/Octember/stupify/) |
| [beavis07/slop-detector](https://github.com/beavis07/slop-detector) | 11 | 用于检测 AI Slop 的 AI Slop | [SAFE](https://agentskillshub.top/skill/beavis07/slop-detector/) |
| [cm2435/slopcop](https://github.com/cm2435/slopcop) | 11 | 用于发现 LLM 生成反模式的快速 Python linter，使用 Rust 编写，基于 tree-sitter。 | [SAFE](https://agentskillshub.top/skill/cm2435/slopcop/) |
| [rekty/deslop](https://github.com/rekty/deslop) | 11 | Deslop 可找出并去除草稿中的 LLM 腔调。它在浏览器本地通过固定模式扫描标记写作特征，并在保留事实的前提下重写文本，无需模型或联网。 | [SAFE](https://agentskillshub.top/skill/rekty/deslop/) |
| [theserverlessdev/wsc](https://github.com/theserverlessdev/wsc) | 11 | 散文校对器和AI套话检测器：识别模糊措辞、被动语态、模棱两可表达及190多项有研究依据的AI特征。提供网页编辑器、API、MCP server、CLI和Git… | [SAFE](https://agentskillshub.top/skill/theserverlessdev/wsc/) |
| [Aaron-Bushnell/humanizer](https://github.com/Aaron-Bushnell/humanizer) | 10 | 检测47种AI写作模式，并按5种人类语气重写文本。基于ICML 2025词元概率分布研究的Claude Code skill。 | [SAFE](https://agentskillshub.top/skill/Aaron-Bushnell/humanizer/) |
| [Yan-W-u/zh-novel-writing-toolkit](https://github.com/Yan-W-u/zh-novel-writing-toolkit) | 10 | 中文长篇小说写作工具：写作教练、去 AI 味优化及标点句长检查 MCP。 | [SAFE](https://agentskillshub.top/skill/Yan-W-u/zh-novel-writing-toolkit/) |
| [NorbertBodziony/biome-anti-slop](https://github.com/NorbertBodziony/biome-anti-slop) | 9 | Biome GritQL 规则：拒绝证据不足的 TypeScript 模式 | [SAFE](https://agentskillshub.top/skill/NorbertBodziony/biome-anti-slop/) |
| [aplaceforallmystuff/claude-slop-detector](https://github.com/aplaceforallmystuff/claude-slop-detector) | 9 | 用于检测内容中 AI 生成写作模式（slop）的 Claude Code skill | [SAFE](https://agentskillshub.top/skill/aplaceforallmystuff/claude-slop-detector/) |
| [apoapostolov/humanizer](https://github.com/apoapostolov/humanizer) | 9 | Humanizer 是一种 AI 写作 skill，可检测并改写 AI 文本特征，保留原意、匹配受众和语气，减少夸张与冗余，使内容更自然具体。 | [SAFE](https://agentskillshub.top/skill/apoapostolov/humanizer/) |
| [dripips/plain-prose](https://github.com/dripips/plain-prose) | 9 | 去除英语、俄语和德语文章中 AI 写作模式的 agent skill，合并 stop-slop 和 avoid-ai-writing，加入零依赖检查器。 | [SAFE](https://agentskillshub.top/skill/dripips/plain-prose/) |
| [Ecow0ker/econ-humanizer-skills](https://github.com/Ecow0ker/econ-humanizer-skills) | 8 | 经济学论文去AI味与学术润色 Skill | [SAFE](https://agentskillshub.top/skill/Ecow0ker/econ-humanizer-skills/) |
| [dante01yoon/slop-zero](https://github.com/dante01yoon/slop-zero) | 8 | 标记英文、韩文、中文和西班牙文草稿中像 AI 写的短语，说明原因并提供修改建议。离线 CLI 与 MCP 服务器。 | [SAFE](https://agentskillshub.top/skill/dante01yoon/slop-zero/) |
| [infoslack/anti-slop-py](https://github.com/infoslack/anti-slop-py) | 8 | 用于拒绝低证据 Python 模式的严格 lint 规则 | [SAFE](https://agentskillshub.top/skill/infoslack/anti-slop-py/) |
| [kimhons/humanize](https://github.com/kimhons/humanize) | 8 | Claude Code反低质：skill+scorer+agent+hook+常开规则；38种AI写作模式，覆盖学术等四类，扩展@blader/humaniz… | [SAFE](https://agentskillshub.top/skill/kimhons/humanize/) |
| [machina-exm/humanizer-pro](https://github.com/machina-exm/humanizer-pro) | 8 | 面向编程 agent 的确定性编辑式 AI 冗余消除 skill，零依赖，含 0-100 本地评分、事实保留、5 种风格及 PostToolUse hook。 | [SAFE](https://agentskillshub.top/skill/machina-exm/humanizer-pro/) |
| [oxmumu3/ui-deslop](https://github.com/oxmumu3/ui-deslop) | 8 | 只读优先的 UI 异味审计 Skill 与独立提示词，用于去除 AI 生成的视觉与文案垃圾（EN/ZH）。 | [SAFE](https://agentskillshub.top/skill/oxmumu3/ui-deslop/) |
| [puneethkotha/humanizer-workbench](https://github.com/puneethkotha/humanizer-workbench) | 8 | AI humanizer：将 AI 生成文本改写为自然人类写作的 CLI 工具和 Claude Code skill。 | [SAFE](https://agentskillshub.top/skill/puneethkotha/humanizer-workbench/) |
| [techwithtk/nopurple](https://github.com/techwithtk/nopurple) | 8 | 看起来像人工设计而非 AI 生成的幻灯片和图表，适用于 Claude Code、Codex 和 Cursor 的 Agent skills。 | [SAFE](https://agentskillshub.top/skill/techwithtk/nopurple/) |
| [zaterka/anti-slop-python](https://github.com/zaterka/anti-slop-python) | 8 | anti-slop-python：拒绝低证据、低信号 Python 模式的 AST 规则，基于标准库 ast，无运行时依赖，含 11 条 Python 专用规… | [CAUTION](https://agentskillshub.top/skill/zaterka/anti-slop-python/) |
| [F-DK/humanizer-de](https://github.com/F-DK/humanizer-de) | 7 | Claude Code、Codex、Cowork德语AI文本拟人工具，确定性审74模式并保真改写，含Kontrollierte Sprache模式，无篡改与绕过 | [SAFE](https://agentskillshub.top/skill/F-DK/humanizer-de/) |
| [JacobJNilsson/anti-slop-go](https://github.com/JacobJNilsson/anti-slop-go) | 7 | 有主见的 go/analysis 规则，用于拒绝依据不足的 Go 模式。dmmulroy/anti-slop 的 Go 配套项目。 | [SAFE](https://agentskillshub.top/skill/JacobJNilsson/anti-slop-go/) |
| [JulienSnsnCode/anti-slop-fr](https://github.com/JulienSnsnCode/anti-slop-fr) | 7 | 去除法语文本中 AI 写作痕迹的 Claude skill，涵盖词汇、结构和标点，改编自 stop-slop。 | [SAFE](https://agentskillshub.top/skill/JulienSnsnCode/anti-slop-fr/) |
| [Lowcountry-AI/guardrail-skills](https://github.com/Lowcountry-AI/guardrail-skills) | 7 | 三个独立的 AI 编程 agent 防护：反 AI-slop 写作清单、代码注释规范清单、多 agent 编排配方钩子 | [SAFE](https://agentskillshub.top/skill/Lowcountry-AI/guardrail-skills/) |
| [bnivanov/omp-writing-skills](https://github.com/bnivanov/omp-writing-skills) | 7 | 面向 agent harness 的生产级反低质 AI 写作套件，含语气校准、写作规则、去低质编辑器和确定性 AST 检查 | [SAFE](https://agentskillshub.top/skill/bnivanov/omp-writing-skills/) |
| [imMamdouhaboammar/anti-slop-engineering](https://github.com/imMamdouhaboammar/anti-slop-engineering) | 7 | AI agent工程规范手册与防护系统：涵盖217个反模式、Google SRE约束和零信任diff guard，预防、检测并审计AI slop与回归。 | [SAFE](https://agentskillshub.top/skill/imMamdouhaboammar/anti-slop-engineering/) |
| [LanNguyenSi/agent-dx](https://github.com/LanNguyenSi/agent-dx) | 6 | Monorepo workshop for agent-development tooling: orchestrator-workflow and okf-kit ship on npm; slop-detector is the AI-slop linter for PRs. | [SAFE](https://agentskillshub.top/skill/LanNguyenSi/agent-dx/) |
| [Miki000000/deslopfy](https://github.com/Miki000000/deslopfy) | 6 | 确定性静态检查工具，拦截编译器和 clippy 遗漏的 AI 劣质代码与易出错的 Rust 代码。 | [SAFE](https://agentskillshub.top/skill/Miki000000/deslopfy/) |
| [crruton/MAN](https://github.com/crruton/MAN) | 6 | MAN - My Anti-Neuroslop：查找并重写俄语 AI 垃圾内容的 skill | [SAFE](https://agentskillshub.top/skill/crruton/MAN/) |
| [jvallejoarguez/deslop-game](https://github.com/jvallejoarguez/deslop-game) | 6 | 用于游戏的 AI 垃圾内容宾果游戏：识别未被选中的内容并优化方案，一个 Claude Code skill。 | [SAFE](https://agentskillshub.top/skill/jvallejoarguez/deslop-game/) |
| [lokicik/novel-idea-hunter](https://github.com/lokicik/novel-idea-hunter) | 6 | 面向编程 agent 的证据优先、反低质内容机会发现 skill（Claude Code + Codex） | [SAFE](https://agentskillshub.top/skill/lokicik/novel-idea-hunter/) |
| [mgiovani/stopslop](https://github.com/mgiovani/stopslop) | 6 | 检测代码、文本、样式表和图片中 AI 垃圾内容的快速 linter，无需模型和 API key，零 token。 | [SAFE](https://agentskillshub.top/skill/mgiovani/stopslop/) |
| [AISoltani/humanizer-omni](https://github.com/AISoltani/humanizer-omni) | 5 | 让 AI 文本更像人写并保留事实，自动识别文体与 13 种语言，提供 Claude、ChatGPT、Gemini 的 skill，支持 CLI、MCP 及 3… | [SAFE](https://agentskillshub.top/skill/AISoltani/humanizer-omni/) |
| [JGalego/slopcop](https://github.com/JGalego/slopcop) | 5 | 低质内容止步于此 💩✋ | [SAFE](https://agentskillshub.top/skill/JGalego/slopcop/) |
| [Natiq-studio/natiq-darija](https://github.com/Natiq-studio/natiq-darija) | 5 | 开源阿尔及利亚达里贾语写作、拟人化skill、提示词与词库，支持Claude Code、ChatGPT等，用于电商广告、Arabizi、语码转换与TTS。 | [SAFE](https://agentskillshub.top/skill/Natiq-studio/natiq-darija/) |
| [SadhvikChirunomula/measured-humanizer](https://github.com/SadhvikChirunomula/measured-humanizer) | 5 | 用于 AI 写作的确定性统计风格门禁与校准器，测量结构方差而非词汇表，零运行时依赖。 | [SAFE](https://agentskillshub.top/skill/SadhvikChirunomula/measured-humanizer/) |
| [antonellof/s0-cli](https://github.com/antonellof/s0-cli) | 5 | Security-Zero：运行经典SAST扫描器和AI-slop检测器并分诊的LLM agent CLI，通过Meta-Harness外循环与留出基准自我优化 | [CAUTION](https://agentskillshub.top/skill/antonellof/s0-cli/) |
| [eugeniughelbur/clearmode](https://github.com/eugeniughelbur/clearmode) | 5 | 去AI腔写作标准与检测器，用于AI文本，按4个维度43条规则评分。JSON规则包编译为Claude Code skill等18个目标，零依赖离线运行。 | [SAFE](https://agentskillshub.top/skill/eugeniughelbur/clearmode/) |
| [liuxiaobai8868/ai-slop-detector](https://github.com/liuxiaobai8868/ai-slop-detector) | 5 | 多语言 AI 味检测与去 AI 化工具集（中/英/西/阿/印地） | [SAFE](https://agentskillshub.top/skill/liuxiaobai8868/ai-slop-detector/) |
| [lxgicstudios/humanize-cli](https://github.com/lxgicstudios/humanize-cli) | 5 | 检测 AI 生成文本模式并改进写作以避免检测的 CLI 工具，对内容评分、分析并使其更像人类写作。 | [SAFE](https://agentskillshub.top/skill/lxgicstudios/humanize-cli/) |
| [yungSNAT/Laconic](https://github.com/yungSNAT/Laconic) | 5 | 面向 AI agent 的澳大利亚英语文本检查器与写作 skill。 | [SAFE](https://agentskillshub.top/skill/yungSNAT/Laconic/) |

<a id="type-chinese"></a>
## 🀄 中文去 AI 味

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/anti-slop/#type-chinese)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 26.1k | Humanizer 中文版：Claude Code skill，用于去除文本中的 AI 生成痕迹。 | [SAFE](https://agentskillshub.top/skill/op7418/Humanizer-zh/) |
| [larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) | 11.8k | 基于283万字语料统计的去AI味skill | [SAFE](https://agentskillshub.top/skill/larashero3-dotcom/lieflat-less-ai-tone/) |
| [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) | 3.2k | 中文优先的去 AI 味改写 skill：保留事实，按场景改写，可直接发布，支持 Codex、Claude Code、Cursor、ChatGPT | [SAFE](https://agentskillshub.top/skill/MrGeDiao/shuorenhua/) |
| [Raymondhou0917/speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) | 1.3k | 「说人话」：繁体中文去 AI 味改写 skill，识别 38 种 AI 写作痕迹，校正大陆用语和半角标点，供 Claude Code、Codex、Cursor… | [SAFE](https://agentskillshub.top/skill/Raymondhou0917/speak-human-tw/) |
| [LifelongLazyLearner/qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | 1.3k | 去除简体中文 AI 写作痕迹的 Chinese humanizer skill | [SAFE](https://agentskillshub.top/skill/LifelongLazyLearner/qu-ai-wei/) |
| [OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL](https://github.com/OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL) | 1.1k | 去AI味提示词：作家增强 SKILL | [SAFE](https://agentskillshub.top/skill/OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL/) |
| [Liuxiangjian-ai/official-document-skill](https://github.com/Liuxiangjian-ai/official-document-skill) | 524 | 面向公文写作的 skill，基于数百篇报刊文章总结，生成规范、稳妥、具体的公文 | [SAFE](https://agentskillshub.top/skill/Liuxiangjian-ai/official-document-skill/) |
| [redbaronyyyyy-eng/humanizer-zh-academic](https://github.com/redbaronyyyyy-eng/humanizer-zh-academic) | 442 | 降低中文学术写作 AIGC 检测率的 Claude Code Skill | [SAFE](https://agentskillshub.top/skill/redbaronyyyyy-eng/humanizer-zh-academic/) |
| [Hyacehila/humanizer-zh-next](https://github.com/Hyacehila/humanizer-zh-next) | 299 | 去除中文文本 AI 写作痕迹的 skill，基于 blader/humanizer 和 op7418/humanizer-zh | [SAFE](https://agentskillshub.top/skill/Hyacehila/humanizer-zh-next/) |
| [ai-zixun/humanizer-zh](https://github.com/ai-zixun/humanizer-zh) | 250 | humanizer-zh 是兼容 Codex、Claude Code 和 OpenClaw 的中文去 AI 味 skill，用于重写、润色和审阅长文本。 | [SAFE](https://agentskillshub.top/skill/ai-zixun/humanizer-zh/) |
| [VincentOld/stop-slop-zh](https://github.com/VincentOld/stop-slop-zh) | 123 | 消除中文 AI 写作痕迹的 Claude Skill：拆解排比、去名词化、将抽象主语换成具体细节。灵感来自 hardikpandya/stop-slop。 | [SAFE](https://agentskillshub.top/skill/VincentOld/stop-slop-zh/) |
| [LCY000/zh-tw-writing](https://github.com/LCY000/zh-tw-writing) | 108 | 优化 AI 生成中文的工具，减少翻译腔与 AI 味，支持 Claude、Codex 与 ChatGPT，附检查脚本。 | [SAFE](https://agentskillshub.top/skill/LCY000/zh-tw-writing/) |
| [mahaonanStart/novel-anti-ai-polish](https://github.com/mahaonanStart/novel-anti-ai-polish) | 100 | 小说去AI味、朱雀AI检测优化与网文精修通用 Agent Skill，基于650部网文统计语言模型，支持零依赖~15ms本地检测及快速、深度、朱雀报告微调。 | [SAFE](https://agentskillshub.top/skill/mahaonanStart/novel-anti-ai-polish/) |
| [mengke-wang/zh-humanizer-literary](https://github.com/mengke-wang/zh-humanizer-literary) | 92 | 增强 Codex Skill 的中文去 AI 味与文采，让草稿更像人写。 | [SAFE](https://agentskillshub.top/skill/mengke-wang/zh-humanizer-literary/) |
| [cangtianhuang/humanizer-academic-zh](https://github.com/cangtianhuang/humanizer-academic-zh) | 91 | Humanizer 中文学术版，Claude Code Skills/System Prompt，中文学术论文去AI痕迹提示词 | [SAFE](https://agentskillshub.top/skill/cangtianhuang/humanizer-academic-zh/) |
| [baibanbao/qu-ai-wei](https://github.com/baibanbao/qu-ai-wei) | 76 | 中文写作的 AI 痕迹清理 skill，合并三家规则并裁决七处矛盾，用于清理中文草稿中的 AI 痕迹。 | [SAFE](https://agentskillshub.top/skill/baibanbao/qu-ai-wei/) |
| [allenloves/de-ai-tone](https://github.com/allenloves/de-ai-tone) | 67 | 去 AI 味：繁體中文寫作與翻譯的風格規範（Claude Code skill） | [SAFE](https://agentskillshub.top/skill/allenloves/de-ai-tone/) |
| [mattwang1230/legal-paper-framework-humanizer-zh](https://github.com/mattwang1230/legal-paper-framework-humanizer-zh) | 66 | 基于《法学》期刊目录语料的中文法学写作 skill，减少论文框架的 AI 味 | [SAFE](https://agentskillshub.top/skill/mattwang1230/legal-paper-framework-humanizer-zh/) |
| [pencil20388-eng/stop-slop-zh](https://github.com/pencil20388-eng/stop-slop-zh) | 55 | 消除中文写作中的 AI 腔：禁用词、标点规则、结构约束与四层质检。支持 Claude Code、Cursor、Codex CLI。 | [SAFE](https://agentskillshub.top/skill/pencil20388-eng/stop-slop-zh/) |
| [swaylq/humanize-chinese](https://github.com/swaylq/humanize-chinese) | 39 | 中文 AI 文本去痕迹与 Claude/SynthID 水印检查：六段式改写，清理零宽字符和同形字；仅测量 SynthID 残留，不声称可删除。纯 Pytho… | [SAFE](https://agentskillshub.top/skill/swaylq/humanize-chinese/) |
| [Smith-2758/Humanizer-zh-academic](https://github.com/Smith-2758/Humanizer-zh-academic) | 36 | 大学生学术写作去AI味与反检测提示词指南，将机器腔调改为朴实严谨的学生笔触。 | [SAFE](https://agentskillshub.top/skill/Smith-2758/Humanizer-zh-academic/) |
| [nagameTW/formosa-humanizer](https://github.com/nagameTW/formosa-humanizer) | 31 | 以台灣用語和中文標點重寫 blader/humanizer，含中國用語偵測。支援 Claude Code、Codex、Claude.ai | [SAFE](https://agentskillshub.top/skill/nagameTW/formosa-humanizer/) |
| [leeguooooo/stop-slop-zh](https://github.com/leeguooooo/stop-slop-zh) | 30 | 消除中文 AI 写作痕迹的 Claude Skill：拆解排比、去名词化、具体化抽象主语。 | [SAFE](https://agentskillshub.top/skill/leeguooooo/stop-slop-zh/) |
| [acchuang/zh-tw-humanizer](https://github.com/acchuang/zh-tw-humanizer) | 25 | 繁體中文（台灣）去 AI 味 skill：62 種 AI 寫作特徵、220 組兩岸用語在地化、事實保留檢查（--source）、40 案例 eval 對照實測（0.994 vs 0.87，38/40 全過）。Traditional Chinese (Taiwan) humanizer for Cl… | [SAFE](https://agentskillshub.top/skill/acchuang/zh-tw-humanizer/) |
| [shandaiqiecheng-commits/aigc-humanizer-skill](https://github.com/shandaiqiecheng-commits/aigc-humanizer-skill) | 24 | 面向论文与学术写作的降AIGC率润色工具，减少模板化表达使文本更自然，仅优化表达并保留原文数据与观点。 | [SAFE](https://agentskillshub.top/skill/shandaiqiecheng-commits/aigc-humanizer-skill/) |
| [0xtresser/cn-humanizer](https://github.com/0xtresser/cn-humanizer) | 22 | 减少 AI 生成内容的 AI 味的 Agent Skill，适用于内容生成和英文翻译。 | [SAFE](https://agentskillshub.top/skill/0xtresser/cn-humanizer/) |
| [deedeekong07-alt/fiction-humanizer-zh](https://github.com/deedeekong07-alt/fiction-humanizer-zh) | 20 | 中文小说去AI化写作 skill，用于AI辅助小说创作 | [SAFE](https://agentskillshub.top/skill/deedeekong07-alt/fiction-humanizer-zh/) |
| [yelban/humanizer.TW](https://github.com/yelban/humanizer.TW) | 20 | 去除文本中 AI 生成痕迹的 Claude Code skill | [SAFE](https://agentskillshub.top/skill/yelban/humanizer.TW/) |
| [M1kasaYU/paper-expression-editor-skill](https://github.com/M1kasaYU/paper-expression-editor-skill) | 19 | 中文论文与开题报告去AI化表达评阅和改写工具，适用于 Codex | [SAFE](https://agentskillshub.top/skill/M1kasaYU/paper-expression-editor-skill/) |
| [fanjack510-ctrl/chinese-webnovel-editor](https://github.com/fanjack510-ctrl/chinese-webnovel-editor) | 16 | 中文网络小说逐镜头去AI味审查与精修 skill | [SAFE](https://agentskillshub.top/skill/fanjack510-ctrl/chinese-webnovel-editor/) |
| [tentenco/shuorenhua-zh-tw](https://github.com/tentenco/shuorenhua-zh-tw) | 16 | 繁中（台湾）AI腔清理skill：去AI腔、中港用语和简繁错字，教育部标点，七种文体。Claude Code、Codex、Cursor、ChatGPT。 | [SAFE](https://agentskillshub.top/skill/tentenco/shuorenhua-zh-tw/) |
| [hellogit2021/avoid-ai-writing-cn](https://github.com/hellogit2021/avoid-ai-writing-cn) | 15 | 知乎社区提供中文写作去AI味插件：说“去掉AI味”即可重写，说“写得不错”可学习新AI词。 | [SAFE](https://agentskillshub.top/skill/hellogit2021/avoid-ai-writing-cn/) |
| [evelynyaxueke/anti-ai-writing-kit-zh](https://github.com/evelynyaxueke/anti-ai-writing-kit-zh) | 10 | 可定制、可维护的中文去 AI 味写作系统，支持写作、编辑、改写、润色和审稿。 | [SAFE](https://agentskillshub.top/skill/evelynyaxueke/anti-ai-writing-kit-zh/) |
| [fqy9242/TextAIGCreducer](https://github.com/fqy9242/TextAIGCreducer) | 9 | 基于 AI 降低文本、论文和段落的 AI 痕迹 | [SAFE](https://agentskillshub.top/skill/fqy9242/TextAIGCreducer/) |
| [RobinZorro86/humanizer-zh-plus](https://github.com/RobinZorro86/humanizer-zh-plus) | 8 | 中文文本去AI味工具，含34种Pattern（29种原版+5种中文特有），适用于中文写作场景。 | [SAFE](https://agentskillshub.top/skill/RobinZorro86/humanizer-zh-plus/) |
| [Zeng-xiangkai/humanizer-document-zh](https://github.com/Zeng-xiangkai/humanizer-document-zh) | 8 | Claude Code Skill，识别并移除 LLM 生成论文的典型痕迹，基于 Wikipedia“Signs of AI writing”等来源，总结28… | [SAFE](https://agentskillshub.top/skill/Zeng-xiangkai/humanizer-document-zh/) |
| [XuanjinZhu/zh-scientific-humanizer](https://github.com/XuanjinZhu/zh-scientific-humanizer) | 7 | 用于中文科学论文人性化、术语保护和证据强度审查的 Codex skill。 | [SAFE](https://agentskillshub.top/skill/XuanjinZhu/zh-scientific-humanizer/) |
| [evoworkAI/xiaoci-skill](https://github.com/evoworkAI/xiaoci-skill) | 7 | 消磁：中文去 AI 味 skill，用密度门限和反向清单替代特征清单 | [SAFE](https://agentskillshub.top/skill/evoworkAI/xiaoci-skill/) |
| [fengxingxuerong/quaiwei](https://github.com/fengxingxuerong/quaiwei) | 7 | 本地离线中文去AI味工具，纯TypeScript确定性引擎，可选LLM改写与PPL检测，支持Web/Windows/CLI/MCP/Agent Skill。 | [SAFE](https://agentskillshub.top/skill/fengxingxuerong/quaiwei/) |
| [jinhuoooo/dsh-prompt-polish](https://github.com/jinhuoooo/dsh-prompt-polish) | 7 | DSH AI润色插件：WorkBuddy humanizer，支持智谱 GLM-4.5-Flash，无 API 时使用本地规则。 | [SAFE](https://agentskillshub.top/skill/jinhuoooo/dsh-prompt-polish/) |
| [ruijayfeng/zh-writing-humanizer](https://github.com/ruijayfeng/zh-writing-humanizer) | 7 | 凯冰的中文写作辅助 Skill，可去除 AI 痕迹，适配技术文章、公众号长文与知乎，支持个人风格定制。 | [SAFE](https://agentskillshub.top/skill/ruijayfeng/zh-writing-humanizer/) |
| [wdkang123/stop-slop-zh](https://github.com/wdkang123/stop-slop-zh) | 7 | 减少中文 LLM 写作中可预测的 AI 行文模式，同时保持事实和作者风格的 skill。 | [SAFE](https://agentskillshub.top/skill/wdkang123/stop-slop-zh/) |
| [win4r/jev-humanize-writing](https://github.com/win4r/jev-humanize-writing) | 7 | Jev 辅助自然写作编辑：保留事实、归因与作者语气 | [SAFE](https://agentskillshub.top/skill/win4r/jev-humanize-writing/) |
| [NocodeMrLi/mr-li-writer-skill](https://github.com/NocodeMrLi/mr-li-writer-skill) | 6 | Mr.Li Writer 是一种去除 AI 腔调的中文长文写作 skill：评估选题价值，寻找独特角度，设计开头和标题，并完成可发布的稿件。 | [SAFE](https://agentskillshub.top/skill/NocodeMrLi/mr-li-writer-skill/) |
| [dbhosbu-dotcom/renwei](https://github.com/dbhosbu-dotcom/renwei) | 6 | 人味 Renwei——书稿级中文去AI味工具，含51条规则，提供无Token lint CLI，兼容 AGENTS.md。 | [SAFE](https://agentskillshub.top/skill/dbhosbu-dotcom/renwei/) |
| [meikis/remove-ai-flavor-writing-skill](https://github.com/meikis/remove-ai-flavor-writing-skill) | 6 | 面向 Codex 的去AI味 skill：精简的中文 AI 写作拟人化工具，用于清理AI味、模板句式和虚假互动结尾。 | [SAFE](https://agentskillshub.top/skill/meikis/remove-ai-flavor-writing-skill/) |
| [ycc77cn/aigc-humanizer](https://github.com/ycc77cn/aigc-humanizer) | 6 | 用于优化中文 AI 文本并降低论文 AIGC 检测率的 Agent skill，适用于 Claude Code、Trae 等 AI 助手，提供开源版与付费版。 | [SAFE](https://agentskillshub.top/skill/ycc77cn/aigc-humanizer/) |
| [Red-Sa1t/zh-report-humanizer](https://github.com/Red-Sa1t/zh-report-humanizer) | 5 | 去除中文课程或学术报告中AI痕迹的skill | [SAFE](https://agentskillshub.top/skill/Red-Sa1t/zh-report-humanizer/) |
| [ZhejiangF/dsh-humanizer-zh](https://github.com/ZhejiangF/dsh-humanizer-zh) | 5 | 适用于 DSH 的按需中文编辑 skill，保留事实、不确定性、体裁和作者风格。 | [SAFE](https://agentskillshub.top/skill/ZhejiangF/dsh-humanizer-zh/) |
| [taoxee/renxinghua](https://github.com/taoxee/renxinghua) | 5 | 中文 AI 写作去痕技能，对 AI 生成的中文做人性化改写，去掉 AI 味，让文字像真人写的（Claude Code skill） | [SAFE](https://agentskillshub.top/skill/taoxee/renxinghua/) |

<a id="type-code"></a>
## 🧹 代码去 AI 味

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/anti-slop/#type-code)

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [peteromallet/desloppify](https://github.com/peteromallet/desloppify) | 4.3k | 用于将粗糙代码改进为工程化且美观代码的 Agent。 | [SAFE](https://agentskillshub.top/skill/peteromallet/desloppify/) |
| [LilMGenius/paperthin](https://github.com/LilMGenius/paperthin) | 1.5k | 递归自我改进（RSI）技能手册，解析 NVIDIA 最新证明，提炼自 OpenAI harness engineering 黑客松获胜者的零接触方法。 | [SAFE](https://agentskillshub.top/skill/LilMGenius/paperthin/) |
| [MrZoyo/deslop-GPT](https://github.com/MrZoyo/deslop-GPT) | 145 | 以删除为先的 Agent skill：移除测试膨胀、验证表演和推测性后备方案，同时保持行为不变。 | [SAFE](https://agentskillshub.top/skill/MrZoyo/deslop-GPT/) |
| [LeonardNJU/code-humanizer](https://github.com/LeonardNJU/code-humanizer) | 122 | 代码清理 agent skill：移除 AI 生成代码赘余，经测试验证且保持行为不变。 | [SAFE](https://agentskillshub.top/skill/LeonardNJU/code-humanizer/) |
| [imrangadzhiev/anti-slop](https://github.com/imrangadzhiev/anti-slop) | 28 | 可直接接入的 skill，防止 AI 编程 agent 产出垃圾：kill-slop、安全审查、PR 规范 | [SAFE](https://agentskillshub.top/skill/imrangadzhiev/anti-slop/) |
| [agent-sh/deslop](https://github.com/agent-sh/deslop) | 10 | 清理 AI 生成的冗余内容，尽量少改动并保持行为不变 | [SAFE](https://agentskillshub.top/skill/agent-sh/deslop/) |
| [cdrcthv/deslop](https://github.com/cdrcthv/deslop) | 9 | 阻止 AI 垃圾代码进入 PR。用于小型、便于人工审查代码的 agent skill 和命令。 | [SAFE](https://agentskillshub.top/skill/cdrcthv/deslop/) |
| [gretchenfitze/anti-slop](https://github.com/gretchenfitze/anti-slop) | 8 | Agent skills that keep AI-written TypeScript and React code in check: measure which anti-slop checks a repo needs (strict tsc, sonarjs, knip, jscpd,… | [SAFE](https://agentskillshub.top/skill/gretchenfitze/anti-slop/) |
| [hikariming/anti-slop](https://github.com/hikariming/anti-slop) | 7 | 教编程agent抵制AI垃圾的skill：简洁易读、诚实的TypeScript、Node.js、Java、Go、Python、Rust、Kotlin和C#代码 | [SAFE](https://agentskillshub.top/skill/hikariming/anti-slop/) |
| [ruarfff/anti-slop-python](https://github.com/ruarfff/anti-slop-python) | 6 | 带有主观倾向的 pre-commit 规则，用于拦截不良 Python 模式。 | [SAFE](https://agentskillshub.top/skill/ruarfff/anti-slop-python/) |
| [devmobasa/dotnet-anti-slop](https://github.com/devmobasa/dotnet-anti-slop) | 5 | 面向可靠 C#、ASP.NET Core 和 EF Core 代码的 Roslyn 语义分析器与策略配置 | [SAFE](https://agentskillshub.top/skill/devmobasa/dotnet-anti-slop/) |

<a id="type-design"></a>
## 🎨 设计去 AI 味

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/anti-slop/#type-design)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/heydamir/unslop"><img src="assets/previews/heydamir__unslop.jpg" width="260" alt="heydamir/unslop"></a><br><sub><a href="https://github.com/heydamir/unslop">heydamir/unslop</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/erkamyaman/unslop-anything"><img src="assets/previews/erkamyaman__unslop-anything.jpg" width="260" alt="erkamyaman/unslop-anything"></a><br><sub><a href="https://github.com/erkamyaman/unslop-anything">erkamyaman/unslop-anything</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/felipebasurto/unslop-ui"><img src="assets/previews/felipebasurto__unslop-ui.jpg" width="260" alt="felipebasurto/unslop-ui"></a><br><sub><a href="https://github.com/felipebasurto/unslop-ui">felipebasurto/unslop-ui</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 136.5k | Taste-Skill：让 AI 具备审美，避免生成无聊、千篇一律的内容 | [SAFE](https://agentskillshub.top/skill/Leonxlnx/taste-skill/) |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 135.3k | 为 coding agent 提供设计词汇：精致而大胆地引导，批评与审计式复核，发布前发现 AI 低质内容。 | [SAFE](https://agentskillshub.top/skill/pbakaus/impeccable/) |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | 74.3k | 适用于 Claude Code、Cursor 和 Codex 的反 AI 垃圾设计 skill。 | [SAFE](https://agentskillshub.top/skill/Nutlope/hallmark/) |
| [heydamir/unslop](https://github.com/heydamir/unslop) | 36.5k | 将凭感觉编写、像 AI 生成的界面转化为经过设计的界面的 Claude skill | [SAFE](https://agentskillshub.top/skill/heydamir/unslop/) |
| [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | 5.7k | 你的应用像 AI 生成的，unslop-anything 注意到了。发现并修复移动与 Web 应用及网站中 AI 感 UI/UX 的 agent skill。 | [SAFE](https://agentskillshub.top/skill/erkamyaman/unslop-anything/) |
| [yasirnoori/unslop-dashboard](https://github.com/yasirnoori/unslop-dashboard) | 1.7k | 让 vibecoded 仪表盘看起来经过设计的 Claude skill。 | [SAFE](https://agentskillshub.top/skill/yasirnoori/unslop-dashboard/) |
| [yetone/kill-ai-slop](https://github.com/yetone/kill-ai-slop) | 1.5k | AI 生成产品的视觉与文案特征指南，以及扫描项目并清除它们的 Agent Skill。https://killaislop.com | [SAFE](https://agentskillshub.top/skill/yetone/kill-ai-slop/) |
| [felipebasurto/unslop-ui](https://github.com/felipebasurto/unslop-ui) | 1.4k | 用于删去界面和图表文案中 AI 痕迹的 agent skill：眉题标签、01/02/03 编号、机器人解释式说明、装饰徽章和状态点。 | [SAFE](https://agentskillshub.top/skill/felipebasurto/unslop-ui/) |
| [Yu-369/VibeCurb](https://github.com/Yu-369/VibeCurb) | 1.0k | VibeCurb：为 AI 工作流注入审美，避免 agent 生成乏味的 AI 垃圾内容 | [SAFE](https://agentskillshub.top/skill/Yu-369/VibeCurb/) |
| [agiwhitelist/auteur](https://github.com/agiwhitelist/auteur) | 948 | Claude Code skill 以电影制作方式指导网站，涵盖提交清单、生成资源、构建和每次发布前执行的 anti-slop linter。 | [SAFE](https://agentskillshub.top/skill/agiwhitelist/auteur/) |
| [LemonFace0309/charles-skills](https://github.com/LemonFace0309/charles-skills) | 759 | Agent 技能：去套话、润色、非凡工艺、存储清理、Claude 编辑、街机动效 | [SAFE](https://agentskillshub.top/skill/LemonFace0309/charles-skills/) |
| [mocasus/unprompted](https://github.com/mocasus/unprompted) | 754 | 面向AI编程agent的艺术指导网页设计引擎与防粗劣过滤：6种WCAG原型、Tailwind v4/shadcn导出、25规则CLI校验修复、5工具MCP服务 | [SAFE](https://agentskillshub.top/skill/mocasus/unprompted/) |
| [joeseesun/qiaomu-design](https://github.com/joeseesun/qiaomu-design) | 712 | Claude Code设计顾问：反通用UI、风格试衣间、58个真实网站设计系统库 | [SAFE](https://agentskillshub.top/skill/joeseesun/qiaomu-design/) |
| [codeswithroh/tastemaker](https://github.com/codeswithroh/tastemaker) | 680 | Claude Code skill，基于真实参考图和开发者持久化审美档案生成 UI，避免通用 AI 默认风格。 | [SAFE](https://agentskillshub.top/skill/codeswithroh/tastemaker/) |
| [mshumer/unslop](https://github.com/mshumer/unslop) | 576 | 实证检测模型反复使用的默认模式，生成可复用 skill 文件，让输出更具体。 | [SAFE](https://agentskillshub.top/skill/mshumer/unslop/) |
| [educlopez/ui-craft](https://github.com/educlopez/ui-craft) | 547 | 面向 AI 编程 agent 的设计工程系统——以精工级质量交付 UI。安装为 agent skill。 | [SAFE](https://agentskillshub.top/skill/educlopez/ui-craft/) |
| [mblode/agent-skills](https://github.com/mblode/agent-skills) | 282 | 没人会故意发布 AI 垃圾内容。这些 skill 确保你不会。 | [SAFE](https://agentskillshub.top/skill/mblode/agent-skills/) |
| [funboy322/avoid-ai-design](https://github.com/funboy322/avoid-ai-design) | 211 | 审查并重写 AI 生成的前端，去除紫色渐变、奶油+陶土色和单色默认样式。附零依赖扫描器，是 avoid-ai-writing 的设计对应工具。 | [SAFE](https://agentskillshub.top/skill/funboy322/avoid-ai-design/) |
| [Logiaweb/limora-unslop](https://github.com/Logiaweb/limora-unslop) | 162 | 免费 Claude skill：使用 Limora AI 为项目绘制图标和横幅并生成对比视频。 | [SAFE](https://agentskillshub.top/skill/Logiaweb/limora-unslop/) |
| [Laith0003/ux-skill](https://github.com/Laith0003/ux-skill) | 130 | Claude Code、Cursor、Windsurf 设计引擎：确定性反 AI-slop 检查器（152 条规则）；离线运行，不调用 LLM，MIT。 | [SAFE](https://agentskillshub.top/skill/Laith0003/ux-skill/) |
| [h3nryprod01/design-taste](https://github.com/h3nryprod01/design-taste) | 127 | Claude Code / Cowork 的前端设计规范，涵盖字体、配色、动效、组件与反套路。 | [SAFE](https://agentskillshub.top/skill/h3nryprod01/design-taste/) |
| [avivgerz-hue/unslop](https://github.com/avivgerz-hue/unslop) | 110 | 减少氛围编程应用AI味：72规则UI检查器、WCAG+APCA对比度引擎、10套设计预设，提供React/Next.js/Tailwind的CLI与MCP服务。 | [SAFE](https://agentskillshub.top/skill/avivgerz-hue/unslop/) |
| [Gesso-Build/skills](https://github.com/Gesso-Build/skills) | 99 | HTML/CSS 确定性设计审查：73 条专业设计师的生产级反粗糙规则，含精确检测器、幂等自动修复、反粗糙 skill 和 /gesso-critique 命… | [SAFE](https://agentskillshub.top/skill/Gesso-Build/skills/) |
| [phazurlabs/sumi](https://github.com/phazurlabs/sumi) | 70 | Sumi——Claude Code 的 UX/UI 设计知识库：43 个 skill、168 份参考、37 个命令，反低质设计并提供可审计引用链。使用 /su… | [SAFE](https://agentskillshub.top/skill/phazurlabs/sumi/) |
| [stevembarclay/pencilplaybook](https://github.com/stevembarclay/pencilplaybook) | 67 | PencilPlaybook 是 Pencil.dev + Claude Code 的 UI Taste-Skill，结合感知心理学与资深设计约束，减少雷同… | [SAFE](https://agentskillshub.top/skill/stevembarclay/pencilplaybook/) |
| [matheusmongarde/cara-propria](https://github.com/matheusmongarde/cara-propria) | 66 | 用于 Claude Code、Codex 和 Cursor 的 skill，消除任何界面的 AI 感：方法、tokens、DESIGN.md 和浏览器验证。 | [SAFE](https://agentskillshub.top/skill/matheusmongarde/cara-propria/) |
| [2389-research/landing-page-design](https://github.com/2389-research/landing-page-design) | 48 | 用 Vibe Discovery 流程和反 AI 套话原则创建视觉独特的落地页 | [SAFE](https://agentskillshub.top/skill/2389-research/landing-page-design/) |
| [nghiahsgs/skills-slides](https://github.com/nghiahsgs/skills-slides) | 39 | 5万多个独特 HTML 演示设计。零依赖。拒绝 AI 垃圾风。Claude Code skill。 | [SAFE](https://agentskillshub.top/skill/nghiahsgs/skills-slides/) |
| [arhamhi/oxfords](https://github.com/arhamhi/oxfords) | 32 | 适用于 Claude Code、Codex 和 Cursor 的 UI/UX skill，简洁界面，避免 AI slop，含零依赖 slop checker。 | [SAFE](https://agentskillshub.top/skill/arhamhi/oxfords/) |
| [sva-admin/sv-academy-prom-design](https://github.com/sva-admin/sv-academy-prom-design) | 30 | Claude Code、Cowork 和 Cursor 的设计风格。Prom 是泰语“准备好”的意思。免费学习：loop.sv-academy.org | [SAFE](https://agentskillshub.top/skill/sva-admin/sv-academy-prom-design/) |
| [kmaida/deslop-skills](https://github.com/kmaida/deslop-skills) | 29 | 用于去除或避免 AI agent 生成的前端 UI 设计和文字内容中的低质内容的 skills。 | [SAFE](https://agentskillshub.top/skill/kmaida/deslop-skills/) |
| [Ferousco-dev/anti-slop-design](https://github.com/Ferousco-dev/anti-slop-design) | 27 | Claude Agent Skill，避免生成千篇一律的 AI 设计。 | [SAFE](https://agentskillshub.top/skill/Ferousco-dev/anti-slop-design/) |
| [changemaner/design-taste-frontend](https://github.com/changemaner/design-taste-frontend) | 26 | 反低质前端设计 skill（通用前端设计+deck 模式），含30个真实品牌素材库、清单驱动的风格选择和质量检查关卡 | [SAFE](https://agentskillshub.top/skill/changemaner/design-taste-frontend/) |
| [landie3310-bot/Design-master](https://github.com/landie3310-bot/Design-master) | 23 | 30组开源设计skill(297个)、编排器与graph.json，支持Claude Code、Cursor、Codex、Windsurf、Gemini CLI | [SAFE](https://agentskillshub.top/skill/landie3310-bot/Design-master/) |
| [marcosnovo/unslop-design](https://github.com/marcosnovo/unslop-design) | 22 | Claude Code等 agent skill：64项设计修复、UI评分脚本和你确认的前后对比。 | [SAFE](https://agentskillshub.top/skill/marcosnovo/unslop-design/) |
| [nickture/skills](https://github.com/nickture/skills) | 22 | Two Agent Skills that help an AI agent make an interface clear, consistent, easy to use and scalable, and Russian text clear and correct (English ver… | [SAFE](https://agentskillshub.top/skill/nickture/skills/) |
| [mah-claude/anti-slop-website-prompts](https://github.com/mah-claude/anti-slop-website-prompts) | 20 | Meez（meez.design）的15个艺术指导网站构建提示词和反低质设计SKILL.md，适用于Lovable、Bolt、v0、Cursor和Claude… | [SAFE](https://agentskillshub.top/skill/mah-claude/anti-slop-website-prompts/) |
| [Guksu/suta](https://github.com/Guksu/suta) | 19 | 消除 AI 垃圾内容的 UI skill | [SAFE](https://agentskillshub.top/skill/Guksu/suta/) |
| [AntonioCardenas/unmistakable](https://github.com/AntonioCardenas/unmistakable) | 17 | 面向编程 agent 的反套路前端设计 skill：禁用紫色渐变、霓虹发光、玻璃卡片、重阴影与混用图标，统一微图形语言，含57条规则离线扫描器和动态设计系统 | [SAFE](https://agentskillshub.top/skill/AntonioCardenas/unmistakable/) |
| [kesslerio/ultimate-frontend-design-openclaw-skill](https://github.com/kesslerio/ultimate-frontend-design-openclaw-skill) | 11 | 使用 React、Tailwind、shadcn/ui 创建静态网站，无需设计稿。避免 AI 套路化设计，采用移动优先模式和单文件打包。 | [SAFE](https://agentskillshub.top/skill/kesslerio/ultimate-frontend-design-openclaw-skill/) |
| [beatra-ai/ai-image-realism-skill](https://github.com/beatra-ai/ai-image-realism-skill) | 10 | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw的AI图像skill：修复塑料皮肤、畸形手脸、重复纹理和光照问题 | [SAFE](https://agentskillshub.top/skill/beatra-ai/ai-image-realism-skill/) |
| [LearnPrompt/vibecoding-humanizer](https://github.com/LearnPrompt/vibecoding-humanizer) | 9 | UI Agent Skill：13类界面改进规则，含英文原句、中文对照及必要交互。 | [SAFE](https://agentskillshub.top/skill/LearnPrompt/vibecoding-humanizer/) |
| [wwewtech/anti-slop-design](https://github.com/wwewtech/anti-slop-design) | 9 | 面向 AI agents 的反套路前端与 UI/UX 工程 skill，纠正 AI 设计陈词滥调，执行 1-to-3 UX 层级、触感微交互和输出前七维质量门… | [SAFE](https://agentskillshub.top/skill/wwewtech/anti-slop-design/) |
| [Hayatelin/taste-skill-zh-CN](https://github.com/Hayatelin/taste-skill-zh-CN) | 8 | Taste Skill 简体中文版——面向 AI agent 的反低质前端设计 skill | [SAFE](https://agentskillshub.top/skill/Hayatelin/taste-skill-zh-CN/) |
| [Itskindastrange/fe-design-skill](https://github.com/Itskindastrange/fe-design-skill) | 8 | Claude Code 的反低质前端设计 skill，整合 design-impeccable、emil-design-eng 和 design-taste-… | [SAFE](https://agentskillshub.top/skill/Itskindastrange/fe-design-skill/) |
| [claudiusararu/unslop-ui-skill](https://github.com/claudiusararu/unslop-ui-skill) | 8 | 防止 AI 生成千篇一律的 AI 风界面：反套话设计 skill，收录约 100 条 AI 设计特征，适用于 Claude Code、Cursor、v0 等。 | [SAFE](https://agentskillshub.top/skill/claudiusararu/unslop-ui-skill/) |
| [saidkaban/evalmedia](https://github.com/saidkaban/evalmedia) | 7 | 停止 AI 垃圾内容 | [SAFE](https://agentskillshub.top/skill/saidkaban/evalmedia/) |
| [Masai2005/deslop](https://github.com/Masai2005/deslop) | 6 | Agent skill，用于发现并移除 Web 和移动端 UI 中的低质 AI 模式，并按明确的优秀设计标准进行构建。 | [SAFE](https://agentskillshub.top/skill/Masai2005/deslop/) |
| [local-over/Anti-Slop-UI](https://github.com/local-over/Anti-Slop-UI) | 6 | Anti-Slop UI：50层UI架构，约束AI编码助手构建规范界面，避免生成通用布局 | [SAFE](https://agentskillshub.top/skill/local-over/Anti-Slop-UI/) |
| [FerasMahmoud/mega-frontend-design](https://github.com/FerasMahmoud/mega-frontend-design) | 5 | Claude Code 的前端设计 skill：10 种原型、GSAP/Framer/Three.js 模式、设计令牌、阿拉伯语/RTL 支持、反俗套黑名单 | [SAFE](https://agentskillshub.top/skill/FerasMahmoud/mega-frontend-design/) |
| [FuzailFr/antigravity-essentials](https://github.com/FuzailFr/antigravity-essentials) | 5 | 省 token 的 AI skills，适用于 Antigravity、Claude、Cursor 和 ChatGPT，注重反低质、YAGNI 与安全。 | [SAFE](https://agentskillshub.top/skill/FuzailFr/antigravity-essentials/) |
| [Harrypatria/tastemaker](https://github.com/Harrypatria/tastemaker) | 5 | AI 编程 agent 的反低质设计层 | [SAFE](https://agentskillshub.top/skill/Harrypatria/tastemaker/) |
| [RealMrHex/anti-slop](https://github.com/RealMrHex/anti-slop) | 5 | Anti-Slop 是赋予编码 agent 界面设计判断力的 agent skill，用于创建、优化和审查 UI，识别通用模式并区分实际问题与审美偏好。 | [SAFE](https://agentskillshub.top/skill/RealMrHex/anti-slop/) |
| [jferracini/anti-slop-os](https://github.com/jferracini/anti-slop-os) | 5 | anti-slop-os：运行在 AI agent 内的 Creative Director，检查生成的 UI，识别“AI 风格”。 | [SAFE](https://agentskillshub.top/skill/jferracini/anti-slop-os/) |
| [makim-414/taster](https://github.com/makim-414/taster) | 5 | 查找前端中的 AI 低质代码，替换为更优模式，或在构建时避开它。面向编程 agent 的 Skill、MCP 和组件注册表。 | [SAFE](https://agentskillshub.top/skill/makim-414/taster/) |
| [rohunvora/anti-slop-library](https://github.com/rohunvora/anti-slop-library) | 5 | 防止 AI 生成低质氛围编程代码的 UI 参考库 | [SAFE](https://agentskillshub.top/skill/rohunvora/anti-slop-library/) |
| [tasarren/x-anti-slop](https://github.com/tasarren/x-anti-slop) | 5 | 用于 X 的个人正则表达式过滤器，适用于 Firefox 和 Chromium 浏览器的 TypeScript 扩展。 | [SAFE](https://agentskillshub.top/skill/tasarren/x-anti-slop/) |

<a id="type-rules"></a>
## 📏 写作规则

[在在线页面打开这一类,按星数排序 →](https://agentskillshub.top/best/anti-slop/#type-rules)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/NB-Corp/gpt-with-taste"><img src="assets/previews/NB-Corp__gpt-with-taste.jpg" width="260" alt="NB-Corp/gpt-with-taste"></a><br><sub><a href="https://github.com/NB-Corp/gpt-with-taste">NB-Corp/gpt-with-taste</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/trina-app/community-humanizer"><img src="assets/previews/trina-app__community-humanizer.jpg" width="260" alt="trina-app/community-humanizer"></a><br><sub><a href="https://github.com/trina-app/community-humanizer">trina-app/community-humanizer</a></sub></td>
</tr></table>

| 仓库 | 星数 | 做什么 | 安全评级 |
|---|---:|---|---|
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | 19.9k | 去除文章中 AI 痕迹的 skill 文件 | [SAFE](https://agentskillshub.top/skill/hardikpandya/stop-slop/) |
| [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | 12.2k | AI 编程 agent 筛除通用 AI 生成的 UI 设计、文本和代码的规则。 | [SAFE](https://agentskillshub.top/skill/miqdadbadjuber/anti-slop/) |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 8.3k | 去除论文和NSF/NIH基金申请中的AI写作痕迹，保持学术文风，让论断有据。适用于 Claude Code、Codex 和 MorphMind 的 skill | [SAFE](https://agentskillshub.top/skill/AIScientists-Dev/academic-humanizer/) |
| [alexgreensh/attention-span](https://github.com/alexgreensh/attention-span) | 1.7k | 让你的 agent 说人话。为 Claude Code、Codex 等提供 ADHD 友好的输出风格，关注内容而非 token。 | [SAFE](https://agentskillshub.top/skill/alexgreensh/attention-span/) |
| [NB-Corp/gpt-with-taste](https://github.com/NB-Corp/gpt-with-taste) | 1.2k | 让GPT-6.2(Sol&Astra)说人话写代码：Codex、Cursor、Claude Code、Grok Build、Kiki等工具提示词与Steer钩子 | [SAFE](https://agentskillshub.top/skill/NB-Corp/gpt-with-taste/) |
| [realrossmanngroup/no_ai_slop_writing_rules](https://github.com/realrossmanngroup/no_ai_slop_writing_rules) | 739 | Claude Code 参考：用 Louis Rossmann 的口吻写作，避免 AI 垃圾。可移植的 CLAUDE.md 和 skills。 | [SAFE](https://agentskillshub.top/skill/realrossmanngroup/no_ai_slop_writing_rules/) |
| [jalaalrd/anti-ai-slop-writing](https://github.com/jalaalrd/anti-ai-slop-writing) | 700 | 消除可检测 AI 模式的 AI 写作 skill，支持 Claude Code、Codex、Cursor、Gemini CLI 等 agent。 | [SAFE](https://agentskillshub.top/skill/jalaalrd/anti-ai-slop-writing/) |
| [iKora128/stop-ai-slop-jp](https://github.com/iKora128/stop-ai-slop-jp) | 496 | 去除日语文章 AI 痕迹的 Claude skill | [SAFE](https://agentskillshub.top/skill/iKora128/stop-ai-slop-jp/) |
| [stephenturner/skill-deslop](https://github.com/stephenturner/skill-deslop) | 467 | 去除科学写作中的 AI 痕迹 | [SAFE](https://agentskillshub.top/skill/stephenturner/skill-deslop/) |
| [matsuikentaro1/humanizer_academic](https://github.com/matsuikentaro1/humanizer_academic) | 342 | 用于去除学术医学论文中 AI 生成痕迹的 Claude Code skill，使其更自然、专业。 | [SAFE](https://agentskillshub.top/skill/matsuikentaro1/humanizer_academic/) |
| [FeedHive/ai-slop-detector](https://github.com/FeedHive/ai-slop-detector) | 178 | 120种让文字读起来像AI垃圾内容的模式，附带适用于Claude Code和Codex的agent skill。 | [SAFE](https://agentskillshub.top/skill/FeedHive/ai-slop-detector/) |
| [gonta223/humanizer-ja](https://github.com/gonta223/humanizer-ja) | 173 | 将AI味日语改写成人类文章的Claude Code skill，含20种模式检查清单和改写指南。 | [SAFE](https://agentskillshub.top/skill/gonta223/humanizer-ja/) |
| [junbolian/Academic-Humanizer](https://github.com/junbolian/Academic-Humanizer) | 147 | 去除中英文论文中的 AI 语气，核验数字、公式、引文和定理表述不变。 | [SAFE](https://agentskillshub.top/skill/junbolian/Academic-Humanizer/) |
| [trina-app/community-humanizer](https://github.com/trina-app/community-humanizer) | 89 | Reddit 和 Clien 评论与帖子的拟人化工具，按各社区真实风格撰写，绝不发帖。 | [SAFE](https://agentskillshub.top/skill/trina-app/community-humanizer/) |
| [haidrrrry/humanize-ai-writing](https://github.com/haidrrrry/humanize-ai-writing) | 35 | 反 AI 套话 system prompt 和 skill，让 ChatGPT、Claude、Gemini、Grok、Kimi 写得像人，禁用常见 AI 话术。 | [SAFE](https://agentskillshub.top/skill/haidrrrry/humanize-ai-writing/) |
| [adewale/anti-slop-writing](https://github.com/adewale/anti-slop-writing) | 27 | 用于编辑文稿，使其读起来不像通用 LLM 输出的 Agent Skill | [SAFE](https://agentskillshub.top/skill/adewale/anti-slop-writing/) |
| [Rimagination/easyunslop](https://github.com/Rimagination/easyunslop) | 25 | 面向中英文学术写作的论文润色 skill，去除 AI 味和重复表达，保留专业术语、作者风格与证据强度。 | [SAFE](https://agentskillshub.top/skill/Rimagination/easyunslop/) |
| [SummerRiversound/human-readable-reports](https://github.com/SummerRiversound/human-readable-reports) | 22 | Agent skill：让 AI 撰写的分析和报告文档更易读、更易分享，减少冗长和废话。 | [SAFE](https://agentskillshub.top/skill/SummerRiversound/human-readable-reports/) |
| [jiutianxvanyin/humanizer-formal](https://github.com/jiutianxvanyin/humanizer-formal) | 22 | 降低商务和学术文本的 AI 生成感，适用于中英文。 | [SAFE](https://agentskillshub.top/skill/jiutianxvanyin/humanizer-formal/) |
| [rblalock/omakaseagent](https://github.com/rblalock/omakaseagent) | 22 | AI agent 工作的主厨标准：12 条规则、审查关卡与项目记忆，一个 skill，秉持匠心品味，杜绝 AI 劣质产出。 | [SAFE](https://agentskillshub.top/skill/rblalock/omakaseagent/) |
| [ItzYourHacker/no-slop](https://github.com/ItzYourHacker/no-slop) | 10 | 止agent的AI废话：简答、小改、先证后交，适配Claude Code、Codex、Antigravity、Cursor、Gemini CLI等的skill。 | [SAFE](https://agentskillshub.top/skill/ItzYourHacker/no-slop/) |
| [impactcrew/dont-be-a-sloperator](https://github.com/impactcrew/dont-be-a-sloperator) | 10 | 别做 sloperator。十条基于原则而非禁词的规则，让 AI 不再像 AI。附 /work skill，要求输出前思考。支持 Claude Code、Ch… | [SAFE](https://agentskillshub.top/skill/impactcrew/dont-be-a-sloperator/) |
| [AvCompDev/humanizer-en](https://github.com/AvCompDev/humanizer-en) | 8 | Claude skill：编辑英文文本，去除赘词和模板化措辞，保留事实与文风。op7418/humanizer-zh 的英文改编版。 | [SAFE](https://agentskillshub.top/skill/AvCompDev/humanizer-en/) |
| [Dexxter182/humanizer-hu](https://github.com/Dexxter182/humanizer-hu) | 8 | 匈牙利语写作 skill：让 agent 输出不像 AI，含26个示例、文档级决策和无 LLM lint，支持 Claude Code、Codex、Curso… | [SAFE](https://agentskillshub.top/skill/Dexxter182/humanizer-hu/) |
| [noobarafat/research-paper-humanizer](https://github.com/noobarafat/research-paper-humanizer) | 8 | 循证 Claude skill：润色 AI 辅助论文，降低 Turnitin、GPTZero、Originality.ai 检测分，不改原意、引用及学术质量 | [SAFE](https://agentskillshub.top/skill/noobarafat/research-paper-humanizer/) |
| [AMishradev/outbound-writing](https://github.com/AMishradev/outbound-writing) | 7 | 去除冷邮件中 AI 痕迹的 Claude Code skill，面向技术人员的创业公司外联反套话工具 | [SAFE](https://agentskillshub.top/skill/AMishradev/outbound-writing/) |
| [henmuc/codex-academic-humanizer](https://github.com/henmuc/codex-academic-humanizer) | 6 | 可改变写作风格的 Codex skill | [SAFE](https://agentskillshub.top/skill/henmuc/codex-academic-humanizer/) |
| [TegarTheGreat/SuperMD](https://github.com/TegarTheGreat/SuperMD) | 5 | 通用的反低质内容系统提示词，可按任意职业组合。 | [SAFE](https://agentskillshub.top/skill/TegarTheGreat/SuperMD/) |
| [barbodshafiee0012-hash/student-exam-skill](https://github.com/barbodshafiee0012-hash/student-exam-skill) | 5 | 一个 Claude skill，像大学生一样回答考试问题，简洁自然，参考伊朗大学教材，只给答案。 | [SAFE](https://agentskillshub.top/skill/barbodshafiee0012-hash/student-exam-skill/) |
| [nakashimatakaya/deslop-ja](https://github.com/nakashimatakaya/deslop-ja) | 5 | 用于发现并修正 AI 生成日语风格的 Claude Code / Codex / claude.ai skill，支持临床研究论文模式。 | [SAFE](https://agentskillshub.top/skill/nakashimatakaya/deslop-ja/) |

**安全评级**是 AgentSkillsHub 对仓库 README 和安装步骤的评级。*待评级*表示目录还没评到它。

预览图是各项目 README 里图片的缩小副本,只收录采用宽松许可证的项目,版权归原作者所有。来源和许可证见 [assets/previews/NOTICE.md](assets/previews/NOTICE.md)。如需移除请提 issue。

## 相关合集

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) —— 同样做法的合集。

## 推荐仓库

提一个 issue 附上 GitHub 链接。它会走和每个条目一样的评审;决定上不上榜的是上面的规则,不是星数。

---

机器可读版本:[`data/skills.json`](data/skills.json)。生成于 2027-01-02。
