# dsh-sub2api-provider

> 仓库：<https://github.com/lldwb/dsh-sub2api-provider> · 可见性：**公开** · 许可证：MIT（见 `LICENSE`）
>
> 变更历史见 [`CHANGELOG.md`](./CHANGELOG.md)。

把 **Sub2API** 注册为 [DeepSeek Harness (dsh)](https://github.com/deepseek-ai/deepseek-harness) 的第三方提供商：只保留**一个供应商**（路由 `sub2api`），在「设置 → 模型」里用 dsh 自带的 **API 协议** 下拉即可在 **Anthropic Messages**、**OpenAI Chat Completions**、**OpenAI Responses**、**Gemini API** 四种接口协议之间切换。

本仓库是一个 dsh **bundle**（配置型插件）：它通过 profile 的 Cordis patch 层，把 `sub2api` 这一条路由写进 dsh 随附的 `@deepseek-ai/dsh-llm-pi-ai` 适配器。

> **为什么是配置而不是适配器代码**：在 dsh 里，各协议实现由随附的 `dsh-llm-pi-ai` 提供，「第三方提供商」本身是**配置**。自己再写一个适配器会重复实现流式解析、工具调用、思考块与图片处理，且更容易出错。这里沿用官方适配器，只补上提供商定义。

> **为什么只有一个供应商**：dsh 的「供应商」就是一条 provider 路由，每条路由只有一个 `api` 字段（单值）；设置页里的「API 协议」下拉就是改这个字段。它天然支持在四种协议之间切换，所以不需要、也不应该为每种协议复制一条路由（那会变成四个供应商）。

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

装好后打开 **设置 → 模型**，会看到单个供应商 `Sub2API`。

## 切换接口协议

1. 打开 **设置 → 模型 → Sub2API**，展开 **高级设置**；
2. 在 **API 协议** 下拉里选择目标协议（表 1）；
3. 按目标协议检查 **baseURL**（表 1）与 **models**（Gemini API 需要换成 Gemini 模型，见下文）；
4. 保存。请求会用新协议发往同一网关，不需要新增或删除供应商。

表 1：协议、`api` 值与 `baseURL` 写法

| 设置页里的「API 协议」 | `api` 字段值 | `baseURL` 写法 |
|---|---|---|
| Anthropic Messages | `anthropic-messages` | 网关根地址，例如 `https://your-sub2api.example.com` |
| OpenAI Chat Completions | `openai-completions` | 网关根地址（Sub2API 同时接受根路径 `/chat/completions` 与 `/v1/chat/completions`；若你的网关只接受带 `/v1` 的路径，填「根地址 + `/v1`」） |
| OpenAI Responses | `openai-responses` | 网关根地址（同上；请求路径 `/responses` 或 `/v1/responses`） |
| Gemini API | `google-generative-ai` | 「根地址 + `/v1beta`」 |

各协议 `baseURL` 的差异来自 pi-ai 所用 SDK 的惯例，适配器不会自动补版本段：

- **Anthropic Messages**：Anthropic SDK 自行追加 `/v1/messages`，所以 `baseURL` 不写 `/v1`；
- **OpenAI Chat Completions / OpenAI Responses**：OpenAI SDK 追加 `/chat/completions` 或 `/responses`，所以按网关路由填根地址或 `/v1` 前缀（Sub2API 两种都注册了）；
- **Gemini API**：pi-ai 把 `baseURL` 原样交给 `@google/genai` 并关闭自动版本段，所以必须带 `/v1beta`。

> 切到 Gemini API 时，除了把 `baseURL` 改成 `根地址/v1beta`，还要把 `models` 换成 Gemini 平台分组下可用的 Gemini 模型（例如 `gemini-2.5-flash`），并先移除模型里的 `max` / `off` 档位（见下方档位说明）；从 Gemini 切回其它协议时把 `baseURL` 改回根地址、换回对应模型并按需加回档位。

### 切换后仍保持合法：本插件的配置取舍

本插件把所有模型与路由配置做成「四种协议下都能通过校验」的形状：

- **不写协议专属的 `compat`**：例如 `forceAdaptiveThinking` 只被 Anthropic Messages 接受；在单供应商路由上保留它，切到其它协议时 llm-pi-ai 会判整条路由配置错误（没有模型的协议能接受该 compat）。如果只用 Anthropic Messages 且想要 adaptive effort 语义，可以在 profile 的 `cordis.patch.yml` 里自行给这条路由加回 `compat: { forceAdaptiveThinking: true }`，但那样就不能直接切到其它协议。
- **模型档位保留 `low / medium / high / xhigh / max`**（线上值与档位同名）：`deepseek-flash` 的 `max` 档是既有能力，必须保留；这五档在 Anthropic 与 OpenAI 三种协议下（DeepSeek 与 GPT 类模型）均可用。默认不含 `off` / `minimal` / `none`：`off` 在 OpenAI 协议下要写 `off: none` 才是真关闭、在 Anthropic 下又是另一套语义，而 GPT 在 OpenAI 协议下拒绝 `minimal` / `none`。**Gemini API 是例外**：表单只接受 `minimal / low / medium / high / xhigh` 且值必须与档位名相同、没有 `off` / `max`；切到 Gemini API 保存前需要先从模型里移除 `max` / `off` 档位（否则表单会拒绝），切回其它协议后可按需加回。这是 DSH 设置页的协议校验，不能靠配置绕过，也不能为了 Gemini 把 `deepseek-flash` 的 `max` 删掉。

## 配置

在 provider 配置里改这几项：

| 字段 | 说明 |
|---|---|
| `baseURL` | Sub2API 端点，按表 1 对应协议填写。**仓库里给的是占位端点，请改成你自己的。** |
| `apiKeyEnv` | 凭据引用名，默认 `SUB2API_API_KEY`。密钥不存在配置文件里，而是存在 dsh 凭据存储中；也可以在「设置 → 模型」里填入。 |
| `api` | 当前使用的协议（默认 `anthropic-messages`）；在设置页通过「API 协议」下拉切换。 |
| `models` | 该供应商对外提供的模型清单。每个条目支持 `contextWindow`、`maxTokens`、`input`、`reasoningEfforts`。 |

本 bundle 不写 `maxRequestImages` / `imageOffloadCountQuantum` 等多图降级字段，由 `llm-pi-ai` 的默认值维护——不在这里另抄一份常量，避免官方调默认值时变成陈旧配置。

### Gemini API 的账号与分组

Sub2API 的 Gemini 协议端点（`/v1beta`）只服务 Gemini 平台：用非 Gemini 模型请求会返回 `API key group platform is not gemini`，当前分组没有可用 Gemini 账号时会返回 `503 No available Gemini accounts`。要使用 Gemini API：

1. 在 Sub2API 中配置 Gemini 平台分组与可用的 Gemini 账号；若需要单独的 Key，就在 dsh 凭据存储里为它设一个新的 `*_API_KEY` 引用名，并在这个供应商的 `apiKeyEnv` 填入那个引用名；
2. 把 `baseURL` 改成「根地址 + `/v1beta`」，把 `models` 换成该分组下实际可用的 Gemini 模型；
3. 在「API 协议」下拉里选择 Gemini API 并保存。

### 模型清单因网关分组而异

同一模型不一定在所有协议 / 分组下都可用：`GET /v1/models` 返回的是账号可见模型的并集，不代表每个协议都能调用；有的分组不允许 `/v1/messages` dispatch，有的模型只在 OpenAI 协议下提供，有的模型已从账号池移除。`models` 只是供应商对外公布的清单，按你的 Sub2API 账号实际可用模型维护，并**按协议分别确认模型可用**（切到某协议后先发一条最小请求）后再依赖它；调用不可用的模型时由网关返回错误。

模板里的示例模型：`deepseek-flash`（三种协议都可用，声明 `low / medium / high / xhigh / max`）与 `gpt-6.1-sol`（OpenAI 两种协议可用，同样声明五档；在 Anthropic 协议下会被限 `/v1/messages` dispatch 的分组拒绝）。换网关或换账号后请按实际可用性替换。

## 思考强度

`reasoningEfforts` 的**键**是选择器公布的档位，**值**是发给网关的线上值。各协议的取值规则不同：

- **Anthropic Messages**：默认未启用 `forceAdaptiveThinking` 时 pi-ai 走 thinking budget 路径（档位换算为 `thinking.budget_tokens`，`low / medium / high / xhigh / max` 均可使用）；若自行加回 `compat.forceAdaptiveThinking: true` 则走 adaptive effort 路径，可声明 `off`（`thinking.type=disabled`）等 Anthropic 专属档位。给不接受 `disabled` 的模型声明 `off` 会得到 HTTP 400，此时不要写 `off`（不声明就完全不发送 thinking 参数）。
- **OpenAI Chat Completions / OpenAI Responses**：Chat 发送 `reasoning_effort`，Responses 发送 `reasoning.effort`，取对应档位的线上值。`off` 写成空值表示**不发送** reasoning 参数，写成 `off: none` 才会发送 `none`（对省略 effort 仍会思考的模型，这才真正关闭思考）；GPT 类模型不接受 `none` / `minimal`。本插件默认档位为 `low / medium / high / xhigh / max`，不含 `off`，需要时可按模型在 profile 里自行补充。
- **Gemini API**：只接受 `minimal` / `low` / `medium` / `high` / `xhigh`，且线上值必须与档位名相同（写成 `low: low` 这样）；没有 `Off` 档。在「设置 → 模型」里保存该供应商时，表单会按当前协议的规则校验并拒绝不合规的档位；手改 `cordis.patch.yml` 不经过表单校验，仍需自行遵守。

## 模型发现

供应商**不在** pi-ai 已安装目录里时，dsh 会向端点询问可用模型，供「设置 → 模型」采纳：

```text
Anthropic Messages：       GET {baseURL}/v1/models?limit=1000   （x-api-key + anthropic-version）
OpenAI Chat / Responses：  GET {baseURL}/models                 （Authorization: Bearer）
Gemini API：               GET {baseURL}/models?pageSize=1000   （x-goog-api-key）
```

Anthropic 的发现地址会忽略 `baseURL` 末尾的 `/v1`（带不带结尾 `/v1` 都可以）；OpenAI 与 Gemini 的发现地址直接接在 `baseURL` 后（Gemini 的 `baseURL` 已含 `/v1beta`）。发现结果只是候选，**不会自动写入配置**——需要你在界面上确认采纳。

## 已知限制

- **一个供应商同一时刻只使用一种协议**：`api` 是路由级字段；切换在设置页改「API 协议」。本插件按单供应商设计，不会把四种协议复制成四个供应商；确实需要同时并行使用多种协议时，只能自行另建多条 provider 路由。
- **切到 Gemini API 需要同步改 `baseURL`（加 `/v1beta`）、`models`（Gemini 模型）并先移除模型里的 `max` / `off` 档位**，因为 pi-ai 的 Gemini 客户端不会自动补版本段、Gemini 分组只服务 Gemini 模型，且 DSH 的 Gemini 协议表单只接受 `minimal / low / medium / high / xhigh` 同名档位。
- **一个模型清单要同时服务四种协议**：某些协议专属的模型（例如只在 OpenAI 协议下可用的 GPT 类模型）切到其它协议后调用会被网关拒绝；需要时自行调整 `models`。
- **配置整块替换**：Cordis 的 id 定向 patch 会替换该行的整个 `config`，不做深合并。如果你自己的 `cordis.patch.yml` 里也有 `llm-pi-ai` 行，它层级更高，会**整体覆盖**本 bundle 的配置。此时请把 provider 写进你自己的那一行，或删掉自己的行交给本 bundle 管。
- 同理，本 bundle 会替换 `llm-pi-ai` 行的全部 provider。若你还要在这条适配器上跑别的提供商，请把它们一并写进同一份 `providers`。
- 提供商目录不校验远端是否真的接受某个模型，实际调用仍可能失败。
