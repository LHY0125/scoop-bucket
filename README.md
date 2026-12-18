# Crate Scoop Bucket

个人 [Scoop](https://scoop.sh) bucket（桶名 `crate`）：收录自有项目，以及日常使用的第三方工具。

## 快速开始

```powershell
scoop bucket add crate https://github.com/LHY0125/scoop-crate
scoop install crate/<app>    # <app> 取下方清单中的名字
```

## 应用清单

### 自有项目


| App              | 说明                                                               |
| ------------------ | -------------------------------------------------------------------- |
| `patheditor-gui` | Windows PATH 与环境变量图形编辑器                                  |
| `patheditor-cli` | Windows PATH 命令行编辑器；命令为 `patheditor`，并提供 `path` 别名 |
| `nascli`         | 绿联 NAS OpenCLI 客户端，走 UGOS Pro 的访问令牌接口                |

### 第三方工具


| App                       | 上游                                                                                                  | 说明                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `ugos-cli`                | [metaneutrons/ugos-cli](https://github.com/metaneutrons/ugos-cli)                                     | 绿联 NAS 管理 CLI、MCP 服务端与 Rust 客户端库                           |
| `unc`                     | [UGOS Pro 开发者门户](https://developer.ugnas.com/)                                                   | 绿联官方 CLI：文件、Docker、下载、存储、应用检索与控制面板              |
| `ugcli`                   | [UGOS Pro 开发者门户](https://developer.ugnas.com/us/doc/tools/ugcli)                                 | 绿联官方 UGOS Pro 应用开发 CLI：创建、校验与打包应用                    |
| `aoci-code`               | [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)                                         | 本地代码库与数据库模式的版本化索引，提供 `aoci` CLI 与 stdio MCP 服务端 |
| `agency-agents-app`       | [应用本体](https://github.com/msitarzewski/agency-agents-app) / [官网](https://agencyagents.app)      | 浏览、安装与跟踪 agency-agents 人设的桌面应用                           |
| `termix-cli`              | [Termix-SSH/CLI](https://github.com/Termix-SSH/CLI)                                                   | Termix 服务端命令行客户端：SSH 终端、远程执行、SFTP、隧道、Docker       |
| `rust-anything`           | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)                               | 把应用逐块改写成 Rust，并用原实现的行为记录校验每一步                   |
| `rscoop`                  | [AmarBego/Rscoop](https://github.com/AmarBego/Rscoop)                                                 | Scoop 包管理器图形界面：搜索、安装、更新、清理                          |
| `contextmenumgrplus`      | [PLFJY/ContextMenuMgr](https://github.com/PLFJY/ContextMenuMgr)                                       | Windows 右键菜单管理，拦截第三方应用塞入的条目                          |
| `desktopiconlayout`       | [zhangyoucaimy/Windows-DesktopIconLayout](https://github.com/zhangyoucaimy/Windows-DesktopIconLayout) | 保存与还原 Windows 桌面图标位置                                         |
| `arke`                    | [Koimsurai/Arke](https://github.com/Koimsurai/Arke)                                                   | Rust/GPUI 文件资源管理器，强调不卡顿（x64 / ARM64）                     |
| `argus`                   | [Ray-lea/Argus](https://github.com/Ray-lea/Argus)                                                     | 现代 Windows 任务管理器（Rust/GPUI，x64 / ARM64）                       |
| `tubatools`               | [luolangaga/tubatools](https://github.com/luolangaga/tubatools)                                       | 图吧工具箱 CE（TubaWinUI3，x64 / ARM64）                                |
| `openspeedy`              | [game1024/OpenSpeedy](https://github.com/game1024/OpenSpeedy)                                         | 开源游戏变速工具（x64）；联网游戏使用可能触发反作弊封禁                 |
| `watt-toolkit`            | [BeyondDimension/SteamTools](https://github.com/BeyondDimension/SteamTools)                           | Watt Toolkit（原 Steam++），Steam 与游戏多功能工具箱（Windows x64）     |
| `steam-achievement-manager`             | [gibbed/SteamAchievementManager](https://github.com/gibbed/SteamAchievementManager)                  | Steam 游戏成就与统计管理工具                                            |
| `sculta`                  | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)                                         | 面向 AI Agent 的 3D 建模 CLI 与 MCP 服务端（官方 npm/WASM 包）          |
| `fanqie-novel-downloader` | [POf-L/Fanqie-novel-Downloader](https://github.com/POf-L/Fanqie-novel-Downloader) | 番茄小说搜索、下载与离线阅读客户端（Windows x64 / ARM64）               |
| `komari-agent`            | [komari-monitor/komari-agent](https://github.com/komari-monitor/komari-agent) | Komari 监控探针（Windows x86 / x64 / ARM64）；服务由 nssm 外部托管     |
| `lume`                    | [HloongDev/Lumedesktop](https://github.com/HloongDev/Lumedesktop) | Windows 桌面美化客户端：壁纸、Dock、灵动岛与桌面组件                    |
| `navicat-premium-lite-cs` | [Navicat Premium Lite](https://www.navicat.com.cn/products/navicat-premium-lite) | Navicat Premium Lite 简体中文版（Freeware）                             |
| `tern`                    | [Stencil Tern](https://stencil.so/tern)                                                               | Stencil（omp 作者）的 Rust 原生终端工作区，闭测中；持久化 daemon 会话、原生 blocks 与 omp 集成（x64 / ARM64） |

## 安装形态


| App                                      | 形态                                                                                                                                   |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `patheditor-gui`                         | portable zip，解压即用，不写注册表、不注册卸载项；需要 Windows 10+（自带 WebView2），编辑系统 PATH 需管理员权限                          |
| `patheditor-cli`、`nascli`、`termix-cli` | 单文件可执行                                                                                                                           |
| `ugos-cli`                               | zip，解压后为 `ugos-cli.exe` 与 `ugos-mcp.exe`（x64 / ARM64）                                                                           |
| `unc`                                    | zip，包内带版本目录（x64 / ARM64）；不要在 Scoop 下运行 `unc upgrade`/`unc uninstall`                                                    |
| `ugcli`                                  | 单文件可执行（x64 / ARM64）                                                                                                            |
| `aoci-code`                              | zip，内含 `aoci.exe`                                                                                                                   |
| `agency-agents-app`                      | 上游只发 NSIS 安装器；清单按架构用 `pre_install` 调 7-Zip 解包为免安装形态（x64 / ARM64），v0.3.3+ 已代码签名，需要 WebView2 运行时 |
| `rust-anything`                          | zip，包内含版本目录、README 与 CHANGELOG                                                                                               |
| `rscoop`                                 | 单文件可执行（Tauri，需要 Microsoft Edge WebView2 运行时；当前 Windows 10/11 已预装）                                                  |
| `contextmenumgrplus`                     | self-contained 单文件 portable EXE（x64 / x86 / arm64）；启动会请求管理员权限，`Data` 目录走 persist，独立注册表写入保护会保留 |
| `desktopiconlayout`                      | 单文件可执行（PS2EXE 打包的 .NET WinForms，无需额外运行时）                                                                            |
| `arke`                                   | 单文件可执行（x64 / ARM64）                                                                                                            |
| `argus`                                  | 单文件可执行（x64 / ARM64，免安装版）                                                                                                  |
| `openspeedy`                             | signed portable zip（x64）                                                                                                             |
| `watt-toolkit`                           | x64 Native AOT 便携 7z 压缩包                                                                                                          |
| `tubatools`                              | portable zip（x64 / ARM64）；启动通常请求管理员权限，内置工具可能触发 Defender 误报                                                      |
| `steam-achievement-manager`             | x86 .NET Framework 4.8 便携 zip，包含 `SAM.Game.exe` 与 `SAM.Picker.exe`                                                               |
| `sculta`                                 | 官方 npm/WASM 包，依赖 Node.js 18+，提供 `sculta` 与 `sculta-mcp` 命令                                                                 |
| `fanqie-novel-downloader`                | Windows x64 / ARM64 单文件便携版（未签名）                                                                                             |
| `komari-agent`                           | 单文件可执行（x86 / x64 / ARM64）；配置持久化到 `persist\komari-agent\config.json`                                                    |
| `lume`                                   | Inno Setup 安装包解包为便携目录（x64）；快捷方式指向实际版本目录（避开 `current` junction），`Data`、`Wallpapers` 走 persist，需要 WebView2 Runtime |
| `navicat-premium-lite-cs`                | 官方 Inno Setup 安装包解包为便携目录（x64）；设置位于 HKCU 和 `Documents\Navicat`，不受 Scoop persist 管理                    |
| `tern`                                   | 官方免安装 zip（x64 / ARM64，包内 `tern/`），解压即用；不执行 Inno Setup 安装器；配置/状态在 `%APPDATA%\Tern` 与 `%LOCALAPPDATA%\Tern` |

## 注意事项

- `extras` bucket 中另有一个无关项目占用了 `patheditor` 这个名字，请勿安装 `extras/patheditor`。
- `ContextMenuMgr` 这个名字在 `anderlli0053/DEV-tools` 等桶里指另一个 Freeware 工具（tomato-extra）；本桶的 `contextmenumgrplus` 才是 PLFJY 的 Context Menu Manager Plus。
- `contextmenumgrplus` 与作者的 beta 包 `contextmenumgrplus-beta` 互斥，不能并排安装。
- `openspeedy` 使用变速功能可能触发部分联网游戏的反作弊机制并导致封禁；不要在竞争性联网游戏中使用。
- `argus` 需要特权服务或替换任务管理器时请用官方安装版；不要从 Scoop 的可写目录安装服务。
- `fanqie-novel-downloader` 上游未声明许可证；下载内容请遵守版权与平台规则，避免高频请求。
- `unc` 不要在 Scoop 安装下运行 `unc upgrade` 或 `unc uninstall`，否则会覆盖/删除 Scoop 管理的二进制；需要技能时用 `unc skill setup --source "%SCOOP%\apps\unc\current\skills\unc" --yes`。
- `contextmenumgrplus` 的单文件便携版启动时请求管理员权限，并自带会保留到退出后的注册表写入保护；需要安装驱动或其他软件时先关闭该保护。
- `agency-agents-app` 从 v0.3.3 起安装器已代码签名；人设会写入检测到的工具配置目录，卸载 Scoop 包不会自动清理。
- `lume` 解包模式不注册通知身份 MSIX，通知可能回退；需要 WebView2 Runtime，缺失时安装 `extras/webview2`。Lume 的界面完整性校验会拒绝包含 `current` junction 的启动路径，因此清单的 `post_install` 会把开始菜单快捷方式改写为实际版本目录；请从快捷方式启动，不要直接运行 `apps\lume\current\LumeShell.exe`（否则会报 `account.js` / `0x80070017`）。
- `navicat-premium-lite-cs` 的连接和设置保存在 HKCU 和 `Documents\Navicat`，卸载前用 Export Connections 导出 `.ncx` 备份；下载使用简体中文 `_cs_` 安装器。
- `tubatools` 与上游 `luolangaga/scoop-tubatools` 的 `tubatool`（单数）不是同一个包，避免同时安装造成快捷方式或数据混淆。
- `rust-anything` 上游也有 `erkamyaman/scoop-bucket` 同名包；卸载前先运行 `rust-anything setup --remove`，否则会留下指向已删除 shim 的 agent 配置。
- `komari-agent` 的 Windows 服务由 nssm 外部托管，Scoop 不自动注册或注销：升级前 `Stop-Service komari-agent`，更新后 `Start-Service komari-agent`；卸载前先 `Stop-Service` 再 `nssm remove komari-agent confirm`。`pre_uninstall` 会在服务仍存在时发出警告但不会阻止卸载：忽略警告可能导致运行中的服务使卸载中途失败，或留下指向已删除程序的残留服务。模板默认禁用 agent 自更新，安装后需填写 endpoint/token。
- `games` bucket 也有同名 `steam-achievement-manager` 清单；要使用本桶版本时请运行 `scoop install crate/steam-achievement-manager`。
- `tern` 目前为 Stencil 封闭内测；清单固定为 0.9.60 构建 `20261217-102127-ce4a63c`，下载 URL 含构建 ID，公开 API 未返回 latest 版本，无法用 Excavator 自动更新。更新时从 `https://build.stencil.so/tern` 获取 x64 / ARM64 便携 zip 新链接并手动替换版本、URL 与哈希。请在应用 Settings › General 关闭 `Update automatically`，统一用 `scoop update tern`；内置更新器可能绕过 Scoop 修改安装目录。配置、插件和日志位于 `%APPDATA%\Tern` 与 `%LOCALAPPDATA%\Tern`，不受 Scoop persist 管理。

## 详细文档


| 文档                              | 内容                                           |
| ----------------------------------- | ------------------------------------------------ |
| [NAS 命令行工具](docs/nas-cli.md) | `nascli` / `ugos-cli` / `unc` / `ugcli` 怎么选 |
| [应用使用提示](docs/usage.md)     | 各应用的配置、更新与注意事项                   |

## 相关链接

- [PathEditor](https://github.com/LHY0125/PathEditor)（`patheditor-*` 上游）
- [ugreen-nas-cli](https://github.com/LHY0125/ugreen-nas-cli)（`nascli` 上游）
- [Bucket Issues](https://github.com/LHY0125/scoop-crate/issues)

## 维护

清单编写、校验与发布流程见 [AGENTS.md](AGENTS.md) 与 [.claude/skills/scoop-bucket/SKILL.md](.claude/skills/scoop-bucket/SKILL.md)。

## License

本仓库的清单与文档以 Unlicense 授权（见根目录 `LICENSE`）。各软件遵循自身许可证：


| 项目                                         | 许可证           |
| ---------------------------------------------- | ------------------ |
| 本仓库清单与文档                             | Unlicense        |
| `patheditor-gui`、`patheditor-cli`、`nascli` | MIT              |
| `ugos-cli`                                   | GPL-3.0-or-later |
| `arke`                                       | AGPL-3.0-only    |
| `argus`                                      | AGPL-3.0-or-later |
| `unc`、`ugcli`                               | LicenseRef-Proprietary（专有许可） |
| `aoci-code`                                  | FSL-1.1-MIT      |
| `agency-agents-app`                          | MIT              |
| `termix-cli`                                 | Apache-2.0       |
| `rust-anything`                              | MIT              |
| `rscoop`                                     | MIT              |
| `contextmenumgrplus`                         | GPL-3.0-only     |
| `desktopiconlayout`                          | MIT              |
| `tubatools`、`openspeedy`                    | GPL-3.0-only     |
| `watt-toolkit`                               | GPL-3.0-only     |
| `steam-achievement-manager`                 | Zlib             |
| `sculta`                                     | GPL-3.0-or-later |
| `fanqie-novel-downloader`                    | 未声明           |
| `komari-agent`                               | MIT              |
| `lume`                                       | AGPL-3.0-only    |
| `navicat-premium-lite-cs`                    | Freeware         |
| `tern`                                       | MIT              |
