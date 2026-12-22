# WeCom Auto Ops — 企业微信官方 CLI 与智能机器人全自动办公部署套件

面向 AI Agent（**Antigravity / OpenAI Codex / Claude Code**）的企业微信全自动办公轻量引导与安全守则套件：一键对接企业微信官方开源 CLI（[`@wecom/cli`](https://github.com/WecomTeam/wecom-cli)）与官方统一技能包（[`WecomTeam/wecom-unified`](https://github.com/WecomTeam/wecom-unified)），并支持配合官方 [`@wecom/aibot-node-sdk`](https://www.npmjs.com/package/@wecom/aibot-node-sdk)（WebSocket 长连接，无需公网 IP）实现实时消息接收与流式自动回复。

> 本仓库不重复搬运企业微信官方源码或二进制，所有安装均指向企业微信官方开源仓库与 npm 官方包，零私有数据、零硬编码密钥。

---

## 一、官方覆盖的 13 大办公能力（`WecomTeam/wecom-unified`）
- **消息**：向机器人最近对话过的单聊/群聊主动推送 Markdown、图片、文件、语音、视频消息
- **邮件**：发送、回复、转发、检索及读取邮件正文
- **文档与管理**：在线文档新建/导入/读写、文档搜索、重命名与权限管理
- **表格与智能文档**：在线表格（CSV/Excel 导入与读写）、智能表格（子表/字段/记录/视图/图表）、智能文档
- **在线 PPT**：生成、编辑与导入本地 `.ppt/.pptx`
- **待办 / 日程 / 会议**：待办全生命周期管理、多成员闲忙查询与会议室预订、预约会议及**读取会议纪要与转写原文**
- **微盘 / 通讯录**：微盘文件检索/上传/下载，按姓名/拼音/别名查成员

### 进阶实时监听（无需公网 IP）
如需在本地/内网电脑实时接收用户在单聊或群聊中 `@机器人` 的指令并触发 Agent 自动执行，可结合企业微信官方智能机器人 **WebSocket 长连接模式**（`wss://openws.work.weixin.qq.com` + `@wecom/aibot-node-sdk`），免公网 IP、免域名备案与消息手动加解密。

### 能力边界说明（实事求是）
- **OA 审批**：当前 `WecomTeam/wecom-unified` 13 大模块聚焦协作办公，未覆盖原生 OA 审批提交；如需审批自动化，需企业微信管理员额外在企微后台通过自建应用 OpenAPI 授权接入。
- **个人私聊边界**：智能机器人与官方 CLI 遵循企业微信安全隔离策略，仅处理机器人会话、群内 `@机器人` 及已授权对象，不越权冒充员工本人读写他人私聊。

---

## 二、快速使用

### 方式 1：一键交给 Agent 自动安装（推荐）
将 [`PROMPT_INSTALL.md`](PROMPT_INSTALL.md) 里的完整提示词直接发给目标电脑上的 Antigravity / Codex / Claude Code，它会自动完成环境核验、官方 `wecom-unified` 技能与 `@wecom/cli` 安装、引导扫码/凭证授权、只读验收并装好安全守则。

### 方式 2：手动安装
前置条件：Node.js `>= 18`（支持 Windows x64 / macOS / Linux）。

```bash
# 1. 安装企业微信官方统一 Skill 套件（自动适配主流 Agent 平台）
npx skills add WecomTeam/wecom-unified -y -g

# 2. 安装企业微信官方 CLI
npm install -g @wecom/cli

# 3. 核验安装与初始化授权（按终端引导完成扫码/凭证绑定）
wecom-cli --version
wecom-cli auth init
```

最后将本仓库的 [`SKILL.md`](SKILL.md) 复制到 `~/.agents/skills/wecom-auto-ops/SKILL.md` 并重启 AI 客户端。
