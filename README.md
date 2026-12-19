<div align="center">

# highzo

**让智能体不只是「会说」，而是真的把活干完。**
**Agents that don't just talk — they finish the job.**

[![AIselfagent CI](https://github.com/highzo/AIselfagent/actions/workflows/ci.yml/badge.svg)](https://github.com/highzo/AIselfagent/actions/workflows/ci.yml)
[![freepdfegit CI](https://github.com/highzo/freepdfegit/actions/workflows/ci.yml/badge.svg)](https://github.com/highzo/freepdfegit/actions/workflows/ci.yml)
[![vsx-engine CI](https://github.com/highzo/vsx-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/highzo/vsx-engine/actions/workflows/ci.yml)
[![vsx-app CI](https://github.com/highzo/vsx-app/actions/workflows/ci.yml/badge.svg)](https://github.com/highzo/vsx-app/actions/workflows/ci.yml)

</div>

---

## 这四个仓库怎么串起来 / How these fit together

我关心的是同一件事：**把一件事从头做到尾，而且能自己证明做完了。**
所以这四个仓库是一条完整的链 —— 智能体负责「动手」，两个应用负责「出活」，CI 负责「别退回去」。

I care about one thing: **finishing a task end to end, and proving it was actually done.**
These four repos form one chain — an agent that acts, two apps that produce real output, and CI that keeps them honest.

```mermaid
flowchart LR
    A["AIselfagent<br/>会动手的智能体 / acting agent"]
    A -->|"操作桌面 / drives desktop"| B["freepdfegit<br/>本地 PDF 工具 / local PDF tools"]
    A -->|"操作引擎 / drives engine"| C["vsx-engine<br/>视频剪切合成引擎 / video engine"]
    C -->|"HTTP API"| D["vsx-app<br/>Android / Windows 客户端"]
    B --> E["可验收的产物 / verifiable output"]
    D --> E
    A --> F["截图 + 断言 / screenshots + assertions"]
    F --> E
```

| 仓库 | 一句话 | 技术 | 测试 |
| --- | --- | --- | --- |
| [AIselfagent](https://github.com/highzo/AIselfagent) | 能操作电脑、能从经验里学习的智能体 | Python 标准库 | 21 单测 · Python 3.10/3.12 |
| [freepdfegit](https://github.com/highzo/freepdfegit) | 文件不出本机的 PDF 阅读/编辑/转换/批量水印 | Node + Electron | 冒烟测试 · `/api/ping` |
| [vsx-engine](https://github.com/highzo/vsx-engine) | 视频自动剪切 + 解说合成引擎 | Node + ffmpeg | 冒烟测试 · `/api/health` |
| [vsx-app](https://github.com/highzo/vsx-app) | 视频剪影解说 Android / Windows 双端 | uni-app + Vue 3 | 回归断言 · 按节出片 |

---

## 中文

### 1. AIselfagent — 会自己操作电脑的智能体

不是「生成一段代码让你自己跑」，而是它自己开应用、点按钮、看截图、发现问题再改。
借鉴 Agent S3 的思路：每步截图回喂、视觉定位坐标、动作格式校验；同时保留经验库与顾问补丁，做得好会记住，做错了会复盘。

- 桌面操作：Windows（SendInput）+ Linux（xdotool/wmctrl），无头环境优雅降级
- 视觉定位：截图 → 视觉模型 → 百分比坐标 → 真实屏幕坐标
- 自我进化：结构化轨迹 → SFT 导出 → LoRA → 切回本地模型
- 核心零第三方依赖；`python -m unittest discover -s tests -v` 21 项通过

### 2. freepdfegit — 文件不出本机的 PDF 工作台

阅读、编辑、转换、OCR、批量水印，全部在本地回环地址上跑。
批量水印是 AIselfagent 拿着技能手册真实改出来的：智能体自己调 e2e 接口塞 PDF、触发入口、读回文字层核对，7/7 验收通过。

- 零依赖 Node 本地服务，只监听 `127.0.0.1`
- `?e2e=1` 通用自证接口：输入字节 → 触发动作 → 取回产物
- CI 起真服务，验证首页与 `/api/ping`

### 3. vsx-engine — 视频剪切解说引擎

把长片按节拆开，配稿、配音、字幕、合成一条龙。
`/api/health` 会现场探 ffmpeg，而不是只报「启动那一刻找到过」。

- 裸 Node + ffmpeg，ws 仅用于手机端实时推送
- 原剧输出 / 解说输出两条路径，按节命名不互相覆盖
- CI 真起进程、轮询健康接口，版本与端口都要对

### 4. vsx-app — 双端客户端

uni-app + Vue 3，一套代码出 Android 与 Windows。
修过的一个真 bug：选「原剧输出」时整条片子一次出片、不按节切 —— 现在批量合成逐节 `selectPart`，成片名带 `_第NN节`，CI 里有专门的回归断言锁住它。

- `window.__vsx` 自动化钩子，供智能体验收
- CI 校验配置、ESM 入口语法，以及按节出片的关键代码路径

### 关于 CI

四个仓库的 `.github/workflows/ci.yml` 都在 push / PR 到 `main` 时跑，也可手动触发。
原则是：**离线、零/key、不依赖外部站点**。不跑真实合成、不联网下载素材 —— 那些留给集成测试；CI 只守住「能起、能答、关键行为没被改坏」。

---

## English

### 1. AIselfagent — an agent that actually drives the computer

It doesn't just emit code for you to run. It opens apps, clicks buttons, reads screenshots, spots problems and fixes them.
Borrowing from Agent S3: screenshot fed back at every step, visual coordinate grounding, validated action formats. It also keeps an experience library and advisor patches — it remembers what worked and reviews what didn't.

- Desktop control: Windows (SendInput) and Linux (xdotool/wmctrl), graceful headless fallback
- Grounding: screenshot → vision model → percentage coordinates → real screen coordinates
- Self-evolution: structured trajectories → SFT export → LoRA → switch back to a local model
- Zero third-party dependencies in core; 21 offline unit tests pass

### 2. freepdfegit — local-first PDF workbench

Read, edit, convert, OCR, batch-watermark — all served on loopback only, so files never leave the machine.
Batch watermark was a real change made by AIselfagent following its skill manual: the agent fed PDF bytes through the e2e hook, triggered the action, read back the text layer and verified it itself — 7/7 checks passed.

- Zero-dependency Node service, bound to `127.0.0.1` only
- `?e2e=1` generic self-verification hook: feed bytes → trigger action → retrieve output
- CI starts the real server and checks the app shell plus `/api/ping`

### 3. vsx-engine — video cut & narration engine

Splits long footage into parts, then handles script, voice, subtitles and composition.
`/api/health` probes ffmpeg on the spot instead of reporting "found at startup".

- Plain Node + ffmpeg; `ws` is only for optional phone push
- Separate paths for raw footage and narrated output, with part-aware file names
- CI boots a real process and polls health, checking both version and bound port

### 4. vsx-app — dual-platform client

uni-app + Vue 3, one codebase for Android and Windows.
A real bug fixed here: "raw footage output" used to export the whole video in one piece instead of per part. Now batch composition walks `selectPart` part by part, and output names carry `_第NN节`. A dedicated regression assertion in CI locks that behavior in.

- `window.__vsx` automation hook for agent verification
- CI validates JSON configs, ESM entry syntax, and the per-part output code path

### About CI

Every repo runs `.github/workflows/ci.yml` on push and PR to `main`, with manual dispatch as well.
The rule is: **offline, keyless, no external sites**. No real rendering, no media downloads — those belong to integration tests. CI only guards "it starts, it answers, and the key behavior hasn't regressed".

---

<div align="center">

Made with the belief that an agent should be judged by what it shipped, not what it said.

</div>
