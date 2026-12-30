# LoongArch上OpenCode桌面版使用指南

OpenCode 桌面版（OpenCode-Rune）是开源终端 AI 编码智能体 opencode 的图形客户端，安装包内置本地后台服务与运行时，安装后开箱即用，无需额外配置 Node.js、npm 源。支持在界面内直接对话交互、读写工程文件、执行终端命令；模型配置文件与 CLI 版统一，共用 `~/.config/opencode/opencode.json`，可登录 OpenCode Go、OpenCode Console 账号，同时兼容任意 OpenAI 兼容接口。

上游仓库：[https://github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)

官方文档：[https://opencode.ai/docs](https://opencode.ai/docs)

**版本说明：**

- **最新版本**：2.6.7
- **安装包下载**：[ABI2.0 deb 包](https://github.com/wjh-la/opencode/releases/download/v2.6.7/OpenCode-Rune-2.6.7-linux-loong64.deb) | [ABI2.0 rpm 包](https://github.com/wjh-la/opencode/releases/download/v2.6.7/OpenCode-Rune-2.6.7-linux-loong64.rpm)
- **可用版本清单**：[LoongArch AI Agent 工具版本统计](../../stats/ai-agent_versions.md)
- **支持 ABI**：仅 ABI2.0

## 一、安装

OpenCode 桌面版目前只发布 **ABI2.0** 安装包，所以第一步先确认系统 ABI。

### 1. 确认系统 ABI

```sh
$ LC_ALL=C readelf -h /bin/bash | grep Flags: | awk -F' ' '{ print $2 }'
```
- 输出 0x3, → 当前系统为 ABI 1.0（不支持）
- 输出 0x43, → 当前系统为 ABI 2.0

### 2. 下载安装包（按系统选择）

```sh
# ABI2.0（deb 系）
$ wget -c https://github.com/wjh-la/opencode/releases/download/v2.6.7/OpenCode-Rune-2.6.7-linux-loong64.deb

# ABI2.0（rpm 系）
$ wget -c https://github.com/wjh-la/opencode/releases/download/v2.6.7/OpenCode-Rune-2.6.7-linux-loong64.rpm
```

下载后建议核对 sha256 防止下错或包不完整：

```sh
$ sha256sum OpenCode-Rune-2.6.7-linux-loong64.deb OpenCode-Rune-2.6.7-linux-loong64.rpm

cfbc32a621817953ed7650edc0c82bd8c26d355a1aedf21fe44aef1bc21268ad  OpenCode-Rune-2.6.7-linux-loong64.deb
05c249398522a4a65c0b3c0aeb77a30e92df6034fe3d50536070b70ce0e987f1  OpenCode-Rune-2.6.7-linux-loong64.rpm
```

### 3. 安装

deb 包：

```sh
$ sudo dpkg -i OpenCode-Rune-2.6.7-linux-loong64.deb
```

rpm 包：

```sh
$ sudo rpm -ivh OpenCode-Rune-2.6.7-linux-loong64.rpm
```

### 4. 验证

```sh
$ opencode --version
opencode-rune 2.6.7 (stable)
```

## 二、启动

在桌面环境下点击图标，或在终端执行 `opencode`：

```sh
$ opencode
```

随后进入会话界面。顶栏是应用菜单和会话标签（`+` 新建会话）；中间是 opencode 字样与输入框；输入框下方一行是工作模式（`Build` / `Plan`）、当前模型与思考强度、发送按钮；再下一行左侧切换项目（默认项目），右侧显示项目路径。

![启动后的新会话界面](../../images/opencode-desktop-01.png)

## 三、配置模型供应商

配置模型供应商有两种方式，任选其一：

### 方式1. 界面内连接（/connect）

在输入框输入 `/connect` 并回车，打开「集成」列表，可搜索模型服务商（有 OpenCode、OpenAI、Anthropic、Gemini API key、OpenRouter 等，下方还有 50X、302.AI、Abacus 等服务）：

![集成列表](../../images/opencode-desktop-06.png)

以 OpenCode 为例，选中后弹窗提供两种方式：「使用 OpenCode 登录」（用 Go 订阅、Console 工作区模型或 OpenCode 免费模型）或「改用 API 密钥」（粘贴 API Key）：

![连接 OpenCode](../../images/opencode-desktop-07.png)

登录成功后其模型会出现在模型选择器里。

### 方式2. 配置文件

直接编辑 `~/.config/opencode/opencode.json`，写入 OpenAI 兼容 provider 即可（以接入 DeepSeek 官方 API 为例，`apiKey` 换成自己的 DeepSeek API Key）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "deepseek": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "DeepSeek",
      "options": {
        "baseURL": "https://api.deepseek.com",
        "apiKey": "<你的 DeepSeek API Key>"
      },
      "models": {
        "deepseek-flash": { "name": "DeepSeek V4.1 Flash" },
        "deepseek-v4-pro": { "name": "DeepSeek V4 Pro" }
      }
    }
  },
  "model": "deepseek/deepseek-flash"
}
```

保存后重新打开客户端，输入框下方的模型会显示 `deepseek / deepseek-flash`。点模型名打开模型选择器：顶部可搜索模型，下面按供应商分组列出（最近 / deepseek / OpenCode Free 等），底部切换思考强度（Low / Medium / High）：

![模型选择器](../../images/opencode-desktop-02.png)

## 四、开始使用

在输入框描述任务即可，`Enter` 发送、`Shift+Enter` 换行，`@` 添加文件、`/` 调出命令与智能体、输入 `/` 会列出常用斜杠命令，如下是一个读写加命令的对话示例：

![一次对话完成读写与命令](../../images/opencode-desktop-05.png)

点输入框下方左侧的「默认项目」可以切换项目：支持搜索项目、「默认项目」、「其他项目」，以及 `+ 添加项目`（快捷键 `Ctrl+O`）：

![项目选择器](../../images/opencode-desktop-03.png)

## 五、常用命令与快捷键

| 命令 / 操作 | 说明 |
| --- | --- |
| `/init` | 引导生成 `AGENTS.md` |
| `/review` | 审查改动 |
| `/automation` | 创建、查看、暂停或删除本项目的自动化任务 |
| `/new` | 新建会话 |
| `/model` | 切换模型（`Ctrl+'`） |
| `/agent` | 切换到下一个智能体（`Ctrl+.`） |
| `/connect` | 登录 OpenCode Go、OpenCode Console 或其他模型提供者 |
| `/mcp` | 启用或禁用 MCP 服务器 |
| `/reload` | 从配置中重新加载智能体、命令、技能、MCP 服务器和插件 |
| `/feedback` | 在 GitHub 上报告错误或分享想法 |
| `Ctrl+O` | 添加项目 |
| `Enter` / `Shift+Enter` | 发送消息 / 换行 |
