# Third-Party Notices

AndbnA-runtime（本仓库）只做「把第三方官方二进制原样打包」的搬运，不修改它们。
下列组件版权归各自所有者，按各自许可分发。如与上游条款冲突，以官方渠道与条款为准。

| 组件 | 版本 | 来源 | 许可 |
| --- | --- | --- | --- |
| `codex`、`codex-code-mode-host` | 0.179.0 | [openai/codex](https://github.com/openai/codex)（npm `@openai/codex` linux-arm64 包） | [Apache-2.0](https://github.com/openai/codex/blob/rust-v0.179.0/LICENSE) |
| `agy`（Antigravity CLI） | 1.5.32 / 1.6.3 | Google Antigravity 官方安装包（antigravity.google） | Google 专有（[Google 服务条款](https://policies.google.com/terms) / [Antigravity 条款](https://antigravity.google/terms/)） |
| `glibc` 动态库（libc、libm、libdl、libpthread、librt、libresolv） | 2.39-0ubuntu8.13 | Ubuntu glibc 包 | [LGPL-2.1](https://spdx.org/licenses/LGPL-2.1-only.html) |
| `ca-certificates.crt` | Debian ca-certificates | Mozilla CA 证书 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0.html) |

## 备注

- **codex / codex-code-mode-host**：Apache-2.0，未修改。许可证全文与 NOTICE 见上游仓库（同上链接）。
- **agy**：闭源专有软件。本仓库未获 Google 明确再分发授权；若你所在地区或使用场景不允许，请用 App 从官方渠道
  获取（或自行安装 Antigravity CLI 后再使用）。如收到权利人通知会立即移除。
- **glibc**：LGPL-2.1。动态库以可替换形式分发；对应源码与补丁见 Ubuntu 源码包
  （`glibc 2.39-0ubuntu8.13`，launchpad.net/ubuntu/+source/glibc）。
- **ca-certificates**：Mozilla 公共 CA 证书（MPL-2.0），来自 Debian ca-certificates 包。
- App 内的原生库（PRoot 5.1.107.106，GPL-2.0；libtalloc，LGPL-3.0；libandroid-shmem 等）随
  [AndbnA 主仓库](https://github.com/wjljh/AndbnA-qbot) 的 APK 分发，其许可与源码信息见主仓库
  THIRD-PARTY-NOTICES.md。
