# Changelog

本插件的改动记在这里；版本号遵循 `.` 分段语义（大版本 = 结构性/破坏性，中版本 = 新能力，
小版本 = 修复与文档）。本文件自 0.0.10 起建立，更早的改动记录见 `git log`。

## 0.2.2 — 2026-12-16

### 文档：去掉过程叙述，清理发版门禁警告

- README 中两处「实测均可用 / 三种协议实测可用」改为陈述当前行为（「……下均可使用」/「……下可用」），发版门禁的 `readme-process-narrative` 警告清零；验证证据保留在 CHANGELOG 中。
- 无配置、代码或能力变化；纯文档补丁。

## 0.2.1 — 2026-12-16

### 模型清单精简：只保留 `deepseek-flash`

- `cordis.patch.yml` 的 `sub2api.models` 只保留 `deepseek-flash`（`low / medium / high / xhigh / max` 五档），移除 `gpt-6.1-sol` 等其他模型示例。
- README 同步：模板/默认配置说明改为只有 `deepseek-flash`，去掉 GPT 类模型相关示例与说明；保留 `deepseek-flash` 的 `max` 档位与 Gemini 切换前置条件（先移除 `max` / `off`、改用 `/v1beta` 与 Gemini 模型）。
- 补丁版本（精简默认模型清单与文档，不新增/删除工具或协议能力）。

### 验证
- 真实 Loader（headless 沙箱，模型 overlay 取自本机 profile）：`sub2api` 的 `models` 只有 `deepseek-flash`（`low / medium / high / xhigh / max`；当时 `api: openai-completions`）；执行 `只回复 OK，不要调用任何工具。` → 输出 `OK`。
- 静态门禁：`check-provider-configs` / locale / `test/38` 通过。

## 0.2.0 — 2026-12-16

### 改回单一供应商：协议在设置页切换，而不是四个供应商（替换 0.1.0 的四路由方案）

- `cordis.patch.yml` 只保留一条 provider 路由 `sub2api`（显示名 `Sub2API`），移除 0.1.0 新增的 `sub2api-openai-chat` / `sub2api-openai-responses` / `sub2api-gemini` 三条路由。四种协议改由 dsh 设置页自带的 **API 协议** 下拉切换（对应 `providers.sub2api.api`：`anthropic-messages` / `openai-completions` / `openai-responses` / `google-generative-ai`）。
- 为了让切换协议后配置仍然合法，单供应商配置做了取舍：
  - 去掉路由级 `compat.forceAdaptiveThinking: true`：它只被 Anthropic 协议接受，保留它时切到其它协议会被 `llm-pi-ai` 判为整条路由配置错误（没有模型的协议能接受该 compat）；
  - 各模型的 `reasoningEfforts` 为 `low / medium / high / xhigh / max`：**保留 `deepseek-flash`（ds-f）的 `max` 思考档位，不因 Gemini 校验而降级**；五档在 Anthropic 与 OpenAI 三种协议下实测均可用。去掉 `off` / `minimal`（OpenAI 协议下 `off:` 留空不等于关闭 DeepSeek 思考，GPT 在 OpenAI 协议下拒绝 `minimal` / `none`）。Gemini API 的表单只接受 `minimal / low / medium / high / xhigh` 且值必须与档位名相同、没有 `off` / `max`；切到 Gemini API 保存前需要先移除 `max` / `off` 并换用 Gemini 模型（README 已写明；这是 DSH 表单校验，无法靠配置绕过）。
- 示例模型去掉在账号池已返回 404 的 `glm-5.3-flash`，保留 `deepseek-flash` 与 `gpt-6.1-sol`（后者在 OpenAI 两种协议下可用，在限制 `/v1/messages` dispatch 的分组里走 Anthropic 协议会被网关拒绝）。
- README 重写为「单供应商 + 设置页切换协议」用法：说明切换入口（设置 → 模型 → Sub2API → 高级设置 → API 协议）、各协议 `baseURL` 写法（Anthropic / OpenAI 两种协议共用 Sub2API 根地址；Gemini API 需 `根地址 + /v1beta`、换 Gemini 模型并先移除 `max` / `off` 档位）、档位（含 `max`）的由来、模型发现地址与已知限制。
- `package.json` 与 `locale/*.json` 描述改为「一个供应商即可切换四种协议」。

### 验证
- 真实 Loader（headless devkit 沙箱，模型 overlay 取自本机 profile；四种协议各跑一次 `只回复 OK，不要调用任何工具。`，均是同一家供应商 `sub2api`）：
  - OpenAI Chat Completions（`api: openai-completions`，根地址 `baseURL`，`deepseek-flash` / `max`）→ 输出 `OK`；
  - Anthropic Messages（`api: anthropic-messages`，不写 `forceAdaptiveThinking`，`deepseek-flash` / `max`）→ 输出 `OK`；
  - OpenAI Responses（`api: openai-responses`，根地址 `baseURL`，`deepseek-flash` / `max`）→ 输出 `OK`；
  - Gemini API（`api: google-generative-ai`，`baseURL: 根地址/v1beta`，`gemini-2.5-flash` / `high`）→ 请求到达网关，网关返回 `503 No available Gemini accounts: no available accounts`（本机 Sub2API 分组无可用 Gemini 账号，属网关部署缺口；配置校验与路由构建均通过）。
- 档位矩阵（网关最小请求）：`deepseek-flash` 的 `max` 在 Anthropic Messages / OpenAI Chat / OpenAI Responses 均返回 200；`gpt-6.1-sol` 在上述两种 OpenAI 协议接受 `low / medium / high / xhigh / max`，在 Chat 拒绝 `minimal` / `none`。
- 模板沙箱（`inheritModel: false`，安装本插件）：合成配置里只有一条 `sub2api` provider；运行任务通过配置校验，仅在占位域名处 `ECONNRESET`（预期）。
- 静态门禁：`check-provider-configs` / locale / tool-names / client-bundle / lint / release 全绿。

## 0.1.0 — 2026-12-16

### 支持全部四种接口协议
- `cordis.patch.yml` 从单一的 `sub2api`（Anthropic Messages）扩展为四条 provider 路由，覆盖 `llm-pi-ai` 支持的全部协议：
  - `sub2api` → `anthropic-messages`，`baseURL` 用网关根地址；
  - `sub2api-openai-chat` → `openai-completions`，`baseURL` 带 `/v1`；
  - `sub2api-openai-responses` → `openai-responses`，`baseURL` 带 `/v1`；
  - `sub2api-gemini` → `google-generative-ai`，`baseURL` 带 `/v1beta`。
- 各路由的 `models` 按协议给出可用思考档位：OpenAI 协议下 DeepSeek 的 `off` 写 `off: none` 才真正发送 `reasoning_effort: none` 关闭思考，GPT 类模型只声明 `low/medium/high/xhigh/max`；Gemini 协议只用 `low/medium/high`（线上值与档位名相同，无 Off）。
- README 重写为四协议版本：四条路由与各协议 `baseURL` 写法、Gemini API 需要 `gemini` 平台分组的 API Key、各协议 `reasoningEfforts` 语义、各协议模型发现地址。
- `package.json` 与 `locale/*.json` 的描述同步为四种协议。

### 验证
- devkit headless 真实 Loader 沙箱（模型 overlay 取自本机 profile 的 `llm-pi-ai`）：
  - `sub2api`（Anthropic Messages）/ `deepseek-flash` / `max` → 输出 `OK`；
  - `sub2api-openai-chat`（OpenAI Chat Completions）/ `gpt-6.1-sol` / `high` → 输出 `OK`；
  - `sub2api-openai-responses`（OpenAI Responses）/ `deepseek-flash` / `high` → 输出 `OK`；
  - `sub2api-gemini`（Gemini API）/ `gemini-2.5-flash` / `high` → 请求到达网关 `/v1beta`，网关返回 503 `No available Gemini accounts: no available accounts`（网关侧无可用 Gemini 账号；`llm-retry` 重试至 120 秒超时，不是配置/路由错误）。
- 模板配置另建沙箱（未继承模型 overlay、安装本插件）：`--dump-config` 合成出四条路由；运行任务通过配置校验后只在占位域名处连接失败（ECONNRESET，属预期）。

## 0.0.11 — 2026-11-27

### 改写 git 历史：清除历史版本里的网关 IP（**所有提交 SHA 变化**）

本仓库是公开仓库，而历史版本（`cordis.patch.yml` 与 `README.md`，最早可追到初始提交）里
写着作者的网关 IP。0.0.9 只在**当前**文件里换成了占位端点，历史里仍然可查；本次把整条历史里的
IP 替换为占位域名 `your-sub2api.example.com`。

- **内容不变**：改写后 HEAD 的 tree 与改写前完全一致（`git cat-file -p HEAD` 的 tree 相同），
  作者/邮箱/提交时间/提交信息逐条保留——**只有提交 SHA 变了**。
- **旧 clone 需要重新拉取**：`git fetch --all --tags --prune --force` 后 `git reset --hard origin/main`，
  或直接重新 clone。旧提交在本仓库已不可达（本地已 `gc --prune=now`），GitHub 侧按旧 SHA 可能仍
  短期可访问，但任何 ref 都不再指向它们。
- 备份：改写前的完整仓库（含全部 tag）已 bundle 保存到工作区外（`.scratch/backup-sub2api/`），
  用于复核，不随仓库分发。

## 0.0.10 — 2026-11-27

### 建立 CHANGELOG
- 新增本文件；README 增加「变更历史」指针；`package.json` 的 `files` 收录 `CHANGELOG.md`。

## 0.0.9 — 2026-11-27

### 公开仓库脱敏：默认端点不再是作者网关
- `cordis.patch.yml` 的默认 `baseURL` 从作者网关 IP 换成占位域名 `https://your-sub2api.example.com`，并注明在 profile 的 `cordis.patch.yml` 里按 id 覆盖即可。功能不变，用户需自行配置端点。

## 0.0.8 — 2026-11-26

### README 只描述当前版本
- README 整理为只描述当前版本（删掉两节「适配与验证记录」与作者网关 IP 等本机信息）；`package.json` 补 `repository` / `homepage` / `bugs`；首次建立发版 tag。
