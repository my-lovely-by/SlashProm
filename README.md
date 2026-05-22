## SlashProm 📖 项目简介

SlashProm 是一个面向 AI 深度用户的浏览器扩展。它通过 **斜杠命令（`/`）** 的交互方式，让你可以在 ChatGPT、Gemini 等 AI 聊天平台上，一键调用预设的提示词模板。支持变量替换、可复用文本块、收藏管理、导入导出等功能，帮助你将常用的提示词组织成一个可随时调用的个人知识库。

**核心理念：** 将重复性的提示词输入简化为一个 `/` 加上标签名，像使用命令行一样高效地与 AI 对话。

---

## ✨ 功能特性

| 功能 | 说明 |
|------|------|
| 🔤 **斜杠命令** | 在任意支持的 AI 聊天平台的输入框中输入 `/`，即可唤起命令面板，快速搜索和插入提示词。 |
| 📝 **提示词模板** | 创建和管理个人提示词库，支持自定义标题、描述和模板内容。 |
| 🔀 **变量系统** | 在模板中使用 `{{变量名}}` 语法定义占位符，插入时弹出模态框让你填写具体值，实现动态提示词生成。 |
| 🧩 **可复用文本块** | 创建可跨多个提示词复用的固定文本片段（如通用指令、常用上下文），与变量不同，文本块的值是固定的，由你统一管理。 |
| ⭐ **收藏功能** | 将常用的提示词标记为收藏，便于在命令面板中快速定位最常用的提示词。 |
| 👁️ **实时预览** | 插入前即可预览完整的提示词内容（含变量替换后的效果），确保选择正确的模板。 |
| 📦 **导入/导出** | 支持将提示词库导出为 JSON 文件进行备份，或在不同设备间迁移提示词配置。 |
| 🎨 **高亮显示** | 已插入的提示词命令和变量在输入框中以不同颜色高亮标识（蓝色表示命令，橙色表示变量），方便视觉区分。 |
| 🌗 **主题自适应** | 自动检测页面的深色/浅色主题，无缝融入各 AI 平台的界面风格。 |
| 🔧 **启用/禁用** | 可随时启用或禁用扩展，不影响正常浏览体验。 |
| 📊 **使用统计** | 内置使用次数统计，帮助你了解哪些提示词被使用最多。 |

---

## 🖥️ 演示视频

https://github.com/user-attachments/assets/cb51fa3c-1dd4-44b9-80d8-9dbb0e39a983

---

## 🌐 支持的站点

本扩展设计用于在多种 AI 聊天平台上工作。以下是目前已支持和计划支持的站点：

### ✅ 已支持

| 平台 | 地址 | 状态 |
|------|------|------|
| ChatGPT | https://chatgpt.com | ✅ 已支持 |
| Gemini | https://gemini.google.com | ✅ 已支持 |

### 🗺️ 路线图（计划支持）

| 平台 | 地址 | 状态 |
|------|------|------|
| Microsoft Copilot | https://copilot.microsoft.com | 🔜 计划中 |
| HuggingChat | https://huggingface.co/chat | 🔜 计划中 |
| Mistral Chat | https://chat.mistral.ai | 🔜 计划中 |
| Poe | https://poe.com | 🔜 计划中 |
| Perplexity AI | https://www.perplexity.ai | 🔜 计划中 |
| DeepSeek | https://chat.deepseek.com | 🔜 计划中 |
| Kimi | https://kimi.com/ | 🔜 计划中 |
| v0 | https://v0.app/ | 🔜 计划中 |
| GitHub Copilot | https://github.com/copilot/ | 🔜 计划中 |
| Grok | https://grok.com/ | 🔜 计划中 |
| Cursor Agents | https://cursor.com/agents | 🔜 计划中 |
| Claude | https://claude.ai/ | 🔜 计划中 |

> 更多平台将根据用户需求和可行性逐步添加。

---

## 🚀 安装指南

### Chromium 系浏览器（Chrome、Edge、Brave 等）

1. 从 Releases 页面下载 Chrome 版本。[点击下载](https://github.com/Ademking/SlashProm/releases/download/1.1.0/chrome-mv3-prod.zip)
2. 将下载的压缩包解压到电脑上的任意位置。
3. 打开浏览器，在地址栏输入 `chrome://extensions/` 并回车。
4. 在页面右上角启用 **"开发者模式"** 开关。
5. 点击 **"加载已解压的扩展程序"** 按钮，选择刚才解压的文件夹。
6. 扩展安装完成后即可使用。访问任意已支持的 AI 聊天平台，在输入框中输入 `/` 即可看到提示词库。

### Firefox 浏览器

1. 从 Releases 页面下载 Firefox 版本。[点击下载](https://github.com/Ademking/SlashProm/releases/download/1.1.0/firefox-mv3-prod.zip)
2. 将下载的压缩包解压到电脑上的任意位置。
3. 打开 Firefox，在地址栏输入 `about:debugging#/runtime/this-firefox` 并回车。
4. 点击 **"临时载入附加组件"** 按钮，选择解压文件夹中的 `manifest.json` 文件。
5. 扩展安装完成后即可使用。访问任意已支持的 AI 聊天平台，在输入框中输入 `/` 即可看到提示词库。

---

## 📖 使用指南

### 基本使用

1. 在支持的 AI 聊天平台（如 ChatGPT）的输入框中输入 `/`。
2. 命令面板弹出，显示你的提示词列表。
3. 输入关键词搜索或直接浏览，找到想要的提示词。
4. 按 `Enter` 键选择提示词，如果有变量会弹出变量填写框。
5. 填写变量值后确认，提示词将自动插入到输入框中。
6. 按 `Enter` 发送消息时，提示词中的命令和变量会自动替换为完整的提示词内容。

### 变量语法

在提示词模板中使用双花括号定义变量：

```
请帮我将以下内容翻译成{{语言}}：
{{内容}}
```

插入时，系统会弹出模态框让你填写"语言"和"内容"两个变量的值。

### 可复用文本块

文本块是你可以跨多个提示词复用的固定文本片段。例如，你可以创建一个"代码规范"文本块，在多个提示词中引用它，而无需每次重复粘贴。

### 收藏提示词

在命令面板中，将鼠标悬停在提示词上即可看到收藏按钮。收藏的提示词会在列表中优先显示。

---

## 📋 更新日志

### v1.1.0 (2026-05-13)

- **新增提示词预览**：用户现在可以在插入前预览包含变量的完整提示词内容，确保选择正确的模板。
- **新增导入/导出功能**：用户可以轻松地将提示词库导出为 JSON 文件进行备份，或从 JSON 文件导入提示词到新设备。
- **新增收藏系统**：用户可以将提示词标记为收藏，便于在命令面板中快速找到和使用最常用的提示词。
- **新增可复用文本块**：用户可以创建可在多个提示词中复用的文本块，节省时间并保持提示词间的一致性。文本块与变量不同，其值是固定的，由用户统一管理。可用于存储常用指令、上下文或任何需要跨提示词复用的文本片段。
- 修复了若干 Bug，新增了变量和文本块的使用说明。

### v1.0.0 (2026-05-11)

- 首次发布

---

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| [Plasmo](https://www.plasmo.com/) | 浏览器扩展开发框架 |
| [React](https://react.dev/) | UI 组件构建 |
| [TypeScript](https://www.typescriptlang.org/) | 类型安全的 JavaScript |
| [Tailwind CSS](https://tailwindcss.com/) | 样式框架 |
| [@plasmohq/storage](https://docs.plasmo.com/framework/storage) | 扩展存储管理 |

---

## 🤝 贡献指南

欢迎贡献！如果你有新功能的想法、改进意见或 Bug 修复，请：

1. Fork 本仓库
2. 创建你的特性分支（`git checkout -b feature/amazing-feature`）
3. 提交你的更改（`git commit -m 'Add some amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 开启一个 Pull Request

你也可以 [提交 Issue](https://github.com/Ademking/SlashProm/issues) 来报告 Bug 或提出功能建议。

