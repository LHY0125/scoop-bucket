# 应用使用提示

以下按应用排列；[README 的注意事项](../README.md#注意事项) 汇总主要风险，详细说明在各节。

## patheditor-gui

便携 zip 解压即用，不写注册表和卸载项；运行需要 Windows 10+（自带 WebView2），编辑系统 PATH 时需要管理员权限。

## termix-cli

单文件二进制（Node SEA，不需要 Node.js），要求 Termix 2.9 及以上，且服务端已启用对应插件；认证优先读 `TERMIX_URL` / `TERMIX_API_KEY` 等环境变量，配置落在 `%APPDATA%\termix`。

## aoci-code

`aoci` 与 `aoci mcp` 是同一个二进制；MCP 宿主建议指向版本稳定的 shim（`%SCOOP%\shims\aoci.exe`），`aoci init` 写入配置后需重启宿主。

## agency-agents-app

v0.3.3 起 Windows 安装器已代码签名；旧版本首次运行可能触发 SmartScreen。人设会写入它检测到的工具配置目录（如 `~/.claude/agents`），卸载 Scoop 包不会自动删除这些人设文件；人设内容在 [agency-agents](https://github.com/msitarzewski/agency-agents) 仓库。

## rust-anything

上游 Windows 仅发布 x86_64 构建。运行 `rust-anything setup` 会把 MCP 服务端注册给 Claude Code、Codex、Cursor、Gemini CLI 和 OpenCode，并把工作流技能复制给 Claude Code、Codex、Cursor 和 OpenCode（不给 Gemini 安装 skill）。卸载前应先运行 `rust-anything setup --remove`，再 `scoop uninstall rust-anything`；`<file>.rust-anything.bak` 备份会保留。

## rscoop

应用内自带更新器可能覆盖 Scoop 管理的二进制；优先用 `scoop update rscoop` 更新，保证 Scoop 记录的版本与实际一致。

## contextmenumgrplus

单文件 portable 版本，启动时会请求管理员权限；设置和菜单状态保存在 `Data` 目录并由 Scoop 持久化。与作者的 beta 包 `contextmenumgrplus-beta` 互斥，不能并排安装。若系统已有 Context Menu Manager Plus Service，首次启动前可能需要先停止它。Portable 版本自带独立注册表写入保护，退出后仍会保留；安装驱动或其他软件前请先在应用内关闭。后台监控和审批流程仍只由 Installer 版本提供。

## desktopiconlayout

先关闭桌面“自动排列图标”；布局保存在 `persist\desktopiconlayout\DesktopIconLayout.json`，升级不丢。exe 未签名且由 PS2EXE 打包，Defender 可能误报。

## arke

设置保存在 `%APPDATA%\Arke`；用 `scoop update arke` 更新，应用会识别 Scoop 安装并交给 Scoop；卸载时清单会调用内置 `--uninstall` 清理搜索服务。启用实时搜索会安装特权服务，注册文件夹处理器也需要提升权限；需要这些功能时建议使用官方安装版，Scoop 目录可被当前用户写入。

## argus

免安装版不带应用内更新，用 `scoop update argus` 升级；设置与历史在 `%APPDATA%\dev.argus.taskmanager` 与 `%LOCALAPPDATA%\dev.argus.taskmanager\history`。需要特权服务或替换任务管理器时请用官方安装版：Scoop 目录可被当前用户写入，上游对免安装版安装服务有提权风险警告。

## ugcli

Windows 上可完成 `create` / `config` / `check`；官方 `ugcli pack` 需在 Linux 上打包，以保留 Unix 可执行位。文档站 `https://developer.ugnas.com/us/doc/tools/ugcli` 是 SPA，本清单的 checkver 通过其入口 JS bundle 提取版本；手动更新可用 `bin\checkver.ps1 -App <清单绝对路径> -ForceUpdate`。

## unc

包内附带 `skills/unc`；需要时运行 `unc skill setup --source "%SCOOP%\apps\unc\current\skills\unc" --yes`。不要在 Scoop 安装下运行 `unc upgrade` 或 `unc uninstall`：它们会覆盖或删除 Scoop 管理的二进制。清单提供 x64 / ARM64；该包不走 Excavator，使用 `.claude/skills/scoop-bucket/scripts/update-unc.ps1` 本地更新，脚本会同时下载并校验两个架构。

## lume

官方只发布 Inno Setup 安装包，清单用 `innosetup` 解包为便携应用，不执行安装器脚本。运行前需要 Microsoft Edge WebView2 Runtime；系统没有时可用 `scoop install extras/webview2`（清单中为 `suggest`）。`Data` 和 `Wallpapers` 通过 Scoop `persist` 保留。便携模式不注册 Windows 通知身份 MSIX，通知可能回退为普通桌面通知。应用登录或启用开机启动后可能在 HKCU/计划任务中创建用户级条目；`pre_uninstall` 只删除指向当前 Scoop 安装路径的条目。

LumeShell 的界面完整性校验会拒绝运行路径中任何 reparse point/目录联接；Scoop 的 `apps\lume\current` 是指向版本目录的 junction，从它启动会被误判为 `account.js` 损坏（`0x80070017`）。清单的 `post_install` 会把 `Scoop Apps\Lume.lnk` 重写到 `apps\lume\<version>\LumeShell.exe`，升级时自动更新。请从开始菜单快捷方式启动，不要直接运行 `apps\lume\current\LumeShell.exe`。

## navicat-premium-lite-cs

这是 Navicat Premium Lite 的简体中文构建（下载文件名使用 `_cs_`），不要换成英文 `_en_` 安装器。连接和设置保存在 `HKCU\Software\PremiumSoft`，配置文件和日志默认在 `Documents\Navicat`，Scoop 的 `persist` 无法保存它们；卸载前请用 `File -> Export Connections` 导出 `.ncx` 备份。Premium Lite 的产品页和下载页没有独立版本号或发布说明，均指向共享的 Navicat Premium 发布说明页，因此 `checkver` 继续读取该共享页面；下载地址是不带版本号的 Lite 安装器，升级时需核实 Lite 版本并留意哈希漂移。

## openspeedy

使用变速功能可能触发部分联网游戏的反作弊机制并导致封禁；不要在竞争性联网游戏中使用。

## watt-toolkit

上游将应用数据保存在 `%LOCALAPPDATA%\Steam++`；卸载 Scoop 包不会删除该用户数据。应用支持本地令牌与账号管理，请只使用可信的上游发布包。

使用 Native AOT 发布包；内置默认插件可以禁用，但不能移除。

## steam-achievement-manager

运行前需启动 Steam 客户端、登录账号并保持网络连接；清单提供主程序 `SAM.Game.exe` 与游戏选择器 `SAM.Picker.exe` 两个入口。

## sculta

清单安装上游官方 npm/WASM 包，依赖 Node.js 18+（由 `nodejs` 依赖提供）；`sculta` 可运行 `spec`、`eval`、`render`、`draw` 等命令，`sculta-mcp` 启动 stdio MCP 服务端。上游 GitHub Release 暂无 Windows 原生二进制。

## fanqie-novel-downloader

上游未声明软件许可证，公开构建工作流从私有仓库检出应用源码；便携版会自行原位更新，建议用 `scoop update fanqie-novel-downloader` 保持版本记录一致。清单提供 Windows x64 / ARM64 单文件便携版，均未做 Authenticode 签名。下载内容请遵守版权与平台规则，避免高频请求。

## komari-agent

单文件探针，`persist` 声明 `config.json`。全新安装/重装时，`pre_install` 在 `$persist_dir\config.json` 不存在的情况下向 `$dir\config.json` 写入合法模板（`endpoint`、`token` 为空，`disable_auto_update: true`，`memory_include_cache` 和 `enable_gpu` 为 `true`），随后 Scoop 将其移入 persist 并建立硬链接。安装后编辑 `persist\komari-agent\config.json` 填入 `endpoint` 和 `token`，再注册/启动服务；如果服务已运行，修改配置后执行 `Restart-Service komari-agent`。旧版本可能遗留名为 `config.json` 的目录，`pre_install` 会发出警告且不会自动删除，需手动清理。

Windows 服务由 nssm 外部托管：Scoop 虽有运行进程检测，但对 LocalSystem 服务不可靠，升级前必须先 `Stop-Service komari-agent`，再 `scoop update komari-agent`，完成后 `Start-Service komari-agent`。卸载前先 `Stop-Service komari-agent`，再用 `nssm remove komari-agent confirm` 注销服务。`pre_uninstall` 只检查并警告，不会自动停止或删除服务，也不会阻止卸载；若忽略警告继续卸载，运行中的服务可能导致卸载中途失败，已停止但未注销的服务会残留并指向已删除的程序。模板默认禁用 agent 内置自更新，统一用 Scoop 更新。

## tubatools

便携 zip（x64 / ARM64），启动时通常请求管理员权限。配置默认位于 `%LOCALAPPDATA%\TubaWinUi3`，也可通过应用内的 `.config_location` 设置改用便携目录；内置第三方工具可能被 Defender 误报。上游另维护 `luolangaga/scoop-tubatools`，包名是单数 `tubatool`，与本桶 `tubatools` 不是同一个包，避免同时安装造成快捷方式或数据混淆。

## tern

Stencil 的 Tern 目前处于封闭内测；清单使用官方免安装 zip（x64 / ARM64，包内为 `tern/`，含已签名的 `tern.exe`、`tern.com`、`conpty.dll` 和 `OpenConsole.exe`），不执行 Inno Setup 安装器。安装后终端命令 `tern` 由 `tern.com` shim 提供，开始菜单快捷方式启动 `tern.exe`。

应用设置与插件位于 `%APPDATA%\Tern`，状态与日志位于 `%LOCALAPPDATA%\Tern`，不受 Scoop `persist` 管理；可在 Settings › General › System 中启用或关闭 Windows Explorer 集成。Tern 默认每小时检查并安装更新（Settings › General › Update automatically），请关闭内置更新并用 `scoop update tern`，避免应用内更新绕过 Scoop 修改版本目录。

当前清单固定为 `0.9.60` 构建 `20261217-102127-ce4a63c`。构建页需要受邀的 Stencil 账号，公开 API 对未登录请求返回 `latest: null`，且下载地址包含构建 ID，无法从版本号推导，因此清单没有 `autoupdate`，`checkver` 在公开 latest 为空时回退到当前清单版本。后续更新需从 `https://build.stencil.so/tern` 获取 x64 / ARM64 便携 zip 新链接，替换清单中的版本、URL 与 SHA-256 后运行校验。
