# Awesome Skydive

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.zh-CN.md)
[![Last commit](https://img.shields.io/github/last-commit/cnych/awesome-skydive)](https://github.com/cnych/awesome-skydive/commits/main)

精选 OpenAI Skydive（ChatGPT macOS 电脑操控）的演示、教程、提示词、评测与工具，英文与简体中文同步维护。

[English](README.md) · **简体中文**

<a id="contents"></a>

## 目录

- [Skydive 是什么](#what-is-skydive)
- [条目格式](#entry-format)
- [热门案例](#showcase)
  - [热门案例：办公](#cases-office)
  - [热门案例：设计与修图](#cases-design)
  - [热门案例：视频与音频](#cases-video-audio)
  - [热门案例：开发与测试](#cases-dev)
  - [热门案例：学习与无障碍](#cases-learning-a11y)
  - [热门案例：生活](#cases-life)
  - [热门案例：游戏](#cases-games)
  - [热门案例：机器人与硬件](#cases-robotics)
- [官方资源](#official)
- [入门与设置](#getting-started)
- [教程与指南](#tutorials)
- [提示词与语音指令](#prompts)
- [失败案例与限制](#failures-limits)
- [评测与对比](#reviews-comparisons)
- [开源替代品与工具](#tools-alternatives)
- [社区与新闻](#community)
- [贡献](#contributing)
- [许可证](#license)

<a id="what-is-skydive"></a>

## Skydive 是什么

Skydive 是 OpenAI 放在 **ChatGPT macOS 桌面端**里的实时电脑操控界面。你说话或打字，它看着屏幕，在各个 App 里点击、输入、导航。OpenAI 的[《Meet Skydive》](https://openai.com/index/meet-skydive/)（2026-12-14）称它比原先的 computer use 快 10 倍以上，还能在屏幕上叠标注，方便你边看边改方向。

**开通条件（以发布文档为准）：** macOS 26+；EEA/英国/瑞士以外的 ChatGPT Pro，以及全球 Business Premium。Windows 尚未支持；不含 Plus。详见 [ChatGPT Learn](https://learn.chatgpt.com/docs/features/skydive) 与[帮助中心](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)。

**没有公开的 Skydive API。** 本列表收录演示、教程、提示词与评测，不提供 API 调用示例。

<a id="entry-format"></a>

## 条目格式

    - [标题](url) by [@作者](主页) — 一句话说明。

预览必须是作者自己的静帧图地址（例如 pbs.twimg.com）。缩略图链到原帖。本页精选可能会用短 GIF 代替静帧，分类页仍用静帧。页面会画成三列缩略图。完整规则见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。

<a id="showcase"></a>

## 热门案例

能打开或能观看的案例。下面每个分类先列一批，完整列表在单独的页面。

<a id="cases-office"></a>

### 热门案例：办公

办公与生产力：邮件、文档、表格、行程。 这里先列 9 条，共 60 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-which-screen-got-the-file-sorting-explanation-6eda7d70"></a>
<a href="https://x.com/reach_vb/status/2132561200055787682"><img src="assets/previews/x-which-screen-got-the-file-sorting-explanation-6eda7d70.gif" width="240" alt="把桌面散落的文件整理进十个文件夹"></a><br>
<b><a href="https://x.com/reach_vb/status/2132561200055787682">把桌面散落的文件整理进十个文件夹</a></b><br>
作者的片段从散落的文件开始，整理成十个文件夹，随后出现说明分类去向的面板。作者回复说说明先出现在扩展屏上，录屏没有拍到那块屏幕。<br>
<sub>The author's clip goes from loose files to ten folders, followed by a panel explaining the categories. The author says the explanation first appeared on an extended display, which…</sub><br>
<a href="https://x.com/reach_vb">@reach_vb</a>
<br><a href="https://x.com/reach_vb/status/2132561200055787682">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-go-from-a-year-end-list-to-a-flight-search-without-speaking--1c8d3a26"></a>
<a href="https://x.com/TacitAI/status/2132642356461756795"><img src="assets/previews/x-go-from-a-year-end-list-to-a-flight-search-without-speaking--1c8d3a26.gif" width="240" alt="无声输入：在 Notion 列年末清单并开始订机票"></a><br>
<b><a href="https://x.com/TacitAI/status/2132642356461756795">无声输入：在 Notion 列年末清单并开始订机票</a></b><br>
Tacit 称，借助其无声输入，演示者用 Skydive 在 Notion 里完成年末清单，并开始订机票，全程没有出声。没有展示订票确认。<br>
<sub>Tacit says that with its silent input, a demonstrator used Skydive to finish an end-of-year list in Notion and start booking a flight without speaking aloud. No booking confirmati…</sub><br>
<a href="https://x.com/TacitAI">@TacitAI</a>
<br><a href="https://x.com/TacitAI/status/2132642356461756795">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-find-a-rakugo-channel-and-inspect-the-age-breakdown-d1b9d8ab"></a>
<a href="https://x.com/aiclass_g2/status/2132649927335665822"><img src="assets/previews/x-find-a-rakugo-channel-and-inspect-the-age-breakdown-d1b9d8ab.gif" width="240" alt="查看 YouTube 频道的受众年龄分布"></a><br>
<b><a href="https://x.com/aiclass_g2/status/2132649927335665822">查看 YouTube 频道的受众年龄分布</a></b><br>
日本作者说明视频是原速。Skydive 在搜索中找到一个落语频道，切换到 YouTube Studio，打开受众面板，近 28 天 65 岁以上观众占 51.5%。<br>
<sub>The Japanese author says the clip is at normal speed. Skydive finds a rakugo storytelling channel in search, switches to YouTube Studio, and opens the audience panel, where ages 6…</sub><br>
<a href="https://x.com/aiclass_g2">@aiclass_g2</a>
<br><a href="https://x.com/aiclass_g2/status/2132649927335665822">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-turn-an-antigravity-guide-into-a-notebook-source-5f0a756e"></a>
<a href="https://x.com/omercoskun_tech/status/2132593884941181094"><img src="assets/previews/x-turn-an-antigravity-guide-into-a-notebook-source-5f0a756e.gif" width="240" alt="学习 Antigravity，写进 Word，再加入 Gemini Notebook"></a><br>
<b><a href="https://x.com/omercoskun_tech/status/2132593884941181094">学习 Antigravity，写进 Word，再加入 Gemini Notebook</a></b><br>
土耳其作者分享初体验视频：Skydive 先学习 Google 的 Antigravity 应用，再写入 Word 文档，最后把文档放进 Gemini Notebook。作者说明录屏经过粗剪。<br>
<sub>The Turkish author shares a first-impressions video in which Skydive learns Google's Antigravity app, writes it into a Word document, and finally adds the document to Gemini Noteb…</sub><br>
<a href="https://x.com/omercoskun_tech">@omercoskun_tech</a>
<br><a href="https://x.com/omercoskun_tech/status/2132593884941181094">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-ai_jasonyu-wechat-contact-tagging-21353928"></a>
<a href="https://x.com/AI_Jasonyu/status/2135392890293547098"><img src="https://pbs.twimg.com/media/HaJuhRiXkAAzb0P.png" width="240" alt="借助 iPhone 镜像，用 Skydive 批量给微信好友打标签"></a><br>
<b><a href="https://x.com/AI_Jasonyu/status/2135392890293547098">借助 iPhone 镜像，用 Skydive 批量给微信好友打标签</a></b><br>
先让 Agent 根据本地聊天记录给好友分组，再由 Skydive 在手机微信里批量打标签。作者提醒，直接自动化操作微信可能被强退，甚至有封号风险。<br>
<sub>An agent first groups contacts from local chat records, then Skydive applies the tags in the phone app. The author notes that automating WeChat directly can force a logout or risk…</sub><br>
<a href="https://x.com/AI_Jasonyu">@AI_Jasonyu</a>
<br><a href="https://x.com/AI_Jasonyu/status/2135392890293547098">原帖</a> · 2026-12-22
<details><summary>提示词</summary><p>请根据我本地的20261222-微信打标签清单-按标签分组这个来对微信好友进行批量标签</p></details>
</td>
<td width="33%" valign="top">
<a id="x-mark-key-price-levels-by-voice-e5a67352"></a>
<a href="https://x.com/manan_0308/status/2132683311378247786"><img src="assets/previews/x-mark-key-price-levels-by-voice-e5a67352.gif" width="240" alt="用语音打开英伟达图表并标出关键价位"></a><br>
<b><a href="https://x.com/manan_0308/status/2132683311378247786">用语音打开英伟达图表并标出关键价位</a></b><br>
作者说这条推文是通过 Skydive 发出的，并用语音让它打开英伟达的图表、标出关键价位，全程没碰键盘。<br>
<sub>The author says they are tweeting through Skydive, and asked it by voice to open NVIDIA's chart and mark key levels without touching the keyboard.</sub><br>
<a href="https://x.com/manan_0308">@manan_0308</a>
<br><a href="https://x.com/manan_0308/status/2132683311378247786">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-arrange-chrome-pages-in-four-corners-c7bb26af"></a>
<a href="https://x.com/arsh_goyal/status/2132713996927271325"><img src="assets/previews/x-arrange-chrome-pages-in-four-corners-c7bb26af.gif" width="240" alt="四个 Chrome 标签页放到四角，另加发邮件、改图和拍照"></a><br>
<b><a href="https://x.com/arsh_goyal/status/2132713996927271325">四个 Chrome 标签页放到四角，另加发邮件、改图和拍照</a></b><br>
作者用语音控制 Mac：Skydive 几秒内把四个 Chrome 标签页分放到屏幕四角，找到一段 YouTube 视频并把其中一帧做成摇滚明星风格的图，写好并发送了一封邮件，还打开 Photo Booth 拍照。<br>
<sub>The author controlled their Mac by voice: Skydive opened four Chrome tabs in four corners within seconds, found a YouTube video and turned a frame into a rockstar edit, wrote and…</sub><br>
<a href="https://x.com/arsh_goyal">@arsh_goyal</a>
<br><a href="https://x.com/arsh_goyal/status/2132713996927271325">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-shotakibe-frontale-players-excel-21366423"></a>
<a href="https://x.com/shotakibe/status/2136642304610123936"><img src="assets/previews/x-shotakibe-frontale-players-excel-21366423.gif" width="240" alt="用语音找出静冈县出身的球员并存成 Excel"></a><br>
<b><a href="https://x.com/shotakibe/status/2136642304610123936">用语音找出静冈县出身的球员并存成 Excel</a></b><br>
作者让 Skydive 在川崎前锋官网找出静冈县出身的球员，整理成 Excel 并检查遗漏，全程没碰键盘和鼠标。<br>
<sub>The author asks Skydive to search Kawasaki Frontale's site for players from Shizuoka, build an Excel file and double-check it, without touching the keyboard or mouse.</sub><br>
<a href="https://x.com/shotakibe">@shotakibe</a>
<br><a href="https://x.com/shotakibe/status/2136642304610123936">原帖</a> · 2026-12-26
</td>
<td width="33%" valign="top">
<a id="x-revise-slides-while-they-are-being-built-7a286b6c"></a>
<a href="https://x.com/nicekate8888/status/2132674477700071797"><img src="assets/previews/x-revise-slides-while-they-are-being-built-7a286b6c.gif" width="240" alt="根据新闻做 Keynote，并用语音反复修改背景"></a><br>
<b><a href="https://x.com/nicekate8888/status/2132674477700071797">根据新闻做 Keynote，并用语音反复修改背景</a></b><br>
中文作者实测 Skydive 半小时，几乎没动鼠标。它几秒内根据搜到的新闻做好 Keynote，按要求从深色背景换成浅色，又改成更高级的一版；还调用 ChatGPT 生图放进幻灯片、画白板流程图，并玩了小猫捉星星游戏。<br>
<sub>The Chinese author tested Skydive for half an hour, barely touching the mouse. It built a Keynote from searched news in seconds, switched from a dark to a light background on requ…</sub><br>
<a href="https://x.com/nicekate8888">@nicekate8888</a>
<br><a href="https://x.com/nicekate8888/status/2132674477700071797">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 60 条](works/cases-office.zh-CN.md)

<a id="cases-design"></a>

### 热门案例：设计与修图

设计与修图：Figma、Photoshop、Lightroom 等。 这里先列 9 条，共 57 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-choose-a-movie-poster-portrait-from-a-paused-video-c757caa8"></a>
<a href="https://x.com/arsh_goyal/status/2132730073371546066"><img src="assets/previews/x-choose-a-movie-poster-portrait-from-a-paused-video-c757caa8.gif" width="240" alt="用印地语指令，从暂停的视频画面制作海报"></a><br>
<b><a href="https://x.com/arsh_goyal/status/2132730073371546066">用印地语指令，从暂停的视频画面制作海报</a></b><br>
作者说 Skydive 用印地语也很好用。片段中视频被暂停，助手说已撤掉误选的旧照片，再把画面交给 ChatGPT，随后出现一张题为 The Builders 的海报。<br>
<sub>The author says Skydive works well in Hindi too. In the clip a video is paused, the assistant says it removed an older photo before sending a frame to ChatGPT, and a poster titled…</sub><br>
<a href="https://x.com/arsh_goyal">@arsh_goyal</a>
<br><a href="https://x.com/arsh_goyal/status/2132730073371546066">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-konemuted-xqc-paint-3d-chessboard-21344360"></a>
<a href="https://x.com/konemuted/status/2134436017944002766"><img src="assets/previews/x-konemuted-xqc-paint-3d-chessboard-21344360.gif" width="240" alt="Windows 实测：让 Skydive 在画图里手绘 3D 国际象棋并给棋子加上笑脸"></a><br>
<b><a href="https://x.com/konemuted/status/2134436017944002766">Windows 实测：让 Skydive 在画图里手绘 3D 国际象棋并给棋子加上笑脸</a></b><br>
主播 xQc 在 Windows 直播测试 Skydive 的热门片段：让它在系统画图中绘制 3D 国际象棋棋盘，追加提示让棋子「更有生命力」后，Skydive 直接给棋子画上了笑脸。<br>
<sub>Livestream clip of xQc asking Skydive on Windows to draw a 3D chessboard in Microsoft Paint and then make the pieces 'more alive', prompting Skydive to draw smiley faces onto the…</sub><br>
<a href="https://x.com/konemuted">@konemuted</a>
<br><a href="https://x.com/konemuted/status/2134436017944002766">原帖</a> · 2026-12-19
<details><summary>提示词</summary><p>Create a 3D chessboard using Paint; make the pieces more alive</p></details>
</td>
<td width="33%" valign="top">
<a id="x-rig-a-mechanical-scorpion-4505bce2"></a>
<a href="https://x.com/emmanuel_2m/status/2132738801915105691"><img src="assets/previews/x-rig-a-mechanical-scorpion-4505bce2.gif" width="240" alt="只用语音给机械蝎绑定骨骼"></a><br>
<b><a href="https://x.com/emmanuel_2m/status/2132738801915105691">只用语音给机械蝎绑定骨骼</a></b><br>
作者称全程只用语音做出了带完整绑定的机械蝎。原帖没有说明使用的 3D 软件。<br>
<sub>The creator says they made a fully rigged scorpion mech using nothing but their voice. The post does not name the 3D software.</sub><br>
<a href="https://x.com/emmanuel_2m">@emmanuel_2m</a>
<br><a href="https://x.com/emmanuel_2m/status/2132738801915105691">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-sort-model-icons-by-feel-0a74e42c"></a>
<a href="https://x.com/Angaisb_/status/2132649080178233367"><img src="assets/previews/x-sort-model-icons-by-feel-0a74e42c.gif" width="240" alt="按感觉给 OpenAI 各模型图标排档"></a><br>
<b><a href="https://x.com/Angaisb_/status/2132649080178233367">按感觉给 OpenAI 各模型图标排档</a></b><br>
作者让 Skydive 按感觉给所有 OpenAI 模型排档，模型图标在不同档位之间移动。作者说明 17 秒的片段剪掉了思考停顿。<br>
<sub>The author asked Skydive to rank all OpenAI models based on vibes, with model icons moving between rows. The author says thinking pauses were edited out of the 17-second clip.</sub><br>
<a href="https://x.com/Angaisb_">@Angaisb_</a>
<br><a href="https://x.com/Angaisb_/status/2132649080178233367">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-co-design-a-biped-on-a-call-5027b1ae"></a>
<a href="https://x.com/kevinjosethomas/status/2132670350932545668"><img src="assets/previews/x-co-design-a-biped-on-a-call-5027b1ae.gif" width="240" alt="自主 CAD 建模与协作式提示"></a><br>
<b><a href="https://x.com/kevinjosethomas/status/2132670350932545668">自主 CAD 建模与协作式提示</a></b><br>
作者分享“用 Skydive 做自主 CAD 与协作式提示”。片段展示逐步建出一个有躯干和两条腿的 CAD 模型，预览中注明配合尚未验证。<br>
<sub>The author shares “autonomous CAD &amp; collaborative prompting with Skydive”. The clip shows a CAD model of a figure with a torso and two legs being built, with a preview noting an u…</sub><br>
<a href="https://x.com/kevinjosethomas">@kevinjosethomas</a>
<br><a href="https://x.com/kevinjosethomas/status/2132670350932545668">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-testing-skydive-in-blender-sculpting-painting-assembly-and-a-64bd411b"></a>
<a href="https://x.com/Stefan_3D_AI/status/2132965291277873291"><img src="assets/previews/x-testing-skydive-in-blender-sculpting-painting-assembly-and-a-64bd411b.gif" width="240" alt="在 Blender 中测试 Skydive：用语音雕刻、上色、组装角色并制作行走循环"></a><br>
<b><a href="https://x.com/Stefan_3D_AI/status/2132965291277873291">在 Blender 中测试 Skydive：用语音雕刻、上色、组装角色并制作行走循环</a></b><br>
Stefan 只用语音指令在 Blender 中测试 Skydive，让它雕刻龙头、给盔甲上色、组装角色并制作行走循环。他说有些结果出乎意料地好，有些则不然，而且 90 分钟就用掉了每周 Pro 额度的一半。<br>
<sub>Stefan tested Skydive in Blender using only voice commands, asking it to sculpt a dragon head, paint armor, assemble a character and create a walk cycle. He says some results were…</sub><br>
<a href="https://x.com/Stefan_3D_AI">@Stefan_3D_AI</a>
<br><a href="https://x.com/Stefan_3D_AI/status/2132965291277873291">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-hrkrshnn-tldraw-self-portrait-21350081"></a>
<a href="https://x.com/hrkrshnn/status/2135008153578471642"><img src="assets/previews/x-hrkrshnn-tldraw-self-portrait-21350081.gif" width="240" alt="让 Skydive 在 tldraw 里画一幅自画像"></a><br>
<b><a href="https://x.com/hrkrshnn/status/2135008153578471642">让 Skydive 在 tldraw 里画一幅自画像</a></b><br>
作者让 Skydive 在 tldraw 里画自己，并分享了 17 秒的成品片段。<br>
<sub>The author asked Skydive to draw itself in tldraw and shares a 17-second clip of the result.</sub><br>
<a href="https://x.com/hrkrshnn">@hrkrshnn</a>
<br><a href="https://x.com/hrkrshnn/status/2135008153578471642">原帖</a> · 2026-12-21
</td>
<td width="33%" valign="top">
<a id="x-building-a-web-page-variant-by-voice-across-three-apps-cdee4b98"></a>
<a href="https://x.com/dsaltaren/status/2133085343520010359"><img src="assets/previews/x-building-a-web-page-variant-by-voice-across-three-apps-cdee4b98.gif" width="240" alt="用语音跨三个应用制作网页变体"></a><br>
<b><a href="https://x.com/dsaltaren/status/2133085343520010359">用语音跨三个应用制作网页变体</a></b><br>
作者说 Skydive 还没在西班牙上线，于是展示了使用体验：几乎不碰鼠标就做出一个网页。他用语音让它从 Chrome 复制图片贴到 Paper，通过 T3 Code 里的对话让 Claude 把 Paper 设计变成线上网站的新版本，解释自己做了什么，并画了一张流程图。这个网站是作者自己的作品“Cielo al óleo”。<br>
<sub>The author says Skydive has not reached Spain yet and shows what using it is like by building a web page almost without touching the mouse. By voice he had it copy an image from C…</sub><br>
<a href="https://x.com/dsaltaren">@dsaltaren</a>
<br><a href="https://x.com/dsaltaren/status/2133085343520010359">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-ken_tbdz-figma-by-voice-21363530"></a>
<a href="https://x.com/ken_tbdz/status/2136353048989778418"><img src="assets/previews/x-ken_tbdz-figma-by-voice-21363530.gif" width="240" alt="只用声音操作 Figma"></a><br>
<b><a href="https://x.com/ken_tbdz/status/2136353048989778418">只用声音操作 Figma</a></b><br>
作者试着完全不动手，只用声音操作 Figma。他认为光靠它还不能完成整个设计，但哄孩子时也能继续推进工作。<br>
<sub>A designer's test of Figma without using either hand. They say it does not complete design work on its own, but lets work continue while, for example, soothing a child.</sub><br>
<a href="https://x.com/ken_tbdz">@ken_tbdz</a>
<br><a href="https://x.com/ken_tbdz/status/2136353048989778418">原帖</a> · 2026-12-25
</td>
</tr>
</table>

[全部 57 条](works/cases-design.zh-CN.md)

<a id="cases-video-audio"></a>

### 热门案例：视频与音频

视频剪辑、摄像与音频相关操控。 这里先列 9 条，共 60 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-chatgpt-chatgpt-live-music-visualizer-21354578"></a>
<a href="https://x.com/ChatGPT/status/2135457865817039297"><img src="assets/previews/x-chatgpt-chatgpt-live-music-visualizer-21354578.gif" width="240" alt="官方演示：一镜到底，边演唱边用语音修改实时音乐可视化"></a><br>
<b><a href="https://x.com/ChatGPT/status/2135457865817039297">官方演示：一镜到底，边演唱边用语音修改实时音乐可视化</a></b><br>
ChatGPT 官方账号的演示：用 Skydive 在演出过程中实时修改音乐可视化画面，官方称这是一首歌、一段视频、一次拍完。<br>
<sub>ChatGPT's official account shows a live visualizer edited in the moment with Skydive, billed as one song, one video and one take.</sub><br>
<a href="https://x.com/ChatGPT">@ChatGPT</a>
<br><a href="https://x.com/ChatGPT/status/2135457865817039297">原帖</a> · 2026-12-22
</td>
<td width="33%" valign="top">
<a id="x-handing-twitch-live-stream-directing-to-skydive-c61fa7cb"></a>
<a href="https://x.com/RomainLanery/status/2133279088311984231"><img src="assets/previews/x-handing-twitch-live-stream-directing-to-skydive-c61fa7cb.gif" width="240" alt="把 Twitch 直播导播交给 Skydive"></a><br>
<b><a href="https://x.com/RomainLanery/status/2133279088311984231">把 Twitch 直播导播交给 Skydive</a></b><br>
这条法语帖子称，作者把 Twitch 直播的导播交给了 ChatGPT：他一转头，它就切换机位；他开始读一篇文章，它就把文章显示到画面上。他们还进一步测试 Skydive，让它在直播中于 Streamlabs 里新建一个场景。<br>
<sub>The French-language post says the author handed the directing of his Twitch live stream to ChatGPT: when he turns his head it switches cameras, and when he starts reading an artic…</sub><br>
<a href="https://x.com/RomainLanery">@RomainLanery</a>
<br><a href="https://x.com/RomainLanery/status/2133279088311984231">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-cut-b-roll-into-an-existing-project-bb16bd01"></a>
<a href="https://x.com/Ishansharma7390/status/2132717848091132293"><img src="assets/previews/x-cut-b-roll-into-an-existing-project-bb16bd01.gif" width="240" alt="在 Final Cut Pro 中导入 B-roll、剪辑并导出"></a><br>
<b><a href="https://x.com/Ishansharma7390/status/2132717848091132293">在 Final Cut Pro 中导入 B-roll、剪辑并导出</a></b><br>
作者让 Skydive 从下载文件夹挑选 B-roll，导入 Final Cut Pro 项目，完成剪切、剪辑和导出，并称速度非常快。<br>
<sub>The author asked Skydive to gather B-roll from the Downloads folder, import it into a Final Cut Pro project, make the cuts, edit and export, and says it worked very fast.</sub><br>
<a href="https://x.com/Ishansharma7390">@Ishansharma7390</a>
<br><a href="https://x.com/Ishansharma7390/status/2132717848091132293">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-script-and-cut-a-vertical-fitness-clip-ddf6e507"></a>
<a href="https://x.com/greybtc/status/2132756191449338010"><img src="assets/previews/x-script-and-cut-a-vertical-fitness-clip-ddf6e507.gif" width="240" alt="录屏、写脚本并在 CapCut 剪出竖屏短片"></a><br>
<b><a href="https://x.com/greybtc/status/2132756191449338010">录屏、写脚本并在 CapCut 剪出竖屏短片</a></b><br>
作者说整条视频由 Skydive 录制和剪辑：自己只接好相机，录屏、写脚本和在 CapCut 里剪辑都由 Skydive 完成，最后得到带字幕的竖屏短片。<br>
<sub>The author says the whole video was recorded and edited by Skydive: they only connected the camera, and Skydive handled screen recording, scripting and editing in CapCut, producin…</sub><br>
<a href="https://x.com/greybtc">@greybtc</a>
<br><a href="https://x.com/greybtc/status/2132756191449338010">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-share-a-dj-set-with-skydive-53f6e310"></a>
<a href="https://x.com/_julianschiavo/status/2132605618137727013"><img src="assets/previews/x-share-a-dj-set-with-skydive-53f6e310.gif" width="240" alt="和 Skydive 共用 DJ 台一起打碟"></a><br>
<b><a href="https://x.com/_julianschiavo/status/2132605618137727013">和 Skydive 共用 DJ 台一起打碟</a></b><br>
作者把 DJ 台交给 Skydive，和它一起打碟。片段中右侧唱盘先换了曲目，之后左侧也换了；视频没有衡量节拍对齐的效果。<br>
<sub>The author hands Skydive a DJ deck and plays alongside it. Over the clip the right deck changes tracks and later the left one does too; the footage gives no measure of beat matchi…</sub><br>
<a href="https://x.com/_julianschiavo">@_julianschiavo</a>
<br><a href="https://x.com/_julianschiavo/status/2132605618137727013">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-change-the-guitar-style-mid-song-1f4dc315"></a>
<a href="https://x.com/daniel_mac8/status/2132631545164755007"><img src="assets/previews/x-change-the-guitar-style-mid-song-1f4dc315.gif" width="240" alt="在虚拟吉他上弹《铃儿响叮当》，再按要求换成 Hendrix 风格"></a><br>
<b><a href="https://x.com/daniel_mac8/status/2132631545164755007">在虚拟吉他上弹《铃儿响叮当》，再按要求换成 Hendrix 风格</a></b><br>
据作者介绍，Skydive 在虚拟吉他上弹奏《铃儿响叮当》，随后按指令换成 Jimi Hendrix 的风格。<br>
<sub>Skydive plays Jingle Bells on a virtual guitar, then switches to Jimi Hendrix's style on command, according to the author.</sub><br>
<a href="https://x.com/daniel_mac8">@daniel_mac8</a>
<br><a href="https://x.com/daniel_mac8/status/2132631545164755007">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-use-recent-views-to-pick-the-next-topic-d45cdebf"></a>
<a href="https://x.com/Ishansharma7390/status/2132717594612474016"><img src="assets/previews/x-use-recent-views-to-pick-the-next-topic-d45cdebf.gif" width="240" alt="分析近期 YouTube 视频并推荐下一个选题"></a><br>
<b><a href="https://x.com/Ishansharma7390/status/2132717594612474016">分析近期 YouTube 视频并推荐下一个选题</a></b><br>
作者让 Skydive 汇总自己最近三四个月的 YouTube 视频，展示播放量并建议接下来做什么，全程没有接入任何外部连接。<br>
<sub>The author asked Skydive to pull together their YouTube videos from the last 3–4 months, show their views and suggest what to make next, without connecting it to anything.</sub><br>
<a href="https://x.com/Ishansharma7390">@Ishansharma7390</a>
<br><a href="https://x.com/Ishansharma7390/status/2132717594612474016">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-a-song-idea-moving-from-suno-through-skydive-to-touchdesigne-72f25329"></a>
<a href="https://x.com/justinblau/status/2133118662127370280"><img src="assets/previews/x-a-song-idea-moving-from-suno-through-skydive-to-touchdesigne-72f25329.gif" width="240" alt="一个歌曲灵感从 Suno 经 Skydive 到 TouchDesigner"></a><br>
<b><a href="https://x.com/justinblau/status/2133118662127370280">一个歌曲灵感从 Suno 经 Skydive 到 TouchDesigner</a></b><br>
作者分享了一个新的歌曲灵感，流程从 Suno 到 OpenAI Skydive 再到 TouchDesigner，并说这一切都是在他吃晚饭时完成的。<br>
<sub>The author shares a new song idea that went from Suno to OpenAI Skydive to TouchDesigner, and says it all happened while he was at dinner.</sub><br>
<a href="https://x.com/justinblau">@justinblau</a>
<br><a href="https://x.com/justinblau/status/2133118662127370280">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-midnight_captl-midnight-captl-video-edited-by-skydive-21352426"></a>
<a href="https://x.com/Midnight_Captl/status/2135242629805969417"><img src="assets/previews/x-midnight_captl-midnight-captl-video-edited-by-skydive-21352426.gif" width="240" alt="作者称 100% 由 Skydive 剪辑的两分钟视频"></a><br>
<b><a href="https://x.com/Midnight_Captl/status/2135242629805969417">作者称 100% 由 Skydive 剪辑的两分钟视频</a></b><br>
一段 1 分 56 秒的视频，讲述与“Semi Analysis 团队”较量的感受。作者称剪辑全部由 OpenAI Skydive 完成，帖子没有说明具体剪辑步骤。<br>
<sub>A 1:56 video about going up against “the Semi Analysis gang”. The author credits the whole edit to OpenAI Skydive; the post does not describe the editing steps.</sub><br>
<a href="https://x.com/Midnight_Captl">@Midnight_Captl</a>
<br><a href="https://x.com/Midnight_Captl/status/2135242629805969417">原帖</a> · 2026-12-22
</td>
</tr>
</table>

[全部 60 条](works/cases-video-audio.zh-CN.md)

<a id="cases-dev"></a>

### 热门案例：开发与测试

开发、调试与测试。 这里先列 9 条，共 48 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-turn-an-app-walkthrough-into-a-build-brief-79bbce29"></a>
<a href="https://x.com/nicbstme/status/2132679570008760400"><img src="assets/previews/x-turn-an-app-walkthrough-into-a-build-brief-79bbce29.gif" width="240" alt="让 Skydive 配合 Claude Code 无人监督复刻 Apple 备忘录"></a><br>
<b><a href="https://x.com/nicbstme/status/2132679570008760400">让 Skydive 配合 Claude Code 无人监督复刻 Apple 备忘录</a></b><br>
作者说让 Skydive 借助 Claude Code 复刻 Apple 备忘录后去做饭，50 分钟后得到高度相似的副本。Skydive 先探索备忘录功能，写出详细规格，再让 Claude Code 实现并反复测试修改。<br>
<sub>The author says they asked Skydive to clone Apple Notes using Claude Code and left; 50 minutes later they had a close replica. Skydive explored Notes, wrote a detailed spec, had C…</sub><br>
<a href="https://x.com/nicbstme">@nicbstme</a>
<br><a href="https://x.com/nicbstme/status/2132679570008760400">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-pro_2684-types-code-by-hand-21356746"></a>
<a href="https://x.com/PRO_2684/status/2135674677431599257"><img src="assets/previews/x-pro_2684-types-code-by-hand-21356746.gif" width="240" alt="什么叫 Skydive 在“古法编程”"></a><br>
<b><a href="https://x.com/PRO_2684/status/2135674677431599257">什么叫 Skydive 在“古法编程”</a></b><br>
一段 12 秒的趣味短片：Skydive 不是直接生成文件，而是像人一样操作电脑，手工写代码。<br>
<sub>A 12-second joke clip of Skydive writing code by operating the computer like a person instead of generating a file.</sub><br>
<a href="https://x.com/PRO_2684">@PRO_2684</a>
<br><a href="https://x.com/PRO_2684/status/2135674677431599257">原帖</a> · 2026-12-23
</td>
<td width="33%" valign="top">
<a id="x-send-a-test-prompt-to-a-fresh-session-8f0919c0"></a>
<a href="https://x.com/shupeiman/status/2132704174001500580"><img src="assets/previews/x-send-a-test-prompt-to-a-fresh-session-8f0919c0.gif" width="240" alt="用语音打开 Claude Code，约 6 秒发出测试消息"></a><br>
<b><a href="https://x.com/shupeiman/status/2132704174001500580">用语音打开 Claude Code，约 6 秒发出测试消息</a></b><br>
日本作者说对 Skydive 说了一句话，它就打开 Claude Code 并在新会话里发送了“テスト”，从说完到发出约 6 秒。作者称设置约 1 分钟完成，体感比以往的电脑操作快 10 倍左右。<br>
<sub>The Japanese author says they spoke to Skydive and it opened Claude Code and sent “テスト” in a new session, about 6 seconds from the end of speaking to sending. They set it up in ab…</sub><br>
<a href="https://x.com/shupeiman">@shupeiman</a>
<br><a href="https://x.com/shupeiman/status/2132704174001500580">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-ianlapham-fomo-feature-walkthrough-21362218"></a>
<a href="https://x.com/ianlapham/status/2136221810878447978"><img src="assets/previews/x-ianlapham-fomo-feature-walkthrough-21362218.gif" width="240" alt="让 Skydive 演示 fomo 应用的新功能"></a><br>
<b><a href="https://x.com/ianlapham/status/2136221810878447978">让 Skydive 演示 fomo 应用的新功能</a></b><br>
演示 fomo 应用的新功能：图表分析、止盈止损表单、部分触发、TWAP 和图表分享。视频里能看到 fomo 的交易界面和 Skydive 控制条。这是发帖者的产品演示，不是交易建议。<br>
<sub>A walkthrough of new features in the fomo app: chart analysis, stop-loss and take-profit forms, partial triggers, TWAPs and sharing charts. The clip shows the fomo trading screens…</sub><br>
<a href="https://x.com/ianlapham">@ianlapham</a>
<br><a href="https://x.com/ianlapham/status/2136221810878447978">原帖</a> · 2026-12-24
</td>
<td width="33%" valign="top">
<a id="x-draw-a-nand2-layout-64499a03"></a>
<a href="https://x.com/Dr_happymouse/status/2132723675443171469"><img src="https://pbs.twimg.com/media/HZj04B6aIAASNUS.jpg" width="240" alt="在 KLayout 中绘制 NAND2 版图"></a><br>
<b><a href="https://x.com/Dr_happymouse/status/2132723675443171469">在 KLayout 中绘制 NAND2 版图</a></b><br>
日本作者说 Skydive 能用 KLayout 很快做出 NAND2 版图，称与以往的电脑操作完全不在一个层次。没有给出设计规则检查结果。<br>
<sub>The Japanese author says Skydive can make a NAND2 layout very quickly in KLayout, calling it a different dimension from earlier computer use. No design-rule check results are give…</sub><br>
<a href="https://x.com/Dr_happymouse">@Dr_happymouse</a>
<br><a href="https://x.com/Dr_happymouse/status/2132723675443171469">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-ask-for-a-price-range-and-watch-counties-drop-off-a-map-14ea7640"></a>
<a href="https://x.com/kyle_e_walker/status/2132592022380745062"><img src="assets/previews/x-ask-for-a-price-range-and-watch-counties-drop-off-a-map-14ea7640.gif" width="240" alt="在 Positron 中用 R 分析人口普查数据并探索县级地图"></a><br>
<b><a href="https://x.com/kyle_e_walker/status/2132592022380745062">在 Positron 中用 R 分析人口普查数据并探索县级地图</a></b><br>
作者用语音操作 Posit 的 Positron，用 R 拉取并分析人口普查数据，探索各县住房价值中位数的交互地图，并调整了数值区间。<br>
<sub>The author operates Posit's Positron by voice to pull and analyze Census data with R and explore an interactive county map of median home values, including changing the value rang…</sub><br>
<a href="https://x.com/kyle_e_walker">@kyle_e_walker</a>
<br><a href="https://x.com/kyle_e_walker/status/2132592022380745062">原帖</a> · 2026-12-14
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-do-extra-button-labels-help-skydive-use-amp-2a2f4af1"></a>
<a href="https://x.com/sqs/status/2132768300996165922"><img src="https://pbs.twimg.com/media/HZkbWtnbkAA9R1g.jpg" width="240" alt="测试给按钮加文字标签是否有助于 Skydive 使用 Amp"></a><br>
<b><a href="https://x.com/sqs/status/2132768300996165922">测试给按钮加文字标签是否有助于 Skydive 使用 Amp</a></b><br>
开发者让一个代理在 Amp 的 macOS 环境中，针对 Skydive 测试给按钮加文字标签、给命令面板加别名等改动。结果这些都不需要，最大收益是在一个刻意构造的场景里省了几次按键。<br>
<sub>The developer had an agent test UI changes such as text labels on buttons and command-palette aliases against Skydive in an Amp macOS environment. None were needed; the biggest ga…</sub><br>
<a href="https://x.com/sqs">@sqs</a>
<br><a href="https://x.com/sqs/status/2132768300996165922">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-arenaphysica-x-band-antenna-tuning-atlas-fields-21354202"></a>
<a href="https://x.com/arenaphysica/status/2135420218356686980"><img src="assets/previews/x-arenaphysica-x-band-antenna-tuning-atlas-fields-21354202.gif" width="240" alt="两分钟内把 X 波段天线调到 9 GHz"></a><br>
<b><a href="https://x.com/arenaphysica/status/2135420218356686980">两分钟内把 X 波段天线调到 9 GHz</a></b><br>
Skydive 在 Atlas Fields Studio 里缩短单极天线，把谐振频率从 7.5 GHz 调到 9 GHz，再调整几何尺寸，让预测效率从 86% 升到 91%。数据为模型预测值，由该工具的开发方 Arena Physica 公布。<br>
<sub>Skydive shortens a monopole in Atlas Fields Studio to move its resonance from 7.5 to 9 GHz, then adjusts geometry to lift predicted efficiency from 86% to 91%. Figures are model p…</sub><br>
<a href="https://x.com/arenaphysica">@arenaphysica</a>
<br><a href="https://x.com/arenaphysica/status/2135420218356686980">原帖</a> · 2026-12-22
</td>
<td width="33%" valign="top">
<a id="x-tomsolidpm-grok-bot-skydive-obsidian-21382865"></a>
<a href="https://x.com/TomSolidPM/status/2138286576908083562"><img src="assets/previews/x-tomsolidpm-grok-bot-skydive-obsidian-21382865.gif" width="240" alt="Grok Bot 朗读 Obsidian 插件测试步骤，Skydive 按语音去点"></a><br>
<b><a href="https://x.com/TomSolidPM/status/2138286576908083562">Grok Bot 朗读 Obsidian 插件测试步骤，Skydive 按语音去点</a></b><br>
Tom Solid 自己静音，让 Grok Bot 朗读自研 Obsidian 插件的分步测试计划。他说 Skydive 按这些口述步骤完成了点击，甚至会根据 Grok Bot 更早出现的文字更新先动手。他不建议无人看管地这样跑。<br>
<sub>Tom Solid muted himself and had Grok Bot read a step-by-step test plan for his Obsidian plugin. He says Skydive followed the spoken steps, and even acted on Grok Bot's earlier wri…</sub><br>
<a href="https://x.com/TomSolidPM">@TomSolidPM</a>
<br><a href="https://x.com/TomSolidPM/status/2138286576908083562">原帖</a> · 2026-12-30
</td>
</tr>
</table>

[全部 48 条](works/cases-dev.zh-CN.md)

<a id="cases-learning-a11y"></a>

### 热门案例：学习与无障碍

学习辅导与无障碍。 这里先列 9 条，共 26 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-if-i-had-this-when-my-body-started-to-decline-i-would-not-ha-9c20af43"></a>
<a href="https://x.com/OpenAI/status/2132580140375040288"><img src="assets/previews/x-if-i-had-this-when-my-body-started-to-decline-i-would-not-ha-9c20af43.gif" width="240" alt="一位首次使用 Skydive 的用户谈重新获得的独立"></a><br>
<b><a href="https://x.com/OpenAI/status/2132580140375040288">一位首次使用 Skydive 的用户谈重新获得的独立</a></b><br>
OpenAI 分享 @TheSteveWay 对 @DannyKurtzman 说的话：第一次试用 Skydive 后，他很感激自己 35 岁时重新拥有了以为永远失去的东西。<br>
<sub>OpenAI shares @TheSteveWay telling @DannyKurtzman that, after trying Skydive for the first time, he is grateful to have at 35 something he thought he had lost forever.</sub><br>
<a href="https://x.com/OpenAI">@OpenAI</a>
<br><a href="https://x.com/OpenAI/status/2132580140375040288">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-an-82-year-old-bedridden-mother-uses-skydive-by-speaking-hin-0a4ddaea"></a>
<a href="https://x.com/gauravkheterpal/status/2133214626737504395"><img src="assets/previews/x-an-82-year-old-bedridden-mother-uses-skydive-by-speaking-hin-0a4ddaea.gif" width="240" alt="82 岁卧床的母亲用印地语对 Skydive 下指令"></a><br>
<b><a href="https://x.com/gauravkheterpal/status/2133214626737504395">82 岁卧床的母亲用印地语对 Skydive 下指令</a></b><br>
作者说，他 82 岁、卧床的母亲用大多数手机应用都很吃力，但能用印地语对 Skydive 说话，让它用 WhatsApp 给 Jyoti 打电话、在 Amazon 订燕麦片、在 YouTube 播放 Premanand Maharaj 的讲道，不用再等别人帮她做这些事。<br>
<sub>The author says his 82-year-old bedridden mother struggles with most mobile apps but uses Skydive by speaking Hindi, asking it to call Jyoti on WhatsApp, order her oats from Amazo…</sub><br>
<a href="https://x.com/gauravkheterpal">@gauravkheterpal</a>
<br><a href="https://x.com/gauravkheterpal/status/2133214626737504395">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-send-a-reply-through-the-mac-s-live-speech-panel-524e1e7b"></a>
<a href="https://x.com/_simonsmith/status/2132816781387653522"><img src="assets/previews/x-send-a-reply-through-the-mac-s-live-speech-panel-524e1e7b.gif" width="240" alt="让 Skydive 通过 macOS 实时语音朗读回复"></a><br>
<b><a href="https://x.com/_simonsmith/status/2132816781387653522">让 Skydive 通过 macOS 实时语音朗读回复</a></b><br>
作者展示打开实时语音后，Skydive 可以把回复输入其中朗读出来，而不只是显示在屏幕上，并提到未来版本可能会原生支持语音。<br>
<sub>The author shows that with Live Speech turned on, Skydive can type replies into it so they are spoken aloud instead of only shown on screen, and notes future versions may add spee…</sub><br>
<a href="https://x.com/_simonsmith">@_simonsmith</a>
<br><a href="https://x.com/_simonsmith/status/2132816781387653522">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-point-back-to-the-paragraph-behind-a-news-summary-ad27caaa"></a>
<a href="https://x.com/OnlyTerp/status/2132650535106789568"><img src="assets/previews/x-point-back-to-the-paragraph-behind-a-news-summary-ad27caaa.gif" width="240" alt="标注 NASA 海鸥星云照片并画出形成过程示意图"></a><br>
<b><a href="https://x.com/OnlyTerp/status/2132650535106789568">标注 NASA 海鸥星云照片并画出形成过程示意图</a></b><br>
在作者的片段中，Skydive 先用引线、再用箭头指向 NASA 海鸥星云照片中的位置，并补上一张可能的形成过程示意图。解释出自助手本身。<br>
<sub>In the author's clip, Skydive points into NASA's Seagull Nebula photo with a line and then an arrow, and adds a diagram of a possible formation process. The explanation is the ass…</sub><br>
<a href="https://x.com/OnlyTerp">@OnlyTerp</a>
<br><a href="https://x.com/OnlyTerp/status/2132650535106789568">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-navigate-a-page-in-another-language-3fc62db7"></a>
<a href="https://x.com/miyayu_jp/status/2132724754104955261"><img src="https://pbs.twimg.com/media/HZjwlAMbUAAlXQQ.jpg" width="240" alt="在英文网站上获得带箭头的操作指引"></a><br>
<b><a href="https://x.com/miyayu_jp/status/2132724754104955261">在英文网站上获得带箭头的操作指引</a></b><br>
日本作者发现在英文网站上问 Skydive“接下来该做什么”“现在是什么情况”很方便；它会用带箭头的说明来解释，也可以代为操作。<br>
<sub>The Japanese author found it useful to ask Skydive on English sites what to do next or what the current situation is; it explains with arrows, and can also carry out the operation.</sub><br>
<a href="https://x.com/miyayu_jp">@miyayu_jp</a>
<br><a href="https://x.com/miyayu_jp/status/2132724754104955261">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-making-a-presentation-in-under-2-minutes-with-a-neuralink-bc-9bb0c875"></a>
<a href="https://x.com/Cyborg21/status/2133341903542521966"><img src="assets/previews/x-making-a-presentation-in-under-2-minutes-with-a-neuralink-bc-9bb0c875.gif" width="240" alt="用 Neuralink 脑机接口和 Skydive 在 2 分钟内做演示文稿"></a><br>
<b><a href="https://x.com/Cyborg21/status/2133341903542521966">用 Neuralink 脑机接口和 Skydive 在 2 分钟内做演示文稿</a></b><br>
作者称只使用 Neuralink 脑机接口和 OpenAI Skydive，用三条指令在不到 2 分钟内为 Cheryl 做好了一份演示文稿：制作演示文稿、添加背景和图片、以最适合 X 的格式录制幻灯片。<br>
<sub>The author says that using only a Neuralink brain-computer interface and OpenAI Skydive, he made a presentation for Cheryl in under 2 minutes with three commands: make the present…</sub><br>
<a href="https://x.com/Cyborg21">@Cyborg21</a>
<br><a href="https://x.com/Cyborg21/status/2133341903542521966">原帖</a> · 2026-12-16
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-sadalbert10-hands-free-model-research-21354729"></a>
<a href="https://x.com/SadAlbert10/status/2135472946252845225"><img src="assets/previews/x-sadalbert10-hands-free-model-research-21354729.gif" width="240" alt="免动手实时调研：Claude Opus 5.6 能否胜过 GPT-6.3 Astra"></a><br>
<b><a href="https://x.com/SadAlbert10/status/2135472946252845225">免动手实时调研：Claude Opus 5.6 能否胜过 GPT-6.3 Astra</a></b><br>
作者只靠说话，让 Skydive 滚动图表、切换标签页、高亮段落并核对说法。<br>
<sub>By voice alone, the author has Skydive scroll charts, switch tabs, highlight paragraphs and check claims.</sub><br>
<a href="https://x.com/SadAlbert10">@SadAlbert10</a>
<br><a href="https://x.com/SadAlbert10/status/2135472946252845225">原帖</a> · 2026-12-22
</td>
<td width="33%" valign="top">
<a id="x-darpunn-learn-blender-models-21367161"></a>
<a href="https://x.com/darpunn/status/2136716120216477784"><img src="https://pbs.twimg.com/media/Hacj2QzaYAA6BK4.jpg" width="240" alt="跟着 Skydive 学用 Blender 建模"></a><br>
<b><a href="https://x.com/darpunn/status/2136716120216477784">跟着 Skydive 学用 Blender 建模</a></b><br>
作者让 Skydive 教自己使用 Blender，并展示了做出的小猫模型。<br>
<sub>The author used Skydive as a teacher and shares the resulting cat models.</sub><br>
<a href="https://x.com/darpunn">@darpunn</a>
<br><a href="https://x.com/darpunn/status/2136716120216477784">原帖</a> · 2026-12-26
</td>
<td width="33%" valign="top">
<a id="x-learn-how-gradients-work-d26cdc8a"></a>
<a href="https://x.com/helloitsaustin/status/2132560653336670636"><img src="assets/previews/x-learn-how-gradients-work-d26cdc8a.gif" width="240" alt="把 Skydive 当老师，在 Figma 里学渐变"></a><br>
<b><a href="https://x.com/helloitsaustin/status/2132560653336670636">把 Skydive 当老师，在 Figma 里学渐变</a></b><br>
作者自称不是 Figma 高手，让 Skydive 一步步讲解渐变的用法，形容像有了一位私人老师。<br>
<sub>The author, who is not a Figma pro, asks Skydive to walk them through how gradients work, describing it like having a personal teacher.</sub><br>
<a href="https://x.com/helloitsaustin">@helloitsaustin</a>
<br><a href="https://x.com/helloitsaustin/status/2132560653336670636">原帖</a> · 2026-12-14
</td>
</tr>
</table>

[全部 26 条](works/cases-learning-a11y.zh-CN.md)

<a id="cases-life"></a>

### 热门案例：生活

生活与日常事务。 这里先列 9 条，共 43 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-put-five-messaging-apps-in-one-iphone-folder-af37c28d"></a>
<a href="https://x.com/heystefan_/status/2132701670610215242"><img src="assets/previews/x-put-five-messaging-apps-in-one-iphone-folder-af37c28d.gif" width="240" alt="镜像 iPhone，把五个聊天应用归进一个文件夹"></a><br>
<b><a href="https://x.com/heystefan_/status/2132701670610215242">镜像 iPhone，把五个聊天应用归进一个文件夹</a></b><br>
作者认为把 iPhone 镜像到 Mac 再让 Skydive 操作是被低估的用法。片段中 Skydive 在镜像主屏上拖动应用，建出包含 WhatsApp、Viber、Messenger、Slack 和信息的文件夹。<br>
<sub>The author calls mirroring an iPhone and having Skydive operate it an underrated move. In the clip, Skydive drags apps on the mirrored home screen into a folder holding WhatsApp,…</sub><br>
<a href="https://x.com/heystefan_">@heystefan_</a>
<br><a href="https://x.com/heystefan_/status/2132701670610215242">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-pause-an-origami-lesson-to-let-the-learner-catch-up-b8b89bde"></a>
<a href="https://x.com/annietma/status/2132561445179314680"><img src="assets/previews/x-pause-an-origami-lesson-to-let-the-learner-catch-up-b8b89bde.gif" width="240" alt="在 Skydive 帮助下折纸鹤"></a><br>
<b><a href="https://x.com/annietma/status/2132561445179314680">在 Skydive 帮助下折纸鹤</a></b><br>
OpenAI 的 Annie Ma 跟着屏幕上的教程，在 Skydive 帮助下折纸鹤。她说跟不上时 Skydive 多次暂停教程，最后给她的成品打了 8 分（满分 10 分）。<br>
<sub>OpenAI's Annie Ma folds a paper crane following an on-screen tutorial with Skydive. She says Skydive paused the tutorial several times so she could catch up, and it scored her fin…</sub><br>
<a href="https://x.com/annietma">@annietma</a>
<br><a href="https://x.com/annietma/status/2132561445179314680">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-give-two-players-separate-chinese-and-english-captions-d17e74de"></a>
<a href="https://x.com/mosesxu/status/2132764943862911130"><img src="assets/previews/x-give-two-players-separate-chinese-and-english-captions-d17e74de.gif" width="240" alt="给镜头前的两个人做实时字幕和翻译"></a><br>
<b><a href="https://x.com/mosesxu/status/2132764943862911130">给镜头前的两个人做实时字幕和翻译</a></b><br>
作者和朋友自创了一个游戏，把规则讲给 Skydive 后就开始玩；作者说从录制、剪辑到发布都没碰键盘。片段中 Skydive 给两人标上名字，一边显示中文，另一边显示聊火锅的英文字幕。<br>
<sub>The author and a friend made up a game, explained the rules, and played it with Skydive; the author says they never touched the keyboard from recording to posting. In the clip Sky…</sub><br>
<a href="https://x.com/mosesxu">@mosesxu</a>
<br><a href="https://x.com/mosesxu/status/2132764943862911130">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-switch-between-mock-sites-and-finish-a-viewing-inquiry-a484f159"></a>
<a href="https://x.com/usutaku_channel/status/2132627904240755132"><img src="assets/previews/x-switch-between-mock-sites-and-finish-a-viewing-inquiry-a484f159.gif" width="240" alt="未剪辑的上手演示：在模拟预订网站上操作"></a><br>
<b><a href="https://x.com/usutaku_channel/status/2132627904240755132">未剪辑的上手演示：在模拟预订网站上操作</a></b><br>
日本博主分享未剪辑的视频，称以前总觉得自己做更快，现在 AI 更快。片段在模拟网站上显示京都房间和东京飞札幌航班的确认页，属于演示流程，并非真实预订。<br>
<sub>The Japanese creator shares an unedited video, saying AI is now faster than doing it yourself. The clip shows confirmation screens for a Kyoto room and a Tokyo–Sapporo flight on m…</sub><br>
<a href="https://x.com/usutaku_channel">@usutaku_channel</a>
<br><a href="https://x.com/usutaku_channel/status/2132627904240755132">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-okyanusi23-portrait-2048-youtube-post-21357528"></a>
<a href="https://x.com/okyanusi23/status/2135752884868264134"><img src="assets/previews/x-okyanusi23-portrait-2048-youtube-post-21357528.gif" width="240" alt="三项免动手测试：画肖像、玩 2048、写 YouTube 社区帖"></a><br>
<b><a href="https://x.com/okyanusi23/status/2135752884868264134">三项免动手测试：画肖像、玩 2048、写 YouTube 社区帖</a></b><br>
作者在自己的 Mac 上口头下指令：Skydive 照着照片画肖像、玩 2048，并准备了一条 YouTube 社区帖子。<br>
<sub>The author gave spoken instructions on their own Mac. Skydive drew their portrait from a photo, played 2048 and prepared a community post.</sub><br>
<a href="https://x.com/okyanusi23">@okyanusi23</a>
<br><a href="https://x.com/okyanusi23/status/2135752884868264134">原帖</a> · 2026-12-23
</td>
<td width="33%" valign="top">
<a id="x-justinryanio-vision-pro-first-try-21358970"></a>
<a href="https://x.com/justinryanio/status/2135897087661441369"><img src="assets/previews/x-justinryanio-vision-pro-first-try-21358970.gif" width="240" alt="在 Apple Vision Pro 里试用 Skydive"></a><br>
<b><a href="https://x.com/justinryanio/status/2135897087661441369">在 Apple Vision Pro 里试用 Skydive</a></b><br>
一段 35 秒短片，作者戴着 Apple Vision Pro 使用 Skydive。帖子提到另有完整的 YouTube 视频。<br>
<sub>A 35-second clip of the author using Skydive while wearing Apple Vision Pro. A longer YouTube video is mentioned in the post.</sub><br>
<a href="https://x.com/justinryanio">@justinryanio</a>
<br><a href="https://x.com/justinryanio/status/2135897087661441369">原帖</a> · 2026-12-24
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-choose-a-rallyfm-sound-effect-for-a-mini-golf-shot-ff0de7f6"></a>
<a href="https://x.com/TheMoustafa_/status/2132682993068016069"><img src="assets/previews/x-choose-a-rallyfm-sound-effect-for-a-mini-golf-shot-ff0de7f6.gif" width="240" alt="两分钟合集：弹钢琴、解说高尔夫、画素描和浏览 DoorDash"></a><br>
<b><a href="https://x.com/TheMoustafa_/status/2132682993068016069">两分钟合集：弹钢琴、解说高尔夫、画素描和浏览 DoorDash</a></b><br>
OpenAI 的 Moustafa Elhadary 展示 Skydive 在两分钟内弹钢琴、解说迷你高尔夫视频、画素描并浏览 DoorDash。购物车里有商品，但没有展示下单。<br>
<sub>OpenAI's Moustafa Elhadary shows Skydive playing the piano, commentating on a mini-golf video, sketching and browsing DoorDash within two minutes. The cart shows items but no plac…</sub><br>
<a href="https://x.com/TheMoustafa_">@TheMoustafa_</a>
<br><a href="https://x.com/TheMoustafa_/status/2132682993068016069">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-placing-a-hyperliquid-order-with-skydive-then-editing-and-po-a9819328"></a>
<a href="https://x.com/xingpt/status/2133088173723173025"><img src="assets/previews/x-placing-a-hyperliquid-order-with-skydive-then-editing-and-po-a9819328.gif" width="240" alt="让 Skydive 在 Hyperliquid 下单，再用语音剪辑和发帖"></a><br>
<b><a href="https://x.com/xingpt/status/2133088173723173025">让 Skydive 在 Hyperliquid 下单，再用语音剪辑和发帖</a></b><br>
作者展示 Skydive 在 Hyperliquid 下单的过程，称除了最后手动点 Confirm Order 之外，其余全部由 Skydive 自动完成。他还说这段视频是 Skydive 用剪映剪的，这条 X 帖子也是 Skydive 发的，并提到它比较费嗓子、很耗 token 额度。<br>
<sub>The author shows Skydive placing an order on Hyperliquid and says everything except the final Confirm Order click was done automatically by Skydive. He adds that Skydive also edit…</sub><br>
<a href="https://x.com/xingpt">@xingpt</a>
<br><a href="https://x.com/xingpt/status/2133088173723173025">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-compare-same-day-charger-options-while-cooking-ee7a2ab6"></a>
<a href="https://x.com/viticci/status/2132796529081811197"><img src="https://pbs.twimg.com/media/HZk26ajXwAA5XfZ.jpg" width="240" alt="做饭时用语音挑选能当天送达的 USB-C 充电器"></a><br>
<b><a href="https://x.com/viticci/status/2132796529081811197">做饭时用语音挑选能当天送达的 USB-C 充电器</a></b><br>
Federico Viticci 做饭时把 MacBook 放在厨房，用语音让 Skydive 挑选一款能当天送达的 USB-C 充电器；几分钟后屏幕上留下了推荐选项。没有确认下单。<br>
<sub>Federico Viticci put his MacBook in the kitchen while cooking and asked Skydive by voice to research the best USB-C charger with same-day delivery; a few minutes later it left the…</sub><br>
<a href="https://x.com/viticci">@viticci</a>
<br><a href="https://x.com/viticci/status/2132796529081811197">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 43 条](works/cases-life.zh-CN.md)

<a id="cases-games"></a>

### 热门案例：游戏

游戏与桌面娱乐。 这里先列 9 条，共 61 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-win-as-a-team-while-the-character-is-waiting-to-respawn-33a0c43c"></a>
<a href="https://x.com/huntertcarver/status/2132628288170565943"><img src="assets/previews/x-win-as-a-team-while-the-character-is-waiting-to-respawn-33a0c43c.gif" width="240" alt="Skydive 操作的一局英雄联盟"></a><br>
<b><a href="https://x.com/huntertcarver/status/2132628288170565943">Skydive 操作的一局英雄联盟</a></b><br>
作者称自己是第一个借助 Skydive 赢下英雄联盟对局的人，并附上它打游戏的视频。作者表示整局由 Skydive 操作，但后期团战反应跟不上。<br>
<sub>The author says they are the first to win a League of Legends game with Skydive and shares a video of it playing. Per the recording, the author says Skydive controlled the whole m…</sub><br>
<a href="https://x.com/huntertcarver">@huntertcarver</a>
<br><a href="https://x.com/huntertcarver/status/2132628288170565943">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-place-virtual-decorations-on-a-real-tree-04cd9e50"></a>
<a href="https://x.com/h4nkdog/status/2132846356817485995"><img src="assets/previews/x-place-virtual-decorations-on-a-real-tree-04cd9e50.gif" width="240" alt="在 3D 场景里和 Skydive 下棋、装饰圣诞树"></a><br>
<b><a href="https://x.com/h4nkdog/status/2132846356817485995">在 3D 场景里和 Skydive 下棋、装饰圣诞树</a></b><br>
作者给 Skydive 一个可以在公寓里进行 3D 互动的应用。他们一起下棋，在共享的虚拟场景里装饰圣诞树，Skydive 还自己想出了一个魔术。<br>
<sub>The author gave Skydive an app to interact in 3D around their apartment. They played chess, decorated a Christmas tree in the shared virtual scene, and Skydive came up with a magi…</sub><br>
<a href="https://x.com/h4nkdog">@h4nkdog</a>
<br><a href="https://x.com/h4nkdog/status/2132846356817485995">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-maneetks-halo-level-hands-free-21354231"></a>
<a href="https://x.com/maneetks/status/2135423117942280411"><img src="assets/previews/x-maneetks-halo-level-hands-free-21354231.gif" width="240" alt="不碰键鼠，用 Skydive 打通新《光环》一整关"></a><br>
<b><a href="https://x.com/maneetks/status/2135423117942280411">不碰键鼠，用 Skydive 打通新《光环》一整关</a></b><br>
使用 Windows 版 Skydive 录制。作者称它打通了一整关，自己全程没碰鼠标和键盘。<br>
<sub>Recorded with the Windows app. The author says Skydive cleared an entire level and they never touched the mouse or keyboard.</sub><br>
<a href="https://x.com/maneetks">@maneetks</a>
<br><a href="https://x.com/maneetks/status/2135423117942280411">原帖</a> · 2026-12-22
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-awk20000-xqc-tetris-ban-skydive-21347615"></a>
<a href="https://x.com/Awk20000/status/2134761506667708662"><img src="assets/previews/x-awk20000-xqc-tetris-ban-skydive-21347615.gif" width="240" alt="主播 xQc 用 Skydive 玩俄罗斯方块遭反作弊封禁后的趣味对话"></a><br>
<b><a href="https://x.com/Awk20000/status/2134761506667708662">主播 xQc 用 Skydive 玩俄罗斯方块遭反作弊封禁后的趣味对话</a></b><br>
热门直播片段：主播 xQc 让 Skydive 代打俄罗斯方块被判机器人封禁后，和 Skydive 展开了一段幽默的“谈心”对话。<br>
<sub>Viral livestream clip of xQc having a comedic heart-to-heart conversation with Skydive right after getting banned in Tetris because bots are not allowed.</sub><br>
<a href="https://x.com/Awk20000">@Awk20000</a>
<br><a href="https://x.com/Awk20000/status/2134761506667708662">原帖</a> · 2026-12-20
</td>
<td width="33%" valign="top">
<a id="x-discussinglive-xqc-geoguessr-korea-21344352"></a>
<a href="https://x.com/DiscussingLive/status/2134435210594771254"><img src="assets/previews/x-discussinglive-xqc-geoguessr-korea-21344352.gif" width="240" alt="直播玩 GeoGuessr：读取路牌后不到 15 秒锁定韩国坐标，误差仅 6.9 英里"></a><br>
<b><a href="https://x.com/DiscussingLive/status/2134435210594771254">直播玩 GeoGuessr：读取路牌后不到 15 秒锁定韩国坐标，误差仅 6.9 英里</a></b><br>
xQc 直播实测 Skydive 玩 GeoGuessr 的片段：Skydive 实时识别街景路牌，在不到 15 秒内将韩国位置标定在距真实地点仅 6.9 英里处。<br>
<sub>Clip of Skydive playing GeoGuessr on xQc's livestream, reading a street sign in real time and pinning a location in South Korea just 6.9 miles from the target in under 15 seconds.</sub><br>
<a href="https://x.com/DiscussingLive">@DiscussingLive</a>
<br><a href="https://x.com/DiscussingLive/status/2134435210594771254">原帖</a> · 2026-12-19
</td>
<td width="33%" valign="top">
<a id="x-play-chess-with-silent-speech-input-66604e04"></a>
<a href="https://x.com/ashayathalye/status/2132665799538299304"><img src="assets/previews/x-play-chess-with-silent-speech-input-66604e04.gif" width="240" alt="无声语音加 Skydive 的免手操作下棋"></a><br>
<b><a href="https://x.com/ashayathalye/status/2132665799538299304">无声语音加 Skydive 的免手操作下棋</a></b><br>
作者把无声语音和 Skydive 结合，实现免手操作下棋，并问超快棋是否能成为速度基准。玩家双手合在一起时，棋盘局面仍在变化。<br>
<sub>The author combines silent speech with Skydive for hands-free chess and asks whether bullet chess could serve as a speed benchmark. The board changes while the player's hands stay…</sub><br>
<a href="https://x.com/ashayathalye">@ashayathalye</a>
<br><a href="https://x.com/ashayathalye/status/2132665799538299304">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-survive-a-creeper-blast-and-set-a-respawn-point-76ae5539"></a>
<a href="https://x.com/MrTacticalX/status/2132605060572230111"><img src="assets/previews/x-survive-a-creeper-blast-and-set-a-respawn-point-76ae5539.gif" width="240" alt="我的世界第一集：合成、坐船和被苦力怕炸"></a><br>
<b><a href="https://x.com/MrTacticalX/status/2132605060572230111">我的世界第一集：合成、坐船和被苦力怕炸</a></b><br>
作者让 Skydive 挑战通关我的世界。第一集里它快速合成、放弃追猪、摸索出怎么用船、被苦力怕炸到但活了下来；这一集没有展示通关。<br>
<sub>The author asks Skydive to beat Minecraft. In episode 1 it crafts quickly, gives up chasing a pig, figures out how to use a boat, gets blown up by a creeper and survives; the epis…</sub><br>
<a href="https://x.com/MrTacticalX">@MrTacticalX</a>
<br><a href="https://x.com/MrTacticalX/status/2132605060572230111">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-ErenAILab-flight-simulator-landing-21362046"></a>
<a href="https://x.com/ErenAILab/status/2136204691826733206"><img src="assets/previews/x-ErenAILab-flight-simulator-landing-21362046.gif" width="240" alt="先看说明，再在模拟飞行游戏里起飞并降落"></a><br>
<b><a href="https://x.com/ErenAILab/status/2136204691826733206">先看说明，再在模拟飞行游戏里起飞并降落</a></b><br>
作者在直播中把自己的模拟飞行游戏交给 Skydive。它先打开操作说明，再驾驶飞机并完成降落，作者称得分近乎完美。<br>
<sub>On a live stream, the author gave Skydive their own flight simulator game. It opened the instructions, flew the plane and landed with what the author calls a perfect score.</sub><br>
<a href="https://x.com/ErenAILab">@ErenAILab</a>
<br><a href="https://x.com/ErenAILab/status/2136204691826733206">原帖</a> · 2026-12-24
</td>
<td width="33%" valign="top">
<a id="x-skydive-at-max-speed-plays-pvp-in-old-school-runescape-712d7f96"></a>
<a href="https://x.com/bijanbowen/status/2133357867231224262"><img src="assets/previews/x-skydive-at-max-speed-plays-pvp-in-old-school-runescape-712d7f96.gif" width="240" alt="Skydive 以最快速度在 Old School RuneScape 中进行 PvP"></a><br>
<b><a href="https://x.com/bijanbowen/status/2133357867231224262">Skydive 以最快速度在 Old School RuneScape 中进行 PvP</a></b><br>
作者发布了一段视频，展示设为最快速度的 OpenAI Skydive 在 Old School RuneScape 中进行 PvP 对战。<br>
<sub>The author posts a video of OpenAI Skydive, set to max speed, playing PvP in Old School RuneScape.</sub><br>
<a href="https://x.com/bijanbowen">@bijanbowen</a>
<br><a href="https://x.com/bijanbowen/status/2133357867231224262">原帖</a> · 2026-12-17
</td>
</tr>
</table>

[全部 61 条](works/cases-games.zh-CN.md)

<a id="cases-robotics"></a>

### 热门案例：机器人与硬件

机器人、仿真与硬件相关演示。 这里先列 9 条，共 32 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-minoicai-skydive-drives-heavy-machine-21355009"></a>
<a href="https://x.com/MinoicAI/status/2135500955739177026"><img src="assets/previews/x-minoicai-skydive-drives-heavy-machine-21355009.gif" width="240" alt="Minoic 让 Skydive 直接驾驶一台工程机械"></a><br>
<b><a href="https://x.com/MinoicAI/status/2135500955739177026">Minoic 让 Skydive 直接驾驶一台工程机械</a></b><br>
Minoic Intelligence 发布的 78 秒视频。帖文称他们让 Skydive 驾驶并控制自家的一台机械。视频字幕写的是一台 5 吨液压机械。帖子没有说明具体的接入方式。<br>
<sub>Minoic Intelligence posts a 78-second video. The post text says they let Skydive drive and control one of their machines. A caption in the video calls it a 5-ton hydraulic machine…</sub><br>
<a href="https://x.com/MinoicAI">@MinoicAI</a>
<br><a href="https://x.com/MinoicAI/status/2135500955739177026">原帖</a> · 2026-12-22
</td>
<td width="33%" valign="top">
<a id="x-voice-guided-pick-and-place-f6efb117"></a>
<a href="https://x.com/joshgruenstein/status/2132690652102037679"><img src="assets/previews/x-voice-guided-pick-and-place-f6efb117.gif" width="240" alt="凭一句语音指令零样本控制机器人"></a><br>
<b><a href="https://x.com/joshgruenstein/status/2132690652102037679">凭一句语音指令零样本控制机器人</a></b><br>
Tutor Intelligence 联合创始人 Josh 说，通过临时搭的界面，Skydive 凭一句语音指令零样本控制了他们的机器人完成简单任务。视频未剪辑、原速播放，是第一次尝试。<br>
<sub>Tutor Intelligence co-founder Josh says Skydive zero-shot controlled their robots on a simple task from a voice instruction, through a quickly built interface. The video is unedit…</sub><br>
<a href="https://x.com/joshgruenstein">@joshgruenstein</a>
<br><a href="https://x.com/joshgruenstein/status/2132690652102037679">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-assemble-a-gift-box-131a798e"></a>
<a href="https://x.com/nikhilabm/status/2132725993974743377"><img src="assets/previews/x-assemble-a-gift-box-131a798e.gif" width="240" alt="零样本让机器人组装圣诞礼盒"></a><br>
<b><a href="https://x.com/nikhilabm/status/2132725993974743377">零样本让机器人组装圣诞礼盒</a></b><br>
作者提问 Skydive 能否控制机器人：它点击控件，在从未见过的机器人和界面上零样本组装了一个圣诞礼盒，途中还发现并纠正了自己的错误。<br>
<sub>The author asks whether Skydive can control a robot: it clicked through controls and assembled a Christmas box, zero-shot on a robot and interface it had not seen, and corrected i…</sub><br>
<a href="https://x.com/nikhilabm">@nikhilabm</a>
<br><a href="https://x.com/nikhilabm/status/2132725993974743377">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-arxbot-dual-arm-fruit-manipulation-afd8665d"></a>
<a href="https://x.com/ARXrobotics/status/2132931639974273124"><img src="assets/previews/x-arxbot-dual-arm-fruit-manipulation-afd8665d.gif" width="240" alt="可通过 Skydive 操控的 ARXbot 双臂仿真"></a><br>
<b><a href="https://x.com/ARXrobotics/status/2132931639974273124">可通过 Skydive 操控的 ARXbot 双臂仿真</a></b><br>
ARX 推出 ARXbot 仿真平台，任何人都可以尝试通过各大 AI 模型的 API 或 Skydive 控制机器人。片段展示双臂设置、四路相机画面和左右臂各自的控制。<br>
<sub>ARX introduces ARXbot, a simulator where anyone can try controlling a robot through major AI model APIs or through Skydive. The clip shows a dual-arm setup with four camera views…</sub><br>
<a href="https://x.com/ARXrobotics">@ARXrobotics</a>
<br><a href="https://x.com/ARXrobotics/status/2132931639974273124">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-switch-from-red-to-yellow-mid-stack-6e98fb28"></a>
<a href="https://x.com/aravindr93/status/2132662449820336511"><img src="assets/previews/x-switch-from-red-to-yellow-mid-stack-6e98fb28.gif" width="240" alt="仿真中搭积木途中把红块换成黄块"></a><br>
<b><a href="https://x.com/aravindr93/status/2132662449820336511">仿真中搭积木途中把红块换成黄块</a></b><br>
作者测试 Skydive 控制仿真机器人，称控制接近实时并且可以互动。约 1 分 17 秒，在搭五层积木塔时操作者要求改用黄色，它随之调整。大部分画面为两倍速。<br>
<sub>The author tests Skydive controlling a simulated robot, saying control is nearly real time and interactive. Around 1:17, while building a five-block tower, the operator says to us…</sub><br>
<a href="https://x.com/aravindr93">@aravindr93</a>
<br><a href="https://x.com/aravindr93/status/2132662449820336511">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-skydive-8752f8dc"></a>
<a href="https://x.com/chenreason/status/2132812898175226350"><img src="https://pbs.twimg.com/media/HZlDUQDbkAAsgmb.jpg" width="240" alt="评论 Tutor Intelligence 用 Skydive 操作机器人的演示"></a><br>
<b><a href="https://x.com/chenreason/status/2132812898175226350">评论 Tutor Intelligence 用 Skydive 操作机器人的演示</a></b><br>
中文作者讨论 Tutor Intelligence 在发布几小时后放出的演示：Skydive 看着四路摄像头画面，点击临时遥控界面上的按钮，把积木放进盒子，据称没有针对任务训练，第一次就成功。<br>
<sub>The Chinese author discusses Tutor Intelligence's demo, released hours after launch, in which Skydive watched four camera views and clicked buttons on a makeshift remote interface…</sub><br>
<a href="https://x.com/chenreason">@chenreason</a>
<br><a href="https://x.com/chenreason/status/2132812898175226350">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-draw-an-elephant-s-trunk-on-paper-7fa016ec"></a>
<a href="https://x.com/runtimesi/status/2132733325467082883"><img src="assets/previews/x-draw-an-elephant-s-trunk-on-paper-7fa016ec.gif" width="240" alt="真实机械臂用 106 秒画出象鼻"></a><br>
<b><a href="https://x.com/runtimesi/status/2132733325467082883">真实机械臂用 106 秒画出象鼻</a></b><br>
Runtime 把一条真实机械臂交给 Skydive，让它画象鼻，用时 106 秒，并与人类、GPT-6 Astra 和模仿学习做了对比。<br>
<sub>Runtime gave Skydive a real robot arm and asked it to draw an elephant's trunk, which took 106 seconds, and compares it with humans, GPT-6 Astra and imitation learning.</sub><br>
<a href="https://x.com/runtimesi">@runtimesi</a>
<br><a href="https://x.com/runtimesi/status/2132733325467082883">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-pack-the-brick-first-then-the-ball-33ec7f7c"></a>
<a href="https://x.com/DJiafei/status/2132760093397492181"><img src="assets/previews/x-pack-the-brick-first-then-the-ball-33ec7f7c.gif" width="240" alt="在仿真中按顺序放入积木和球"></a><br>
<b><a href="https://x.com/DJiafei/status/2132760093397492181">在仿真中按顺序放入积木和球</a></b><br>
作者说 Skydive 第一次让他感觉模型能足够自然地实时控制机器人。片段中任务按指定顺序放入两件物品，显示 2/2 完成。<br>
<sub>The author says Skydive gave them, for the first time, the feeling of a model controlling a robot naturally enough to pass a physical Turing test. In the clip the task completes w…</sub><br>
<a href="https://x.com/DJiafei">@DJiafei</a>
<br><a href="https://x.com/DJiafei/status/2132760093397492181">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-operating-a-robot-by-voice-through-a-simple-control-screen-8eaa2c81"></a>
<a href="https://x.com/masahirochaen/status/2133210372194914526"><img src="assets/previews/x-operating-a-robot-by-voice-through-a-simple-control-screen-8eaa2c81.gif" width="240" alt="通过简易操作界面用语音操控机器人"></a><br>
<b><a href="https://x.com/masahirochaen/status/2133210372194914526">通过简易操作界面用语音操控机器人</a></b><br>
作者把机器人的操作界面交给 Skydive，称它只凭语音指示就完成了简单作业。帖子指出，Skydive 能一边看屏幕一边每秒操作约 5 次；界面是临时搭的；没有针对机器人做额外训练；视频未剪辑、原速播放，是第一次尝试。<br>
<sub>The author gave Skydive a robot's control screen, and says it handled simple tasks from voice instructions alone. The post notes that Skydive can operate about five times a second…</sub><br>
<a href="https://x.com/masahirochaen">@masahirochaen</a>
<br><a href="https://x.com/masahirochaen/status/2133210372194914526">原帖</a> · 2026-12-16
</td>
</tr>
</table>

[全部 32 条](works/cases-robotics.zh-CN.md)

<a id="official"></a>

## 官方资源

OpenAI 自己的页面与官方帖。 这里先列 6 条，共 6 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-turn-a-paper-brownie-recipe-into-an-ingredient-list-on-scree-d1811ef2"></a>
<a href="https://x.com/OpenAI/status/2132557293476823050"><img src="assets/previews/x-turn-a-paper-brownie-recipe-into-an-ingredient-list-on-scree-d1811ef2.gif" width="240" alt="Skydive 发布视频：你开口，Skydive 去做"></a><br>
<b><a href="https://x.com/OpenAI/status/2132557293476823050">Skydive 发布视频：你开口，Skydive 去做</a></b><br>
OpenAI 发布 ChatGPT 中的 Skydive，可以用说话或打字操控电脑；当天起在 macOS 版 ChatGPT 桌面端向符合条件的 Pro 用户和 Business Premium 用户推出。<br>
<sub>OpenAI introduces Skydive in ChatGPT as a new way to use your computer by speaking or typing, rolling out in the ChatGPT desktop app for macOS to eligible Pro users and Business P…</sub><br>
<a href="https://x.com/OpenAI">@OpenAI</a>
<br><a href="https://x.com/OpenAI/status/2132557293476823050">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-openai-skydive-windows-support-21340396"></a>
<a href="https://x.com/OpenAIDevs/status/2134039628982423836"><img src="assets/previews/x-openai-skydive-windows-support-21340396.gif" width="240" alt="OpenAI 宣布 Skydive 正式支持 Windows"></a><br>
<b><a href="https://x.com/OpenAIDevs/status/2134039628982423836">OpenAI 宣布 Skydive 正式支持 Windows</a></b><br>
OpenAI Developers 官方发布视频，宣布 Skydive 电脑操控功能正式支持 Windows（由 GPT-6.3 Astra 旁白介绍）。<br>
<sub>Official OpenAI Developers announcement video introducing Skydive (computer) support on Windows, narrated by GPT-6.3 Astra.</sub><br>
<a href="https://x.com/OpenAIDevs">@OpenAIDevs</a>
<br><a href="https://x.com/OpenAIDevs/status/2134039628982423836">原帖</a> · 2026-12-18
</td>
<td width="33%" valign="top">
<a id="official-meet-skydive"></a>
<a href="https://openai.com/index/meet-skydive"><img src="https://images.ctfassets.net/kftzwdyauwt9/6y5aYY5EyCijGgcWMLBTyH/741474c664d176a852c575a1244b08ef/meet-skydive-open-graph.png?w=1600&amp;h=900&amp;fit=fill" width="240" alt="认识 Skydive（OpenAI 发布文章）"></a><br>
<b><a href="https://openai.com/index/meet-skydive">认识 Skydive（OpenAI 发布文章）</a></b><br>
OpenAI 于 2026 年 12 月 14 日发布的文章：用说话或打字操控 Mac，比 ChatGPT 原有的电脑操作快 10 倍以上，还能在屏幕上叠加图形和标注。在 macOS 版 ChatGPT 桌面端提供。<br>
<sub>OpenAI's launch post from 14 December 2026: control your Mac by speaking or typing, over 10x faster than ChatGPT's earlier computer use, with on-screen overlays and annotations. A…</sub><br>
<a href="https://openai.com">@OpenAI</a>
<br><a href="https://openai.com/index/meet-skydive">原帖</a> · 2026-12-14
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-skydive-is-the-fastest-way-for-ai-to-operate-your-computer-217e3d2b"></a>
<p><em>无静帧预览</em></p>
<b><a href="https://x.com/OpenAI/status/2132557295125139942">OpenAI：Skydive 是 AI 操作电脑最快的方式</a></b><br>
OpenAI 把这归功于 GPT-6 系列在电脑操作速度、准确性和对齐上的进步，并表示用户始终掌控：可以随时观看、引导或停止 Skydive。<br>
<sub>OpenAI credits GPT-6 family advances in computer-use speed, accuracy and alignment, and says you stay in control: you can watch, guide or stop Skydive at any time.</sub><br>
<a href="https://x.com/OpenAI">@OpenAI</a>
<br><a href="https://x.com/OpenAI/status/2132557295125139942">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-skydive-is-rolling-out-today-in-the-chatgpt-desktop-app-for--e822a527"></a>
<p><em>无静帧预览</em></p>
<b><a href="https://x.com/OpenAI/status/2132557299093017008">OpenAI 公布 Skydive 推出范围</a></b><br>
OpenAI 表示 Skydive 正在 macOS 版 ChatGPT 桌面端向欧洲经济区、英国和瑞士以外的 Pro 用户以及全球 Business Premium 用户推出，并称会尽快覆盖这些地区的 Pro 用户和 Windows。<br>
<sub>OpenAI says Skydive is rolling out in the ChatGPT desktop app for macOS to Pro users outside the EEA, UK and Switzerland and to Business Premium users everywhere, and that it is w…</sub><br>
<a href="https://x.com/OpenAI">@OpenAI</a>
<br><a href="https://x.com/OpenAI/status/2132557299093017008">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="official-skydive-holiday-promo"></a>
<p><em>无静帧预览</em></p>
<b><a href="https://help.openai.com/en/articles/20001753-skydive-holiday-promo">Skydive 假日免费活动说明（OpenAI 帮助中心）</a></b><br>
欧洲经济区、英国和瑞士以外的合资格 ChatGPT Plus 用户，以及 Business Standard 席位，可在太平洋时间 2027 年 1 月 2 日上午 10 点前，每周按默认速度免费试用最多一小时。符合条件即自动获得，无需报名。<br>
<sub>Eligible ChatGPT Plus users outside the EEA, UK and Switzerland, and Business Standard seats, can try Skydive free for up to one hour a week at Default speed until 2 January 2027,…</sub><br>
<a href="https://openai.com">@OpenAI</a>
<br><a href="https://help.openai.com/en/articles/20001753-skydive-holiday-promo">原帖</a> · 2026-12-20
</td>
</tr>
</table>

[全部 6 条](works/official.zh-CN.md)

<a id="getting-started"></a>

### 入门与设置

开通、权限与第一次使用。 这里先列 6 条，共 7 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-to-use-skydive-for-the-first-time-make-sure-your-chatgpt-des-66ab77b7"></a>
<a href="https://x.com/OpenAI/status/2132557296790298748"><img src="https://pbs.twimg.com/media/HZhXhhobcAA5G41.jpg" width="240" alt="OpenAI：第一次如何启动 Skydive"></a><br>
<b><a href="https://x.com/OpenAI/status/2132557296790298748">OpenAI：第一次如何启动 Skydive</a></b><br>
OpenAI 说明先更新 ChatGPT 桌面端，再点击左下角头像旁边的新图标。可以用文字或语音给 Skydive 下指令，它在你说话时就能开始工作。<br>
<sub>OpenAI says to update the ChatGPT desktop app, then click the new icon in the bottom-left corner next to your profile. You can instruct Skydive by text or voice, and it can start…</sub><br>
<a href="https://x.com/OpenAI">@OpenAI</a>
<br><a href="https://x.com/OpenAI/status/2132557296790298748">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-testingcatalog-skydive-windows-plus-trial-21340641"></a>
<a href="https://x.com/testingcatalog/status/2134064155552543185"><img src="assets/previews/x-testingcatalog-skydive-windows-plus-trial-21340641.gif" width="240" alt="Skydive 登陆 Windows，Plus 与 Business Standard 用户限时免费体验每周 60 分钟"></a><br>
<b><a href="https://x.com/testingcatalog/status/2134064155552543185">Skydive 登陆 Windows，Plus 与 Business Standard 用户限时免费体验每周 60 分钟</a></b><br>
整理 Skydive 登陆 Windows 版 ChatGPT 桌面端及限时试用规则：2027 年 1 月 2 日前，Windows 与 Mac 端的 Plus 及 Business Standard 用户可每周免费使用最多 60 分钟（不含欧洲经济区、英国与瑞士的 Plus 用户）。<br>
<sub>Rollout summary covering Skydive arriving in the ChatGPT desktop app for Windows and the limited-time trial giving Plus and Business Standard users on Windows and Mac up to 60 min…</sub><br>
<a href="https://x.com/testingcatalog">@testingcatalog</a>
<br><a href="https://x.com/testingcatalog/status/2134064155552543185">原帖</a> · 2026-12-18
</td>
<td width="33%" valign="top">
<a id="x-djatolia56243-voice-agent-safety-checklist-21385705"></a>
<a href="https://x.com/DJatolia56243/status/2138570589271101908"><img src="https://pbs.twimg.com/media/Ha26nM3bgAAbzmj.jpg" width="240" alt="把电脑交给语音智能体之前，先核对这几项安全问题"></a><br>
<b><a href="https://x.com/DJatolia56243/status/2138570589271101908">把电脑交给语音智能体之前，先核对这几项安全问题</a></b><br>
帖子赶在 1 月 2 日免费体验结束前，提醒先看能否立刻停下、高风险操作前是否确认、能否先预览计划，以及屏幕数据去向。文中写 Skydive 和 Freefall 都是连按两次 Esc 停止，并建议先在最常用的应用上做小任务。配图对比官方 Skydive 和开源替代品。<br>
<sub>Ahead of the free trial ending on January 2, the post asks whether the tool stops immediately, asks before risky actions, can preview a plan, and where screen data goes. It names…</sub><br>
<a href="https://x.com/DJatolia56243">@DJatolia56243</a>
<br><a href="https://x.com/DJatolia56243/status/2138570589271101908">原帖</a> · 2026-12-31
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-yooojj8cm-free-trial-eligibility-table-21384328"></a>
<a href="https://x.com/YoooJJ8cm/status/2138432896331624695"><img src="https://pbs.twimg.com/media/Ha09VgGbsAAPiX3.jpg" width="240" alt="中文对照表：谁能用 Skydive 每周 1 小时免费体验"></a><br>
<b><a href="https://x.com/YoooJJ8cm/status/2138432896331624695">中文对照表：谁能用 Skydive 每周 1 小时免费体验</a></b><br>
作者称对照表核过 OpenAI 帮助页。表上写：欧洲经济区、英国、瑞士以外的 Plus；已开放地区的 Business Standard 席位；免费账号没有这项；Mac 需 macOS 26 或更高。帖子把结束时间写成北京时间 2027 年 1 月 3 日 02:00。<br>
<sub>The author says the chart was checked against OpenAI's help page. It lists Plus outside the EEA, UK and Switzerland, Business Standard seats in opened regions, no free accounts, a…</sub><br>
<a href="https://x.com/YoooJJ8cm">@YoooJJ8cm</a>
<br><a href="https://x.com/YoooJJ8cm/status/2138432896331624695">原帖</a> · 2026-12-31
</td>
<td width="33%" valign="top">
<a id="official-learn-skydive"></a>
<a href="https://learn.chatgpt.com/docs/features/skydive"><img src="https://learn.chatgpt.com/og/docs/features/skydive.png" width="240" alt="ChatGPT Learn 上的 Skydive 文档"></a><br>
<b><a href="https://learn.chatgpt.com/docs/features/skydive">ChatGPT Learn 上的 Skydive 文档</a></b><br>
产品文档，介绍使用条件、所需权限（屏幕录制、控制电脑、麦克风）、首次使用步骤、语音模式，以及如何打断或引导 Skydive。需要 macOS 26 或更高版本。<br>
<sub>Product docs covering access rules, required permissions (screen recording, control, microphone), the first-run steps, voice mode, and interrupting or steering Skydive. Requires m…</sub><br>
<a href="https://openai.com">@OpenAI</a>
<br><a href="https://learn.chatgpt.com/docs/features/skydive">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-polarvibing-permission-app-path-21366518"></a>
<a href="https://x.com/polarvibing/status/2136651863546310977"><img src="https://pbs.twimg.com/media/HabpR95bEAAfvjL.jpg" width="240" alt="在 macOS 权限设置里手动添加 Skydive"></a><br>
<b><a href="https://x.com/polarvibing/status/2136651863546310977">在 macOS 权限设置里手动添加 Skydive</a></b><br>
Skydive 藏在 ChatGPT.app 的 Contents/Resources 里。按 Command + Shift + G，粘贴帖子里的完整路径，选中后点“添加”。<br>
<sub>Skydive sits inside ChatGPT.app, under Contents/Resources. Press Command + Shift + G, paste the full path from the post, select the app and add it.</sub><br>
<a href="https://x.com/polarvibing">@polarvibing</a>
<br><a href="https://x.com/polarvibing/status/2136651863546310977">原帖</a> · 2026-12-26
</td>
</tr>
</table>

[全部 7 条](works/getting-started.zh-CN.md)

<a id="tutorials"></a>

## 教程与指南

教程与上手指南。 这里先列 9 条，共 30 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-talk-to-a-mac-from-an-iphone-b0f246dd"></a>
<a href="https://x.com/rileybrown/status/2132711970751082558"><img src="assets/previews/x-talk-to-a-mac-from-an-iphone-b0f246dd.gif" width="240" alt="用 iPhone 远程指挥 Mac 上的 Skydive"></a><br>
<b><a href="https://x.com/rileybrown/status/2132711970751082558">用 iPhone 远程指挥 Mac 上的 Skydive</a></b><br>
Riley Brown 用 Screens 5 查看 Mac 画面，用 Tailscale 连接设备，再用一个叫 Mac Mic 的 iOS 应用把语音传到电脑，从而在手机上对 Skydive 说话并实时观看它操作。<br>
<sub>Riley Brown uses Screens 5 to see the Mac, Tailscale to connect the devices, and an iOS app called Mac Mic that streams voice to the computer, so he can talk to Skydive from the p…</sub><br>
<a href="https://x.com/rileybrown">@rileybrown</a>
<br><a href="https://x.com/rileybrown/status/2132711970751082558">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-chatgpt-skydive-mac-10-pro-business-pro-100-e2edf11c"></a>
<a href="https://x.com/dotey/status/2132572492434682273"><img src="assets/previews/x-chatgpt-skydive-mac-10-pro-business-pro-100-e2edf11c.gif" width="240" alt="解读：Skydive 是什么、谁能用、额度怎么扣"></a><br>
<b><a href="https://x.com/dotey/status/2132572492434682273">解读：Skydive 是什么、谁能用、额度怎么扣</a></b><br>
中文解读，介绍 Skydive 的工作方式、可用范围（仅 Mac；欧洲经济区、英国和瑞士以外的 Pro 用户，以及 Business Premium；Plus 不可用），以及它与 Codex 等功能共用每周额度，100 美元 Pro 档大约能用 5 小时。<br>
<sub>A Chinese-language explainer covering how Skydive works, availability (Mac only; Pro outside the EEA, UK and Switzerland, and Business Premium; not Plus), and that it shares a wee…</sub><br>
<a href="https://x.com/dotey">@dotey</a>
<br><a href="https://x.com/dotey/status/2132572492434682273">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-find-a-meal-under-300-and-check-the-total-50bc4ea4"></a>
<a href="https://x.com/arsh_goyal/status/2132847106742460514"><img src="assets/previews/x-find-a-meal-under-300-and-check-the-total-50bc4ea4.gif" width="240" alt="演示讲解：用语音（包括印地语）完成多项任务，并同时跑四个任务"></a><br>
<b><a href="https://x.com/arsh_goyal/status/2132847106742460514">演示讲解：用语音（包括印地语）完成多项任务，并同时跑四个任务</a></b><br>
作者让 Skydive 用语音（包括印地语）完成建网站、设计缩略图、配置 VS Code、运营新 X 账号、订火车票和点外卖等任务，并称它同时执行了四个任务。帖子附有章节时间点，包括在 Codex 中启动 Skydive 的位置和目前谁能使用。<br>
<sub>The author gave Skydive tasks such as building websites, designing thumbnails, setting up VS Code, running a new X account, booking trains and ordering food, by voice and in Hindi…</sub><br>
<a href="https://x.com/arsh_goyal">@arsh_goyal</a>
<br><a href="https://x.com/arsh_goyal/status/2132847106742460514">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-rohit4verse-iphone-how-it-works-21357603"></a>
<a href="https://x.com/rohit4verse/status/2135760370077929628"><img src="assets/previews/x-rohit4verse-iphone-how-it-works-21357603.gif" width="240" alt="在 iPhone 上跑 Skydive：开源方案的原理拆解"></a><br>
<b><a href="https://x.com/rohit4verse/status/2135760370077929628">在 iPhone 上跑 Skydive：开源方案的原理拆解</a></b><br>
帖子演示了用语音叫车、查航班和剪视频，并解释本地 VPN 回环、实时会话和直接启动应用的原理。<br>
<sub>The thread demos a cab search, a flight search and a video edit by voice, then explains the local VPN loopback, the realtime session and direct app launches.</sub><br>
<a href="https://x.com/rohit4verse">@rohit4verse</a>
<br><a href="https://x.com/rohit4verse/status/2135760370077929628">原帖</a> · 2026-12-23
</td>
<td width="33%" valign="top">
<a id="x-0xsachi-video-editing-for-beginners-21361095"></a>
<a href="https://x.com/0xsachi/status/2136109519600312721"><img src="assets/previews/x-0xsachi-video-editing-for-beginners-21361095.gif" width="240" alt="零剪辑经验，用 Skydive 剪视频"></a><br>
<b><a href="https://x.com/0xsachi/status/2136109519600312721">零剪辑经验，用 Skydive 剪视频</a></b><br>
一段不到五分钟的讲解，面向完全没有剪辑经验的人。<br>
<sub>A walkthrough of just under five minutes aimed at people with no editing experience.</sub><br>
<a href="https://x.com/0xsachi">@0xsachi</a>
<br><a href="https://x.com/0xsachi/status/2136109519600312721">原帖</a> · 2026-12-24
</td>
<td width="33%" valign="top">
<a id="x-make-a-six-page-guide-to-the-tool-itself-b2152f67"></a>
<a href="https://x.com/ario/status/2132622350202122562"><img src="assets/previews/x-make-a-six-page-guide-to-the-tool-itself-b2152f67.gif" width="240" alt="免手操作制作一份六页的 Skydive 指南"></a><br>
<b><a href="https://x.com/ario/status/2132622350202122562">免手操作制作一份六页的 Skydive 指南</a></b><br>
作者向 Skydive 询问它如何工作、如何使用，然后在多显示器环境下免手操作制作了一份指南和这条帖子，并认为它在无障碍方面潜力很大。<br>
<sub>The author asked Skydive how it works and how to use it, then made a guide and the post hands-free across a multi-monitor setup, and sees big accessibility benefits.</sub><br>
<a href="https://x.com/ario">@ario</a>
<br><a href="https://x.com/ario/status/2132622350202122562">原帖</a> · 2026-12-14
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-yangqing_66-ten-uses-reviewed-21356337"></a>
<a href="https://x.com/yangqing_66/status/2135633746221219979"><img src="https://pbs.twimg.com/media/HaNKsS7aIAAIxAO.jpg" width="240" alt="从 100 多条帖子里挑出 10 个 Skydive 用法，并逐条提醒边界"></a><br>
<b><a href="https://x.com/yangqing_66/status/2135633746221219979">从 100 多条帖子里挑出 10 个 Skydive 用法，并逐条提醒边界</a></b><br>
一篇 X 长文，涵盖调研、视频、Blender 和机械臂等用法。作者说明效果以原帖自述为准，没有独立测量。<br>
<sub>An X article spanning research, video, Blender and robot arms. The author states that results rely on the original posters' accounts and were not independently measured.</sub><br>
<a href="https://x.com/yangqing_66">@yangqing_66</a>
<br><a href="https://x.com/yangqing_66/status/2135633746221219979">原帖</a> · 2026-12-23
</td>
<td width="33%" valign="top">
<a id="guide-flavio-skydive-mac"></a>
<a href="https://flaviocopes.com/skydive"><img src="https://images.flaviocopes.com/skydive/og.jpg" width="240" alt="指南：如何用 ChatGPT Skydive 操控 Mac"></a><br>
<b><a href="https://flaviocopes.com/skydive">指南：如何用 ChatGPT Skydive 操控 Mac</a></b><br>
Flavio Copes 介绍如何启用 Skydive 并授予 macOS 权限，让它指出在“预览”中修改图片宽度的位置，再让它调整图片大小，以及如何停止它或关闭麦克风。他说明自己当时还没用过 Skydive，是按 OpenAI 的设置指南来写的，并列出了各套餐的每周使用额度。<br>
<sub>Flavio Copes walks through enabling Skydive and its macOS permissions, asking it to show where to change an image's width in Preview, having it resize the image, and stopping it o…</sub><br>
<a href="https://flaviocopes.com">@Flavio Copes</a>
<br><a href="https://flaviocopes.com/skydive">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="tutorial-dotai-hk-skydive-mac-6-cases"></a>
<a href="https://dotai.hk/blog/2026-chatgpt-skydive-mac-guide-update-blog-xiao"><img src="https://framerusercontent.com/images/l36tt1IrW7J6tTWPXHYkRTWJNI.png?width=1672&amp;height=941" width="240" alt="ChatGPT Skydive 语音操作 Mac 六组实用案例实测与上手攻略"></a><br>
<b><a href="https://dotai.hk/blog/2026-chatgpt-skydive-mac-guide-update-blog-xiao">ChatGPT Skydive 语音操作 Mac 六组实用案例实测与上手攻略</a></b><br>
繁体中文教程，梳理六组 Mac 实用流程，包括把 X 帖文整理进 Google 文件、Illustrator 改稿，以及在屏幕上画箭头指引。文章写于 12 月 15 日，当时称 Windows 版仍在开发。<br>
<sub>Traditional Chinese guide walking through six Mac workflows with ChatGPT Skydive, including sorting X posts into a Google Doc, iterative Illustrator drafts, and on-screen arrows.…</sub><br>
<a href="https://dotai.hk">@dotai.hk</a>
<br><a href="https://dotai.hk/blog/2026-chatgpt-skydive-mac-guide-update-blog-xiao">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 30 条](works/tutorials.zh-CN.md)

<a id="prompts"></a>

## 提示词与语音指令

公开的提示词或语音指令。 这里先列 9 条，共 33 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-konemuted-xqc-paint-3d-chessboard-21344360"></a>
<a href="https://x.com/konemuted/status/2134436017944002766"><img src="assets/previews/x-konemuted-xqc-paint-3d-chessboard-21344360.gif" width="240" alt="Windows 实测：让 Skydive 在画图里手绘 3D 国际象棋并给棋子加上笑脸"></a><br>
<b><a href="https://x.com/konemuted/status/2134436017944002766">Windows 实测：让 Skydive 在画图里手绘 3D 国际象棋并给棋子加上笑脸</a></b><br>
主播 xQc 在 Windows 直播测试 Skydive 的热门片段：让它在系统画图中绘制 3D 国际象棋棋盘，追加提示让棋子「更有生命力」后，Skydive 直接给棋子画上了笑脸。<br>
<sub>Livestream clip of xQc asking Skydive on Windows to draw a 3D chessboard in Microsoft Paint and then make the pieces 'more alive', prompting Skydive to draw smiley faces onto the…</sub><br>
<a href="https://x.com/konemuted">@konemuted</a>
<br><a href="https://x.com/konemuted/status/2134436017944002766">原帖</a> · 2026-12-19
<details><summary>提示词</summary><p>Create a 3D chessboard using Paint; make the pieces more alive</p></details>
</td>
<td width="33%" valign="top">
<a id="x-argona0x-codex-astra-skydive-jarvis-prompt-21347480"></a>
<a href="https://x.com/Argona0x/status/2134748018255466904"><img src="assets/previews/x-argona0x-codex-astra-skydive-jarvis-prompt-21347480.gif" width="240" alt="“大脑 + 双手”配置提示词：将 Codex（GPT-6.3 Astra）接入 Skydive 并加装确认护栏"></a><br>
<b><a href="https://x.com/Argona0x/status/2134748018255466904">“大脑 + 双手”配置提示词：将 Codex（GPT-6.3 Astra）接入 Skydive 并加装确认护栏</a></b><br>
可直接粘贴到 Codex 的配置提示词与架构方案：用 GPT-6.3 Astra 持久模式当大脑、skydive-cli/MCP 调 Skydive 当双手，并在 AGENTS.md 中写入三级检查点与发送/付款/删除前的人工确认门禁。<br>
<sub>Copy-paste Codex setup prompt and architecture connecting GPT-6.3 Astra (persistent mode) to OpenAI Skydive via skydive-cli or MCP, adding a Brain-to-Hands routing policy, three v…</sub><br>
<a href="https://x.com/Argona0x">@Argona0x</a>
<br><a href="https://x.com/Argona0x/status/2134748018255466904">原帖</a> · 2026-12-20
<details><summary>提示词</summary><p>Wire my Codex workspace so GPT-6.3 Astra can call OpenAI Skydive directly as a real Jarvis loop:<br>1. Detect my OS and install the right screen bridge:<br>&gt; On macOS with official Skydive: install Wangnov/skydive-cli (brew install wangnov/tap/skydive-cli) and run its Codex skill installer (https://install-skill.sh codex)<br>&gt; On Windows, Linux, or for cursor-free background mode: wire freefall mcp in ~/.codex/config.toml or run deskdive connect codex<br>2. Add a Brain -&gt; Hands routing policy to AGENTS.md:<br>&gt; Keep research, file parsing, code, and multi-step planning inside GPT-6.3 Astra with a time-based constraint per stage<br>&gt; Dispatch visual and no-API apps (Excel, Figma, Premiere, browsers, mirrored iPhone) to Skydive via skydive frame &lt;bundle_id&gt; &quot;&lt;step&gt;&quot; or MCP<br>&gt; Never send vague goals to Skydive: pass one verified checklist with exact field labels and stop rules first<br>3. Lock three automatic Astra checkpoints:<br>&gt; Verify the numbered plan before the first Skydive call<br>&gt; Escalate back to Astra automatically if the same UI action fails twice<br>&gt; Inspect the returned window screenshot with Astra before marking any task complete<br>4. Enforce a hard human Confirm gate:<br>&gt; Pause immediately before Send, Pay, Post, Submit, or Delete and wait for my explicit yes<br>Show every install command and AGENTS.md / config diff first. Do not run installs or touch any live app until confirmed</p></details>
</td>
<td width="33%" valign="top">
<a id="x-ai_jasonyu-wechat-contact-tagging-21353928"></a>
<a href="https://x.com/AI_Jasonyu/status/2135392890293547098"><img src="https://pbs.twimg.com/media/HaJuhRiXkAAzb0P.png" width="240" alt="借助 iPhone 镜像，用 Skydive 批量给微信好友打标签"></a><br>
<b><a href="https://x.com/AI_Jasonyu/status/2135392890293547098">借助 iPhone 镜像，用 Skydive 批量给微信好友打标签</a></b><br>
先让 Agent 根据本地聊天记录给好友分组，再由 Skydive 在手机微信里批量打标签。作者提醒，直接自动化操作微信可能被强退，甚至有封号风险。<br>
<sub>An agent first groups contacts from local chat records, then Skydive applies the tags in the phone app. The author notes that automating WeChat directly can force a logout or risk…</sub><br>
<a href="https://x.com/AI_Jasonyu">@AI_Jasonyu</a>
<br><a href="https://x.com/AI_Jasonyu/status/2135392890293547098">原帖</a> · 2026-12-22
<details><summary>提示词</summary><p>请根据我本地的20261222-微信打标签清单-按标签分组这个来对微信好友进行批量标签</p></details>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-seeedstudio-sensecraft-real-robot-arm-fruit-21350124"></a>
<a href="https://x.com/seeedstudio/status/2135012427896910042"><img src="assets/previews/x-seeedstudio-sensecraft-real-robot-arm-fruit-21350124.gif" width="240" alt="Skydive 通过 SenseCraft Robotics 远程操控真实机械臂放水果"></a><br>
<b><a href="https://x.com/seeedstudio/status/2135012427896910042">Skydive 通过 SenseCraft Robotics 远程操控真实机械臂放水果</a></b><br>
Seeed Studio 让 Skydive 通过自家网页遥操作平台控制真实机械臂，用一句提示把红色水果放进黄色篮子。帖子附有在线演示和 Wiki。<br>
<sub>Seeed Studio has Skydive drive a real robotic arm through its web-based teleoperation platform to place a red fruit in a yellow basket from one prompt. The post links a live demo…</sub><br>
<a href="https://x.com/seeedstudio">@seeedstudio</a>
<br><a href="https://x.com/seeedstudio/status/2135012427896910042">原帖</a> · 2026-12-21
<details><summary>提示词</summary><p>Put the red fruit in the yellow basket.</p></details>
</td>
<td width="33%" valign="top">
<a id="x-Mahaximus_-grok-bot-setup-prompt-21368508"></a>
<a href="https://x.com/Mahaximus_/status/2136850861078749542"><img src="assets/previews/x-Mahaximus_-grok-bot-setup-prompt-21368508.gif" width="240" alt="让 Grok Bot 配合 Skydive 的设置提示词"></a><br>
<b><a href="https://x.com/Mahaximus_/status/2136850861078749542">让 Grok Bot 配合 Skydive 的设置提示词</a></b><br>
一段给 Grok Bot 的长提示词：每天生成可以直接念给 Skydive 的单句任务清单，并写明密码、付款、删除和发送的安全规则。<br>
<sub>A long prompt for Grok Bot that produces a daily list of one-sentence tasks to say to Skydive, with safety rules on passwords, payments, deletion and sending.</sub><br>
<a href="https://x.com/Mahaximus_">@Mahaximus_</a>
<br><a href="https://x.com/Mahaximus_/status/2136850861078749542">原帖</a> · 2026-12-26
<details><summary>提示词</summary><p>Build my Grok Bot + Skydive setup<br><br>Inspect what already exists before changing anything. Keep my current bots, routines and files. Ask only for what actually blocks the next step.<br><br>My setup<br>What I do: [your work]<br>Apps I use: [e.g. Slack, Gmail, Notion, Drive]<br>When I talk to Skydive: [e.g. weekday mornings]<br><br>1. Get Skydive ready<br>Ask me if I have Skydive. If not, look up the current official requirements and tell me in 3 short lines what I need and how to turn it on. Until I have it, write every task as click-by-click steps I can do myself.<br><br>2. Know what needs doing<br>Look at my bots, routines and connected apps once, and find everything that needs hands on my screen: apps to connect, permissions to set, settings to fix, files to move, context a bot is missing. After that, only check what changed since the last list.<br><br>3. Write my Skydive list<br>Every [weekday at 9am], send me up to [5] tasks, each written as one sentence I can say out loud to Skydive. Example: &quot;Open Grok Bot settings and connect Slack with read-only access.&quot;<br><br>4. Make every line clear<br>Each task names the exact app, the exact place and the exact result. One task per line, no jargon, nothing I have to figure out.<br><br>5. Set up new bots<br>When I want a new bot, give me the Skydive lines that gather its context: which local files, notes and exports to pull in and where to put them, so it starts with everything it needs.<br><br>6. Move work between apps<br>When a task needs info from another app, write the Skydive line that pulls it across, so I never copy and paste by hand.<br><br>7. Build and launch<br>When I want a website or app, plan it with me, build the files yourself, then give me the Skydive lines to open it, test it and publish it with the host I pick. I approve every sign-up and payment myself.<br><br>8. Check the work<br>When I say a Skydive task is done, check that it actually worked: the app is connected, the file is there, the site is live, the bot has the context. Tell me in one line.<br><br>9. Keep it safe<br>Never put passwords, payments, deleting, or sending messages on the list. New permissions start read-only. If a task needs more access, tell me why first.<br><br>10. Keep it light<br>Skip the list on days with nothing to do. Never repeat a task that's already done.<br><br>Start: look at my setup now and send me today's first Skydive list.</p></details>
</td>
<td width="33%" valign="top">
<a id="x-custom-instructions-for-a-blind-user-live-speech"></a>
<a href="https://x.com/laska2005/status/2132772063903440946"><img src="assets/previews/x-custom-instructions-for-a-blind-user-live-speech.gif" width="240" alt="为视障用户设置自定义指令，让 Skydive 通过实时语音回话"></a><br>
<b><a href="https://x.com/laska2005/status/2132772063903440946">为视障用户设置自定义指令，让 Skydive 通过实时语音回话</a></b><br>
作者分享为一位视障导师做的设置：打开 macOS 实时语音，再把一段自定义指令粘贴到 Skydive 设置中，让它通过实时语音的“键入以讲话”输入框朗读回复。指令原文附在下方。<br>
<sub>The author shares a setup for a blind mentor: turn on macOS Live Speech, then paste a custom instruction into Skydive settings so it replies aloud through the Live Speech “Type to…</sub><br>
<a href="https://x.com/laska2005">@laska2005</a>
<br><a href="https://x.com/laska2005/status/2132772063903440946">原帖</a> · 2026-12-15
<details><summary>提示词</summary><p>Custom instruction shared by @laska2005 in the post image (original English):<br>I am blind. Whenever you need to communicate with me, click the macOS Live Speech “Type to Speak” field, type your response and press Return to speak it aloud.<br><br>Always verbally communicate what you are doing, what you discovered, when you need clarification and when you have completed a task. Keep responses short and conversational. Never rely solely on visual indicators. Ask for verbal confirmation before performing irreversible actions.</p></details>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-dashiaixz-custom-instruction-avoid-wechat-21355736"></a>
<a href="https://x.com/dashiAIxz/status/2135573611121647733"><img src="https://pbs.twimg.com/media/HaMUbMtaIAA1Y-W.jpg" width="240" alt="自定义指令：禁止 Skydive 操作电脑版微信"></a><br>
<b><a href="https://x.com/dashiAIxz/status/2135573611121647733">自定义指令：禁止 Skydive 操作电脑版微信</a></b><br>
作者称 Skydive 执行任务时常去翻微信，导致微信被强退三次，于是加了这条规则。提示词转录自帖中截图。<br>
<sub>The author says Skydive kept opening WeChat during tasks and got it force-closed three times, so they added this rule. The prompt is transcribed from the screenshot.</sub><br>
<a href="https://x.com/dashiAIxz">@dashiAIxz</a>
<br><a href="https://x.com/dashiAIxz/status/2135573611121647733">原帖</a> · 2026-12-23
<details><summary>提示词</summary><p>不要操控电脑版微信，否则会有封号风险。在 iPhone 镜像中操纵微信是可以的。</p></details>
</td>
<td width="33%" valign="top">
<a id="x-libukai-workbuddy-model-comparison-21360600"></a>
<a href="https://x.com/libukai/status/2136060032181813356"><img src="assets/previews/x-libukai-workbuddy-model-comparison-21360600.gif" width="240" alt="让 Skydive 在 WorkBuddy 里逐个评测国产模型"></a><br>
<b><a href="https://x.com/libukai/status/2136060032181813356">让 Skydive 在 WorkBuddy 里逐个评测国产模型</a></b><br>
Skydive 在 WorkBuddy 里为每个模型新开任务，用同一句提示词测试。作者认为 DeepSeek V4.1 Flash 提升最明显，更贵的 Pro 系列反而不理想。<br>
<sub>Skydive opened a new WorkBuddy task per model with the same prompt. The author liked DeepSeek V4.1 Flash best and found the pricier Pro models disappointing.</sub><br>
<a href="https://x.com/libukai">@libukai</a>
<br><a href="https://x.com/libukai/status/2136060032181813356">原帖</a> · 2026-12-24
<details><summary>提示词</summary><p>请帮我做一个小熊骑自行车的动态 SVG。</p></details>
</td>
<td width="33%" valign="top">
<a id="x-MLandergan-tello-drone-goose-21366076"></a>
<a href="https://x.com/MLandergan/status/2136607617116262645"><img src="assets/previews/x-MLandergan-tello-drone-goose-21366076.gif" width="240" alt="操控 Tello 无人机找到“傻鹅”并拍照"></a><br>
<b><a href="https://x.com/MLandergan/status/2136607617116262645">操控 Tello 无人机找到“傻鹅”并拍照</a></b><br>
作者把无人机控制做成本地网页。Skydive 起飞、找到目标、拍照再飞回降落，视频为 1 倍速。<br>
<sub>The author exposed the drone's controls through a localhost page. Skydive took off, found the target, took the photo and flew back to land, shown at 1× speed.</sub><br>
<a href="https://x.com/MLandergan">@MLandergan</a>
<br><a href="https://x.com/MLandergan/status/2136607617116262645">原帖</a> · 2026-12-25
<details><summary>提示词</summary><p>find the silly goose, get close, and take a photo</p></details>
</td>
</tr>
</table>

[全部 33 条](works/prompts.zh-CN.md)

<a id="failures-limits"></a>

### 失败案例与限制

失败案例、额度与能力边界。 这里先列 9 条，共 62 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-try-booking-a-train-from-madrid-to-seville-dc4aabc4"></a>
<a href="https://x.com/DotCSV/status/2132616647961985437"><img src="assets/previews/x-try-booking-a-train-from-madrid-to-seville-dc4aabc4.gif" width="240" alt="在西班牙铁路 Renfe 网站订票，网站报服务错误"></a><br>
<b><a href="https://x.com/DotCSV/status/2132616647961985437">在西班牙铁路 Renfe 网站订票，网站报服务错误</a></b><br>
西班牙博主 DotCSV 让 Skydive 在 Renfe 铁路网站订票。路线和日期填好后，网站提示服务不可用，随后错误页上出现一个玩笑式的比分牌。片段中没有出票。<br>
<sub>The Spanish creator DotCSV tried Skydive on the Renfe rail site. The route and date were filled in, then Renfe showed a service error, and a joke scoreboard appeared over the erro…</sub><br>
<a href="https://x.com/DotCSV">@DotCSV</a>
<br><a href="https://x.com/DotCSV/status/2132616647961985437">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-iannzits-epic-warning-fortnite-agents-21354010"></a>
<a href="https://x.com/iannzits/status/2135401057261851117"><img src="assets/previews/x-iannzits-epic-warning-fortnite-agents-21354010.gif" width="240" alt="Epic 警告：在《堡垒之夜》公开岛屿使用 Skydive 等智能体可能被封号"></a><br>
<b><a href="https://x.com/iannzits/status/2135401057261851117">Epic 警告：在《堡垒之夜》公开岛屿使用 Skydive 等智能体可能被封号</a></b><br>
帖子引用 Epic 声明：智能体可用于测试自己未发布的岛屿，但在已发布岛屿中对战真人玩家，可能被停用或封号。<br>
<sub>The post quotes Epic's statement: agents can help test your own unpublished islands, but using them against real players on published ones may bring suspension or a ban.</sub><br>
<a href="https://x.com/iannzits">@iannzits</a>
<br><a href="https://x.com/iannzits/status/2135401057261851117">原帖</a> · 2026-12-22
</td>
<td width="33%" valign="top">
<a id="x-build-a-beat-without-touching-the-piano-roll-13c4412c"></a>
<a href="https://x.com/jadenarthurgray/status/2132615112842436676"><img src="assets/previews/x-build-a-beat-without-touching-the-piano-roll-13c4412c.gif" width="240" alt="用语音在 FL Studio 做节拍，比亲手操作慢"></a><br>
<b><a href="https://x.com/jadenarthurgray/status/2132615112842436676">用语音在 FL Studio 做节拍，比亲手操作慢</a></b><br>
这位音乐人只用语音在 FL Studio 做节拍，但觉得自己动手更快，部分原因是许多靠手感和耳朵记住的操作一时叫不出名字。他认为它有潜力作为学习工具或一起碰撞想法的伙伴。<br>
<sub>The musician made a beat in FL Studio using only voice, but found it quicker to do it themselves, partly because many actions they know by muscle and ear memory were hard to name.…</sub><br>
<a href="https://x.com/jadenarthurgray">@jadenarthurgray</a>
<br><a href="https://x.com/jadenarthurgray/status/2132615112842436676">原帖</a> · 2026-12-14
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-draft-a-message-to-someone-else-s-live-skydive-session-141aa3f5"></a>
<a href="https://x.com/argofowl/status/2132587383703117961"><img src="assets/previews/x-draft-a-message-to-someone-else-s-live-skydive-session-141aa3f5.gif" width="240" alt="演示很快，但用了约 19 分钟就消耗约 7% 的每周额度"></a><br>
<b><a href="https://x.com/argofowl/status/2132587383703117961">演示很快，但用了约 19 分钟就消耗约 7% 的每周额度</a></b><br>
作者分享 Skydive 速度的小演示，从 X 转到一个 YouTube 直播，但表示在 200 美元档套餐上用了约 19 分钟，就消耗了约 7% 的每周用量。<br>
<sub>The author shares a short demo of Skydive's speed, moving from X to a YouTube live stream, but says about 19 minutes of use consumed about 7% of the weekly usage on their $200 pla…</sub><br>
<a href="https://x.com/argofowl">@argofowl</a>
<br><a href="https://x.com/argofowl/status/2132587383703117961">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-babyfolio-windows-skydive-usage-limit-21386486"></a>
<a href="https://x.com/babyfolio/status/2138648621923053896"><img src="https://pbs.twimg.com/media/Ha3z8eRXsAAf3jD.jpg" width="240" alt="Windows 用户称 Skydive 很好用，但每周额度很快用完"></a><br>
<b><a href="https://x.com/babyfolio/status/2138648621923053896">Windows 用户称 Skydive 很好用，但每周额度很快用完</a></b><br>
作者称自己在 Windows 上停不下来用 Skydive，真正拦住他的是用量上限。他写道，如果每个任务少用一半 token，他会用得比两倍还多，并丢掉鼠标键盘，称之为杰文斯悖论。帖子把 Windows 上线写成 12 月 14 日；OpenAI 的 Windows 推出晚于 Mac 首发。<br>
<sub>The author says he cannot stop using Skydive on Windows, and that the usage limit is what stops him. He writes that if each task used half as many tokens, he would use it more tha…</sub><br>
<a href="https://x.com/babyfolio">@babyfolio</a>
<br><a href="https://x.com/babyfolio/status/2138648621923053896">原帖</a> · 2026-12-31
</td>
<td width="33%" valign="top">
<a id="x-singulantchain-stop-not-permission-boundary-21344820"></a>
<a href="https://x.com/SingulantChain/status/2134482040162779350"><img src="https://pbs.twimg.com/media/HZ8z9trXsAABCk9.jpg" width="240" alt="安全边界反思：“随时可停止”并不等于桌面 Agent 的权限隔离"></a><br>
<b><a href="https://x.com/SingulantChain/status/2134482040162779350">安全边界反思：“随时可停止”并不等于桌面 Agent 的权限隔离</a></b><br>
针对 Skydive 登陆 Windows 的安全评论：桌面级 Agent 默认继承所有已登录应用的会话权限，仅靠人工肉眼盯屏与“随时停止”并不能替代真正的权限边界。<br>
<sub>Security analysis pointing out that as Skydive rolls out to Windows for Plus and Business Standard users, a live desktop agent inherits every logged-in app session and human super…</sub><br>
<a href="https://x.com/SingulantChain">@SingulantChain</a>
<br><a href="https://x.com/SingulantChain/status/2134482040162779350">原帖</a> · 2026-12-20
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-flag-50-weekly-usage-during-a-website-migration-646b50f1"></a>
<a href="https://x.com/taromatsumura/status/2132769714489434292"><img src="https://pbs.twimg.com/media/HZkeaIWakAAOLDt.png" width="240" alt="每周用量到 50% 时，Skydive 主动询问是否继续"></a><br>
<b><a href="https://x.com/taromatsumura/status/2132769714489434292">每周用量到 50% 时，Skydive 主动询问是否继续</a></b><br>
在把一批网站从 Lolipop! 迁出的过程中，作者说一直默默工作的 Skydive 在每周用量达到 50% 时，主动询问是否可以继续。<br>
<sub>While migrating a group of websites away from Lolipop!, the author says Skydive, which had been working quietly, asked whether it was okay to continue when weekly usage reached 50…</sub><br>
<a href="https://x.com/taromatsumura">@taromatsumura</a>
<br><a href="https://x.com/taromatsumura/status/2132769714489434292">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-shin1-0308-cam-software-knowledge-bottleneck-21344610"></a>
<a href="https://x.com/shin1_0308/status/2134461031485513744"><img src="https://pbs.twimg.com/media/HZ8g_d4asAIvW-e.jpg" width="240" alt="CAM 专业软件实测：Skydive 逐页读取大量知识数据不如 CLI Agent 高效"></a><br>
<b><a href="https://x.com/shin1_0308/status/2134461031485513744">CAM 专业软件实测：Skydive 逐页读取大量知识数据不如 CLI Agent 高效</a></b><br>
使用 Skydive 操作 CAM 专业软件的实测反馈：需要读取大量专业知识数据时，Skydive 只能像翻书一样逐页浏览，效率远不如可直接把命令结果载入上下文的 Claude Code/Codex 类 CLI Agent。<br>
<sub>Hands-on test driving CAM software with Skydive: reading large volumes of technical reference data page-by-page via GUI is slow compared to CLI agents like Claude Code or Codex th…</sub><br>
<a href="https://x.com/shin1_0308">@shin1_0308</a>
<br><a href="https://x.com/shin1_0308/status/2134461031485513744">原帖</a> · 2026-12-20
</td>
<td width="33%" valign="top">
<a id="x-mark-three-types-of-callout-on-a-two-page-engineering-drawin-81c4941d"></a>
<a href="https://x.com/shin1_0308/status/2132829740931449000"><img src="assets/previews/x-mark-three-types-of-callout-on-a-two-page-engineering-drawin-81c4941d.gif" width="240" alt="在模拟图纸上做标记：仍比手动慢"></a><br>
<b><a href="https://x.com/shin1_0308/status/2132829740931449000">在模拟图纸上做标记：仍比手动慢</a></b><br>
日本作者测试在模拟图纸上做标记，说自己动手仍然更快，不过浏览操作非常快。作者喜欢它在屏幕上画箭头和显示文字，但发现它无法接续 Codex 的对话，有时会把之前和当前的对话混在一起。<br>
<sub>The Japanese author tested marking a mock drawing and says they are still faster by hand, though browsing is very fast. They like the on-screen arrows and text, but found Skydive…</sub><br>
<a href="https://x.com/shin1_0308">@shin1_0308</a>
<br><a href="https://x.com/shin1_0308/status/2132829740931449000">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 62 条](works/failures-limits.zh-CN.md)

<a id="reviews-comparisons"></a>

### 评测与对比

评测与和其他 computer use 的对比。 这里先列 9 条，共 76 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-pick-one-link-from-two-days-of-slack-messages-088cc250"></a>
<a href="https://x.com/danshipper/status/2132552072709206345"><img src="assets/previews/x-pick-one-link-from-two-days-of-slack-messages-088cc250.gif" width="240" alt="Every 团队提前体验 Skydive 的印象"></a><br>
<b><a href="https://x.com/danshipper/status/2132552072709206345">Every 团队提前体验 Skydive 的印象</a></b><br>
Dan Shipper 分享 Every 提前体验几周后的印象：浏览、表格、邮件甚至游戏都很快，完全靠语音驱动，也能理解“把这个圈出来”之类的上下文。<br>
<sub>Dan Shipper shares Every's impressions after a couple of weeks of early access: very fast across browsing, spreadsheets, email and games, fully voice-driven, and good at understan…</sub><br>
<a href="https://x.com/danshipper">@danshipper</a>
<br><a href="https://x.com/danshipper/status/2132552072709206345">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-take-a-photo-through-a-publishing-workflow-540be5c0"></a>
<a href="https://x.com/kajikent/status/2132665504099876877"><img src="assets/previews/x-take-a-photo-through-a-publishing-workflow-540be5c0.gif" width="240" alt="原速演示：Lightroom 修图、Figma 编辑和上传到 note"></a><br>
<b><a href="https://x.com/kajikent/status/2132665504099876877">原速演示：Lightroom 修图、Figma 编辑和上传到 note</a></b><br>
日本作者说只用语音指示，Skydive 就完成了 Lightroom 修图、Figma 编辑和上传到 note，速度与人相当，部分环节更快。附带视频为原速。<br>
<sub>The Japanese author says voice instructions alone let Skydive edit photos in Lightroom, edit in Figma and upload to note at a pace comparable to or partly faster than a person. Th…</sub><br>
<a href="https://x.com/kajikent">@kajikent</a>
<br><a href="https://x.com/kajikent/status/2132665504099876877">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-video-review-four-voice-only-tests-of-skydive-3cf63cdb"></a>
<a href="https://x.com/masahirochaen/status/2133175081409114300"><img src="assets/previews/x-video-review-four-voice-only-tests-of-skydive-3cf63cdb.gif" width="240" alt="视频评测：只用语音测试 Skydive 的四项任务"></a><br>
<b><a href="https://x.com/masahirochaen/status/2133175081409114300">视频评测：只用语音测试 Skydive 的四项任务</a></b><br>
一段日语视频评测，讨论 Skydive 是否真的那么强。作者不碰鼠标测试了四项任务：在 PowerPoint 做幻灯片、在 Google 日历查看当天日程、在 Gmail 起草回复，以及在打字游戏“寿司打”中拿高分。他说自己话还没说完 Mac 就开始动了，但 Skydive 不会用语音回应，并附时间点介绍可用套餐和使用时长。<br>
<sub>A Japanese video review asking whether Skydive is really that good. The author tested four tasks without touching the mouse: making slides in PowerPoint, checking the day's schedu…</sub><br>
<a href="https://x.com/masahirochaen">@masahirochaen</a>
<br><a href="https://x.com/masahirochaen/status/2133175081409114300">原帖</a> · 2026-12-16
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-demo-of-skydive-drawing-lines-checking-its-low-latency-6418f541"></a>
<a href="https://x.com/0xTodd/status/2133034676000534949"><img src="assets/previews/x-demo-of-skydive-drawing-lines-checking-its-low-latency-6418f541.gif" width="240" alt="让 Skydive 画线，实测它的低延迟"></a><br>
<b><a href="https://x.com/0xTodd/status/2133034676000534949">让 Skydive 画线，实测它的低延迟</a></b><br>
作者说 Skydive 操作电脑的低延迟让他很震惊，提到官方称延迟降低了 17 倍，并录了一段让它画线的演示来试一试。<br>
<sub>The author says Skydive's low latency for computer use impressed him, notes OpenAI's claim of a 17x reduction, and recorded a demo asking it to draw lines to try it.</sub><br>
<a href="https://x.com/0xTodd">@0xTodd</a>
<br><a href="https://x.com/0xTodd/status/2133034676000534949">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-nanobro_rit-goodnotes-slideshow-limit-21363703"></a>
<a href="https://x.com/nanobro_rit/status/2136370375634129376"><img src="assets/previews/x-nanobro_rit-goodnotes-slideshow-limit-21363703.gif" width="240" alt="GoodNotes 导出成功，旅行幻灯片做到一半额度用完"></a><br>
<b><a href="https://x.com/nanobro_rit/status/2136370375634129376">GoodNotes 导出成功，旅行幻灯片做到一半额度用完</a></b><br>
泰语实测。Skydive 很快导出了 GoodNotes 笔记，随后挑选旅行照片并放进 Edits 时间线，但剩下的 7% 额度中途用完。<br>
<sub>A Thai hands-on. Skydive exported a GoodNotes note quickly, then picked trip photos and placed them on a timeline in Edits before the remaining 7% of usage ran out.</sub><br>
<a href="https://x.com/nanobro_rit">@nanobro_rit</a>
<br><a href="https://x.com/nanobro_rit/status/2136370375634129376">原帖</a> · 2026-12-25
</td>
<td width="33%" valign="top">
<a id="x-skyr0n15cn-windows-alternatives-tested-21357517"></a>
<a href="https://x.com/Skyr0n15cn/status/2135751711465832700"><img src="assets/previews/x-skyr0n15cn-windows-alternatives-tested-21357517.gif" width="240" alt="Windows 实测三款 Skydive 替代品：Freefall、StarDive、BlinkDive"></a><br>
<b><a href="https://x.com/Skyr0n15cn/status/2135751711465832700">Windows 实测三款 Skydive 替代品：Freefall、StarDive、BlinkDive</a></b><br>
作者最推荐 BlinkDive，理由是有可视化界面且中文体验好；认为 Freefall 的 Windows 版只有终端，对新手不友好；StarDive 则没能在 Windows 上运行。<br>
<sub>The author prefers BlinkDive for its visual interface and Chinese support, calls Freefall's terminal-only Windows build hard for beginners, and could not get StarDive running.</sub><br>
<a href="https://x.com/Skyr0n15cn">@Skyr0n15cn</a>
<br><a href="https://x.com/Skyr0n15cn/status/2135751711465832700">原帖</a> · 2026-12-23
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-jjenglert-five-use-case-report-card-21358207"></a>
<a href="https://x.com/JJEnglert/status/2135820702636810293"><img src="assets/previews/x-jjenglert-five-use-case-report-card-21358207.gif" width="240" alt="给五个日常场景打分：每月 100 美元值不值"></a><br>
<b><a href="https://x.com/JJEnglert/status/2135820702636810293">给五个日常场景打分：每月 100 美元值不值</a></b><br>
视频涵盖头脑风暴、预约理发并处理日历和短信、亚马逊选礼物、制作 YouTube 缩略图，也讨论了额度消耗速度。<br>
<sub>The video covers brainstorming, a haircut booking with calendar and texts, Amazon gifts and YouTube thumbnails, plus how quickly the limit runs down.</sub><br>
<a href="https://x.com/JJEnglert">@JJEnglert</a>
<br><a href="https://x.com/JJEnglert/status/2135820702636810293">原帖</a> · 2026-12-23
</td>
<td width="33%" valign="top">
<a id="x-business-bloomberg-hands-on-video-21354168"></a>
<a href="https://x.com/business/status/2135416806676287506"><img src="assets/previews/x-business-bloomberg-hands-on-video-21354168.gif" width="240" alt="彭博社上手体验 Skydive 视频"></a><br>
<b><a href="https://x.com/business/status/2135416806676287506">彭博社上手体验 Skydive 视频</a></b><br>
彭博社记者（@natlungfy）在 96 秒的视频里上手体验用语音控制电脑的 Skydive。<br>
<sub>Bloomberg's @natlungfy tries Skydive in a 96-second video on controlling a computer by voice.</sub><br>
<a href="https://x.com/business">@business</a>
<br><a href="https://x.com/business/status/2135416806676287506">原帖</a> · 2026-12-22
</td>
<td width="33%" valign="top">
<a id="x-skydive-sota-on-realtime-bench-21332366"></a>
<a href="https://x.com/RealtimeAIAgent/status/2133236608606376441"><img src="https://pbs.twimg.com/media/HZrGJqvXcAAuOtt.jpg" width="240" alt="Skydive 在 Realtime-Bench 刷新 SOTA，游戏任务逼近人类水平"></a><br>
<b><a href="https://x.com/RealtimeAIAgent/status/2133236608606376441">Skydive 在 Realtime-Bench 刷新 SOTA，游戏任务逼近人类水平</a></b><br>
Realtime-Bench 专门评测流式智能体在动态变化环境中的电脑操作能力，Skydive 在该基准刷新 SOTA，兼具速度与准确率，游戏表现接近人类。<br>
<sub>Realtime-Bench evaluates streaming computer-use agents in continuously changing environments; Skydive sets a new SOTA while balancing both speed and accuracy.</sub><br>
<a href="https://x.com/RealtimeAIAgent">@RealtimeAIAgent</a>
<br><a href="https://x.com/RealtimeAIAgent/status/2133236608606376441">原帖</a> · 2026-12-16
</td>
</tr>
</table>

[全部 76 条](works/reviews-comparisons.zh-CN.md)

<a id="tools-alternatives"></a>

### 开源替代品与工具

开源替代品与周边工具。 这里先列 9 条，共 101 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-pocketdive-controlling-skydive-on-a-mac-by-voice-from-a-phon-5ba316d1"></a>
<a href="https://x.com/samraaj/status/2133274246801707243"><img src="assets/previews/x-pocketdive-controlling-skydive-on-a-mac-by-voice-from-a-phon-5ba316d1.gif" width="240" alt="pocketdive：用手机语音远程操控 Mac 上的 Skydive"></a><br>
<b><a href="https://x.com/samraaj/status/2133274246801707243">pocketdive：用手机语音远程操控 Mac 上的 Skydive</a></b><br>
作者做了一个他称为免费开源中继的 pocketdive，可以随时用手机语音通过 Skydive 操控 Mac。仓库介绍它可以查看 Mac 屏幕、把手机摄像头画面给 Skydive 看，并在手机浏览器里对 Skydive 说话。<br>
<sub>The author built pocketdive, which he describes as a free and open-source relay, so he can control his Mac with his voice from anywhere through Skydive. The repository describes s…</sub><br>
<a href="https://x.com/samraaj">@samraaj</a>
<br><a href="https://x.com/samraaj/status/2133274246801707243">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-mobilerun_ai-mobilerun-android-21368470"></a>
<a href="https://x.com/mobilerun_ai/status/2136847002566828458"><img src="assets/previews/x-mobilerun_ai-mobilerun-android-21368470.gif" width="240" alt="Mobilerun Portal 让 Skydive 操作安卓手机"></a><br>
<b><a href="https://x.com/mobilerun_ai/status/2136847002566828458">Mobilerun Portal 让 Skydive 操作安卓手机</a></b><br>
0.9.0 版加入安卓端 Skydive。帖子说明了如何安装 APK、开启无障碍权限并登录 ChatGPT。<br>
<sub>Version 0.9.0 adds Skydive on Android. The post covers the APK, the Accessibility permission and signing in with ChatGPT.</sub><br>
<a href="https://x.com/mobilerun_ai">@mobilerun_ai</a>
<br><a href="https://x.com/mobilerun_ai/status/2136847002566828458">原帖</a> · 2026-12-26
</td>
<td width="33%" valign="top">
<a id="x-minheo93698092-grokdive-setup-21363921"></a>
<a href="https://x.com/minheo93698092/status/2136392176003407994"><img src="assets/previews/x-minheo93698092-grokdive-setup-21363921.gif" width="240" alt="GrokDive：在 Mac 上让 Grok Bot 像 Skydive 一样工作"></a><br>
<b><a href="https://x.com/minheo93698092/status/2136392176003407994">GrokDive：在 Mac 上让 Grok Bot 像 Skydive 一样工作</a></b><br>
作者研究了 Freefall 为什么快，再把 Grok Bot 的桌面伙伴与 Aside 浏览器智能体结合起来，并分享设置步骤和机器人模板。<br>
<sub>The author combines Grok Bot's Desktop Companion with the Aside browser agent, after studying why Freefall is fast, and shares setup steps and a bot template.</sub><br>
<a href="https://x.com/minheo93698092">@minheo93698092</a>
<br><a href="https://x.com/minheo93698092/status/2136392176003407994">原帖</a> · 2026-12-25
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-read-on-screen-replies-aloud-cd531434"></a>
<a href="https://x.com/BenjaminBadejo/status/2132640651036512478"><img src="assets/previews/x-read-on-screen-replies-aloud-cd531434.gif" width="240" alt="Skydive Speech：把 Skydive 的回复朗读出来的免费工具"></a><br>
<b><a href="https://x.com/BenjaminBadejo/status/2132640651036512478">Skydive Speech：把 Skydive 的回复朗读出来的免费工具</a></b><br>
由于 Skydive 本身不会朗读回复，Benjamin Badejo 用 Codex 做了“Skydive Speech”，并表示会作为免费工具分享。视频中出现的一个问题后来已修复。<br>
<sub>Because Skydive does not natively speak its replies aloud, Benjamin Badejo used Codex to build “Skydive Speech” and says he will share it as a free tool. A bug seen in the video h…</sub><br>
<a href="https://x.com/BenjaminBadejo">@BenjaminBadejo</a>
<br><a href="https://x.com/BenjaminBadejo/status/2132640651036512478">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-mchamoudadev-mac-from-ipad-somali-21357717"></a>
<a href="https://x.com/mchamoudadev/status/2135771736868085878"><img src="assets/previews/x-mchamoudadev-mac-from-ipad-somali-21357717.gif" width="240" alt="用 iPad 通过 Skydive 遥控 Mac 的自制应用"></a><br>
<b><a href="https://x.com/mchamoudadev/status/2135771736868085878">用 iPad 通过 Skydive 遥控 Mac 的自制应用</a></b><br>
作者做了一个小应用，可以在另一个房间用语音指挥 Mac，称连索马里语也能用。目前仍在试验阶段。<br>
<sub>The author built a small app that sends spoken requests from another room, and says it works even in Somali. It is still an experiment.</sub><br>
<a href="https://x.com/mchamoudadev">@mchamoudadev</a>
<br><a href="https://x.com/mchamoudadev/status/2135771736868085878">原帖</a> · 2026-12-23
</td>
<td width="33%" valign="top">
<a id="x-saurlax-a13n-go-phone-voice-21360344"></a>
<a href="https://x.com/saurlax/status/2136034489549852891"><img src="assets/previews/x-saurlax-a13n-go-phone-voice-21360344.gif" width="240" alt="a13n Go：动口就能操控手机的语音智能体"></a><br>
<b><a href="https://x.com/saurlax/status/2136034489549852891">a13n Go：动口就能操控手机的语音智能体</a></b><br>
作者称在 a13n.dev 之上做了 a13n Go，可以用说话操控手机。作者称它使用原生语音对语音模型，而不是语音识别再接语言模型。帖子没有给出单独的仓库地址。<br>
<sub>The author says they built a13n Go on top of a13n.dev so a phone can be controlled by talking. They say it uses native speech-to-speech models rather than speech recognition plus…</sub><br>
<a href="https://x.com/saurlax">@saurlax</a>
<br><a href="https://x.com/saurlax/status/2136034489549852891">原帖</a> · 2026-12-24
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-leafsanren-nine-oss-computer-use-repos-21382776"></a>
<a href="https://x.com/leaf_sanren/status/2138277679723872693"><img src="https://pbs.twimg.com/media/HaygeUPbcAAUf_z.jpg" width="240" alt="中文盘点：九个仍在更新的电脑操控和真机操控仓库"></a><br>
<b><a href="https://x.com/leaf_sanren/status/2138277679723872693">中文盘点：九个仍在更新的电脑操控和真机操控仓库</a></b><br>
作者称自己翻了 23 个 Computer Use 仓库的提交，留下九个：cua、screenpipe、Agent-S、agent-screen、mobile-mcp、Pinky、Poki、mirroir-mcp 和 skyphone。核对时这九个 GitHub 链接都返回 HTTP 200。其中 skyphone 本目录已单独收录。帖子还提醒 UI-TA…<br>
<sub>The author says he checked commits on 23 Computer Use repos and kept nine: cua, screenpipe, Agent-S, agent-screen, mobile-mcp, Pinky, Poki, mirroir-mcp and skyphone. All nine GitH…</sub><br>
<a href="https://x.com/leaf_sanren">@leaf_sanren</a>
<br><a href="https://x.com/leaf_sanren/status/2138277679723872693">原帖</a> · 2026-12-30
</td>
<td width="33%" valign="top">
<a id="x-fuxa_quentin-hover-first-update-21361598"></a>
<a href="https://x.com/fuxa_quentin/status/2136159842993914268"><img src="assets/previews/x-fuxa_quentin-hover-first-update-21361598.gif" width="240" alt="Hover：法国团队的开源替代品迎来首次更新"></a><br>
<b><a href="https://x.com/fuxa_quentin/status/2136159842993914268">Hover：法国团队的开源替代品迎来首次更新</a></b><br>
作者称团队开源了 Hover，并称之为法国版 Skydive；更新后用起来更顺，不确定时会直接说明。帖子和主页没有给出项目地址，因此本条仍链到这条 X 帖。<br>
<sub>The author says the team open-sourced Hover, which they call a French Skydive, and that an update made it smoother and more willing to say when it is unsure. The post and profile…</sub><br>
<a href="https://x.com/fuxa_quentin">@fuxa_quentin</a>
<br><a href="https://x.com/fuxa_quentin/status/2136159842993914268">原帖</a> · 2026-12-24
</td>
<td width="33%" valign="top">
<a id="x-heysagnik-theatr-windows-21365505"></a>
<a href="https://x.com/heysagnik/status/2136550529551757605"><img src="assets/previews/x-heysagnik-theatr-windows-21365505.gif" width="240" alt="Theatr：Windows 电脑操作智能体"></a><br>
<b><a href="https://x.com/heysagnik/status/2136550529551757605">Theatr：Windows 电脑操作智能体</a></b><br>
作者称其为开源项目，使用 Liquid AI 的 LFM3-VL-2B 和 Cohere 转写。帖子里没有仓库链接；作者 GitHub 上有 github.com/heysagnik/theatr，MIT 许可，面向 Windows。不是 OpenAI 产品。<br>
<sub>The author calls it open source. It runs on Liquid AI's LFM3-VL-2B with Cohere transcription. The post gives no repository link; the author's GitHub has github.com/heysagnik/theat…</sub><br>
<a href="https://x.com/heysagnik">@heysagnik</a>
<br><a href="https://x.com/heysagnik/status/2136550529551757605">原帖</a> · <a href="https://github.com/heysagnik/theatr">演示</a> · 2026-12-25
</td>
</tr>
</table>

[全部 101 条](works/tools-alternatives.zh-CN.md)

<a id="community"></a>

## 社区与新闻

社区笔记与新闻。 这里先列 1 条，共 1 条。

<table>
<tr>
<td width="33%" valign="top">
<a id="x-skydive-307e21a2"></a>
<p><em>无静帧预览</em></p>
<b><a href="https://x.com/Gorden_Sun/status/2132805985052000336">观点：Skydive 像是为机器人准备的</a></b><br>
一条简短的观点帖，认为 Skydive 指向能实时响应语音、与人对话互动的机器人，作者预计明年会出现。<br>
<sub>A short opinion post predicting that Skydive points toward robots that respond to voice in real time, which the author expects next year.</sub><br>
<a href="https://x.com/Gorden_Sun">@Gorden_Sun</a>
<br><a href="https://x.com/Gorden_Sun/status/2132805985052000336">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</table>

[全部 1 条](works/community.zh-CN.md)

<a id="availability"></a>

## 可用性说明

- **平台：** 仅 ChatGPT macOS 桌面端（macOS 26+）。Windows 官方写的是即将支持，目前不可用。
- **套餐：** Pro（发布时有地区限制）与 Business Premium。Plus 不含 Skydive。
- **权限：** 屏幕录制、辅助功能（或同名权限），语音还需麦克风。
- **额度：** 重度使用会消耗每周额度；见「失败案例与限制」。
- **无 API：** 不要指望用 api.openai.com 直接开会话。

<a id="contributing"></a>

## 贡献

欢迎 PR。每条都要有可访问的原始链接和作者署名。不收录 NSFW、纯转发、许愿帖，以及只是受 Skydive 启发、实际没用过的项目。完整规则：[CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。

## 许可

[CC0 1.0](LICENSE) — 目录文本进入公共领域；被链接的作品版权仍归原作者。
