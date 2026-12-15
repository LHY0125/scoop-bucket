# 应用使用提示

以下按应用排列；高风险警告同时保留在 [README 的注意事项](../README.md#注意事项)。

## termix-cli

单文件二进制（Node SEA，不需要 Node.js），要求 Termix 2.9 及以上，且服务端已启用对应插件；认证优先读 `TERMIX_URL` / `TERMIX_API_KEY` 等环境变量，配置落在 `%APPDATA%\termix`。

## aoci-code

`aoci` 与 `aoci mcp` 是同一个二进制；MCP 宿主建议指向版本稳定的 shim（`%SCOOP%\shims\aoci.exe`），`aoci init` 写入配置后需重启宿主。

## agency-agents-app

安装器尚未代码签名，首次运行可能触发 SmartScreen；人设会写入它检测到的工具配置目录（如 `~/.claude/agents`），人设内容在 [agency-agents](https://github.com/msitarzewski/agency-agents) 仓库。

## rust-anything

上游 Windows 仅发布 x86_64 构建；安装后运行 `rust-anything setup` 才会把 MCP 服务端与工作流技能注册给 Claude Code、Codex、Cursor、Gemini CLI、OpenCode（`setup --remove` 可撤销，改动前生成 `<file>.rust-anything.bak`）。

## rscoop

应用内自带更新器可能覆盖 Scoop 管理的二进制；优先用 `scoop update rscoop` 更新，保证 Scoop 记录的版本与实际一致。

## contextmenumgrplus

与作者的 beta 包 `contextmenumgrplus-beta` 互斥，不能并排安装；`Data` 目录走 Scoop 持久化。

## desktopiconlayout

先关闭桌面“自动排列图标”；布局保存在 `persist\desktopiconlayout\DesktopIconLayout.json`，升级不丢。exe 未签名且由 PS2EXE 打包，Defender 可能误报。

## arke

设置保存在 `%APPDATA%\Arke`；用 `scoop update arke` 更新，应用会识别 Scoop 安装并交给 Scoop；卸载时清单会调用内置 `--uninstall` 清理搜索服务。

## argus

免安装版不带应用内更新，用 `scoop update argus` 升级；设置与历史在 `%APPDATA%\dev.argus.taskmanager` 与 `%LOCALAPPDATA%\dev.argus.taskmanager`。需要特权服务或替换任务管理器时请用官方安装版：Scoop 目录可被当前用户写入，上游对免安装版安装服务有提权风险警告。

## ugcli

Windows 上可完成 `create` / `config` / `check`；官方 `ugcli pack` 需在 Linux 上打包，以保留 Unix 可执行位。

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

上游未声明软件许可证，公开构建工作流从私有仓库检出应用源码；便携版会自行原位更新，建议用 `scoop update fanqie-novel-downloader` 保持版本记录一致。Windows 程序未做 Authenticode 签名。下载内容请遵守版权与平台规则，避免高频请求。

## komari-agent

单文件探针，配置持久化在 `persist\komari-agent\config.json`（经 `--config` 传入），包含 `endpoint`、`token` 等字段；配置中设置 `disable_auto_update: true` 禁用 agent 内置自更新，统一用 Scoop 更新。Windows 服务由 nssm 外部托管：标准升级流程为 `Stop-Service komari-agent` → `scoop update komari-agent` → `Start-Service komari-agent`（服务运行时 `scoop update` 会自动跳过）；卸载前先用 `nssm remove komari-agent confirm` 注销服务。
