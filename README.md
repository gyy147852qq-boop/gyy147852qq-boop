<div align="center">

# Hi, I'm gyy 👋

**Rust 系统工具 · AI Agent · 全栈 / 小游戏开发**

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Lean 4](https://img.shields.io/badge/Lean%204-9C2C2C?style=flat-square)](https://lean-lang.org/)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://www.android.com/)

**求职意向：软件开发实习生（Rust / 后端 / AI 应用方向）**

</div>

---

### 关于我

- 🎓 三亚航空旅游职业学院 · 飞机机电设备维修专业大二在读（2028 年毕业），软件工程方向全程自学。
- 🛠 喜欢从零手写基础工具：**零第三方依赖的 Rust 重写**、本地 AI Agent、小游戏与 Android 应用。
- 🌍 已向上游项目合并 **22 个 PR**（nushell 15 个、CesiumGS 5 个等），也在给 C/C++ 开源库补 fuzz harness 与内存安全修复。
- 📌 代表项目：`rwsl`、`rust-findutils`、《末日镖局》、`freebox`、`edgeagent`。

---

### 精选项目

#### 系统编程

| 项目 | 技术栈 | 亮点 |
| --- | --- | --- |
| **[rwsl](https://github.com/gyy147852qq-boop/rwsl)** | Rust · COM · WSL | 用 Rust 从零重写 WSL 用户态：不调用 `wsl.exe`，直接通过 `ILxssUserSession` 与 `wslservice.exe` 通信，实现发行版管理、磁盘挂载、Windows 互操作（ConPTY）；**零外部 crate**，77 个单元测试，行为逐项对齐 `wsl.exe` |
| **[rust-findutils](https://github.com/gyy147852qq-boop/rust-findutils)** | Rust · CLI · 跨平台 | 零依赖重写 GNU `find` + `xargs`，兼容表达式、退出码、并行执行与原始字节路径；与 GNU findutils 的 **226 条差分对照用例**；GitHub Actions 自动构建 Linux / macOS / Windows 共 6 个目标 |

#### 应用与游戏

| 项目 | 技术栈 | 亮点 |
| --- | --- | --- |
| **[末日镖局 · MISSION QUARTER](https://github.com/gyy147852qq-boop/mission-quarter-portfolio)** | Cocos Creator 3.8.8 · JavaScript | 2.5D 末世安保运营 RTS 作品集：28 关、6 大系统、**628 条自动化断言**、抖音小游戏包 7.85 MB · [在线试玩](https://gyy147852qq-boop.github.io/mission-quarter-portfolio/demo/) |
| **[freebox](https://github.com/gyy147852qq-boop/freebox)** | Android · Java · WebView | 完全离线的免费游戏盒：39 款免费游戏导航 + 12 款原创 HTML5 小游戏，单 APK 约 400 KB，仅 `VIBRATE` 权限、不申请网络权限 |
| **[single-file-tools](https://github.com/gyy147852qq-boop/single-file-tools)** | HTML · CSS · JavaScript | 14 个零依赖单文件网页小工具合集：每个工具 1 个 HTML 文件、断网可用、零网络请求；含可搜索首页、CI 单文件规则校验与 25 组逻辑测试 · [在线体验](https://gyy147852qq-boop.github.io/single-file-tools/) |

#### AI Agent · 安全 · 形式化

| 项目 | 技术栈 | 亮点 |
| --- | --- | --- |
| **[lean-proof-loop](https://github.com/gyy147852qq-boop/lean-proof-loop)** | Python · Lean 4 · LLM | 零信任自动定理证明闭环：生成 → 编译 → 报错回灌 → 重试 → 公理审计；28 道真题解出 27 道，12 项对抗测试全部拦截，56 项离线回归 |
| **[erdos-formalization](https://github.com/gyy147852qq-boop/erdos-formalization)** | Lean 4 · Mathlib | Erdős 问题形式化作品集：9 个模块、67 条定理、**0 `sorry`**，全部通过 Lean 内核检查 |
| **[edgeagent](https://github.com/gyy147852qq-boop/edgeagent)** | Python · FastAPI · PowerShell | 本地 Windows 自动化 Agent：白名单 + 风险分级 + 路径校验 + 人工确认 + 审计日志；121 个 pytest、19 组端到端验证 |
| **[ai-pc-agent](https://github.com/gyy147852qq-boop/ai-pc-agent)** | Node.js · CDP · Tampermonkey | 零依赖把网页 AI 变成 Windows Agent，三级风险控制（只读自动 / 写操作确认 / 高危拦截） |
| **[vulbox-src-hunter](https://github.com/gyy147852qq-boop/vulbox-src-hunter)** | Python · MCP · Agent Skill | 漏洞盒子 SRC 挖掘 Skill + stdio MCP Server：查重台账、开工锁、人在环验证 |

---

### 开源贡献

**已合并 22 个 PR**（截至 2026-12）：

- **[nushell/nushell](https://github.com/nushell/nushell/pulls?q=is%3Apr+author%3Agyy147852qq-boop+is%3Amerged)** — 15 个 PR 已合并，涉及类型检查、parser、补全与文档：
  - [`#19935`](https://github.com/nushell/nushell/pull/19935) 检查 `def` 函数体中关键字调用的输出类型
  - [`#19950`](https://github.com/nushell/nushell/pull/19950) 普通环境变量赋值时应用 `ENV_CONVERSIONS`
  - [`#19940`](https://github.com/nushell/nushell/pull/19940) 将 `--help` 转发给已知外部命令
  - [`#19939`](https://github.com/nushell/nushell/pull/19939) 修复 Ctrl+D 退出时未关闭 sqlite 历史库
- **[CesiumGS](https://github.com/CesiumGS)** — 5 个 PR 已合并：`3d-tiles-validator`、`3d-tiles-tools`、`3d-tiles-samples` 的校验规则、CI 与旧格式兼容修复。
- **[lieff/minimp4 `#65`](https://github.com/lieff/minimp4/pull/65)** — 畸形 OD box 大小不再触发断言，改为返回错误。
- **[SI-sases/sases `#6`](https://github.com/SI-sases/sases/pull/6)** — 补充 Claude/MCP 客户端配置示例与密钥处理说明。

**进行中**：为多个未接入 OSS-Fuzz 的 C/C++ 开源库编写 fuzz harness、修复内存安全问题并提交 PR（COVESA/dlt-daemon、redis/librdb、libmtp、libmspack、NLnetLabs/simdzone、drobilla/serd 等）。

---

### 技术栈

- **熟练**：Rust、Python、JavaScript / Node.js
- **熟悉**：C / C++、Java（Android）、Lean 4、PowerShell、Linux / WSL
- **工具**：Git、GitHub Actions、Playwright、FastAPI、SQLite、Cocos Creator、Unity

---

### 联系我

- GitHub：[github.com/gyy147852qq-boop](https://github.com/gyy147852qq-boop)
- Email：gyy147852qq@gmail.com

<sub>**English:** Second-year college student in China, self-taught software engineer. I build dependency-free Rust reimplementations of system tools (rwsl, rust-findutils), local AI agents (edgeagent, ai-pc-agent), cross-platform games (Cocos Creator / Android), and Lean 4 formalizations. 22 upstream PRs merged, including 15 in nushell. Open to software engineering internships.</sub>
