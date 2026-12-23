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

办公与生产力：邮件、文档、表格、行程。 这里先列 9 条，共 31 条。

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
<a id="x-mark-key-price-levels-by-voice-e5a67352"></a>
<a href="https://x.com/manan_0308/status/2132683311378247786"><img src="assets/previews/x-mark-key-price-levels-by-voice-e5a67352.gif" width="240" alt="用语音打开英伟达图表并标出关键价位"></a><br>
<b><a href="https://x.com/manan_0308/status/2132683311378247786">用语音打开英伟达图表并标出关键价位</a></b><br>
作者说这条推文是通过 Skydive 发出的，并用语音让它打开英伟达的图表、标出关键价位，全程没碰键盘。<br>
<sub>The author says they are tweeting through Skydive, and asked it by voice to open NVIDIA's chart and mark key levels without touching the keyboard.</sub><br>
<a href="https://x.com/manan_0308">@manan_0308</a>
<br><a href="https://x.com/manan_0308/status/2132683311378247786">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-arrange-chrome-pages-in-four-corners-c7bb26af"></a>
<a href="https://x.com/arsh_goyal/status/2132713996927271325"><img src="assets/previews/x-arrange-chrome-pages-in-four-corners-c7bb26af.gif" width="240" alt="四个 Chrome 标签页放到四角，另加发邮件、改图和拍照"></a><br>
<b><a href="https://x.com/arsh_goyal/status/2132713996927271325">四个 Chrome 标签页放到四角，另加发邮件、改图和拍照</a></b><br>
作者用语音控制 Mac：Skydive 几秒内把四个 Chrome 标签页分放到屏幕四角，找到一段 YouTube 视频并把其中一帧做成摇滚明星风格的图，写好并发送了一封邮件，还打开 Photo Booth 拍照。<br>
<sub>The author controlled their Mac by voice: Skydive opened four Chrome tabs in four corners within seconds, found a YouTube video and turned a frame into a rockstar edit, wrote and…</sub><br>
<a href="https://x.com/arsh_goyal">@arsh_goyal</a>
<br><a href="https://x.com/arsh_goyal/status/2132713996927271325">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-revise-slides-while-they-are-being-built-7a286b6c"></a>
<a href="https://x.com/nicekate8888/status/2132674477700071797"><img src="assets/previews/x-revise-slides-while-they-are-being-built-7a286b6c.gif" width="240" alt="根据新闻做 Keynote，并用语音反复修改背景"></a><br>
<b><a href="https://x.com/nicekate8888/status/2132674477700071797">根据新闻做 Keynote，并用语音反复修改背景</a></b><br>
中文作者实测 Skydive 半小时，几乎没动鼠标。它几秒内根据搜到的新闻做好 Keynote，按要求从深色背景换成浅色，又改成更高级的一版；还调用 ChatGPT 生图放进幻灯片、画白板流程图，并玩了小猫捉星星游戏。<br>
<sub>The Chinese author tested Skydive for half an hour, barely touching the mouse. It built a Keynote from searched news in seconds, switched from a dark to a light background on requ…</sub><br>
<a href="https://x.com/nicekate8888">@nicekate8888</a>
<br><a href="https://x.com/nicekate8888/status/2132674477700071797">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-look-through-30-days-of-events-for-a-practice-session-eeb16074"></a>
<a href="https://x.com/araiyusuke_vb/status/2133012861161234537"><img src="assets/previews/x-look-through-30-days-of-events-for-a-practice-session-eeb16074.gif" width="240" alt="在 30 天日程中查找练习安排，以及被两步验证拦住的登录"></a><br>
<b><a href="https://x.com/araiyusuke_vb/status/2133012861161234537">在 30 天日程中查找练习安排，以及被两步验证拦住的登录</a></b><br>
日本作者展示 Skydive 在 30 天的日程中查找居合练习安排，视频为原速。作者还说，让它打开 freee 看账簿时，它尝试登录，被两步验证拦住了。<br>
<sub>The Japanese author shows Skydive searching 30 days of schedule for an iaido practice session, at normal speed. They also say that when asked to open freee and look at the books,…</sub><br>
<a href="https://x.com/araiyusuke_vb">@araiyusuke_vb</a>
<br><a href="https://x.com/araiyusuke_vb/status/2133012861161234537">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-move-a-shenzhen-event-from-luma-to-and-submit-it-for-review-a31aac60"></a>
<a href="https://x.com/cgnot996/status/2132777887438868788"><img src="assets/previews/x-move-a-shenzhen-event-from-luma-to-and-submit-it-for-review-a31aac60.gif" width="240" alt="把 Luma 上的活动复制到另一个平台并提交"></a><br>
<b><a href="https://x.com/cgnot996/status/2132777887438868788">把 Luma 上的活动复制到另一个平台并提交</a></b><br>
作者用语音让 Skydive 把 Luma 上的同一场活动建到另一个活动平台，称它在约 2 分钟内填完并提交了表单，自己没碰鼠标。它用“预览”把 AVIF 海报转成 PNG，并在缺少地点说明处补上“待公布”。<br>
<sub>The author asked Skydive by voice to recreate the same event from Luma on another event platform and says it filled in and submitted the form in about 2 minutes without them touch…</sub><br>
<a href="https://x.com/cgnot996">@cgnot996</a>
<br><a href="https://x.com/cgnot996/status/2132777887438868788">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 31 条](works/cases-office.zh-CN.md)

<a id="cases-design"></a>

### 热门案例：设计与修图

设计与修图：Figma、Photoshop、Lightroom 等。 这里先列 9 条，共 30 条。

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
<a id="x-onihachi-blender-voice-only-desk-chair-21353178"></a>
<a href="https://x.com/onihachi/status/2135317839053738310"><img src="assets/previews/x-onihachi-blender-voice-only-desk-chair-21353178.gif" width="240" alt="只动口不动手，用 Skydive 操作 Blender（日语）"></a><br>
<b><a href="https://x.com/onihachi/status/2135317839053738310">只动口不动手，用 Skydive 操作 Blender（日语）</a></b><br>
日本创作者只靠语音，通过 Skydive 操作 Blender。视频第一步是为一个坐姿人物制作桌子和椅子。<br>
<sub>A Japanese creator runs Blender by voice alone through Skydive. The video opens with a first step of making a desk and chair next to a seated figure.</sub><br>
<a href="https://x.com/onihachi">@onihachi</a>
<br><a href="https://x.com/onihachi/status/2135317839053738310">原帖</a> · 2026-12-22
</td>
</tr>
</table>

[全部 30 条](works/cases-design.zh-CN.md)

<a id="cases-video-audio"></a>

### 热门案例：视频与音频

视频剪辑、摄像与音频相关操控。 这里先列 9 条，共 33 条。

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

[全部 33 条](works/cases-video-audio.zh-CN.md)

<a id="cases-dev"></a>

### 热门案例：开发与测试

开发、调试与测试。 这里先列 9 条，共 24 条。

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
<a id="x-send-a-test-prompt-to-a-fresh-session-8f0919c0"></a>
<a href="https://x.com/shupeiman/status/2132704174001500580"><img src="assets/previews/x-send-a-test-prompt-to-a-fresh-session-8f0919c0.gif" width="240" alt="用语音打开 Claude Code，约 6 秒发出测试消息"></a><br>
<b><a href="https://x.com/shupeiman/status/2132704174001500580">用语音打开 Claude Code，约 6 秒发出测试消息</a></b><br>
日本作者说对 Skydive 说了一句话，它就打开 Claude Code 并在新会话里发送了“テスト”，从说完到发出约 6 秒。作者称设置约 1 分钟完成，体感比以往的电脑操作快 10 倍左右。<br>
<sub>The Japanese author says they spoke to Skydive and it opened Claude Code and sent “テスト” in a new session, about 6 seconds from the end of speaking to sending. They set it up in ab…</sub><br>
<a href="https://x.com/shupeiman">@shupeiman</a>
<br><a href="https://x.com/shupeiman/status/2132704174001500580">原帖</a> · 2026-12-15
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
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-ask-for-a-price-range-and-watch-counties-drop-off-a-map-14ea7640"></a>
<a href="https://x.com/kyle_e_walker/status/2132592022380745062"><img src="assets/previews/x-ask-for-a-price-range-and-watch-counties-drop-off-a-map-14ea7640.gif" width="240" alt="在 Positron 中用 R 分析人口普查数据并探索县级地图"></a><br>
<b><a href="https://x.com/kyle_e_walker/status/2132592022380745062">在 Positron 中用 R 分析人口普查数据并探索县级地图</a></b><br>
作者用语音操作 Posit 的 Positron，用 R 拉取并分析人口普查数据，探索各县住房价值中位数的交互地图，并调整了数值区间。<br>
<sub>The author operates Posit's Positron by voice to pull and analyze Census data with R and explore an interactive county map of median home values, including changing the value rang…</sub><br>
<a href="https://x.com/kyle_e_walker">@kyle_e_walker</a>
<br><a href="https://x.com/kyle_e_walker/status/2132592022380745062">原帖</a> · 2026-12-14
</td>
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
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-pass-a-big-law-reference-document-to-gemini-for-review-03a2592d"></a>
<a href="https://x.com/jkubicki/status/2132604862269378727"><img src="assets/previews/x-pass-a-big-law-reference-document-to-gemini-for-review-03a2592d.gif" width="240" alt="从对话历史取回文档，交给 Gemini 质检"></a><br>
<b><a href="https://x.com/jkubicki/status/2132604862269378727">从对话历史取回文档，交给 Gemini 质检</a></b><br>
第一次使用时，Josh Kubicki 让 Skydive 找到他发过的 Big Law 百科资料，从 ChatGPT 历史中调出并展示引用和来源，再下载文件、上传到 Gemini 并让 Gemini 质检。之后他还让它在 iMovie 里剪辑录下的视频。<br>
<sub>On a first run, Josh Kubicki had Skydive find a Big Law encyclopedia he had posted, pull it from ChatGPT history and show citations, then download it, upload it to Gemini and prom…</sub><br>
<a href="https://x.com/jkubicki">@jkubicki</a>
<br><a href="https://x.com/jkubicki/status/2132604862269378727">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-one-verified-file-why-does-export-show-zero-c55f1c56"></a>
<a href="https://x.com/coopernusbaum/status/2132695508145590569"><img src="assets/previews/x-one-verified-file-why-does-export-show-zero-c55f1c56.gif" width="240" alt="找出并录下应用中可能存在的 bug"></a><br>
<b><a href="https://x.com/coopernusbaum/status/2132695508145590569">找出并录下应用中可能存在的 bug</a></b><br>
作者让 Skydive 在自己的应用里找 bug 并录下来，像真实用户一样使用应用，不看代码。Skydive 标出了已验证文件计数之间可能的不一致；作者说它还上传了视频并协助写了这条帖子。<br>
<sub>The author asked Skydive to find a bug in their app and record it, using the app like a real user without code review. Skydive marked a possible mismatch between verified-file cou…</sub><br>
<a href="https://x.com/coopernusbaum">@coopernusbaum</a>
<br><a href="https://x.com/coopernusbaum/status/2132695508145590569">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-iwaken71-unity-game-with-claude-opus-21354514"></a>
<a href="https://x.com/iwaken71/status/2135451489451815325"><img src="assets/previews/x-iwaken71-unity-game-with-claude-opus-21354514.gif" width="240" alt="通过 Skydive 指挥 Claude Opus 5.6，用 Unity 做游戏（日语）"></a><br>
<b><a href="https://x.com/iwaken71/status/2135451489451815325">通过 Skydive 指挥 Claude Opus 5.6，用 Unity 做游戏（日语）</a></b><br>
作者用 Skydive 让 Claude Opus 5.6 在 Unity 里做了一款游戏，并分享成品《逆さ花火》（倒着的烟花）的 24 秒试玩画面。<br>
<sub>The author used Skydive to have Claude Opus 5.6 make a Unity game and shares 24 seconds of gameplay from the result, “Upside-down Fireworks” (逆さ花火).</sub><br>
<a href="https://x.com/iwaken71">@iwaken71</a>
<br><a href="https://x.com/iwaken71/status/2135451489451815325">原帖</a> · 2026-12-22
</td>
</tr>
</table>

[全部 24 条](works/cases-dev.zh-CN.md)

<a id="cases-learning-a11y"></a>

### 热门案例：学习与无障碍

学习辅导与无障碍。 这里先列 9 条，共 12 条。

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
<a id="x-learn-how-gradients-work-d26cdc8a"></a>
<a href="https://x.com/helloitsaustin/status/2132560653336670636"><img src="assets/previews/x-learn-how-gradients-work-d26cdc8a.gif" width="240" alt="把 Skydive 当老师，在 Figma 里学渐变"></a><br>
<b><a href="https://x.com/helloitsaustin/status/2132560653336670636">把 Skydive 当老师，在 Figma 里学渐变</a></b><br>
作者自称不是 Figma 高手，让 Skydive 一步步讲解渐变的用法，形容像有了一位私人老师。<br>
<sub>The author, who is not a Figma pro, asks Skydive to walk them through how gradients work, describing it like having a personal teacher.</sub><br>
<a href="https://x.com/helloitsaustin">@helloitsaustin</a>
<br><a href="https://x.com/helloitsaustin/status/2132560653336670636">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-msjiaozhu-teochew-dialect-qq-music-blender-pikachu-21353139"></a>
<a href="https://x.com/msjiaozhu/status/2135313982097600809"><img src="assets/previews/x-msjiaozhu-teochew-dialect-qq-music-blender-pikachu-21353139.gif" width="240" alt="全程讲潮汕话指挥 Skydive：QQ 音乐点歌、Blender 捏皮卡丘"></a><br>
<b><a href="https://x.com/msjiaozhu/status/2135313982097600809">全程讲潮汕话指挥 Skydive：QQ 音乐点歌、Blender 捏皮卡丘</a></b><br>
作者全程用潮汕话和 Skydive 沟通，让它在 QQ 音乐点歌，并在 Blender 里一步步建模皮卡丘。作者称它听懂毫无压力。<br>
<sub>The author speaks only the Teochew dialect to Skydive, asking it to play songs in QQ Music and model a Pikachu step by step in Blender, and says it understood without trouble.</sub><br>
<a href="https://x.com/msjiaozhu">@msjiaozhu</a>
<br><a href="https://x.com/msjiaozhu/status/2135313982097600809">原帖</a> · 2026-12-22
</td>
<td width="33%" valign="top">
<a id="x-the_startup_eng-ableton-tutor-and-track-organizer-21351905"></a>
<a href="https://x.com/the_startup_eng/status/2135190573816721533"><img src="https://pbs.twimg.com/media/HaG3_KaWUAA91At.jpg" width="240" alt="把 Skydive 当作 Ableton 老师和工程整理助手"></a><br>
<b><a href="https://x.com/the_startup_eng/status/2135190573816721533">把 Skydive 当作 Ableton 老师和工程整理助手</a></b><br>
作者用 Skydive 学习 Ableton，也让它整理工程，例如给鼓组、和弦等元素编组，以及批量重命名音轨。截图中可以看到叠加在合成器界面上的文字指引。<br>
<sub>The author uses Skydive to learn Ableton and to tidy projects, such as grouping drums and chords and renaming tracks in bulk. The screenshot shows on-screen guidance over a synth.</sub><br>
<a href="https://x.com/the_startup_eng">@the_startup_eng</a>
<br><a href="https://x.com/the_startup_eng/status/2135190573816721533">原帖</a> · 2026-12-22
</td>
</tr>
</table>

[全部 12 条](works/cases-learning-a11y.zh-CN.md)

<a id="cases-life"></a>

### 热门案例：生活

生活与日常事务。 这里先列 9 条，共 21 条。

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
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-compare-same-day-charger-options-while-cooking-ee7a2ab6"></a>
<a href="https://x.com/viticci/status/2132796529081811197"><img src="https://pbs.twimg.com/media/HZk26ajXwAA5XfZ.jpg" width="240" alt="做饭时用语音挑选能当天送达的 USB-C 充电器"></a><br>
<b><a href="https://x.com/viticci/status/2132796529081811197">做饭时用语音挑选能当天送达的 USB-C 充电器</a></b><br>
Federico Viticci 做饭时把 MacBook 放在厨房，用语音让 Skydive 挑选一款能当天送达的 USB-C 充电器；几分钟后屏幕上留下了推荐选项。没有确认下单。<br>
<sub>Federico Viticci put his MacBook in the kitchen while cooking and asked Skydive by voice to research the best USB-C charger with same-day delivery; a few minutes later it left the…</sub><br>
<a href="https://x.com/viticci">@viticci</a>
<br><a href="https://x.com/viticci/status/2132796529081811197">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-measure-the-great-wall-in-chicken-nuggets-bb0e8538"></a>
<a href="https://x.com/gabrielchua/status/2132633890502447170"><img src="assets/previews/x-measure-the-great-wall-in-chicken-nuggets-bb0e8538.gif" width="240" alt="维基竞速，最后用鸡块量出长城长度"></a><br>
<b><a href="https://x.com/gabrielchua/status/2132633890502447170">维基竞速，最后用鸡块量出长城长度</a></b><br>
作者一边随口说想法，一边和 Skydive 玩维基百科竞速。途中 Skydive 回答了顺带的问题，并估算出沿着长城首尾相接大约需要 4.24 亿块鸡块。<br>
<sub>The author plays a Wikipedia race with Skydive while thinking out loud. Along the way Skydive answers side questions and estimates about 424 million chicken nuggets laid end to en…</sub><br>
<a href="https://x.com/gabrielchua">@gabrielchua</a>
<br><a href="https://x.com/gabrielchua/status/2132633890502447170">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-claim-a-gemini-api-credit-offer-spotted-on-x-46fb4447"></a>
<a href="https://x.com/shupeiman/status/2133039648956154236"><img src="https://pbs.twimg.com/media/HZoTqdtbYAAYfyo.jpg" width="240" alt="约一分钟领到在 X 上看到的 Gemini API 额度"></a><br>
<b><a href="https://x.com/shupeiman/status/2133039648956154236">约一分钟领到在 X 上看到的 Gemini API 额度</a></b><br>
日本作者说 Skydive 用大约一分钟申请并领到了在 X 上看到的约 1.6 万日元 Gemini API 额度，差不多抵回了使用 Skydive 的月费。<br>
<sub>The Japanese author says Skydive applied for and received roughly ¥16,000 worth of Gemini API credits seen on X in about a minute, roughly covering the monthly cost of using Skydi…</sub><br>
<a href="https://x.com/shupeiman">@shupeiman</a>
<br><a href="https://x.com/shupeiman/status/2133039648956154236">原帖</a> · 2026-12-16
</td>
</tr>
</table>

[全部 21 条](works/cases-life.zh-CN.md)

<a id="cases-games"></a>

### 热门案例：游戏

游戏与桌面娱乐。 这里先列 9 条，共 23 条。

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
<a id="x-awk20000-xqc-tetris-ban-skydive-21347615"></a>
<a href="https://x.com/Awk20000/status/2134761506667708662"><img src="assets/previews/x-awk20000-xqc-tetris-ban-skydive-21347615.gif" width="240" alt="主播 xQc 用 Skydive 玩俄罗斯方块遭反作弊封禁后的趣味对话"></a><br>
<b><a href="https://x.com/Awk20000/status/2134761506667708662">主播 xQc 用 Skydive 玩俄罗斯方块遭反作弊封禁后的趣味对话</a></b><br>
热门直播片段：主播 xQc 让 Skydive 代打俄罗斯方块被判机器人封禁后，和 Skydive 展开了一段幽默的“谈心”对话。<br>
<sub>Viral livestream clip of xQc having a comedic heart-to-heart conversation with Skydive right after getting banned in Tetris because bots are not allowed.</sub><br>
<a href="https://x.com/Awk20000">@Awk20000</a>
<br><a href="https://x.com/Awk20000/status/2134761506667708662">原帖</a> · 2026-12-20
</td>
</tr>
<tr>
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
<td width="33%" valign="top">
<a id="x-survive-a-creeper-blast-and-set-a-respawn-point-76ae5539"></a>
<a href="https://x.com/MrTacticalX/status/2132605060572230111"><img src="assets/previews/x-survive-a-creeper-blast-and-set-a-respawn-point-76ae5539.gif" width="240" alt="我的世界第一集：合成、坐船和被苦力怕炸"></a><br>
<b><a href="https://x.com/MrTacticalX/status/2132605060572230111">我的世界第一集：合成、坐船和被苦力怕炸</a></b><br>
作者让 Skydive 挑战通关我的世界。第一集里它快速合成、放弃追猪、摸索出怎么用船、被苦力怕炸到但活了下来；这一集没有展示通关。<br>
<sub>The author asks Skydive to beat Minecraft. In episode 1 it crafts quickly, gives up chasing a pig, figures out how to use a boat, gets blown up by a creeper and survives; the epis…</sub><br>
<a href="https://x.com/MrTacticalX">@MrTacticalX</a>
<br><a href="https://x.com/MrTacticalX/status/2132605060572230111">原帖</a> · 2026-12-14
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-skydive-at-max-speed-plays-pvp-in-old-school-runescape-712d7f96"></a>
<a href="https://x.com/bijanbowen/status/2133357867231224262"><img src="assets/previews/x-skydive-at-max-speed-plays-pvp-in-old-school-runescape-712d7f96.gif" width="240" alt="Skydive 以最快速度在 Old School RuneScape 中进行 PvP"></a><br>
<b><a href="https://x.com/bijanbowen/status/2133357867231224262">Skydive 以最快速度在 Old School RuneScape 中进行 PvP</a></b><br>
作者发布了一段视频，展示设为最快速度的 OpenAI Skydive 在 Old School RuneScape 中进行 PvP 对战。<br>
<sub>The author posts a video of OpenAI Skydive, set to max speed, playing PvP in Old School RuneScape.</sub><br>
<a href="https://x.com/bijanbowen">@bijanbowen</a>
<br><a href="https://x.com/bijanbowen/status/2133357867231224262">原帖</a> · 2026-12-17
</td>
<td width="33%" valign="top">
<a id="x-switch-games-on-a-mirrored-android-phone-after-a-browser-err-7130f9e3"></a>
<a href="https://x.com/riku720720/status/2132655185625563298"><img src="assets/previews/x-switch-games-on-a-mirrored-android-phone-after-a-browser-err-7130f9e3.gif" width="240" alt="操作镜像的安卓手机，从 2048 换到扫雷"></a><br>
<b><a href="https://x.com/riku720720/status/2132655185625563298">操作镜像的安卓手机，从 2048 换到扫雷</a></b><br>
日本作者说用 Skydive 操作了安卓设备。在镜像画面上它搜索并玩 2048，中间出现浏览器报错，之后屏幕上出现扫雷。<br>
<sub>The Japanese author says they were able to operate an Android device with Skydive. On the mirrored screen it searches for 2048 and plays, a browser error appears, and later Minesw…</sub><br>
<a href="https://x.com/riku720720">@riku720720</a>
<br><a href="https://x.com/riku720720/status/2132655185625563298">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-watch-which-tools-the-agent-chooses-fab22b90"></a>
<a href="https://x.com/altryne/status/2132623104543424826"><img src="assets/previews/x-watch-which-tools-the-agent-chooses-fab22b90.gif" width="240" alt="直播测试：让它赢 GeoGuessr，它打开了 Google"></a><br>
<b><a href="https://x.com/altryne/status/2132623104543424826">直播测试：让它赢 GeoGuessr，它打开了 Google</a></b><br>
altryne 用一个串分享和 petergostev 直播测试 Skydive 时发现的五件事。让它赢下 GeoGuessr 时，Skydive 打开了 Google 搜索。<br>
<sub>altryne shares a thread of five things found while live testing Skydive with petergostev. Asked to win at GeoGuessr, Skydive opened Google to search.</sub><br>
<a href="https://x.com/altryne">@altryne</a>
<br><a href="https://x.com/altryne/status/2132623104543424826">原帖</a> · 2026-12-14
</td>
</tr>
</table>

[全部 23 条](works/cases-games.zh-CN.md)

<a id="cases-robotics"></a>

### 热门案例：机器人与硬件

机器人、仿真与硬件相关演示。 这里先列 9 条，共 23 条。

<table>
<tr>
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
<td width="33%" valign="top">
<a id="x-arxbot-dual-arm-fruit-manipulation-afd8665d"></a>
<a href="https://x.com/ARXrobotics/status/2132931639974273124"><img src="assets/previews/x-arxbot-dual-arm-fruit-manipulation-afd8665d.gif" width="240" alt="可通过 Skydive 操控的 ARXbot 双臂仿真"></a><br>
<b><a href="https://x.com/ARXrobotics/status/2132931639974273124">可通过 Skydive 操控的 ARXbot 双臂仿真</a></b><br>
ARX 推出 ARXbot 仿真平台，任何人都可以尝试通过各大 AI 模型的 API 或 Skydive 控制机器人。片段展示双臂设置、四路相机画面和左右臂各自的控制。<br>
<sub>ARX introduces ARXbot, a simulator where anyone can try controlling a robot through major AI model APIs or through Skydive. The clip shows a dual-arm setup with four camera views…</sub><br>
<a href="https://x.com/ARXrobotics">@ARXrobotics</a>
<br><a href="https://x.com/ARXrobotics/status/2132931639974273124">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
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
<td width="33%" valign="top">
<a id="x-draw-an-elephant-s-trunk-on-paper-7fa016ec"></a>
<a href="https://x.com/runtimesi/status/2132733325467082883"><img src="assets/previews/x-draw-an-elephant-s-trunk-on-paper-7fa016ec.gif" width="240" alt="真实机械臂用 106 秒画出象鼻"></a><br>
<b><a href="https://x.com/runtimesi/status/2132733325467082883">真实机械臂用 106 秒画出象鼻</a></b><br>
Runtime 把一条真实机械臂交给 Skydive，让它画象鼻，用时 106 秒，并与人类、GPT-6 Astra 和模仿学习做了对比。<br>
<sub>Runtime gave Skydive a real robot arm and asked it to draw an elephant's trunk, which took 106 seconds, and compares it with humans, GPT-6 Astra and imitation learning.</sub><br>
<a href="https://x.com/runtimesi">@runtimesi</a>
<br><a href="https://x.com/runtimesi/status/2132733325467082883">原帖</a> · 2026-12-15
</td>
</tr>
<tr>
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
<td width="33%" valign="top">
<a id="x-walk-and-move-a-bottle-with-g1-b4cd8027"></a>
<a href="https://x.com/Shi_Soul/status/2132712395860762666"><img src="assets/previews/x-walk-and-move-a-bottle-with-g1-b4cd8027.gif" width="240" alt="用键盘指挥仿真中的 G1 人形机器人"></a><br>
<b><a href="https://x.com/Shi_Soul/status/2132712395860762666">用键盘指挥仿真中的 G1 人形机器人</a></b><br>
作者说在自己以前的仿真环境里，Skydive 通过键盘控制仿真 G1 的行走速度和手臂动作，行走由强化学习策略执行，手部由逆运动学控制。作者承认“彻底解决人形移动操作”的说法有点标题党。<br>
<sub>The author says Skydive controls a simulated G1's walking velocity and arm movements via keyboard, with an RL policy for locomotion and IK for hand control, in an older sim setup…</sub><br>
<a href="https://x.com/Shi_Soul">@Shi_Soul</a>
<br><a href="https://x.com/Shi_Soul/status/2132712395860762666">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 23 条](works/cases-robotics.zh-CN.md)

<a id="official"></a>

## 官方资源

OpenAI 自己的页面与官方帖。 这里先列 5 条，共 5 条。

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
<td width="33%" valign="top"></td>
</tr>
</table>

[全部 5 条](works/official.zh-CN.md)

<a id="getting-started"></a>

### 入门与设置

开通、权限与第一次使用。 这里先列 4 条，共 4 条。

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
<a id="official-learn-skydive"></a>
<a href="https://learn.chatgpt.com/docs/features/skydive"><img src="https://learn.chatgpt.com/og/docs/features/skydive.png" width="240" alt="ChatGPT Learn 上的 Skydive 文档"></a><br>
<b><a href="https://learn.chatgpt.com/docs/features/skydive">ChatGPT Learn 上的 Skydive 文档</a></b><br>
产品文档，介绍使用条件、所需权限（屏幕录制、控制电脑、麦克风）、首次使用步骤、语音模式，以及如何打断或引导 Skydive。需要 macOS 26 或更高版本。<br>
<sub>Product docs covering access rules, required permissions (screen recording, control, microphone), the first-run steps, voice mode, and interrupting or steering Skydive. Requires m…</sub><br>
<a href="https://openai.com">@OpenAI</a>
<br><a href="https://learn.chatgpt.com/docs/features/skydive">原帖</a> · 2026-12-14
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="official-help-mac"></a>
<p><em>无静帧预览</em></p>
<b><a href="https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac">在 Mac 上使用 Skydive（OpenAI 帮助中心）</a></b><br>
帮助中心指南：Skydive 能看到和操作什么、如何停止、可用范围（macOS 26 及以上，Plus 不含，Windows 暂不支持），以及它发送消息或分享敏感信息前的注意事项。<br>
<sub>Help Center guide: what Skydive can see and control, how to stop it, availability (macOS 26+, not Plus, not Windows yet), and safety notes before it sends messages or shares sensi…</sub><br>
<a href="https://openai.com">@OpenAI</a>
<br><a href="https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top"></td>
</tr>
</table>

[全部 4 条](works/getting-started.zh-CN.md)

<a id="tutorials"></a>

## 教程与指南

教程与上手指南。 这里先列 9 条，共 15 条。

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
<a id="x-make-a-six-page-guide-to-the-tool-itself-b2152f67"></a>
<a href="https://x.com/ario/status/2132622350202122562"><img src="assets/previews/x-make-a-six-page-guide-to-the-tool-itself-b2152f67.gif" width="240" alt="免手操作制作一份六页的 Skydive 指南"></a><br>
<b><a href="https://x.com/ario/status/2132622350202122562">免手操作制作一份六页的 Skydive 指南</a></b><br>
作者向 Skydive 询问它如何工作、如何使用，然后在多显示器环境下免手操作制作了一份指南和这条帖子，并认为它在无障碍方面潜力很大。<br>
<sub>The author asked Skydive how it works and how to use it, then made a guide and the post hands-free across a multi-monitor setup, and sees big accessibility benefits.</sub><br>
<a href="https://x.com/ario">@ario</a>
<br><a href="https://x.com/ario/status/2132622350202122562">原帖</a> · 2026-12-14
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
<tr>
<td width="33%" valign="top">
<a id="tutorial-eddie-ai-skydive-video-editing"></a>
<a href="https://www.heyeddie.ai/learn/eddie/chatgpt-skydive-video-editing"><img src="https://www.heyeddie.ai/og/learn__eddie__chatgpt-skydive-video-editing.png" width="240" alt="用 Skydive 剪视频：设置方法、示例提示词与局限"></a><br>
<b><a href="https://www.heyeddie.ai/learn/eddie/chatgpt-skydive-video-editing">用 Skydive 剪视频：设置方法、示例提示词与局限</a></b><br>
剪辑工具厂商 Eddie AI 的教程，包含设置、安全准备，以及适用于 Premiere Pro、DaVinci Resolve 和 Final Cut Pro 的提示词。文中注明多数提示词尚未实测，且内容早于 Windows 版发布。<br>
<sub>A guide from Eddie AI, an editing-tool maker, with setup, safety steps and prompts for Premiere Pro, DaVinci Resolve and Final Cut Pro. Most prompts are marked as untested, and it…</sub><br>
<a href="https://www.heyeddie.ai/authors/fahad-ahmed">@Fahad Ahmed</a>
<br><a href="https://www.heyeddie.ai/learn/eddie/chatgpt-skydive-video-editing">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="guide-techrabbit-skydive-mac-tutorial-zh"></a>
<a href="https://www.techrabbit.biz/50922"><img src="https://www.techrabbit.biz/wp-content/uploads/2026/12/chatgpt-skydive.png" width="240" alt="ChatGPT Skydive 完整实测教学：动手代操与画圈教学双模式指南"></a><br>
<b><a href="https://www.techrabbit.biz/50922">ChatGPT Skydive 完整实测教学：动手代操与画圈教学双模式指南</a></b><br>
繁体中文完整实测教学，详解 macOS 端 Skydive 的“帮我做”与“画圈教我做”两种用法、权限配置、Pro/Business 门槛及共享额度省流技巧。<br>
<sub>Traditional Chinese hands-on tutorial covering Skydive setup on macOS, the difference between hands-on execution and on-screen circle coaching, plan requirements, and shared quota…</sub><br>
<a href="https://www.techrabbit.biz/50922/">@Eason (科技兔)</a>
<br><a href="https://www.techrabbit.biz/50922">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-planktonlab-windows-skydive-starter-21343354"></a>
<a href="https://x.com/plankton_lab/status/2134335442569052237"><img src="https://pbs.twimg.com/media/HZ6uUK1aUAAhiZ0.png" width="240" alt="ChatGPT Windows 版 Skydive 初体验与零基础上手教程（含 Plus 限时体验）"></a><br>
<b><a href="https://x.com/plankton_lab/status/2134335442569052237">ChatGPT Windows 版 Skydive 初体验与零基础上手教程（含 Plus 限时体验）</a></b><br>
Windows 版 Skydive 推送后的中文零基础上手长文：详述桌面客户端更新、Windows/Mac 系统权限开启步骤，以及 Plus 用户每周 1 小时限时体验资格说明。<br>
<sub>Step-by-step Chinese starter guide written after the Windows rollout: updating the ChatGPT desktop app on Windows 10/11 or macOS 26+, granting screen and microphone permissions, a…</sub><br>
<a href="https://x.com/plankton_lab">@plankton_lab</a>
<br><a href="https://x.com/plankton_lab/status/2134335442569052237">原帖</a> · 2026-12-19
</td>
</tr>
</table>

[全部 15 条](works/tutorials.zh-CN.md)

<a id="prompts"></a>

## 提示词与语音指令

公开的提示词或语音指令。 这里先列 9 条，共 14 条。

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
<a id="x-seeedstudio-sensecraft-real-robot-arm-fruit-21350124"></a>
<a href="https://x.com/seeedstudio/status/2135012427896910042"><img src="assets/previews/x-seeedstudio-sensecraft-real-robot-arm-fruit-21350124.gif" width="240" alt="Skydive 通过 SenseCraft Robotics 远程操控真实机械臂放水果"></a><br>
<b><a href="https://x.com/seeedstudio/status/2135012427896910042">Skydive 通过 SenseCraft Robotics 远程操控真实机械臂放水果</a></b><br>
Seeed Studio 让 Skydive 通过自家网页遥操作平台控制真实机械臂，用一句提示把红色水果放进黄色篮子。帖子附有在线演示和 Wiki。<br>
<sub>Seeed Studio has Skydive drive a real robotic arm through its web-based teleoperation platform to place a red fruit in a yellow basket from one prompt. The post links a live demo…</sub><br>
<a href="https://x.com/seeedstudio">@seeedstudio</a>
<br><a href="https://x.com/seeedstudio/status/2135012427896910042">原帖</a> · 2026-12-21
<details><summary>提示词</summary><p>Put the red fruit in the yellow basket.</p></details>
</td>
</tr>
<tr>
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
<td width="33%" valign="top">
<a id="x-ask-for-a-status-check-across-chats-every-30-seconds-3c7d99e7"></a>
<a href="https://x.com/kawaseaoi_AI/status/2132719325933129858"><img src="https://pbs.twimg.com/media/HZjw1MxakAAEhYP.jpg" width="240" alt="在屏幕上显示进度、标记点击位置和后台处理多任务的指令"></a><br>
<b><a href="https://x.com/kawaseaoi_AI/status/2132719325933129858">在屏幕上显示进度、标记点击位置和后台处理多任务的指令</a></b><br>
日本作者列出几条体验不错的指令：把请求内容以文字显示在屏幕上并持续更新各项进度、在点击的位置画圈、在后台执行多个请求并每 30 秒巡查各个会话确认进度。配图还补充了：稍离开一些用语音指示、让 Skydive 用声音告知点击位置、用 ○ 和 × 显示操作成败、通过 VoiceOver 听取触摸到的项目，以及持续在画面上显示进度。<br>
<sub>The Japanese author lists instructions that worked well: show the request as on-screen text and keep updating progress, circle where it clicked, and run several requests in the ba…</sub><br>
<a href="https://x.com/kawaseaoi_AI">@kawaseaoi_AI</a>
<br><a href="https://x.com/kawaseaoi_AI/status/2132719325933129858">原帖</a> · 2026-12-15
<details><summary>提示词</summary><p>原作者 @kawaseaoi_AI 在帖中列出的指令（日文原文）：<br>・依頼した内容を画面にテキストで表示して、各作業の進捗を常時更新して<br>・クリックした場所に丸印をつけて<br>・複数の依頼をバックグラウンドで実行して、30秒ごとに各チャットを巡回して進捗を確認して<br><br>原帖配图中的其余做法（日文原文，作者的说明）：<br>・少し離れて声で指示：iPadでPCの画面を見ながら、PCにつないだイヤホンのマイクで指示を出す。<br>・SkydiveからChatGPTへ：SkydiveがChatGPTを操作し、クリックした場所を声で知らせるように指示を送る。<br>・○×で操作の成否を表示：成功なら○、失敗なら×を画面に表示。<br>・VoiceOverで読み上げ：タッチした項目をイヤホンで聞ける。<br>・進捗を画面に出し続ける：今どの作業が進んでいるか、画面に常に表示するようSkydiveに依頼。</p></details>
</td>
<td width="33%" valign="top">
<a id="x-hyperkey-shortcuts-in-custom-instructions"></a>
<a href="https://x.com/nathanclark/status/2132602675497976275"><img src="https://pbs.twimg.com/media/HZiGwiBaIAAPpeu.jpg" width="240" alt="把 Hyper 键应用快捷键写进 Skydive 自定义指令"></a><br>
<b><a href="https://x.com/nathanclark/status/2132602675497976275">把 Hyper 键应用快捷键写进 Skydive 自定义指令</a></b><br>
作者让 Skydive 把自己的 Hyper 键快捷键写进自定义指令，这样它可以直接打开和切换常用应用。截图中还写明不要打开信息和照片应用，也不要动照片图库。<br>
<sub>The author had Skydive add their Hyper key shortcuts to its custom instructions, so it can open and switch between frequently used apps directly. The screenshot also says never to…</sub><br>
<a href="https://x.com/nathanclark">@nathanclark</a>
<br><a href="https://x.com/nathanclark/status/2132602675497976275">原帖</a> · 2026-12-14
<details><summary>提示词</summary><p>Custom instructions shown by @nathanclark in the post screenshot (original English):<br>never open messages or photos apps. never mess with my photos library.<br><br>Raycast Hyper key shortcuts (Hyper = Control+Option+Command+Shift): 1 = 1Password; C = ChatGPT; D = Dia; F = Fantastical; G = Ghostty; B = Grok Bot; N = Notion; S = Slack; 3 = T3 Code (Nightly); T = Things; A = AI Chat; O = Open OmniViewer; E = Quit OmniViewer. Use these where appropriate.</p></details>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="tool-skydive-robot-use"></a>
<a href="https://github.com/MuQY1818/Skydive-Robot-Use"><img src="https://raw.githubusercontent.com/MuQY1818/Skydive-Robot-Use/main/screenshots/blocks.png" width="240" alt="Skydive-Robot-Use：方块分拣和开微波炉门的提示词"></a><br>
<b><a href="https://github.com/MuQY1818/Skydive-Robot-Use">Skydive-Robot-Use：方块分拣和开微波炉门的提示词</a></b><br>
一个 MuJoCo Panda 仿真项目，为人和 Skydive 这类桌面智能体提供同一套控制面板，包含两个任务和作者为 Skydive 编写的提示词。下方附方块分拣提示词。<br>
<sub>A MuJoCo Panda simulation with control panels for humans and desktop agents such as Skydive, with two tasks and the prompts the author wrote for Skydive. The block-sorting prompt…</sub><br>
<a href="https://github.com/MuQY1818">@MuQY1818</a>
<br><a href="https://github.com/MuQY1818/Skydive-Robot-Use">原帖</a> · <a href="https://github.com/MuQY1818/Skydive-Robot-Use/blob/main/prompts/microwave.txt">演示</a> · 2026-12-15
<details><summary>提示词</summary><p>作者 MuQY1818 在仓库 prompts/blocks.txt 中给出的提示词（中文原文）：<br>请在 Panda 变步长控制窗口里，把橙色方块放进绿色方框，把蓝色方块放进黄色方框。两个方块都完全落在各自的方框内、夹爪松开并抬起后停止，保留现场。<br><br>只看全景和腕部相机及界面反馈，只操作控制面板或对应快捷键。不要打开文件、终端、日志或其他工具。相机画面只读。每次指令执行完再观察，根据实际结果调整动作。遇到边界时换方向或减小步长。不要重置。</p></details>
</td>
<td width="33%" valign="top">
<a id="prompts-openskydivehub-library"></a>
<a href="https://openskydivehub.com/prompts"><img src="https://img.openskydivehub.com/s_4f0x2w6p594u4s/share.893468c4d0.png" width="240" alt="OpenSkydiveHub 提示词库：25+ 条带安全边界的语音、教学标注与静默指令"></a><br>
<b><a href="https://openskydivehub.com/prompts">OpenSkydiveHub 提示词库：25+ 条带安全边界的语音、教学标注与静默指令</a></b><br>
精选 25+ 条 Skydive 语音、Show Mode 与静默命令模板，统一采用「明确范围 + 只读/草稿边界 + 停止触发词（Confirm / 双击 Esc）」结构，减少误点并节省每周配额。<br>
<sub>Curated prompt library of 25+ voice, Show Mode, and silent commands structured with explicit scope, read-only/draft-only boundaries, and stop triggers (Confirm / Esc×2) to avoid m…</sub><br>
<a href="https://openskydivehub.com">@OpenSkydiveHub</a>
<br><a href="https://openskydivehub.com/prompts">原帖</a> · 2026-12-18
</td>
<td width="33%" valign="top">
<a id="x-esorhjy-windows-slides-sheets-evernote-sop-21344281"></a>
<a href="https://x.com/esorhjy/status/2134428112540803440"><img src="assets/previews/x-esorhjy-windows-slides-sheets-evernote-sop-21344281.gif" width="240" alt="7 分钟 Windows 办公全流程实测：表格枢轴教学、简报智能回退原稿与 Evernote 生成 SOP"></a><br>
<b><a href="https://x.com/esorhjy/status/2134428112540803440">7 分钟 Windows 办公全流程实测：表格枢轴教学、简报智能回退原稿与 Evernote 生成 SOP</a></b><br>
7 分钟 Windows 实录演示：涵盖 Google 表格枢轴分析表教学、中文口述改 Google 简报（改坏后要求恢复时 Skydive 自主找到原稿贴回）、双窗口并排，以及观察作者操作 Evernote 自动整理教学 SOP 并实测额度消耗。<br>
<sub>Seven-minute Chinese hands-on Windows demo covering Google Sheets pivot-table coaching, voice-directed Google Slides edits where Skydive automatically recovers an earlier slide fr…</sub><br>
<a href="https://x.com/esorhjy">@esorhjy</a>
<br><a href="https://x.com/esorhjy/status/2134428112540803440">原帖</a> · 2026-12-19
<details><summary>提示词</summary><p>算了，回到最原本的版本。</p></details>
</td>
</tr>
</table>

[全部 14 条](works/prompts.zh-CN.md)

<a id="failures-limits"></a>

### 失败案例与限制

失败案例、额度与能力边界。 这里先列 9 条，共 28 条。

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
<a id="x-build-a-beat-without-touching-the-piano-roll-13c4412c"></a>
<a href="https://x.com/jadenarthurgray/status/2132615112842436676"><img src="assets/previews/x-build-a-beat-without-touching-the-piano-roll-13c4412c.gif" width="240" alt="用语音在 FL Studio 做节拍，比亲手操作慢"></a><br>
<b><a href="https://x.com/jadenarthurgray/status/2132615112842436676">用语音在 FL Studio 做节拍，比亲手操作慢</a></b><br>
这位音乐人只用语音在 FL Studio 做节拍，但觉得自己动手更快，部分原因是许多靠手感和耳朵记住的操作一时叫不出名字。他认为它有潜力作为学习工具或一起碰撞想法的伙伴。<br>
<sub>The musician made a beat in FL Studio using only voice, but found it quicker to do it themselves, partly because many actions they know by muscle and ear memory were hard to name.…</sub><br>
<a href="https://x.com/jadenarthurgray">@jadenarthurgray</a>
<br><a href="https://x.com/jadenarthurgray/status/2132615112842436676">原帖</a> · 2026-12-14
</td>
<td width="33%" valign="top">
<a id="x-draft-a-message-to-someone-else-s-live-skydive-session-141aa3f5"></a>
<a href="https://x.com/argofowl/status/2132587383703117961"><img src="assets/previews/x-draft-a-message-to-someone-else-s-live-skydive-session-141aa3f5.gif" width="240" alt="演示很快，但用了约 19 分钟就消耗约 7% 的每周额度"></a><br>
<b><a href="https://x.com/argofowl/status/2132587383703117961">演示很快，但用了约 19 分钟就消耗约 7% 的每周额度</a></b><br>
作者分享 Skydive 速度的小演示，从 X 转到一个 YouTube 直播，但表示在 200 美元档套餐上用了约 19 分钟，就消耗了约 7% 的每周用量。<br>
<sub>The author shares a short demo of Skydive's speed, moving from X to a YouTube live stream, but says about 19 minutes of use consumed about 7% of the weekly usage on their $200 pla…</sub><br>
<a href="https://x.com/argofowl">@argofowl</a>
<br><a href="https://x.com/argofowl/status/2132587383703117961">原帖</a> · 2026-12-14
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-singulantchain-stop-not-permission-boundary-21344820"></a>
<a href="https://x.com/SingulantChain/status/2134482040162779350"><img src="https://pbs.twimg.com/media/HZ8z9trXsAABCk9.jpg" width="240" alt="安全边界反思：“随时可停止”并不等于桌面 Agent 的权限隔离"></a><br>
<b><a href="https://x.com/SingulantChain/status/2134482040162779350">安全边界反思：“随时可停止”并不等于桌面 Agent 的权限隔离</a></b><br>
针对 Skydive 登陆 Windows 的安全评论：桌面级 Agent 默认继承所有已登录应用的会话权限，仅靠人工肉眼盯屏与“随时停止”并不能替代真正的权限边界。<br>
<sub>Security analysis pointing out that as Skydive rolls out to Windows for Plus and Business Standard users, a live desktop agent inherits every logged-in app session and human super…</sub><br>
<a href="https://x.com/SingulantChain">@SingulantChain</a>
<br><a href="https://x.com/SingulantChain/status/2134482040162779350">原帖</a> · 2026-12-20
</td>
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
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-mark-three-types-of-callout-on-a-two-page-engineering-drawin-81c4941d"></a>
<a href="https://x.com/shin1_0308/status/2132829740931449000"><img src="assets/previews/x-mark-three-types-of-callout-on-a-two-page-engineering-drawin-81c4941d.gif" width="240" alt="在模拟图纸上做标记：仍比手动慢"></a><br>
<b><a href="https://x.com/shin1_0308/status/2132829740931449000">在模拟图纸上做标记：仍比手动慢</a></b><br>
日本作者测试在模拟图纸上做标记，说自己动手仍然更快，不过浏览操作非常快。作者喜欢它在屏幕上画箭头和显示文字，但发现它无法接续 Codex 的对话，有时会把之前和当前的对话混在一起。<br>
<sub>The Japanese author tested marking a mock drawing and says they are still faster by hand, though browsing is very fast. They like the on-screen arrows and text, but found Skydive…</sub><br>
<a href="https://x.com/shin1_0308">@shin1_0308</a>
<br><a href="https://x.com/shin1_0308/status/2132829740931449000">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-lane-keeping-with-six-camera-views-11507be2"></a>
<a href="https://x.com/MFrancis107/status/2132910988781367302"><img src="assets/previews/x-lane-keeping-with-six-camera-views-11507be2.gif" width="240" alt="用快捷键驾驶模拟器：很难保持在车道内"></a><br>
<b><a href="https://x.com/MFrancis107/status/2132910988781367302">用快捷键驾驶模拟器：很难保持在车道内</a></b><br>
Michael Francis 让 Astra 搭建驾驶模拟器，让 Skydive 通过快捷键控制车辆。表现尚可，但非常不擅长保持在车道内。<br>
<sub>Michael Francis had Astra build a driving simulator and let Skydive control the car with hotkeys. It did okay, but was very bad at staying in its lane.</sub><br>
<a href="https://x.com/MFrancis107">@MFrancis107</a>
<br><a href="https://x.com/MFrancis107/status/2132910988781367302">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-keep-up-with-a-moving-snake-3341ec22"></a>
<a href="https://x.com/a_uselis/status/2132728311348330811"><img src="assets/previews/x-keep-up-with-a-moving-snake-3341ec22.gif" width="240" alt="还不能实时玩贪吃蛇，解数独时去找了在线求解器"></a><br>
<b><a href="https://x.com/a_uselis/status/2132728311348330811">还不能实时玩贪吃蛇，解数独时去找了在线求解器</a></b><br>
作者说 Skydive 还不能实时玩贪吃蛇，但对它能操作网页和解数独感到惊讶，不过它选择去 Google 找在线求解器。片段为两倍速。<br>
<sub>The author says Skydive can't play Snake in real time yet, but was surprised it could interact with pages and solve Sudoku, though it chose to Google a web solver. The clip is at…</sub><br>
<a href="https://x.com/a_uselis">@a_uselis</a>
<br><a href="https://x.com/a_uselis/status/2132728311348330811">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 28 条](works/failures-limits.zh-CN.md)

<a id="reviews-comparisons"></a>

### 评测与对比

评测与和其他 computer use 的对比。 这里先列 9 条，共 34 条。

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
<tr>
<td width="33%" valign="top">
<a id="x-correct-the-color-of-a-cat-mid-edit-243ea002"></a>
<a href="https://x.com/CarolMonroe/status/2132719276532412538"><img src="assets/previews/x-correct-the-color-of-a-cat-mid-edit-243ea002.gif" width="240" alt="评测：Skydive 既能代做，也能教你自己做"></a><br>
<b><a href="https://x.com/CarolMonroe/status/2132719276532412538">评测：Skydive 既能代做，也能教你自己做</a></b><br>
Carol Monroe 的简短评测：她最喜欢 Skydive 既能替你做事，也能教你自己做，可以边做边讲，或回放刚才的操作。她喜欢能直接 AirDrop 到 iPhone、速度很快、帮她整理 1,000 个终端窗口，以及在 Lightroom 修图。<br>
<sub>Carol Monroe's short review: her favorite thing is that Skydive can do things for you and teach you how to do them, by explaining as it goes or replaying what it did. She liked Ai…</sub><br>
<a href="https://x.com/CarolMonroe">@CarolMonroe</a>
<br><a href="https://x.com/CarolMonroe/status/2132719276532412538">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-sherechozhe-webrtc-perception-loop-21335903"></a>
<a href="https://x.com/SherechoZhe/status/2133590310177632678"><img src="assets/previews/x-sherechozhe-webrtc-perception-loop-21335903.gif" width="240" alt="深度解析：Skydive 如何用 ScreenCaptureKit + WebRTC 实时视频流追上变化的屏幕"></a><br>
<b><a href="https://x.com/SherechoZhe/status/2133590310177632678">深度解析：Skydive 如何用 ScreenCaptureKit + WebRTC 实时视频流追上变化的屏幕</a></b><br>
中文技术拆解与视频演示：剖析 Skydive 如何从旧版「截屏—点击」转向基于 ScreenCaptureKit 与 WebRTC 的连续音视频流，并结合 Mac 客户端逆向分析帧时间戳同步机制。<br>
<sub>Chinese technical breakdown and video explaining how Skydive replaces screenshot-and-click loops with continuous ScreenCaptureKit video and audio over WebRTC, plus frame-timestamp…</sub><br>
<a href="https://x.com/SherechoZhe">@SherechoZhe</a>
<br><a href="https://x.com/SherechoZhe/status/2133590310177632678">原帖</a> · 2026-12-17
</td>
<td width="33%" valign="top">
<a id="x-review-unfinished-tickets-in-place-15eb9508"></a>
<a href="https://x.com/theaaron/status/2132700600861417835"><img src="assets/previews/x-review-unfinished-tickets-in-place-15eb9508.gif" width="240" alt="原速测速，包括复盘 Linear 中未完成的工作"></a><br>
<b><a href="https://x.com/theaaron/status/2132700600861417835">原速测速，包括复盘 Linear 中未完成的工作</a></b><br>
作者原速录下 Skydive，只对部分屏幕做了模糊处理，称它是最像 Jarvis 的电脑使用方式，比 Codex 的电脑操作快得多，不过它浏览和搜索的方式有些古怪。片段中它复盘 Linear 里剩余的工作，把待检查项和可展示的工作分开。<br>
<sub>The author recorded Skydive in real time, blurring parts of the screen, and says it feels the most Jarvis-like and exponentially faster than Codex computer use, though it navigate…</sub><br>
<a href="https://x.com/theaaron">@theaaron</a>
<br><a href="https://x.com/theaaron/status/2132700600861417835">原帖</a> · 2026-12-15
</td>
</tr>
</table>

[全部 34 条](works/reviews-comparisons.zh-CN.md)

<a id="tools-alternatives"></a>

### 开源替代品与工具

开源替代品与周边工具。 这里先列 9 条，共 25 条。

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
<a id="x-read-on-screen-replies-aloud-cd531434"></a>
<a href="https://x.com/BenjaminBadejo/status/2132640651036512478"><img src="assets/previews/x-read-on-screen-replies-aloud-cd531434.gif" width="240" alt="Skydive Speech：把 Skydive 的回复朗读出来的免费工具"></a><br>
<b><a href="https://x.com/BenjaminBadejo/status/2132640651036512478">Skydive Speech：把 Skydive 的回复朗读出来的免费工具</a></b><br>
由于 Skydive 本身不会朗读回复，Benjamin Badejo 用 Codex 做了“Skydive Speech”，并表示会作为免费工具分享。视频中出现的一个问题后来已修复。<br>
<sub>Because Skydive does not natively speak its replies aloud, Benjamin Badejo used Codex to build “Skydive Speech” and says he will share it as a free tool. A bug seen in the video h…</sub><br>
<a href="https://x.com/BenjaminBadejo">@BenjaminBadejo</a>
<br><a href="https://x.com/BenjaminBadejo/status/2132640651036512478">原帖</a> · 2026-12-15
</td>
<td width="33%" valign="top">
<a id="x-cloudy-for-mac-background-4-apps-21335635"></a>
<a href="https://x.com/DeadlyR3309/status/2133563588958880098"><img src="assets/previews/x-cloudy-for-mac-background-4-apps-21335635.gif" width="240" alt="Cloudy for Mac：支持本地模型、MCP 与 4 应用后台并行的开源 Skydive 替代品"></a><br>
<b><a href="https://x.com/DeadlyR3309/status/2133563588958880098">Cloudy for Mac：支持本地模型、MCP 与 4 应用后台并行的开源 Skydive 替代品</a></b><br>
面向 Mac 的开源 Skydive 替代工具，支持本地 AI 与 MCP，可同时在最多 4 个应用窗口中后台执行任务，不抢占用户自己的鼠标指针。<br>
<sub>Reverse-engineered macOS alternative to Skydive supporting local AI, MCP, and background tasks across up to four apps simultaneously while leaving your mouse cursor free.</sub><br>
<a href="https://x.com/DeadlyR3309">@DeadlyR3309</a>
<br><a href="https://x.com/DeadlyR3309/status/2133563588958880098">原帖</a> · <a href="https://cloudy-for-mac.netlify.app/">演示</a> · 2026-12-17
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="x-pixelzen-an-open-source-skydive-alternative-built-with-skydi-44f86ff8"></a>
<a href="https://x.com/hpx1107/status/2133195661785137527"><img src="assets/previews/x-pixelzen-an-open-source-skydive-alternative-built-with-skydi-44f86ff8.gif" width="240" alt="Pixelzen：用 Skydive 逆向做出的开源替代品"></a><br>
<b><a href="https://x.com/hpx1107/status/2133195661785137527">Pixelzen：用 Skydive 逆向做出的开源替代品</a></b><br>
作者称自己用 OpenAI Skydive 逆向了 Skydive，做出名为 Pixelzen 的开源替代品，可使用已有的 ChatGPT 或 Claude 套餐。帖子称用户开口说话，它会看屏幕，并在话说完之前就开始操作。<br>
<sub>The author says they used OpenAI Skydive to reverse engineer Skydive and built an open-source alternative called Pixelzen, which runs on an existing ChatGPT or Claude plan. The po…</sub><br>
<a href="https://x.com/hpx1107">@hpx1107</a>
<br><a href="https://x.com/hpx1107/status/2133195661785137527">原帖</a> · 2026-12-16
</td>
<td width="33%" valign="top">
<a id="x-singhgagan-llynx-voice-widget-for-skydive-21351041"></a>
<a href="https://x.com/singhgagan/status/2135104146470797418"><img src="assets/previews/x-singhgagan-llynx-voice-widget-for-skydive-21351041.gif" width="240" alt="用 Llynx 小组件给 Skydive 配上声音"></a><br>
<b><a href="https://x.com/singhgagan/status/2135104146470797418">用 Llynx 小组件给 Skydive 配上声音</a></b><br>
作者演示一个把 Skydive 接入自家语音 AI 平台 Llynx 的小组件，让它能开口说话。作者称正在开源，帖子正文没有给出仓库链接。<br>
<sub>The author demos a widget that connects Skydive to their voice AI platform, Llynx, so it can speak. They say the widget is being open-sourced; the post text gives no repository li…</sub><br>
<a href="https://x.com/singhgagan">@singhgagan</a>
<br><a href="https://x.com/singhgagan/status/2135104146470797418">原帖</a> · 2026-12-21
</td>
<td width="33%" valign="top">
<a id="tool-blueski-macos"></a>
<a href="https://github.com/gvbytes/BlueSki"><img src="https://pbs.twimg.com/tweet_video_thumb/HZwqIw3aoAEPSpf.jpg" width="240" alt="BlueSki：仅约 9 MB 的 Swift + Rust 原生 macOS 开源 Skydive 替代品"></a><br>
<b><a href="https://github.com/gvbytes/BlueSki">BlueSki：仅约 9 MB 的 Swift + Rust 原生 macOS 开源 Skydive 替代品</a></b><br>
基于 Swift 与 Rust 原生构建的免费开源 macOS 替代品，按住 Option+Space 即可语音操控，支持 Codex、Claude Code、Gemini Live、Ollama 及本地 Apple Intelligence。<br>
<sub>Free, open-source macOS voice-and-screen agent built natively in Swift and Rust; hold Option+Space to talk, supporting Codex, Claude Code, Gemini Live, Ollama, and local Apple Int…</sub><br>
<a href="https://github.com/gvbytes">@gvbytes</a>
<br><a href="https://github.com/gvbytes/BlueSki">原帖</a> · 2026-12-17
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="tool-droidrun-ios-autopilot"></a>
<a href="https://github.com/droidrun/ios-autopilot"><img src="https://pbs.twimg.com/media/HaFemY9bUAA0WF6.jpg" width="240" alt="Autopilot：在 iPhone 和 iPad 上使用 ChatGPT Skydive 会话"></a><br>
<b><a href="https://github.com/droidrun/ios-autopilot">Autopilot：在 iPhone 和 iPad 上使用 ChatGPT Skydive 会话</a></b><br>
一款开源应用：你说话，ChatGPT 查看 iPhone 或 iPad 屏幕并代为点按和输入。需要一次性的开发者配对（iOS 27 之前需借助 Mac），作者称无需越狱。<br>
<sub>An open-source app that lets ChatGPT see an iPhone or iPad screen, tap and type while you talk. It needs a one-time developer pairing (from a Mac before iOS 27); its author says n…</sub><br>
<a href="https://github.com/droidrun">@droidrun</a>
<br><a href="https://github.com/droidrun/ios-autopilot">原帖</a> · <a href="https://x.com/Rasul_/status/2135092336044683705">演示</a> · 2026-12-21
</td>
<td width="33%" valign="top">
<a id="tool-mobile-dive-ios"></a>
<a href="https://github.com/PallavAg/mobile-dive"><img src="assets/previews/tool-mobile-dive-ios.gif" width="240" alt="mobile-dive：在 iPhone 本机独立运行的开源 Skydive 语音控屏应用"></a><br>
<b><a href="https://github.com/PallavAg/mobile-dive">mobile-dive：在 iPhone 本机独立运行的开源 Skydive 语音控屏应用</a></b><br>
独立 iOS 应用，在 iPhone 本机连接 ChatGPT Skydive，支持设备端配对、实时屏幕共享与触控。README 写明无需桌面中继；需 iOS 27 或更高版本、开发者模式，以及具备 Skydive 权限的 ChatGPT 账号。<br>
<sub>Independent iOS app that connects to ChatGPT Skydive on the iPhone itself, with on-device pairing, live screen sharing and touch control. The README says there is no desktop relay…</sub><br>
<a href="https://github.com/PallavAg">@PallavAg</a>
<br><a href="https://github.com/PallavAg/mobile-dive">原帖</a> · <a href="https://x.com/pallavmac/status/2135160371736670487">演示</a> · 2026-12-21
</td>
<td width="33%" valign="top">
<a id="tool-ripcord-wake-word"></a>
<a href="https://ripcordlabs.app/"><img src="assets/previews/tool-ripcord-wake-word.gif" width="240" alt="Ripcord：用“Hey Computer”唤醒 Mac 上的 Skydive"></a><br>
<b><a href="https://ripcordlabs.app/">Ripcord：用“Hey Computer”唤醒 Mac 上的 Skydive</a></b><br>
适用于 macOS 26 及以上的免费应用，可用唤醒词启动 Skydive。开启“Save tokens”后，闲置约 30 秒会自动挂断。<br>
<sub>A free app for macOS 26+ that starts Skydive with a wake word. Its “Save tokens” option hangs up after about 30 idle seconds.</sub><br>
<a href="https://x.com/falling_duke">@falling_duke</a>
<br><a href="https://ripcordlabs.app/">原帖</a> · <a href="https://x.com/falling_duke/status/2135093232753357003">演示</a> · 2026-12-21
</td>
</tr>
</table>

[全部 25 条](works/tools-alternatives.zh-CN.md)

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
