# Repository Guidelines

## 项目概览 / Project Overview

`crate` 是 LHY0125 的 Scoop bucket，基于 `ScoopInstaller/BucketTemplate`。仓库的产品是 `bucket/` 下的 Scoop 清单，不负责编译或构建所分发的应用。每个清单描述上游下载地址、哈希、安装行为和版本更新规则。

本文件只保留仓库级约定和导航；新增、更新、移除应用的完整流程与已知问题见 `.claude/skills/scoop-bucket/`。

## 架构与数据流 / Architecture & Data Flow

1. `scoop bucket add crate ...` 把本仓库注册为 Scoop 独立的 `buckets/crate` 克隆。
2. `scoop install crate/<app>` 读取 `bucket/<app>.json`，选择对应架构，下载并校验产物，再按清单执行解压、创建 shim/快捷方式和持久化目录。
3. `checkver` 读取上游版本信息；定时 Excavator 工作流按 `20 */4 * * *` 运行，读取每个清单的 `autoupdate` 块，并可能提交形如 `<app>: Update to version <version>` 的版本更新。
4. CI 在 Windows 上分别用 Windows PowerShell（`powershell`）和 PowerShell 7（`pwsh`）运行 BucketTemplate 测试套件。

`checkver` 或 `autoupdate` 写错不一定立刻导致安装失败或 CI 变红，却可能让 Excavator 静默停止跟进版本。非常规更新决策要写进清单的 `##` 字段。`unc` 是例外：厂商 API 对 GitHub Actions 出口不可用，必须用仓库自带脚本在本地更新。

## 关键目录 / Key Directories

- `bucket/`：维护中的应用清单，一个应用一个 `<app>.json`。`app-name.json.template` 只是骨架，不是可安装包。
- `.claude/skills/scoop-bucket/`：仓库专用维护流程、踩坑记录和自定义校验/更新脚本。保留这个共享 `.claude/skills` 位置，方便支持的智能体发现。
- `.github/workflows/`：CI、定时 Excavator 更新，以及 issue/PR 处理工作流。
- `docs/`：面向用户的应用使用提示和 NAS CLI 选择说明。
- `bin/`：Scoop BucketTemplate 对 Scoop 自带工具的包装脚本，不要手改。
- `Scoop-Bucket.Tests.ps1`：BucketTemplate 测试入口，只导入 Scoop 的测试套件，没有项目专属测试。
- `scripts/`：模板预留给清单运行时使用的目录；`deprecated/` 存放退休清单。两者都保持跟踪，不要随意删除其中的 `.gitkeep`。
- `README.md`：用户安装说明、应用目录、安装形态、风险提示和许可证表。

## 开发命令 / Development Commands

在仓库根目录用 PowerShell 执行：

```powershell
# 完整校验单个清单：schema、文件规则、checkver、URL、哈希、包内目标、notes
& '.\.claude\skills\scoop-bucket\scripts\verify-manifest.ps1' -ManifestPath '.\bucket\<app>.json'

# 仅本地/离线校验
& '.\.claude\skills\scoop-bucket\scripts\verify-manifest.ps1' -ManifestPath '.\bucket\<app>.json' -SkipNetwork

# 查本地清单的上游版本；必须传文件路径，因为 Scoop 看到的是已注册的桶克隆
$m = (Resolve-Path '.\bucket\<app>.json').Path
& '.\bin\checkver.ps1' -App $m

# 强制重写单个清单的 autoupdate（会就地修改文件，随后立即检查 diff）
& '.\bin\checkver.ps1' -App $m -ForceUpdate

# unc 专用的本地更新脚本
& '.\.claude\skills\scoop-bucket\scripts\update-unc.ps1' -DryRun
& '.\.claude\skills\scoop-bucket\scripts\update-unc.ps1'

# 完整 BucketTemplate 测试套件；需要 Pester >= 5.2.0 和 BuildHelpers >= 2.0.1
& '.\bin\test.ps1'
```

完整 Pester 套件没有单清单选择器，单个清单优先用 `verify-manifest.ps1`。推送前执行 `git pull --ff-only`，因为 Excavator 可能已经提交了远端更新。

## 清单约定与常见模式 / Code Conventions & Common Patterns

- 把清单当作 Scoop JSON 配置，而不是应用源码。遵循邻近文件的四空格缩进和字段顺序；应用 ID 用小写 kebab-case，与 `bucket/<id>.json` 及安装命令一致。
- 每个受支持的架构放在 `architecture` 下，各自带 `url` 和裸小写 SHA-256 `hash`（不带 `sha256:` 前缀）。只声明上游实际提供的架构；版本化 URL 和 `extract_dir` 也要同步写入 `autoupdate`。
- `checkver` 必须与 `homepage` 一致：只有 `homepage` 就是上游 GitHub 仓库时才写 `"github"`，否则显式指定来源。如果上游所有 GitHub release 都是 prerelease，改用 releases 列表端点，不要用 `/releases/latest`。
- `autoupdate.hash` 优先取上游 asset digest 或校验文件；没有稳定校验来源时可省略，让 Scoop 下载后自行计算哈希。
- 用 `##` 记录那些看起来像“写错了”、实际是刻意选择的维护决策。应用行为写进 `notes`，用户可见风险写进 `README.md` / `docs/usage.md`。
- 仅在确有需要时使用 hook：初始化持久化默认文件、解包 Scoop 不直接支持的安装器，或调用上游卸载命令。hook 脚本保持简短并限制在正确路径。
- `notes` 只支持 `$dir`、`$original_dir`、`$persist_dir` 三个替换变量。保存在 `%APPDATA%`、`%LOCALAPPDATA%` 或注册表中的设置，Scoop 不会自动持久化。

## 重要文件 / Important Files

- `bucket/<app>.json`：包的唯一事实来源；`bucket/app-name.json.template` 是起始骨架。
- `.claude/skills/scoop-bucket/SKILL.md`：新增、更新、移除和发布流程，改清单前先读。
- `.claude/skills/scoop-bucket/references/pitfalls.md`：已记录的 Scoop/autoupdate 边界情况，选择 checkver、哈希、解压方式或 hook 时查阅。
- `.claude/skills/scoop-bucket/scripts/verify-manifest.ps1`：单清单的标准校验器。
- `.claude/skills/scoop-bucket/scripts/update-unc.ps1`：Excavator 无法更新的 `unc` 的本地更新器。
- `.github/workflows/ci.yml`、`.github/workflows/excavator.yml`：CI 矩阵与定时清单更新。
- `.editorconfig`、`.gitattributes`：文本编码、缩进和 CRLF 策略。

## 运行时与工具 / Runtime/Tooling Preferences

- 本仓库没有应用源码、构建系统、包管理清单或实际启用的全仓 linter。`.markdownlint.json` 只是配置，`.vscode/settings.json` 引用的 PSScriptAnalyzer 设置文件并不存在。
- 维护脚本使用 PowerShell；CI 测试矩阵是 Windows PowerShell 5.1 与 PowerShell 7（`pwsh`）。单个清单可能声明自己的运行时依赖，例如 `nodejs`、WebView2 或 .NET Framework，按清单和 `docs/usage.md` 处理。
- 不要把 `bin/`、`bin/test.ps1` 或 `Scoop-Bucket.Tests.ps1` 当作本仓库代码修改；它们是随上游 BucketTemplate 升级的模板文件。
- 不要对整个桶运行 `bin/formatjson.ps1`：它会重写全部清单。也不要批量运行 `checkver -ForceUpdate`，原因相同。

## 测试与质量保障 / Testing & QA

- 修改清单后，对该清单运行 `verify-manifest.ps1`，要求 `FAIL 0`。它检查 JSON/schema 与必填字段、仓库文件规则、checkver、URL 可达性、实际下载哈希、压缩包内 `bin`/快捷方式目标，以及已安装应用的 `notes` 路径。步骤 7/8 默认只下载并校验当前主机架构；修改多架构清单时加 `-AllArchitectures`，可用 `-DownloadTimeoutSec` 调整下载超时（默认 300 秒）。默认检查需要 Scoop、网络和 7-Zip（Scoop 自带或 `PATH` 中的 `7z`）。`-SkipNetwork` 只做本地检查，不验证上游状态和产物字节。
- 修改 checkver 后同时验证带 `GH_TOKEN` 与无 token 两种情况；本地建议设置 `GH_TOKEN` 或 `scoop config gh_token`，避免 GitHub API 匿名限流。
- 检查自动更新稳定性：记录清单文件哈希，运行 `bin/checkver.ps1 -App <清单绝对路径> -ForceUpdate`，确认只改动了与版本相关的字段；如果本来就是最新版本，文件应保持不变。
- 完整 CI 是 `bin/test.ps1`，运行整个上游 Pester 套件，需要 Pester >= 5.2.0 和 BuildHelpers >= 2.0.1；没有按清单筛选的 Pester 选择器。
- CI 还会检查 UTF-8 无 BOM、结尾换行、无行尾空格/Tab、无 0 字节文件；CRLF 检查适用于非 YAML 文本文件。PowerShell 字符串字面量必须保持 ASCII 安全：CI 用 Windows PowerShell 5.1 按 runner 的 ANSI 代码页解析脚本，中文注释安全，但非 ASCII 字符串字面量可能被误读成智能引号。不要用添加 BOM 的方式绕过。
- 完整测试工作流在 `windows-latest` 上分别运行 `powershell` 和 `pwsh`；推送后要检查对应 GitHub Actions 运行中的两个 job。
