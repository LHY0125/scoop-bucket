---
name: scoop-bucket
description: 维护 LHY0125 个人 Scoop bucket（lhy 桶）清单的规范流程，覆盖新增应用、人工更新版本、移除应用三类操作，含 manifest 撰写要点、checkver/autoupdate 模式选择、哈希三方交叉校验与 CI 规则复现。Use when 用户要求添加应用/新包到 scoop bucket、更新 bucket 中某应用版本、从 bucket 移除应用、编写或修改 scoop manifest，或提到 lhy bucket、scoop-bucket 仓库、checkver、autoupdate、bucket 清单、scoop manifest。
---
# Scoop Bucket 清单维护


| 项       | 值                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| 仓库     | `D:\Code\doing_exercises\programs\scoop-bucket`（桶名 `lhy`，分支 `master`，清单在 `bucket/*.json`） |
| 校验脚本 | `scripts/verify-manifest.ps1`（本 skill 自带）                                                       |
| CI       | `.github/workflows/ci.yml` → `bin/test.ps1`（Pester，powershell + pwsh 双矩阵）                     |
| 自动更新 | `.github/workflows/excavator.yml`，每 4 小时自动跟进新版本                                           |
| 用户文档 | README + `docs/nas-cli.md`、`docs/usage.md`；高风险警告留在 README 的“注意事项”                    |

## 四条铁律

1. **删文件先取得书面同意** —— 用户全局规则。移除应用属于删文件，动手前必须获准。
2. **提交前必跑校验脚本** —— 它一次覆盖 CI 全部检查，不要靠肉眼。
3. **哈希优先三方交叉校验** —— 本地实测 / 上游 `SHA256SUMS` / GitHub API asset `digest`；上游没有校验文件时，用 GitHub digest + 本地实测，并在 `##` 记录。
4. **别对整个 `bucket/` 目录跑会重写文件的工具** —— `formatjson` 与 `checkver -ForceUpdate` 都是就地重写。

写清单前先扫一遍 [references/pitfalls.md](references/pitfalls.md)，那里是历次踩坑沉淀。

## 流程 A：新增应用

- [ ]  A0 先找现成方案（GitHub 桶/清单、`scoop search`、上游文档）
- [ ]  A1 调研上游（描述 / 许可证 / release 与 asset 列表）
- [ ]  A2 实际下载，确认可执行文件在包内的准确名字与层级
- [ ]  A3 写清单
- [ ]  A4 跑校验脚本，必须 FAIL 0
- [ ]  A5 同步 README/docs、提交推送、确认 CI 绿

### A0 先找现成方案

- 先搜 GitHub 是否已有 Scoop 清单或桶：`gh search code '<owner>/<repo> filename:*.json'`、`gh search code '<app> scoop filename:*.json'`；也可以直接看上游 README 是否链接了自己的 bucket。
- 找到的清单只能当**参考**：URL、哈希、`bin`、`pre_uninstall` 仍要按当前 release 实测，不能照抄旧版本。
- `scoop search <app>`，并检查 `extras` 等桶是否有同名包；重名或互斥关系写进 README 的“注意事项”。
- 没有现成清单时，按本 skill 的约定新建。上游只有安装器、或安装会写服务/驱动/管理员目录时，先评估是否适合 Scoop；不要为了“能装上”发明复杂的自定义安装脚本。

### A1 调研上游

```powershell
gh api repos/<owner>/<repo> --jq '{description, license: .license.spdx_id, homepage}'
gh api repos/<owner>/<repo>/releases --jq '.[0:5][] | {tag_name, prerelease}'
gh api repos/<owner>/<repo>/releases/latest --jq '.tag_name'
gh api repos/<owner>/<repo>/releases/tags/<tag> --jq '.assets[] | {name, size, digest}'
```

- `/releases/latest` **返回 404 ⇒ 上游全是 prerelease** ⇒ `checkver` 必须改用列表端点取 `$[0].tag_name`。
- `license.spdx_id` 为 `NOASSERTION` 时，读仓库 `LICENSE` 正文首行取 SPDX 标识符（如 `FSL-1.1-MIT`）。
- 看 release assets 的种类：portable exe/zip、setup、`.sha256`/`SHA256SUMS`、更新清单；优先 portable 单文件或 zip。
- 读上游安装/更新文档：免安装版是否缺功能、是否自更新、是否安装特权服务、数据目录在哪里。这些决定 `notes`、README 和 `pre_uninstall`。

### A2 确认产物结构

**不要凭 asset 名字猜。** 必须下载，确认 `bin`/`shortcuts` 指向的文件真的存在。

```powershell
$t = "$env:TEMP\probe"; New-Item -ItemType Directory $t -Force | Out-Null
gh release download <tag> --repo <owner>/<repo> --pattern '<asset>' --dir $t
Expand-Archive "$t\<asset>" "$t\x"
Get-ChildItem "$t\x"
& "$t\x\<exe>" --version        # CLI 程序；GUI 不要强行启动
```

- 两种架构都下载（上游提供时）；GUI 程序用 7-Zip 列表、文件版本资源或文档确认，不要为了 `--version` 弹窗。
- 文件名带版本号时，用 `#/app.exe` 在 URL 里重命名；`bin`/`shortcuts` 写重命名后的名字。
- 只有安装器时，按 pitfalls 3.5 评估 `pre_install` 解包；需要管理员、服务、驱动或无法稳定解包的，直接判定不适合，不要硬塞。

### A3 写清单

参考 `bucket/` 下同类清单，或 `bucket/app-name.json.template`。字段速查见 pitfalls 第二节。

- `checkver`：
  - 简单场景：homepage 是 GitHub 仓库时可写 `"checkver": "github"`；homepage 是官网时写显式对象 `"checkver": { "github": "https://github.com/<owner>/<repo>" }`，否则校验第 5 项会报 homepage 不是 GitHub URL。
  - 需要自定义 `regex` 或 prerelease 列表时，把 `github` 值固定为 API URL（latest 用 `https://api.github.com/repos/<owner>/<repo>/releases/latest`；全部 prerelease 用 `https://api.github.com/repos/<owner>/<repo>/releases` + `jsonpath: "$[0].tag_name"`）。这样有 `GH_TOKEN` 时自动带 token，无 token 时仍请求 API；不要只写 `github.com` 仓库地址，否则无 token 的 HTML 回退可能被自定义正则误匹配页面数字。
  - 哈希源优先 `SHA256SUMS`/`.sha256`；没有校验文件时可省略 `autoupdate.hash`，由 Scoop 下载后计算 SHA256；直链且没有 API 时，可抓官方文档页做 `checkver`，并在 `##` 写清原因。
- 免安装版仍可能自更新或安装特权服务：把限制写进 `notes`/README/docs；需要清理服务时用 `pre_uninstall`，参考 `bucket/arke.json`、`bucket/argus.json`，并用 `if ($cmd -eq 'uninstall') { ... }` 保护，避免 `scoop update` 触发卸载提示或动作。
- `pre_uninstall` 优先用上游文档给出的命令；不要凭空写复杂清理脚本。`warn`/`error` 只打印不终止；需要阻止安装/卸载时用 `abort`（如 `contextmenumgrplus` 的 beta 冲突检查），仅警告时在 `notes`/README/docs 写清忽略后果（如 `komari-agent` 服务残留）。

### A4 校验

```powershell
Set-Location 'D:\Code\doing_exercises\programs\scoop-bucket'
& '.\.claude\skills\scoop-bucket\scripts\verify-manifest.ps1' -ManifestPath '.\bucket\<app>.json'
# 修改了任意架构字段时，遍历清单声明的全部架构
& '.\.claude\skills\scoop-bucket\scripts\verify-manifest.ps1' -ManifestPath '.\bucket\<app>.json' -AllArchitectures
```

覆盖 9 项：schema、必填字段、文件级规则、checkver、URL 可达性、哈希实测、包内 `bin` 目标、`notes` 路径。步骤 7/8 默认只下载并校验当前主机架构；`-AllArchitectures` 会遍历所有架构（大包如 `tubatools` 较慢）。下载默认超时 300 秒，可用 `-DownloadTimeoutSec <秒>` 调整；离线自检加 `-SkipNetwork`。

- checkver 走 GitHub API 时，本地建议设置 `GH_TOKEN` 或 `scoop config gh_token` 避免匿名限流；迁移/修改 `checkver` 后同时验证带 token 与无 token 两种情况。

- 再做一次自动更新稳定性检查：

```powershell
$m = (Resolve-Path '.\bucket\<app>.json').Path
$before = (Get-FileHash $m -Algorithm SHA256).Hash
& .\bin\checkver.ps1 -App $m -ForceUpdate
$after = (Get-FileHash $m -Algorithm SHA256).Hash
"changed: $($before -ne $after)"       # False = 稳定
```

- 正常 diff 只动 `version`/`url`/`hash`。若 `pre_uninstall` 从单元素数组变成字符串，这是 Scoop 的序列化行为，语义相同，不要反复改回。
- 大文件下载超时/中断时不要直接判 PASS：用 GitHub asset `digest` + 上游 `SHA256SUMS` + 实际下载三方核对，网络恢复后再跑。

### A5 同步 README/docs、提交、CI

- README：更新第三方工具表、安装形态表、`docs/usage.md` 的使用提示、License 表；高风险警告留在 README 的“注意事项”，详细说明放 docs。
- 只提交本任务的清单与文档：OMP 用 eval `commit` 的选择性提交，其他 agent 用 `git add <仅本任务文件>`；不要 `git add -A`，不要把工作区里别人的表格对齐/格式化改动混进来。
- 提交前 `git pull --ff-only`（Excavator 每 4 小时自动提交）；push 后用 `gh run watch` 确认 pwsh + powershell 双矩阵。

## 流程 B：更新已有应用版本

**通常不需人工介入** —— `autoupdate` 块让 excavator 自动跟版本。先确认：

```powershell
Set-Location 'D:\Code\doing_exercises\programs\scoop-bucket'
git pull --ff-only
gh run list --repo LHY0125/scoop-bucket --limit 5      # 看 Excavator 是否已跟到新版本
```

仅在下列情况人工介入：上游改了 asset 命名、换了下载源、或需调整 `checkver` 策略。

```powershell
# 只针对目标清单强制跑 autoupdate（会就地重写该文件）
& .\bin\checkver.ps1 -App (Resolve-Path '.\bucket\<app>.json').Path -ForceUpdate
```

随后照 A4 校验、A5 提交。**核对 diff 只动了 `version`/`url`/`hash`**，出现其他字段变化要查原因。哈希失败先走流程 D。

### 特例：`unc`（UGOS 官方 CLI）

`unc` 没有 GitHub release，`checkver` 指向 `api.ugnas.com`；该 API 对 GitHub Actions 出口返回 404（本地 200），Excavator 因此无法跟进。用脚本在本地更新：

```powershell
Set-Location 'D:\Code\doing_exercises\programs\Scoop-Bucket'
# 只看是否有更新，不写文件
& '.\.claude\skills\scoop-bucket\scripts\update-unc.ps1' -DryRun
# 有更新时写入，并自动跑 verify-manifest
& '.\.claude\skills\scoop-bucket\scripts\update-unc.ps1'
```

脚本流程：查 latest → 同时下载 amd64/arm64 两个 Windows zip → 与同目录 `checksums.txt` 分别交叉校验 → 确认各自包内 `unc.exe` → 改写两个架构的 `version`/`url`/`hash`/`extract_dir` → 跑校验（失败则还原清单）。

`-Force` 对当前版本重新校验并重写；`-SkipVerify` 跳过最后的校验。

## 流程 C：移除应用

1. **先向用户列明要删哪些文件并取得明确同意** —— 全局规则硬性要求，不得跳过。
2. 获准后 `git rm bucket/<app>.json`。
3. 评估是否移入 `deprecated/`（该目录已存在，用于保留历史清单）。
4. 照 A5 提交推送。

## 流程 D：哈希校验失败

1. **不要先假定下载损坏**。记录 `Expected` 与 `Actual`，保留用户下载的实际哈希。
2. 查当前 release 的 asset 元数据：

```powershell
gh api repos/<owner>/<repo>/releases/tags/v<version> --jq '.assets[] | select(.name=="<asset>") | {name, size, digest, created_at, updated_at}'
```

3. 若 `digest`（去掉 `sha256:` 前缀）等于 `Actual`，且 `updated_at` 晚于 Excavator 提交时间，说明上游在**同版本上重传了资源**——这是最常见原因，不是下载损坏。
4. 修法：对该清单跑 `checkver -ForceUpdate` 重新取哈希，确认 diff 只改 `hash`；照 A4 校验；提交 `fix(<app>): update <version> hashes ...`。
5. 用户要求记录时：创建 issue，写清 `Expected`/`Actual`、asset 时间线、修复提交与 CI，然后关闭。
6. 只有 `digest` 也不等于 `Actual` 时，才考虑缓存/下载损坏：`scoop cache rm <app>` 后重试。
