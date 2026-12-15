# Changelog

本插件的改动记在这里；版本号遵循 `.` 分段语义（大版本 = 结构性/破坏性，中版本 = 新能力，
小版本 = 修复与文档）。本文件自 0.0.10 起建立，更早的改动记录见 `git log`。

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
