# dsh-sub2api-provider

> 仓库：<https://github.com/lldwb/dsh-sub2api-provider> · 可见性：**公开** · 许可证：MIT（见 `LICENSE`）
>
> 变更历史见 [`CHANGELOG.md`](./CHANGELOG.md)。

把 **Sub2API** 注册为 [DeepSeek Harness (dsh)](https://github.com/deepseek-ai/deepseek-harness) 的第三方提供商，同时提供 `llm-pi-ai` 支持的全部四种接口协议：**Anthropic Messages**、**OpenAI Chat Completions**、**OpenAI Responses**、**Gemini API**。

本仓库是一个 dsh **bundle**（配置型插件）：它通过 profile 的 Cordis patch 层，把四条 `sub2api*` 路由写进 dsh 随附的 `@deepseek-ai/dsh-llm-pi-ai` 适配器。

> **为什么是配置而不是适配器代码**：在 dsh 里，各协议实现由随附的 `dsh-llm-pi-ai` 提供，「第三方提供商」本身是**配置**。自己再写一个适配器会重复实现流式解析、工具调用、思考块与图片处理，且更容易出错。这里沿用官方适配器，只补上提供商定义。

> **为什么是四条路由**：dsh / pi-ai 的每条 provider 路由只有一个 `api` 字段（线上协议），一条路由不能混用多种协议；所以这里用四条路由覆盖四种协议，共用同一个 Sub2API 网关与同一份凭据。

## 加载方式

加载方式：常驻（理由：模型提供方——只按 id 覆盖随附 `llm-pi-ai` 行，不注册工具 / 界面；不加载就没有 Sub2API 路由）

> 「加载方式」是 DSH 插件的必答项：模型提供方属于「启动类」能力，必须常驻，用户不会在会话里触发加载。

## 安装

需要 dsh 桌面版，且 `plugin_manager` 可用。

```jsonc
// 让 agent 执行（或手动在 dsh 中安装该目录）：
plugin_manager { "action": "install_bundle", "target": "E:\\dsh-plugins\\dsh-sub2api-provider" }
```

安装后重启 dsh（替换已安装包需要重启才会加载新的 JS 模块代际；纯新增 bundle 通常走 HMR 生效）。

装好后打开 **设置 → 模型**，四条 Sub2API 路由会作为第三方提供商出现，可直接编辑。

## 接口协议与路由

| 路由 id | 显示名 | `api`（协议） | `baseURL` 写法 |
|---|---|---|---|
| `sub2api` | Sub2API · Anthropic Messages | `anthropic-messages` | 网关根地址，例如 `https://your-sub2api.example.com` |
| `sub2api-openai-chat` | Sub2API · OpenAI Chat Completions | `openai-completions` | 根地址 + `/v1` |
| `sub2api-openai-responses` | Sub2API · OpenAI Responses | `openai-responses` | 根地址 + `/v1` |
| `sub2api-gemini` | Sub2API · Gemini API | `google-generative-ai` | 根地址 + `/v1beta` |

各协议 `baseURL` 的写法由 pi-ai 的 SDK 惯例决定，适配器不会自动补版本段：

- **Anthropic Messages**：Anthropic SDK 自己追加 `/v1/messages`，所以 `baseURL` 不写 `/v1`；
- **OpenAI Chat Completions / OpenAI Responses**：OpenAI SDK 追加 `/chat/completions` 或 `/responses`，所以 `baseURL` 要带 `/v1`；
- **Gemini API**：pi-ai 把 `baseURL` 原样交给 `@google/genai` 并关闭自动版本段，所以要带 `/v1beta`。

## 配置

在 provider 配置里改这几项：

| 字段 | 说明 |
|---|---|
| `baseURL` | 你的 Sub2API 端点，按上表加上对应协议的路径。**仓库里给的是占位端点，请改成你自己的。** |
| `apiKeyEnv` | 凭据引用名，默认 `SUB2API_API_KEY`。密钥不存在配置文件里，而是存在 dsh 凭据存储中；也可以在「设置 → 模型」里填入。 |
| `api` | 该路由的协议，四条路由各固定为上表中的值。 |
| `models` | 该路由对外提供的模型清单。每个条目支持 `contextWindow`、`maxTokens`、`input`、`reasoningEfforts`。 |
| `compat` | 协议相关的兼容开关。Anthropic 路由用 `forceAdaptiveThinking: true` 切到 effort 语义。 |

本 bundle 不写 `maxRequestImages` / `imageOffloadCountQuantum` 等多图降级字段，由 `llm-pi-ai` 的默认值维护——不在这里另抄一份常量，避免官方调默认值时变成陈旧配置。

### Gemini API 的账号与分组

Sub2API 的 Gemini 协议端点（`/v1beta`）只服务 Gemini 平台：用非 Gemini 模型请求会返回 `API key group platform is not gemini`，当前分组没有可用 Gemini 账号时会返回 `503 No available Gemini accounts`。要使用该路由：

1. 在 Sub2API 中配置 Gemini 平台分组与可用的 Gemini 账号；若需要单独的 Key，就在 dsh 凭据存储里为它设一个新的 `*_API_KEY` 引用名，并把 `sub2api-gemini` 的 `apiKeyEnv` 改成那个引用名（其余三条路由继续用 `SUB2API_API_KEY`）；
2. 把 `sub2api-gemini` 的 `models` 换成该分组下实际可用的 Gemini 模型。

### 模型清单因网关分组而异

同一模型不一定在所有协议 / 分组下都可用（有的分组不允许 `/v1/messages` dispatch，有的模型只在 OpenAI 协议下提供）。`models` 只是路由对外公布的清单，按你的 Sub2API 账号实际可用模型维护；调用不可用的模型时由网关返回错误。

## 思考强度

`reasoningEfforts` 的**键**是选择器公布的档位，**值**是发给网关的线上值。各协议的取值规则不同：

### Anthropic Messages（`sub2api`）

| 选择 | 实际发送 |
|---|---|
| Off | `thinking: { type: "disabled" }` |
| Low / High / Max | `thinking: { type: "adaptive" }` + `output_config: { effort: "low" / "high" / "max" }` |

#### 为什么走 effort 而不是 budget

`anthropic-messages` 默认走 budget 路径（`thinking.budget_tokens`）。但这类网关并不按 budget 限流——给它很小的 `budget_tokens` 仍会产出数千 token 的思考，它只被当成开关用。而且在 budget 路径下，pi-ai 会把 `max` / `xhigh` **并入** `high`，两者发出的字节完全相同，那样 `Max` 会是个假档位。

因此这里用 `compat.forceAdaptiveThinking: true` 切到 effort 语义：档位名会原样进入 `output_config.effort`，`Max` 才真正独立。

#### `off` 需要按模型取舍

有的模型对 `thinking.type=disabled` 返回 **HTTP 400**（`deepseek-flash` 正常返回 200）。pi-ai 的规则是：

- **声明** `off` → 选中时发送 `disabled`
- **不声明** `off` → 完全不发送 thinking 参数

所以仓库里的 `glm-5.3-flash` 故意不声明 `off`：它少一个 Off 档位，而不是多一个一点就报错的档位。若你的网关接受 `disabled`，给它补上 `off:` 即可。

### OpenAI Chat Completions / OpenAI Responses（`sub2api-openai-chat` / `sub2api-openai-responses`）

- Chat 协议发送 `reasoning_effort`，Responses 协议发送 `reasoning.effort`；两者都取 `reasoningEfforts` 里对应档位的线上值。
- `off` 写成空值（`off:`）表示**不发送** reasoning 参数；写成 `off: none` 才会发送 `none`。对 DeepSeek 这类省略 effort 仍会思考的模型，用 `off: none` 才能真正关闭思考。
- 不同模型接受的档位不同（例如有的模型只接受 `low` / `medium` / `high` / `xhigh` / `max`，不接受 `none` 或 `minimal`）。`reasoningEfforts` 只声明该模型接受的档位，未声明的档位不会出现在选择器里。

### Gemini API（`sub2api-gemini`）

Gemini 协议只接受 `minimal` / `low` / `medium` / `high` / `xhigh`，且线上值必须与档位名相同（写成 `low: low` 这样）；没有 `Off` 档。声明其他档位或不同的线上值会在保存配置时被拒绝。

## 模型发现

路由**不在** pi-ai 已安装目录里时，dsh 会向端点询问可用模型，供「设置 → 模型」采纳：

```text
Anthropic Messages：       GET {baseURL}/v1/models?limit=1000   （x-api-key + anthropic-version）
OpenAI Chat / Responses：  GET {baseURL}/models                 （Authorization: Bearer）
Gemini API：               GET {baseURL}/models?pageSize=1000   （x-goog-api-key）
```

Anthropic 的发现地址会忽略 `baseURL` 末尾的 `/v1`（带不带结尾 `/v1` 都可以）；OpenAI 与 Gemini 的发现地址直接接在 `baseURL` 后（已分别含 `/v1`、`/v1beta`）。发现结果只是候选，**不会自动写入配置**——需要你在界面上确认采纳。

## 已知限制

- **一条路由只用一种协议**：dsh 的 `api` 是路由级字段，不能在一条路由里混用多种协议；需要哪种协议就用对应的路由。
- **配置整块替换**：Cordis 的 id 定向 patch 会替换该行的整个 `config`，不做深合并。如果你自己的 `cordis.patch.yml` 里也有 `llm-pi-ai` 行，它层级更高，会**整体覆盖**本 bundle 的配置。此时请把 provider 写进你自己的那一行，或删掉自己的行交给本 bundle 管。
- 同理，本 bundle 会替换 `llm-pi-ai` 行的全部 provider。若你还要在这条适配器上跑别的提供商，请把它们一并写进同一份 `providers`。
- 提供商目录不校验远端是否真的接受某个模型，实际调用仍可能失败。
