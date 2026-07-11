# 📖 英语阅读助手 — English Reading Helper

> **轻量级单文件HTML英语阅读工具，双击即用，单击查词，内置6000+词汇，支持模糊匹配和在线翻译**
>
> **Lightweight single-file HTML English reading assistant. Double-click to open, click any word for instant definitions with 6000+ built-in vocabulary + online dictionary API.**

---

## ✨ 主要特点 — Features

### 🇨🇳 中文
| 特点 | 说明 |
|------|------|
| 🖱️ **单击即译 / 悬停即译** | 鼠标单击或悬停任意单词，快速弹出中文释义 |
| 📋 **文章导入** | 支持粘贴或手动输入英文文章，一键加载 |
| ⚡ **本地缓存** | 加载文章时自动翻译所有生词，查词零延迟 |
| 📖 **内置词典** | 内置 6000+ 常用词汇（高考/四级/六级/考研/AI科技词汇） |
| 🌐 **在线翻译** | 词典查不到的词通过 MyMemory API 自动在线翻译 |
| 🧩 **模糊匹配** | 拼写错误时自动匹配最接近的词汇 |
| 🔄 **词形还原** | 支持复数、过去式、进行时等变体自动还原到原形 |
| 📱 **移动适配** | 响应式设计，手机/平板/iPad 均可流畅使用 |
| 🗣️ **语音朗读** | 支持点击喇叭图标朗读单词发音 |

### 🇬🇧 English
| Feature | Description |
|---------|-------------|
| 🖱️ **Click / Hover to Translate** | Click or hover over any word to instantly see its Chinese definition |
| 📋 **Article Import** | Paste or type English articles, load with one click |
| ⚡ **Local Cache** | Auto-translates all new words when loading an article — zero delay lookups |
| 📖 **Built-in Dictionary** | 6,000+ common words (Gaokao, CET-4/6, postgraduate, AI/tech vocabulary) |
| 🌐 **Online Translation** | Words not in local dictionary are auto-translated via MyMemory API |
| 🧩 **Fuzzy Matching** | Auto-corrects misspelled words to the closest match |
| 🔄 **Morphological Analysis** | Handles plurals, past tense, -ing forms — reduces to base form |
| 📱 **Mobile Friendly** | Responsive design works on phones, tablets, and iPads |
| 🗣️ **Text-to-Speech** | Click the speaker icon to hear word pronunciation |

---

## 🚀 快速开始 — Quick Start

### 在线使用 — Online
🌐 **GitHub Pages**: [https://www080327-creator.github.io/english-reading-helper/](https://www080327-creator.github.io/english-reading-helper/)

### 本地使用 — Offline
```bash
# 下载 index.html 文件
# Download the index.html file
# 双击用浏览器打开即可
# Double-click to open in your browser
```

---

## 📖 使用说明 — User Guide

### 1️⃣ 加载文章 — Load Article
1. 在文本框中粘贴或输入英文文章
2. 点击「加载文章」按钮
3. 文章会自动分句，每个单词均可点击

> 1. Paste or type an English article in the text area
> 2. Click the "Load Article" button
> 3. The article is displayed with clickable words

### 2️⃣ 查词翻译 — Look Up Words
| 操作 | 说明 |
|------|------|
| **单击 (Click)** | 立即弹出该单词的中文释义和音标 |
| **悬停 (Hover)** | 停留片刻自动显示释义 |
| **点击喇叭图标** | 朗读单词发音 |

### 3️⃣ 词典机制 — Dictionary System
1. **本地词典优先**：首先在内置 6000+ 词汇中查找
2. **词形还原**：自动将复数/过去式等变体还原为原形再查
3. **模糊匹配**：拼写错误时自动修正
4. **在线 API**：本地查不到时自动调用 MyMemory API

> 1. **Local dictionary first**: Searches the built-in 6,000+ word vocabulary
> 2. **Morphological reduction**: Automatically converts plurals/past tense to base form
> 3. **Fuzzy matching**: Auto-corrects misspelled words
> 4. **Online API fallback**: Calls MyMemory API for words not in the local dictionary

---

## 🛠️ 技术栈 — Tech Stack

- **纯前端单文件**: HTML + CSS + JavaScript，零外部依赖
- **Web Speech API**: 浏览器内置语音合成，无需额外安装
- **MyMemory API**: 在线翻译补充
- **localStorage**: 查词结果本地缓存，重复查询零延迟

> **Pure frontend single file** — HTML + CSS + JavaScript, zero external dependencies
> **Web Speech API** — Built-in browser text-to-speech
> **MyMemory API** — Online translation supplement
> **localStorage** — Local caching for instant repeat lookups

---

## 📄 许可证 — License

[MIT](LICENSE) © www080327-creator

---

*如果这个工具对你有帮助，请给一个 ⭐️！*
*If you find this tool helpful, please give it a ⭐️!*
