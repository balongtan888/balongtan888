# balongtan888

个人 GitHub 主页。

本账号所有项目统一采用 [MIT + NO CLAUDE License（MITNC-1.0）](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)：MIT 风格授权，明确排除 Anthropic / Claude 及相关主体；源码可用（Source Available）协议，非 OSI 标准开源许可，非 Non-Commercial。

## 项目

- [mechanical-3d-modeling](https://github.com/balongtan888/mechanical-3d-modeling) — **Mechanical 3D Modeling（机械三维建模）**：纯 Rust 写的 AI 原生机械三维 CAD，一个二进制同时提供 CLI 与 MCP stdio 服务。可读 STEP / IGES / SolidWorks / CATIA V5 / Siemens NX 及 STL / OBJ / PLY / 3MF，支持精确测量、转网格、版本对比、JSON 配方参数化建模（含渐开线直齿齿轮）并导出 STEP。MITNC-1.0。
- [forgepilot](https://github.com/balongtan888/forgepilot) — **ForgePilot**：开源 AI 硬件自动化与 Computer Use 集成项目（纯 Rust）：用统一的集成清单、设备适配器与工作流，把开源 AI Agent、桌面/浏览器自动化、固件刷写和网络设备运维工具接入可本地运行的自动化体系。MITNC-1.0。
- [evoerp](https://github.com/balongtan888/evoerp) — **EvoERP**：纯 Rust 写的 AI 原生开源 ERP 底座（业务语义层 + AI 统一控制层 + 业务编排层），一个二进制同时提供 CLI 与 MCP stdio 服务。7 个业务实体、10 个带 JSON Schema 的标准操作、原子执行的 JSON Plan（支持 dry-run 与 `$last` 占位符）、19 个 MCP 工具，并可用任意 OpenAI 兼容模型把自然语言变成可执行计划。MITNC-1.0。
- [ContactPilot](https://github.com/balongtan888/ContactPilot) — **ContactPilot**：纯 Rust 写的 AI 智能联系人管理与 Computer Use 自动化工具：通过 OCR / MCP / ADB 读取微信联系人，用规则 + 可选 LLM 生成统一备注（姓名-公司-职位）和标准标签，经用户确认后批量执行备注/标签/权限任务，全程审计、可回读验证、可备份恢复。MITNC-1.0。
- [agentbridge](https://github.com/balongtan888/agentbridge) — **AgentBridge**：纯 Rust 写的开源智能体桥接：把本机或服务器上的 AI Agent（Codex CLI、Claude Code、OpenCode / Gemini / Qwen 等 ACP Agent、自定义 CLI）安全接到手机浏览器，扫码配对后即可新开会话、实时看输出、审批工具调用、中断任务、浏览文件与 Git Diff，支持设备级认证。MITNC-1.0。
- [orbicrew](https://github.com/balongtan888/orbicrew) — **OrbiCrew**：开源统一多智能体控制、调度与协作工作台（全程 Rust：Axum + Tokio + SQLx 后端，纯 Rust → WebAssembly 前端，无 npm/JS 框架）。把 Codex、Claude Code、豆包、通义千问、WorkBuddy、OpenCode、MCP、A2A 及自定义 Agent 统一接入、统一调度、统一协作、统一观测。MITNC-1.0。
