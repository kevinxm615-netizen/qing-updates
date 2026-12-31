[简体中文](README.md) · [English](README.en.md) · [更新日志](CHANGELOG.md) · [发布中心](../../README.md) · [GitHub Releases](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingjian-v2.2.0)

# 轻键 (QingJian) · v2.2.0 产品介绍与使用指南

一款专为中英文高频切换重度用户与全键盘效率党打造的桌面效率工具 —— **macOS & Windows 双端原生支持 · 空格直达输入法 · 切窗自动记忆中英文 · 100% 本地离线零遥测**。

---

## 正式版直达下载（v2.2.0）

- **macOS 原生版（Apple Silicon）**：[QingJian-2.2.0-macOS-arm64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-macOS-arm64.zip)（仅 1.6 MB · **固定外壳 + 动态内核架构**，后续更新仅约 0.8 MB 且永久保留辅助功能权限）
- **Windows 安装向导版（Win10 / Win11 64 位 · 推荐）**：[QingJian-2.2.0-win-x64-Setup.exe](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Setup.exe)（免装 .NET 运行库，后续软件内静默覆盖升级）
- **Windows 绿色便携版（Win10 / Win11 64 位免安装）**：[QingJian-2.2.0-win-x64-Portable.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Portable.zip)（解压即用）
- **全部版本与校验信息**：[GitHub Release v2.2.0](https://github.com/kevinxm615-netizen/qing-updates/releases/tag/qingjian-v2.2.0) · [历史更新日志](CHANGELOG.md)

---

## 一、产品演示视频（1080p）

点击下方封面直接观看完整 1080p 产品介绍视频：

[![轻键产品介绍宣传片](../media/qingjian/video-cover.png)](https://github.com/kevinxm615-netizen/qing-updates/releases/download/media-assets/QingJian-Product-Showcase.mp4)

![彻底告别中英文盲切痛点](../media/qingjian/showcase-pain-point.png)

---

## 二、3 分钟下载安装与首次上手

### 1. macOS 安装（约 1 分钟）

1. 下载 [QingJian-2.2.0-macOS-arm64.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-macOS-arm64.zip) 并解压得到 `轻键.app`。
2. 将 `轻键.app` 拖入 `Applications`（应用程序）文件夹。
3. 首次打开若系统提示「无法验证开发者」，右键图标 → 选择「打开」（或在「系统设置 → 隐私与安全性」点击「仍要打开」）。
4. 按引导开启 **「辅助功能」** 权限（用于全局空格快捷键与防失效输入法同步）。
5. 从 `v2.2.0` 起采用 **固定外壳 + 动态内核** 热更新架构：后续日常升级仅下载约 0.8 MB 动态内核，通过 SHA-256 校验后原子切换重启，**永久保留 macOS 辅助功能权限**（内置连续启动失败自动回滚保护）。

### 2. Windows 安装（约 1 分钟）

1. **推荐**：运行 [QingJian-2.2.0-win-x64-Setup.exe](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Setup.exe) 完成安装，后续软件内一键静默覆盖升级。
2. **便携版**：解压 [QingJian-2.2.0-win-x64-Portable.zip](https://github.com/kevinxm615-netizen/qing-updates/releases/download/qingjian-v2.2.0/QingJian-2.2.0-win-x64-Portable.zip) 到固定本地目录，双击 `轻键.exe` 运行。
3. 若首次出现 SmartScreen 提示，点击「更多信息」→「仍要运行」即可放行。
4. **最佳实践**：前往 Windows「设置 → 时间和语言 → 输入 → 高级键盘设置」，取消勾选「允许我为每个应用窗口使用不同的输入法」，避免与轻键的固定绑定和自动记忆冲突。

---

## 三、核心功能全景

### 3.1 `Space + 1 / 2 / 3` 绝对直达输入法（精准到中 / 英文子模式）

传统 `CapsLock`、`Shift` 或 `⌥Space` 都是「翻转」或「循环切换」——按之前必须先看一眼状态栏。轻键将数字键 `1`、`2`、`3` 改为绝对直达槽位：

![Space + 1/2/3 直达输入法](../media/qingjian/showcase-ime-direct.png)

- **`Space + 1`** → 纯英文键盘（ABC / 英文布局）：写代码、敲命令、输密码零标点误转。
- **`Space + 2`** → 中文输入法（如豆包 / 微软拼音 / 搜狗 · 中文模式）：聊天、文档沟通一按即中文。
- **`Space + 3`** → 自由备用槽位：可绑定任意输入法或其「英文子模式」，支持点「试一下」实测效果。
- **底部悬浮胶囊 HUD（支持独立开关）**：轻巧弹出 0.9 秒自动淡出、不抢焦点且鼠标穿透；可分别控制「手动切换提示」与「切窗自动还原提示」。

### 3.2 软件固定绑定 + 智能自动记忆

优先级清晰：**软件固定规则 > 不干预白名单 > 全局自动记忆**。

- **高频软件固定绑定**：终端、IDE 固定纯英文，聊天与办公文档软件固定中文，切回窗口瞬间复位。
- **其他软件自动记忆**：离开窗口前是什么状态，切回来自动无缝还原。
- **菜单栏 / 托盘 1 秒绑定**：无需打开设置页找进程名，点击托盘图标即可一键将当前前台应用绑定为中文 / 英文 / 当前状态。
- **单按 `Shift` 追踪 & 防假切换引擎**：保留你平时单按 `Shift` 临时切中英文的习惯；macOS 内置 CJK 增强同步机制，根治「图标变了但实际打字没切」的假切换问题。

### 3.3 `Space + 字母` 秒启软件 & 高速打字零误触

- **0.10 秒高速打字保护**：连续打字后 0.10 秒内按下空格，0ms 原样输出空格，绝不吞字。
- **松键顺序智能识别**：高速盲打出现「空格与字母重叠」时，先松空格自动还原为「空格 + 字母」；按住空格并先松目标键才触发快捷键。
- **全键盘秒启与长按速查**：`Space + 字母` 秒开 / 置顶软件、模拟组合键或运行脚本；长按 `Space ≥ 0.5s` 浮出半透明全键位速查窗，松手即消。
- **禁用软件名单**：可将 Photoshop、Figma、剪辑软件与游戏加入白名单，切入后空格键 100% 原生放行。

### 3.4 双端原生架构、6 步动效引导与 JSON 一键迁移

- **Windows 原生 TSF + IMM32 双控**：精确读写输入法与中英文子状态，右下角托盘动态重绘状态角标（`EN` / `中` / `英`），按进程 `.exe` 精准绑定。
- **首次启动 6 步焦点交互引导**：用清晰动效直观演示核心用法，支持跳过与随时重播。
- **JSON 配置备份与迁移**：一键导出带版本信息的 JSON 配置，支持 **覆盖** 或 **合并** 导入，换新电脑零重配。

---

## 四、macOS & Windows 双端能力对照表

| 核心能力 | macOS 原生版 (Swift) | Windows 原生版 (.NET 8) | 说明 |
| --- | --- | --- | --- |
| `Space + 1 / 2 / 3` | 直达输入法 + 中 / 英子模式 | TSF + IMM32 直达输入法与中 / 英 | 建议 1=纯英文，2=中文，3=备用 |
| 软件固定绑定 | 按 Bundle ID 精确绑定 | 按进程名 (`.exe`) 精确绑定 | 托盘可 1 秒快捷绑定 |
| 切窗自动记忆 | 未绑定软件自动记忆还原 | 未绑定软件自动记忆还原 | 切回瞬间回到离开前状态 |
| 单按 `Shift` 追踪 | 自动追踪并校准 | IMM32 实时读取 + Shift 追踪 | 保留顺手单按 Shift 习惯 |
| 高速打字防误触 | 0.10s 保护 + 松键顺序判定 | 0.10s 保护 + 松键顺序判定 | 零吞空格、零误触 |
| `Space + 字母` 启动 | 启动应用 / 热键 / 脚本 | 启动 EXE / SendInput / 脚本 | 自动兼容旧版配置迁移 |
| 长按速查浮窗 | 按住 `Space ≥ 0.5s` | 按住 `Space ≥ 0.5s` | 不抢焦点、松手消失 |
| 禁用软件名单 | 按应用放行 | 按 `.exe` 放行 | 适合设计软件 / 游戏 |
| 切窗 HUD 独立开关 | 支持 | 支持 | 设置页与托盘均可切换 |
| 6 步焦点动效引导 | 支持 | 支持 | 可跳过、可随时重播 |
| JSON 导出 / 导入 | 覆盖 / 合并 | 覆盖 / 合并 | 换机迁移零成本 |
| 软件内热更新 | 固定外壳 + ~0.8 MB 动态内核 | 安装版静默升级 / 便携版覆盖 | SHA-256 强制校验，永久保留权限 |

---

## 五、常见问题（FAQ）

**Q1：macOS 覆盖安装后快捷键没反应怎么办？**
从 `v2.2.0` 起软件内更新会永久保留辅助功能权限。若是早期版本手动覆盖安装导致权限签名变化，前往「系统设置 → 隐私与安全性 → 辅助功能」，将「轻键」移除后重新添加或重开开关即可。

**Q2：macOS 上手动用 Shift 切中英文偶尔显示不同步怎么办？**
点开菜单栏或设置页右上角「校准当前子模式：中文 / 英文」，状态机即可立即重新对齐。

**Q3：Windows 下在「以管理员身份运行」的窗口里按空格没反应？**
这是 Windows UIPI 安全隔离限制。在轻键「通用与权限」中开启「开机自启动」（自动注册高权限计划任务），或右键「以管理员身份运行」即可正常生效。

**Q4：会监听或上传我的输入内容吗？配置文件在哪里？**
绝对不会。轻键 100% 本地离线运行，密码输入框自动放行。更新检查仅只读读取 [`updates.json`](../../updates.json)。本地配置文件路径：
- macOS：`~/Library/Application Support/SpaceLauncherPro/config.json`
- Windows：`%APPDATA%\SpaceLauncherPro\config.json`

---

## 六、同系列效率工具推荐

- **轻影 (QingYing) v1.7.10**：毫秒级窗口吸附截图与可排序外置工具栏、离线 OCR 自动脱敏、20 款真机外壳美化、智能缩放录屏 / GIF、无重影长截图、圆角桌面贴图、悬浮剪贴板与划词速译 —— [查看轻影介绍](../qingying/README.md) · [查看历史版本](../qingying/CHANGELOG.md)
