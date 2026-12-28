<div align="center">
  <img src="./assets/icon.png" alt="Kano" width="128" height="128" />
  <h1>Kano</h1>
  <p>面向本地与远端 AI 应用的桌面启动器</p>
  <p>
    <a href="https://github.com/syncshio/kano/releases/latest">下载最新版</a>
    ·
    <a href="https://jihulab.com/syncshio/kano/-/packages">中国大陆镜像（极狐）</a>
    ·
    <a href="https://github.com/syncshio/kano-plugins">官方开源插件</a>
    ·
    <a href="https://github.com/syncshio/kano-plugin-sdk">插件 SDK</a>
    ·
    <a href="https://github.com/syncshio/kano/issues">问题反馈</a>
  </p>
</div>

> [!NOTE]
> **Kano 客户端本体与核心执行后端为闭源软件。** 本仓库（`syncshio/kano`）仅作为官方发布与反馈仓库，用于分发桌面安装包、自动更新清单及收集问题，不包含客户端本体源码。
>
> Kano 的绝大部分业务逻辑由**开源插件**完成，官方插件源码与插件开发 SDK 均在独立公开仓库维护。

## 下载与安装

| 渠道            | 地址                                                                                 | 说明                                               |
| --------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------- |
| GitHub Releases | [下载最新版](https://github.com/syncshio/kano/releases/latest)                       | 全球默认源，下载 `kano-<version>-x64-setup.exe`    |
| 极狐软件包库    | [jihulab.com/syncshio/kano/-/packages](https://jihulab.com/syncshio/kano/-/packages) | 中国大陆镜像，进入 `kano-desktop` 选择最新版本下载 |

- **支持平台**：当前正式发布 **Windows x64** 安装包；客户端内置 SSH 托管能力，支持连接并部署远端 **Linux（x64 / ARM64）** 执行环境。
- **开箱即用**：安装包内置运行时、独立 `uv` 与预装官方插件，**无需提前安装 Python、Node.js 或 Go**。支持自定义安装目录，覆盖升级与卸载仅清理 Kano 自身文件，不触碰同目录用户数据。
- **自动更新与数据目录**：启动后按地区自动选源（中国大陆优先极狐，其余优先 GitHub），更新清单经 Ed25519 签名校验并支持差分更新。配置与工具缓存默认存放于 `%USERPROFILE%\.kano`，应用与模型目录可自由指定。

## AI Agents 与自动化安装

如需通过 AI Agent 或脚本自动获取并安装最新版本，请按以下公开接口解析固定版本地址并校验安装包：

- **GitHub（全球）**
  - 最新签名清单：`https://github.com/syncshio/kano/releases/latest/download/desktop-win32-x64.json`
  - 固定版本安装包：`https://github.com/syncshio/kano/releases/download/v<version>/<file>`
  - 使用 `gh` CLI 直接下载：`gh release download -R syncshio/kano --pattern 'kano-*-x64-setup.exe'`
- **极狐镜像（中国大陆，匿名只读）**
  1. 查询最新版本号：`https://jihulab.com/api/v4/projects/390385/packages?package_type=generic&package_name=kano-desktop-win32-x64&order_by=created_at&sort=desc&per_page=1`
  2. 读取签名清单：`https://jihulab.com/api/v4/projects/390385/packages/generic/kano-desktop-win32-x64/<version>/desktop-win32-x64.json`
  3. 下载安装包：`https://jihulab.com/api/v4/projects/390385/packages/generic/kano-desktop/<version>/<file>`

清单中的 `payload` 为 JSON 字符串，包含 `version` 及 `files[0]`（`url`、`size` 与 Base64 编码的 `sha512`）。Windows PowerShell 下载、校验并静默安装示例：

```powershell
$feedPath = Join-Path $env:TEMP 'kano-desktop-feed.json'
curl.exe -fsSL 'https://github.com/syncshio/kano/releases/latest/download/desktop-win32-x64.json' -o $feedPath
$info = ((Get-Content -Raw -Encoding UTF8 $feedPath | ConvertFrom-Json).payload | ConvertFrom-Json)
$file = $info.files[0]
$out = Join-Path $env:TEMP $file.url

curl.exe -fL "https://github.com/syncshio/kano/releases/download/v$($info.version)/$($file.url)" -o $out
$stream = [IO.File]::OpenRead($out)
try { $sha512 = [Convert]::ToBase64String([Security.Cryptography.SHA512]::Create().ComputeHash($stream)) } finally { $stream.Dispose() }
if ($sha512 -ne $file.sha512) { throw 'Installer SHA-512 mismatch' }

Start-Process -FilePath $out -ArgumentList '/S' -Wait
```

> NSIS 静默参数：`/S` 静默安装；`/currentuser`（默认）或 `/allusers` 指定安装范围；`/D=<路径>` 指定自定义安装目录（必须放在参数末尾且路径不加引号，例如 `'/S /D=D:\Kano'`）。

## 插件架构与开源生态

Kano 宿主仅负责桌面窗口、统一工作台、任务调度与底层执行服务；**绝大部分产品功能均通过独立插件完成**，并支持在客户端插件市场内独立热更新与安装第三方插件。全部官方插件与开发工具包均已开源：

| 项目           | 仓库 / npm                                                                                                                                                       | 说明                                                                |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 官方开源插件   | [syncshio/kano-plugins](https://github.com/syncshio/kano-plugins) · [npm `@syncshio`](https://www.npmjs.com/org/syncshio)                                        | 全部 12 个预装官方插件源码，也是第三方插件开发范本                  |
| 插件开发 SDK   | [syncshio/kano-plugin-sdk](https://github.com/syncshio/kano-plugin-sdk) · [`@syncshio/kano-plugin-sdk`](https://www.npmjs.com/package/@syncshio/kano-plugin-sdk) | TypeScript 契约、宿主共享组件、Vite 热更新、Tailwind 预设与测试工具 |
| 插件脚手架     | [`@syncshio/create-kano-plugin`](https://www.npmjs.com/package/@syncshio/create-kano-plugin)                                                                     | 一键初始化第三方插件项目                                            |
| 预编译扩展轮子 | [syncshio/kano-wheels](https://github.com/syncshio/kano-wheels)                                                                                                  | 供 Python 加速插件自动匹配的预编译 CUDA / Cython Wheel 仓库         |

当前随安装包预装的官方插件包括：

- **应用与工作流**：[ComfyUI](https://github.com/syncshio/kano-plugins/tree/main/packages/comfyui)、[Stable Diffusion WebUI](https://github.com/syncshio/kano-plugins/tree/main/packages/sd-webui)、[llama.cpp](https://github.com/syncshio/kano-plugins/tree/main/packages/llamacpp)、[DeepSeek Harness (dsh)](https://github.com/syncshio/kano-plugins/tree/main/packages/dsh)、[Minecraft](https://github.com/syncshio/kano-plugins/tree/main/packages/minecraft)
- **模型与资产**：[Civitai 模型市场](https://github.com/syncshio/kano-plugins/tree/main/packages/civitai)、[Hugging Face 模型市场](https://github.com/syncshio/kano-plugins/tree/main/packages/huggingface)、[资产库](https://github.com/syncshio/kano-plugins/tree/main/packages/output-gallery)
- **加速与工具**：[Python 加速与常用组件](https://github.com/syncshio/kano-plugins/tree/main/packages/python-accelerators)、[Git 镜像加速](https://github.com/syncshio/kano-plugins/tree/main/packages/git-mirror)、[整合包工坊](https://github.com/syncshio/kano-plugins/tree/main/packages/recipe-studio)、[硬件状态监控](https://github.com/syncshio/kano-plugins/tree/main/packages/system-monitor)

开发第三方或定制插件，使用脚手架创建项目后在 Kano 设置中开启**插件开发者模式**并运行 `npx kano-plugin dev` 即可热重载调试（详见 [SDK 文档](https://github.com/syncshio/kano-plugin-sdk#readme)）：

```bash
npm create @syncshio/kano-plugin@latest my-plugin
```

## 问题反馈

- 客户端安装、自动更新、本体运行问题与建议：提交至 [本仓库 Issues](https://github.com/syncshio/kano/issues)。
- 官方插件缺陷、应用适配需求或代码贡献：前往 [syncshio/kano-plugins](https://github.com/syncshio/kano-plugins/issues) 或 [syncshio/kano-plugin-sdk](https://github.com/syncshio/kano-plugin-sdk/issues)。
