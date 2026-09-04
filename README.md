# Wukong Code

> 基于 **Python FastAPI** 的本地化 AI 编程助手，Web 界面直连大模型 API
> （OpenAI 兼容 / Anthropic Messages），支持多会话、流式输出、工具调用、
> MCP 协议、内置技能库与提示词预设，开箱即用。

![version](https://img.shields.io/badge/version-1.0.2-blue) ![python](https://img.shields.io/badge/python-3.10%2B-green) ![license](https://img.shields.io/badge/license-MIT-orange)

---

## 📑 目录

- [核心特性](#-核心特性)
- [快速开始](#-快速开始)
- [常见配置示例](#-常见配置示例)
- [提示词预设](#-提示词预设)
- [配置说明](#-配置说明)
- [项目结构](#-项目结构)
- [开发与打包](#-开发与打包)
- [许可](#-许可)

---

## ✨ 核心特性

### 💬 对话与界面
- **多会话管理**：左侧栏新建 / 切换 / 删除会话，上下文独立保存
- **流式输出**：大模型回复逐字推送，打字机效果
- **Markdown 渲染**：代码高亮、表格、列表、引用
- **深色主题**：Tokyo Night 暗色界面
- **四视图布局**：仪表盘 / 会话 / 漏洞管理 / 攻击链（按场景自适应）

### 🛠️ 工具调用
模型原生可调用以下工具（Function Calling）：
- **文件操作**：`read_file` / `edit` / `write` / `glob` / `grep` 五件套
- **命令执行**：`execute_command`（带权限分级，见下文）
- **联网搜索**：`web_search`（Bing + GitHub + CVE 库三源聚合）
- **任务跟踪**：`update_tasks`（多步任务实时进度面板）
- **记忆沉淀**：`read_memory` / `search_memory`（跨会话经验库）
- **技能加载**：`apply_skill`（加载专业攻击技能到上下文）

### 📚 内置技能库
`data/skills/` 内置 **152 个专业技能**，覆盖：
- 渗透测试：SQL 注入 / XSS / SSRF / 反序列化 / SSTI / 文件上传 / 命令注入
- 内网与 AD 域：NTLM Relay / Kerberoasting / 委派攻击 / ACL 滥用
- API 安全：JWT 滥用 / BOLA / 认证绕过 / 越权
- 二进制与逆向：反调试绕过 / V8 利用 / 内存保护绕过
- AI 安全：AI/ML 安全、对抗样本
- 加固与防御：WAF 绕过 / 401-403 绕过 / 请求走私

### 🔌 MCP 协议支持
通过 `data/mcp.json` 配置 MCP 服务端，支持 **stdio** 和 **URL** 两种模式，
可对接 Kali Tools / Yakit / Chrome 等外部能力。

### 🛡️ 安全机制
- **命令权限分级**：
  - 只读命令（`ls` / `cat` / `grep` 等）→ 自动放行
  - 写操作（`>` / `>>` / REST PUT 等）→ 弹窗审批
  - 破坏性命令（删根目录 / 清库 / fork 炸弹等）→ 硬拦截
- **文件落盘审批流**：`edit` / `write` 操作走 diff 预览 → 用户确认 → 落盘
- **敏感信息脱敏**：API Key / Bearer Token 在日志中自动脱敏
- **可配置策略**：支持 `normal` / `approve_all` / `yolo` 三种模式

### 💾 数据持久化
- **配置**：`data/config.json`（API 凭证、端口、工作区、权限模式）
- **会话**：`data/sessions/`（每会话独立 JSON 文件）
- **提示词**：`data/prompts.json`（用户自定义预设）
- **技能**：`data/skills/<name>/SKILL.md`（技能描述与触发规则）
- **记忆库**：`data/memory/*.md`（跨会话经验沉淀，自动向量化检索）
- **日志**：`log/`（按日期滚动，含 HTTP / 工具 / 错误全量记录）

---

## 🚀 快速开始

### 安装包

1. 下载 `WukongCode-Setup-1.0.2.exe`
2. 双击安装，从开始菜单启动
3. 浏览器自动打开 `http://localhost:9090`

### 首次使用

1. 浏览器打开 `http://localhost:9090`
2. 点击左侧 **⚙ 设置** 按钮
3. 选择 API 格式（**OpenAI 兼容** 或 **Anthropic**）
4. 填写 `Base URL` / `API Key` / `Model`
5. 可选：点击"探测模型列表"自动发现可用模型
6. 保存后即可开始聊天

> ⚠️ 当前配置为空，API Key / Base URL / Model 需自行填写。

---

## 📋 常见配置示例

| 厂商 | API 格式 | Base URL | Model 示例 |
|------|----------|----------|-----------|
| OpenAI | OpenAI 兼容 | `https://api.openai.com/v1` | `gpt-4o` |
| DeepSeek | OpenAI 兼容 | `https://api.deepseek.com/v1` | `deepseek-chat` |
| 通义千问 | OpenAI 兼容 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |
| 智谱 GLM | OpenAI 兼容 | `https://open.bigmodel.cn/api/paas/v4` | `glm-4` |
| Anthropic | Anthropic | `https://api.anthropic.com` | 请填写 Anthropic 模型名 |
| Ollama 本地 | OpenAI 兼容 | `http://localhost:11434/v1` | `llama3.2` |

---

## 🎯 提示词预设

用户可在设置面板中添加 / 编辑 / 删除**自定义**提示词预设，存储在
`data/prompts.json`；该文件不包含内置条目，可安全备份、迁移或清空而不影响
默认行为。

---

## ⚙️ 配置说明

### 端口

默认 `9090`，可在设置面板或 `data/config.json` 中修改 `port` 字段。

### 权限模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| `normal` | 只读放行 / 写操作审批 / 危险硬拦 | 默认，日常使用 |
| `approve_all` | 所有命令一律弹审批 | 严格审计 |
| `yolo` | 全部自动放行（危险模式仍硬拦） | 自动化批处理 |

---

## 📜 许可

MIT License — 详见 [LICENSE.txt](LICENSE.txt)
