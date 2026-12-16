# Personal System Starter（个人第二大脑交互式搭建模板）

> **一句话说明白这是什么**：
> 这不是一套逼你照搬别人目录的死模板，而是一个**会一步步带你现搭个人系统的 AI 引导包**。
> 底层是纯本地文件夹（用 **Obsidian** 打开，自己看着舒服、方便搜索和修改），下载到电脑后用任意 AI Agent（Claude Code、Codex、Cursor、WorkBuddy、Antigravity 等）打开它，AI 会用**简单的选择题**了解你的习惯，现场帮你建出**最顺手、最舒服的文件夹结构**，再带你扫码登录网站或导出本地记录，把数据自动收进来。

---

## 3 步开始用（全程零填表）

### 第 1 步：把文件夹下到你电脑里（推荐用 Obsidian 当载体打开）
```bash
git clone https://github.com/0x-howard/personal-system-starter.git ~/Personal-System
```
或者直接点击页面上的 `Code -> Download ZIP` 解压到本地。

**日常阅读推荐装一个 [Obsidian](https://obsidian.md/)（免费、纯本地）**：打开 Obsidian → 选「打开本地仓库」→ 选中上面这个文件夹。以后 AI 在后台帮你整理数据，你随时在 Obsidian 里翻看、全文搜索、或者直接手动改字。

### 第 2 步：用你常用的 AI Agent 打开这个文件夹
打开 Claude Code / Codex / Cursor / WorkBuddy / Antigravity，把工作目录指到这里，直接对它说：

> **“帮我开始搭建我的个人系统。”**

### 第 3 步：点几下选择题，扫码登录就搞定
1. **定制你自己的目录**：AI 问你想记哪些东西（日记、阅读购物、健身饮食、财务、工作项目、出行足迹、聊天记录等），只建你要的，绝不硬塞一堆空文件夹。
2. **扫码收数据**：需要收集网页、购物、高德地图或自媒体数据时，装好 **Ego Lite**，你只管扫码登录，AI 自动扒下来洗干净存好。
3. **跨平台导出微信**：需要导出微信聊天记录时，AI 会先检测你的电脑（Apple 芯片 Mac / Intel Mac / Windows），自动走对应路线并避开所有常见坑。

---

## 配套工具（详细用法见 `tools/` 目录）

| 用途 | 工具 | 链接 |
| :--- | :--- | :--- |
| 本地阅读、搜索与笔记载体 | **Obsidian**（免费纯本地 Markdown 仓库） | https://obsidian.md/ |
| 网页消费、购物、高德足迹、自媒体 | **Ego Lite**（AI 协作浏览器） | https://lite.ego.app/ |
| 微信本地聊天记录导出（精简 Markdown） | **wx-cli**（开源工具 + 新手教程） | https://github.com/0x-howard/wx-cli <br>（Apple 芯片 Mac 可直接下载预编译包；Intel Mac / Windows 由 AI 带你源码编译） |
| 历史 AI 对话 | 各平台官方导出 | ChatGPT / Claude / Gemini / Grok 设置页导出 |

---

## 隐私与安全

- **全部纯文本（Markdown）**：放你自己电脑本地，不绑死任何一款软件，十年后照样能打开。
- **私密数据不上传**：聊天记录、密钥、原始账单、图片视频默认已被 `.gitignore` 拦在外面；备份建议定期手动拷到自己的私人网盘或移动硬盘。
