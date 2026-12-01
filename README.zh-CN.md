# agent-otel-kit

> 本文为 AI 辅助翻译，以 [English README](README.md) 为准；发现问题欢迎提 issue 或 PR。
> This is an AI-assisted translation; the [English README](README.md) is authoritative.

只需一条 `docker compose up`，即可在你自己的机器上查看 Claude Code、Codex、Gemini CLI 和 Qwen Code 的费用、token、工具调用和链路（traces）。

![演示：Claude Code、Codex 和 Gemini CLI 的会话进入 Grafana 费用与 token 仪表盘，随后是来自 Tempo 的 Claude Code 链路瀑布图](docs/demo.gif)

[English](README.md) · [한국어](README.md#한국어)

agent-otel-kit 是一套面向 AI 编程 agent 的本地 OpenTelemetry 栈：一个接收 agent OTLP 遥测数据的 OpenTelemetry Collector，用于指标（metrics）的 Prometheus，用于事件（events）的 Loki，用于链路（traces）的 Tempo，以及在 Grafana 和 Perses 中各一份、内容相同的三个仪表盘。一个小型 Go CLI 负责把每个 agent 指向采集器（collector），并检查数据是否到达。

## 快速开始（30 秒）

前提条件：带 compose 插件的 Docker，以及本项目的 CLI（见[安装 CLI](#安装-cli)）。

```sh
git clone https://github.com/s3onghyun/agent-otel-kit && cd agent-otel-kit
docker compose up -d                       # 或：make up
brew trust s3onghyun/tap                   # 只需一次（Homebrew 6.0+）
brew install s3onghyun/tap/agent-otel-kit  # 或使用 release 压缩包、go install、make build
agent-otel-kit setup claude                # 或 codex、gemini、qwen、all
# 启动一个新的 agent 会话并使用一分钟左右，然后：
agent-otel-kit doctor
```

在 <http://localhost:3000> 打开 Grafana（允许匿名只读访问；仪表盘位于 "Agent OTel Kit" 文件夹）。如需 Perses，运行 `docker compose --profile perses up -d` 并打开 <http://localhost:8080>。

所有端口都只绑定在 127.0.0.1。collector 监听 `localhost:4318`（OTLP/HTTP）和 `localhost:4317`（OTLP/gRPC）。

### 安装 CLI

- Homebrew（macOS、Linux）：先运行一次 `brew trust s3onghyun/tap`（Homebrew 6.0+），再运行 `brew install s3onghyun/tap/agent-otel-kit`。升级用 `brew upgrade s3onghyun/tap/agent-otel-kit`。从 Homebrew 6.0 起，非官方 tap 必须先信任才能使用。如果你在此之前就已安装，请运行一次 `brew trust s3onghyun/tap`；否则 `brew upgrade` 会静默跳过 agent-otel-kit，`brew upgrade agent-otel-kit` 会报 "untrusted tap" 错误。
- 适用于 Linux 和 macOS（amd64、arm64）的预编译压缩包，附带 `checksums.txt`：[Releases](https://github.com/s3onghyun/agent-otel-kit/releases)
- Go 1.24+：`go install github.com/s3onghyun/agent-otel-kit/cmd/agent-otel-kit@latest`
- 在克隆的仓库中：`make build` 会生成 `bin/agent-otel-kit`

`agent-otel-kit version` 会输出版本号、commit 和构建日期。

## 采集什么、不采集什么

采集：开启遥测后每个 agent 导出的指标、事件和链路：费用（仅 Claude Code）、按类型划分的 token 数、会话、活跃时间、工具调用（含名称、是否成功、耗时和权限决定）、模型请求耗时，以及每个 prompt、模型请求和工具调用对应的 trace span。

默认不采集：

- prompt 文本、模型回复、工具参数、工具输出、文件路径、shell 命令和错误信息（包括 `error.message` 和 span 异常信息，其中可能含有文件路径）。除非你主动开启（`OTEL_LOG_USER_PROMPTS`、`OTEL_LOG_ASSISTANT_RESPONSES`、`OTEL_LOG_TOOL_DETAILS`、Codex `log_user_prompt` 和 `log_agent_responses`、Gemini 和 Qwen Code 的 `logPrompts`），agent 本身已经会隐去其中大部分内容。collector 会在 `transform/redact` 中再次删除这些属性，因此即使误开了上述某个 agent 开关，内容也不会被存储。如需保留，在 collector 的环境变量中设置 `AGENT_OTEL_KIT_CAPTURE_CONTENT=true`。
- 进程命令行（`process.command_args`）。Gemini CLI 将其作为 resource 属性发送，而对于 `gemini -p "..."`，其中包含 prompt。
- `user.email`。Claude Code 会在每个数据点上附加账户邮箱，Gemini CLI 的文档也说明使用 Google 登录时同样如此（使用 API key 时它没有发送）；除非设置 `AGENT_OTEL_KIT_KEEP_EMAIL=true`，collector 会将其删除。
- 由于 Gemini CLI 和 Qwen Code 默认记录 prompt，`setup gemini` 和 `setup qwen` 会设置 `logPrompts: false`。即使关闭 prompt 记录，Qwen Code 仍会发送其后台 subagent 的最终回答（`result`、`execution_summary`）；collector 也会删除它们。

保留的其他标识符：`session.id`（Codex：`conversation.id`）、`user.account_uuid`、`organization.id`、Codex `user.account_id`、`installation.id`、`terminal.type`、主机名和操作系统。所有数据都留在你的机器上；栈中没有任何组件把数据发往别处（Grafana 和 Loki 的使用情况上报已关闭）。

## 各 agent 的配置

`setup` 只修改该 agent 自己的用户配置文件。首次运行时会把原文件保存到 `~/.agent-otel-kit/backups/`；`setup --undo <agent>` 会按原样恢复原始字节和权限，或删除 setup 创建的文件（以及目录）。如果你在 setup 之后编辑过该文件，除非传入 `--force`，否则 undo 会拒绝执行。`--dry-run` 只输出结果而不写入。`--endpoint` 可让 agent 指向其他位置的 collector（默认 `http://localhost:4318`）。

| Agent | 文件 | setup 写入的内容 |
|---|---|---|
| Claude Code | `~/.claude/settings.json`（支持 `$CLAUDE_CONFIG_DIR`） | `env`：`CLAUDE_CODE_ENABLE_TELEMETRY=1`、用于指标和日志的 OTLP exporter、`OTEL_EXPORTER_OTLP_ENDPOINT`、`http/protobuf`、10 s 的指标间隔，以及 traces beta（`OTEL_TRACES_EXPORTER=otlp`、`CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1`；用 `--no-traces` 跳过） |
| Codex | `~/.codex/config.toml`（支持 `$CODEX_HOME`） | `[otel]` 下一个带标记的块：`exporter`、`trace_exporter` 和 `metrics_exporter` 设为 `otlp-http`，并使用 `/v1/logs`、`/v1/traces`、`/v1/metrics` URL，`log_user_prompt = false`；其他 `[otel]` 键和文件的其余部分保持不变 |
| Gemini CLI | `~/.gemini/settings.json` | `telemetry`：`enabled`、`target: "local"`、`otlpEndpoint`、`otlpProtocol: "http"`、`logPrompts: false`；删除会覆盖 endpoint 的 `outfile` |
| Qwen Code | `~/.qwen/settings.json` | `telemetry`：`enabled`、`target: "local"`、`otlpEndpoint`、`otlpProtocol`、`logPrompts: false`；删除会覆盖 endpoint 的 `outfile` 以及按信号的 `otlpTracesEndpoint`、`otlpLogsEndpoint`、`otlpMetricsEndpoint`。setup 新建的文件还会写入 `"$version": 4`，这样 Qwen Code 首次启动时不会重写该文件。`privacy.usageStatisticsEnabled`（Qwen Code 自己的使用统计）保持不变 |

带注释的配置文件不会被修改（setup 会报错退出）；这种情况下请手动添加该配置块。

Qwen Code 默认使用 OTLP/gRPC（`otlpProtocol: "grpc"`、`otlpEndpoint: "http://localhost:4317"`），因为它的 OTLP/HTTP exporter 有一个尚未关闭的问题报告，称会发送空的请求体（[QwenLM/qwen-code#14466](https://github.com/QwenLM/qwen-code/issues/14466)）；在下面 0.27.4 的运行中 OTLP/HTTP 也能正常工作。setup 把 `--endpoint` 中的端口 4318 换成 4317 得到 gRPC endpoint。`--endpoint` 不在 4318 端口时（例如 `setup all --endpoint https://otel.lan/otlp`），setup 改为以 `otlpProtocol: "http"` 写入 `--endpoint` 的 URL，并打印一行提示。`--protocol http` 总是写入 OTLP/HTTP；`--protocol grpc` 总是写入 gRPC，endpoint 不在 4318 端口时会报错。

支持的版本：

| Agent | 状态 |
|---|---|
| Claude Code 2.1.332 | 已在实际运行的栈上验证：指标、事件和链路（需开启 traces beta 标志）。从 Claude Desktop 的 Code 标签页启动的会话发送的 `service.name` 为 `claude-code-desktop`（2.1.332 起），计入 `claude-code`；这一点是用设置了 `OTEL_SERVICE_NAME=claude-code-desktop` 的 `claude -p` 会话验证的，而不是用 Claude Desktop 本身。 |
| Codex 0.169.0（`codex exec`） | 已用 `setup codex` 在实际运行的栈上验证：指标、事件和链路。token 来自 `codex.turn.token_usage` 直方图，会话来自 `codex.thread.started`，工具调用来自 `codex.tool_result` 事件。没有费用指标。Codex 的指标不带会话 ID，因此按会话的表格中没有 Codex 会话。 |
| Gemini CLI 0.68.0（`gemini -p`，API key） | 已用 `setup gemini` 在实际运行的栈上验证：指标、事件和链路。工具调用来自 `gemini_cli.tool_call` 事件。没有费用指标。 |
| Qwen Code 0.27.4（`qwen -p`，OpenAI 兼容认证） | 已用 `setup qwen`（gRPC）和 `setup qwen --protocol http` 在实际运行的栈上验证：指标、事件和链路，包括一次 `read_file` 调用和一次被拒绝的 shell 调用。工具调用来自 `qwen-code.tool_call` 事件。没有费用指标。模型服务端是使用 dummy key 的本地 OpenAI 兼容 mock，而不是真实的 provider。 |

只测试了非交互模式和上面列出的认证方式。使用个人 Google 登录时，Google 拒绝了此客户端的 Gemini CLI（"no longer supported for Gemini Code Assist for individuals"），因此该路径改用 AI Studio API key 测试。Qwen Code 是针对 OpenAI 兼容的 mock 服务端运行的：使用真实的阿里云百炼（Model Studio / DashScope）或 DeepSeek key 时遥测路径相同，但那样的运行还能看到这些 provider 实际报告的模型名、token 数（缓存与 reasoning token）和延迟。

## delta temporality 陷阱

Claude Code、Codex 和 Gemini CLI 默认以 delta temporality 导出计数器（每次导出只携带自上次以来的增量；Qwen Code 发送累积计数器），而 Prometheus 只存储累积（cumulative）计数器，所以直接的 OTLP 到 Prometheus 路径会丢弃或误读这些数据。collector 的 `delta_to_cumulative` processor 在 Prometheus exporter 之前为每个序列维护累计总数，因此 agent 可以保留默认设置。

`compose.yaml` 中相关的 Prometheus 设置：`created-timestamp-zero-ingestion` 在序列开始时插入一个零值样本，使短会话的第一次导出也能被计入。仪表盘用 `increase(x[$__range] anchored)` 得到精确的总数，避免 `increase()` 的外推；`anchored` 修饰符自 Prometheus 3.16 起始终开启（更早的版本需要 `--enable-feature=promql-extended-range-selectors`）。

## 仪表盘

三个仪表盘在 Grafana（`grafana/dashboards/`）和 Perses（`perses/provisioning/dashboards/`）中都有。两者都由 `tools/gendashboards` 中的同一份面板列表生成（`make dashboards`）；如果提交的 JSON 与生成结果不一致，CI 会失败。

**Agent cost and tokens**：所选时间范围内的费用、估算费用（见下文"第三方端点"一节）、token、会话和活跃时间；按模型划分的每区间费用；按类型划分的每区间 token；按模型划分的费用；按 agent、模型和类型划分的 token；费用最高的会话。Cost basis 选择器按 `cost_basis` 筛选费用。

![Grafana：agent 费用与 token](docs/screenshots/grafana-cost-tokens.png)

**Agent tool calls**：调用次数、失败次数、成功率和 p95 耗时；按工具划分的每区间调用次数和 p95 耗时；按工具的表格；权限决定（谁允许了每次调用）；来自 Loki 的失败调用。工具指标 `agent_otel_kit.tool.duration` 由 collector 中的 `signal_to_metrics` connector 根据每个 agent 的工具结果事件生成，因此对所有 agent 都一致。

![Grafana：agent 工具调用](docs/screenshots/grafana-tool-calls.png)

**Agent sessions and traces**：按会话的费用和 token、来自 Tempo 的交互链路、链路瀑布图（把 trace ID 粘贴到 Trace ID 输入框中）、模型请求耗时、按类型的事件速率，以及所选会话的事件流。

![Grafana：agent 会话与链路](docs/screenshots/grafana-sessions-traces.png)

所有标签都统一为 `agent_name`（`claude-code`、`codex`、`gemini-cli`、`qwen-code`），由每个 agent 设置的 `service.name` 推导而来（Claude Desktop Code 标签页的 `claude-code-desktop` 也计入 `claude-code`；Prometheus 的 `job` 标签和 Loki 的 `service_name` 标签仍可区分两者）。在 agent 上设置 `OTEL_RESOURCE_ATTRIBUTES=agent.name=<name>` 可以覆盖它。Claude Code 自己的 `agent.name` 属性（subagent 名称）和 Codex 的 `agent_name` 属性（agent 路径，主 agent 为 `/root`）保留为 `subagent.name`。Codex 的 `conversation.id` 被复制到 `session.id`，其 `token_type` 被复制到 `type`。

token 总数（Tokens 统计值和按会话的 Tokens 列）只累加互不重叠的 token 类型：Codex 把缓存输入计入 `input`、把 reasoning 计入 `output`，Gemini CLI 把 `cache` 计入 `input`，Qwen Code 把 `cache` 计入 `input`、并在 OpenAI 兼容 provider 下把 `thought`（reasoning）计入 `output`，因此这些部分（以及 Codex 的 `total`）不会被重复累加。Claude Code 的 `cacheRead` 和 `cacheCreation` 与 `input` 相互独立，会被累加。按类型的细分面板显示所有类型，包括重叠的类型。

仪表盘上可见的 agent 差异：

- Codex 会把已运行但以非零状态退出的 shell 命令记为成功的工具调用。在 code mode 下，它还会在每个内部 `exec_command` 旁边报告外层的 `exec` 工具。
- Codex 会发送许多短小的内部链路（`auth`、`fs.read_file`……）；链路面板对 Codex 只列出 `turn/start`。Gemini CLI 没有按 prompt 的链路：它为每次模型调用发送一条 `llm_call` 链路，为每批工具调用发送一条 `schedule_tool_calls` 链路。
- 在默认的 WebSocket 传输下，Codex 不记录每个请求的模型耗时，因此模型请求面板只显示 Codex 的 HTTP `/responses` 请求。
- Qwen Code 每个 prompt 发送一条 `qwen-code.interaction` 链路。其后台 subagent（例如 memory extractor）的模型调用会作为单独的 `qwen-code.llm_request` 链路到达，链路面板不列出它们。
- 只有在 `~/.qwen/settings.json` 中设置 `"telemetry": {"metrics": {"includeSessionId": true}}`（或 `QWEN_TELEMETRY_METRICS_INCLUDE_SESSION_ID=true`）时，Qwen Code 才会给指标加上 `session.id`。Qwen Code 警告这会为每个会话产生新的时间序列，所以 setup 不开启它；不开启时，按会话的表格中没有 Qwen Code 会话。事件和 span 始终带有 `session.id`。

在 Prometheus 中看到的、来自 Claude Code 2.1.332 的指标名：`claude_code_cost_usage_USD_total`、`claude_code_token_usage_tokens_total`、`claude_code_session_count_total`、`claude_code_active_time_seconds_total`。来自 Codex 0.169.0（一次简短的 `codex exec` 运行中出现 74 个指标族），其中包括：`codex_turn_token_usage_{bucket,count,sum}`（标签 `token_type`）、`codex_thread_started_total`、`codex_tool_call_total`、`codex_turn_e2e_duration_ms_milliseconds_*`。来自 Gemini CLI 0.68.0：`gemini_cli_token_usage_total`（标签 `type`：`input`、`output`、`thought`、`cache`、`tool`）、`gemini_cli_session_count_total`、`gemini_cli_tool_call_count_total`、`gemini_cli_api_request_count_total`。来自 Qwen Code 0.27.4：`qwen_code_token_usage_total`（标签 `type`：`input`、`output`、`thought`、`cache`）、`qwen_code_session_count_total`、`qwen_code_tool_call_count_total`（标签 `function_name`、`decision`、`success`）、`qwen_code_api_request_count_total`、`qwen_code_api_request_latency_milliseconds_*`。来自 collector：`agent_otel_kit_tool_duration_milliseconds_{bucket,count,sum}`。

在 Loki 中看到的事件名：Claude Code `tool_result`、`tool_decision`、`api_request`、`user_prompt`、`assistant_response`（除非设置 `OTEL_LOG_ASSISTANT_RESPONSES=1`，否则只有长度）……；Codex `codex.tool_result`、`codex.tool_decision`、`codex.sse_event`、`codex.api_request`、`codex.user_prompt`……；Gemini CLI `gemini_cli.tool_call`、`gemini_cli.api_request`、`gemini_cli.api_response`、`gemini_cli.file_operation`、`gemini_cli.user_prompt`……；Qwen Code `qwen-code.tool_call`、`qwen-code.api_request`、`qwen-code.api_response`、`qwen-code.file_operation`、`qwen-code.user_prompt`……。Claude Code 还定义了 `claude_code.lines_of_code.count`、`claude_code.commit.count`、`claude_code.pull_request.count` 和 `claude_code.code_edit_tool.decision`，它们只在发生编辑、commit 或 pull request 后才会出现。

截图取自这套栈，数据来自在作者机器上运行的真实会话：Claude Code（`make demo`）、`codex exec`、`gemini -p` 和 Qwen Code 0.27.4（`qwen -p`，连接使用 dummy key 的本地 OpenAI 兼容 mock 模型服务器），然后运行 `make screenshots`。截图是 v0.2.0 栈中的 Grafana 12.4，面板在 Grafana 13 中相同。顶部的演示 GIF 是在一次这样的运行期间用 headless Chromium 录制的同一组仪表盘，只做了裁剪和加速；`docs/demo.mp4` 是其原始文件。

### 从 grafana.com 导入

如果你已经在运行 Grafana，可以按 ID 导入 Grafana 仪表盘，而不必从本仓库预置 JSON：

| 仪表盘 | grafana.com ID | 内容 |
| --- | --- | --- |
| Agent cost and tokens | [26060](https://grafana.com/grafana/dashboards/26060-agent-cost-and-tokens/) | 按 agent 和模型的费用、token、会话和活跃时间 |
| Agent tool calls | [26061](https://grafana.com/grafana/dashboards/26061-agent-tool-calls/) | 工具调用、失败、耗时和权限决定 |
| Agent sessions and traces | [26062](https://grafana.com/grafana/dashboards/26062-agent-sessions-and-traces/) | 按会话的费用和 token、链路和事件 |

在 Grafana 中打开 Dashboards -> New -> Import，输入 ID，并选择你的 Prometheus、Loki 和 Tempo 数据源（grafana.com 上的修订版本导出时带有数据源输入，因此导入器会让你映射这些数据源；而 `grafana/dashboards/` 中的 JSON 使用 kit 预置数据源的固定 UID `prometheus`、`loki` 和 `tempo`）。`grafana/dashboards/*.json` 中的 JSON 是唯一准据；grafana.com 上的副本可能落后于发布版本。

## 使用第三方（Anthropic 兼容）端点的 Claude Code

DeepSeek、Z.ai（GLM）、Moonshot（Kimi）、MiniMax 和阿里云百炼（Alibaba Model Studio）都发布了通过 `ANTHROPIC_BASE_URL` 让 Claude Code 连接其 Anthropic 兼容 API 的指南。此时 Claude Code 照常导出遥测，kit 无需改动即可接收。仪表盘上显示的内容（用 Claude Code 2.1.325 和本地模拟端点测得，尚未在真实 provider 上验证）：

- token 数是准确的：就是端点返回的 usage 数值。
- 费用不准确。Claude Code 在本地按 Anthropic 价格计算费用。它不认识的模型 ID（`deepseek-chat`、`glm-4.6`）按其默认模型的价格计费（2.1.325 中为每百万 token 输入 $4、输出 $20、缓存读取 $0.20，即 Claude Opus 5.5 的标价）。当 provider 在服务端映射 Claude 模型 ID 时（Claude Code 发送 `claude-opus-5-5`，provider 运行自己的模型），指标上显示的是按 Claude 标价计费的 `claude-opus-5-5`。实际应答的模型只出现在 `api_request` 事件的 `model` 中，而且仅当 provider 返回真实名称时才有。
- 这类会话的每个指标、事件和 span 都带有 `anthropic.custom_base_url=true`（Prometheus 标签 `anthropic_custom_base_url`），kit 会保留它。

collector 的处理：

- 给每个 Claude Code 费用序列和 `api_request` 事件加上 `cost_basis`：`anthropic.custom_base_url` 为 true 时是 `estimated`，否则是 `list`。你在 agent 上自行设置的 `cost.basis` 会被保留（见下文）。费用仪表盘把 **Cost (USD)**（list 和 managed）与 **Estimated cost (USD)** 分开显示，并在每个费用序列名称和会话表中标出 basis。
- 去掉 Claude Code 指标、事件和 span 中 `model` 末尾的上下文窗口后缀，例如 `[1m]`。provider 指南把模型 ID 写成 `deepseek-flash[1m]`；Claude Code 发给 API 的是 `deepseek-flash`，但在遥测中保留后缀，导致同一模型分成两个序列。Claude Code 自带的 `[1m]` 模型 ID 也会以同样方式合并。

### 精确费用：managed 设置中的 `modelPricing`

Claude Code（v2.1.242 或更高版本）按 `modelPricing.overrides` 表为模型定价，并同样应用于 OpenTelemetry 费用指标和事件。它只从 managed 设置读取该表，需要 root 或管理员权限：

- Linux：`/etc/claude-code/managed-settings.json`
- macOS：`/Library/Application Support/ClaudeCode/managed-settings.json`

```
{
  "modelPricing": {
    "overrides": {
      "deepseek-flash": { "input": INPUT, "output": OUTPUT, "cacheRead": CACHE_READ, "cacheWrite": CACHE_WRITE },
      "claude-opus-5-5": { "input": INPUT, "output": OUTPUT, "cacheRead": CACHE_READ, "cacheWrite": CACHE_WRITE }
    }
  }
}
```

把每个占位符替换为 provider 当前的价格（美元/百万 token）：[DeepSeek](https://api-docs.deepseek.com/quick_start/pricing)、[Z.ai](https://docs.z.ai/guides/overview/pricing)、[Moonshot](https://platform.kimi.ai/docs/pricing/chat)、[MiniMax](https://platform.minimax.io/docs/pricing/overview)、[阿里云百炼](https://www.alibabacloud.com/help/en/model-studio/model-pricing)。键使用不带后缀的模型 ID：`deepseek-flash` 同样适用于 `deepseek-flash[1m]`。若是服务端映射，用 Claude Code 发送的 Claude 模型 ID（上例中的 `claude-opus-5-5`）作为键，填入它所映射的 provider 模型的价格。如果文件已存在，只需加入 `modelPricing` 键。参考：[Claude Code 设置，`modelPricing`](https://code.claude.com/docs/en/settings-reference#modelpricing)。

agent-otel-kit 从不写入该文件；`setup` 只修改 `~/.claude/settings.json`。

collector 无法得知定价表是否生效，所以需要你告诉它：在 `~/.claude/settings.json` 的 `env` 中，把 `cost.basis=managed` 加入 `OTEL_RESOURCE_ATTRIBUTES`。Claude Code 会把 resource 属性复制到每个指标和事件上，仪表盘随后把这部分费用计为精确值。如果是放在 Anthropic 本身前面的网关，费用就是 Anthropic 标价，则改设 `cost.basis=list`。

### 区分 provider

仅凭 `anthropic.custom_base_url` 无法知道会话用的是哪个 provider，服务端映射时模型名也看不出来。请在 agent 上打标签，例如 `"OTEL_RESOURCE_ATTRIBUTES": "llm.provider=deepseek,cost.basis=managed"`；之后 Claude Code 的每个序列都带有 `llm_provider` 标签。

### 订阅套餐

在包月编程套餐（GLM Coding Plan、Kimi 会员、MiniMax 与阿里云的编程套餐）下，按 token 计算的美元金额没有意义：你购买的是额度，而不是按 token 付费。请看准确的 token 面板，忽略费用面板，或把 Cost basis 选择器设为 `list`。

## Perses

```sh
docker compose --profile perses up -d      # 或：make up-perses
```

Perses 在 <http://localhost:8080> 启动，带有项目 `agent-otel-kit`、Prometheus、Loki 和 Tempo 的全局数据源以及三个仪表盘，全部从 `perses/provisioning/` 加载（每 30 s 重新读取一次）。这些仪表盘是普通的 Perses 资源（`kind: Dashboard`），也可以用 `percli apply -d perses/provisioning/dashboards/` 应用到其他 Perses 服务器。

![Perses：agent 费用与 token](docs/screenshots/perses-cost-tokens.png)

## 故障排查

- `agent-otel-kit doctor` 每项检查输出一行：栈的健康状态、collector 是否收到了数据（依据它自身的 `otelcol_receiver_accepted_*` 计数器）、哪些 `agent_name` 值在 Prometheus 中有指标，以及每个 agent 的配置是否指向 collector。
- `docker compose up` 之后的最多一分钟内，Loki 和 Tempo 会返回 503。
- 没有数据到达：遥测设置在 agent 启动时读取，所以 `setup` 之后要启动一个新会话。`OTEL_EXPORTER_OTLP_ENDPOINT` 之类的 shell 变量可能指向别处；doctor 会对此发出警告。Claude Code 会忽略项目级 `.claude/settings.json` 中的 OTel exporter 变量。Qwen Code 中 `QWEN_TELEMETRY_*` 变量和 `OTEL_EXPORTER_OTLP_ENDPOINT` 优先于 `~/.qwen/settings.json`。
- 指标到达较晚：除非设置了 `OTEL_METRIC_EXPORT_INTERVAL`，Claude Code 每 60 s 导出一次指标（setup 设置为 10 s）；事件和 span 每 5 s 导出一次。
- 没有来自 Claude Code 的链路：traces beta 需要 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` 和 `OTEL_TRACES_EXPORTER=otlp`。
- 要查看原始数据，用 `make up-debug` 启动，然后运行 `docker compose logs -f otel-collector`。
- `make test-collector` 用从 Codex、Gemini CLI、Qwen Code 和 Claude Code 录制的 payload（位于 `collector/testdata/`）运行 collector 配置，并检查标准化、工具直方图、脱敏处理，以及 Claude Code 的模型后缀和 cost basis。
- 重启 collector 会重置其 delta-to-cumulative 状态；仪表盘会将其视为计数器重置。
- 内存上限：collector、Prometheus、Loki、Tempo 和 Grafana 各 512 MiB，Perses 256 MiB。
- `make clean` 会停止栈并删除其数据卷。

## 目录结构

```
compose.yaml               the stack (Perses under --profile perses)
collector/config.yaml      receivers, processors, connector, exporters
prometheus/ loki/ tempo/   backend configs
grafana/                   datasources and dashboards
perses/                    Perses config and provisioning
cmd/agent-otel-kit/        CLI: setup, setup --undo, doctor, version
.goreleaser.yaml           release builds (a vX.Y.Z tag runs .github/workflows/release.yml)
tools/gendashboards/       generates the Grafana and Perses dashboards
scripts/                   demo.sh (real claude -p sessions), screenshots.sh,
                           test-collector.sh (collector rules on recorded payloads),
                           check-collector-warnings.sh (collector start-up warnings)
```

## 开发

欢迎贡献。可以从 [good first issue](https://github.com/s3onghyun/agent-otel-kit/issues?q=is%3Aopen+label%3A%22good+first+issue%22) 开始；在 issue 下留言认领，维护者会把 issue 分配给你。`make lint test` 只需要 Go；`make validate`、`make check-collector-warnings` 和 `make test-collector` 需要 Docker。CI 会在每个 pull request（包括来自 fork 的）上运行同样的检查。环境准备、检查命令以及修改 collector 配置时的检查清单：[CONTRIBUTING.md](CONTRIBUTING.md)。

许可证：Apache-2.0。
