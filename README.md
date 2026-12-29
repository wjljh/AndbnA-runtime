# AndbnA-runtime

为 [AndbnA qbot](https://github.com/wjljh/AndbnA-qbot) 的「模型拓展」提供的最小 Linux 运行环境分发包
（proot；把 Codex 与 Antigravity CLI 跑在手机本地）。

## 用法

App「设置 → 模型拓展 → 安装运行环境」会自动读取本仓库 latest release 的 `manifest.json` 并下载对应组件。
手动使用：

- `manifest.json`：组件清单（id / version / size / sha256 / requires / url）
- `base.tar.gz`：CA 证书、`etc/resolv.conf`、`etc/hosts` 等基础文件
- `glibc.tar.gz`：aarch64 glibc 动态库（agy 需要）
- `codex.tar.gz`：Codex CLI 0.179.0 + `codex-code-mode-host`
- `agy.tar.gz`：Antigravity CLI 1.6.3

要求：Android arm64-v8a、proot（App 自带）。**不含任何账号 / 登录凭据。**

## 第三方组件与许可

本仓库只打包第三方官方发布的二进制（未修改），版权归各自所有：

| 组件 | 来源 | 许可 |
| --- | --- | --- |
| `codex` / `codex-code-mode-host` | OpenAI Codex CLI 0.179.0（npm `@openai/codex` linux-arm64） | Apache-2.0 |
| `agy` | Google Antigravity CLI 1.6.3（官方安装包） | Google 专有（以官方条款为准） |
| `glibc` 动态库 | Debian glibc | LGPL-2.1 |
| `ca-certificates.crt` | Mozilla CA 证书 | MPL-2.0 |

本仓库自己的文件（`manifest.json`、README 等）采用 MIT 许可（见 LICENSE）。
若第三方条款不允许再分发，请从官方渠道获取对应组件。

## 更新日志

- `env-2026.12.27.2`：`codex` 加入 `codex-code-mode-host`（修复 codex 联网搜索）；`agy` 1.5.32 → 1.6.3
- `env-2026.12.27.1`：首个版本（codex 0.179.0、agy 1.5.32）
