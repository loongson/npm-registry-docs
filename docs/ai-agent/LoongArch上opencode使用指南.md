# LoongArch上opencode使用指南

OpenCode 是一款开源终端 AI 编码智能体，可结合项目代码上下文，通过自然语言指令完成代码理解、功能开发、问题排查、重构与测试等工作。它不绑定模型厂商，支持 Claude、GPT、DeepSeek、GLM 以及本地模型；内置 LSP 集成、多会话并行、会话分享能力，适用于日常开发与团队协作。

上游仓库：[https://github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)

官方文档：[https://opencode.ai/docs](https://opencode.ai/docs)

**版本说明：**

- **最新版本**：2.5.1（`@opencode/cli`）
- **可用版本清单**：[LoongArch AI Agent 工具版本统计](../../stats/ai-agent_versions.md)
- **Node.js 版本要求**：≥ 18
- **支持 ABI**：仅 ABI2.0

## 一、配置 LoongArch npm 仓库

OpenCode 目前仅提供 ABI2.0 版本，请在 ABI2.0 系统上配置对应的 npm 仓库：

```sh
$ npm set registry https://registry.loongnix.cn:5873
```

## 二、安装 opencode

配置好对应源后全局安装：

```sh
$ npm install -g @opencode/cli@2.5.1
```

安装完成后用 `opencode --version` 确认版本：

```
$ opencode --version
opencode v2.5.1
```
> 注意：2.x之后包名改为 `@opencode/cli`；1.17.11、1.19.0、1.19.6 旧版本包名是 `opencode-ai`，使用 `npm install -g opencode-ai@版本号` 安装。

## 三、启动 opencode

在项目目录下直接运行，进入 TUI 交互界面：

```sh
$ opencode
```

主界面由三部分组成：中间的 opencode 横幅与输入框、输入框下方的当前 agent 与模型（`Build · deepseek-v4.1-flash og`）、底部状态栏显示当前目录与快捷键，右下角显示当前版本：

![opencode 主界面](../../images/opencode-01.png)

## 四、配置大模型

配置大模型有两种方式，任选其一：

### 方式一：交互式连接

1. 在 TUI 输入 `/connect`（或命令行执行 `opencode auth login`），打开集成列表：

![选择集成](../../images/opencode-02.png)

2. 以 OpenCode Go 订阅为例，选中 OpenCode 后选择登录方式：`OpenCode account`（账号登录）或 `API key (service account)`（服务账号 Key）。以 API key 为例，粘贴 Key 回车提交：

![输入服务账号 API Key](../../images/opencode-03.png)

3. 连接成功后，在 TUI 输入 `/models` 选择要使用的模型：

![选择模型](../../images/opencode-04.png)

### 方式二：配置文件（config-only，内网 / 自建端点）

直接编辑 `~/.config/opencode/opencode.json`，写入 OpenAI 兼容 provider 即可（`apiKey` 换成自己的）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "og": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "og",
      "options": {
        "baseURL": "http://127.0.0.1:8787/v1",
        "apiKey": "<你的 API Key>"
      },
      "models": {
        "deepseek-v4.1-flash": { "name": "deepseek-v4.1-flash" }
      }
    }
  },
  "model": "og/deepseek-v4.1-flash"
}
```

保存后无需 `/connect`，`/models` 里会直接出现该 provider 的模型（2.4.1 起支持）。

## 五、开始使用

1. 一个简单的对话示例如下：

![与 opencode 对话](../../images/opencode-05.png)

2. 常用入口

| 操作 | 说明 |
| --- | --- |
| `/` | 打开斜杠命令面板（`/init`、`/models`、`/connect`、`/diff`、`/editor`、`/mcps`、`/help`、`/exit` 等） |
| `Shift+Tab` | 切换 agent（Build / Plan 等） |
| `Ctrl+P` | 打开命令面板，可搜索全部动作与命令（面板内 `ctrl+x m` 切模型、`ctrl+x l` 切会话、`ctrl+x n` 新会话） |
| `Esc` | 关闭当前弹窗 |
| `Enter` | 发送消息（`Shift+Enter` 换行） |

3. 会话管理

opencode 把会话保存在本地，可以继续、分叉或导出：

```sh
$ opencode run -c                        # 继续最近一次会话
$ opencode run -s <sessionID>            # 指定会话继续
$ opencode run -s <sessionID> --fork     # 分叉出一条新分支
$ opencode session list                  # 列出历史会话
$ opencode session delete <sessionID>    # 删除会话
$ opencode session export                # 导出会话为 JSON
$ opencode session import <文件或URL>    # 导入会话
```
