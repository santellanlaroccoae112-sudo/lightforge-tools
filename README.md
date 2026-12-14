# 光铸 LightForge · 免费极简 AI 工具站

[打开工具站](https://santellanlaroccoae112-sudo.github.io/lightforge-tools/) · [English](#lightforge-tools)

换个 AI，不用重讲项目。学个单词，今天就能用它说句话。光铸与 AI 共创的两款小工具，打开即用，无需注册，没有广告。

| 工具 | 从这里开始 |
| --- | --- |
| [ContextCard · 30 秒交接卡](https://santellanlaroccoae112-sudo.github.io/lightforge-tools/context-card.html) | 把目标、规则、进度和下一步自动整理成中英文交接卡。一键复制，换到 ChatGPT、Claude、Codex 或 Gemini 接着做。 |
| [WordWeb · 单词场景杠杆网](https://santellanlaroccoae112-sudo.github.io/lightforge-tools/wordweb.html) | 从 **run** 点到 **bus** 和 **river**，看画面、读英文释义、听美音。用 60 秒说出自己的句子，生成开口战果卡。 |

**你最近被什么小事卡住了？** 在 [GitHub Issues](https://github.com/santellanlaroccoae112-sudo/lightforge-tools/issues/new) 或 [X @chinese_local](https://x.com/chinese_local) 说说你在做什么、哪一步最费劲、希望省掉什么。选中的高频痛点，48 小时内做成免费小工具上线。公开留言请隐去个人信息。

### 隐私与静态托管

- **零跟踪**。没有分析脚本、广告或跟踪 Cookie。语言偏好、保存的交接卡和练习记录保存在当前浏览器，光铸不收集这些内容。
- GitHub Pages 和 Cloudflare Pages 可直接发布根目录，无需构建或后端。公网版 WordWeb 使用浏览器语音合成，优先选用本机美音。离线朗读需要设备已安装英语语音。
- 仅在 `localhost` 和 `127.0.0.1` 上，WordWeb 会通过 LightForge 的 `/api/tts-en` 预热并朗读。待合成的单词和例句会发送给微软语音服务，音频缓存在内存中。

## LightForge Tools

[Open the free tools](https://santellanlaroccoae112-sudo.github.io/lightforge-tools/)

Two small tools for builders and learners, made by LightForge with AI. No account, ads or setup.

| Tool | Try it |
| --- | --- |
| [ContextCard](https://santellanlaroccoae112-sudo.github.io/lightforge-tools/context-card.html) | Pack your goals, ground rules, progress and next step into an English or Chinese brief in 30 seconds. Copy it into ChatGPT, Claude, Codex or Gemini to pick up where you left off. |
| [WordWeb](https://santellanlaroccoae112-sudo.github.io/lightforge-tools/wordweb.html) | Explore how a **bus** and a **river** both **run**. Follow the pictures, read short English definitions and hear US pronunciation. Say your own sentence in 60 seconds and save it as a card. The interface is in Chinese. |

**Got a daily friction worth solving?** [Open an issue](https://github.com/santellanlaroccoae112-sudo/lightforge-tools/issues/new) or [reach out on X](https://x.com/chinese_local). Tell us what you were doing, where you got stuck and what you wish you could skip. Leave out private details. We’ll ship selected recurring requests as free tools within **48 hours**.

### Privacy and hosting

- **No tracking.** No analytics, ads or tracking cookies. Your language preference, saved cards and practice history stay in your browser. LightForge doesn’t collect them.
- Publish the root directory on GitHub Pages or Cloudflare Pages. No build or backend is required. Public WordWeb uses browser speech synthesis and prefers US voices installed on your device. Offline playback needs an installed English voice.
- Only on `localhost` and `127.0.0.1`, WordWeb uses LightForge’s `/api/tts-en` for preloading and playback. Words and example sentences are sent to Microsoft’s speech service for synthesis. Audio is cached in memory.
