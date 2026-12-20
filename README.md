<div align="center">

<img src="docs/icon.svg" width="112" alt="KeyboardPaste logo">

# KeyboardPaste

**把「粘贴」变成「打字」：跨平台的模拟键盘逐字输入工具**

网页禁止粘贴、远程桌面 / KVM 控制台、在线 OJ 与 Web 代码编辑器里粘贴不了的内容，都可以交给它

[![Release](https://img.shields.io/github/v/release/EggFine/KeyboardPaste?style=flat-square&color=2563EB&label=Release)](https://github.com/EggFine/KeyboardPaste/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/EggFine/KeyboardPaste/total?style=flat-square&color=22C55E&label=Downloads)](https://github.com/EggFine/KeyboardPaste/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/EggFine/KeyboardPaste/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/EggFine/KeyboardPaste/actions/workflows/ci.yml)
[![Go](https://img.shields.io/github/go-mod/go-version/EggFine/KeyboardPaste?style=flat-square&logo=go&logoColor=white&color=00ADD8)](go.mod)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-6B7280?style=flat-square)](#-下载)

[**下载**](#-下载) · [功能特性](#-功能特性) · [快速上手](#-快速上手) · [选项说明](#-选项说明) · [常见问题](#-常见问题) · [本地编译](#-本地编译)

</div>

---

## ✨ 功能特性

<table>
<tr>
<td width="33%" valign="top">

#### 🌏 中文 / Emoji 直出
Unicode 模式直接注入字符事件，中英文、全角符号、Emoji 都能输入，不受输入法候选框干扰。

</td>
<td width="33%" valign="top">

#### 🖥 虚拟机 / KVM 可用
硬件按键模式模拟物理键码，适配 VMware、Proxmox noVNC、IPMI KVM 控制台和只认物理按键的密码框。

</td>
<td width="33%" valign="top">

#### 🧑‍💻 为代码输入调校
针对在线编辑器处理自动缩进、自动补全括号和代码提示弹窗，粘进去的代码不走样。

</td>
</tr>
<tr>
<td width="33%" valign="top">

#### ⏱ 节奏可控
启动倒计时 0–120 秒，单字间隔 1–5000 ms，可开启拟人随机抖动，模拟真人打字节奏。

</td>
<td width="33%" valign="top">

#### 🛑 随时刹车
支持暂停 / 继续；即使焦点在其他程序里，按下物理 `ESC` 也能立即中止输入。

</td>
<td width="33%" valign="top">

#### 🍃 绿色单文件
无需安装、不带 DLL、不写注册表，也不保存任何配置或输入内容，用完即删，没有残留。

</td>
</tr>
</table>

### 双输入引擎

| 模式 | 实现方式 | 适用场景 |
| :-- | :-- | :-- |
| **通用 Unicode 模式**（默认） | 注入系统级 Unicode 字符事件 | 绝大多数场景，尤其是中文、全角符号和 Emoji |
| **硬件按键模式** | 模拟物理虚拟键码（Virtual-Key / ScanCode）与 `Shift` 组合键 | VMware、Proxmox noVNC、IPMI KVM 控制台，以及严格监听物理键码的密码框 |

> [!NOTE]
> 硬件按键模式只对键盘上能直接敲出的字符发送物理按键；中文等无法对应到按键的字符，会自动回退为 Unicode 方式输入。

### 代码输入优化

- **Tab 转空格**：默认按列宽把 `Tab` 缩进转成 4 个空格（可选 2 / 8 个空格或保留 `Tab`），避免网页里按 `Tab` 把焦点切走。
- **净化网页特殊空白**：把网页复制代码里常见的 `&nbsp;`（`U+00A0`）转成普通空格，并去掉零宽字符和 BOM，避免编译器报非法字符。
- **清除自动缩进后重打**：每次换行后先清空编辑器自动生成的缩进（兼容 Smart Home），再逐字还原原始缩进，多级缩进、空行、Python 回退缩进都能对齐。
- **消除自动补全符号**：安全删除编辑器自动补上的行尾右括号 / 右引号，不会误删下方的模板代码。
- **补全弹窗防劫持**：换行前悄悄收起代码提示弹窗，避免 `Enter` 选中候选词；全程不发送 `ESC`，不会退出编辑器全屏。
- **换行归一化**：`\r\n` / `\r` 统一为一次换行，不会多出空行；可选 `Enter`、`Shift+Enter` 或忽略换行。

以上代码优化默认开启，已适配以下在线编辑器内核：

| 编辑器内核 | 典型平台 |
| :-- | :-- |
| Monaco | VS Code Web、力扣 LeetCode |
| CodeMirror 5 / 6 | 牛客、PTA、洛谷 |
| Ace | 头歌 EduCoder |

### 全平台原生实现

| 平台 | 输入注入方式 | 架构 | 说明 |
| :-- | :-- | :-- | :-- |
| **Windows** | Win32 `user32.dll` `SendInput` | `amd64` | GUI 程序，运行时不弹控制台黑框 |
| **macOS** | `CoreGraphics` `CGEvent` | `arm64` / `amd64` / `universal` | Retina `.app` 应用包，自动检测并引导开启辅助功能权限 |
| **Linux** | X11 + XTest，动态 KeySym 映射 | `amd64` / `arm64` | 可输入中文与任意 Unicode；纯 Wayland 会话自动回退 `wtype` |

---

## 📦 下载

前往 [**Releases**](https://github.com/EggFine/KeyboardPaste/releases/latest) 下载对应系统的文件：

| 系统 | 文件 | 使用方式 |
| :-- | :-- | :-- |
| **Windows** | `KeyboardPaste_<版本>_windows_amd64.exe`<br>或同名 `.zip` | 双击运行 |
| **macOS** | `KeyboardPaste_<版本>_darwin_<架构>.zip` | 解压后打开 `KeyboardPaste.app`，也可以拖进「应用程序」 |
| **Linux** | `KeyboardPaste_<版本>_linux_<架构>`<br>或同名 `.tar.gz` | `chmod +x` 后直接运行 |

> [!TIP]
> - 不确定 Mac 是 Apple Silicon 还是 Intel？下载 `universal` 通用包即可。
> - 每个版本都附带 `SHA256SUMS.txt`，可用来校验下载文件是否完整。

---

## 🚀 快速上手

1. 把要输入的内容粘贴进文本框，或点击 **「粘贴剪贴板」**（**「追加粘贴」** 会接在已有内容后面）。
2. 按需调整 **启动延迟**（默认 `3` 秒）和 **单字间隔**（默认 `30` ms）。界面会实时显示字符数、行数和预计耗时。
3. 点击 **「开始模拟输入」**。
4. 在倒计时结束前，**用鼠标点一下目标输入框**，倒计时归零后开始逐字输入。
5. 需要中断时，点击 **「暂停」** / **「停止」**，或直接按键盘上的 **`ESC`**。

> [!IMPORTANT]
> 输入过程中按键会发送到当前获得焦点的窗口。请不要切换窗口或点击别处，否则后续内容会输入到错误的位置。

---

## 🔧 选项说明

| 选项 | 默认值 | 说明 |
| :-- | :-- | :-- |
| 启动延迟 | `3` 秒 | 范围 0–120 秒，用来留出切换到目标输入框的时间 |
| 单字间隔 | `30` ms | 范围 1–5000 ms；远程桌面、虚拟机等环境建议适当调大 |
| 输入模式 | 通用 Unicode | 见 [双输入引擎](#双输入引擎) |
| 换行策略 | `Enter` | `Enter` / `Shift+Enter`（聊天软件中换行而不发送）/ 忽略所有换行 |
| Tab 转换 | 4 个空格 | 2 / 4 / 8 个空格，或保留原 `Tab` 按键 |
| 行首缩进 | 清除自动缩进后重打 | **清除后重打**：在线 OJ / IDE<br>**原样输入**：普通输入框、记事本<br>**去除前导缩进**：完全交给编辑器缩进 |
| 拟人随机抖动 | ✅ 开启 | 在单字间隔上加入随机波动 |
| ESC 紧急停止 | ✅ 开启 | 全局监听物理 `ESC` 键 |
| 净化网页特殊空白 | ✅ 开启 | `&nbsp;` 转普通空格，去掉零宽字符 / BOM |
| 消除自动补全符号 | ✅ 开启 | 清除编辑器自动补上的 `}` `]` `)` `"` `'` 等 |

---

## 🔐 权限与注意事项

### Windows

如果目标窗口以**管理员身份**运行（例如任务管理器、管理员终端、部分安全控件客户端），受 Windows UIPI 隔离限制，KeyboardPaste 也需要右键选择 **「以管理员身份运行」**。

### macOS

- 首次开始输入时系统会请求辅助功能权限，请前往 **系统设置 → 隐私与安全性 → 辅助功能**，允许 `KeyboardPaste` 控制电脑。
- 如果打开时提示「无法验证开发者」，可在终端执行：

  ```bash
  xattr -cr /Applications/KeyboardPaste.app
  ```

### Linux

- X11 与 XWayland 应用开箱即用。
- 纯 Wayland 原生应用需要先安装 `wtype`，例如 `sudo apt install wtype`。

---

## ❓ 常见问题

<details>
<summary><b>中文变成乱码，或者被输入法拦截了？</b></summary>

<br>

确认「输入模式」是 **通用 Unicode 模式**。这个模式直接发送 Unicode 字符，不经过输入法。

</details>

<details>
<summary><b>在虚拟机、noVNC 或 KVM 控制台里没有反应？</b></summary>

<br>

把「输入模式」切换为 **硬件按键模式**，并适当调大单字间隔。

</details>

<details>
<summary><b>在线编辑器里缩进越打越多，或者多出一串右括号？</b></summary>

<br>

保持默认开启的 **「清除自动缩进后重打」** 和 **「消除编辑器自动补全符号」**。如果目标是普通文本框或记事本，把「行首缩进」改为 **原样输入**。

</details>

<details>
<summary><b>每次换行都把聊天消息发出去了？</b></summary>

<br>

把「换行策略」改为 **Shift+Enter**。

</details>

<details>
<summary><b>对以管理员身份运行的程序无效？</b></summary>

<br>

KeyboardPaste 也需要以管理员身份运行，见 [Windows 注意事项](#windows)。

</details>

---

## 🔨 本地编译

环境要求：**Go 1.24+**，并开启 CGO（需要 C 编译器）。

<details>
<summary><b>Linux（Ubuntu / Debian）</b></summary>

```bash
sudo apt-get update
sudo apt-get install -y gcc pkg-config libgl1-mesa-dev xorg-dev libxtst-dev libwayland-dev libxkbcommon-dev
go build -trimpath -ldflags="-s -w" -o KeyboardPaste .
```

</details>

<details>
<summary><b>macOS</b></summary>

```bash
xcode-select --install
go build -trimpath -ldflags="-s -w" -o KeyboardPaste .
```

</details>

<details>
<summary><b>Windows（PowerShell + MinGW-w64）</b></summary>

```powershell
$env:CGO_ENABLED = "1"
go build -trimpath -ldflags="-s -w -H=windowsgui" -o KeyboardPaste.exe .
```

</details>

运行测试：

```bash
go vet ./...
go test ./...
```

<details>
<summary><b>项目结构</b></summary>

```text
KeyboardPaste/
├── main.go                  # 程序入口，版本号通过 -ldflags 注入
├── internal/
│   ├── ui/                  # Fyne 图形界面
│   └── typer/               # 输入引擎：文本预处理与各平台驱动
│       ├── driver_windows.go    # Win32 SendInput
│       ├── driver_darwin.go     # macOS CGEvent
│       └── driver_linux.go      # X11 XTest / wtype
├── docs/                    # README 使用的图片资源
└── .github/workflows/       # CI 与全平台发布流水线
```

</details>

---

## 🤖 自动发布

仓库内置全平台发布流水线 [`release.yml`](.github/workflows/release.yml)，有两种触发方式：

**方式一：推送版本标签（推荐）**

```bash
git tag v1.0.0
git push origin v1.0.0
```

**方式二：网页手动触发**

进入 **Actions → Release All Platforms → Run workflow**，填写版本号（如 `v1.0.0`）后运行。

流水线会先运行单元测试，再并行编译下列产物，连同 `SHA256SUMS.txt` 一起发布到 GitHub Releases：

| 平台 | 产物 |
| :-- | :-- |
| Windows | `windows_amd64.exe`、`windows_amd64.zip` |
| macOS | `darwin_arm64.zip`、`darwin_amd64.zip`、`darwin_universal.zip`（均为 `.app`） |
| Linux | `linux_amd64`、`linux_amd64.tar.gz`、`linux_arm64`、`linux_arm64.tar.gz` |

---

<div align="center">

如果 KeyboardPaste 帮到了你，欢迎点一个 ⭐ Star

</div>
