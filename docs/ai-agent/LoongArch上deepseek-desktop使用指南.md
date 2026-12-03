# LoongArch上DeepSeek Harness桌面版使用指南

DeepSeek Harness 桌面版（安装包名 DSH Tauri，可执行程序 `deepseek-harness-desktop`）是 DSH 的图形客户端。安装包内置 Harness 运行时、前端界面与内置插件，安装后开箱即用，无需额外配置 Node.js、npm 源。支持在界面内对话、读写工程文件、执行系统命令；接入方式提供 DeepSeek 账号登录（手机号验证码、微信扫码）以及 API Key 两种。

上游仓库：[https://github.com/dsh-tauri/deepseek-harness-desktop](https://github.com/dsh-tauri/deepseek-harness-desktop)

**版本说明：**

- **最新版本**：v0.34.0
- **安装包下载**：[ABI1.0 deb 包](https://github.com/wjh-la/deepseek-harness-desktop/releases/download/v0.34.0/DSH.Tauri_0.34.0_loongarch64.deb) | [ABI2.0 deb 包](https://github.com/wjh-la/deepseek-harness-desktop/releases/download/v0.34.0/DSH.Tauri_0.34.0_loong64.deb) | [ABI2.0 rpm 包](https://github.com/wjh-la/deepseek-harness-desktop/releases/download/v0.34.0/dsh-tauri-0.34.0-1.fc43.loongarch64.rpm)
- **可用版本清单**：[LoongArch AI Agent 工具版本统计](../../stats/ai-agent_versions.md)
- **支持 ABI**：ABI1.0 | ABI2.0

## 一、安装

DSH Tauri 在 GitHub 发布页上同时提供 **ABI1.0** 和 **ABI2.0** 两套安装包，**两套 ABI 互不兼容**，所以第一步必须先确认系统 ABI。

### 1. 确认系统 ABI

```sh
$ LC_ALL=C readelf -h /bin/bash | grep Flags: | awk -F' ' '{ print $2 }'
```
- 输出 0x3, → 当前系统为 ABI 1.0
- 输出 0x43, → 当前系统为 ABI 2.0

### 2. 下载安装包（按 ABI 和系统选择）

```sh
# ABI1.0（deb 系）
$ wget -c https://github.com/wjh-la/deepseek-harness-desktop/releases/download/v0.34.0/DSH.Tauri_0.34.0_loongarch64.deb

# ABI2.0（deb 系）
$ wget -c https://github.com/wjh-la/deepseek-harness-desktop/releases/download/v0.34.0/DSH.Tauri_0.34.0_loong64.deb

# ABI2.0（rpm 系）
$ wget -c https://github.com/wjh-la/deepseek-harness-desktop/releases/download/v0.34.0/dsh-tauri-0.34.0-1.fc43.loongarch64.rpm
```

下载后建议核对 sha256 防止下错或包不完整：

```sh
$ sha256sum DSH.Tauri_*.deb dsh-tauri-*.rpm

cc8c97fbc0ee4376199d042de839de09de3fb52e701771587584c8618760e23c  DSH.Tauri_0.34.0_loongarch64.deb
645a22019d4339ce8360d2899747c83ebe4a5ab63812c0af6eadf6b1c54b0b15  DSH.Tauri_0.34.0_loong64.deb
61430e44505841e0d9a9262ca7eaf05e99e68b2b72d68f608fab4083e16b40e3  dsh-tauri-0.34.0-1.fc43.loongarch64.rpm
```

### 3. 安装

deb 包：

```sh
$ sudo dpkg -i "DSH Tauri_0.34.0_loongarch64.deb"    # ABI1.0
$ sudo dpkg -i "DSH Tauri_0.34.0_loong64.deb"        # ABI2.0
```

rpm 包：

```sh
$ sudo dnf install ./dsh-tauri-0.34.0-1.fc43.loongarch64.rpm    # ABI2.0
```

### 4. 验证

```sh
$ dpkg -l | grep dsh-tauri | tail -1   # deb：显示 dsh-tauri 0.34.0，架构 loongarch64 / loong64
$ rpm -q dsh-tauri                     # rpm：显示 dsh-tauri-0.34.0-1.fc43.loongarch64
```

## 二、首次启动

在桌面点击图标，或在终端执行：

```sh
$ deepseek-harness-desktop
```

首次启动会先安装一遍内置插件，随后停在「安装推荐插件」页。可以先直接点右下角的「跳过」，进入主界面。

![安装推荐插件页，点「跳过」](../../images/deepseek-desktop-01.png)

主界面由三部分组成：左侧是「新会话 / 插件 / 自动化任务 / 更多」和工作区列表，中间是对话区，底部输入框左侧是权限模式（默认「工作区内修改」），右侧是当前模型与推理等级。

![启动后的主界面](../../images/deepseek-desktop-02.png)

## 三、登录与模型配置

### 1. 账号登录

点左下角「更多」，菜单里有「设置 / 意见反馈 / 登录」三项：

![更多菜单](../../images/deepseek-desktop-03.png)

点「登录」后客户端会拉起浏览器，打开 DeepSeek 开放平台的授权登录页：

![等待登录对话框](../../images/deepseek-desktop-04.png)

如果浏览器没有自动弹出，可以在对话框里复制登录链接，手动在浏览器中打开。登录页提供两种账号登录方式：

1. **手机号 + 验证码**：选择国家区号（默认 `+86`），填手机号后点「发送验证码」，收到短信填入验证码，点「登录」。未注册的手机号会自动注册。
2. **微信扫码登录**：用手机微信扫右侧二维码，确认后即可完成登录。

![登录页：手机号验证码与微信扫码](../../images/deepseek-desktop-05.png)

### 2. 用 API Key 配置模型

1. 左下角「更多」→「设置」，左侧选「模型」；
2. 在 「API 密钥」输入框里粘贴开放平台申请的 `sk-…` Key：

   ![填写 API 密钥](../../images/deepseek-desktop-06.png)

3. 点「保存」，页面提示「已保存 DeepSeek (deepseek-official)。」，供应商名称后面出现绿点表示已就绪：

   ![保存成功](../../images/deepseek-desktop-07.png)

4. 回到主界面，点输入框右下角的模型名，可以切换模型（如 `DeepSeek-V4.1-Flash` / `DeepSeek-V4-Pro`）、调整推理等级（低 / 中 / 高）：

   ![选择模型与推理等级](../../images/deepseek-desktop-08.png)

要接其它厂商（Kimi、OpenRouter、自建 OpenAI / Anthropic 兼容网关等），在「模型」页点「+ 添加模型提供商」填 Base URL 与 Key 即可。

## 四、开始使用

在输入框描述任务即可，支持 `@` 引用工作区文件、`/` 唤出命令与技能；输入框左侧的权限模式决定模型能否改文件、执行命令，可选「只读 / 工作区内修改（默认）/ 完全访问」。一个简单的问答示例：

![修改文件](../../images/deepseek-desktop-09.png)

生成或引用文档后，回答里会给出文件链接（文件卡片），点开就能在**右侧面板预览**：Markdown 会渲染标题、列表和表格；Word（`.docx`）也能直接查看排版后的正文和表格，不用另装 Office。左侧对话保持可见，可以边看预览边继续让它改。用 `@` 引用工作区文件时同样可以点开预览。

![点开生成的 Word 文档，右侧直接预览排版与表格](../../images/deepseek-desktop-10.png)

## 五、插件

DSH 的插件随安装包内置在 `/usr/lib/DSH Tauri/resources/node_modules`，客户端左侧「插件」页可以查看和启停这些插件：

| 插件 | 分类 | 说明 |
| --- | --- | --- |
| `dsh-tauri` | desktop | 桌面壳的消息与原生功能桥接插件 |
| `dsh-tauri-ui` | desktop | 设置侧边栏、设置分区与共享 UI 集成点 |
| `dsh-tauri-model` | model | 模型选择与参数配置 |
| `dsh-tauri-extension` | developer-tools | 技能与 MCP 设置页 |
| `dsh-tauri-archive` | productivity | 会话归档：「删除工作区」改为「归档工作区」，新增「已归档会话」设置页 |
| `dsh-tauri-notification` | productivity | 原生通知：轮次完成、权限审批、提问提醒 |
| `dsh-tauri-remote` | developer-tools | 远程主机宿主：SSH 连接管理、远程 `dsh web` 自动启动 |
| `dsh-taiwind` | developer-tools | 插件共享的 Tailwind 样式表 |
