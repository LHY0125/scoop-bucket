# LHY0125 Scoop Bucket

个人 [Scoop](https://scoop.sh) bucket（桶名 `lhy`）：收录自有项目，以及少量日常使用的第三方工具。

## 快速开始

```powershell
scoop bucket add lhy https://github.com/LHY0125/scoop-bucket
scoop install lhy/<app>    # <app> 取下方清单中的名字
```

## 应用清单

### 自有项目

| App | 说明 |
| --- | --- |
| `patheditor-gui` | Windows PATH 与环境变量图形编辑器 |
| `patheditor-cli` | Windows PATH 命令行编辑器；命令为 `patheditor`，并提供 `path` 别名 |
| `nascli` | 绿联 NAS OpenCLI 客户端，走 UGOS Pro 的访问令牌接口 |

### 第三方工具

| App | 上游 | 说明 |
| --- | --- | --- |
| `ugos-cli` | [metaneutrons/ugos-cli](https://github.com/metaneutrons/ugos-cli) | 绿联 NAS 管理 CLI、MCP 服务端与 Rust 客户端库 |
| `unc` | [UGOS Pro 开发者门户](https://developer.ugnas.com/) | 绿联官方 CLI：文件、Docker、存储、应用检索与控制面板 |
| `ugcli` | [UGOS Pro 开发者门户](https://developer.ugnas.com/doc/tools/ugcli) | 绿联官方 UGOS Pro 应用开发 CLI：创建、校验与打包应用 |
| `aoci-code` | [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code) | 本地代码库与数据库模式的版本化索引，提供 `aoci` CLI 与 stdio MCP 服务端 |
| `agency-agents-app` | [应用本体](https://github.com/msitarzewski/agency-agents-app) / [官网](https://agencyagents.app) | 浏览、安装与跟踪 agency-agents 人设的桌面应用 |
| `termix-cli` | [Termix-SSH/CLI](https://github.com/Termix-SSH/CLI) | Termix 服务端命令行客户端：SSH 终端、远程执行、SFTP、隧道、Docker |
| `rust-anything` | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 把应用逐块改写成 Rust，并用原实现的行为记录校验每一步 |
| `rscoop` | [AmarBego/Rscoop](https://github.com/AmarBego/Rscoop) | Scoop 包管理器图形界面：搜索、安装、更新、清理 |
| `contextmenumgrplus` | [PLFJY/ContextMenuMgr](https://github.com/PLFJY/ContextMenuMgr) | Windows 右键菜单管理，拦截第三方应用塞入的条目 |
| `desktopiconlayout` | [zhangyoucaimy/Windows-DesktopIconLayout](https://github.com/zhangyoucaimy/Windows-DesktopIconLayout) | 保存与还原 Windows 桌面图标位置 |
| `arke` | [Koimsurai/Arke](https://github.com/Koimsurai/Arke) | Rust/GPUI 文件资源管理器，强调不卡顿（x64 / ARM64） |
| `argus` | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | 现代 Windows 任务管理器（Rust/GPUI，x64 / ARM64） |
| `tubatools` | [luolangaga/tubatools](https://github.com/luolangaga/tubatools) | 图吧工具箱 CE（TubaWinUI3，x64 / ARM64） |
| `openspeedy` | [game1024/OpenSpeedy](https://github.com/game1024/OpenSpeedy) | 开源游戏变速工具（x64）；联网游戏使用可能触发反作弊封禁 |
| `watt-toolkit` | [BeyondDimension/SteamTools](https://github.com/BeyondDimension/SteamTools) | Watt Toolkit（原 Steam++），Steam 与游戏多功能工具箱（Windows x64） |
| `fanqie-novel-downloader` | [POf-L/Fanqie-novel-Downloader](https://github.com/POf-L/Fanqie-novel-Downloader) | 番茄小说搜索、下载与离线阅读客户端（Windows x64） |

## 绿联 NAS：命令行工具怎么选

`nascli`、`ugos-cli`、`unc` 是 NAS 管理与访问工具，`ugcli` 是应用开发工具，按用途选择：

- `nascli` —— 自研，走 OpenCLI 访问令牌接口，覆盖文件、Docker、下载、存储、应用等。
- `ugos-cli` —— 第三方，同时提供 CLI、MCP 服务端与 Rust 客户端库。
- `unc` —— 绿联官方，功能收敛在文件、Docker、存储、应用检索与控制面板。
- `ugcli` —— 绿联官方应用开发 CLI，用于创建、校验与打包 UGOS Pro 应用；不管理 NAS 本身，官方打包需在 Linux 上执行。

## 安装形态

| App | 形态 |
| --- | --- |
| `patheditor-gui` | portable zip，解压即用，不写注册表、不注册卸载项 |
| `patheditor-cli`、`nascli`、`termix-cli` | 单文件可执行 |
| `ugos-cli` | zip，解压后为 `ugos-cli.exe` 与 `ugos-mcp.exe` |
| `unc` | zip，包内带版本目录 |
| `ugcli` | 单文件可执行（x64 / ARM64） |
| `aoci-code` | zip，内含 `aoci.exe` |
| `agency-agents-app` | 上游只发 NSIS 安装器；清单用 `pre_install` 调 7-Zip 解包为免安装形态，需要 Microsoft Edge WebView2 运行时（当前 Windows 10/11 已预装） |
| `rust-anything` | zip，包内含版本目录、README 与 CHANGELOG |
| `rscoop` | 单文件可执行（Tauri，需要 Microsoft Edge WebView2 运行时；当前 Windows 10/11 已预装） |
| `contextmenumgrplus` | self-contained portable zip（x64 / x86 / arm64）；部分操作会安装或修复 Windows 服务 |
| `desktopiconlayout` | 单文件可执行（PS2EXE 打包的 .NET WinForms，无需额外运行时） |
| `arke` | 单文件可执行（x64 / ARM64） |
| `argus` | 单文件可执行（x64 / ARM64，免安装版） |
| `openspeedy` | signed portable zip（x64） |
| `watt-toolkit` | x64 Native AOT 便携 7z 压缩包 |
| `fanqie-novel-downloader` | Windows x64 单文件便携版（未签名） |

## 使用提示

- `termix-cli`：单文件二进制（Node SEA，不需要 Node.js），要求 Termix 2.9 及以上，且服务端已启用对应插件；认证优先读 `TERMIX_URL` / `TERMIX_API_KEY` 等环境变量，配置落在 `%APPDATA%\termix`。
- `aoci-code`：`aoci` 与 `aoci mcp` 是同一个二进制；MCP 宿主建议指向版本稳定的 shim（`%SCOOP%\shims\aoci.exe`），`aoci init` 写入配置后需重启宿主。
- `agency-agents-app`：安装器尚未代码签名，首次运行可能触发 SmartScreen；人设会写入它检测到的工具配置目录（如 `~/.claude/agents`），人设内容在 [agency-agents](https://github.com/msitarzewski/agency-agents) 仓库。
- `rust-anything`：上游 Windows 仅发布 x86_64 构建；安装后运行 `rust-anything setup` 才会把 MCP 服务端与工作流技能注册给 Claude Code、Codex、Cursor、Gemini CLI、OpenCode（`setup --remove` 可撤销，改动前生成 `<file>.rust-anything.bak`）。
- `rscoop`：应用内自带更新器可能覆盖 Scoop 管理的二进制；优先用 `scoop update rscoop` 更新，保证 Scoop 记录的版本与实际一致。
- `contextmenumgrplus`：与作者的 beta 包 `contextmenumgrplus-beta` 互斥，不能并排安装；`Data` 目录走 Scoop 持久化。
- `desktopiconlayout`：先关闭桌面“自动排列图标”；布局保存在 `persist\desktopiconlayout\DesktopIconLayout.json`，升级不丢。exe 未签名且由 PS2EXE 打包，Defender 可能误报。
- `arke`：设置保存在 `%APPDATA%\Arke`；用 `scoop update arke` 更新，应用会识别 Scoop 安装并交给 Scoop；卸载时清单会调用内置 `--uninstall` 清理搜索服务。
- `argus`：免安装版不带应用内更新，用 `scoop update argus` 升级；设置与历史在 `%APPDATA%\dev.argus.taskmanager` 与 `%LOCALAPPDATA%\dev.argus.taskmanager`。需要特权服务或替换任务管理器时请用官方安装版：Scoop 目录可被当前用户写入，上游对免安装版安装服务有提权风险警告。
- `ugcli`：Windows 上可完成 `create` / `config` / `check`；官方 `ugcli pack` 需在 Linux 上打包，以保留 Unix 可执行位。
- `openspeedy`：使用变速功能可能触发部分联网游戏的反作弊机制并导致封禁；不要在竞争性联网游戏中使用。
- `watt-toolkit`：上游将应用数据保存在 `%LOCALAPPDATA%\Steam++`；卸载 Scoop 包不会删除该用户数据。应用支持本地令牌与账号管理，请只使用可信的上游发布包。
- `watt-toolkit` 使用 Native AOT 发布包；内置默认插件可以禁用，但不能移除。
- `fanqie-novel-downloader`：上游未声明软件许可证，公开构建工作流从私有仓库检出应用源码；便携版会自行原位更新，建议用 `scoop update fanqie-novel-downloader` 保持版本记录一致。Windows 程序未做 Authenticode 签名。下载内容请遵守版权与平台规则，避免高频请求。

## 注意事项

- `extras` bucket 中另有一个无关项目占用了 `patheditor` 这个名字，请勿安装 `extras/patheditor`。
- `ContextMenuMgr` 这个名字在 `anderlli0053/DEV-tools` 等桶里指另一个 Freeware 工具（tomato-extra）；本桶的 `contextmenumgrplus` 才是 PLFJY 的 Context Menu Manager Plus。

## 相关链接

- [PathEditor](https://github.com/LHY0125/PathEditor)（`patheditor-*` 上游）
- [ugreen-nas-cli](https://github.com/LHY0125/ugreen-nas-cli)（`nascli` 上游）
- [Bucket Issues](https://github.com/LHY0125/scoop-bucket/issues)

## 维护

清单编写、校验与发布流程见 [AGENTS.md](AGENTS.md) 与 [.claude/skills/scoop-bucket/SKILL.md](.claude/skills/scoop-bucket/SKILL.md)。

## License

本仓库的清单与文档以 MIT 授权。各软件遵循自身许可证：

| 项目 | 许可证 |
| --- | --- |
| 本仓库清单与文档 | MIT |
| `patheditor-gui`、`patheditor-cli`、`nascli` | MIT |
| `ugos-cli` | GPL-3.0-or-later |
| `arke`、`argus` | AGPL-3.0-only |
| `unc`、`ugcli` | 专有许可 |
| `aoci-code` | FSL-1.1-MIT |
| `agency-agents-app` | MIT |
| `termix-cli` | Apache-2.0 |
| `rust-anything` | MIT |
| `rscoop` | MIT |
| `contextmenumgrplus` | GPL-3.0-only |
| `desktopiconlayout` | MIT |
| `tubatools`、`openspeedy` | GPL-3.0 |
| `watt-toolkit` | GPL-3.0-only |
| `fanqie-novel-downloader` | 未声明 |
