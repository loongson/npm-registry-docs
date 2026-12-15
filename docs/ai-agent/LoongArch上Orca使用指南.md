# LoongArch上Orca使用指南

Orca 是一款面向「多智能体并行开发」的新一代 IDE：它为每个任务创建独立的工作树（worktree），在同一界面中并行运行多个 AI 智能体，查看改动差异、浏览 GitHub 议题与拉取请求，并在智能体完成或需要介入时推送桌面通知。智能体既可以在 Orca 内的「聊天界面」中直接对话，也可以按各工具原生的 CLI 方式在「终端」中运行——因此它可以统一管理 Claude、Codex、Grok、GitHub Copilot、OpenCode、PI、Goose、Kilocode、Cline 等数十种智能体。

上游仓库：[https://github.com/stablyai/orca](https://github.com/stablyai/orca)

**版本说明：**

- **最新版本**：1.4.283
- **安装包下载**：[ABI1.0 deb 包](https://github.com/Xiao-Tao/orca/releases/download/v1.4.283/orca-ide_1.4.283_loongarch64.deb)
- **可用版本清单**：[LoongArch AI Agent 工具版本统计](../../stats/ai-agent_versions.md)
- **支持 ABI**：仅支持 ABI1.0

## 一、安装

Orca 在 LoongArch 上以 deb 包形式提供，当前仅提供 **ABI1.0** 版本，所以第一步必须先确认系统 ABI。

### 1. 确认系统 ABI

```sh
$ LC_ALL=C readelf -h /bin/bash | grep Flags: | awk -F' ' '{ print $2 }'
```
- 输出 0x3, → 当前系统为 ABI 1.0
- 输出 0x43, → 当前系统为 ABI 2.0

### 2. 下载安装包

```sh
$ wget -c https://github.com/Xiao-Tao/orca/releases/download/v1.4.283/orca-ide_1.4.283_loongarch64.deb
```

下载后建议核对 sha256 防止下错或包不完整：

```sh
$ sha256sum orca-ide_1.4.283_loongarch64.deb

c6aa2fcb15c247412b3c24315d0c5f93672672ae2045443f523cf30a3b503da9  orca-ide_1.4.283_loongarch64.deb
```

### 3. 安装

```sh
$ sudo dpkg -i orca-ide_1.4.283_loongarch64.deb
```

### 4. 验证

```sh
$ dpkg -l orca-ide | tail -1     # 显示 1.4.283，架构 loongarch64
$ orca-ide --version
1.4.283
```

安装目录为 `/opt/Orca`，命令行入口为 `/usr/bin/orca-ide`，应用菜单中显示为 **Orca**。

## 二、启动与初始化

在桌面环境下点击图标，或在终端执行 `orca-ide`。首次启动会进入 5 步初始化向导。

**第 1 步：选择智能体的使用方式**

可选「聊天界面」或「终端」。聊天界面会在 Orca 内渲染消息与代码差异；终端则直接运行各智能体原生的 CLI，与官方发布版本完全一致。若检测到的智能体都不支持聊天界面，向导会提示它们将在终端中打开：

![选择智能体使用方式](../../images/orca-01.png)

**第 2 步：选择默认代理**

列出当前支持的聊天界面智能体（Claude、Codex、Grok、GitHub Copilot、OpenCode、PI、Goose、Kilocode、Kiro、Auggie、Cline 等）。下方的「Yolo 模式」允许智能体不询问即执行命令和编辑文件，部分智能体还会绕过沙箱，建议仅在信任的项目中开启：

![选择默认代理](../../images/orca-02.png)

**第 3 步：选择主题**

可跟随系统的颜色模式，并在 Orca 浅色、GitHub Light、VS Code Light+、Catppuccin Latte 等主题中选择：

![选择主题](../../images/orca-03.png)

**第 4 步：设置 GitHub 任务**

安装 GitHub CLI（`gh`）后，即可在 Orca 的任务视图中浏览 GitHub 议题和拉取请求、在工作树中查看议题状态、评审状态与 CI 检查，并直接阅读、评论和合并拉取请求。若本机未安装，页面会显示「CLI 未安装」，可点「安装 gh」；Linear、GitLab、Bitbucket、Azure DevOps、Gitea、Jira 等其他任务来源，位于「设置 → 集成」中配置。

![设置 GitHub 任务](../../images/orca-04.png)

**第 5 步：设置通知**

选择智能体完成工作或需要帮助时的提示音，可先「发送测试通知」确认效果：

![设置通知](../../images/orca-05.png)

初始化过程中可随时点左下角「稍后设置」跳过。

## 三、配置智能体

Orca 本身不内置模型，而是调用系统中已安装的智能体 CLI。启动时会扫描 `PATH` 中的常见智能体（如 `pi`、`claude`、`codex`、`qwen`、`codebuddy`、`opencode`、`zcode` 等），检测结果决定哪些智能体可用、以聊天界面还是终端方式打开。

配置入口有两处：

- 初始化向导第 2 步「选择默认代理」；
- 主界面左下角「...」→「设置」→「AI 能力 → 代理」，可设置所有智能体的默认打开方式（聊天 / 终端）、新智能体的默认权限（如「完全访问」），以及已检测智能体的启用状态与启动命令（示例中检测到 ZCode，命令为 `zcode --mode 'yolo'`）：

![代理设置](../../images/orca-06.png)

设置页面分为三组：

- **AI 能力**：代理、AI 提供商账户、编排、计算机控制、语音
- **初始设置**：Orca 账户、通用、工作区清理、集成、移动端、Bots
- **工作流**：自动化、产物、分享技能、分享链接、代理会话搜索、Git 和源代码控制、任务来源

在 Orca 中新建 bot 时，可以为该 bot 指定使用的智能体、模型与权限（包括是否开启 Yolo 模式），同一个工作区里可同时运行多个不同供应商的智能体。下例新建一个名为「代码审查员」的 bot，并将它绑定到本地 Linux 上的聊天型智能体：

![新建 bot](../../images/orca-09.png)

> 提示：若启动后提示「已检测的智能体都不支持聊天界面」，说明 Orca 当前使用终端模式——这是正常行为，按需安装并登录对应 CLI 即可。

## 四、开始使用

初始化完成后进入主界面。Orca 提供「聊天界面」与「终端」两种使用方式。

### 1. 聊天界面

在输入框中直接描述任务即可（`Enter` 发送、`Shift+Enter` 换行，`@` 引用文件、`/` 调出命令），智能体的回复、工具调用与代码差异都会渲染在对话里；输入框右下角显示当前模型与思考等级，可点击切换。一个简单的对话：

![与 PI 对话](../../images/orca-07.png)

### 2. 终端

切到顶部的终端标签页，即可按各智能体原生 CLI 的方式操作，与官方发布版本完全一致——例如在 Orca 终端里直接运行 `pi --version`：

![在 Orca 终端中使用](../../images/orca-08.png)

### 3. 让智能体改代码并审查差异

在聊天中描述改动需求，智能体会读取文件、修改代码，并把 **diff** 直接渲染在对话里（删除行标红、新增行标绿），随后给出实测结果与边界条件提醒，便于逐条确认后决定是否接受：

![智能体改代码并展示 diff](../../images/orca-10.png)

### 4. 多个工作树并行

同一仓库可以创建多个工作树（git worktree），左侧「项目」按工作树组织各自的会话，可同时推进多条任务线、互不干扰；在项目上点「+」即可新建工作树（可指定来源分支与智能体）。

![多个工作树并行](../../images/orca-11.png)

典型使用流程：

1. 在「项目」中添加仓库，Orca 会为仓库建立工作树；
2. 点击「新建 bot」或从模板创建 bot，为其选择智能体与模型；
3. 在聊天或终端中描述任务，智能体读取文件、执行命令、修改代码；
4. 在右侧面板查看改动差异，确认后提交；
5. 需要并行处理多个任务时，为每个任务开一个新的工作树与 bot，各自独立运行。

## 五、常用快捷键

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl+Enter` | 初始化向导中「继续」 |
| `Ctrl+L` | 切换右侧边栏 |
| `Esc` | 关闭当前弹层/提示 |


