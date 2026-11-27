# Changelog

本插件的改动记在这里；版本号遵循 `.` 分段语义（大版本 = 结构性/破坏性，中版本 = 新能力，
小版本 = 修复与文档）。本文件自 0.0.10 起建立，更早的改动记录见 `git log`。

## 0.0.10 — 2026-11-27

### 建立 CHANGELOG
- 新增本文件；README 增加「变更历史」指针；`package.json` 的 `files` 收录 `CHANGELOG.md`。

## 0.0.9 — 2026-11-27

### 公开仓库脱敏：默认端点不再是作者网关
- `cordis.patch.yml` 的默认 `baseURL` 从作者网关 IP 换成占位域名 `https://your-sub2api.example.com`，并注明在 profile 的 `cordis.patch.yml` 里按 id 覆盖即可。功能不变，用户需自行配置端点。

## 0.0.8 — 2026-11-26

### README 只描述当前版本
- README 整理为只描述当前版本（删掉两节「适配与验证记录」与作者网关 IP 等本机信息）；`package.json` 补 `repository` / `homepage` / `bugs`；首次建立发版 tag。
