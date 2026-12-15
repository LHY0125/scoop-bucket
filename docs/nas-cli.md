# 绿联 NAS：命令行工具怎么选

`nascli`、`ugos-cli`、`unc` 是 NAS 管理与访问工具，`ugcli` 是应用开发工具，按用途选择：

- `nascli` —— 自研，走 OpenCLI 访问令牌接口，覆盖文件、Docker、下载、存储、应用等。
- `ugos-cli` —— 第三方，同时提供 CLI、MCP 服务端与 Rust 客户端库。
- `unc` —— 绿联官方，功能收敛在文件、Docker、下载、存储、应用检索与控制面板。
- `ugcli` —— 绿联官方应用开发 CLI，用于创建、校验与打包 UGOS Pro 应用；不管理 NAS 本身，官方打包需在 Linux 上执行。

安装命令见 [README 的快速开始](../README.md#快速开始)。
