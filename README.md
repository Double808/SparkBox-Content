# SparkBox Content

**SparkBox** 公开静态片单发布仓库（仅包含 9～13 岁科普视频的公开元数据索引与对话种子，不含任何音视频文件、用户数据或密钥）。

## 仓库结构

- `pack.json`：对外发布的完整主片单（保留历史已收录片目，每次上新将新片追加至 `items` 头部并递增 `version`）。
- `manifest.json`：轻量版本清单（记录 `version`、`publishedAt`、`itemCount` 与 `pack.json` 的 `sha256` 校验和）。
- `_headers`：静态托管响应头配置（Cloudflare Pages 自动生效，提供 JSON UTF-8、短缓存 + `ETag` 校验及 CORS）。

## 拉取地址

- **GitHub Raw**：`https://raw.githubusercontent.com/Double808/SparkBox-Content/main/pack.json`
- **jsDelivr 镜像**：`https://cdn.jsdelivr.net/gh/Double808/SparkBox-Content@main/pack.json`
- **自有域名（绑定 Cloudflare Pages 后）**：`https://content.littlesparkbox.com/pack.json`

## 更新规范

1. **增量累积、永不重复**：在本地基于现有 `pack.json` 合并新审核通过的条目，按 `platform:videoId` 去重；历史否决条目仅保存在运营本机 `rejected.json`，不提交本仓。
2. **版本递增 + 校验同步**：每次发版递增 `pack.json` 与 `manifest.json` 的 `version`，同步更新 `publishedAt`、`itemCount` 与 `sha256`。
3. **Git 历史即归档**：直接提交至 `main` 分支，由 Git 历史保留每一期完整快照。
