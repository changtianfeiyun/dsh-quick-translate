# 快速翻译 · Quick Translate

> DeepSeek Harness (DSH) 插件 · 借鉴有道翻译的截图 / 划词 / 取词体验
>
> 基于 [Erek 的 dsh-quick-translate](https://github.com/erek303/dsh-quick-translate)（MIT）改造，由 [changtianfeiyun](https://github.com/changtianfeiyun) 维护。

[中文](#中文说明) · [English](#english)

![快速翻译主界面（色场风格，自定义绿色主题）](docs/screenshots/main-field.png)

## 中文说明

### 它是什么

一个装进 DSH 的中英翻译面板：原文在左、译文在右，边生成边显示；不需要来回切换网页或单独安装翻译软件。默认直接使用你在 DSH「设置 › 模型」里已经配置好的模型，不需要另外填 API Key。

在此基础上，这一版把有道翻译常用的三件事搬进了 DSH：**截图翻译、划词翻译、取词翻译**，并且窗口强调色不再固定蓝色，可以自己调。

### 功能特性

- **截图翻译**：点击右上角「截图翻译」（挨着同花顺图标）或面板里的截图按钮，屏幕变暗后拖动框选区域，松手点「翻译」或按 Enter。识别出的原文进入左侧，译文在右侧流式出现；按 **Esc** 或点「取消」可随时退出截图。截图调用本机 `dsh-shot-picker` 插件抓屏。
- **划词翻译（悬浮按钮触发）**：在任意可选中文本处划选，选区旁只亮起一个圆形「译」按钮，**不点击就不会发起翻译请求**；点击按钮才弹出译文气泡。气泡头部只保留一个 **Esc** 按钮，按键盘 Esc 同样关闭气泡、收起按钮并清除选区。
- **取词翻译**：工具栏中提供「取词」开关，和「划词」一样默认开启，可随时单独关闭。选中词句后同样通过悬浮「译」按钮触发，避免误触时自动发请求。
- **窗口颜色自定义**：工具栏「窗口颜色」支持「跟随主题 / 自定义」。自定义模式下用 R / G / B 三个滑杆任意混色，用「透明度」滑杆调色面透明度（0–100%），可一键「恢复默认」。选过的颜色、透明度和模式会被记住；面板、悬浮「译」按钮和译文气泡都会跟随你的强调色，不再是固定蓝色。
- **内置免费翻译，不消耗模型积分**：
  - **微软 Bing 翻译（免费）**：调用 Bing 公开翻译接口，无需 Key。
  - **浏览器 AI 翻译（本地）**：调用 Chromium / Edge 内置 `LanguageDetector` + `Translator` API，本地模型翻译；首次使用自动下载语言包并显示进度，下载受阻或超时自动回退到 Bing。
- **流式输出**：译文边生成边显示；可按 Esc 随时中止。
- **双通道模型设置与固定模型**：在插件详情页「模型通道设置」里分别指定常规翻译模型和图片识别模型，点「保存设置」显式保存并落盘（重启 DSH 后仍生效），还可调整「截图优先本机 OCR」。设好常规翻译模型后，翻译窗口的模型下拉会自动隐藏，底部只显示当前固定模型名称，避免误切换。
- **截图 OCR 防乱码**：Windows 内置 OCR 结果经 UTF-8 文件回传（不依赖 PowerShell 控制台代码页），并在乱码比例过高时自动回退到图片识别模型。
- **截图翻译自动识别目标语言**：「自动」模式下按识别文本的汉字比例决定译成英文或中文，不再把中文截图译成中文；内置 Bing / 浏览器 AI 通道与常规翻译共用配置。
- **两套界面风格**：「纸本」手账质感与「色场」简洁色面，右上角随时切换；色场支持跟随 DSH 明暗或手动选浅色 / 深色。
- **历史与分享**：完成的翻译自动存入本机历史（最多 100 条，可搜索、回看、删除）；可把原文与译文生成竖版分享图片。

![工具栏与窗口颜色自定义](docs/screenshots/tools-color.png)

### 安装

插件以 `.tgz` 包发布在 [GitHub Releases](https://github.com/changtianfeiyun/dsh-quick-translate/releases)。

1. 从 Releases 下载最新的 `dsh-quick-translate-0.5.2.tgz`。
2. 打开 DSH「设置 › 插件 › 添加插件」，选择安装第三方插件 / 本地安装，将包路径或仓库地址填为下载的 `.tgz` 完整路径，或直接填写仓库地址：

   ```text
   https://github.com/changtianfeiyun/dsh-quick-translate
   ```

3. 按提示重启 DSH，左侧栏会出现「快速翻译」图标。

> 截图翻译依赖本机已安装的 `dsh-shot-picker` 插件提供抓屏接口；不装它时，文字翻译、划词、取词和配色仍可正常使用。Bing 与浏览器 AI 翻译为内置能力，无需额外配置。

### 使用方法

1. 点击左侧栏「快速翻译」图标打开面板。
2. 在左侧输入或粘贴原文，按 **Ctrl + Enter**（macOS 为 ⌘ + Enter）或点「翻译」。翻译方向可选英译中、中译英或「自动」。
3. 点击译文下方的模型名称切换引擎：DSH 已配置的大模型，或内置免费的「微软 Bing 翻译（免费）」「浏览器 AI 翻译（本地）」。
4. **截图翻译**：点右上角「截图翻译」→ 拖动框选区域 → 点「翻译」或按 Enter；按 **Esc** 退出。识别原文在左、译文在右。
5. **划词翻译**：划选任意文本 → 选区旁出现「译」悬浮按钮 → 点击它才翻译；按 **Esc** 关闭气泡与按钮。
6. **取词 / 窗口颜色**：点面板右上角「工具」，可开关「取词」「划词」，并在「窗口颜色」里调色、调透明度或恢复默认。
7. 「复制」复制译文；「分享图片」生成竖版分享卡片；「历史」可回看以前的翻译。

### 隐私与限制

- 使用 DSH 模型时，请求只发送给你所选的模型；使用 Bing 时原文会发送到微软翻译接口；使用浏览器 AI 时翻译在本地完成。插件本身不保存密钥，也不读取或修改你的会话。
- 内置免费接口可能受网络、服务策略或浏览器内核版本影响而不可用，此时可切回 DSH 模型或 Bing。
- 单次文字翻译约 2 万字上限；截图翻译使用视觉模型识别，需要选择支持图片输入的模型。
- 历史记录保存在本机，更换电脑或清除浏览器数据会丢失。

### 参与开发 / 问题反馈

界面与交互在 `client.js`，宿主路由与模型调用在 `index.js`。欢迎在 [Issues](https://github.com/changtianfeiyun/dsh-quick-translate/issues) 反馈问题或提交 PR。

### 许可

[MIT License](LICENSE) · 原作者 Erek，本仓库改造由 changtianfeiyun 维护。

---

## English

### What it is

A Chinese–English translation panel for DeepSeek Harness (DSH): source text on the left, streaming translation on the right. It works directly with the models you already configured in DSH under *Settings › Models*, so there is no separate API key to enter.

This edition brings the three tools people expect from Youdao into DSH — **screenshot translation, selection translation and word lookup** — and lets you customize the window accent color instead of being stuck with blue.

![Quick Translate main panel (Field skin, custom green accent)](docs/screenshots/main-field.png)

### Features

- **Screenshot translation**: click **Screenshot** in the top-right header (next to the stock icon) or the button inside the panel. The screen dims; drag to select a region, release and press **Translate** or Enter. The recognized source text fills the left pane and the translation streams on the right. Press **Esc** or **Cancel** at any time to leave the capture overlay. Capture uses the local `dsh-shot-picker` plugin.
- **Selection translation (click the floating button)**: select text anywhere. Only a small circular **译** button appears next to the selection — **no translation request is sent until you click it**. Clicking it opens a translation bubble. The bubble header has a single **Esc** button; pressing Esc on the keyboard also closes the bubble, hides the button and clears the selection.
- **Word lookup**: the Tools popup has a **Hover word** switch, enabled by default alongside **Selection** and individually switchable. Selected words or sentences are translated through the same floating button, so simply highlighting text never triggers a request by accident.
- **Custom accent color**: Tools › **Window color** offers *Follow theme* / *Custom*. Custom mode provides R / G / B sliders for any color plus an **Opacity** slider (0–100%) and a **Reset** button. Your color, opacity and mode are remembered. The panel, floating button and translation bubble all follow the accent instead of a hard-coded blue.
- **Built-in free engines (no model credits used)**:
  - **Microsoft Bing Translate (free)** — calls Bing's public translation endpoint; no key needed.
  - **Browser AI Translate (local)** — uses Chromium / Edge built-in `LanguageDetector` + `Translator` APIs. The first run downloads the language pack with visible progress; if download fails or times out it automatically falls back to Bing.
- **Streaming output** — the translation appears as it is generated; press Esc to stop.
- **Dual-channel model settings & pinned model** — pick separate models for text translation and image recognition on the plugin's settings page, then click **Save settings** to persist them across restarts; screenshot OCR-first is also configurable. Once a text translation model is pinned, the in-panel model picker is hidden and the footer shows the pinned model name only.
- **Garbled-OCR-proof screenshots** — Windows built-in OCR returns text through a UTF-8 file rather than the PowerShell console code page, and falls back to the vision model when the result looks corrupted.
- **Auto target language for screenshots** — in **Auto** mode the plugin decides between English and Chinese from the recognized text's Han-character ratio, so Chinese screenshots are no longer translated into Chinese; built-in Bing / Browser AI channels share the same configuration as text translation.
- **Two skins** — *Paper* (notebook feel) and *Field* (clean color surface), switchable in the top-right corner. Field follows DSH light/dark mode or can be forced to light or dark.
- **History & sharing** — completed translations are saved locally (up to 100 entries; search, revisit, delete). *Share image* renders the source and translation into a vertical card you can save as PNG.

![Tools popup and custom window color](docs/screenshots/tools-color.png)

### Installation

The plugin is distributed as a `.tgz` package on [GitHub Releases](https://github.com/changtianfeiyun/dsh-quick-translate/releases).

1. Download the latest `dsh-quick-translate-0.5.2.tgz` from Releases.
2. Open DSH *Settings › Plugins › Add plugin* and choose to install a third-party / local package. Enter the full path to the downloaded `.tgz`, or use the repository address directly:

   ```text
   https://github.com/changtianfeiyun/dsh-quick-translate
   ```

3. Restart DSH when prompted. A **Quick Translate** icon appears in the left sidebar.

> Screenshot translation relies on the local `dsh-shot-picker` plugin for screen capture. Without it, text translation, selection/word lookup and color customization still work. Bing and Browser AI are built in and need no configuration.

### Usage

1. Click the **Quick Translate** icon in the left sidebar.
2. Type or paste source text on the left, then press **Ctrl + Enter** (⌘ + Enter on macOS) or click **Translate**. Direction can be EN→ZH, ZH→EN or Auto.
3. Click the model name under the translation to switch engines: any DSH-configured LLM, or the built-in free **Microsoft Bing Translate (free)** / **Browser AI Translate (local)**.
4. **Screenshot translation**: click **Screenshot** → drag a region → click **Translate** or press Enter; press **Esc** to exit. Recognized text goes left, translation right.
5. **Selection translation**: highlight text → a floating **译** button appears → click it to translate; press **Esc** to dismiss the bubble and button.
6. **Tools / window color**: open **Tools** in the panel header to toggle *Hover word* and *Selection*, and adjust color, opacity or reset the accent under **Window color**.
7. **Copy** copies the translation; **Share image** creates a shareable card; **History** lets you revisit earlier translations.

### Privacy & limits

- With a DSH model, text goes only to the model you chose. With Bing, source text is sent to Microsoft's translation endpoint. Browser AI translates locally. The plugin stores no API keys and never reads or modifies your conversations.
- The free built-in endpoints depend on network access, provider policy and the browser engine; if one is unavailable, switch to a DSH model or Bing.
- Text translation accepts about 20,000 characters per request. Screenshot translation uses a vision-capable model and requires a model that accepts image input.
- History is stored locally and is lost if you switch machines or clear browser data.

### Contributing / Feedback

UI and interaction live in `client.js`; host routes and model calls live in `index.js`. Issues and PRs are welcome at [GitHub Issues](https://github.com/changtianfeiyun/dsh-quick-translate/issues).

### License

[MIT License](LICENSE) · Original work by Erek; this fork is maintained by changtianfeiyun.
