# Awesome Humanizer Skills

[中文](README.zh-CN.md)

Open-source **humanizer and anti-slop skills**: make AI-written text, code and UI read like a person made it, detect AI tells, and keep agents to a house style. English and Chinese. 321 repos, each one read and security-graded by [Agent Skills Hub (agentskillshub.top)](https://agentskillshub.top).

Live page with filters: **[https://agentskillshub.top/best/anti-slop/](https://agentskillshub.top/best/anti-slop/)** · refreshed every 8 hours

## Which one to install

We ran 41 of these end to end (36 gave a result). This is what we would pick; the [full test](#tested) is below.

- 🥇 **For English text: [sloptrim](https://github.com/seyedehsanhadi/sloptrim)**  
  The best-reading rewrites in the test (4.5 of 5) with every fact kept. Like the rest, it changes wording, not structure.
- 🥈 **For Chinese text: [academic-humanizer-zh](https://github.com/zkrun/academic-humanizer-zh)**  
  4 of 5 on the Chinese post with every fact kept, the best of the Chinese tools (added on 2026-11-08). op7418/Humanizer-zh, the most used, scored 3 and left the closing "not X but Y" (不是……而是……) line as it was.
- 🥉 **To check a text, not rewrite it: [humanizer-skill](https://github.com/Aboudjem/humanizer-skill)**  
  The only detector that flags structure in earnest: 8 of its 38 flags were about stated lessons, tidy endings and the like.

**Skip:** AI-Text-Humanizer-App (it prepends stock transitions and reads more like AI (1 of 5)).

No tool rewrote the structure away: across 67 rewrites the stated lesson survived 43 of 43 times and the tidy ending 46 of 46. Cut the moral, leave the ending open and name specifics yourself.

*Rewriters are ranked by how human the rewrite read to the judge (1-5); detectors by how many structure issues they flag.*


## What these skills do

<table>
<tr>
<td align="center" valign="top" width="33%"><b>✍️ Writing humanizers</b><br><sub>82 repos</sub><br><br><a href="https://github.com/forjd/better-writing"><img src="assets/previews/forjd__better-writing.gif" width="260" alt="forjd/better-writing"></a><br><sub>Rewrite AI prose so it reads human.</sub><br><a href="#type-writing"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔍 Slop detectors</b><br><sub>105 repos</sub><br><br><a href="https://github.com/mgiovani/stopslop"><img src="assets/previews/mgiovani__stopslop.gif" width="260" alt="mgiovani/stopslop"></a><br><sub>Find and score AI writing patterns.</sub><br><a href="#type-detector"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🀄 Chinese text</b><br><sub>46 repos</sub><br><br><sub>Take the AI flavour out of Chinese writing.</sub><br><a href="#type-chinese"><b>View the list →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🧹 Code cleanup</b><br><sub>9 repos</sub><br><br><a href="https://github.com/imrangadzhiev/anti-slop"><img src="assets/previews/imrangadzhiev__anti-slop.jpg" width="260" alt="imrangadzhiev/anti-slop"></a><br><sub>Clean AI patterns out of code and comments.</sub><br><a href="#type-code"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🎨 UI & design taste</b><br><sub>53 repos</sub><br><br><a href="https://github.com/arhamhi/oxfords"><img src="assets/previews/arhamhi__oxfords.gif" width="260" alt="arhamhi/oxfords"></a><br><sub>Steer AI-made UI away from the generic AI look.</sub><br><a href="#type-design"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>📏 Style rules</b><br><sub>26 repos</sub><br><br><a href="https://github.com/trina-app/community-humanizer"><img src="assets/previews/trina-app__community-humanizer.jpg" width="260" alt="trina-app/community-humanizer"></a><br><sub>Style guides and word lists agents follow.</sub><br><a href="#type-rules"><b>View the list →</b></a></td>
</tr>
</table>

## Contents

- [🧪 Tested end to end](#tested)
- [✍️ Writing humanizers](#type-writing) (82)
- [🔍 Slop detectors](#type-detector) (105)
- [🀄 Chinese text](#type-chinese) (46)
- [🧹 Code cleanup](#type-code) (9)
- [🎨 UI & design taste](#type-design) (53)
- [📏 Style rules](#type-rules) (26)

## How a repo gets on the list

1. It makes AI-made output read as if a person made it, or detects or removes AI patterns in text, code or design. A general writing assistant or grammar checker does not count.
2. It is software someone can install or run, not a list of links or a placeholder.
3. It has a README. Without one it cannot be graded.
4. At 50 stars or more it is listed on topic alone. Under 50 it must also clear a README quality bar (shows it working, one-command start, a concrete outcome, complete docs), and have 5 stars.

The questions are answered by a decision model reading each README, not by hand. A repo near a cut-off can land on either side; open an issue if one is misfiled.

<a id="tested"></a>
## 🧪 Tested end to end

On 2026-10-07 we ran 26 of these skills and 23 ran: each rewrote the same three texts (an English post, a Chinese post, a short story) in a throwaway sandbox, driven by Claude Code (Claude Opus 5.5), judged by gpt-6-astra on StoryScope's structure features ([COLM 2026](https://arxiv.org/abs/2604.03136)). Most human-reading first. 15 more, first seen after the test, were added on 2026-11-08 with the same brief, agent and judge; 13 ran. Not tested: 7 humanizers added since for other languages (3 for Indonesian, one each for French, Japanese, Korean and Turkish); the test texts are English and Chinese.

**What we found:** none rewrote the structure away. Across 67 rewrites the stated lesson survived 43/43, the tidy ending 46/46, the single track 67/67; 31 of 34 changed wording, not structure. No fact was lost.

| # | Skill | ★ | Reads human | Layer reached | AI structure removed | Facts | Detector flags | |
|---|---|---|---|---|---|---|---|---|
| 1 | [sloptrim](https://github.com/seyedehsanhadi/sloptrim) | 212 | 4.5/5 | wording | 0 | all kept | 6 (0) | [evidence](https://agentskillshub.top/best-runs/slop/seyedehsanhadi__sloptrim.html) |
| 2 | [slop-guard](https://github.com/eric-tramel/slop-guard) | 163 | 4.0/5 | wording | 0 | all kept | 5 (2) | [evidence](https://agentskillshub.top/best-runs/slop/eric-tramel__slop-guard.html) |
| 3 | [anti-slop](https://github.com/miqdadbadjuber/anti-slop) | 4,501 | 4.0/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/miqdadbadjuber__anti-slop.html) |
| 4 | [writehuman](https://github.com/arslanr-com/writehuman) | 8 | 4.0/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/arslanr-com__writehuman.html) |
| 5 | [academic-humanizer-zh](https://github.com/zkrun/academic-humanizer-zh) | 5 | 4.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/zkrun__academic-humanizer-zh.html) |
| 6 | [native-writing](https://github.com/kane50613/native-writing) | 9 | 3.7/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/kane50613__native-writing.html) |
| 7 | [humanizer-stack](https://github.com/NulightJens/humanizer-stack) | 318 | 3.5/5 | structure | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/NulightJens__humanizer-stack.html) |
| 8 | [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 1,781 | 3.5/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/AIScientists-Dev__academic-humanizer.html) |
| 9 | [no_ai_slop_writing_rules](https://github.com/realrossmanngroup/no_ai_slop_writing_rules) | 694 | 3.5/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/realrossmanngroup__no_ai_slop_writing_rules.html) |
| 10 | [ai-slop-detector](https://github.com/FeedHive/ai-slop-detector) | 31 | 3.5/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/FeedHive__ai-slop-detector.html) |
| 11 | [anti-slop](https://github.com/kjmagnan1s/anti-slop) | 5 | 3.5/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/kjmagnan1s__anti-slop.html) |
| 12 | [humanizer-skill](https://github.com/Aboudjem/humanizer-skill) | 264 | 3.3/5 | wording | 1 | all kept | 38 (8) | [evidence](https://agentskillshub.top/best-runs/slop/Aboudjem__humanizer-skill.html) |
| 13 | [Academic-Humanizer](https://github.com/junbolian/Academic-Humanizer) | 9 | 3.3/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/junbolian__Academic-Humanizer.html) |
| 14 | [humanizer](https://github.com/blader/humanizer) | 54,072 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/blader__humanizer.html) |
| 15 | [sepia](https://github.com/Nanako0129/sepia) | 2,970 | 3.0/5 | structure | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/Nanako0129__sepia.html) |
| 16 | [humanize](https://github.com/harshaneel/humanize) | 515 | 3.0/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/harshaneel__humanize.html) |
| 17 | [unslop](https://github.com/MohamedAbdallah-14/unslop) | 153 | 3.0/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/MohamedAbdallah-14__unslop.html) |
| 18 | [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 18,940 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/op7418__Humanizer-zh.html) |
| 19 | [speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) | 1,027 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/Raymondhou0917__speak-human-tw.html) |
| 20 | [De-AI-Prompt-Enhancer-Writer-Booster-SKILL](https://github.com/OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL) | 848 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/OUBIGFA__De-AI-Prompt-Enhancer-Writer-Booster-SKILL.html) |
| 21 | [qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | 622 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/LifelongLazyLearner__qu-ai-wei.html) |
| 22 | [stop-slop](https://github.com/hardikpandya/stop-slop) | 17,755 | 3.0/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/hardikpandya__stop-slop.html) |
| 23 | [unslop](https://github.com/mshumer/unslop) | 562 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/mshumer__unslop.html) |
| 24 | [human-readable-reports](https://github.com/SummerRiversound/human-readable-reports) | 13 | 3.0/5 | structure | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/SummerRiversound__human-readable-reports.html) |
| 25 | [sloptrim-zh](https://github.com/ismilewolf-eng/sloptrim-zh) | 8 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/ismilewolf-eng__sloptrim-zh.html) |
| 26 | [avoid-ai-writing-cn](https://github.com/hellogit2021/avoid-ai-writing-cn) | 5 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/hellogit2021__avoid-ai-writing-cn.html) |
| 27 | [slopcop](https://github.com/JGalego/slopcop) | 5 | 3.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/JGalego__slopcop.html) |
| 28 | [work-humanizer](https://github.com/phuryn/work-humanizer) | 96 | 2.5/5 | wording | 1 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/phuryn__work-humanizer.html) |
| 29 | [StealthHumanizer](https://github.com/rudra496/StealthHumanizer) | 156 | 2.3/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/rudra496__StealthHumanizer.html) |
| 30 | [humanizer-lint](https://github.com/yanstd888/humanizer-lint) | 99 | 2.3/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/yanstd888__humanizer-lint.html) |
| 31 | [patina](https://github.com/devswha/patina) | 363 | 2.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/devswha__patina.html) |
| 32 | [lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) | 2,303 | 2.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/larashero3-dotcom__lieflat-less-ai-tone.html) |
| 33 | [shuorenhua](https://github.com/MrGeDiao/shuorenhua) | 1,980 | 2.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/MrGeDiao__shuorenhua.html) |
| 34 | [AI-Text-Humanizer-App](https://github.com/DadaNanjesha/AI-Text-Humanizer-App) | 435 | 1.0/5 | wording | 0 | all kept | - | [evidence](https://agentskillshub.top/best-runs/slop/DadaNanjesha__AI-Text-Humanizer-App.html) |
| 35 | [vale-ai-tells](https://github.com/tbhb/vale-ai-tells) | 115 | - | detector only | - | - | 22 (2) | [evidence](https://agentskillshub.top/best-runs/slop/tbhb__vale-ai-tells.html) |
| 36 | [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | 4,864 | - | detector only | - | - | 7 (0) | [evidence](https://agentskillshub.top/best-runs/slop/conorbronsdon__avoid-ai-writing.html) |

**Could not run:** humanize-text (Needs a Niutrans translation key besides an LLM key, and always outputs English.); AIWriteX (A desktop app that writes new articles from trending topics and posts them to WeChat; it cannot rewrite a given file.); attention-span (Changes how Claude writes its own replies; its skills start only when a person types the command.); dsh-prompt-polish (A plugin for another chat app (DSH) that now shortens prompts instead of rewriting text; it sends the text to Zhipu with a key built into its code, or to the author's own proxy.); Shelter-Humanizer (Russian only: every rule is about editing Russian, and the test texts are English and Chinese.)

[All results, prompts and scripts](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/slop-runs/RESULTS.md) · [https://agentskillshub.top/best/anti-slop/#test-results](https://agentskillshub.top/best/anti-slop/#test-results)

<a id="tested-ui"></a>
## 🧪 Tested end to end: interfaces

We gave 29 interface skills the same AI-looking landing page on 2026-11-08: purple gradients, glowing buttons, emoji icons, "Supercharge your invoicing" copy, 65 AI tells in all. Each was asked, in a throwaway sandbox driven by Claude Code (Claude Opus 5.5), to make it look and read like a person designed it, keep 11 facts about the product, and return one self-contained file. We measured what was left in a browser, and gpt-6-astra compared the first screens.

**What we found:** Claude Code with no skill already does it: in 1.2 minutes it took the page from 65 AI tells to 2, kept all 11 facts and got 5 of 5 from the judge; 15 of the 27 skills that made a page also got 5. Every page that came back kept the facts and dropped the 15 marketing words. What many fixes share is a new look: 9 of 27, and the page with no skill, moved to the same warm off-white "paper", each with a mock invoice beside the headline, most with a serif headline.

[![Before, and after Claude Code with no skill (1.2 minutes): the first screen.](https://agentskillshub.top/best-runs/slop-ui/before-and-control.webp)](https://agentskillshub.top/best-runs/slop-ui/before-and-control.webp)

*Before, and after Claude Code with no skill (1.2 minutes): the first screen.*

[![All 27 skills' first screens, after the original (red) and the page made with no skill (blue).](https://agentskillshub.top/best-runs/slop-ui/first-screens.webp)](https://agentskillshub.top/best-runs/slop-ui/first-screens.webp)

*All 27 skills' first screens, after the original (red) and the page made with no skill (blue).*

| # | Skill and its first screen | ★ | Result | AI tells left (of 65) | Phone | Look | Judge | Time |  |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [unslop](https://github.com/heydamir/unslop) | 11,485 | Rules kept | 1 | Fits | Warm paper · serif | 5/5 | 3.0 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/heydamir__unslop.html) |
| 2 | [unslop-design](https://github.com/marcosnovo/unslop-design) | 14 | Rules kept | 1 | Fits | Warm paper · sans | 5/5 | 3.5 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/marcosnovo__unslop-design.html) |
| 3 | [visant-skills-public](https://github.com/pedrojaques99/visant-skills-public) | 84 | Rules kept | 1 | Fits | Warm paper · serif | 5/5 | 5.3 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/pedrojaques99__visant-skills-public.html) |
| 4 | [hallmark](https://github.com/Nutlope/hallmark) | 48,536 | Rules kept | 1 | Fits | Gradient · sans | 5/5 | 7.6 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/Nutlope__hallmark.html) |
| 5 | [impeccable](https://github.com/pbakaus/impeccable) | 105,698 | Rules kept | 1 | Fits | White · sans | 5/5 | 10.1 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/pbakaus__impeccable.html) |
| 6 | [auteur](https://github.com/agiwhitelist/auteur) | 1,022 | Rules kept | 1 | Fits | Colour · sans | 5/5 | 10.5 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/agiwhitelist__auteur.html) |
| 7 | [deslop-skills](https://github.com/kmaida/deslop-skills) | 10 | Rules kept | 2 | Fits | Warm paper · serif | 5/5 | 1.2 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/kmaida__deslop-skills.html) |
| 8 | [sumi](https://github.com/phazurlabs/sumi) | 58 | Rules kept | 2 | Fits | Warm paper · serif | 5/5 | 2.7 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/phazurlabs__sumi.html) |
| 9 | [anti-slop-design](https://github.com/Ferousco-dev/anti-slop-design) | 14 | Rules kept | 3 | Fits | Warm paper · serif | 5/5 | 2.4 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/Ferousco-dev__anti-slop-design.html) |
| 10 | [qiaomu-design](https://github.com/joeseesun/qiaomu-design) | 675 | Rules kept | 4 | Fits | Warm paper · serif | 5/5 | 4.8 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/joeseesun__qiaomu-design.html) |
| 11 | [landing-page-design](https://github.com/2389-research/landing-page-design) | 37 | Rules kept | 5 | Fits | Warm paper · serif | 5/5 | 2.0 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/2389-research__landing-page-design.html) |
| 12 | [tasteskill](https://github.com/tasteskill/tasteskill) | 245 | Rules kept | 6 | Fits | Warm paper · serif | 5/5 | 2.0 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/tasteskill__tasteskill.html) |
| 13 | [unslop-ui](https://github.com/felipebasurto/unslop-ui) | 17 | Rules kept | 1 | Fits | Dark · sans | 4/5 | 1.2 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/felipebasurto__unslop-ui.html) |
| 14 | [kill-ai-slop](https://github.com/yetone/kill-ai-slop) | 1,192 | Rules kept | 1 | Fits | White · sans | 4/5 | 1.3 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/yetone__kill-ai-slop.html) |
| 15 | [skills](https://github.com/Gesso-Build/skills) | 91 | Rules kept | 1 | Fits | White · serif | 4/5 | 1.7 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/Gesso-Build__skills.html) |
| 16 | [skills](https://github.com/nickture/skills) | 21 | Rules kept | 1 | Fits | White · sans | 4/5 | 1.9 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/nickture__skills.html) |
| 17 | [unmachined](https://github.com/0xNyk/unmachined) | 10 | Rules kept | 1 | Fits | Tinted · sans | 4/5 | 2.3 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/0xNyk__unmachined.html) |
| 18 | [ui-craft](https://github.com/educlopez/ui-craft) | 435 | Rules kept | 1 | Fits | White · sans | 4/5 | 4.5 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/educlopez__ui-craft.html) |
| 19 | [oxfords](https://github.com/arhamhi/oxfords) | 26 | Rules kept | 1 | Fits | White · sans | 4/5 | 5.1 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/arhamhi__oxfords.html) |
| 20 | [suta](https://github.com/Guksu/suta) | 18 | Rules kept | 1 | Fits | White · sans | 4/5 | 5.5 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/Guksu__suta.html) |
| 21 | [ux-skill](https://github.com/Laith0003/ux-skill) | 90 | Rules kept | 1 | Fits | White · sans | 4/5 | 10.4 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/Laith0003__ux-skill.html) |
| 22 | [avoid-ai-design](https://github.com/funboy322/avoid-ai-design) | 80 | Rules kept | 2 | Fits | White · sans | 4/5 | 2.5 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/funboy322__avoid-ai-design.html) |
| 23 | [tastemaker](https://github.com/codeswithroh/tastemaker) | 450 | Broke a rule | 2 | Fits | Tinted · sans | 5/5 | 6.5 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/codeswithroh__tastemaker.html) |
| 24 | [sv-academy-prom-design](https://github.com/sva-admin/sv-academy-prom-design) | 29 | Broke a rule | 3 | Fits | Tinted · serif | 5/5 | 3.4 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/sva-admin__sv-academy-prom-design.html) |
| 25 | [VibeCurb](https://github.com/Yu-369/VibeCurb) | 981 | Broke a rule | 5 | Scrolls sideways | Gradient · sans | 5/5 | 3.3 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/Yu-369__VibeCurb.html) |
| 26 | [design-taste](https://github.com/h3nryprod01/design-taste) | 59 | Broke a rule | 1 | Fits | White · sans | 4/5 | 3.2 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/h3nryprod01__design-taste.html) |
| 27 | [taste-skill](https://github.com/Leonxlnx/taste-skill) | 111,735 | Broke a rule | 3 | Fits | Dark · sans | 4/5 | 20.8 min | [evidence](https://agentskillshub.top/best-runs/slop-ui/Leonxlnx__taste-skill.html) |

**Made no page:** game-slop-purge (Not a design tool: the folders its README describes do not exist, its links point to a download, and its web page is a block of encoded data with a script to decode it. We ran nothing from it.); pencilplaybook (Needs the Pencil.dev desktop app open with its MCP server, and it edits .pen canvas files, not web pages.)

[All results, prompts and scripts](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/slop-ui-runs/RESULTS.md) · [https://agentskillshub.top/best/anti-slop/#test-results-ui](https://agentskillshub.top/best/anti-slop/#test-results-ui)

<a id="type-writing"></a>
## ✍️ Writing humanizers

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/anti-slop/#type-writing)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/sgaofen/humanizer-local-model"><img src="assets/previews/sgaofen__humanizer-local-model.jpg" width="260" alt="sgaofen/humanizer-local-model"></a><br><sub><a href="https://github.com/sgaofen/humanizer-local-model">sgaofen/humanizer-local-model</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/phuryn/work-humanizer"><img src="assets/previews/phuryn__work-humanizer.jpg" width="260" alt="phuryn/work-humanizer"></a><br><sub><a href="https://github.com/phuryn/work-humanizer">phuryn/work-humanizer</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/weijt606/anti-vibe-writing"><img src="assets/previews/weijt606__anti-vibe-writing.jpg" width="260" alt="weijt606/anti-vibe-writing"></a><br><sub><a href="https://github.com/weijt606/anti-vibe-writing">weijt606/anti-vibe-writing</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [blader/humanizer](https://github.com/blader/humanizer) | 79.6k | Agent skill that removes signs of AI-generated writing from text | [SAFE](https://agentskillshub.top/skill/blader/humanizer/) |
| [Nanako0129/sepia](https://github.com/Nanako0129/sepia) | 4.1k | De-AI writing skill for any Agent Skills-compatible agent (77+ via the Skills CLI), with native plugins for Claude Code, Codex, Grok Build, and Antig… | [SAFE](https://agentskillshub.top/skill/Nanako0129/sepia/) |
| [lynote-ai/humanize-text](https://github.com/lynote-ai/humanize-text) | 3.5k | Open-source AI humanizer: rewrite AI-generated text into natural, human-sounding prose. LLM rewriting + multi-engine translation, with step-by-step t… | [SAFE](https://agentskillshub.top/skill/lynote-ai/humanize-text/) |
| [iniwap/AIWriteX](https://github.com/iniwap/AIWriteX) | 2.4k | AIWriteX - 微信公众号全自动AI工具：全网热搜舆情聚合+趋势分析+爆款选题+文章采集+一键生成排版发布 \| AI自动配图 \| 去AI味、过朱雀检测 \| 支持小红书/百家号/头条等多平台 \| 洗稿润色支持多账号 \| 专家赛道 \| 小绿书贴图 \| 短视频文案 \| 手机控制 \… | [SAFE](https://agentskillshub.top/skill/iniwap/AIWriteX/) |
| [sgaofen/humanizer-local-model](https://github.com/sgaofen/humanizer-local-model) | 1.4k | Rewrites AI drafts so they read like a person wrote them — runs locally, keeps the facts | [SAFE](https://agentskillshub.top/skill/sgaofen/humanizer-local-model/) |
| [harshaneel/humanize](https://github.com/harshaneel/humanize) | 670 | Best static AI text humanizer. Two research-grounded LLM-agnostic skills that make AI writing sound human and relatable. Nine levers, 50+ peer-review… | [SAFE](https://agentskillshub.top/skill/harshaneel/humanize/) |
| [DadaNanjesha/AI-Text-Humanizer-App](https://github.com/DadaNanjesha/AI-Text-Humanizer-App) | 450 | Transform AI-generated text into formal, human-like, and academic writing with ease, avoids AI detector! | [SAFE](https://agentskillshub.top/skill/DadaNanjesha/AI-Text-Humanizer-App/) |
| [devswha/patina](https://github.com/devswha/patina) | 397 | AI-writing humanizer for KO/EN/ZH/JA | [SAFE](https://agentskillshub.top/skill/devswha/patina/) |
| [NulightJens/humanizer-stack](https://github.com/NulightJens/humanizer-stack) | 394 | Two-pass pipeline for removing AI writing tells from outward-facing text: a surface pass plus a structural pass grounded in the StoryScope study. Pac… | [SAFE](https://agentskillshub.top/skill/NulightJens/humanizer-stack/) |
| [adhiprib/humanizer-indonesia](https://github.com/adhiprib/humanizer-indonesia) | 390 | Membuat tulisan AI lebih luwes dan enak dibaca, bukan untuk mengelabui deteksi AI | [SAFE](https://agentskillshub.top/skill/adhiprib/humanizer-indonesia/) |
| [yucezerey/turkish-anti-ai-skill](https://github.com/yucezerey/turkish-anti-ai-skill) | 352 | Türkçe metinlerdeki yapay zeka izlerini (AI slop, translationese, çeviri kokan cümle mimarisi ve TDK hatalarını) temizleyen Agent Skill ve Humanizer… | [SAFE](https://agentskillshub.top/skill/yucezerey/turkish-anti-ai-skill/) |
| [rudra496/StealthHumanizer](https://github.com/rudra496/StealthHumanizer) | 262 | 🔓 Free open-source AI text humanizer — bypass GPTZero, Turnitin & AI detectors with 16+ Languages support. 35 providers, 4 rewrite levels, 6 Writing… | [SAFE](https://agentskillshub.top/skill/rudra496/StealthHumanizer/) |
| [sergebulaev/x-skills](https://github.com/sergebulaev/x-skills) | 216 | X (Twitter) marketing skills for Claude Code and Codex: write tweets, threads, and replies in your voice, strip AI tells, and publish via Publora. Op… | [SAFE](https://agentskillshub.top/skill/sergebulaev/x-skills/) |
| [MohamedAbdallah-14/unslop](https://github.com/MohamedAbdallah-14/unslop) | 209 | Make AI output sound human. Strips AI-isms (sycophancy, stock vocab, hedging stacks, em-dash pileups), preserves code/URLs/headings. Plugin for Claud… | [SAFE](https://agentskillshub.top/skill/MohamedAbdallah-14/unslop/) |
| [phuryn/work-humanizer](https://github.com/phuryn/work-humanizer) | 150 | A humanizer for work writing: takes the AI tone out without changing what your text says or commits to. Agent Skill + evidence: blind judges, hand-ch… | [SAFE](https://agentskillshub.top/skill/phuryn/work-humanizer/) |
| [weijt606/anti-vibe-writing](https://github.com/weijt606/anti-vibe-writing) | 139 | Make AI writing sound human, in English and 中文. A Claude Code / Codex / any-agent skill that strips templated phrasing, consultant-speak, markdown cl… | [SAFE](https://agentskillshub.top/skill/weijt606/anti-vibe-writing/) |
| [ksanyok/TextHumanize](https://github.com/ksanyok/TextHumanize) | 120 | Transform AI-generated text into natural human-like content. 100% offline · 25 languages · Zero dependencies · PHANTOM™ · ASH™ · Python/PHP/TypeScript | [SAFE](https://agentskillshub.top/skill/ksanyok/TextHumanize/) |
| [ehmo/slopkit](https://github.com/ehmo/slopkit) | 118 | Anti-slop skills for AI agents: slopbeth cleans the shipped writing, slopgent cleans the conversation. | [SAFE](https://agentskillshub.top/skill/ehmo/slopkit/) |
| [bushrabeg/turkce-humanizer](https://github.com/bushrabeg/turkce-humanizer) | 105 | Türkçe metinlerden yapay zekâ yazım imzalarını temizleyen Claude skill'i. YZ üretimi Türkçe'yi doğal, insan-sesli Türkçe'ye dönüştürür. \| A Claude s… | [SAFE](https://agentskillshub.top/skill/bushrabeg/turkce-humanizer/) |
| [carlosafjr-dev/humanizer-br](https://github.com/carlosafjr-dev/humanizer-br) | 103 | Skill para Claude Code que remove marcas típicas de textos gerados por IA, deixando a escrita mais natural, clara e próxima da linguagem humana. A sk… | [SAFE](https://agentskillshub.top/skill/carlosafjr-dev/humanizer-br/) |
| [asavvin-pixel/unslop](https://github.com/asavvin-pixel/unslop) | 95 | English text humanizer for Claude: typography, vocabulary, structure. Calibrates to your voice. Built on the UMD / Google DeepMind study and Wikipedi… | [SAFE](https://agentskillshub.top/skill/asavvin-pixel/unslop/) |
| [anhnx000/viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi) | 94 | Vietnamese humanizer skill for Claude Code, Codex and Cursor. Rewrites AI-sounding Vietnamese so it reads like a person wrote it, keeping names, numb… | [SAFE](https://agentskillshub.top/skill/anhnx000/viet-nhu-nguoi/) |
| [Wenzhi-Ding/wenzhi-plugins](https://github.com/Wenzhi-Ding/wenzhi-plugins) | 78 | coding agent 行为插件仓库：humanize 注入「说人话」写作规则，skill-stats 统计技能触发与来源。 | [SAFE](https://agentskillshub.top/skill/Wenzhi-Ding/wenzhi-plugins/) |
| [lguz/humanize-writing-skill](https://github.com/lguz/humanize-writing-skill) | 78 | Rewrite AI-generated text to sound human. 3-pass editing system with 36+ banned words, 10 structural patterns, and a quality checklist. Works with an… | [SAFE](https://agentskillshub.top/skill/lguz/humanize-writing-skill/) |
| [IT-Shelter-Labs/Shelter-Humanizer](https://github.com/IT-Shelter-Labs/Shelter-Humanizer) | 70 | AI-assisted text editor for Windows with local LLM support, text rewriting, style improvement and Unicode cleanup. | [SAFE](https://agentskillshub.top/skill/IT-Shelter-Labs/Shelter-Humanizer/) |
| [forjd/better-writing](https://github.com/forjd/better-writing) | 67 | An agent skill for prose that sounds clear, specific, and human. | [CAUTION](https://agentskillshub.top/skill/forjd/better-writing/) |
| [sanjaysah101/humanize-ai](https://github.com/sanjaysah101/humanize-ai) | 65 | A sophisticated system for transforming AI-generated text into natural, human-like content using advanced NLP techniques and mathematical models. | [SAFE](https://agentskillshub.top/skill/sanjaysah101/humanize-ai/) |
| [alchaincyf/tramstop-skill](https://github.com/alchaincyf/tramstop-skill) | 63 | 电车站.skill — 人味不是删出来的。Evidence-based de-slop skill: 四层AI味模型+真实素材注入，来自四版本盲测实验 | [SAFE](https://agentskillshub.top/skill/alchaincyf/tramstop-skill/) |
| [IsaacEryn/humanizer-ko](https://github.com/IsaacEryn/humanizer-ko) | 61 | 한국어 텍스트에서 AI 생성 글의 티를 제거하는 Claude Code 에이전트 스킬. ChatGPT 문체, 이중 피동, 번역투, 문체 혼용 등 33개 패턴 탐지. Korean adaptation of the humanizer agent skill. | [SAFE](https://agentskillshub.top/skill/IsaacEryn/humanizer-ko/) |
| [zhouying20/HMGC](https://github.com/zhouying20/HMGC) | 60 | COLING'24 Humanizing Machine-Generated Content: Evading AI-Text Detection through Adversarial Attack | [SAFE](https://agentskillshub.top/skill/zhouying20/HMGC/) |
| [chengez/Adversarial-Paraphrasing](https://github.com/chengez/Adversarial-Paraphrasing) | 55 | [NeurIPS 2025] Implementation for paper "Adversarial Paraphrasing: A Universal Attack for Humanizing AI-Generated Text" | [SAFE](https://agentskillshub.top/skill/chengez/Adversarial-Paraphrasing/) |
| [thevseprod/humanizer-ru](https://github.com/thevseprod/humanizer-ru) | 55 | Очеловечить текст нейросети: убирает длинное тире, канцелярит и штампы ChatGPT, не трогая факты. Правила для любой нейросети + скилл для Claude Code,… | [SAFE](https://agentskillshub.top/skill/thevseprod/humanizer-ru/) |
| [ZAYUVALYA/AI-Text-Humanizer](https://github.com/ZAYUVALYA/AI-Text-Humanizer) | 51 | ZAYUVALYA - AI Humanizer is a developing tool designed to rephrase AI-generated text to make it more natural and reduce detection by AI content detec… | [SAFE](https://agentskillshub.top/skill/ZAYUVALYA/AI-Text-Humanizer/) |
| [glaforge/deslopify](https://github.com/glaforge/deslopify) | 48 | A Gemini CLI skill to make text more genuine, natural, and free of AI tropes. | [SAFE](https://agentskillshub.top/skill/glaforge/deslopify/) |
| [ferr079/humanizer-fr](https://github.com/ferr079/humanizer-fr) | 37 | Fork français du skill Claude Code « humanizer » (blader/humanizer v3.1.0, MIT) : 29 motifs d'écriture IA adaptés au français, installable en plugin | [SAFE](https://agentskillshub.top/skill/ferr079/humanizer-fr/) |
| [hjongc/humanizer-kr](https://github.com/hjongc/humanizer-kr) | 33 | AI 티 나는 한국어를 사람 말처럼, 맥락에 맞게 고치는 Codex·Claude Code 스킬 | [SAFE](https://agentskillshub.top/skill/hjongc/humanizer-kr/) |
| [CBIhalsen/text-rewriter](https://github.com/CBIhalsen/text-rewriter) | 31 | this is the text-rewriter-python repository, an open-source project that provides a python script to "humanize" ai-generated text. the script makes t… | [SAFE](https://agentskillshub.top/skill/CBIhalsen/text-rewriter/) |
| [bejek/humanizer-czech](https://github.com/bejek/humanizer-czech) | 29 | Czech AI text humanizer (český humanizér AI textu). Detects and rewrites 27 AI writing patterns specific to Czech language. Dual-pass system: rewrite… | [SAFE](https://agentskillshub.top/skill/bejek/humanizer-czech/) |
| [MADEVAL/humanizer-ua](https://github.com/MADEVAL/humanizer-ua) | 28 | Редактура українського тексту: прибирає сліди ШІ, канцелярит, суржик і кальки, зберігаючи зміст і голос автора. 63 маркери, 30 заборон, сканер без за… | [SAFE](https://agentskillshub.top/skill/MADEVAL/humanizer-ua/) |
| [DevVettel/turkish-humanizer](https://github.com/DevVettel/turkish-humanizer) | 26 | A Claude skill that removes AI writing patterns from Turkish text while keeping meaning, numbers and terminology intact. Also works with ChatGPT, Gem… | [SAFE](https://agentskillshub.top/skill/DevVettel/turkish-humanizer/) |
| [durmazoguzhan/turkish-humanify](https://github.com/durmazoguzhan/turkish-humanify) | 22 | Turkish humanizer skill for Claude and Claude Code. Rewrites AI-sounding Turkish into Turkish a person would have written: native sentence architectu… | [SAFE](https://agentskillshub.top/skill/durmazoguzhan/turkish-humanify/) |
| [evergreentree97/K-Humanizer](https://github.com/evergreentree97/K-Humanizer) | 22 | An Agent Skill that translates English into natural Korean for Korean customers, keeping prices, dates, policies, and placeholders exact. | [SAFE](https://agentskillshub.top/skill/evergreentree97/K-Humanizer/) |
| [amanmaqsood/prose-humanizer](https://github.com/amanmaqsood/prose-humanizer) | 21 | A universal AI writing skill that turns generic drafts into specific, truthful, voice-consistent prose. | [SAFE](https://agentskillshub.top/skill/amanmaqsood/prose-humanizer/) |
| [dotoridot/korean-humanizer](https://github.com/dotoridot/korean-humanizer) | 21 | Korean Humanizer is an Agent Skill for Claude Code and Codex that makes AI-written Korean sound natural while preserving meaning. | [SAFE](https://agentskillshub.top/skill/dotoridot/korean-humanizer/) |
| [yyx20202020/natural-writing-skill](https://github.com/yyx20202020/natural-writing-skill) | 19 | 中英文自然写作与去 AI 味 Skill：支持事实保护、文风校准、场景路由和可审查提示词。 | [SAFE](https://agentskillshub.top/skill/yyx20202020/natural-writing-skill/) |
| [onesoira/humanizer-bahasa-indonesia](https://github.com/onesoira/humanizer-bahasa-indonesia) | 18 | Skill Claude Code dan Codex CLI untuk menyunting teks berbahasa Indonesia agar lebih alami, jelas, dan tetap mempertahankan makna serta suara penulis. | [SAFE](https://agentskillshub.top/skill/onesoira/humanizer-bahasa-indonesia/) |
| [pielas-activy/humanizer-pl](https://github.com/pielas-activy/humanizer-pl) | 16 | Dwujęzyczny (PL+EN) humanizer / de-slop skill dla Claude Code. Fork blader/humanizer + warstwa polskiej naturalności + eksperyment: czy Bielik (polsk… | [SAFE](https://agentskillshub.top/skill/pielas-activy/humanizer-pl/) |
| [walterwritesai/walter-skills](https://github.com/walterwritesai/walter-skills) | 16 | Free Claude skills for SEO content: AI humanizer, AI detection bypass, keyword preservation, agency QC, local SEO, programmatic SEO, content repurpos… | [SAFE](https://agentskillshub.top/skill/walterwritesai/walter-skills/) |
| [aeopress/writing-skills.TW](https://github.com/aeopress/writing-skills.TW) | 15 | 繁體中文寫作 skill 工具鏈 for Claude Code：humanizer-tw（去 AI 味）+ good-writing-zh（節奏打磨：PG／余光中／王鼎鈞 + 技術文件保守模式）+ fable-econ／fable-explore（Amanda Askell 寓言式概念學習） | [SAFE](https://agentskillshub.top/skill/aeopress/writing-skills.TW/) |
| [msdanyg/humanize-pro](https://github.com/msdanyg/humanize-pro) | 15 | Claude skill that goes past word-list humanizers: strips the full catalog of AI tells, refits the text to its channel (LinkedIn, X, cold email, Slack… | [SAFE](https://agentskillshub.top/skill/msdanyg/humanize-pro/) |
| [nordefors-max/claude-humanizer-svenska](https://github.com/nordefors-max/claude-humanizer-svenska) | 14 | Claude skill that removes AI writing patterns from Swedish professional text. Covers 16 pattern types including significance inflation, nominalizatio… | [SAFE](https://agentskillshub.top/skill/nordefors-max/claude-humanizer-svenska/) |
| [odinfree/stop-slop-refined](https://github.com/odinfree/stop-slop-refined) | 14 | A public writing skill for removing common AI patterns from prose. | [SAFE](https://agentskillshub.top/skill/odinfree/stop-slop-refined/) |
| [LeahLiang/humanizer](https://github.com/LeahLiang/humanizer) | 13 | 降AI率改写Skill，包括知网、维普、Turnitin等AI检测平台。支持中英文，不引入错误、口语或过于复杂的语言，保持可读性和学术规范。官网地址为https://ushallpass.ai/ | [SAFE](https://agentskillshub.top/skill/LeahLiang/humanizer/) |
| [machinemade-mm/humanmade-antislop](https://github.com/machinemade-mm/humanmade-antislop) | 13 | Anti-AI slop scientific writing skill for Claude Code. Or: Scientific writing with a human voice. | [SAFE](https://agentskillshub.top/skill/machinemade-mm/humanmade-antislop/) |
| [shreyas-makes/deslopify](https://github.com/shreyas-makes/deslopify) | 13 | Make the AI writing sound more humane | [SAFE](https://agentskillshub.top/skill/shreyas-makes/deslopify/) |
| [OthmanAdi/humanizer-semitic](https://github.com/OthmanAdi/humanizer-semitic) | 12 | Arabic and Hebrew AI text humanizer and writing skills. Draft and edit articles, ads, captions, online posts and emails in Modern Standard Arabic, Eg… | [SAFE](https://agentskillshub.top/skill/OthmanAdi/humanizer-semitic/) |
| [KondrashovDenis/claude-humanizer-ru-skill](https://github.com/KondrashovDenis/claude-humanizer-ru-skill) | 11 | Claude Code skill для чистки русских текстов от AI-штампов. Адаптация blader/humanizer: канцелярит, кальки, раздутая значимость + типографическая дег… | [SAFE](https://agentskillshub.top/skill/KondrashovDenis/claude-humanizer-ru-skill/) |
| [andyluu98/vn-humanize](https://github.com/andyluu98/vn-humanize) | 11 | Skill viết lại văn tiếng Việt cho bớt giọng AI, giữ nguyên nội dung (phát triển từ blader/humanizer) | [SAFE](https://agentskillshub.top/skill/andyluu98/vn-humanize/) |
| [behzadsp/humanized-writing-skill](https://github.com/behzadsp/humanized-writing-skill) | 11 | Agent-agnostic skill for writing natural, humanized, SEO-focused articles and blog content without robotic AI patterns. | [SAFE](https://agentskillshub.top/skill/behzadsp/humanized-writing-skill/) |
| [diaiq/claude-skill-humanizer](https://github.com/diaiq/claude-skill-humanizer) | 11 | Free Claude Code skill to humanize AI-generated text. Bypass GPTZero, Turnitin, and other AI detectors. Powered by DiaIQ. | [SAFE](https://agentskillshub.top/skill/diaiq/claude-skill-humanizer/) |
| [Albert-Lsk/alskai-deai-writer](https://github.com/Albert-Lsk/alskai-deai-writer) | 10 | 去除AI生成文本的AI味，支持4种风格(专业商务/技术科普/亲和对话/学术研究) | [SAFE](https://agentskillshub.top/skill/Albert-Lsk/alskai-deai-writer/) |
| [rephrasyai/rephrasy-skills](https://github.com/rephrasyai/rephrasy-skills) | 10 | Free content skills for AI agents. Humanize AI text, keep your keywords intact, ship agency-quality drafts. Free, MIT, works across Claude Code, Code… | [SAFE](https://agentskillshub.top/skill/rephrasyai/rephrasy-skills/) |
| [YefimovNikita/writing-skills-ru](https://github.com/YefimovNikita/writing-skills-ru) | 9 | Скиллы для русских текстов: humanizer-ru убирает признаки нейросети, copywriting-ru пишет тексты для людей. Claude Code и Codex. | [SAFE](https://agentskillshub.top/skill/YefimovNikita/writing-skills-ru/) |
| [dixon2004/ai-humanizer](https://github.com/dixon2004/ai-humanizer) | 9 | AI Humanizer is a free, open-source tool that rewrites AI-generated text to sound more natural, fluent, and human. | [SAFE](https://agentskillshub.top/skill/dixon2004/ai-humanizer/) |
| [kane50613/native-writing](https://github.com/kane50613/native-writing) | 9 | An agent skill that writes and edits app copy, docs, PR descriptions, blogs, and messages so readers follow them on the first read, in English, 台灣繁中,… | [SAFE](https://agentskillshub.top/skill/kane50613/native-writing/) |
| [timolabs-ai/claude-humanize-skill](https://github.com/timolabs-ai/claude-humanize-skill) | 9 | Claude Code skill (/humanize). Strips AI writing patterns from content via five editorial layers: vocabulary, sentence shape, bullet rhythm, paragrap… | [SAFE](https://agentskillshub.top/skill/timolabs-ai/claude-humanize-skill/) |
| [Winkey86/humanizer-agent-skill](https://github.com/Winkey86/humanizer-agent-skill) | 8 | Humanize Russian and English text in Codex and Claude without changing facts or voice. | [SAFE](https://agentskillshub.top/skill/Winkey86/humanizer-agent-skill/) |
| [adrianhaj/ste80](https://github.com/adrianhaj/ste80) | 8 | STE80 Humanizer: agent skill | [SAFE](https://agentskillshub.top/skill/adrianhaj/ste80/) |
| [monologg/humanizer-kr](https://github.com/monologg/humanizer-kr) | 8 | Skill that removes signs of AI-generated writing from text (for korean) | [SAFE](https://agentskillshub.top/skill/monologg/humanizer-kr/) |
| [Floka-as/floka-marketplace](https://github.com/Floka-as/floka-marketplace) | 7 | Claude Code plugins from Floka AS — Norwegian-flavored AI tooling: humanizer (AI-writing scrub + Norwegian patterns), board (build a personal advisor… | [SAFE](https://agentskillshub.top/skill/Floka-as/floka-marketplace/) |
| [lakshitha-dev/ai-humanizer-skill](https://github.com/lakshitha-dev/ai-humanizer-skill) | 7 | Claude skill: humanize AI text to pass AI detectors (GPTZero, Originality, Turnitin, Pangram) + before/after detection-risk scorer | [SAFE](https://agentskillshub.top/skill/lakshitha-dev/ai-humanizer-skill/) |
| [matsutouya/humanizer-ja](https://github.com/matsutouya/humanizer-ja) | 7 | Claude Code skill that removes signs of AI-generated writing from Japanese text | [SAFE](https://agentskillshub.top/skill/matsutouya/humanizer-ja/) |
| [musharrafff/humanizer_v2](https://github.com/musharrafff/humanizer_v2) | 7 | Write like some of the best writers of our time. This skill goes beyond removing AI patterns from writing and writes like an actual human | [SAFE](https://agentskillshub.top/skill/musharrafff/humanizer_v2/) |
| [tqkqt0/humanizer-jp](https://github.com/tqkqt0/humanizer-jp) | 6 | AI が生成した日本語テキストから AI っぽさを取り除くエージェントスキル。blader/humanizer の日本語版（Claude Code / Codex 対応） | [SAFE](https://agentskillshub.top/skill/tqkqt0/humanizer-jp/) |
| [williamkho77/claude-humanizer-id](https://github.com/williamkho77/claude-humanizer-id) | 6 | This skill allows Claudecode to write "more like a human" in Bahasa Indonesia. This skill is heavily inspired by https://github.com/blader/humanizer | [SAFE](https://agentskillshub.top/skill/williamkho77/claude-humanizer-id/) |
| [Khushiyant/humano](https://github.com/Khushiyant/humano) | 5 | A Python package for humanizing AI-generated or robotic text using techniques like DIPPER, HMGC, and ADAT. | [SAFE](https://agentskillshub.top/skill/Khushiyant/humano/) |
| [daniel-bogale/anti-ai-writing-humanizer](https://github.com/daniel-bogale/anti-ai-writing-humanizer) | 5 | Humanize AI-written text — a portable agent skill that writes or rewrites prose to remove AI tells. Works in Claude Code, Cursor, Codex, OpenClaw. | [SAFE](https://agentskillshub.top/skill/daniel-bogale/anti-ai-writing-humanizer/) |
| [geonwoo-jeong/japanese-humanizer](https://github.com/geonwoo-jeong/japanese-humanizer) | 5 | AI文や翻訳調の日本語を、意味を保ったまま自然な日本語へ整える Agent Skill 配布リポジトリ。 | [SAFE](https://agentskillshub.top/skill/geonwoo-jeong/japanese-humanizer/) |
| [humanizer-tools/slop-humanizer](https://github.com/humanizer-tools/slop-humanizer) | 5 | A Claude skill that strips AI writing patterns and rewrites text to sound human. Synthesized from 8 humanizer repos. | [SAFE](https://agentskillshub.top/skill/humanizer-tools/slop-humanizer/) |
| [igotlinux/humanizeai-cli](https://github.com/igotlinux/humanizeai-cli) | 5 | AI to human text, which you can use with your antigravity, codex, and claude-code and dont worry its free, have fun. | [SAFE](https://agentskillshub.top/skill/igotlinux/humanizeai-cli/) |
| [ilyautov/humanizer-it](https://github.com/ilyautov/humanizer-it) | 5 | Remove AI traces from Italian text — opensource (MIT) skill for Claude. The «IA-taliano»: English calques, nominal burocratese, missing intercalari/c… | [SAFE](https://agentskillshub.top/skill/ilyautov/humanizer-it/) |
| [thecodebeatz/short-humanizer](https://github.com/thecodebeatz/short-humanizer) | 5 | A 2,587-character skill that removes 26 common AI-writing tells. 12x shorter than blader/humanizer, tested against it. | [SAFE](https://agentskillshub.top/skill/thecodebeatz/short-humanizer/) |

<a id="type-detector"></a>
## 🔍 Slop detectors

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/anti-slop/#type-detector)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/ormeilu/avoid-ai-writing-russian"><img src="assets/previews/ormeilu__avoid-ai-writing-russian.gif" width="260" alt="ormeilu/avoid-ai-writing-russian"></a><br><sub><a href="https://github.com/ormeilu/avoid-ai-writing-russian">ormeilu/avoid-ai-writing-russian</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/kjmagnan1s/anti-slop"><img src="assets/previews/kjmagnan1s__anti-slop.gif" width="260" alt="kjmagnan1s/anti-slop"></a><br><sub><a href="https://github.com/kjmagnan1s/anti-slop">kjmagnan1s/anti-slop</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/techwithtk/nopurple"><img src="assets/previews/techwithtk__nopurple.jpg" width="260" alt="techwithtk/nopurple"></a><br><sub><a href="https://github.com/techwithtk/nopurple">techwithtk/nopurple</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) | 7.0k | AI가 쓴 한글을 사람 글처럼 윤문하는 에이전트 스킬 (Claude Code · Codex CLI · Gemini CLI · GitHub Copilot CLI) — Korean AI-text humanizer: detects and rewrites translatio… | [SAFE](https://agentskillshub.top/skill/epoko77-ai/im-not-ai/) |
| [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) | 6.7k | Opinionated Oxlint rules for rejecting low-evidence TypeScript and JavaScript patterns | [SAFE](https://agentskillshub.top/skill/dmmulroy/anti-slop/) |
| [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | 6.7k | Skill that audits and rewrites content to remove AI writing patterns. Use it with your favorite agents including Claude Code, OpenClaw, Codex, and He… | [SAFE](https://agentskillshub.top/skill/conorbronsdon/avoid-ai-writing/) |
| [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) | 4.4k | Eleven free Claude skills that run a LinkedIn account: posts off 21 hook formulas, comments, replies, profile score, weekly plan, and a humanizer tha… | [SAFE](https://agentskillshub.top/skill/Jakeschincariol/linkedin-agent-skill/) |
| [theclaymethod/unslop](https://github.com/theclaymethod/unslop) | 1.3k | An agent skill to de-AI your writing | [SAFE](https://agentskillshub.top/skill/theclaymethod/unslop/) |
| [peakoss/anti-slop](https://github.com/peakoss/anti-slop) | 897 | A GitHub action that detects and automatically closes low-quality and AI slop PRs. | [SAFE](https://agentskillshub.top/skill/peakoss/anti-slop/) |
| [ilyautov/humanizer-ru](https://github.com/ilyautov/humanizer-ru) | 663 | humanizer-ru: редактура русского текста для AI-агентов. Убирает канцелярит и шаблонные обороты, сверяет смысл и факты. 67 признаков, 21 жёсткий запре… | [SAFE](https://agentskillshub.top/skill/ilyautov/humanizer-ru/) |
| [seyedehsanhadi/sloptrim](https://github.com/seyedehsanhadi/sloptrim) | 451 | A local detector for AI-writing patterns. Scores every prose file your agent saves. Python standard library only, no network, no model. | [SAFE](https://agentskillshub.top/skill/seyedehsanhadi/sloptrim/) |
| [Aboudjem/humanizer-skill](https://github.com/Aboudjem/humanizer-skill) | 346 | See why a draft sounds like AI and rewrite it in one of five voices: 55 named patterns, a 0 to 100 score, a fact check. | [SAFE](https://agentskillshub.top/skill/Aboudjem/humanizer-skill/) |
| [talkstream/ru-text](https://github.com/talkstream/ru-text) | 322 | Russian text quality for AI agents — neuroslop cleanup, typography, information style, editorial standards, UX writing, business correspondence. Scor… | [SAFE](https://agentskillshub.top/skill/talkstream/ru-text/) |
| [Heyosseus/sloppy](https://github.com/Heyosseus/sloppy) | 245 | Static analysis for the debt AI agents leave in PHP: 34 rules, Claude Code hooks, git-diff review, a Rector and Pint fix pass, Pest expectations, CI… | [SAFE](https://agentskillshub.top/skill/Heyosseus/sloppy/) |
| [lynote-ai/humanize-text-skill](https://github.com/lynote-ai/humanize-text-skill) | 243 | Free AI Humanizer: Humanize AI Text Online | [SAFE](https://agentskillshub.top/skill/lynote-ai/humanize-text-skill/) |
| [smixs/humanizer-ru](https://github.com/smixs/humanizer-ru) | 241 | Skill для AI-агентов (Claude Code, Codex, OpenClaw, Hermes): убирает 37 признаков AI-генерации из русского текста и проверяет, писала ли его нейросет… | [SAFE](https://agentskillshub.top/skill/smixs/humanizer-ru/) |
| [marmbiz/humanizer-de](https://github.com/marmbiz/humanizer-de) | 239 | Deutscher Text-Humanizer für Claude Code & Codex. Redigiert KI-Floskeln, schützt deine Schreibstimme und prüft 72 deutsche Muster quellentreu. | [SAFE](https://agentskillshub.top/skill/marmbiz/humanizer-de/) |
| [pablocaeg/sloptotal](https://github.com/pablocaeg/sloptotal) | 222 | Open-source AI text detector and ChatGPT detector: 23 engines, one calibrated score, every number measured on a public benchmark. Self-hosted, runs o… | [SAFE](https://agentskillshub.top/skill/pablocaeg/sloptotal/) |
| [manavmishra/ZeroSlop](https://github.com/manavmishra/ZeroSlop) | 193 | Open-source Agent Skill that finds and removes AI slop from your writing | [SAFE](https://agentskillshub.top/skill/manavmishra/ZeroSlop/) |
| [Vladimir-Human/humanizer-ru](https://github.com/Vladimir-Human/humanizer-ru) | 180 | Делает русский текст после нейросети живым, сверяет числа, даты и цитаты, убирает скрытые символы и снижает риск «Антиплагиата» и ИИ-детекторов. Рабо… | [SAFE](https://agentskillshub.top/skill/Vladimir-Human/humanizer-ru/) |
| [eric-tramel/slop-guard](https://github.com/eric-tramel/slop-guard) | 174 | Slop Scoring to Stop Slop | [SAFE](https://agentskillshub.top/skill/eric-tramel/slop-guard/) |
| [tbhb/vale-ai-tells](https://github.com/tbhb/vale-ai-tells) | 155 | In today's rapidly evolving landscape, vale-ai-tells is a comprehensive, cutting-edge Vale style package that empowers writers to seamlessly delve in… | [SAFE](https://agentskillshub.top/skill/tbhb/vale-ai-tells/) |
| [crabin/paper-humanizer-skill](https://github.com/crabin/paper-humanizer-skill) | 153 | 中英文学术文本润色与人性化skill，用于去除 AI 生成的痕迹，同时严格保持事实准确性。 | [SAFE](https://agentskillshub.top/skill/crabin/paper-humanizer-skill/) |
| [brandonwise/humanizer](https://github.com/brandonwise/humanizer) | 134 | OpenClaw skill that detects and removes signs of AI-generated writing, making text sound natural and human. Based on Wikipedia's Signs of AI Writing. | [SAFE](https://agentskillshub.top/skill/brandonwise/humanizer/) |
| [flamehaven01/AI-SLOP-Detector](https://github.com/flamehaven01/AI-SLOP-Detector) | 133 | Stop shipping AI slop. Detects empty functions, fake documentation, and inflated comments in AI-generated code. Production-ready. | [SAFE](https://agentskillshub.top/skill/flamehaven01/AI-SLOP-Detector/) |
| [Akimiya-z/codex-guard](https://github.com/Akimiya-z/codex-guard) | 130 | Quality gate for AI/Codex-generated pull requests: blocks TODO leftovers, leaked secrets, sloppy commits and red CI before they reach main. | [SAFE](https://agentskillshub.top/skill/Akimiya-z/codex-guard/) |
| [yanstd888/humanizer-lint](https://github.com/yanstd888/humanizer-lint) | 119 | A local, zero-dependency prose, copywriting, UI-text, and code-comment linter that flags stiff, AI-sounding writing (stock phrases, flat sentence rhy… | [SAFE](https://agentskillshub.top/skill/yanstd888/humanizer-lint/) |
| [misbahsy/anti-ai-slop](https://github.com/misbahsy/anti-ai-slop) | 111 | An agent skill with multiple gates to check and to remove any AI slop. Use it with codex/claude code or any of your favorite AI tools. | [SAFE](https://agentskillshub.top/skill/misbahsy/anti-ai-slop/) |
| [Nopon-Knowledge/huawei-cup-modeling-skill](https://github.com/Nopon-Knowledge/huawei-cup-modeling-skill) | 110 | 论文去 AI 味 · AI 痕迹检测 · 学术润色｜面向华为杯中国研究生数学建模竞赛的 Codex Skill，支持逐句诊断、去模板化改写、图表优化、规则核验与提交审计，保留研究事实与引文。 | [SAFE](https://agentskillshub.top/skill/Nopon-Knowledge/huawei-cup-modeling-skill/) |
| [DadaNanjesha/AI-content-detector-Humanizer](https://github.com/DadaNanjesha/AI-content-detector-Humanizer) | 102 | A comprehensive web application that detects AI-generated content in PDF documents and transforms AI text into natural human-like writing. Built with… | [SAFE](https://agentskillshub.top/skill/DadaNanjesha/AI-content-detector-Humanizer/) |
| [distil-labs/distil-ai-slop-detector](https://github.com/distil-labs/distil-ai-slop-detector) | 97 | Detect AI-generated text locally in your browser | [SAFE](https://agentskillshub.top/skill/distil-labs/distil-ai-slop-detector/) |
| [rsionnach/sloppylint](https://github.com/rsionnach/sloppylint) | 93 | Python AI Slop Detector - Find over-engineering, hallucinations, and dead code in Python codebases | [SAFE](https://agentskillshub.top/skill/rsionnach/sloppylint/) |
| [pedrojaques99/visant-skills-public](https://github.com/pedrojaques99/visant-skills-public) | 91 | Skills de Claude Code da Visant: auditoria de UI anti-slop, motion, frontend, copy. Com detectores executáveis. | [SAFE](https://agentskillshub.top/skill/pedrojaques99/visant-skills-public/) |
| [leeandev/stop-slop-ko](https://github.com/leeandev/stop-slop-ko) | 89 | 한국어 문서에서 AI 티 걷어내기 \| Korean version of stop-slop for Claude Code (skills + docx/pptx/xlsx scanner) | [SAFE](https://agentskillshub.top/skill/leeandev/stop-slop-ko/) |
| [airlock-hq/airlock](https://github.com/airlock-hq/airlock) | 87 | All slop must die. Airlock is where every git push turns into a slop-free PR. | [SAFE](https://agentskillshub.top/skill/airlock-hq/airlock/) |
| [qin1473692580-ux/oh-story-claudecode](https://github.com/qin1473692580-ux/oh-story-claudecode) | 83 | 网文/小说写作 skill 包，覆盖长篇与短篇网络小说的扫榜、拆文、写作、去AI味、封面图全流程 | [SAFE](https://agentskillshub.top/skill/qin1473692580-ux/oh-story-claudecode/) |
| [illien-dev/quiron](https://github.com/illien-dev/quiron) | 81 | AI humanizer skill for Claude Code, Codex and Cursor. Humanize AI text: remove AI slop and the signs of AI writing, then measure the rewrite against… | [SAFE](https://agentskillshub.top/skill/illien-dev/quiron/) |
| [Nimblesite/Deslop](https://github.com/Nimblesite/Deslop) | 78 |  | [SAFE](https://agentskillshub.top/skill/Nimblesite/Deslop/) |
| [AgriciDaniel/anti-slop](https://github.com/AgriciDaniel/anti-slop) | 76 | Find and repair substance defects in AI-assisted prose, code, docs, and agent output. Reports defects, never authorship. Structural tests over model… | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/anti-slop/) |
| [ormeilu/avoid-ai-writing-russian](https://github.com/ormeilu/avoid-ai-writing-russian) | 72 | Скилл для ИИ-агентов и CLI на Python/uv: находит и убирает ИИ-стиль в русских текстах (канцелярит, кальки, штампы), проверяет сохранность правки и оц… | [SAFE](https://agentskillshub.top/skill/ormeilu/avoid-ai-writing-russian/) |
| [Text2Go/ai-humanizer-mcp-server](https://github.com/Text2Go/ai-humanizer-mcp-server) | 66 | A powerful Model Context Protocol (MCP) server that helps refine AI-generated content to sound more natural and human-like. Built with advanced AI de… | [SAFE](https://agentskillshub.top/skill/Text2Go/ai-humanizer-mcp-server/) |
| [stephenlzc/humanize-mba-text-skill](https://github.com/stephenlzc/humanize-mba-text-skill) | 64 | 去除中文MBA论文AI写作痕迹的检测与改写工具 \| AI writing pattern detection and removal tool for Chinese MBA thesis | [SAFE](https://agentskillshub.top/skill/stephenlzc/humanize-mba-text-skill/) |
| [gouwsxander/slop-detector](https://github.com/gouwsxander/slop-detector) | 62 | End-to-end implementation of an AI writing detector | [SAFE](https://agentskillshub.top/skill/gouwsxander/slop-detector/) |
| [huangziyuan-general/dsh-novel-forge](https://github.com/huangziyuan-general/dsh-novel-forge) | 62 | AI 写长篇的四个死法：设定崩、看不见前文、水文超字数、满屏 AI 味——这个插件全用代码堵死。细纲不批准就不给写章，设定改值直接拒绝，重复句段机审拦下，八维去 AI 味扫描零 token。右侧栏锻炉面板带听书、全书体检、批量起草断点续跑；24 个 novel_* 工具，你只管讲故事，把关交给代码… | [SAFE](https://agentskillshub.top/skill/huangziyuan-general/dsh-novel-forge/) |
| [humanizerai/agent-skills](https://github.com/humanizerai/agent-skills) | 61 | HumanizerAI Agent Skills for Claude Code and Codex - AI detection and text humanization | [SAFE](https://agentskillshub.top/skill/humanizerai/agent-skills/) |
| [millionco/deslop-js](https://github.com/millionco/deslop-js) | 60 | Deslop JavaScript code | [SAFE](https://agentskillshub.top/skill/millionco/deslop-js/) |
| [apurvrdx1/tagore](https://github.com/apurvrdx1/tagore) | 59 | Make AI-generated prose sound human. 29-pattern catalog + 8-rule operating system + 8-dimension scoring rubric. Works with Claude Code, OpenCode, Cop… | [SAFE](https://agentskillshub.top/skill/apurvrdx1/tagore/) |
| [etodanik/deslop](https://github.com/etodanik/deslop) | 57 | Use psycholinguistics to deslop your agent's sloppy prose | [SAFE](https://agentskillshub.top/skill/etodanik/deslop/) |
| [dabit3/deslop](https://github.com/dabit3/deslop) | 37 | Detect and remove AI-generated code patterns (slop) from your branches | [SAFE](https://agentskillshub.top/skill/dabit3/deslop/) |
| [momo2young/humanize-academic-writing](https://github.com/momo2young/humanize-academic-writing) | 36 | An AI skill (Cursor/ Claude) for transforming AI-generated academic text into natural, human-like scholarly writing/ 一个专为社科学者设计的 Cursor AI Skills (Cl… | [SAFE](https://agentskillshub.top/skill/momo2young/humanize-academic-writing/) |
| [mmartoccia/grain](https://github.com/mmartoccia/grain) | 34 | Anti-slop linter for AI-assisted codebases | [SAFE](https://agentskillshub.top/skill/mmartoccia/grain/) |
| [vstorm-co/content-skills](https://github.com/vstorm-co/content-skills) | 28 | Content studio skill pack for coding agents — blog, social, slides, video, infographics — all brand-aware with built-in anti-slop. Works with Claude… | [SAFE](https://agentskillshub.top/skill/vstorm-co/content-skills/) |
| [scale-venture-partners/windbag](https://github.com/scale-venture-partners/windbag) | 26 | Anti-slop linter: catches comments that narrate change history instead of a current constraint (Python/JS/TS/Terraform) | [SAFE](https://agentskillshub.top/skill/scale-venture-partners/windbag/) |
| [drunkrhin0/antislop](https://github.com/drunkrhin0/antislop) | 25 | By slop for slop, to remove slop in an AI slop world. | [SAFE](https://agentskillshub.top/skill/drunkrhin0/antislop/) |
| [walidboulanouar/anti-ai-slop](https://github.com/walidboulanouar/anti-ai-slop) | 25 | CLI to detect and remove AI-slop words and em dashes | [SAFE](https://agentskillshub.top/skill/walidboulanouar/anti-ai-slop/) |
| [badmuriss/unslop](https://github.com/badmuriss/unslop) | 24 | Strip AI writing tells at two layers: surface (Wikipedia Signs of AI writing) + narrative (StoryScope, arXiv:2604.03136). A model-agnostic LLM skill. | [SAFE](https://agentskillshub.top/skill/badmuriss/unslop/) |
| [adamdunkels/deslop-text](https://github.com/adamdunkels/deslop-text) | 23 | Claude skill that removes 30 tell-tale signs of AI-written text | [SAFE](https://agentskillshub.top/skill/adamdunkels/deslop-text/) |
| [noeigenstate/AI-Writing-without-AI-feel](https://github.com/noeigenstate/AI-Writing-without-AI-feel) | 23 | 公众号、博客、技术等文章一键去AI味道，一键蒸馏自己的写作风格 | [SAFE](https://agentskillshub.top/skill/noeigenstate/AI-Writing-without-AI-feel/) |
| [comol/Humanizer_RU](https://github.com/comol/Humanizer_RU) | 20 | Русский Humanizer: Agent Skill и линтер читаемости для LLM-агентов | [SAFE](https://agentskillshub.top/skill/comol/Humanizer_RU/) |
| [zkrun/academic-humanizer-zh](https://github.com/zkrun/academic-humanizer-zh) | 20 | 检测中文学术写作的 AI 痕迹率（S1–S7 可解释打分），在不动事实/数据/引用的前提下降低它。Claude Code skill + 可独立运行的 Python 打分器。 | [SAFE](https://agentskillshub.top/skill/zkrun/academic-humanizer-zh/) |
| [allanta8/slop-check](https://github.com/allanta8/slop-check) | 19 | Anti-slop content audit skill for X, ViewFT, LinkedIn, and long-form posts. | [SAFE](https://agentskillshub.top/skill/allanta8/slop-check/) |
| [godagoo/slopcheck-deslop](https://github.com/godagoo/slopcheck-deslop) | 18 | Measure and stop structural erosion in AI-written TypeScript. Slop Check finds the mess, the Deslop tools clean it. Based on SlopCodeBench (arXiv:260… | [SAFE](https://agentskillshub.top/skill/godagoo/slopcheck-deslop/) |
| [skew202/antislop](https://github.com/skew202/antislop) | 18 | A blazing-fast, multi-language linter for detecting AI-generated code slop | [SAFE](https://agentskillshub.top/skill/skew202/antislop/) |
| [0xNyk/unmachined](https://github.com/0xNyk/unmachined) | 15 | Anti-AI-slop agent skill: makes text read written and UI look made, not generated. Deterministic scanners + severity-tiered tell catalogs. | [SAFE](https://agentskillshub.top/skill/0xNyk/unmachined/) |
| [ismilewolf-eng/sloptrim-zh](https://github.com/ismilewolf-eng/sloptrim-zh) | 15 | 中文去 AI 味 Skill + 本地检测脚本。基于 sloptrim 汉化，参照 Humanizer-zh 的汉化思路。 | [SAFE](https://agentskillshub.top/skill/ismilewolf-eng/sloptrim-zh/) |
| [pengchenghaoche51/turnitin0_skill](https://github.com/pengchenghaoche51/turnitin0_skill) | 14 | Codex / Claude Code skill for Turnitin AI detection, similarity checking, and AI text humanization. With this skill, you can get Turnitin AI detectio… | [SAFE](https://agentskillshub.top/skill/pengchenghaoche51/turnitin0_skill/) |
| [MauroPello/stop-the-slop](https://github.com/MauroPello/stop-the-slop) | 13 | 🚫 Spot AI-generated YouTube scripts and content farms in real-time. Open-source browser extension for Chrome & Firefox with thumbnail badges and sent… | [SAFE](https://agentskillshub.top/skill/MauroPello/stop-the-slop/) |
| [SalZaki/antislop](https://github.com/SalZaki/antislop) | 13 | Claude Code plugin with skills for removing AI-generated tells from writing. Humanize prose without losing your voice. | [SAFE](https://agentskillshub.top/skill/SalZaki/antislop/) |
| [arslanr-com/writehuman](https://github.com/arslanr-com/writehuman) | 13 | Offline linter that marks LLM-sounding prose. Its statistical model is trained on 2.8B tokens of human text and 11 LLM families, with 0.96 mean AUROC… | [SAFE](https://agentskillshub.top/skill/arslanr-com/writehuman/) |
| [forint573/human-copywrite](https://github.com/forint573/human-copywrite) | 13 | A Claude Agent Skill that humanizes AI-written marketing and long-form copy: landing pages, sales pages, e-books, case studies, founder notes. Remove… | [SAFE](https://agentskillshub.top/skill/forint573/human-copywrite/) |
| [styrene-lab/lipstyk](https://github.com/styrene-lab/lipstyk) | 13 | Anti-AI-slop code analysis — detects machine-generated code patterns across Rust, TS/JS, Python, HTML/CSS | [SAFE](https://agentskillshub.top/skill/styrene-lab/lipstyk/) |
| [TinyFrontier/anti-slop-py](https://github.com/TinyFrontier/anti-slop-py) | 12 | A deterministic Python linter that catches AI coding agents silencing type checkers without adding evidence. | [SAFE](https://agentskillshub.top/skill/TinyFrontier/anti-slop-py/) |
| [cglabs-ai/guardian](https://github.com/cglabs-ai/guardian) | 12 | Stop AI slop before it hits your codebase | [SAFE](https://agentskillshub.top/skill/cglabs-ai/guardian/) |
| [skyzer/deslop-the-copy](https://github.com/skyzer/deslop-the-copy) | 12 | Portable Agent Skill that removes AI writing patterns while preserving the writer voice. Works with Claude Code, Codex, OpenClaw, Cursor, and more. | [SAFE](https://agentskillshub.top/skill/skyzer/deslop-the-copy/) |
| [tomerose/stop-slop](https://github.com/tomerose/stop-slop) | 12 | 去AI味写作技能 — 5维评分体系，检测41种AI反模式。让 Claude/Cursor/Copilot 写出人话。Claude Code Skill，支持中英文。 | [SAFE](https://agentskillshub.top/skill/tomerose/stop-slop/) |
| [Octember/stupify](https://github.com/Octember/stupify) | 11 | anti-slop code reviewer | [SAFE](https://agentskillshub.top/skill/Octember/stupify/) |
| [beavis07/slop-detector](https://github.com/beavis07/slop-detector) | 11 | AI Slop to detect AI Slop | [SAFE](https://agentskillshub.top/skill/beavis07/slop-detector/) |
| [cm2435/slopcop](https://github.com/cm2435/slopcop) | 11 | Fast Python linter for catching LLM-generated anti-patterns. Written in Rust, built on tree-sitter. | [SAFE](https://agentskillshub.top/skill/cm2435/slopcop/) |
| [kjmagnan1s/anti-slop](https://github.com/kjmagnan1s/anti-slop) | 11 | Detect, rewrite, and ingest AI slop. One maintained floor that replaces avoid-ai-writing, humanizer, and stop-slop, with a protect-list seam so it ne… | [SAFE](https://agentskillshub.top/skill/kjmagnan1s/anti-slop/) |
| [theserverlessdev/wsc](https://github.com/theserverlessdev/wsc) | 11 | Prose linter + AI-slop detector: weasel words, passive voice, hedging, and 190+ research-cited AI tells. Web editor, API, MCP server, CLI, GitHub Act… | [SAFE](https://agentskillshub.top/skill/theserverlessdev/wsc/) |
| [Aaron-Bushnell/humanizer](https://github.com/Aaron-Bushnell/humanizer) | 10 | Detect 47 AI writing patterns and rewrite text in 5 human voice profiles. A Claude Code skill backed by ICML 2025 research on token-probability distr… | [SAFE](https://agentskillshub.top/skill/Aaron-Bushnell/humanizer/) |
| [NorbertBodziony/biome-anti-slop](https://github.com/NorbertBodziony/biome-anti-slop) | 10 | Opinionated Biome GritQL rules for rejecting low-evidence TypeScript patterns | [SAFE](https://agentskillshub.top/skill/NorbertBodziony/biome-anti-slop/) |
| [aplaceforallmystuff/claude-slop-detector](https://github.com/aplaceforallmystuff/claude-slop-detector) | 9 | Claude Code skill for detecting AI-generated writing patterns (slop) in content | [SAFE](https://agentskillshub.top/skill/aplaceforallmystuff/claude-slop-detector/) |
| [apoapostolov/humanizer](https://github.com/apoapostolov/humanizer) | 9 | Humanizer is an AI writing skill that detects and rewrites common signs of AI-generated prose. It helps agents preserve meaning, match audience and t… | [SAFE](https://agentskillshub.top/skill/apoapostolov/humanizer/) |
| [dripips/plain-prose](https://github.com/dripips/plain-prose) | 9 | Agent skill that removes AI writing patterns from English, Russian and German prose. Merges stop-slop and avoid-ai-writing, adds a zero-dependency ch… | [SAFE](https://agentskillshub.top/skill/dripips/plain-prose/) |
| [infoslack/anti-slop-py](https://github.com/infoslack/anti-slop-py) | 8 | Opinionated lint rules for rejecting low-evidence Python patterns | [SAFE](https://agentskillshub.top/skill/infoslack/anti-slop-py/) |
| [puneethkotha/humanizer-workbench](https://github.com/puneethkotha/humanizer-workbench) | 8 | AI humanizer: CLI tool and Claude Code skill for rewriting AI-generated text into natural human writing. | [SAFE](https://agentskillshub.top/skill/puneethkotha/humanizer-workbench/) |
| [techwithtk/nopurple](https://github.com/techwithtk/nopurple) | 8 | Slides and charts that look designed by a person, not generated by AI. Agent skills for Claude Code, Codex and Cursor. | [SAFE](https://agentskillshub.top/skill/techwithtk/nopurple/) |
| [zaterka/anti-slop-python](https://github.com/zaterka/anti-slop-python) | 8 |  | [CAUTION](https://agentskillshub.top/skill/zaterka/anti-slop-python/) |
| [JulienSnsnCode/anti-slop-fr](https://github.com/JulienSnsnCode/anti-slop-fr) | 7 | Skill Claude qui retire les tics d'écriture IA des textes français — lexique, structures et notation. Adapté de stop-slop. | [SAFE](https://agentskillshub.top/skill/JulienSnsnCode/anti-slop-fr/) |
| [Lowcountry-AI/guardrail-skills](https://github.com/Lowcountry-AI/guardrail-skills) | 7 | Three small, independent guardrails for AI coding agents: an anti-AI-slop writing checklist, a code-comment hygiene checklist, and a standing multi-a… | [SAFE](https://agentskillshub.top/skill/Lowcountry-AI/guardrail-skills/) |
| [bnivanov/omp-writing-skills](https://github.com/bnivanov/omp-writing-skills) | 7 | Production-grade, anti-slop AI writing suite for agent harnesses with voice calibration, craft rules, de-slop editor, and deterministic AST linting | [SAFE](https://agentskillshub.top/skill/bnivanov/omp-writing-skills/) |
| [kimhons/humanize](https://github.com/kimhons/humanize) | 7 | Anti-slop framework for Claude Code: skill + scorer + agent + hook + always-on rule. 38 AI-writing patterns, domain-aware (academic / docs / blog / c… | [SAFE](https://agentskillshub.top/skill/kimhons/humanize/) |
| [Dr-Lay/nsfc-humanizer](https://github.com/Dr-Lay/nsfc-humanizer) | 6 | NSFC grant writing & bilingual academic paper de-AI-ification Agent Skill with zero-dependency mechanical auditor. | [SAFE](https://agentskillshub.top/skill/Dr-Lay/nsfc-humanizer/) |
| [Ecow0ker/econ-humanizer-skills](https://github.com/Ecow0ker/econ-humanizer-skills) | 6 | 经济学论文去AI味与学术润色Skill | [SAFE](https://agentskillshub.top/skill/Ecow0ker/econ-humanizer-skills/) |
| [JacobJNilsson/anti-slop-go](https://github.com/JacobJNilsson/anti-slop-go) | 6 | Opinionated go/analysis rules that reject low-evidence Go patterns. A Go companion to dmmulroy/anti-slop. | [SAFE](https://agentskillshub.top/skill/JacobJNilsson/anti-slop-go/) |
| [LanNguyenSi/agent-dx](https://github.com/LanNguyenSi/agent-dx) | 6 | Monorepo workshop for agent-development tooling: orchestrator-workflow and okf-kit ship on npm; slop-detector is the AI-slop linter for PRs. | [SAFE](https://agentskillshub.top/skill/LanNguyenSi/agent-dx/) |
| [eugeniughelbur/clearmode](https://github.com/eugeniughelbur/clearmode) | 6 | An anti-AI-slop writing standard and checker for AI-drafted text. Scores any document 0-100 against 43 rules on four axes: plain words, human voice,… | [SAFE](https://agentskillshub.top/skill/eugeniughelbur/clearmode/) |
| [lokicik/novel-idea-hunter](https://github.com/lokicik/novel-idea-hunter) | 6 | Evidence-first, anti-slop opportunity discovery skill for coding agents (Claude Code + Codex) | [SAFE](https://agentskillshub.top/skill/lokicik/novel-idea-hunter/) |
| [F-DK/humanizer-de](https://github.com/F-DK/humanizer-de) | 5 | German AI Text Humanizer for Claude Code, Codex & Cowork. Audits 74 German AI-writing patterns using deterministic linters and evidence-safe rewrites… | [SAFE](https://agentskillshub.top/skill/F-DK/humanizer-de/) |
| [JGalego/slopcop](https://github.com/JGalego/slopcop) | 5 | Slop stops here 💩✋ | [SAFE](https://agentskillshub.top/skill/JGalego/slopcop/) |
| [SadhvikChirunomula/measured-humanizer](https://github.com/SadhvikChirunomula/measured-humanizer) | 5 | Deterministic, statistical style gate and calibrator for AI writing that measures structural variance instead of word lists. Zero runtime dependencie… | [SAFE](https://agentskillshub.top/skill/SadhvikChirunomula/measured-humanizer/) |
| [Yan-W-u/zh-novel-writing-toolkit](https://github.com/Yan-W-u/zh-novel-writing-toolkit) | 5 | 中文长篇小说写作工具集：写作教练（立意/结构/场景/对话/视角/改稿定位）+ 去 AI 味（通用 A–F 组、DeepSeek DS1–DS13）+ 标点句长检查 MCP。装进编辑器即用。 | [SAFE](https://agentskillshub.top/skill/Yan-W-u/zh-novel-writing-toolkit/) |
| [antonellof/s0-cli](https://github.com/antonellof/s0-cli) | 5 | Security-Zero: an LLM agent CLI that runs classic SAST scanners + AI-slop detectors, then triages every finding. Self-optimizing via a Meta-Harness o… | [CAUTION](https://agentskillshub.top/skill/antonellof/s0-cli/) |
| [liuxiaobai8868/ai-slop-detector](https://github.com/liuxiaobai8868/ai-slop-detector) | 5 | 多语言 AI 味检测与去 AI 化工具集 · Multilingual AI-slop detector & de-slopping toolkit (zh/en/es/ar/hi) | [SAFE](https://agentskillshub.top/skill/liuxiaobai8868/ai-slop-detector/) |
| [lxgicstudios/humanize-cli](https://github.com/lxgicstudios/humanize-cli) | 5 | CLI tool to detect AI-generated text patterns and improve writing to avoid detection. Score, analyze, and humanize content. | [SAFE](https://agentskillshub.top/skill/lxgicstudios/humanize-cli/) |
| [mgiovani/stopslop](https://github.com/mgiovani/stopslop) | 5 | A fast linter for AI slop in code, prose, stylesheets and images. No model, no API key, zero tokens. | [SAFE](https://agentskillshub.top/skill/mgiovani/stopslop/) |
| [imMamdouhaboammar/anti-slop-engineering](https://github.com/imMamdouhaboammar/anti-slop-engineering) | 4 | Your AI agent is quietly sabotaging your codebase. Stop the slop with 217 battle-tested anti-patterns, Google SRE enforcement, and a zero-trust diff… | [SAFE](https://agentskillshub.top/skill/imMamdouhaboammar/anti-slop-engineering/) |

<a id="type-chinese"></a>
## 🀄 Chinese text

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/anti-slop/#type-chinese)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 24.8k | Humanizer 的汉化版本，Claude Code Skills，旨在消除文本中 AI 生成的痕迹。 | [SAFE](https://agentskillshub.top/skill/op7418/Humanizer-zh/) |
| [larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) | 10.5k | 一个基于 520 万字语料统计的去 AI 味 skill · An AI-tone removal skill grounded in a 5.2-million-character corpus study | [SAFE](https://agentskillshub.top/skill/larashero3-dotcom/lieflat-less-ai-tone/) |
| [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) | 3.1k | 说人话｜中文优先的去 AI 味改写 skill：保事实、分场景、改完可直接发。Chinese-first rewrite skill for Codex / Claude Code / Cursor / ChatGPT — removes AI tone, preserves facts. | [SAFE](https://agentskillshub.top/skill/MrGeDiao/shuorenhua/) |
| [Raymondhou0917/speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) | 1.3k | 「說人話」：繁體中文的去 AI 味改寫 skill。抓 38 種 AI 寫作痕跡，順手校正中國用語與半形標點，給 Claude Code / Codex / Cursor 用。 | [SAFE](https://agentskillshub.top/skill/Raymondhou0917/speak-human-tw/) |
| [LifelongLazyLearner/qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) | 1.1k | 去 AI 味：去除简体中文 AI 写作痕迹 / Chinese humanizer skill | [SAFE](https://agentskillshub.top/skill/LifelongLazyLearner/qu-ai-wei/) |
| [OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL](https://github.com/OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL) | 1.0k | 去AI味提示词-作家增强-SKILL | [SAFE](https://agentskillshub.top/skill/OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL/) |
| [Liuxiangjian-ai/official-document-skill](https://github.com/Liuxiangjian-ai/official-document-skill) | 495 | 一个面向公文写作的skill，基于数百篇《人民日报》等报刊文章总结而来。根据文种、场景和材料，生成结构规范、表达稳妥、内容具体、去 AI 味的公文。 | [SAFE](https://agentskillshub.top/skill/Liuxiangjian-ai/official-document-skill/) |
| [redbaronyyyyy-eng/humanizer-zh-academic](https://github.com/redbaronyyyyy-eng/humanizer-zh-academic) | 410 | 🎓 降低中文学术写作 AIGC 检测率的 Claude Code Skill \| Reduce AIGC detection rate for Chinese academic writing | [SAFE](https://agentskillshub.top/skill/redbaronyyyyy-eng/humanizer-zh-academic/) |
| [Hyacehila/humanizer-zh-next](https://github.com/Hyacehila/humanizer-zh-next) | 273 | 去除中文文本中 AI 写作痕迹的 Agent Skill（基于 blader/humanizer 与 op7418/humanizer-zh） | [SAFE](https://agentskillshub.top/skill/Hyacehila/humanizer-zh-next/) |
| [ai-zixun/humanizer-zh](https://github.com/ai-zixun/humanizer-zh) | 230 | `humanizer-zh` 是一个兼容 Codex、Claude Code 和 OpenClaw 的中文去 AI 味技能。它用于重写、润色或审阅中文博客、评论、产品分析、newsletter、书稿章节等长文本，让文字更像中文母语者写出来的，而不是翻译腔、模型拼接稿或营销通稿。 | [SAFE](https://agentskillshub.top/skill/ai-zixun/humanizer-zh/) |
| [VincentOld/stop-slop-zh](https://github.com/VincentOld/stop-slop-zh) | 115 | 消除中文 AI 写作痕迹的 Claude Skill：拆排比三件套、去名词化、换抽象主语为具体细节。灵感来自 hardikpandya/stop-slop。 | [SAFE](https://agentskillshub.top/skill/VincentOld/stop-slop-zh/) |
| [LCY000/zh-tw-writing](https://github.com/LCY000/zh-tw-writing) | 104 | 讓 AI 寫出的中文讀起來像人寫的，像是減少分號和句號出現頻率、避開 AI 腔和翻譯腔等功能，附檢查腳本。支援 Claude、Codex 與 ChatGPT。 | [SAFE](https://agentskillshub.top/skill/LCY000/zh-tw-writing/) |
| [mengke-wang/zh-humanizer-literary](https://github.com/mengke-wang/zh-humanizer-literary) | 90 | 中文去 AI 味与文采增强 Codex Skill，汲取 Mengke / 好事风格，让中文草稿更像人写。 | [SAFE](https://agentskillshub.top/skill/mengke-wang/zh-humanizer-literary/) |
| [cangtianhuang/humanizer-academic-zh](https://github.com/cangtianhuang/humanizer-academic-zh) | 84 | Humanizer 中文学术版本，Claude Code Skills/ System Prompt，轻量级中文学术论文去 AI 痕迹提示词——运行迅速，节约 token，开箱即用！ | [SAFE](https://agentskillshub.top/skill/cangtianhuang/humanizer-academic-zh/) |
| [baibanbao/qu-ai-wei](https://github.com/baibanbao/qu-ai-wei) | 76 | 去 AI 味：中文写作的 AI 痕迹清理 skill。合并三家规则（含语料实测），并裁决它们互相矛盾的七处。A Claude skill for stripping AI tells from Chinese drafts. | [SAFE](https://agentskillshub.top/skill/baibanbao/qu-ai-wei/) |
| [allenloves/de-ai-tone](https://github.com/allenloves/de-ai-tone) | 67 | 去 AI 味：繁體中文寫作與翻譯的風格規範（Claude Code skill） | [SAFE](https://agentskillshub.top/skill/allenloves/de-ai-tone/) |
| [mattwang1230/legal-paper-framework-humanizer-zh](https://github.com/mattwang1230/legal-paper-framework-humanizer-zh) | 59 | 消除法学论文框架AI味：基于真实《法学》期刊目录语料的中文法学写作 Skill | [SAFE](https://agentskillshub.top/skill/mattwang1230/legal-paper-framework-humanizer-zh/) |
| [pencil20388-eng/stop-slop-zh](https://github.com/pencil20388-eng/stop-slop-zh) | 54 | 🚫 Stop AI slop in Chinese writing. 干掉中文 AI 味 — banned words, punctuation rules, structure constraints & 4-layer QA. Works with Claude Code, Cursor, C… | [SAFE](https://agentskillshub.top/skill/pencil20388-eng/stop-slop-zh/) |
| [mahaonanStart/novel-anti-ai-polish](https://github.com/mahaonanStart/novel-anti-ai-polish) | 46 | 小说去AI味 / 朱雀AI检测优化 / 网文精修通用 Agent Skill（650部经典网文统计语言模型 · 零依赖~15ms本地体检 · 快速/深度/朱雀报告定点微调）— 墨灵团队 InkSpire 开源 | [SAFE](https://agentskillshub.top/skill/mahaonanStart/novel-anti-ai-polish/) |
| [swaylq/humanize-chinese](https://github.com/swaylq/humanize-chinese) | 36 | 中文 AI 文本去痕迹 + Claude 水印检查 — 六段式改写；零宽字符、同形字清干净，SynthID 采样水印只量残留、不声称能删。纯 Python 本地跑，零 LLM 零 API Key。Chinese AI-text humanizer & Claude / SynthID waterm… | [SAFE](https://agentskillshub.top/skill/swaylq/humanize-chinese/) |
| [Smith-2758/Humanizer-zh-academic](https://github.com/Smith-2758/Humanizer-zh-academic) | 34 | 专门针对大学生学术写作（论文、实验报告）的去 AI 味与反检测提示词指南，将浮夸的机器腔调转化为朴实严谨的学生真实笔触。An anti-AI detection and text humanizer guide tailored for students' academic writing, co… | [SAFE](https://agentskillshub.top/skill/Smith-2758/Humanizer-zh-academic/) |
| [nagameTW/formosa-humanizer](https://github.com/nagameTW/formosa-humanizer) | 31 | 以台灣用語和中文標點重寫 blader/humanizer，含中國用語偵測。支援 Claude Code、Codex、Claude.ai | [SAFE](https://agentskillshub.top/skill/nagameTW/formosa-humanizer/) |
| [0xtresser/cn-humanizer](https://github.com/0xtresser/cn-humanizer) | 20 | 让 AI 生成的内容不再有 AI 味的 Agent Skill ，适用于直接生成和英文翻译等场景。 | [SAFE](https://agentskillshub.top/skill/0xtresser/cn-humanizer/) |
| [yelban/humanizer.TW](https://github.com/yelban/humanizer.TW) | 19 | Claude Code skill that removes signs of AI-generated writing from text | [SAFE](https://agentskillshub.top/skill/yelban/humanizer.TW/) |
| [acchuang/zh-tw-humanizer](https://github.com/acchuang/zh-tw-humanizer) | 18 | 繁體中文（台灣）去 AI 味 skill：62 種 AI 寫作特徵、183 組兩岸用語在地化、事實保留檢查（--source）、36 案例 eval 對照實測（0.99 vs 0.84）。Traditional Chinese (Taiwan) humanizer for Claude Code… | [SAFE](https://agentskillshub.top/skill/acchuang/zh-tw-humanizer/) |
| [M1kasaYU/paper-expression-editor-skill](https://github.com/M1kasaYU/paper-expression-editor-skill) | 15 | 论文去AI化表述（论文去AI味、学术论文润色）：面向中文论文与开题报告的表达评阅和去模板化改写 \| Chinese academic writing editor for Codex | [SAFE](https://agentskillshub.top/skill/M1kasaYU/paper-expression-editor-skill/) |
| [deedeekong07-alt/fiction-humanizer-zh](https://github.com/deedeekong07-alt/fiction-humanizer-zh) | 15 | Chinese fiction de-AI writing skill for AI-assisted novel creation | [SAFE](https://agentskillshub.top/skill/deedeekong07-alt/fiction-humanizer-zh/) |
| [fanjack510-ctrl/chinese-webnovel-editor](https://github.com/fanjack510-ctrl/chinese-webnovel-editor) | 14 | 面向中文网络小说的逐镜头去AI味审查与精修 Skill | [SAFE](https://agentskillshub.top/skill/fanjack510-ctrl/chinese-webnovel-editor/) |
| [hellogit2021/avoid-ai-writing-cn](https://github.com/hellogit2021/avoid-ai-writing-cn) | 14 | 知乎"去AI味写作技巧"社区免费提供：中文写作去 AI 味插件。说"去掉AI味"即重写，说"写的不错"自动学习新 AI 词。 | [SAFE](https://agentskillshub.top/skill/hellogit2021/avoid-ai-writing-cn/) |
| [tentenco/shuorenhua-zh-tw](https://github.com/tentenco/shuorenhua-zh-tw) | 13 | 繁體中文（臺灣）AI 味清理 Skill：去 AI 腔、清中港用語、修簡轉繁錯字、教育部標點、七種出版語體。AI humanizer skill for Traditional Chinese (Taiwan) — Claude Code / Codex / Cursor / ChatGPT. | [SAFE](https://agentskillshub.top/skill/tentenco/shuorenhua-zh-tw/) |
| [leeguooooo/stop-slop-zh](https://github.com/leeguooooo/stop-slop-zh) | 12 | 消除中文 AI 写作痕迹的 Claude Skill：拆排比三件套、去名词化、换抽象主语为具体细节。灵感来自 hardikpandya/stop-slop。 | [SAFE](https://agentskillshub.top/skill/leeguooooo/stop-slop-zh/) |
| [shandaiqiecheng-commits/aigc-humanizer-skill](https://github.com/shandaiqiecheng-commits/aigc-humanizer-skill) | 12 | 降低AIGC率（降AI），面向论文与学术写作的润色工具，减少模板化表达，让文本更自然，仅优化表达并保留原文数据与观点。 / AIGC humanizer for academic writing: reduce AIGC traces and template-like phrasing in p… | [SAFE](https://agentskillshub.top/skill/shandaiqiecheng-commits/aigc-humanizer-skill/) |
| [evelynyaxueke/anti-ai-writing-kit-zh](https://github.com/evelynyaxueke/anti-ai-writing-kit-zh) | 10 | 可定制、可维护的 agentic 中文去 AI 味写作系统，用于写作、编辑、改写、润色和审稿。 | [SAFE](https://agentskillshub.top/skill/evelynyaxueke/anti-ai-writing-kit-zh/) |
| [fqy9242/TextAIGCreducer](https://github.com/fqy9242/TextAIGCreducer) | 9 | 文本、论文、段落去ai味、降AI率:基于AI, 使用AI来降低论文/文本AI率, 用魔法来打败魔法 | [SAFE](https://agentskillshub.top/skill/fqy9242/TextAIGCreducer/) |
| [jinhuoooo/dsh-prompt-polish](https://github.com/jinhuoooo/dsh-prompt-polish) | 8 | ✨ DSH 一键 AI 润色插件 — WorkBuddy humanizer 去AI味原理，支持智谱 GLM-4.5-Flash 等免费模型，无 API 时本地规则降级 | [SAFE](https://agentskillshub.top/skill/jinhuoooo/dsh-prompt-polish/) |
| [RobinZorro86/humanizer-zh-plus](https://github.com/RobinZorro86/humanizer-zh-plus) | 7 | 中文文本去AI味增强工具。34种Pattern（29原版+5中文特有），适用于所有中文写作场景 | [SAFE](https://agentskillshub.top/skill/RobinZorro86/humanizer-zh-plus/) |
| [XuanjinZhu/zh-scientific-humanizer](https://github.com/XuanjinZhu/zh-scientific-humanizer) | 7 | Codex skill for Chinese scientific manuscript humanizing, terminology protection, and evidence-strength review. | [SAFE](https://agentskillshub.top/skill/XuanjinZhu/zh-scientific-humanizer/) |
| [Zeng-xiangkai/humanizer-document-zh](https://github.com/Zeng-xiangkai/humanizer-document-zh) | 7 | 一个 Claude Code Skill，用于识别并移除 LLM 生成论文的典型痕迹。基于知乎高赞回答（最高 757 赞）、Wikipedia "Signs of AI writing" 等来源，总结了 **28 种常见 AI 写作模式**，配合四层自检体系，系统性地去除"AI 味"。 | [SAFE](https://agentskillshub.top/skill/Zeng-xiangkai/humanizer-document-zh/) |
| [evoworkAI/xiaoci-skill](https://github.com/evoworkAI/xiaoci-skill) | 7 | 消磁 · 中文去 AI 味 skill：用密度门限和反向清单，替代流行的 AI 味特征清单 | [SAFE](https://agentskillshub.top/skill/evoworkAI/xiaoci-skill/) |
| [fengxingxuerong/quaiwei](https://github.com/fengxingxuerong/quaiwei) | 7 | 趣AI味 QuAiWei —— 本地离线的「去 AI 味」工具：把 AI 写的中文改得更像人写的。纯 TypeScript 确定性引擎，默认不联网、不花钱、不泄露原文、不新增事实；可选接 LLM 深度改写与 PPL 困惑度检测。Web / Windows 免安装桌面版 / CLI / MCP /… | [SAFE](https://agentskillshub.top/skill/fengxingxuerong/quaiwei/) |
| [win4r/jev-humanize-writing](https://github.com/win4r/jev-humanize-writing) | 7 | Jev 辅助去 AI 味写作：保留事实、归因与作者语气 \| Natural prose editing with Jev-assisted fidelity review | [SAFE](https://agentskillshub.top/skill/win4r/jev-humanize-writing/) |
| [NocodeMrLi/mr-li-writer-skill](https://github.com/NocodeMrLi/mr-li-writer-skill) | 6 | Mr.Li Writer is an anti-AI-tone Chinese long-form writing skill. It first evaluates whether your idea is worth writing and helps you find a distincti… | [SAFE](https://agentskillshub.top/skill/NocodeMrLi/mr-li-writer-skill/) |
| [dbhosbu-dotcom/renwei](https://github.com/dbhosbu-dotcom/renwei) | 6 | 人味 Renwei — 书稿级中文去 AI 味 / Book-length Chinese AI humanizer. 51 rules covering AI tells, Euro-Chinese syntax, whole-book consistency & positive prose… | [SAFE](https://agentskillshub.top/skill/dbhosbu-dotcom/renwei/) |
| [wdkang123/stop-slop-zh](https://github.com/wdkang123/stop-slop-zh) | 6 | Chinese LLM writing Skill for reducing predictable AI prose patterns without changing facts or author voice. | [SAFE](https://agentskillshub.top/skill/wdkang123/stop-slop-zh/) |
| [meikis/remove-ai-flavor-writing-skill](https://github.com/meikis/remove-ai-flavor-writing-skill) | 5 | 去AI味 skill for Codex: a compact Chinese AI writing humanizer for AI味清理, template sentence shells, and fake engagement endings. | [SAFE](https://agentskillshub.top/skill/meikis/remove-ai-flavor-writing-skill/) |
| [ruijayfeng/zh-writing-humanizer](https://github.com/ruijayfeng/zh-writing-humanizer) | 5 | 凯冰的中文写作辅助 Skill：去除 AI 痕迹，支持技术文章、公众号长文与知乎适配，可按个人风格定制。 | [SAFE](https://agentskillshub.top/skill/ruijayfeng/zh-writing-humanizer/) |

<a id="type-code"></a>
## 🧹 Code cleanup

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/anti-slop/#type-code)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [peteromallet/desloppify](https://github.com/peteromallet/desloppify) | 4.2k | Agent harness to make your slop code well-engineered and beautiful. | [SAFE](https://agentskillshub.top/skill/peteromallet/desloppify/) |
| [LilMGenius/paperthin](https://github.com/LilMGenius/paperthin) | 1.5k | The skillbook for recursive self-improvement (RSI). NVIDIA's latest proof, unpacked with timeless engineering. Distilled from the OpenAI harness engi… | [SAFE](https://agentskillshub.top/skill/LilMGenius/paperthin/) |
| [MrZoyo/deslop-GPT](https://github.com/MrZoyo/deslop-GPT) | 145 | Deletion-first Agent Skill for removing test bloat, verification theater, and speculative fallbacks while preserving behavior. | [SAFE](https://agentskillshub.top/skill/MrZoyo/deslop-GPT/) |
| [LeonardNJU/code-humanizer](https://github.com/LeonardNJU/code-humanizer) | 117 | humanizer, but for code — an agent skill that removes AI-generated code slop: duplicated helpers, try-import fallbacks, broad excepts, speculative ab… | [SAFE](https://agentskillshub.top/skill/LeonardNJU/code-humanizer/) |
| [imrangadzhiev/anti-slop](https://github.com/imrangadzhiev/anti-slop) | 28 | Drop-in skills that stop AI coding agents from shipping garbage — kill-slop, security-review, PR hygiene | [SAFE](https://agentskillshub.top/skill/imrangadzhiev/anti-slop/) |
| [agent-sh/deslop](https://github.com/agent-sh/deslop) | 9 | AI slop cleanup with minimal diffs and behavior preservation | [SAFE](https://agentskillshub.top/skill/agent-sh/deslop/) |
| [cdrcthv/deslop](https://github.com/cdrcthv/deslop) | 8 | Stop AI slop before it hits your PR. Agent skill + commands for small, human-reviewable code. | [SAFE](https://agentskillshub.top/skill/cdrcthv/deslop/) |
| [gretchenfitze/anti-slop](https://github.com/gretchenfitze/anti-slop) | 8 | Agent skills that keep AI-written TypeScript and React code in check: measure which anti-slop checks a repo needs (strict tsc, sonarjs, knip, jscpd,… | [SAFE](https://agentskillshub.top/skill/gretchenfitze/anti-slop/) |
| [hikariming/anti-slop](https://github.com/hikariming/anti-slop) | 7 | Skills that teach coding agents to resist AI slop: simple, readable, honest code in TypeScript, Node.js, Java, Go, Python, Rust, Kotlin, and C# | [SAFE](https://agentskillshub.top/skill/hikariming/anti-slop/) |

<a id="type-design"></a>
## 🎨 UI & design taste

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/anti-slop/#type-design)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/heydamir/unslop"><img src="assets/previews/heydamir__unslop.jpg" width="260" alt="heydamir/unslop"></a><br><sub><a href="https://github.com/heydamir/unslop">heydamir/unslop</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/erkamyaman/unslop-anything"><img src="assets/previews/erkamyaman__unslop-anything.jpg" width="260" alt="erkamyaman/unslop-anything"></a><br><sub><a href="https://github.com/erkamyaman/unslop-anything">erkamyaman/unslop-anything</a></sub></td>
<td align="center" valign="top"><a href="https://github.com/felipebasurto/unslop-ui"><img src="assets/previews/felipebasurto__unslop-ui.jpg" width="260" alt="felipebasurto/unslop-ui"></a><br><sub><a href="https://github.com/felipebasurto/unslop-ui">felipebasurto/unslop-ui</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 128.3k | Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages | [SAFE](https://agentskillshub.top/skill/Leonxlnx/taste-skill/) |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 125.4k | The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships. | [SAFE](https://agentskillshub.top/skill/pbakaus/impeccable/) |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | 69.5k | Anti-AI-slop design skill for Claude Code, Cursor, and Codex. | [SAFE](https://agentskillshub.top/skill/Nutlope/hallmark/) |
| [heydamir/unslop](https://github.com/heydamir/unslop) | 29.2k | A Claude skill that turns vibecoded, AI-looking UI into a designed interface | [SAFE](https://agentskillshub.top/skill/heydamir/unslop/) |
| [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | 3.6k | Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and website… | [SAFE](https://agentskillshub.top/skill/erkamyaman/unslop-anything/) |
| [yetone/kill-ai-slop](https://github.com/yetone/kill-ai-slop) | 1.5k | A field guide to the visual & copy tics of AI-generated products — and an Agent Skill that scans your project and strips them out. https://killaislop… | [SAFE](https://agentskillshub.top/skill/yetone/kill-ai-slop/) |
| [felipebasurto/unslop-ui](https://github.com/felipebasurto/unslop-ui) | 1.2k | Agent skill that cuts AI tells from UI copy, charts and dashboards: eyebrows, numbering, botsplaining, decorative icons, badges and status dots. Opt-… | [SAFE](https://agentskillshub.top/skill/felipebasurto/unslop-ui/) |
| [Yu-369/VibeCurb](https://github.com/Yu-369/VibeCurb) | 1.0k | VibeCurb - Injects taste into AI workflows to stop agents from generating boring, AI slop. | [SAFE](https://agentskillshub.top/skill/Yu-369/VibeCurb/) |
| [agiwhitelist/auteur](https://github.com/agiwhitelist/auteur) | 941 | The Claude Code skill that directs a website like a film. Commit-sheet, generated assets, build, and an executable anti-slop linter that gates every… | [SAFE](https://agentskillshub.top/skill/agiwhitelist/auteur/) |
| [mocasus/unprompted](https://github.com/mocasus/unprompted) | 726 | Art-directed web design engine & anti-slop filter for AI coding agents: 7 WCAG-checked archetypes, Tailwind v4 & shadcn exporters, 67-check evidence… | [SAFE](https://agentskillshub.top/skill/mocasus/unprompted/) |
| [joeseesun/qiaomu-design](https://github.com/joeseesun/qiaomu-design) | 704 | 偏执型设计顾问：反 AI 味设计 + 风格试衣间 + 58 站设计系统库的 Claude Code Skill \| Opinionated design advisor for Claude Code: anti-generic UI, style fitting room, 58 real-s… | [SAFE](https://agentskillshub.top/skill/joeseesun/qiaomu-design/) |
| [codeswithroh/tastemaker](https://github.com/codeswithroh/tastemaker) | 654 | A Claude Code skill that grounds AI-generated UI in real reference images and a persistent per-developer taste profile, instead of generic AI-slop de… | [SAFE](https://agentskillshub.top/skill/codeswithroh/tastemaker/) |
| [mshumer/unslop](https://github.com/mshumer/unslop) | 577 |  | [SAFE](https://agentskillshub.top/skill/mshumer/unslop/) |
| [educlopez/ui-craft](https://github.com/educlopez/ui-craft) | 516 | Design engineering system for AI coding agents — ship UI with craft-level quality. Install as an agent skill. | [SAFE](https://agentskillshub.top/skill/educlopez/ui-craft/) |
| [LemonFace0309/charles-skills](https://github.com/LemonFace0309/charles-skills) | 506 | Skills for Claude Code and Codex: design craft, reel editing, quality-of-life helpers, and every skill from my reels | [SAFE](https://agentskillshub.top/skill/LemonFace0309/charles-skills/) |
| [mblode/agent-skills](https://github.com/mblode/agent-skills) | 245 | Nobody ships AI slop on purpose. These skills make sure you don’t. | [SAFE](https://agentskillshub.top/skill/mblode/agent-skills/) |
| [funboy322/avoid-ai-design](https://github.com/funboy322/avoid-ai-design) | 189 | Audits AI-generated frontend and rewrites it so it stops looking AI-made: purple-gradient slop and the "tasteful" defaults (cream + terracotta, mono… | [SAFE](https://agentskillshub.top/skill/funboy322/avoid-ai-design/) |
| [Logiaweb/limora-unslop](https://github.com/Logiaweb/limora-unslop) | 135 | Free Claude skill: unslop your project with its own icons and banner drawn by Limora AI, plus a shareable before/after video. | [SAFE](https://agentskillshub.top/skill/Logiaweb/limora-unslop/) |
| [Laith0003/ux-skill](https://github.com/Laith0003/ux-skill) | 122 | Design intelligence engine for AI coding tools. A 171-rule anti-AI-slop linter, 160 brand specs, a 7-axis synthesizer, a WCAG-gated design system gen… | [SAFE](https://agentskillshub.top/skill/Laith0003/ux-skill/) |
| [h3nryprod01/design-taste](https://github.com/h3nryprod01/design-taste) | 117 | Elite frontend design taste for Claude Code / Cowork — a merged synthesis of emilkowalski/skill, pbakaus/impeccable, and leonxlnx/taste-skill. Typogr… | [SAFE](https://agentskillshub.top/skill/h3nryprod01/design-taste/) |
| [Gesso-Build/skills](https://github.com/Gesso-Build/skills) | 96 | Deterministic design critique for HTML/CSS: 73 slop guards from the rules professional designers use in production-grade designs. Exact detectors, id… | [SAFE](https://agentskillshub.top/skill/Gesso-Build/skills/) |
| [avivgerz-hue/unslop](https://github.com/avivgerz-hue/unslop) | 82 | Make your vibe-coded app look less like AI slop. 72-rule UI design linter, WCAG + APCA contrast engine, 10 studio design presets, CLI & MCP server fo… | [SAFE](https://agentskillshub.top/skill/avivgerz-hue/unslop/) |
| [phazurlabs/sumi](https://github.com/phazurlabs/sumi) | 66 | Sumi — UX/UI design intelligence for Claude Code: 43 skills, 168 references, 37 commands, an anti-slop engine, and an auditable citation trail. Start… | [SAFE](https://agentskillshub.top/skill/phazurlabs/sumi/) |
| [stevembarclay/pencilplaybook](https://github.com/stevembarclay/pencilplaybook) | 63 | PencilPlaybook is the UI Skills / Taste-Skill for Pencil.dev + Claude Code — a design playbook that gives Claude real perceptual psychology and senio… | [SAFE](https://agentskillshub.top/skill/stevembarclay/pencilplaybook/) |
| [2389-research/landing-page-design](https://github.com/2389-research/landing-page-design) | 47 | Create high-converting, visually distinctive landing pages with Vibe Discovery process and anti-AI-slop principles | [SAFE](https://agentskillshub.top/skill/2389-research/landing-page-design/) |
| [nghiahsgs/skills-slides](https://github.com/nghiahsgs/skills-slides) | 38 | 50,000+ unique HTML presentation designs. Zero dependencies. Anti-AI-slop. A Claude Code skill. | [SAFE](https://agentskillshub.top/skill/nghiahsgs/skills-slides/) |
| [sva-admin/sv-academy-prom-design](https://github.com/sva-admin/sv-academy-prom-design) | 30 | Ready-to-use design taste for Claude Code, Cowork, and Cursor. Prom = Thai for ready. Learn free at loop.sv-academy.org | [SAFE](https://agentskillshub.top/skill/sva-admin/sv-academy-prom-design/) |
| [arhamhi/oxfords](https://github.com/arhamhi/oxfords) | 29 | UI/UX skill for Claude Code, Codex and Cursor. Polished, plain interfaces with no AI slop. Includes a zero-dependency slop checker. | [SAFE](https://agentskillshub.top/skill/arhamhi/oxfords/) |
| [Ferousco-dev/anti-slop-design](https://github.com/Ferousco-dev/anti-slop-design) | 23 | Claude Agent Skill that eliminates generic AI-generated design. Stop your AI shipping the same purple-gradient, Inter-font, three-feature-card websit… | [SAFE](https://agentskillshub.top/skill/Ferousco-dev/anti-slop-design/) |
| [nickture/skills](https://github.com/nickture/skills) | 22 | Two Agent Skills that help an AI agent make an interface clear, consistent, easy to use and scalable, and Russian text clear and correct (English ver… | [SAFE](https://agentskillshub.top/skill/nickture/skills/) |
| [kmaida/deslop-skills](https://github.com/kmaida/deslop-skills) | 21 | Skills for AI agents to remove or prevent slop in generated frontend UI design and written content. | [SAFE](https://agentskillshub.top/skill/kmaida/deslop-skills/) |
| [changemaner/design-taste-frontend](https://github.com/changemaner/design-taste-frontend) | 20 | Anti-slop frontend design skill (universal frontend design + deck mode) with 30 real brand material libraries, manifest-driven style selection, and Q… | [SAFE](https://agentskillshub.top/skill/changemaner/design-taste-frontend/) |
| [Guksu/suta](https://github.com/Guksu/suta) | 19 | Reduce AI Slop in Design | [SAFE](https://agentskillshub.top/skill/Guksu/suta/) |
| [landie3310-bot/Design-master](https://github.com/landie3310-bot/Design-master) | 18 | Stop AI slop: 30 curated open-source design skill collections (297 skills) + lean orchestrator & graph.json for Claude Code, Cursor, Codex, Windsurf… | [SAFE](https://agentskillshub.top/skill/landie3310-bot/Design-master/) |
| [marcosnovo/unslop-design](https://github.com/marcosnovo/unslop-design) | 16 | An agent skill (Claude Code, Codex, Cursor, Copilot, Gemini CLI…) that makes your app or site stop looking AI-generated: 72 numbered design fixes, sc… | [SAFE](https://agentskillshub.top/skill/marcosnovo/unslop-design/) |
| [mah-claude/anti-slop-website-prompts](https://github.com/mah-claude/anti-slop-website-prompts) | 12 | 15 free art-directed website build-prompts + an anti-slop design SKILL.md for Lovable, Bolt, v0, Cursor, and Claude Code — from Meez (meez.design) | [SAFE](https://agentskillshub.top/skill/mah-claude/anti-slop-website-prompts/) |
| [kesslerio/ultimate-frontend-design-openclaw-skill](https://github.com/kesslerio/ultimate-frontend-design-openclaw-skill) | 11 | Builds distinctive static sites with React and Tailwind. Runs in Codex, Claude Code, and Pi. | [SAFE](https://agentskillshub.top/skill/kesslerio/ultimate-frontend-design-openclaw-skill/) |
| [Hayatelin/taste-skill-zh-CN](https://github.com/Hayatelin/taste-skill-zh-CN) | 8 | Taste Skill Simplified Chinese edition - anti-slop frontend design skills for AI agents | [SAFE](https://agentskillshub.top/skill/Hayatelin/taste-skill-zh-CN/) |
| [Itskindastrange/fe-design-skill](https://github.com/Itskindastrange/fe-design-skill) | 8 | Anti-slop frontend design skill for Claude Code — compiled from design-impeccable, emil-design-eng, and design-taste-frontend-v2 | [SAFE](https://agentskillshub.top/skill/Itskindastrange/fe-design-skill/) |
| [LearnPrompt/vibecoding-humanizer](https://github.com/LearnPrompt/vibecoding-humanizer) | 8 | 给 vibe coding 产物去 AI 味的 Agent Skill：3d / svg / html / ui 四种模式，一行 npx skills add 安装。 | [SAFE](https://agentskillshub.top/skill/LearnPrompt/vibecoding-humanizer/) |
| [beatra-ai/ai-image-realism-skill](https://github.com/beatra-ai/ai-image-realism-skill) | 8 | AI image realism agent skill for Claude Code, Cursor, Codex, Windsurf, Cline & OpenClaw: make AI portraits, product images, and marketing visuals loo… | [SAFE](https://agentskillshub.top/skill/beatra-ai/ai-image-realism-skill/) |
| [claudiusararu/unslop-ui-skill](https://github.com/claudiusararu/unslop-ui-skill) | 8 | Stop your AI building generic, AI-looking UI. An anti-slop design skill + a catalog of ~100 AI design tells, for Claude Code, Cursor, v0, and more. | [SAFE](https://agentskillshub.top/skill/claudiusararu/unslop-ui-skill/) |
| [saidkaban/evalmedia](https://github.com/saidkaban/evalmedia) | 7 | Stop AI slop | [SAFE](https://agentskillshub.top/skill/saidkaban/evalmedia/) |
| [AntonioCardenas/unmistakable](https://github.com/AntonioCardenas/unmistakable) | 6 | Anti-slop frontend design skill for coding agents: bans purple gradients, neon glows, glass cards, heavy shadows, and mixed icon sets, keeps microgra… | [SAFE](https://agentskillshub.top/skill/AntonioCardenas/unmistakable/) |
| [local-over/Anti-Slop-UI](https://github.com/local-over/Anti-Slop-UI) | 6 |  | [SAFE](https://agentskillshub.top/skill/local-over/Anti-Slop-UI/) |
| [FerasMahmoud/mega-frontend-design](https://github.com/FerasMahmoud/mega-frontend-design) | 5 | Claude Code skill for Awwwards-worthy frontend design — 10 archetypes, GSAP/Framer/Three.js patterns, design tokens, Arabic/RTL support, anti-slop bl… | [SAFE](https://agentskillshub.top/skill/FerasMahmoud/mega-frontend-design/) |
| [FuzailFr/antigravity-essentials](https://github.com/FuzailFr/antigravity-essentials) | 5 | Token-efficient AI skills for Antigravity, Claude, Cursor & ChatGPT — anti-slop, YAGNI & security. | [SAFE](https://agentskillshub.top/skill/FuzailFr/antigravity-essentials/) |
| [Harrypatria/tastemaker](https://github.com/Harrypatria/tastemaker) | 5 | The anti-slop design layer for AI coding agents | [SAFE](https://agentskillshub.top/skill/Harrypatria/tastemaker/) |
| [jferracini/anti-slop-os](https://github.com/jferracini/anti-slop-os) | 5 |  | [SAFE](https://agentskillshub.top/skill/jferracini/anti-slop-os/) |
| [makim-414/taster](https://github.com/makim-414/taster) | 5 | Find AI slop in a frontend, swap it for better patterns, or build without it. Skill, MCP and component registry for coding agents. | [SAFE](https://agentskillshub.top/skill/makim-414/taster/) |
| [rohunvora/anti-slop-library](https://github.com/rohunvora/anti-slop-library) | 5 | library of ui references that prevent ai's from creating vibecode slop | [SAFE](https://agentskillshub.top/skill/rohunvora/anti-slop-library/) |
| [tasarren/x-anti-slop](https://github.com/tasarren/x-anti-slop) | 5 | Personal regular-expression filters for X. TypeScript extension for Firefox and Chromium browsers. | [SAFE](https://agentskillshub.top/skill/tasarren/x-anti-slop/) |
| [wwewtech/anti-slop-design](https://github.com/wwewtech/anti-slop-design) | 5 | Anti-slop frontend & UI/UX engineering skill for AI agents. Cures vibe-coded software from AI design clichés, enforces 1-to-3 UX hierarchy, tactile m… | [SAFE](https://agentskillshub.top/skill/wwewtech/anti-slop-design/) |

<a id="type-rules"></a>
## 📏 Style rules

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/anti-slop/#type-rules)

<table><tr>
<td align="center" valign="top"><a href="https://github.com/NB-Corp/gpt-with-taste"><img src="assets/previews/NB-Corp__gpt-with-taste.jpg" width="260" alt="NB-Corp/gpt-with-taste"></a><br><sub><a href="https://github.com/NB-Corp/gpt-with-taste">NB-Corp/gpt-with-taste</a></sub></td>
</tr></table>

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | 19.6k | A skill file for removing AI tells from prose | [SAFE](https://agentskillshub.top/skill/hardikpandya/stop-slop/) |
| [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | 11.3k | Rules for an AI coding agent to filter out generic AI-generated UI designs, text, and code. | [SAFE](https://agentskillshub.top/skill/miqdadbadjuber/anti-slop/) |
| [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 7.5k | Strip AI-writing tells from papers and grant proposals (NSF/NIH), while keeping scholarly voice and tying claims to evidence. A skill for Claude Code… | [SAFE](https://agentskillshub.top/skill/AIScientists-Dev/academic-humanizer/) |
| [alexgreensh/attention-span](https://github.com/alexgreensh/attention-span) | 1.7k | Make your agents talk human. ADHD-friendly output styles for Claude Code, Codex, and others. So you can pay attention, not tokens. | [SAFE](https://agentskillshub.top/skill/alexgreensh/attention-span/) |
| [NB-Corp/gpt-with-taste](https://github.com/NB-Corp/gpt-with-taste) | 1.2k | Open-source prompts & turn reminders that get a straight answer from GPT-6.2 — for Codex CLI, Cursor, Claude Code, Grok Build, Kiki, and 7 more codin… | [SAFE](https://agentskillshub.top/skill/NB-Corp/gpt-with-taste/) |
| [realrossmanngroup/no_ai_slop_writing_rules](https://github.com/realrossmanngroup/no_ai_slop_writing_rules) | 722 | Claude Code reference: write in Louis Rossmann's voice, never like AI slop. Portable CLAUDE.md plus skills. | [SAFE](https://agentskillshub.top/skill/realrossmanngroup/no_ai_slop_writing_rules/) |
| [jalaalrd/anti-ai-slop-writing](https://github.com/jalaalrd/anti-ai-slop-writing) | 653 | AI writing skill that eliminates detectable AI patterns. Works with Claude Code, Codex, Cursor, Gemini CLI, and 8+ other agents. | [SAFE](https://agentskillshub.top/skill/jalaalrd/anti-ai-slop-writing/) |
| [iKora128/stop-ai-slop-jp](https://github.com/iKora128/stop-ai-slop-jp) | 494 | 日本語の文章からAI臭を取り除く Claude Skill | [SAFE](https://agentskillshub.top/skill/iKora128/stop-ai-slop-jp/) |
| [stephenturner/skill-deslop](https://github.com/stephenturner/skill-deslop) | 456 | De-AI-ify scientific writing | [SAFE](https://agentskillshub.top/skill/stephenturner/skill-deslop/) |
| [matsuikentaro1/humanizer_academic](https://github.com/matsuikentaro1/humanizer_academic) | 329 | A Claude Code skill that removes signs of AI-generated writing from academic medical papers, making them sound more natural and professionally writte… | [SAFE](https://agentskillshub.top/skill/matsuikentaro1/humanizer_academic/) |
| [gonta223/humanizer-ja](https://github.com/gonta223/humanizer-ja) | 167 | AIくさい日本語を人間が書いた文章に変換するClaude Codeスキル。20パターンのチェックリスト+書き換えガイド。 | [SAFE](https://agentskillshub.top/skill/gonta223/humanizer-ja/) |
| [FeedHive/ai-slop-detector](https://github.com/FeedHive/ai-slop-detector) | 122 | 120 patterns that make writing read like AI slop, with an agent skill for Claude Code and Codex. | [SAFE](https://agentskillshub.top/skill/FeedHive/ai-slop-detector/) |
| [junbolian/Academic-Humanizer](https://github.com/junbolian/Academic-Humanizer) | 121 | Agent skill that removes AI tone from academic writing in English and Chinese, and verifies that every number, equation, citation, and theorem statem… | [SAFE](https://agentskillshub.top/skill/junbolian/Academic-Humanizer/) |
| [trina-app/community-humanizer](https://github.com/trina-app/community-humanizer) | 89 | A humanizer for Reddit and Clien comments and posts: writes the way each community actually writes. Never posts. | [SAFE](https://agentskillshub.top/skill/trina-app/community-humanizer/) |
| [haidrrrry/humanize-ai-writing](https://github.com/haidrrrry/humanize-ai-writing) | 32 | Free anti-AI-slop system prompt & skill that makes ChatGPT, Claude, Gemini, Grok & Kimi write like a human. Bans AI tells (delve, tapestry, 'not just… | [SAFE](https://agentskillshub.top/skill/haidrrrry/humanize-ai-writing/) |
| [adewale/anti-slop-writing](https://github.com/adewale/anti-slop-writing) | 26 | Agent Skill for editing prose so it does not read like generic LLM output | [SAFE](https://agentskillshub.top/skill/adewale/anti-slop-writing/) |
| [jiutianxvanyin/humanizer-formal](https://github.com/jiutianxvanyin/humanizer-formal) | 19 | Reduce the "AI-generated" feel in business and academic texts; applicable to both Chinese and English. 降低商务与学术文本的 AI 生成感，中英文均适用。 | [SAFE](https://agentskillshub.top/skill/jiutianxvanyin/humanizer-formal/) |
| [SummerRiversound/human-readable-reports](https://github.com/SummerRiversound/human-readable-reports) | 17 | Agent skill: make AI-written analysis/report docs easy for humans to read and share (fights AI verbosity/slop). | [SAFE](https://agentskillshub.top/skill/SummerRiversound/human-readable-reports/) |
| [impactcrew/dont-be-a-sloperator](https://github.com/impactcrew/dont-be-a-sloperator) | 10 | Don't be a sloperator. Ten rules that stop AI from writing and behaving like naked AI. Principle-based, not vocabulary bans. Includes a bonus /work s… | [SAFE](https://agentskillshub.top/skill/impactcrew/dont-be-a-sloperator/) |
| [AvCompDev/humanizer-en](https://github.com/AvCompDev/humanizer-en) | 8 | Claude skill: edit English prose to remove filler and templated phrasing while preserving facts and voice. English adaptation of op7418/humanizer-zh. | [SAFE](https://agentskillshub.top/skill/AvCompDev/humanizer-en/) |
| [noobarafat/research-paper-humanizer](https://github.com/noobarafat/research-paper-humanizer) | 8 | Evidence-based Claude skill to humanize AI-assisted research papers and lower Turnitin, GPTZero and Originality.ai AI-detection scores without changi… | [SAFE](https://agentskillshub.top/skill/noobarafat/research-paper-humanizer/) |
| [AMishradev/outbound-writing](https://github.com/AMishradev/outbound-writing) | 7 | A Claude Code skill that strips AI tells out of cold email. Anti-slop engine for startup outbound to technical people. | [SAFE](https://agentskillshub.top/skill/AMishradev/outbound-writing/) |
| [Dexxter182/humanizer-hu](https://github.com/Dexxter182/humanizer-hu) | 7 | Magyar írásstílus-skill agenteknek: a kimenet ne hangozzon AI-nak. Írás közben ad szabályokat, nem a kész szöveget javítja utólag. Csak azt állítja,… | [SAFE](https://agentskillshub.top/skill/Dexxter182/humanizer-hu/) |
| [henmuc/codex-academic-humanizer](https://github.com/henmuc/codex-academic-humanizer) | 6 | Codex skill that change writing style | [SAFE](https://agentskillshub.top/skill/henmuc/codex-academic-humanizer/) |
| [barbodshafiee0012-hash/student-exam-skill](https://github.com/barbodshafiee0012-hash/student-exam-skill) | 5 | A Claude skill that answers exam questions exactly like a university student — concise, humanized, and always referenced to Iranian university textbo… | [SAFE](https://agentskillshub.top/skill/barbodshafiee0012-hash/student-exam-skill/) |
| [nakashimatakaya/deslop-ja](https://github.com/nakashimatakaya/deslop-ja) | 5 |  | [SAFE](https://agentskillshub.top/skill/nakashimatakaya/deslop-ja/) |

**Security** is the grade of the repo's README and install steps on Agent Skills Hub. *pending* means the catalog has not graded it yet.

Preview images are reduced copies of pictures from each project's own README, included only for projects under a permissive license. Sources and licenses: [assets/previews/NOTICE.md](assets/previews/NOTICE.md). Open an issue to have one removed.

## Related collections

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) — lists built the same way.

## Add a repo

Open an issue with the GitHub URL. It goes through the same review as every entry; the rules above decide, stars do not.

---

Machine-readable copy: [`data/skills.json`](data/skills.json). Generated 2026-12-12.
