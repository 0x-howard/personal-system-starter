# 数据采集工具清单（给用户和 Agent 共用）

所有数据都存在用户自己的电脑里。下面按渠道列出真实可用的工具、链接和 Agent 执行要点。

---

## 0. 笔记与阅读载体：Obsidian（推荐）

- **官网下载**：https://obsidian.md/（免费，纯本地 Markdown 文件，不绑云端）
- **怎么配合**：用户打开 Obsidian，选择「打开本地仓库（Open folder as vault）」指向本文件夹即可。AI 在后台读写这些 Markdown 文件，用户在 Obsidian 里随时舒服地翻看、全文搜索、看双链关系、或直接手动修改。

---

## 1. 网页消费、购物、高德足迹、自媒体：Ego Lite

- **官网下载**：https://lite.ego.app/
- **怎么配合**：用户装好 Ego Lite 后，只需要在浏览器里**自己扫码登录**勾选的网站，登好喊一声，Agent 用 `ego-browser` 命令自动采集并清洗成易读 Markdown。
- **常见可采集网站（按用户需求勾选）**：
  - **高德地图网页版**（`https://www.amap.com/ssr/faves`）：自建收藏夹、默认收藏夹、想去清单、收藏路线（注：网页版拿不到手机 App 里的每日导航轨迹和打车订单）。
  - **内容与阅读**：B 站、抖音、小红书、YouTube、X、知乎、微信读书、网易云音乐、浏览器收藏夹。
  - **购物记录**：淘宝、京东、拼多多、闲鱼。
  - **个人自媒体**：用户自己的 B 站 / 抖音 / 小红书 / 公众号主页数据。
- **给 Agent 的要点**：
  1. 动手前先跑一次 `ego-browser skill`，按本机版本的文档调用。
  2. 遇到扫码登录、验证码、弹窗确认时，立刻交给用户本人操作，绝不猜密码或绕过验证。
  3. 采集完务必关闭任务空间（`finish()`），并把原始数据清洗成干净易读的 Markdown。

---

## 2. 微信本地聊天记录导出：wx-cli

- **开源仓库**：https://github.com/0x-howard/wx-cli
- **预编译下载（Apple 芯片 Mac）**：https://github.com/0x-howard/wx-cli/releases
- **Intel Mac / Windows**：由 AI 按 `tools/WECHAT_EXPORT.md` 现场拉源码编译。
- **跨电脑避坑与完整 AI 执行步骤**：**务必先完整阅读 `tools/WECHAT_EXPORT.md`**，里面详细区分了 Apple 芯片 Mac、Intel Mac、Windows 和微信 3.x/4.x 的不同路线与所有常见卡点。

---

## 3. QQ 空间与聊天记录

- **QQ 空间说说**：可在 Ego Lite 中扫码登录 QQ 空间网页版，按月分页整理文字记录存进本地目录。
- **QQ 聊天记录**：如有本地导出记录，整理为纯文本 Markdown 留在本地（不传公网）。

---

## 4. 历史 AI 对话归档

- **ChatGPT / Claude / Gemini / Grok**：在各平台官网的账号设置里使用官方「导出数据（Export Data）」，转成 Markdown 后统一存进本地归档目录。

---

## 5. 日常主动记录（零摩擦）

- **日记与想法**：平时直接用手机语音或长文发给 Agent，自动按日期存档。
- **饮食与健身**：吃完、练完随手发给 Agent 记一笔。
- **屏幕时间与睡眠**：每月把手机/电脑的屏幕时间摘要发给 Agent（有智能手表后再把睡眠记录接进来）。
- **财务记账**：每月把收支汇总发给 Agent 存档。
