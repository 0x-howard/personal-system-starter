# 微信聊天记录导出指南（wx-cli 跨电脑避坑与 AI 执行说明）

> **开源仓库**：https://github.com/0x-howard/wx-cli
> **零基础图文教程**：https://github.com/0x-howard/wx-cli/blob/main/docs/tutorial/新手图文教程.md
> **安全红线**：本工具仅用于导出用户**本人**在自己电脑上的微信聊天记录。AI **严禁**读取、打印或上传 `all_keys.json` 内容及聊天正文；涉及输入密码、改系统权限、确认重签名、点微信登录时，一律由用户本人操作。

---

## 一、开始前必查：最容易翻车的 3 个前提

1. **必须先「迁移」，不是「备份」**：
   - 电脑微信默认只存登录后收到的消息。必须先让用户在手机微信操作：**我 → 设置 → 聊天（或通用）→ 聊天记录迁移与备份 → 迁移 → 迁移到电脑微信**。
   - **千万别选「备份到电脑」**：备份生成的是独立加密包，工具根本读不到。
2. **微信必须是 4.x 版本**：
   - 不支持微信 3.x（Mac 3.x 或 Windows `WeChat.exe`）。如果是 3.x，先请用户去微信官网升级到 4.x。
3. **工作目录不能有任何空格或中文**：
   - Mac 用 `~/wechat-export`，Windows 用 `C:\wechat-export`（因为源码编译时 OpenSSL 在含空格路径下必报错）。

---

## 二、第 1 步：自动检测用户电脑，选对路线

先跑环境检测命令，**不要猜用户的机器**：

**macOS：**
```bash
uname -m                                                               # arm64 = Apple芯片；x86_64 = Intel
sw_vers                                                                # 系统版本
defaults read /Applications/WeChat.app/Contents/Info.plist CFBundleShortVersionString  # 需 4.x
codesign -dv /Applications/WeChat.app 2>&1 | grep -E "flags|Signature" # runtime=官方签名，adhoc=已重签
xcode-select -p && which lldb python3
```

**Windows（PowerShell）：**
```powershell
$env:PROCESSOR_ARCHITECTURE; [System.Environment]::OSVersion.Version
Get-Process Weixin -ErrorAction SilentlyContinue | Select-Object Path  # 微信 4.x 进程名为 Weixin.exe
(Get-Item (Get-Process Weixin).Path).VersionInfo.ProductVersion
python --version; rustc --version; git --version
```

**根据检测结果自动分流：**

| 检测结果 | 路线 | 核心差异 |
| :--- | :--- | :--- |
| **macOS + Apple 芯片（arm64）+ 微信 4.x** | 路线 M1 | 直接下预编译版 `wx-macos-arm64`，不用编译 |
| **macOS + Intel 芯片（x86_64）+ 微信 4.x** | 路线 M2 | 必须装 Rust 现场 `cargo build --release` |
| **Windows 10/11 x64 + 微信 4.x（`Weixin.exe`）** | 路线 W | 源码编译；**无需重签、无 hook**，管理员 PowerShell 直接内存扫描 |
| **微信 3.x** | 暂停 | 先请用户去官网升级到 4.x |
| **Linux** | 参考仓库 README | 支持 `sudo wx init`，以 `wx doctor` 提示为准 |

---

## 三、各路线执行与核心避坑

### 路线 M1：Apple 芯片 Mac（最顺滑，直接下预编译版）

1. **装命令行工具**（如未装）：`xcode-select --install`
2. **下载预编译工具与精简导出脚本**：
   ```bash
   mkdir -p ~/wechat-export && cd ~/wechat-export && \
   curl -L --retry 5 -o wx https://github.com/0x-howard/wx-cli/releases/download/v0.6.3/wx-macos-arm64 && \
   curl -L --retry 5 -o wx_export_md.py https://raw.githubusercontent.com/0x-howard/wx-cli/main/scripts/wx_export_md.py && \
   curl -L --retry 5 -o wx_export_all.py https://raw.githubusercontent.com/0x-howard/wx-cli/main/scripts/wx_export_all.py && \
   chmod +x wx && xattr -c wx && ./wx --version
   ```
   - *避坑*：下载报 `SSL_ERROR_SYSCALL` 就重试一两次；还不行就让用户浏览器打开 Releases 页面手动下载改名 `wx` 放进 `~/wechat-export`。
3. **先不重签试一次**：在微信已登录状态下试跑 `sudo ./wx init`，如果成功且 `./wx doctor` 全过，直接跳到第 6 步导出！
4. **若报 `task_for_pid 失败 (kr=5)`（新系统官方签名几乎必遇）→ 征得用户同意后授权与重签**：
   - **提前告知副作用**：需要重新登一次微信（记录不丢）、截图/麦克风等权限可能要重新点允许、微信以后升级版本要重做这一步；随时可去官网重装原版微信恢复。
   - **给权限（极易踩坑）**：让用户去「系统设置 → 隐私与安全性」里，在 **开发者工具 / App 管理 / 完全磁盘访问权限** 三项里，打开**当前正在运行终端的那个 App**（用系统终端就开「终端」，用 Cursor/IDE 内置终端就开那个 IDE！），然后必须 **`Command + Q` 彻底退出再重开**，否则权限不生效。
   - 退出微信并重签（需用户输入开机密码）：
     ```bash
     killall WeChat; sleep 2; pgrep -x WeChat && echo "微信还在运行，请手动退出" || echo "已退出"
     sudo xattr -cr /Applications/WeChat.app; sudo codesign --force --deep --sign - /Applications/WeChat.app && codesign -dv /Applications/WeChat.app 2>&1 | grep Signature
     ```
     *成功标志*：最后一行出现 `Signature=adhoc`（中间的 `Operation not permitted` 可忽略）。
5. **提取密钥（时序决定成败，头号翻车点！）**：
   - **严格顺序：先停在登录界面 → 再启动工具 → 看到 LLDB 出现后再点登录！**
   - 让用户打开微信但**不要登录**（如果自动登录了，先退出并取消自动登录）。
   - 运行：`cd ~/wechat-export && sudo ./wx key extract --hook-seconds 240`
   - 等终端扫描完出现 `salt 邻接候选 0 个` 并且出现 `LLDB: lldb -p <PID>` 后，等 5 秒，再让用户切到微信点登录；登录后打开几个很久以前的聊天往上翻、点开几张旧图、看一眼收藏和朋友圈，静等约 4 分钟自动结束。
   - **排错对照**：
     - `salt 邻接候选` 不是 0 → 登录太早了，退出微信重来；
     - `LLDB hook 捕获到 0 个` → 4 分钟内没点登录，重来；
     - `最终匹配到` 两个数字相等或只差 1–2 → 成功！

---

### 路线 M2：Intel Mac（需现场编译）

1. 安装 Xcode CLT 与 Rust，克隆仓库编译：
   ```bash
   xcode-select --install
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
   source "$HOME/.cargo/env"
   git clone https://github.com/0x-howard/wx-cli.git ~/wx-cli-src && cd ~/wx-cli-src
   cargo build --release
   mkdir -p ~/wechat-export && cp target/release/wx ~/wechat-export/ && cp scripts/*.py ~/wechat-export/
   ```
2. **Intel Mac 常见编译坑**：如果链接报 `tapi error ... unknown architecture`，先 `ls /Library/Developer/CommandLineTools/SDKs/`，用 `export SDKROOT=<较旧SDK路径>`（如 `MacOSX15.sdk`）后再重新 `cargo build --release`。
3. 编译完成后，后续授权、重签、取密钥与导出步骤**完全同路线 M1**。

---

### 路线 W：Windows 10/11（无需重签，无 LLDB hook）

1. **安装依赖（管理员 PowerShell）**：
   ```powershell
   winget install Rustlang.Rustup Git.Git Python.Python.3.12 StrawberryPerl.StrawberryPerl
   winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   ```
   重开 PowerShell 使 PATH 生效（编译 OpenSSL 需要 Perl；如果报缺 NASM，补跑 `winget install NASM.NASM`）。
2. **源码编译**：
   ```powershell
   git clone https://github.com/0x-howard/wx-cli.git C:\wx-cli-src
   cd C:\wx-cli-src; cargo build --release
   mkdir C:\wechat-export; copy target\release\wx.exe C:\wechat-export\; copy scripts\*.py C:\wechat-export\
   ```
3. **取密钥（与 Mac 顺序相反！）**：
   - Windows 版是纯内存扫描，**无需重签**。让用户**先登录微信**，主动打开若干很久以前的聊天并往上翻，让旧数据库载入内存。
   - 在管理员 PowerShell 运行：
     ```powershell
     cd C:\wechat-export; .\wx.exe init
     .\wx.exe doctor
     ```
   - 如果 `doctor` 提示缺关键分片，让用户再多点几个旧聊天，再以管理员身份运行 `.\wx.exe key extract`（可重复执行，已得密钥会保留）。

---

## 四、统一导出、验收与后续增量更新

1. **检查密钥是否齐全**：
   - Mac：`cd ~/wechat-export && ./wx daemon stop; ./wx doctor`
   - 只要「关键分片密钥 聊天 / session / contact 齐全」显示 `✓` 即可（最后一行 `daemon socket` 显示 `✗` 可忽略）。
2. **导出精简版 Markdown**（自动去掉图片/视频/表情/系统消息，只留干净文字与链接标题）：
   - Mac：`cd ~/wechat-export && python3 wx_export_all.py`
   - Windows（普通 PowerShell，乱码先跑 `chcp 65001`）：`cd C:\wechat-export; python wx_export_all.py`
3. **验收检查**：
   - 确认生成了 `exports/索引.md`、`exports/私聊/`、`exports/群聊/`；
   - 跑残留检查应无输出：
     - Mac：`grep -rl '<?xml\|<msg\|aeskey' ~/wechat-export/exports/`
     - Windows：`Select-String -Path C:\wechat-export\exports\*\*.md -Pattern '<\?xml|<msg|aeskey'`
   - 把 `exports/` 里的内容移入用户个人系统对应的聊天存档目录即可。
4. **以后每月更新导出**：
   - 直接跑 `python3 wx_export_all.py --force`（Windows 用 `python`）；
   - 如果提示 `unknown_shards`，重做取密钥；如果微信升级了新版本，Mac 需重做重签与取密钥。
