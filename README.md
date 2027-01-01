# Wukong Code

> 基于 **Python + PySide6** 的本地优先桌面 AI Agent 工作台，纯桌面 GUI（**无需 Web 浏览器**）。
> 既可用于日常编程协作，也可在**明确授权**的目标范围内执行安全测试任务。
> 支持多会话、流式输出、工具调用、MCP 协议、内置技能库、长期记忆与自我进化，开箱即用。

> **说明**：本仓库仅提供项目 README 与功能介绍，**源码暂不公开**。当前版本 `1.0.3`。

![version](https://img.shields.io/badge/version-1.0.3-blue) ![python](https://img.shields.io/badge/python-3.10%2B-green) ![license](https://img.shields.io/badge/license-MIT-orange) ![gui](https://img.shields.io/badge/gui-PySide6-blueviolet)

---

## 📑 目录

- [核心特性](#-核心特性)
- [快速开始](#-快速开始)
- [架构概览](#-架构概览)
- [模块划分](#-模块划分)
- [平台与分发](#-平台与分发)
- [许可](#-许可)

---

## ✨ 核心特性

### 💬 对话与界面
- **纯桌面 GUI**（PySide6）：Tokyo Night 暗色主题，**无需启动浏览器**
- **6 个视图**：仪表盘 / 会话 / 漏洞管理 / 攻击链 / 记忆库 / 经验库
- **多会话管理**：新建 / 切换 / 删除 / 重命名会话，支持历史分页加载
- **流式输出**：回复逐字推送，QWebEngineView 渲染 Markdown
- **Markdown 渲染**：服务端 Python-Markdown + Pygments 代码高亮 + bleach XSS 清洗
- **可视化面板**：任务 Todo、命令记录、后台任务、工具产物、审批卡片、重试状态

### 🛠️ 工具系统（27 个内置工具）
模型原生可调用：
- **命令与隔离**：`execute_command` / `sandbox_exec`
- **文件操作**：`read_file` / `edit` / `write` / `glob` / `grep`
- **网络与资料**：`web_search` / `fetch_url` / `http_request` / `ocr_image`
- **记忆与知识**：`read_memory` / `search_memory` / `delete_memory` / `save_knowledge` / `learn_document`
- **技能与 MCP**：`apply_skill` / `call_mcp`
- **任务与多 Agent**：`update_tasks` / `spawn_agent` / `check_workers` / `stop_workers` / `run_check`
- **授权安全测试**：`pentest_ledger` / `pentest_probe` / `list_pocs` / `run_poc`

扩展机制：
- **MCP 协议**：支持 stdio / streamable-HTTP / SSE，动态发现并暴露外部工具
- **技能延迟解锁**：技能可声明所需工具，未加载技能前隐藏对应工具，`apply_skill` 后按会话解锁
- **自研浏览器 MCP**：基于 selenium + Chromium，带独立安全策略（默认禁私网 / 回环 / 云元数据，默认保留 Chromium sandbox）

### 🧠 记忆、技能与自我进化
- **双库长期记忆**：经验库（可迁移经验）+ 会话库（现场归档），SQLite + BM25 + 轻量向量检索
- **记忆脱敏**：落库前自动清除 IP / 域名 / 凭据 / flag 等现场敏感信息
- **内置技能库**：`600+` 技能，覆盖通用开发、Web / API 安全、AD 域、二进制逆向、AI 安全等
- **动态技能闭环**：复杂任务成功后自动提炼候选 → 复用达阈值转正 → 会话收口验证 → 连败自动修正 / 闲置回收
- **复盘与错题**：会话结束自动复盘生成经验卡；高频错误进入错题库并在后续任务前提示
- **提示词进化**：变体池 + A/B 评估 + 效果护栏 + 版本链回滚，写操作统一审计

### 🤖 多 Agent 协同
- `spawn_agent` 派生 Worker 子会话；`check_workers` / `stop_workers` 巡查与叫停
- **预算治理**：token / 轮次 / 用户预算 / 墙钟超时，按进展宽限，支持停滞检测
- **范围治理**：Worker 携带 mandate（任务不变量、授权范围、角色、收口契约），越权目标硬拦截
- **派工治理**：去重、相似任务抑制、槽位排队、并发水位、Worker 内禁止继续派生
- **结果回注**：Worker 完成后结构化结果写盘并自动注入父会话，支持收尾前收割

### 🛡️ 安全机制
- **命令权限分级**：
  - 只读命令（`ls` / `cat` / `grep` 等）→ 自动放行
  - 写操作（`>` / `>>` / REST PUT 等）→ GUI 弹窗审批
  - 破坏性命令（删根目录 / 清库 / fork 炸弹 / 远程管道执行等）→ 硬拦截
- **文件落盘审批流**：`edit` / `write` 走 diff 预览 → 用户确认 → 落盘
- **路径授权**：主工作区 + 额外允许根；拒绝根最高优先且审批不可放行；工作区外支持本次 / 本会话 / 永久授权；符号链接按真实路径复核
- **沙箱**：Linux bwrap / unshare 命名空间隔离；Windows Job Object 提供进程树 / 超时 / 内存限制；未配置隔离时默认不直接在宿主机运行
- **敏感信息脱敏**：API Key / Bearer Token 在日志与界面中自动掩码；原始 LLM 报文默认关闭
- **安全测试边界**：授权范围硬拦截、目标租约、证据账本、提交前自检；**仅限合法授权目标**
- **可配置策略**：`normal` / `approve_all` / `yolo` 三种权限模式

### 🔁 Provider 接入与容错
模型方案支持多方案管理与有序备用 Provider：

```json
{
  "id": "default",
  "name": "主力模型",
  "base_url": "https://api.example.com/v1",
  "model": "demo-large",
  "api_key": "sk-...",
  "api_format": "openai",
  "provider_failovers": [
    {"provider_id": "backup-1", "base_url": "https://backup.example.com/v1",
     "model": "demo-mini", "api_key": "sk-...", "api_format": "openai"}
  ]
}
```

- **协议适配**：`openai` / `openai-responses` / `anthropic` / `ollama`
- **commit-aware failover**：只有**未产生任何可见输出**（`delta` / `reasoning` / `tool_calls` / `done`）前才切换 Provider；已产生可见输出后不重放，保留部分结果并显式结算 `partial`
- **熔断与重试**：401 / 402 / 403 / 硬配额立即熔断；5xx / 网络 / 超时在重试耗尽后按阈值熔断；**普通 429 只同 Provider 退避重试，不会切换到另一个付费账号**；冷却后 half-open 探针
- **异常恢复**：空流回退、`Retry-After` 解析、上下文溢出触发压缩续接、多 key 轮换 / 竞速
- **用量台账**：每次调用记录 token / 缓存读写 / 延迟 / TTFT / 状态 / trace_id，不记录正文

### ⏱️ 长任务可靠性
- **上下文分层**：HOT / WARM / COLD / DISCARDABLE 非破坏性投影，不删消息、不破坏 tool_call 配对
- **压缩链**：超限时归档记忆 → 生成压缩续接子会话 → 保留来源关联
- **断点续跑**：持久化轮次凭据，崩溃 / 重启后恢复未收尾任务，归档中断 Worker
- **输出预算**：工具输出超限无损落盘并建 SHA-256 索引，完整内容可在产物面板查看
- **可观测**：按天滚动日志、faulthandler 崩溃现场、任务状态权威库、Trace ID 串联主会话与 Worker
- **数据迁移**：所有 SQLite 库单向版本化迁移，不覆盖用户数据

### 💾 数据持久化与路径授权

运行时数据统一位于 `.wukong/`（可通过 `WUKONG_HOME` 指定独立数据根，便于多实例隔离和自动化测试）：

- **配置**：`config.json`（工作区、路径策略、沙箱、权限模式等）
- **模型方案**：`profiles.json`（多方案管理 + 多 key + failover）
- **会话**：SQLite WAL（`sessions` / `messages`）
- **任务与用量**：SQLite（`tasks` / `task_steps` / `worker_runs` / `llm_usage` / `bg_procs`）
- **提示词与技能**：`prompts.json`、`skills/<name>/SKILL.md`、`.dynamic_skills.json`
- **MCP**：`mcp.json`
- **记忆库**：`memory/experience_vectors.db`、`session_vectors.db`
- **进化数据**：`evolution/*.json`
- **错题库**：`error_bank.json`
- **临时产物与日志**：`tmp/`、`log/`（按日期滚动 + `crash.log`）

---

## 🚀 快速开始

### Windows 安装（主力平台）

1. 双击 `WukongCode-Setup-<version>.exe`
   - 默认安装到当前用户目录（`%LOCALAPPDATA%\Wukong Code`），无需管理员权限
   - 运行时数据位于安装目录 `.wukong\`，与程序同级，便携可拷贝
   - 若手动改选 `Program Files` 这类只读目录，程序会自动将数据落到
     `%LOCALAPPDATA%\WukongCode\`，并首次运行时迁移出厂 / 旧版数据
2. 从开始菜单 / 桌面快捷方式启动
3. GUI 自动弹出，无需打开浏览器

### Linux 安装

- 解压 `wukong-code_<version>_linux_amd64.tar.gz`
- 运行 `./install.sh` 安装到应用菜单；`./install.sh --uninstall` 卸载

### 首次使用

1. 启动后默认进入仪表盘，点击 **开始会话** 或左侧 **会话**
2. 点击左下角 **⚙ 设置**
3. 点击 **新增模型**，选择 API 格式（OpenAI 兼容 / Responses / Anthropic / Ollama）
4. 填写 `Base URL` / `API Key` / `Model`，按需配置备用 Provider 与权限模式
5. 保存并点击 **应用** 切换为当前模型
6. 回到会话输入问题即可开始；写文件 / 执行敏感命令时会弹出审批卡片

> ⚠ 程序默认不包含任何 API Key / Base URL，需自行配置。

---

## 🧭 架构概览

```
┌──────────────────────────────────────────────────────────────────────┐
│ 入口层        单实例 / 孤儿回收 / 日志 / 崩溃取证 / Worker 分发          │
├──────────────────────────────────────────────────────────────────────┤
│ 表现层 GUI    PySide6 主窗口 + 6 视图 + 弹窗面板 + QWebEngineView 渲染  │
│               运行时门面 / AsyncRunner / QtChatController              │
├──────────────────────────────────────────────────────────────────────┤
│ 应用核心      ChatBridge（会话生命周期、流式循环、工具编排、压缩续接）    │
│               ChatController 协议（emit 事件 → 宿主）                  │
├──────────────────────────────────────────────────────────────────────┤
│ 领域服务      工具执行 / Agent / 上下文 / 记忆 / 技能 / 进化 /           │
│               安全测试 / 任务状态 / 会话恢复                            │
├──────────────────────────────────────────────────────────────────────┤
│ 基础设施      LLMClient + Provider 适配 / 熔断 / 重试 │ MCP 客户端      │
│               沙箱 / 路径策略 / 命令安全 / 存储 / 日志 / Trace / 产物    │
└──────────────────────────────────────────────────────────────────────┘
```

- 核心通过 `ChatController` 协议与界面解耦，不直接依赖 Qt；事件总线无 Qt 依赖，可独立测试
- 数据权威源：会话库（会话消息）、任务库（任务 / Worker / 用量 / 后台进程）、记忆库（经验 / 会话记忆）
- 进程模型：Qt 主线程（界面）+ 后台 asyncio 线程（流 / 工具 / Worker）+ 独立子进程（命令 / 沙箱 / MCP / POC）
- 失败安全：探测、遥测、归档、进化等旁路异常不影响主链路；安全策略默认拒绝

---

## 🧩 模块划分

| 模块 | 职责 |
|---|---|
| 入口与生命周期 | 单实例互斥、孤儿后台进程回收、日志与崩溃取证、冻结态 Worker 分发、沙箱后端探测 |
| 界面层 | 主窗口、6 个视图、审批 / 设置 / 管理 / 任务 / 产物面板、Markdown 渲染与流式卡片 |
| 对话编排 | 会话生命周期、流式循环、工具批处理、后台结果注入、上下文压缩续接、结算 |
| 工具系统 | 27 个内置工具、MCP 动态工具、延迟解锁、命令权限分级、输出预算与产物落盘 |
| 记忆与技能 | 双库记忆检索与脱敏、技能索引 / 路由 / 生命周期、经验提炼、工具批后召回 |
| 自我进化 | 会话复盘、错题库、提示词变体池、A/B 评估、审计与回滚 |
| 安全测试域 | 目标模型、覆盖矩阵、证据账本、攻击链、探测登记、范围拦截、Worker 派工治理 |
| 多 Agent | Worker 派生 / 巡查 / 停止、预算与墙钟、范围约束、结果契约与收割 |
| LLM 接入 | 多协议流式适配、Provider 熔断 / 重试 / failover、多 key、用量台账 |
| 安全与运行 | 路径策略、命令分类、沙箱、脚本预检、浏览器 MCP 安全策略、进程与单例管理 |
| 持久化 | 会话 / 任务 / 用量 / 记忆 / 产物索引 SQLite 库、schema 版本迁移 |
| 构建与分发 | Windows 安装包、Linux 分发包、内置 POSIX 模拟器、零运行时依赖 |

---

## 📦 平台与分发

- **Windows**：PyInstaller + NSIS 安装包，默认安装到当前用户目录，无需管理员权限
- **Linux**：PyInstaller tar.gz 分发包 + 应用菜单安装脚本
- **零运行时依赖**：无需安装 Python / Git；内置 POSIX 模拟器（纯 Python）在进程内执行 grep / awk 简版 / sed / head / tail / wc / find / 管道 / `$VAR` / 重定向等常用语法
- **可选增强**：Windows 已装 Git Bash 时可使用完整 bash 语义（环境变量 `WUKONG_PREFER_GITBASH=1`）
- **沙箱支持**：Linux bwrap / unshare；Windows Job Object（进程树 / 超时 / 内存限制）
- **隔离要求**：模型配置、会话、记忆、技能、日志与临时产物全部保存在本地数据目录，不上传到第三方服务（所配置的 LLM Provider 除外）

---

## 📜 许可

MIT License
