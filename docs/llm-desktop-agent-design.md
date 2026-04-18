# 基于 LLM 的通用跨平台智能桌面自动化 Agent 方案

> 目标：构建一个通用、可跨平台（Windows / macOS / 主流 Linux / **麒麟 Kylin**、统信 UOS 等国产 Linux）的、**以自然语言用例为输入**的、基于大语言模型（LLM）的智能桌面软件自动化 Agent。支持将任意语言编写的既有脚本（Python / Shell / AutoIt / SikuliX / UI Automation 等）**自动转写为自然语言用例**，再由 Agent 理解、规划并执行。

---

## 目录

1. [设计目标与非目标](#1-设计目标与非目标)
2. [总体架构](#2-总体架构)
3. [核心模块详细设计](#3-核心模块详细设计)
4. [自然语言用例的输入与脚本互转](#4-自然语言用例的输入与脚本互转)
5. [跨平台与麒麟 Linux 适配方案](#5-跨平台与麒麟-linux-适配方案)
6. [LLM 规划与执行闭环（ReAct + 视觉 Grounding）](#6-llm-规划与执行闭环)
7. [安全、权限与可审计](#7-安全权限与可审计)
8. [可靠性：失败恢复、自愈与断点续跑](#8-可靠性失败恢复自愈与断点续跑)
9. [评估体系与回归基准](#9-评估体系与回归基准)
10. [工程落地路线图（分阶段）](#10-工程落地路线图)
11. [技术选型清单](#11-技术选型清单)
12. [风险与对策](#12-风险与对策)
13. [附录 A：用例 DSL 规范（YAML-NL）](#附录-a用例-dsl-规范)
14. [附录 B：Agent–Action 协议示例](#附录-b-agent-action-协议示例)

---

## 1. 设计目标与非目标

### 1.1 设计目标

| 维度 | 目标 |
| --- | --- |
| **输入形式** | 用户只需提供**自然语言**描述的用例（"登录 WPS，在首页新建文档，输入'你好'并保存为 hello.docx"），亦支持一段既有脚本（任意语言）自动转写为 NL 用例后驱动 |
| **跨平台** | 同一用例可在 Windows 10/11、macOS 12+、Ubuntu/Debian/RHEL、**麒麟 V10（FT/LoongArch/x86_64）、UOS** 等平台上直接运行；GUI 后端自动适配 X11 / Wayland / Win32 / AppKit |
| **通用性** | 不绑定特定被测应用；支持原生 GUI、浏览器、终端、Electron、Qt、GTK、UOS DTK 等 |
| **智能性** | 基于 LLM 做任务规划、错误自愈、弹窗处理、元素定位歧义消解 |
| **可审计** | 全流程可回放（录屏 + 事件流 + LLM thought log），满足企业合规 |
| **可扩展** | 插件式执行器、工具链（Tools），支持私有化部署开源模型（Qwen / DeepSeek / GLM / Llama） |

### 1.2 非目标

- 不做端到端的功能测试管理平台（只做 Agent 内核 + CLI / SDK，平台层可对接 TestLink、禅道、Jira）。
- 不替代专业的图像识别训练平台，但内置通用 UI 检测模型（OmniParser / UI-TARS 类）。
- 不强制依赖外部商业 LLM；默认提供本地推理（vLLM / Ollama）路径，满足**信创/等保**要求。

---

## 2. 总体架构

```
                    ┌────────────────────────────────────────────────────────────┐
                    │                      用户侧 / CI                            │
                    │  自然语言用例.yaml  |  既有脚本(.py/.sh/.au3/.robot/...)     │
                    └──────────────┬───────────────────────┬─────────────────────┘
                                   │                       │
                                   ▼                       ▼
                   ┌──────────────────────┐   ┌────────────────────────────┐
                   │  NL 用例解析与校验    │   │  脚本→自然语言转写器        │
                   │  (Pydantic + LLM)    │   │  (Tree-sitter + LLM)        │
                   └──────────┬───────────┘   └──────────────┬─────────────┘
                              └──────────────┬───────────────┘
                                             ▼
                           ┌─────────────────────────────────┐
                           │     Agent Orchestrator (核)      │
                           │   ReAct / Plan-Execute / Reflect │
                           └──────┬──────────┬──────────┬────┘
                                  │          │          │
                   ┌──────────────┘          │          └──────────────────┐
                   ▼                         ▼                              ▼
         ┌────────────────┐         ┌────────────────┐            ┌────────────────┐
         │  Perception    │         │  Reasoning     │            │  Memory        │
         │  感知层         │         │  规划/工具调用  │            │  任务/长期记忆  │
         │ ─────────────  │         │ ─────────────  │            │ ─────────────  │
         │ • 截图 / OCR   │◀────────│ • LLM (Tool    │───────────▶│ • 向量库       │
         │ • A11y Tree    │         │   Calling)     │            │ • 步骤缓存     │
         │ • DOM (浏览器) │         │ • 规划器        │            │ • 元素定位缓存 │
         │ • UI 检测模型  │         │ • 反思/重试     │            │                │
         └────────┬───────┘         └────────┬───────┘            └────────────────┘
                  │                          │
                  │                          ▼
                  │              ┌──────────────────────┐
                  │              │  Action Executor     │
                  │              │  统一动作层           │
                  │              │ ───────────────────  │
                  │              │ click/type/scroll/   │
                  │              │ hotkey/drag/shell/   │
                  │              │ http/file/window...  │
                  │              └──────────┬───────────┘
                  │                         │
                  ▼                         ▼
         ┌──────────────────────────────────────────────────────────┐
         │              平台适配层 (PAL, Platform Abstraction)        │
         │  Win32 / UIA     macOS AX     X11(XTest/AT-SPI)    Wayland│
         │  Kylin/UOS 专用：DTK dbus / mutter-gsettings / ibus/fcitx  │
         └──────────────────────────┬───────────────────────────────┘
                                    ▼
                       ┌────────────────────────┐
                       │  被测桌面软件 / 浏览器   │
                       └────────────────────────┘
                                    │
                                    ▼
                       ┌────────────────────────┐
                       │  Observability & Audit │
                       │ 录屏/日志/trace/报告    │
                       └────────────────────────┘
```

**关键分层**

1. **输入层**：NL 用例解析 + 脚本反向转写。
2. **Agent 核心**：Orchestrator 负责 Plan → Act → Observe → Reflect 循环。
3. **三大能力层**：感知（Perception）、推理（Reasoning/LLM）、执行（Action）。
4. **平台适配层（PAL）**：屏蔽 OS / 显示协议差异，是跨平台的核心。
5. **可观测层**：录屏、事件流、LLM trace、HTML 报告。

---

## 3. 核心模块详细设计

### 3.1 输入解析模块 (Case Loader)

- **自然语言用例**以 YAML-NL（见附录 A）描述：
  - `name` / `preconditions` / `steps` / `assertions` / `cleanup`。
  - `steps` 允许纯自然语言，如："打开'麒麟软件商店'并搜索 WPS"。
- 使用 Pydantic 做结构校验；Schema 错误时调用小模型（本地 7B）自动修复。
- 同时支持三种输入形式：
  1. 纯 NL 文本（一段话）。
  2. 结构化 YAML-NL。
  3. 既有脚本（触发"脚本→NL 转写器"）。

### 3.2 脚本 → 自然语言转写器 (Script2NL)

**设计要点**：不是简单翻译注释，而是**反向抽取测试意图**。

流水线：

```
源脚本 → Tree-sitter AST → 语义切片(Step Slicing) → LLM 摘要 → YAML-NL 用例
```

1. **多语言 AST 解析**：Tree-sitter（Python / Bash / JavaScript / Ruby / Go / Robot Framework / AutoIt3）。
2. **语义切片**：把连续的 GUI 操作（如 `pyautogui.click → typewrite → hotkey`）合并为一个业务步骤候选。
3. **动作识别**：对每个切片识别动作类型（点击/输入/等待/断言/读写文件/执行命令）。
4. **LLM 摘要**：Prompt 让 LLM 用业务语言描述"这一段代码在做什么"，禁止输出 API 名称；要求产出动词短语。
5. **回环校验**：生成 NL 后，由 Agent 的"反向执行器"在 dry-run 模式下再规划一次，比对动作序列是否语义一致，若差异过大则让 LLM 修正 NL。

**示例**

输入（Python）：

```python
import pyautogui, time
pyautogui.hotkey('win')
pyautogui.typewrite('wps', interval=0.05)
time.sleep(1)
pyautogui.press('enter')
```

输出（YAML-NL）：

```yaml
name: 通过开始菜单启动 WPS
steps:
  - 按下 Windows 键打开开始菜单
  - 输入 "wps" 搜索应用
  - 等待搜索结果出现后按回车启动
```

### 3.3 感知模块 (Perception)

采用 **多模态融合 + 分层回退** 策略，保证在"有 A11y 就用 A11y，没有就用视觉"。

| 通道 | 能力 | 平台 | 回退顺序 |
| --- | --- | --- | --- |
| **A11y Tree** | 结构化控件树（角色/名称/AXID） | Windows UIA / macOS AX / Linux AT-SPI2 | 1（首选） |
| **浏览器 DOM** | CDP / WebDriver BiDi | Chromium / Firefox | 1（浏览器内） |
| **UI 检测模型** | OmniParser / UI-TARS / InternVL-UI | 全平台 | 2 |
| **OCR** | PaddleOCR / RapidOCR（支持中文+粤语+藏/维，国产适配好） | 全平台 | 3 |
| **模板匹配** | OpenCV + SIFT/ORB | 全平台 | 4（fallback） |

**统一表示**：把三条通道归一到同一 `UIElement` 数据类：

```python
@dataclass
class UIElement:
    id: str                  # 稳定哈希
    role: str                # button / edit / text / window ...
    name: str                # 可见文本或 a11y name
    bbox: tuple[int,int,int,int]
    screen: int
    source: Literal["a11y","dom","vision","ocr"]
    attrs: dict              # 控件原生属性
    parent_id: str | None
```

LLM 看到的"屏幕描述"是这张 `UIElement` 列表的扁平化文本（+ 可选标注截图）。

### 3.4 推理模块 (Reasoning / LLM)

- **两级模型编排**：
  - **Planner（大模型）**：Qwen3-Max / DeepSeek-V3 / GPT-4o 级，做任务分解、反思、错误判定。
  - **Grounder（视觉小模型）**：UI-TARS-7B / OmniParser-v2 / SeeClick，做"指令 → 坐标/元素"的视觉定位。
- **Tool Calling 协议**：所有动作、查询都是 Tool（见附录 B）。
- **Prompt 结构**：
  1. System：Agent 角色 + 安全边界 + 当前 OS/桌面环境指纹。
  2. Task：NL 用例 + 已执行步骤摘要。
  3. Observation：当前屏幕的 UIElement 列表 + 截图缩略图。
  4. Tools：可调用工具列表（JSON Schema）。
- **上下文压缩**：每执行 N 步后，让小模型做步骤级摘要塞回历史，避免 context 爆炸。

### 3.5 执行模块 (Action Executor)

统一动作集（**平台无关 API**）：

| 分类 | 动作 | 说明 |
| --- | --- | --- |
| 指针 | `click / double_click / right_click / hover / drag` | 坐标或元素选择器 |
| 键盘 | `type_text / hotkey / key_down / key_up` | 输入法安全：直接走剪贴板或 IME Bypass |
| 窗口 | `focus / minimize / maximize / close / resize / list_windows` | |
| 浏览器 | `open_url / find / js_eval / wait_request` | 通过 CDP/BiDi |
| 文件 | `read / write / exists / hash` | 沙箱内路径白名单 |
| Shell | `run / spawn / kill` | 受策略约束 |
| 网络 | `http / mock` | 用于断言后端状态 |
| 断言 | `assert_text / assert_image / assert_window / assert_file` | |
| 控制 | `wait / sleep / retry / screenshot / ocr_region` | |

**执行实现**：每个动作都有多平台实现，由 PAL 路由（见 §5）。

### 3.6 记忆模块 (Memory)

- **短期**：当前 run 的步骤摘要 + 最近 K 帧屏幕。
- **长期**：
  - **用例-动作缓存**（KV）：NL 步骤哈希 → 上次成功的动作序列，显著提速回归。
  - **元素定位缓存**：应用指纹（进程名 + 窗口标题正则） → 稳定 selector。
  - **失败模式库**：如"弹出更新提示"→"点击'稍后再说'"的通用补丁。
- 存储：SQLite + 本地向量库（Chroma / LanceDB），全部可离线。

---

## 4. 自然语言用例的输入与脚本互转

### 4.1 YAML-NL 用例 DSL

见 [附录 A](#附录-a用例-dsl-规范)。核心理念：

- **步骤是自然语言，不是 API**。
- 提供 `hints`（如 `app: wps`, `timeout: 10s`）作为可选约束。
- 提供 `expect` 作为断言，也用自然语言。
- 支持 `parameters` 与数据驱动（表格/CSV）。

### 4.2 双向转换

| 方向 | 用途 | 实现 |
| --- | --- | --- |
| **脚本 → NL** | 历史资产迁移；兼容老项目 | §3.2 管道 |
| **NL → 脚本** | 把 Agent 执行成功的一次 run 凝固为**确定性脚本**（Python / Robot），作为回归用，不再消耗 LLM | 记录 trace → 代码生成器（Jinja 模板） |
| **NL → NL** | 用例去重、合并、中英互译 | LLM + 向量去重 |

这样形成闭环：**第一次跑用 LLM，通过后固化为脚本；脚本失效时自动回退到 LLM 自愈**。

---

## 5. 跨平台与麒麟 Linux 适配方案

### 5.1 平台适配层（PAL）结构

```
pal/
├── base.py              # 抽象接口
├── windows/             # UIA (pywinauto/uiautomation) + SendInput
├── macos/               # AX (pyobjc Accessibility) + CGEvent
├── linux_x11/           # AT-SPI2 + XTest + xdotool
├── linux_wayland/       # libei / ydotool / wlroots 虚拟输入
├── kylin/               # 继承 linux_*，覆写 DTK/dbus 特例
└── browser/             # Playwright/CDP，跨平台共用
```

所有平台实现 `PALProvider` 接口：`screenshot / a11y_tree / input / window_mgr / ime`。

### 5.2 麒麟 Linux / UOS 专项适配

麒麟 V10 常见桌面是 **UKUI**（基于 Qt/MATE 分支）或 **DDE**（UOS）。关键适配点：

1. **显示协议**
   - UKUI 目前多数 X11，可直接 XTest/AT-SPI；
   - DDE / Wayland 版本需使用 **libei**（新一代输入协议）或 **ydotool**（uinput）。
   - 架构：同时发布 X11 与 Wayland 两套 backend，运行时通过 `XDG_SESSION_TYPE` 选择。

2. **CPU 架构**
   - 麒麟覆盖 **x86_64 / aarch64 / LoongArch (LoongArch64) / SW64 (申威) / MIPS64**。
   - 发布策略：
     - Python 代码 + `manylinux2014` 通用 wheel；
     - 本地推理模型走 **ONNX Runtime** / **llama.cpp**，提供 LoongArch / SW64 的自编译包；
     - 视觉定位模型提供小尺寸版本（<= 3B 量化）以便 LoongArch 3A5000/3A6000 也能跑。
   - 对无法本地推理的国产 CPU，走**企业内网统一 LLM 网关**（OpenAI 兼容协议）。

3. **输入法（IME）**
   - 麒麟默认 **fcitx5**（部分版本 ibus）。直接 `type_text` 可能被 IME 拦截。
   - 方案：
     - 首选 **剪贴板粘贴**（Ctrl+V）注入中文。
     - 其次通过 dbus 调用 `org.fcitx.Fcitx5.Controller.SetCurrentIM` 切到英文直输，输完恢复。
     - 最后回退到虚拟键盘逐字符扫码。

4. **A11y**
   - 确保启用 `GTK_MODULES=gail:atk-bridge`、`QT_ACCESSIBILITY=1`、`QT_LINUX_ACCESSIBILITY_ALWAYS_ON=1`。
   - 对 DTK（UOS 开发套件）应用，AT-SPI 能拿到控件树；对少数自绘控件，走视觉通道。

5. **打包与分发**
   - 产出：`.deb`（麒麟/UOS）、`.rpm`（中标麒麟服务器版）、`AppImage`、`tar.gz`。
   - 签名：支持 UOS 应用商店的**数字签名**流程。
   - 国密：如需满足等保/信创，内置 **GmSSL** 支持 SM2/SM3/SM4 用于日志完整性与凭据加密。

6. **权限**
   - 麒麟安全增强（KySec）下，uinput/XTest 需申请 `CAP_SYS_ADMIN` 或加入 `input` 组；安装脚本自动配置 `udev` 规则与 polkit 策略。

### 5.3 平台能力矩阵

| 能力 | Windows | macOS | Linux X11 | Linux Wayland | 麒麟 UKUI | UOS DDE |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| A11y 树 | UIA ✅ | AX ✅ | AT-SPI2 ✅ | AT-SPI2 ✅* | ✅ | ✅ |
| 全局注入键鼠 | SendInput ✅ | CGEvent ✅ | XTest ✅ | libei/ydotool ⚠ | ✅ | ⚠ |
| 截图 | DXGI/GDI ✅ | CGDisplay ✅ | XShm ✅ | pipewire-screencast ⚠ | ✅ | ⚠ |
| 浏览器 CDP | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| OCR/视觉回退 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

> ⚠ 表示需要用户首轮授权（portal / 权限弹窗）；Agent 内置引导脚本。

---

## 6. LLM 规划与执行闭环

### 6.1 ReAct + Plan-Reflect 混合

```
LOOP:
  1. 读取 NL 任务 + 已完成步骤
  2. 感知：拉取当前屏幕 UIElement + 截图
  3. LLM.plan()  → 下一 Tool 调用 (thought, action, args)
  4. Executor.run(action)
  5. 感知：再次快照
  6. LLM.verify() → 是否达成当前 step 的 expect
     - 达成 → 进入下一步
     - 未达成但可恢复 → 进入 reflect 分支，LLM 生成纠错计划
     - 不可恢复 → 失败上报，带完整 trace
```

### 6.2 Grounding 子流程

当 LLM 给出"点击'保存'按钮"时：

1. 先查 A11y：按 `role=button && name~=保存` 找元素；
2. 找不到 → 把截图 + 指令送入 Grounder 模型，返回 bbox；
3. 对 bbox 做 sanity check（尺寸、可见性、遮挡），必要时滚动/滚轮后重试；
4. 得到稳定坐标后执行点击，并把结果写入"元素定位缓存"。

### 6.3 弹窗与噪声处理

- 维护一张"通用噪声规则表"（更新提示、登录续期、UAC、系统通知），LLM 在每次 observe 前先匹配：若命中，直接用预置动作关闭，不消耗推理。
- 规则表开放给用户在 `config/noise.yaml` 中扩展。

---

## 7. 安全、权限与可审计

1. **动作白名单**：配置层定义允许的 shell 命令、可写目录、可访问网址；默认**最小权限**。
2. **双人复核（可选）**：高危动作（`rm`、`sudo`、注册表写入）需人工在 Web UI 点击"同意"，Agent 才下发。
3. **凭据保管**：口令、Token 进系统 keyring（Win Credential Manager / macOS Keychain / libsecret / kwallet）；日志脱敏。
4. **审计日志**：结构化 JSONL + SM3 哈希链；录屏按步骤分段，方便定位。
5. **沙箱模式**：支持在容器（Podman / Docker）中启动带 Xvfb/Xwayland 的虚拟桌面执行，用于 CI。

---

## 8. 可靠性：失败恢复、自愈与断点续跑

- **三级重试**：动作级（UI 未就绪）→ 步骤级（LLM 重新规划）→ 用例级（重启应用后从最近检查点恢复）。
- **检查点（Checkpoint）**：每完成一个 `step` 记录应用状态指纹（窗口栈 + 关键控件文本 + URL），支持 `--resume-from` 断点续跑。
- **抗漂移**：UI 改版后缓存 selector 失效 → 自动降级到视觉通道并更新缓存，用户无感。
- **确定性回归**：当一条 NL 用例连续 3 次通过后，自动把 trace 导出为纯代码脚本（§4.2），后续回归默认跑脚本，失败时再唤醒 Agent。

---

## 9. 评估体系与回归基准

1. **内置基准集**
   - 公共：**OSWorld**、**AgentBench-GUI**、**Windows Agent Arena**、**AndroidWorld**（可选）。
   - 自建：针对麒麟/UOS 的 **KylinBench**（覆盖 WPS、UKUI 控制面板、应用商店、奇安信 / 360 国产客户端、Firefox 国产版、浏览器登录等 100+ 任务）。
2. **指标**：成功率 SR、步骤成功率 SSR、平均步数、首次成功所需 LLM token、回归稳定性（连续 10 次通过率）、恢复率（注入故障后能自愈比例）。
3. **Shadow 模式**：生产环境可开启"只规划不执行"，把 LLM 决策与人工操作对比，用于模型持续改进。
4. **Eval 流水线**：GitHub Actions / GitLab CI + 自托管 Runner（含 Kylin VM），每夜跑基准并生成 HTML 报告。

---

## 10. 工程落地路线图

> 以下用阶段（Phase）而非时间描述，每阶段对应可独立交付的里程碑。

### Phase 0 — 奠基

- 仓库结构、CI、代码规范、许可证审查。
- 定义统一动作集与 `UIElement`、`PALProvider` 接口。

### Phase 1 — 单平台 MVP（Linux X11）

- 实现 AT-SPI + XTest 的 PAL。
- 接入 Qwen / DeepSeek 云端 API 作为 Planner，OmniParser 本地作为 Grounder。
- 跑通 10 条 NL 用例（Firefox、gedit、文件管理器）。

### Phase 2 — 跨平台扩展

- 增加 Windows UIA、macOS AX 的 PAL。
- 浏览器 CDP/BiDi backend（Playwright 包装）。
- Script2NL 转写器上线（Python/Bash 优先）。

### Phase 3 — 麒麟 / UOS 专项

- UKUI / DDE 适配，fcitx5 输入法桥接，LoongArch/aarch64 构建流水线。
- 本地私有化部署指南（vLLM + Qwen / DeepSeek 开源权重）。
- KylinBench v1 发布。

### Phase 4 — 可靠性与企业化

- 记忆模块、自愈、断点续跑、录屏报告。
- 权限/审计/国密合规。
- SDK（Python / Go / Java）+ 命令行 + Web 控制台。

### Phase 5 — 生态

- 与禅道 / Jira / TestLink 的用例同步。
- Agent 插件市场（业务动作包：银行柜面、电力 SCADA、政务 OA 等）。

---

## 11. 技术选型清单

| 领域 | 选型 | 备注 |
| --- | --- | --- |
| 主开发语言 | **Python 3.11+** | 生态成熟，跨平台好；性能关键路径走 Rust/Cython |
| 打包 | PyInstaller / Nuitka + `.deb/.rpm/.msi/.dmg` | 配合 `appimagetool` 发麒麟/UOS |
| LLM 接入 | **OpenAI 兼容协议**（统一网关），支持 vLLM、Ollama、SGLang、TGI | 默认本地优先 |
| 默认开源大模型 | Qwen3-32B / DeepSeek-V3 / GLM-4-32B | 中文好、商用许可友好 |
| 视觉 Grounding | UI-TARS-7B / OmniParser-v2 / SeeClick | ONNX 导出，端侧可跑 |
| OCR | PaddleOCR / RapidOCR | 中文最佳，含竖排 |
| A11y | pywinauto、pyobjc、pyatspi2 | |
| 浏览器 | Playwright（CDP / BiDi） | 统一 API |
| Wayland 输入 | libei（首选） + ydotool 回退 | |
| 向量库 | LanceDB / Chroma | 本地文件型 |
| 可观测 | OpenTelemetry + Grafana / Loki | |
| 沙箱 | Podman + Xvfb / Xwayland | |
| 加密 | GmSSL（SM2/3/4） + libsodium | 信创/等保 |

---

## 12. 风险与对策

| 风险 | 影响 | 对策 |
| --- | --- | --- |
| Wayland 下全局注入受限 | Linux/Kylin 新版本无法自由点击 | 引导用户授权 portal；libei；VNC/Xvfb 回退 |
| 国产 CPU 无法本地跑大模型 | 推理慢或 OOM | 企业内网 LLM 网关；Planner 用云端 Qwen，Grounder 用 3B 量化本地 |
| UI 改版频繁导致缓存失效 | 回归不稳定 | 缓存带版本指纹；失效自动走 LLM 自愈并更新 |
| LLM 幻觉执行危险动作 | 数据丢失、账号风险 | 动作白名单 + 高危双人复核 + 只读 dry-run |
| 中文 IME 注入失败 | 输入乱码 | 剪贴板粘贴优先 + fcitx dbus 切换 + 虚拟键盘兜底 |
| 合规（等保 2.0 / 信创） | 不能上云 | 全栈可离线部署；国密日志；模型权重内网保存 |
| 多模态大模型成本高 | 规模化贵 | A11y 优先最小化截图调用；缓存命中后不走 LLM；用例通过后固化为脚本 |

---

## 附录 A：用例 DSL 规范

```yaml
# file: cases/wps_save_hello.nl.yaml
apiVersion: agent.nl/v1
kind: TestCase
metadata:
  name: 在 WPS 中新建文档并保存为 hello.docx
  tags: [wps, smoke, kylin]
  platforms: [kylin-v10-x86_64, ubuntu-22.04, windows-11]

parameters:
  filename: hello.docx
  text: 你好，世界

preconditions:
  - 已安装 WPS 办公套件
  - 桌面语言为简体中文

steps:
  - 打开 WPS 文字
  - 在首页点击 "新建"，选择 "空白文档"
  - 在正文输入 "{{ text }}"
  - 使用快捷键 Ctrl+S 保存
  - 在保存对话框中，把文件名改为 "{{ filename }}"，保存到桌面

expect:
  - 桌面出现文件 "{{ filename }}"
  - 打开该文件后，正文第一行为 "{{ text }}"

cleanup:
  - 关闭 WPS 文字
  - 删除桌面上的 "{{ filename }}"

policy:
  max_llm_tokens: 80000
  max_steps: 40
  allow_shell: false
  allow_network: false
  on_failure: dump-trace
```

---

## 附录 B：Agent-Action 协议示例

Agent 与 Executor 之间通过 JSON-RPC 或本地 IPC 通信，所有 Tool 都遵循统一 schema：

```json
{
  "tool": "click",
  "args": {
    "target": {
      "by": "a11y",
      "role": "button",
      "name_regex": "^保存$",
      "window_title": "WPS 文字"
    },
    "button": "left",
    "clicks": 1,
    "timeout_ms": 5000
  },
  "meta": {
    "step_id": "s-03",
    "case_id": "wps_save_hello",
    "attempt": 1
  }
}
```

返回：

```json
{
  "ok": true,
  "observation": {
    "screenshot": "run/20260418/0003.png",
    "a11y_delta": [
      {"op": "add", "path": "/windows/0/children/7", "role": "dialog", "name": "另存为"}
    ],
    "elapsed_ms": 342
  }
}
```

工具列表（摘）：

| Tool | 参数要点 | 典型平台实现 |
| --- | --- | --- |
| `click` | target(selector) 或 point(x,y) | Win: SendInput；mac: CGEventCreateMouseEvent；X11: XTestFakeButtonEvent；Wayland: libei |
| `type_text` | text, use_clipboard?, ime_safe? | 中文默认剪贴板粘贴 |
| `hotkey` | keys:["ctrl","s"] | 跨平台按键表自动映射（Win → Ctrl, mac → Cmd） |
| `find` | selector(by=a11y/dom/ocr/vision) | 统一查询语言 |
| `assert` | kind, expected | 文本/图像/文件/HTTP |
| `wait` | condition | 直到某元素出现/消失/文本变化 |
| `shell` | cmd, cwd, env | 受策略约束 |
| `screenshot` | region?, monitor? | |
| `http` | method, url, headers, body | |
| `browser.*` | 打开/关闭/eval/等待网络 | Playwright |

---

### 结语

本方案以 **"NL 用例 + 多模态感知 + 工具化 LLM + 平台抽象"** 为核心，在保持通用性的同时，针对**麒麟 Linux / UOS 的显示协议、输入法、CPU 架构、安全合规**等国产化场景做了深入适配；同时通过"脚本↔NL 双向转写 + 成功用例固化为脚本"的机制，实现了**既智能又可确定性回归**的工程闭环。按上述路线图分阶段交付，可在不绑定任何商业 LLM 的前提下，落地一套满足企业级信创要求的跨平台桌面自动化 Agent。
