# 贡献指南

感谢帮忙维护 **awesome-skydive**。

## 收录什么

**真正用过 OpenAI Skydive**（ChatGPT macOS 电脑操控）的内容：演示、教程、提示词/语音指令、评测、失败案例，以及做同类事的开源工具。

## 不收录

- NSFW 或违规内容
- 纯转发 / 没有演示的引用转发
- 许愿帖
- 只是「受 Skydive 启发」、实际没用过的项目
- video.twimg.com 链接或装饰性播放标记（从 GitHub 点过去会 Unauthorized）
- 在 README 里致谢或链接其他 Skydive awesome 列表

## 字段

改 data/works.jsonl（一行一个 JSON），然后运行：

    python3 scripts/build_readme.py

必填：id、title、url、author_handle、author_url、category、description_en（尽量补 description_zh）、date、kind。

## 核实

自己打开原始链接。优先原帖。

## 许可

贡献即同意目录文本按 CC0 发布；被链接作品版权仍归原作者。
