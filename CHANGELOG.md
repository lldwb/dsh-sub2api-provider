# Changelog

本插件的改动记在这里；版本号遵循 `.` 分段语义（大版本 = 结构性/破坏性，中版本 = 新能力，
小版本 = 修复与文档）。本文件自 0.0.10 起建立，更早的改动记录见 `git log`。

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
