# HiveMtk 用户端

HiveMtk 是一个以 AI 驱动的客服/销售/内容投放一体化平台（中文界面优先，支持多语言）。

## 技术栈
- 后端：Go（Gin + GORM + PostgreSQL/pgvector + Redis）
- 前端：Vue 3.5 + Element Plus 2.9 + Pinia 3（`user-web/`）
- 客服 Widget 嵌入 SDK：原生 JS + Vite（`embed-sdk/`，iframe 嵌 `user-web` 的 `/chat/embed/:channel_ref`）
- 部署：宿主机 systemd + Docker（仅数据层 PG/Redis）+ Caddy

## 仓库结构
- `user-server/` — Go 后端（五层架构 Router → Controller → Service → Repository → Model）
- `user-web/` — 用户端 Web 工程
- `embed-sdk/` — 客服 Widget 嵌入 SDK
- `scripts/` — CI/验收/部署脚本
- `docs/` — 工程文档（总索引 `docs/DEV_DOCS_INDEX.md`，ADR 见 `docs/architecture/adr/`）

## 快速开始
```bash
make install    # 一键安装：.env + 数据层 + 模型 + 推理栈
make user-build # 编译后端二进制
make web-build  # 构建前端
make dev        # 后端热更新（air）
```

## 线上环境
- 线上域名：https://api.xjznpt.com
- 生产部署脚本：`scripts/deploy/`（step1-backup / step2-swap / step3-web / step4-full）

## 文档
- 工程开发文档总索引：`docs/DEV_DOCS_INDEX.md`
- 架构决策记录（ADR）：`docs/architecture/adr/`
