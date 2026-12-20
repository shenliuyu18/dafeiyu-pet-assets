# 大肥鱼桌宠 · 形象包素材

[大肥鱼桌宠](https://github.com/shenliuyu18/dafeiyu-pet) 的按需下载形象包仓库：应用内「形象商店」的目录与素材包都在这里，素材放在 Release 资产里，避免 100MB+ 的动画包占用源码仓库。

<p>
  <img src="https://img.shields.io/github/v/release/shenliuyu18/dafeiyu-pet-assets" alt="最新素材版本">
  <img src="https://img.shields.io/badge/packs-9-blue" alt="9 个形象包">
</p>

当前素材版本：**packs-1.0.1**（[Character pack 1.0.1](https://github.com/shenliuyu18/dafeiyu-pet-assets/releases/tag/packs-1.0.1)）。

## 素材内容

共 9 个包：8 个可下载形象（GPT娘v1、GPT娘v2、Claude、Gemini、GLM、Grok、Kimi、Qwen）+ 1 个「大肥鱼 plus」扩充包（167 个动作并入内置大肥鱼，不额外占用形象位）。每个形象提供三种规格（`gptv1` 为图集包，无单独 macOS 版，完整版与 Lite 为同一文件）：

- **完整版**（`<id>-full.zip`）：640×360 VP9 透明 WebM，CRF 32 + sharpness 2 + cpu-used 2
- **Lite**（`<id>-lite.zip`）：480×270 VP9 透明 WebM，CRF 42，供 Lite 版应用自动选择
- **macOS HEVC**（`<id>-mac.zip`）：640×360 HEVC-with-Alpha `.mov`（video/alpha quality 0.50），macOS 版应用自动改下此规格（WKWebView 不支持 VP9 alpha，透明素材改用苹果原生 HEVC 透明通道）

| 形象 | 包 id | 完整版 | Lite | macOS HEVC | 动作数 |
| --- | --- | ---: | ---: | ---: | ---: |
| 大肥鱼 plus | `dsh1` | 193.1 MiB | 49.4 MiB | 76.4 MiB | 167 |
| GPT娘v1 | `gptv1` | 2.2 MiB | 2.2 MiB | 同完整版（图集） | 1（73 帧图集） |
| GPT娘v2 | `gpt` | 97.0 MiB | 21.1 MiB | 34.4 MiB | 92 |
| Claude 动作包 | `claude` | 113.2 MiB | 24.3 MiB | 35.9 MiB | 166 |
| Gemini 动作包 | `gemini` | 82.2 MiB | 18.3 MiB | 27.2 MiB | 100 |
| GLM 动作包 | `glm` | 86.5 MiB | 19.5 MiB | 28.1 MiB | 97 |
| Grok 动作包 | `grok` | 89.1 MiB | 21.1 MiB | 30.4 MiB | 106 |
| Kimi 动作包 | `kimi` | 72.0 MiB | 18.3 MiB | 25.9 MiB | 105 |
| Qwen 动作包 | `qwen` | 79.9 MiB | 19.3 MiB | 29.0 MiB | 106 |

完整版合计约 815.0 MiB，Lite 合计约 193.5 MiB，macOS HEVC 合计约 287.3 MiB。包内是标准 `manifest.json` + 动画文件，格式见主仓库的[形象包制作标准](https://github.com/shenliuyu18/dafeiyu-pet/blob/main/docs/形象包制作标准.md)。

## 仓库结构

本仓库源码里只有目录与封面，素材 zip 全部在 Release 资产中：

```
characters.json   形象商店目录（schemaVersion 1）：每包的 id、名称、描述、动作数、
                  三种规格的 zip 文件名/字节数/下载地址、封面地址、版本；
                  大肥鱼 plus 带 plusFor 标记。应用读此目录展示商店并按版本/规格选包
covers/           9 张形象封面（WebP）：dsh1 / gptv1 / gptv2 / claude / gemini /
                  glm / grok / kimi / qwen
SHA256SUMS.txt    26 个 Release zip 的 SHA-256 校验清单（8 包 × 3 规格 + gptv1 × 2）
README.md         本文件
```

Release 资产命名为 `<id>-full.zip` / `<id>-lite.zip` / `<id>-mac.zip`，与 `characters.json` 中的 `zip` / `liteZip` / `macZip` 字段一一对应；更新素材时需同步更新目录中的字节数、下载地址与 `SHA256SUMS.txt`。

## 使用方式

- **应用内下载（推荐）**：在大肥鱼桌宠「设置 → 形象与音效」的形象商店里按需下载。应用会根据版本（完整版 / Lite / macOS）自动选择对应规格，并探测直连与 ghfast / gh-proxy / ghproxy 等镜像的速度，优先走最快线路，失败时自动切换。
- **手动下载导入**：从 [Releases](https://github.com/shenliuyu18/dafeiyu-pet-assets/releases/tag/packs-1.0.1) 下载对应规格的 zip，在应用商店里用「导入形象包」安装；应用会校验包内 `manifest.json` 的 id、路径、文件与槽位引用。
- **卸载**：在形象商店里随时卸载，或删除应用数据目录下 `characters/` 中的对应子目录。

### 校验

手动下载后可校验文件完整性（把 `SHA256SUMS.txt` 与 zip 放在同一目录）：

```bash
sha256sum -c SHA256SUMS.txt
```

## 许可与署名

本仓库**没有独立的 LICENSE 文件**，素材不按 MIT 或其他统一许可授权；本仓库只做格式转换与重新编码，不主张角色或动画的版权。各包的来源与授权如下，使用与再分发须遵守各自条件：

- **GPT娘v1**（`gptv1`）：73 帧透明图集来自 [weit0529/gpt-pet](https://github.com/weit0529/gpt-pet)（MIT）。
- **大肥鱼 plus**（`dsh1`）：动作来自 [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets) 的 dsh1 动作包（上游作者生成），基础形象来自 [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)。上游明确说明：**dsh 系列素材禁止商用，公开二创须署名上游仓库。**
- **GPT娘v2、Claude、Gemini、GLM、Grok、Kimi、Qwen**：动画来自 [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets)，基础立绘来自 [lokicorvus/crosspet](https://github.com/lokicorvus/crosspet)，按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 署名、非商业、相同方式共享。本仓库的转码版本按相同条件提供。

以上授权不允许商业使用；商业授权需分别联系上游作者与立绘权利人。若权利人认为本仓库的再分发不妥，请在[主仓库 Issues](https://github.com/shenliuyu18/dafeiyu-pet/issues) 说明，我们会及时下架。
