<div align="center">

# 🤖 Rich AI OPC — 个人的 AI 助理

**专为一人公司（One-Person Company）与超级个体打造的全模态桌面端 AI 生产力工作台**

<a href="#-下载与安装"><img src="https://img.shields.io/badge/Desktop-Workstation-blue?style=flat-square" alt="Desktop Workstation" /></a>
<a href="#-下载与安装"><img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-2ea44f?style=flat-square" alt="Platform macOS | Windows" /></a>
<a href="#-核心功能亮点"><img src="https://img.shields.io/badge/Engine-Local%20%2B%20Cloud%20AI-8a2be2?style=flat-square" alt="Engine Ollama + Cloud AI" /></a>

[下载安装](#-下载与安装) • [界面预览](#-界面预览) • [核心功能亮点](#-核心功能亮点) • [快速上手指南](#-快速上手指南)

<br/>

<img src="docs/images/01-task-matrix.png" alt="Rich AI OPC 任务矩阵主界面" width="90%" />

</div>

---

## 📖 产品简介

**Rich AI OPC (v1.0.2)** 是一款开箱即用的跨平台桌面应用，旨在让一个人也能拥有一支完整的 AI 数字化团队。

软件内置 **40+ 全模态原子技能（Skills）** 与 **可视化 DAG 流程设计器**，支持**本地大模型（Ollama / GPU 显存实时监控）**与**云端全模态模型**一键切换。无论是通过手机微信远程下达指令生成 Office 报表，还是全自动编排“文案 → 海报 → 视频 → 语音 → 自媒体矩阵发布”，都能在本地桌面端一站式闭环完成。

---

## 📥 下载与安装

本项目直接提供编译打包好的桌面客户端安装包，无需配置任何开发环境，下载即用：

👉 **[前往 GitHub Releases 页面下载最新 v1.0.2 安装包](../../releases)**

| 操作系统 | 安装包格式 | 系统要求 |
| :--- | :--- | :--- |
| **macOS** (Apple Silicon) | [`rich-ai-opc-1.0.2.dmg`](https://github.com/GzRichChen/rich-ai-opc/releases/download/v1.0.2/rich-ai-opc-1.0.2.dmg "https://github.com/GzRichChen/rich-ai-opc/releases/download/v1.0.2/rich-ai-opc-1.0.2.dmg") | macOS 12.0 及以上 |
| **Windows** (64-bit) | [`rich-ai-opc-1.0.2-setup.exe`](https://github.com/GzRichChen/rich-ai-opc/releases/download/v1.0.2/rich-ai-opc-1.0.2-setup.exe "https://github.com/GzRichChen/rich-ai-opc/releases/download/v1.0.2/rich-ai-opc-1.0.2-setup.exe") | Windows 10 / 11 (64-bit) |

### 🪟 Windows 用户安装必看

> [!IMPORTANT]
> **解决首次安装提示「Windows 已保护你的电脑」：**
>
> 由于独立开源项目暂未购买商业 EV 代码签名证书，Windows Defender SmartScreen 首次运行时会拦截未知发布者应用（**软件纯本地运行、硬件级加密凭证，安全无毒**）。请按以下 **3 步**放行安装：
>
> 1. 双击运行 **`rich-ai-opc-1.0.2-setup.exe`** 安装包，弹出蓝色 **「Windows 已保护你的电脑」** 拦截窗口；
> 2. 若界面只显示 **「不运行」** 按钮，请先点击左侧的 **「更多信息」** 展开隐藏选项；
> 3. 点击右下角的 **「仍要运行」** 按钮，即可正常完成安装（仅首次安装需要确认一次）。

---

### 🍎 macOS 用户安装必看

> [!CAUTION]
> **解决首次打开提示「已损坏，无法打开」：**
>
> 由于独立开源项目暂未接入 Apple 商业签名公证，macOS 会默认拦截从浏览器下载的应用（**并非安装包损坏**）。请按以下 **3 步**操作即可正常打开：
>
> 1. 双击 `.dmg` 文件，将 **`rich-ai-opc.app`** 拖入 **`应用程序 (Applications)`** 文件夹；
> 2. 打开 macOS 自带的 **`终端 (Terminal)`**，复制并粘贴运行以下命令（输入电脑开机密码后按回车，输入密码时屏幕不显示字符属正常现象）：
>    ```bash
>    sudo xattr -rd com.apple.quarantine /Applications/rich-ai-opc.app
>    ```
> 3. 完成后回到「应用程序」双击图标即可正常启动（仅首次安装需要执行一次）。


---

## 🖼 界面预览

| 💬 AI 工作台（多技能协同与一键交付 Office） | 🧩 AI 流程设计中心（DAG 零代码编排） |
| :---: | :---: |
| ![AI工作台](docs/images/02-ai-workbench.png) | ![AI流程设计中心](docs/images/02-dag-orchestrator.png) |
| 支持 `@技能` 联想调用与本地知识库挂载，一句话自动生成 15 页商务科技风 PPTX 并直接落盘交付 | 可视化拖拽与 **AI 一键编排**工作流节点，支持文生图、图生视频、多角色配音与参数智能补全 |

| 📚 AI 文档中心（全模态资产与智能归类） | 📢 AI 自媒体中心（多平台矩阵创作分发） |
| :---: | :---: |
| ![AI文档中心](docs/images/03-document-center.png) | ![AI自媒体中心](docs/images/04-media-matrix.png) |
| 统一沉淀本地生成的图片、视频、音频、PDF 与 Office 资产，支持 **AI 一键归类**与跨文档关联分析 | 输入灵感一键生成黄金钩子短视频口播脚本、配图与分镜视频，支持多账号矩阵分发 |

| 📬 AI 消息中心（多邮箱聚合与智能分拣） | 📱 个人微信 ClawBot 远程指令通道 |
| :---: | :---: |
| ![AI消息中心](docs/images/06-mail-center.png) | ![微信ClawBot远程指令](docs/images/05-wechat-clawbot.png) |
| 自动聚合多邮箱收件箱，AI 智能分拣重点提醒、商务合作与账单并生成处理建议方案 | 基于官方 iLink Bot 协议直连，**无需公网域名与内网穿透**，手机微信发消息即可远程驱动电脑干活 |


---

## ✨ 核心功能亮点

### 1. 🎛️ 混合算力引擎：本地 Ollama + 云端全模态自由切换
* **顶部一键切换**：支持在 **本地模式**（数据完全不出本地，守护隐私）与 **云端模式**（聚合多家顶尖全模态 API）之间秒级切换。
* **硬件状态实时监控**：左下角实时显示本地 GPU 型号（如 NVIDIA RTX 4090）、显存占用率及本地 Ollama Daemon 在线状态。

### 2. 🔗 可视化 DAG 流程设计器与任务矩阵
* **零代码编排**：内置 `textGenerator`（文案/JSON）、`imageGenerator`（生图）、`videoGenerator`（图生视频）、`audioGenerator`（多角色配音）等 30+ 原子技能，支持自然语言描述后由 **AI 一键编排**生成工作流。
* **任务矩阵与定时调度**：支持手动触发与定时心跳守护队列，右侧实时输出执行流水日志与历史运行耗时统计。

### 3. 📱 手机微信远程操控（ClawBot 通道）
* **零网络配置直连**：在「配置中心 → 微信机器人」扫码绑定后，直接在手机微信向机器人发送指令（例如：*“帮我生成一份 Q4 销售数据分析 Excel 报表”*），客户端会在电脑后台自动运行工作流并将生成的 `.xlsx` / `.docx` / `.pptx` 文件回传至微信聊天框。
* **支持专属模板套用**：先在微信发送企业模板文件再发指令，OPC 即可自动识别并按模板格式填充输出。

### 4. 🗂️ 全模态 AI 文档中心与智能知识库
* **全资产统一沉淀**：自动归档每一次对话与工作流产出的图片、视频、音频、Office 文档及邮件缓存。
* **AI 智能检索与归类**：支持一键将未分类文件归纳至「商业方案」「研发技术」「财务报表」「每日情报」等专题，并提供跨文档关联分析与全文检索。

---
## 🚀 快速上手指南

### 第 1 步：安装并启动软件
下载对应操作系统的安装包（Windows / macOS），参照上方系统安全放行提示完成安装后，打开 **Rich AI OPC**。

---

### 第 2 步：打开内置交互式《使用指南》
进入主界面后，直接点击右上角的 **`📖 使用指南`** 按钮，即可弹出 **《Rich AI OPC 全功能上手与使用指南》** 引导面板：

![Rich AI OPC 全功能上手与使用指南](docs/images/user-guide.png)

> [!TIP]
> **内置指南完整涵盖 8 大核心模块的全流程图文教程：**
> * **STEP 01 配置中心**：代理网络、本地 GGUF/Ollama 模型、云端模型网关、多邮箱渠道、微信 ClawBot 与 41 项 AI 技能列表
> * **STEP 02 任务矩阵**：24/7 定时调度、可视化排期日历与自动化流水线总控
> * **STEP 03 AI 工作台**：自然语言对话调度原子技能与工作流（桌面端 / 手机微信端实时互通）
> * **STEP 04 AI 自媒体中心**：多平台账号独立沙盒隔离、几张图秒出有声短视频与 AI 矩阵增长复盘
> * **STEP 05 AI-文档中心**：本地多模态资产预览、AI 全文摘要与企业知识库双向闭环
> * **STEP 06 AI-流程设计中心**：可视化 DAG 节点编排、AI 一键生成工作流与蓝图共享
> * **STEP 07 AI-消息中心**：多邮箱聚合收信、AI 风险分拣、外文全文翻译与企业模板写信
> * **STEP 08 微信远程指挥**：通过个人微信直接向桌面端 OPC 派发任务并自动接收成品文件

---

### 第 3 步：填入自己的 API Key，接入大模型引擎

进入左侧菜单 **`⚙️ 配置中心`**，选择以下任一方式配置你的专属模型底座（所有 API Key 均通过系统硬件级加密存储于本地，绝不上传第三方）：

#### 方式 A：接入云端大模型（推荐 · 支持一键套用主流厂商模板）
1. 切换到 **`线上模型网关`** 标签页，点击 **`新增模型`**；
2. 点击高级路由下方的 **`快速套用模板`**（内置 **火山引擎、豆包语音 3.0、豆包声音复刻、DeepSeek、Gemini、阿里云百炼、硅基流动、OpenRouter、DGrid、通用聚合网关** 10 种预设，系统将自动填好接口地址 `Base URL` 与多模态路由规则）；
3. 在 **`API Key`** 输入框中填入**你自己申请的对应平台密钥**（若使用火山引擎/豆包，请在「静态模型列表」中填入你自己的接入点 `ep-xxxx` ID）；
4. 点击 **`测试`** 确认连通后，点击 **`设为默认`** 并 **`保存配置`**（顶部状态栏可随时一键切换「云端 / 本地」引擎）。

#### 方式 B：接入本地离线大模型（零 API 费用 · 完全离线隐私）
1. 切换到 **`本地模型`** 标签页；
2. 选择本机下载好的 **GGUF 模型文件**（如 `Qwen2.5-7B`）或连接本机运行的 **Ollama** 服务；
3. 运行冒烟测试通过后保存，即可断网纯本地驱动所有办公与自动化任务。



## 📄 开源协议与声明

* 软件安装包免费提供给个人与超级个体使用，所有本地生成的文档、媒体与向量索引数据均保存在用户本机目录中。
* 仓库 `Releases` 页面持续更新最新桌面端安装包，欢迎提交 Issue 反馈使用建议！

