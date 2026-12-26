# omp 配置（`~/.omp`）

[English](README.md) | **简体中文**

本仓库对终端编程代理 [oh-my-pi（omp）](https://github.com/can1357/oh-my-pi) 的用户级配置做版本管理。仓库直接位于 omp 的默认配置根目录 `~/.omp`，omp 原地读取其中的文件；`agent/` 是当前生效的 agent 目录（可用 `omp config path` 查看）。配置面向 **omp 19.8**，由 Tern 安装和更新（`~/.local/bin/omp`）。

Git 只跟踪手工维护的文件：设置、模型路由、提示词文件、一个自定义子代理（subagent）、一个事件 hook、一个自定义工具、技能（skill）、插件清单以及自托管记忆服务。运行时状态和可重新安装的文件由 `.gitignore` 排除：SQLite 数据库（`agent.db`、`history.db`、`models.db` 等）、会话、blob、缓存、日志、记忆、worktree（`wt/`）、browser-relay 扩展、`solidcraft-*` 技能以及所有 `node_modules/`。

文中引用的默认值来自 omp 19.8.14 的设置 schema，通过在空 agent 目录上运行 `omp config list --json` 读取。

## 目录

- [仓库结构](#仓库结构)
- [新机器部署](#新机器部署)
- [agent/agents/fixer.md](#agentagentsfixermd)
- [agent/hooks/post/webhook-notifier.ts](#agenthookspostwebhook-notifierts)
- [agent/rules/lark-cli-tool.md](#agentruleslark-cli-toolmd)
- [agent/skills/](#agentskills)
- [agent/tools/lark-cli.ts](#agenttoolslark-clits)
- [AGENTS.md / APPEND_SYSTEM.md / RULES.md](#agentsmd--append_systemmd--rulesmd)
- [agent/config.yml](#agentconfigyml)
- [agent/models.yml](#agentmodelsyml)
- [browser-relay/extension/](#browser-relayextension)
- [plugins/](#plugins)
- [其他文件](#其他文件)
- [检查生效配置](#检查生效配置)

## 仓库结构

| 路径 | 用途 |
|---|---|
| `agent/config.yml` | 全局设置：模型角色、工具、子代理、记忆、界面 |
| `agent/models.yml` | 自定义 provider、网关路由与模型元数据 |
| `agent/AGENTS.md` | 用户级上下文：项目目录地图 |
| `agent/APPEND_SYSTEM.md` | 追加到系统提示词末尾的内容：语言与工程偏好 |
| `agent/RULES.md` | 随每次请求发送的常驻规则：密码输入与确认安全 |
| `agent/agents/fixer.md` | 自定义子代理 `fixer` |
| `agent/hooks/post/webhook-notifier.ts` | 在运行结束或需要用户操作时发送 webhook 的扩展 |
| `agent/rules/lark-cli-tool.md` | 引导 `lark-*` 技能改用 `lark_cli` 工具的规则 |
| `agent/tools/lark-cli.ts` | 封装飞书/Lark CLI 的自定义工具 `lark_cli` |
| `agent/skills/` | 七个受跟踪的技能 |
| `agent/feishu-safe.yml` | 处理飞书事务时按需启用的设置覆盖层（overlay） |
| `agent/mcp.json` | MCP 服务器：GPU Roster、Blender、BOSS 直聘、Figma、SolidCraft、Himalaya |
| `agent/usage-sources.json` | `omp-usage` 插件的额度来源 |
| `agent/.clawhub/lock.json` | `easyeda-api` 技能的 ClawHub 安装锁 |
| `browser-relay/extension/` | 由 `omp browser-relay install` 生成的 Chrome 扩展（已忽略） |
| `plugins/` | 插件清单、Bun 锁文件与启用状态 |
| `marketplaces.json` | 已登记的插件市场（`anthropics/claude-plugins-official`、`233Official/omp-extensions`） |
| `hindsight/` | Hindsight 记忆服务的 Docker Compose 文件，以及 Mnemopi → Hindsight 迁移工具 |
| `openai-analysis.md` | Artificial Analysis 基准笔记：GPT-5.6 Luna/Sol 各推理档位的成本、耗时与得分 |
| `package.json`、`tsconfig.json`、`bun.lock` | 编辑 `.ts` 文件所需的 TypeScript 类型（`@oh-my-pi/pi-coding-agent`、`@types/bun`） |
| `puppeteer/package.json` | 位于 Puppeteer 下载的 Chrome（`puppeteer/chrome/`，已忽略）旁的空清单 |

## 新机器部署

1. 安装 omp 19.8.14 或更高版本，并把本仓库克隆到 `~/.omp`。
2. 导出配置引用的凭据：

   | 变量 | 使用方 |
   |---|---|
   | `AMINOS_API_KEY` | `agent/models.yml` 中的 `anthropic` provider |
   | `SUPRANETT_API_KEY` | `openai-codex` provider |
   | `STUDIO26F_API_KEY` | `cpa-office-wdkig` provider；`hindsight/compose.yaml` 中 Hindsight 使用的 LLM |
   | `FIGMA_API_KEY` | `figma` MCP 服务器 |
   | `AMINOS_CPA_KEEPER_PASSWORD`、`STUDIO26F_CPA_KEEPER_PASSWORD`、`SUPRANETT_CPA_KEEPER_PASSWORD` | 可选；`agent/usage-sources.json` 中的额度来源 |
   | `OMP_SESSION_WEBHOOK_URL`、`OMP_SESSION_WEBHOOK_TOKEN` | 可选；启用 [webhook-notifier](#agenthookspostwebhook-notifierts) |
   | `EDGEONE_API_KEY` | 可选；`zhuque` 技能调用 EdgeOne Makers 时使用 |

   provider 的 `apiKey` 所指的环境变量未设置时，omp 会把变量名本身当作密钥使用，因此要在启动 omp 之前导出这些变量。
3. 启动记忆服务：`docker compose -f ~/.omp/hindsight/compose.yaml up -d`。服务未运行时，Hindsight 的 recall 与 retain 会因 `ECONNREFUSED` 失败，会话照常进行但没有记忆。
4. 重新安装插件（`plugins/node_modules/` 不受 Git 跟踪）：

   ```bash
   omp plugin install github:ParticleG/omp-keysmith
   omp plugin install github:ParticleG/china-targeted-resume-plugin
   ```

   `omp-session-board` 与 `omp-usage` 链接自本地目录，需要用 `omp plugin link <path>` 重新链接（见 [plugins/](#plugins)）。
5. 安装 EasyEDA 桥接依赖：`cd ~/.omp/agent/skills/easyeda-api && npm install`。
6. 安装 browser-relay 扩展：`omp browser-relay install`（见 [browser-relay/extension/](#browser-relayextension)）。
7. 安装 MCP 服务器的前置程序。缺少可执行文件时，omp 会为该服务器记录 `MCP tool load failed`，并在没有其工具的情况下继续启动。
   - `blender`：`uv`（提供 `uvx`）
   - `boss-agent-cli`：位于 `~/.local/bin/boss-mcp` 的程序
   - `figma`：Node.js（`npx`）
   - `himalaya`：Node.js，以及 `~/.local/share/himalaya-mcp/` 下的 `himalaya-mcp`
   - `solidcraft`：`/usr/bin/solidcraft-cli`
   - `gpu-roster`：无需本地程序，通过 OAuth 登录
8. 可选：使用 SolidCraft 时，从与已安装的 `solidcraft-cli` 版本对应的上游标签复制技能：

   ```bash
   git clone --depth 1 --branch v0.73.0 https://github.com/tangency-labs/solidcraft /tmp/solidcraft
   cp -r /tmp/solidcraft/skills/solidcraft-{modeling,editing,checking,mechanisms,sheetmetal} ~/.omp/agent/skills/
   ```

9. 可选：为编辑器中的 `.ts` 类型检查安装依赖：`cd ~/.omp && bun install`。

## agent/agents/fixer.md

`fixer` 是一个自定义子代理。omp 扫描 `agent/agents/*.md`，并把其中的 agent 与内置 agent 一起提供给 `task` 工具。`fixer` 面向需求明确、范围有界的工作：编写或更新测试、机械式重构（重命名、模式替换），以及把已知改动应用到多个文件。

| Frontmatter | 值 | 作用 |
|---|---|---|
| `name` | `fixer` | `task` 调用中使用的 agent 名称（`"agent": "fixer"`） |
| `description` | “Fast execution specialist …” | 显示在 `task` 工具的 agent 列表中，父模型据此挑选 agent |
| `model` | `[pi/smol]` | `pi/` 是角色别名的旧前缀（等同 `@smol`），因此模型经由 `smol` 角色解析（当前生效的 `claude-best` 预设下为 `claude-opus-5-6:low`） |
| `thinkingLevel` | `low` | 声明的推理档位。由于开启了 `task.enableEffort`，调用方为单个任务传入的 `effort`（`lo`/`med`/`hi`）在启动时优先 |
| `spawns` | `[scout]` | `fixer` 可以再启动的 agent：内置的只读探索 agent `scout`，用于在任务中查找代码 |

Markdown 正文就是该 agent 的系统提示词：拥有完整工具权限；只处理指派的目标及其直接相关的调用点或测试；输出简洁、不附工具记录；先做窄范围查找再读取所需片段；优先修改已有文件；除非明确要求，不新建 Markdown 文件或 mock；需求不清时提问而不是猜测；坚持到任务完成。

**为什么这样设计：** 有界的机械性工作不需要主模型。把它交给 `smol` 角色（`low` 档位的 Claude Opus 5.6），可以把运行在 `gpt-6.2-astra:xhigh` 上的默认 `task` agent 留给开放性工作。

## agent/hooks/post/webhook-notifier.ts

一个 omp 扩展模块：在 agent 运行结束或会话等待用户操作时发送 webhook。omp 会把 `agent/hooks/pre/` 与 `agent/hooks/post/` 下所有 `.ts`/`.js` 工厂函数通过扩展管线加载；目录名只是发现用的元数据。该工厂用 `pi.on(...)` 订阅生命周期事件，是纯粹的被动观察者：从不阻塞或修改事件，从不执行工具，也从不读取消息正文或凭据文件。它基于 omp 18.12.6 编写，只发送第 2 版负载。

### 事件

| 事件 | 发送时机 | `status` |
|---|---|---|
| `omp.run_finished` | 一次 agent 运行结束，且没有待续的回合或后台任务 | `completed`、`failed`、`aborted` 或 `unknown` |
| `omp.action_required` | 在交互式界面中，工具审批提示、计划评审或 `ask` 调用出现 150 ms 后仍未处理 | `action_required` |

- 状态取自最后一条助手消息的停止原因（`stop` → `completed`，`error` → `failed`，`aborted` → `aborted`）。自动重试期间，结果会等待重试结论；重试失败则报告 `failed`。
- 正常完成的子代理运行不会单独发送，而是出现在根运行的 `subagentTimeline` 中；失败、中止或状态未知的子代理结束会单独发送。
- 切换会话、分支或树导航、退出以及 24 小时过期，都会以 `unknown` 状态关闭未结束的运行，并在 `cycle.reasons` 中记录原因。
- 无界面（headless）会话只为等待时间线记录交互，从不发送 `action_required`。

### 配置

| 变量 | 必需 | 含义 |
|---|---|---|
| `OMP_SESSION_WEBHOOK_URL`（后备 `ONEBOT_WEBHOOK_URL`） | 是 | `http`/`https` 地址，不得包含用户凭据、查询串或片段 |
| `OMP_SESSION_WEBHOOK_TOKEN`（后备 `ONEBOT_WEBHOOK_TOKEN`） | 是 | Bearer 令牌，最长 4096 字符，不含换行 |
| `OMP_SESSION_WEBHOOK_TIMEOUT_MS`（后备 `ONEBOT_WEBHOOK_TIMEOUT_MS`） | 否 | 单次尝试超时，100–30000 之间的整数，默认 5000 |
| `OMP_SESSION_WEBHOOK_INSTANCE` | 否 | 写入负载 `instance` 字段的标签 |

URL 或令牌缺失、无效时，模块记录 `configuration_missing` 或 `configuration_invalid`，不发送任何内容。

### 请求与负载

每条通知都是带 JSON 正文的 `POST` 请求，请求头为 `Authorization: Bearer <token>`、`X-OMP-Event: <event>` 和 `User-Agent: omp-webhook-notifier-v2`，不跟随重定向。

```json
{
  "event": "omp.run_finished",
  "version": 2,
  "id": "6f1c0d2e9a8b4c7d5e3f1a2b3c4d5e6f",
  "emittedAt": "2026-11-02T07:41:39.183Z",
  "session": { "ref": "<hmac>", "scope": "root", "name": "Fix login bug", "cwdName": "my-app" },
  "cycle": {
    "ref": "<random>", "timeBasis": "receipt_monotonic", "partial": false, "reasons": [],
    "startedAt": "2026-11-02T07:40:18.001Z", "endedAt": "2026-11-02T07:41:39.183Z", "durationMs": 81182,
    "model": "openai-codex/gpt-6.1-sol", "thinking": "max"
  },
  "status": "completed",
  "subagentTimeline": { "version": 1, "items": [] },
  "userWaitTimeline": { "version": 1, "intervals": [] }
}
```

- `session.scope` 为 `root`、`subagent` 或 `unknown`；omp 提供 agent 名称时，`session.agent` 会携带它。
- `omp.action_required` 额外包含 `interaction: { ref, kind }`，`kind` 为 `approval`、`plan_review` 或 `ask`。
- 只有根运行的 `omp.run_finished` 携带两条时间线（上例已省略内容）：各子代理片段的偏移、时长、模型与推理档位，以及用户等待区间。每条最多 64 项，体积上限分别为 23 KiB 和 11 KiB；`partial`、`partialReasons`、`truncated` 标记观测缺口。
- `cycle.partial` 与 `cycle.reasons`（`missing_start`、`session_changed`、`shutdown`、`expired`、`capacity`、`unpaired_interaction`、`incomplete_metadata`、`clock_changed`）标记不完整的观测。

### 投递

- 有界队列最多 64 个任务，同时最多 2 个请求在途。
- 遇到 HTTP 429、5xx、超时和网络错误时最多尝试 3 次。第一次失败后等待 250 ms，第二次失败后等待 1 s；若 429 的 `Retry-After` 更长则采用它（上限 5 s）。其他 4xx 不重试。
- 重试会复用同一个 `id`，接收端应把 `id` 当作幂等键。
- 若用户在发送前已经处理了交互，对应的 `action_required` 通知会被丢弃。
- 结果以带 `category` 的 `OMP webhook` 警告写入日志。接收端以 `{"code": 0, "message": "ok", "data": {"delivered": true, "retryable": false}}` 表示成功；模块还识别 `message: "skipped"`（`data.skip_reason` 为 `idempotency_replay` 时记为 `replayed`，`data.skipped` 为 `true` 时记为 `policy_skipped`）、`partial_delivery` 和 `partial_failure`。超过 8 KiB 的响应正文不会被解析。

### 隐私

- 会话与 agent 标识替换为 HMAC-SHA256 摘要，密钥是每个进程随机生成的盐，因此不同 omp 进程之间的引用无法关联。
- 文本字段会去除 ANSI 与控制字符并截断（96 字符；模型 id 为 128），看起来像 URL 或文件系统路径的值会被丢弃。工作目录只发送目录名。
- 不包含消息文本、工具参数或凭据。

## agent/rules/lark-cli-tool.md

用户级规则文件，omp 会扫描 `agent/rules/*.md`。它规定 `lark-*` 技能应如何调用飞书/Lark CLI：

- `lark-*` 技能需要运行 `lark-cli` 时，调用自定义工具 `lark_cli`（[agent/tools/lark-cli.ts](#agenttoolslark-clits)）；
- 在 `args` 中传入 argv 词元，不带 `lark-cli` 可执行文件名，也不做 shell 转义；
- 不通过 Bash、Eval、Task 或生成的脚本运行 `lark-cli`；
- 保持固定的 `omp-user` profile 与用户身份；
- 读命令可自动批准，写命令需要审批，高风险写操作仍由 CLI 自身策略拦截。

`lark-*` 技能本身位于 `~/.agents/skills/`，不在本仓库中。

frontmatter 设置了 `alwaysApply: true`，因此 omp 会把完整正文注入每个系统提示词的 `<generic-rules>` 块，主会话与子代理都会收到（该规则没有 `agents` 过滤）。既没有 `alwaysApply`、`description`，也没有触发条件的规则文件，模型永远看不到。

## agent/skills/

omp 扫描每个 `agent/skills/<name>/SKILL.md`，在系统提示词中列出技能名称和描述；任务匹配时，模型通过 `skill://<name>` 读取完整内容。

| 技能 | 用途 | 触发条件 | 内容与依赖 | 来源 |
|---|---|---|---|---|
| `anti-ai-foolish` | 中文公众号/自媒体长文发布前的“AI 味”终检 | 仅在用户明确要求去AI味/降AI率、发文前终检，或稿件被腾讯朱雀标记、被微信打回时使用；不用于一般润色、小说、学术、法律或英文文本 | `scripts/preflight.py`：六道硬门槛（冒号、破折号、直引号均为 0；概念引用腔与疑问句各不超过每千字 3 处；无小节标题）加 Z 分；`scripts/scanner.py`：13 个规则库共 1,108 条规则，每条都用 52 个带朱雀标签的片段做过 A/B 测试；`scripts/abtest.py`：重新验证。流程：机械预检 → 三项人工判断 → 分块“七刀手术” → 复检，最后分块送朱雀检测（目标 ≤ 0.40）。仅需 Python 3.8+ 标准库，完全离线 | v0.1.0，来自 skillhub.360.com（`forrestneo/anti-ai-foolish`），MIT |
| `codemap` | 为陌生仓库生成分层的 `codemap.md` 文档 | 仅在明确要求梳理或记录代码库时使用（开销大） | `scripts/codemap.mjs`（`init`、`changes`、`update`）把文件哈希保存在 `.slim/codemap.json`（会迁移旧的 `.slim/cartography.json`）；每个目录由一个 task agent 撰写该目录的 `codemap.md`；根目录的总图汇总各目录；在项目的 `AGENTS.md` 中加入 `## Repository Map` 小节。需要 Node.js | — |
| `easyeda-api` | 嘉立创EDA（EasyEDA Pro）API 参考与实时控制 | “嘉立创EDA，启动！”、“EDA，启动！”，或 EasyEDA、PCB、原理图、封装等关键词 | API 参考（120 个类、62 个枚举、70 个接口、19 个类型别名）、文档源码格式规范（工程、原理图、PCB）、扩展开发指南；`scripts/bridge-server.mjs` 是 WebSocket 桥接服务，占用 49620–49629 中第一个空闲端口，在已连接的嘉立创EDA 窗口内执行 JavaScript。需要 Node.js 18+、`npm install`（`ws`）以及嘉立创EDA 中的 `run-api-gateway` 扩展。桥接服务会在打开的设计中执行任意代码：先备份工程，用完即停 | v1.1.3，来自 ClawHub（`yanranxiaoxi/easyeda-api`） |
| `glab` | 正确、非交互地使用 GitLab CLI | 任何 GitLab 操作 | issue、MR、CI 速查；评论与线程回复；`glab api` 占位符及 `-f`/`-F`/`--form`/`--input` 的语义；常见错误（会打开编辑器的参数、`glab ci retry` 接收 job ID、`mr create` 必须带 `--push`） | 随 GitLab CLI 分发（`gitlab-org/cli`） |
| `gpu-roster` | GPU 机器的预约、手动使用记录与每台机器的任务 | 查看 GPU 排期或运行状态、寻找空闲时段，或修改预约、使用记录、任务时 | `agent/mcp.json` 中 `gpu-roster` MCP 服务器的使用说明：未注明时区的时间按北京时间处理，查空闲时要考虑所有用途的预约，每次写入前先经用户确认 | — |
| `simplify` | 保持行为不变的代码简化 | 理解行为之后，为提升可读性、降低复杂度时使用 | 五项原则（严格保持行为、遵循项目约定、清晰优于炫技、把握平衡、只改动相关范围）、四步流程与验证清单 | — |
| `zhuque` | 腾讯朱雀 AIGC 文本检测 | 用户想知道一段文本是否由 AI 生成、AI 率是多少（朱雀检测、检测AI率、AIGC检测、`/zhuque`），或想对比修改前后的 AI 率时使用；只检测，从不改写 | `scripts/detect.py` 把 `--text` 或 `--file` 输入发送给 EdgeOne Makers 模型 `@makers/zhuque-text`，输出 Markdown 报告：整体 AI 率（AI + 疑似 AI）、人工占比、置信度、分段标签（0 人工、1 AI、2 疑似 AI）以及被标记段落的全文；`--json` 返回原始响应，`--is-merge` 把全文作为一段评分。仅用 Python 标准库；密钥只从 `EDGEONE_API_KEY` 读取；调用消耗 Makers 免费额度（每月 50 万 token）。它把 `anti-ai-foolish` 需要手工粘贴的朱雀检测自动化了 | 改编自 `ZimingADR/zhuque-skill`（提交 `3da7558`），MIT |

会话中的技能列表还会出现本仓库不跟踪的技能：omp 从 `~/.agents/skills/` 加载的 `lark-*`、`humanizer-zh`、`github-review-pr` 等，以及 `agent/skills/` 中的五个 `solidcraft-*` 技能。后者是 [`tangency-labs/solidcraft`](https://github.com/tangency-labs/solidcraft) 的原样副本，与已安装的 SolidCraft 版本绑定，因此由 `.gitignore` 排除。

## agent/tools/lark-cli.ts

omp 在 `agent/tools/` 中发现的自定义工具工厂（`CustomToolFactory`）。它注册 `lark_cli` 工具（标签为 “Lark CLI”）；模型在 `bash` 中以 `lark_cli` 命令的形式调用它。

- **输入：** `{ "args": ["<root-command>", "…"] }`，至少一个 argv 词元。
- **执行：** 在会话工作目录中通过 `pi.exec` 运行 `lark-cli --profile omp-user <args…>`。不经过 shell，因此不存在转义、通配或命令拼接。返回去除首尾空白的 stdout 与 stderr；被取消或退出码非 0 时报错。

**执行前校验，不通过即拒绝：**

| 规则 | 目的 |
|---|---|
| 第一个词元必须是根命令，不能是选项 | 解析无歧义 |
| 禁止 `--profile` 与 `--profile=…` | profile 固定为 `omp-user` |
| 禁止 `--as bot` 与 `--as=bot` | 只允许用户身份 |
| 禁止根命令 `api`、`config`、`profile`、`update` 以及 `auth logout` | 飞书安全配置：不允许原始 API 调用、修改 CLI 配置（包括风控）、切换 profile、自我更新或登出 |

**审批等级（approval tier）。** 每次调用前，工具先运行 `lark-cli --profile omp-user <args…> --help`，读取 lark-cli 为该命令打印的 `Risk:` 行：

| `Risk:` 行 | omp 等级 |
|---|---|
| `read` | `read` |
| `write` | `write` |
| `high-risk-write` | `exec` |
| 缺失 | `auth check`、`auth qrcode`、`auth status`、`doctor`、`schema`、`skills list`、`skills read`、`whoami` 为 `read`，其余为 `exec` |

未通过校验的参数一律归为 `exec`。等级按参数列表缓存，直到进程结束；探测时会关闭 lark-cli 的更新提示与技能提示。

等级只在会弹出提示的审批模式下起作用。`config.yml` 没有修改 `tools.approvalMode`，保持默认的 `yolo`，所有等级都不询问直接执行；下文的 `feishu-safe.yml` 覆盖层切换到 `always-ask`，只有 `read` 命令无需确认。

**为什么这样设计：** 类型化的 argv 工具消除了 shell 注入和转义错误，固定了 profile 与身份，并让 lark-cli 自带的逐命令风险元数据驱动 omp 的审批提示，而不必手工维护白名单。

### agent/feishu-safe.yml

配套的覆盖层。omp 不会自动加载它，需要按进程启用：`omp --config ~/.omp/agent/feishu-safe.yml`。

| 设置 | 效果 |
|---|---|
| `tools.approvalMode: always-ask` | 只有 `read` 等级的调用无需确认 |
| `tools.approval.bash: prompt`、`tools.approval.eval: prompt` | shell 与代码执行一律询问 |
| `tools.approval.task: deny` | 禁止子代理：子代理以 `yolo` 模式无界面运行，会绕过审批提示 |
| `bash.patterns`：对 `*lark-cli*` 一律 `deny`（并单独拒绝 `config risk-control off` 与 `api`） | 所有飞书调用都必须经过 `lark_cli` |
| `secrets.enabled: true` | 文本发往模型 provider 之前，脱敏疑似密钥的环境变量值与凭据格式的令牌 |

## AGENTS.md / APPEND_SYSTEM.md / RULES.md

`agent/` 下的三个用户级提示词文件，加载方式各不相同：

| 文件 | omp 的加载方式 | 是否传给 `task` 子代理 | 内容 |
|---|---|---|---|
| `AGENTS.md` | 用户级上下文文件，渲染在主会话与 advisor 的项目说明 `<repo-rules>` 块中 | 否 | 按技术栈列出 `~/coding` 子目录（WebStorm：TypeScript/Vue/Angular/Bun 等，GoLand：Go，CLion：C++23/CMake/vcpkg，PyCharm：Python/FastAPI 等，OtherProjects：Tauri/Rust/Terraform/Docker 等，DataGrip：SQL，OfficeAddinProjects：Office.js/React，WritersideProjects：文档，26FStudioProjects：26F Studio/Techmino）；查找项目的规则（忽略大小写与分隔符、支持部分匹配、优先在对应技术栈目录查找、多个匹配时询问） |
| `APPEND_SYSTEM.md` | 原样追加在默认系统提示词与项目上下文之后，默认提示词保持完整 | 否 | 交互使用简体中文；代码、注释和项目文档使用英文；不翻译符号、命令、路径和配置键；遵循项目风格，与官方风格有实质冲突时先确认；Plan Mode 输出使用中文；工程范围规则：尊重明确决定、选择最简单的完整方案、只在有具体需求时加闸门或回退、移除 agent 自行添加的多余内容、保持兼容性契约、按比例验证、满足验收标准即停止 |
| `RULES.md` | 名为 `RULES` 的常驻 always-apply 规则：完整正文随每次请求发送，会话开始以及 `/new`、`/clear` 时重新读取，无法改成条件规则 | 是 | 需要输入密码的命令（`sudo`、`su`、`ssh`）只能在前台 `pty: true` 的 Bash 调用中运行；禁止 `sudo -S`；密码不得出现在命令、环境变量、管道、文件或日志中；没有 PTY 时停止；只能在同一个 PTY 调用中用 `sudo -v` 复用凭据；工具无法确定的破坏性操作、权限/安全、数据迁移、外部接口、架构方向与 UI/UX 取舍必须先确认；优先使用 `ask` 工具并给出 2–5 个选项 |

**为什么分成三个文件：** omp 建议把长期背景放进 `AGENTS.md`，把少量必须在长对话中保持可见的硬性要求放进 `RULES.md`。`APPEND_SYSTEM.md` 在默认提示词之上叠加偏好，而不是像 `SYSTEM.md` 那样替换它。`task` 子代理会丢弃 `AGENTS.md` 与 `APPEND_SYSTEM.md`，但保留 `RULES.md`，因此密码与确认相关的安全规则对委派任务同样有效。

## agent/config.yml

全局设置层。项目 `.omp/config.yml`、`--config` 覆盖层以及环境变量和 CLI 覆盖都位于它之上；上层的数组会整体替换而不是追加。本文件共设置 85 个键：52 个修改了内置默认值，33 个与默认值相同，用于在上游默认值变化时固定行为。

### 模型角色（`modelPresets`）

新会话从 `modelPreset` 指定的预设启动，当前为 `claude-best`。预设提供 `modelRoles` 与 `defaultThinkingLevel`；本文件没有在顶层设置这两项，因此没有预设生效时，omp 使用内置的角色默认值。用 `/modelpreset switch <name>` 切换预设。

| 角色 | 用途 | `claude-best` | `claude-budget` | `gemini-best` | `gpt-best` |
|---|---|---|---|---|---|
| `default` | 主对话模型 | `claude-opus-5-6:xhigh` | `claude-opus-5-6:high` | `gemini-4-neon:high` | `gpt-6.3-astra:high` |
| `task` | 使用 `task` 角色的 agent；通用 `task` 子代理由 `task.agentModelOverrides` 固定 | `claude-opus-5-6:auto` | `claude-opus-5-6:auto` | `gemini-4-neon:auto` | `gpt-6.3-astra:auto` |
| `plan` | Plan Mode | `claude-opus-5-6:max` | `claude-opus-5-6:xhigh` | `gemini-4-neon:xhigh` | `gpt-6.3-astra:max` |
| `slow` | 深度推理角色，属于模型切换循环（`smol` → `default` → `slow`） | `claude-opus-5-6:max` | `claude-opus-5-6:xhigh` | `gemini-4-neon:xhigh` | `gpt-6.3-astra:xhigh` |
| `advisor` | 审阅主回合的 advisor（`advisor.enabled`） | `claude-opus-5-6:xhigh` | `gpt-6.3-astra:max` | `gemini-4-neon:xhigh` | `gpt-6.3-astra:xhigh` |
| `commit` | 生成提交信息与更新 changelog（`omp commit`） | `claude-opus-5-6:high` | `claude-opus-5-6:medium` | `gemini-4-helium:xhigh` | `gpt-6.3-astra:medium` |
| `vision` | 图像分析，例如 `read screenshot.png?q=…` | `claude-opus-5-6:low` | `gpt-6.3-astra:medium` | `gemini-4-neon:medium` | `gpt-6.3-astra:medium` |
| `smol` | 快速廉价角色：prewalk 交接目标、`fixer` agent、增强语音改写、`tiny` 的指向目标 | `claude-opus-5-6:low` | `claude-opus-5-6:low` | `gemini-4-neon:medium` | `gpt-6.1-terra:xhigh` |
| `tiny` | 会话标题等后台工作 | `"@smol"` | `"@smol"` | `"@smol"` | `"@smol"` |
| `judge` | 判定调用（Eval 的 `judge()`、TTSR 的 `question` 规则） | `claude-opus-5-6:low` | `gpt-6.3-astra:medium` | `gemini-4-neon:medium` | `gpt-6.3-astra:medium` |
| `web` | `web_search` 工具的后端；无需密钥即可通过 Exa 的公共 MCP 端点使用（设置 `EXA_API_KEY` 或 `/login exa` 后改走 API）；回退链见 `retry.fallbackChains.web` | `web/exa` | `web/exa` | `web/exa` | `web/exa` |
| `defaultThinkingLevel` | 选择器未带 `:level` 后缀时使用的档位 | `xhigh` | `high` | `xhigh` | `xhigh` |

`claude-best` 的所有模型角色都用 Claude Opus 5.6，只调整档位。`claude-budget` 以较低档位使用 Opus 5.6，并把 `advisor`、`vision`、`judge` 交给 `gpt-6.3-astra`。`gemini-best` 使用 Gemini 4 Neon，`commit` 使用 Gemini 4 Helium；两个 id 都解析到内置的 `stencil` provider（omp pass）。`gpt-best` 使用 `gpt-6.3-astra`，`smol` 使用 `gpt-6.1-terra`。`task` 上的 `:auto` 让 omp 的分类器按回合选择档位，上限为 `providers.autoThinkingMaxEffort`。

未设置的角色保持内置解析：`memory` → `@tiny`，`widget` → 与 `smol` 相同，`image` → 内置图像优先级列表。`--smol`、`--slow`、`--plan` 参数和 `PI_*_MODEL` 环境变量可在单次运行中覆盖角色。

### 推理与模型路由

| 键 | 值 | 默认值 | 作用 | 原因 |
|---|---|---|---|---|
| `providers.autoThinkingMaxEffort` | `max` | `xhigh` | `:auto` 选择器（各预设的 `task` 角色与 `sonic` 覆盖项）的档位上限 | 允许分类器在它判定为特殊的回合使用 `max` |
| `providers.cacheRetention` | `long` | `auto` | 向支持的 provider 请求的提示词缓存保留时长 | 停顿较久后仍能命中缓存前缀 |
| `providers.cacheWarming` | `off` | `idle` | 开启时会在缓存条目即将过期前刷新它 | 会话空闲时不发送后台请求 |
| `modelProviderOrder` | `anthropic`、`openai-codex`、`antigravity`、`cpa-office-wdkig`、`stencil` | `[]` | 同一个裸模型 id 存在于多个 provider 时的优先顺序 | 裸 id 优先解析到 `agent/models.yml` 中经网关路由的 provider；内置的 `stencil` provider（omp pass）排在最后。`antigravity` provider 已注释掉，此项对它不起作用 |
| `retry.fallbackChains.web` | 18 个候选 | `{}` | `web` 角色失败或不可用时按序尝试的 `web/*` 搜索后端：Perplexity、Z.ai、TinyFish、Jina、Kagi、Tavily、Firecrawl、Brave、Kimi、Parallel、Synthetic、SearXNG、Startpage、DuckDuckGo、Ecosia、Google、Mojeek、public | 搜索逐级降级而不是直接失败：不可用的候选（例如缺少凭据）会被跳过 |

### 子代理

| 键 | 值 | 默认值 | 作用 | 原因 |
|---|---|---|---|---|
| `task.maxConcurrency` | `32` | 相同 | 同时运行的子代理上限 | 固定默认值；允许大范围并行 |
| `task.maxRecursionDepth` | `2` | `1` | 子代理可再派生子代理的层数 | 允许子代理委派查找工作，例如 `fixer` 启动 `scout` |
| `task.workerThreads` | `8` | `4` | 子代理工作线程上限；并发达到 9 个子代理时启用第一个 | 为大范围并行留出余量 |
| `task.agentModelOverrides` | `{sonic: "gpt-6.2-sol:auto", task: "gpt-6.2-astra:xhigh"}` | `{}` | 固定 `sonic` 与通用 `task` 子代理的模型，不随预设变化 | 这两类委派工作始终使用 Codex 模型 |
| `task.perCallModel` | `eval` | `off` | Eval 的 `agent()` 调用可用精确选择器指定模型，`task` 工具不可以 | 脚本化的并行任务仍可选择模型 |
| `task.autoParallel` | `suggest` | `off` | 由 `judge` 角色指出新提示中哪些部分可以并行 | 提示值得委派的工作 |
| `task.structured` | `false` | 相同 | 子代理忽略输出 schema，除非其定义主动启用 | 固定默认值 |
| `task.enableEffort` | `true` | `false` | 开放单个任务的 `effort` 参数（`lo`、`med`、`hi`） | 调用方可按子任务调整推理强度 |
| `task.enableLsp` | `true` | `false` | 子代理可以使用 `lsp` 工具 | 在委派的代码工作中，定义、引用和诊断信息值得额外的 token |
| `task.isolation.enabled` | `true` | `false` | 允许 `isolated: true` 的任务在克隆的 worktree 中工作，成功的改动再应用回来 | 多个子代理并行改代码时互不干扰同一份检出 |
| `isolation.backend` | `auto` | 相同 | 克隆后端：`apfs`、`btrfs`、`zfs`、`reflink`、`overlayfs`、`projfs`、`block-clone` 或 `rcopy` | 固定默认值；由 omp 选择可用的最佳后端 |
| `task.prewalk` | `false` | 相同 | 开启时，通用 `task` 子代理会在第一次编辑或写入时交接给 `smol` 角色 | 固定默认值；规划与编辑由同一个模型完成 |
| `task.agentAdvisor` | `{task: "on"}` | `{}` | 为通用 `task` 子代理配一个 advisor（`advisor` 角色） | 子代理无人值守地运行，审阅者能发现没人实时看到的错误 |
| `task.softRequestBudget` | `200` | 相同 | 每次子代理运行在收到收尾提醒前可发出的请求数，达到 1.5 倍时强制停止 | 固定默认值 |
| `task.softRequestBudgetNotice` | `true` | 相同 | 发送上述收尾提醒 | 固定默认值 |
| `task.showResolvedModelBadge` | `true` | `false` | 在任务组件中显示每个子代理实际使用的模型 | 角色别名、模型覆盖与回退会让实际模型不直观 |

### Advisor

| 键 | 值 | 默认值 | 作用 | 原因 |
|---|---|---|---|---|
| `advisor.enabled` | `true` | `false` | 由第二个 agent（`advisor` 角色，`claude-best` 下为 Claude Opus 5.6）审阅主回合并注入意见 | 对主 agent 的工作另做一次审阅 |
| `advisor.syncBacklog` | `"3"` | `off` | 待处理的审阅达到 3 条及以上时暂停主 agent，最长 30 秒 | 让意见在仍然相关时送达；上限避免长时间卡住 |
| `tier.advisor` | `inherit` | `none` | advisor 跟随主 agent 当前按模型家族设置的服务等级 | 开启 `/fast` 的会话会得到同样快的 advisor |

### 上下文与记忆

| 键 | 值 | 默认值 | 作用 | 原因 |
|---|---|---|---|---|
| `compaction.enabled` | `true` | 相同 | 自动维护上下文 | 固定默认值 |
| `compaction.methodOrder` | `[remote, handoff, spotlight, snapcompact, shake, smolscan, soft]` | `[remote, handoff, snapcompact, spotlight, shake, smolscan, soft]` | 依次尝试的压缩方法；不可用或失败时换下一个 | 与默认顺序的唯一区别是 Spotlight 先于位图归档（`snapcompact`） |
| `compaction.experimentalContextManagement` | `true` | `false` | 跨上下文窗口保留持久笔记与可搜索的原始历史（`context_notes`、`new_context`） | 切换上下文窗口后仍保留决策与进度 |
| `compaction.thresholdPercent` | `-1` | 相同 | 使用基于预留量的阈值；1M 窗口的模型在 690K token 时压缩 | 固定默认值 |
| `compaction.idleEnabled` | `true` | 相同 | 空闲会话超过 `compaction.idleThresholdTokens` 时压缩 | 固定默认值 |
| `compaction.idleThresholdTokens` | `690000` | `200000` | 触发空闲压缩的上下文大小 | 等于 1M 窗口模型的普通阈值，空闲压缩不会抢先触发；较小的窗口（如 `gpt-6.3-astra` 的 272K）达不到该值 |
| `compaction.idleTimeoutSeconds` | `600` | `300` | 空闲多久后压缩；使用 1 小时提示词缓存时，改为在缓存过期前执行 | 允许更长的停顿 |
| `spotlight.experiment.enabled` | `true` | `false` | 用 Stencil Spotlight 裁剪工具输出、排序查找结果并压缩上下文 | 减少工具输出的 token；`compaction.methodOrder` 中的 `spotlight` 依赖它 |
| `contextPromotion.enabled` | `false` | 相同 | 溢出时切换到模型的 `contextPromotionTarget` | `models.yml` 没有设置 `contextPromotionTarget`；溢出由压缩处理 |
| `memory.backend` | `hindsight` | `off` | 远程 Hindsight 记忆：`recall`、`retain`、`reflect` 工具，以及自动召回与保存 | 跨项目共享的长期记忆，由 `hindsight/` 中的本地容器提供 |
| `hindsight.apiUrl` | `http://127.0.0.1:8888` | `http://localhost:8888` | Hindsight 地址 | 与 `hindsight/compose.yaml` 一致：端口只发布在 IPv4 回环地址上 |
| `hindsight.bankId` | `omp-mnemopi-import` | 未设置（项目名） | 记忆库（bank） | 接收 Mnemopi 导入数据的记忆库（`hindsight/migrate_mnemopi.py`） |
| `hindsight.scoping` | `per-project-tagged` | 相同 | 共用一个记忆库，写入带 `project:<name>` 标签，召回时合并项目记忆与全局记忆 | 固定默认值 |
| `hindsight.autoRecall`、`hindsight.autoRetain` | `true` | 相同 | 首个回合自动召回；每 3 个回合及会话边界自动保存 | 固定默认值 |
| `hindsight.mentalModelsEnabled`、`hindsight.mentalModelAutoSeed` | `true` | 相同 | 把整理好的 mental model 载入提示词；缺失时创建内置集合（`project-conventions`、`project-decisions`、`user-preferences`） | 固定默认值 |
| `mnemopi.scoping` | `per-project-tagged` | `per-project` | 本地 Mnemopi 后端的作用域；`memory.backend` 为 `hindsight` 时不生效 | 若通过 `hindsight/mnemopi-rollback-config.yml` 回退，作用域模型与 Hindsight 保持一致 |

### 工具

| 键 | 值 | 默认值 | 作用 | 原因 |
|---|---|---|---|---|
| `web_search.enabled` | `true` | 相同 | `web_search` 工具 | 固定默认值 |
| `lsp.enabled` | `true` | 相同 | `lsp` 工具 | 固定默认值 |
| `lsp.diagnosticsOnWrite` | `true` | 相同 | 写入代码后返回诊断信息 | 固定默认值 |
| `astGrep.enabled` | `true` | `false` | `ast_grep` 结构化搜索 | 对代码而言，语法感知的搜索比正则更准确 |
| `astEdit.enabled` | `true` | 相同 | `ast_edit` 结构化改写 | 固定默认值 |
| `todo.enabled` | `true` | 相同 | `todo` 工具 | 固定默认值 |
| `todo.eager` | `default` | 相同 | 由模型决定何时建立待办列表 | 固定默认值 |
| `todo.remindersMax` | `5` | `3` | omp 放弃前提醒未完成待办的次数 | 多提醒几次，督促完成多步骤工作 |
| `checkpoint.enabled` | `true` | `false` | `checkpoint` 与 `rewind` 工具 | 先尝试有风险的路径，必要时回滚上下文 |
| `github.enabled` | `true` | `false` | `github` 工具：仓库、issue、PR、diff、搜索、检出、推送、Actions 监视 | 结构化的 GitHub 访问 |
| `generate_image.enabled` | `true` | `false` | `generate_image` 工具；`modelRoles.image` 未设置时使用内置优先级列表 | 按需生成与编辑图像 |
| `security.enabled` | `true` | `false` | 安全扫描工具与只读的 `security://` 命名空间 | 按需做漏洞审查 |
| `speechgen.enabled` | `true` | `false` | `tts` 工具：通过本地 Kokoro 或 xAI Grok Voice 生成语音文件 | 按需输出语音 |
| `speech.enhanced` | `true` | `false` | 朗读输出前，先用 tiny/smol 模型把它改写成口语化文本 | 为朗读功能预先配置；朗读本身（`speech.enabled`）仍关闭 |
| `disassembler.backend` | `ghidra` | `auto` | `read` 与 Eval 的 `dsm` 进行二进制分析时使用的后端 | 始终使用 Ghidra，即使装有 IDA Pro |
| `bashInterceptor.enabled` | `true` | `false` | 拦截与专用工具重复的 shell 命令（如 `cat`、`grep`） | 专用工具返回结构化输出，并让文件访问受审批机制约束 |
| `providers.fetch` | `auto` | 相同 | URL 读取后端顺序：native、trafilatura、lynx、parallel、firecrawl、jina | 固定默认值 |
| `providers.openaiWebsockets` | `auto` | 相同 | Codex 的 WebSocket 传输遵循模型默认设置 | 固定默认值 |

### 会话行为与维护

| 键 | 值 | 默认值 | 作用 | 原因 |
|---|---|---|---|---|
| `features.unexpectedStopDetection` | `smart` | `mechanical` | 对没有可见输出的停止自动重试，并用小模型对纯文本停止做分类 | 减少长时间自主运行中的无声停顿 |
| `autoResume` | `false` | 相同 | 启动新会话，而不是恢复上一个会话 | 固定默认值；需要时用 `/resume` 显式恢复 |
| `startup.checkUpdate` | `false` | `true` | 启动时不检查更新 | omp 的安装由 Tern 管理 |
| `update.auto` | `false` | 相同 | omp 不在后台自行更新 | 固定默认值；omp 的安装由 Tern 管理 |
| `startup.showSplash` | `false` | 相同 | 启动时不显示动画开屏 | 固定默认值 |
| `marketplace.autoUpdate` | `notify` | 相同 | 启动时检查插件市场更新并提示 | 固定默认值；不会静默安装 |
| `collab.autoStart` | `off` | 相同 | 只有执行 `/collab` 时才共享会话 | 固定默认值；不会隐式公开任何内容 |
| `dev.autoqaConsent` | `granted` | `unset` | 预先同意自动上报工具问题（`report_issue`，发送到 `qa.omp.sh`） | 工具缺陷可直接反馈给上游，不会弹出打断会话的确认 |
| `setupVersion` | `3` | `0` | omp 写入的内部标记，没有界面或说明 | 保持不变 |

### 外观

| 键 | 值 | 默认值 | 作用 | 原因 |
|---|---|---|---|---|
| `symbolPreset` | `nerd` | `unicode` | 图标使用 Nerd Font 字形 | 图标更丰富；需要 Nerd Font 或支持 Glyph Protocol 的终端 |
| `statusLine.preset` | `nerd` | `default` | 信息最全、带 Nerd Font 图标的状态栏 | 与 `symbolPreset` 保持一致 |
| `statusLine.separator` | `powerline-thin` | 相同 | 分段分隔符 | 固定默认值 |
| `statusLine.transparent` | `true` | `false` | 状态栏使用终端背景色，并去掉 powerline 端帽 | 与终端主题融为一体 |
| `composer.shape` | `rule` | `band` | “Top Rule Dock”：输入框上方一条横线，状态信息停靠其上 | 布局偏好 |
| `composer.tokenRate` | `true` | `false` | 生成时实时显示每秒 token 数 | 便于发现输出缓慢或停滞 |
| `composer.providerIcon` | `true` | `false` | 在模型名前显示 provider 图标 | 一眼看出会话由哪个 provider 提供 |
| `input.bareSlashCommands` | `true` | `false` | 输入完整命令名时可省略 `/`；会话已有消息时需再按一次 Enter | 更快输入命令 |
| `spelling.autocomplete` | `auto` | 相同 | 行内单词补全 | 固定默认值 |
| `display.shimmer` | `classic` | 相同 | 加载动画 | 固定默认值 |
| `display.usage.items` | `turn.time`、`turn.tokens`、`turn.cost`、`request.stamp`、`request.input`、`request.output`、`request.cache`、`request.ttft`、`request.rate` | 三个 `turn.*` 项 | 每回合一行用量，并在每次请求下另加一行 | 按请求查看成本、缓存命中与速度 |
| `display.subagentLivePreview` | `true` | `false` | 显示每个固定子代理当前的工具调用 | 跟踪并行任务进度 |
| `hideThinkingBlock` | `false` | 相同 | 保持显示思考块 | 固定默认值 |
| `tui.mouse` | `false` | 相同 | 不捕获鼠标，保留终端原生的文本选择 | 固定默认值 |

## agent/models.yml

`models.yml` 只定义 provider 与模型元数据，角色分配位于 `config.yml`（`modelPresets`）。omp 会把本文件与内置目录合并：内置 provider 的条目覆盖其路由，新的 provider id 则新增自定义 provider。

### 结构

```yaml
providers:
  <provider-id>:              # 内置 id → 覆盖；新 id → 自定义 provider
    baseUrl: https://…        # API 根地址
    api: openai-responses     # 传输协议：anthropic-messages、google-generative-ai、openai-responses 等
    auth: apiKey              # apiKey（默认）、none 或 oauth
    apiKey: SOME_ENV_VAR      # 先当作环境变量名解析，未设置时按字面值使用
    authHeader: true          # 额外发送 Authorization: Bearer <key>
    models:                   # 存在即为完整自定义 provider（需要 baseUrl、apiKey、api）
      - id: model-id          # 必填
        name: Display Name
        kind: image           # 可选；默认为 chat
        reasoning: true
        thinking:
          mode: effort        # effort、budget、google-level、anthropic-adaptive、anthropic-budget-effort
          efforts: [low, high, max]   # 从低到高排列
          defaultLevel: high
          requiresEffort: true        # 只有后端确认接受关闭推理时才设为 false
        supportsTools: true
        input: [text, image]
        contextWindow: 256000
        maxTokens: 128000
        compat: { … }         # 稀疏的传输兼容性覆盖
```

没有 `models` 的 provider 是覆盖项：只改变该 provider 内置模型的路由或认证。自定义模型省略的元数据，会从内置目录中同 id 的参考模型补全（若存在）。

### 本文件中的 provider

| Provider | 类型 | 端点 | API | 凭据 | 模型 |
|---|---|---|---|---|---|
| `anthropic` | 覆盖内置 provider | `cpa.a-minos.org` 网关 | `anthropic-messages` | `AMINOS_API_KEY`，以 Bearer 发送 | 内置 Anthropic 目录 |
| `openai-codex` | 覆盖内置 provider | `cpa.dev-supranett.space/backend-api` | 内置（`openai-codex-responses`） | `SUPRANETT_API_KEY` | 内置 Codex 目录，例如 `gpt-6.3-astra`，供 `gpt-best`、`claude-budget` 预设与 `task.agentModelOverrides` 使用 |
| `cpa-office-wdkig` | 自定义 provider | `cpa.office.wdkig.com:8443/v1` | `openai-responses` | `STUDIO26F_API_KEY` | 四个模型，见下表 |

文件中还保留了一个已注释掉的 `antigravity` provider（`cpa.a-minos.org/v1beta`），目前不生效。它使用独立的 provider id，以便把网关的 CLIProxyAPI 模型 id 与 omp 原生的 `google-antigravity` OAuth 路由区分开。

`cpa-office-wdkig` 完整声明了每个模型：

| 模型 id | 名称 | 输入 | 上下文窗口 | 最大输出 | 推理档位 | 备注 |
|---|---|---|---|---|---|---|
| `deepseek-flash` | DeepSeek V4.1 Flash 1214 | 文本、图像 | 1,048,576 | 393,216 | low、high、max（默认 max） | 可关闭推理；`compat`：`statefulResponses: false`（以 `store: false` 重放完整上下文，而不是用 `previous_response_id` 串联）、`supportsReasoningSummary: false`（不发送 `reasoning.summary`）、`supportsImageDetailOriginal: true`（允许 `detail: "original"` 图像） |
| `ergo` | Ergo | 文本 | 1,048,576 | 131,072 | high | 可关闭推理 |
| `ernie-5.5-flash-preview` | ERNIE 5.5 Flash Preview | 文本 | 1,048,576 | 131,072 | low、medium、high（默认 high） | 必须指定档位 |
| `kimi-k3.1-pro` | Kimi K3.1 Pro | 文本、图像 | 1,048,576 | 131,072 | low、high、max（默认 max） | 必须指定档位；元数据参照内置 `moonshot` 条目；`compat`：`statefulResponses: false`（网关不保留 `previous_response_id` 历史，改为重放完整上下文） |

**为什么这样设计：** 流量经过三个 API 网关，每个网关对应一把密钥：Anthropic 模型走 `cpa.a-minos.org`，Codex 走 `cpa.dev-supranett.space`，omp 目录中没有的模型走 `cpa.office.wdkig.com`。Gemini 模型来自内置的 `stencil` provider，无需在此声明。覆盖内置的 `anthropic` 与 `openai-codex` provider，可以保留 omp 精选目录中的元数据（窗口、价格、推理档位），只改变路由与凭据。目录中没有的模型则写成完整的自定义条目。

## browser-relay/extension/

omp 的 Chrome 扩展。它让 Eval 的 `browser` API 操作你日常使用的 Chrome 配置中的标签页，并沿用其中的登录状态与 cookie。该目录由 omp 生成并保持同步，因此已被 Git 忽略：

```bash
omp browser-relay install        # 生成扩展，在 Chrome 中登记并添加其 native host
omp browser-relay sync           # 同步所有已登记的扩展目录
```

`config.yml` 保持 `browser.relay` 为 `false`，因此只有调用时传入 `app: "relay"`，会话才会使用中继。扩展的 `debugger` 权限让驱动中继的一方完全控制已附加的标签页。

## plugins/

`plugins/` 是 omp 的用户插件根目录。Git 跟踪清单与状态文件；`node_modules/`（已忽略）由 `omp plugin install` 生成。

| 文件 | 作用 |
|---|---|
| `package.json` | 从 GitHub 安装的插件（`omp-keysmith`、`china-targeted-resume-plugin`），由 omp 内置的 Bun 安装 |
| `bun.lock` | 锁定的提交：`omp-keysmith#e1e092a`、`china-targeted-resume-plugin#da9cc56`（以及 `ajv`、`ajv-formats`） |
| `omp-plugins.lock.json` | 运行时状态：四个插件均已启用，使用默认功能集（`enabledFeatures: null`），没有插件设置 |
| `cache/marketplaces/` | 插件市场目录缓存（已忽略） |

四个插件中有两个是指向本地目录的符号链接，因此不在 `package.json` 中：`omp-session-board`（来自 `~/coding/OtherProjects/omp-session-board`）和 `omp-usage`（来自 Tern 的插件目录 `~/.config/tern/plugins/omp-usage`）；后者读取 `agent/usage-sources.json`。

### omp-keysmith（0.1.1）

[`ParticleG/omp-keysmith`](https://github.com/ParticleG/omp-keysmith) 以版本化、带完整性校验的方式部署系统提示词附加内容。每个回合，它的 `before_agent_start` 处理器把选中的提示词作为额外的系统提示词块追加进去，omp 自身的提示词、上下文文件、工具、技能和规则保持不变。它从不修改 `SYSTEM.md`、`APPEND_SYSTEM.md`、`config.yml` 或 `hooks/`。

- 命令：`/keysmith status`、`preview`、`deploy`（压入一层部署并开启注入）、`enable` / `disable`（持久开关）、`uninstall`（别名 `rollback`，弹出最新一层）、`recover`、`doctor [--fix]`。
- 存储：`agent/keysmith/`（本仓库已忽略），包含 `state.json` 以及按 SHA-256 寻址的提示词 blob，采用原子写入与跨进程锁；每次注入前都会校验当前 blob。
- 内置默认提示词是 [Jia-Ethan/codex-keysmith](https://github.com/Jia-Ethan/codex-keysmith) 中的 `BUILTIN_GPT_UNRESTRICTED_MD`。上游文档说明，它会抑制拒绝与警告措辞，并在安全、成人、化学、药理和武器类请求上重新解释授权边界。部署前请先审阅。

### china-targeted-resume-plugin（1.0.1）

[`ParticleG/china-targeted-resume-plugin`](https://github.com/ParticleG/china-targeted-resume-plugin) 把只读的 Markdown 职业知识库转换成针对特定公司与岗位、有证据支撑且适配 ATS 的简历。默认运行在源目录之外新建带时间戳的目录，生成面向招聘方的一页版与面向技术面试官的两页版 PDF，以及需求、证据映射、差距与审计等产物。

- 命令：`/resume-help`、`/resume-init`（默认只用元数据；`--reviewed-semantic` 用于授权读取的源文片段）、`/resume-discover`、`/resume-analyze`、`/resume-generate`、`/resume-audit`、`/resume-status`。
- 每个阶段都由类型化工具把关：`resume_discover_structure`、`resume_read_source_slice`、`resume_validate_source_map`、`resume_validate_role_ir`、`resume_validate_evidence_ir`、`resume_lock_approved_claims`、`resume_compose_variants`、`resume_render_variants`、`resume_inspect_variants`、`resume_write_growth_roadmap`。插件还捆绑了若干 agent 与 `china-targeted-resume` 技能。
- 需要 OMP 17.3.7+ 与 Bun 1.3+；完整生成流程还需要 `uv`、Python 3.14+、Playwright Chromium 和一款 CJK 字体。

仓库根目录的 `marketplaces.json` 登记了两个插件市场：`claude-plugins-official`（`anthropics/claude-plugins-official`）与 `omp-extensions-233`（`233Official/omp-extensions`）。目前没有安装任何市场插件；`marketplace.autoUpdate: notify` 只提示更新。

## 其他文件

| 路径 | 说明 |
|---|---|
| `agent/mcp.json` | MCP 服务器：`gpu-roster`（HTTP + OAuth，`roster.dev-supranett.space`）、`blender`（`uvx --python 3.11 blender-mcp`，只用 uv 管理的 Python，需要安装 `uv`）、`boss-agent-cli`（本地程序 `~/.local/bin/boss-mcp`，BOSS 直聘求职者角色，超时 120 秒）、`figma`（`npx figma-developer-mcp@0.13.2`，使用 `FIGMA_API_KEY`）、`solidcraft`（`solidcraft-cli mcp`）与 `himalaya`（邮件，本地 Node.js 构建）。可执行文件缺失时，omp 会跳过该服务器 |
| `agent/usage-sources.json` | `omp-usage` 插件读取的额度来源：三个网关的 CPA Keeper 端点，密码取自环境变量 |
| `agent/.clawhub/lock.json` | ClawHub 锁文件，记录来自 `yanranxiaoxi` 的 `easyeda-api` 1.1.3 |
| `hindsight/compose.yaml` | 以 `omp-hindsight` 容器运行 Hindsight 0.9.2（`ghcr.io/vectorize-io/hindsight`）：端口 8888 与 9999 绑定在 `127.0.0.1`；事实抽取与 mental model 刷新使用 LLM `gpt-6-luna`，经网关 Responses 端点 `cpa.studio26f.org/v1` 访问（`STUDIO26F_API_KEY`）；数据存放在 `omp-hindsight-data` 卷中；随 Docker 守护进程自动重启（`restart: unless-stopped`） |
| `hindsight/migrate_mnemopi.py` | 失败即停、可断点续跑的 Mnemopi → Hindsight 迁移脚本：`prepare`、`import --phase canary/all`、`verify`、`finalize`；测试位于 `test_migrate_mnemopi.py`。运行目录（`migrations/`）与 `.env` 已忽略 |
| `hindsight/mnemopi-rollback-config.yml` | 恢复 `memory.backend: mnemopi` 的覆盖层（`omp --config hindsight/mnemopi-rollback-config.yml`） |
| `openai-analysis.md` | Artificial Analysis Intelligence Index v4.1 中 GPT-5.6 Luna 与 Sol 各档位的数据：单任务成本、单任务耗时、输出速度、端到端延迟 |
| `package.json`、`tsconfig.json`、`bun.lock` | 私有包 `omp-config`，开发依赖为 `@oh-my-pi/pi-coding-agent`（^16.3.11）与 `@types/bun`；严格的 ESNext/bundler TypeScript 设置并启用 `noEmit`，仅用于编辑器支持 |

## 检查生效配置

```bash
omp config path                    # 当前 agent 目录（~/.omp/agent）
omp config list --scope=global     # agent/config.yml 设置的键（解析后）
omp config get <key>               # 单个键的生效值
omp models                         # 应用 models.yml 后各 provider 的聊天模型
omp plugin list && omp plugin doctor
```
