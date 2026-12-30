---
status: stable
owner: li-bs-auto-status
updated: 2026-12-30
kind: reference
---

# Auto Status 项目工作台

开发规范：[本项目 AGENTS](AGENTS.md) · [主仓规范](../AGENTS.md) · [本项目文档](docs/INDEX.md) · [脚本与依赖](package.json)。

本 SPA 提供项目概览、阶段与检查项、时间甘特、重点问题、碰撞一页纸及配置维护。页面入口在 [App.tsx](src/App.tsx)，请求统一由 [services](src/services/) 发出；具体组件职责见 [组件说明](src/components/README.md)。

使用 Node 22，在本目录执行 `npm ci`、`npm run dev`；Vite 默认端口 3005，开发代理配置见 [vite.config.ts](vite.config.ts)。跨环境 API 地址以 [配置](src/config.ts) 为准，不能把开发代理当成生产部署配置。

修改后运行 `npm run type-check`、`npm run build`，按变化范围选用 [package.json](package.json) 中的专项测试。权限脚本、真实浏览器验证的前提与证据边界见 [文档索引](docs/INDEX.md)；普通 mock 或单元测试不证明真实 IDaaS/附件服务通过。

业务身份消费统一 user-profile，受保护资源经服务层携带凭证读取。接口、数据所有权及写入边界只维护在 [后端 canonical API](../li_sicar/api/li-bs-auto-status/v1/README.md)。开发约束见 [AGENTS.md](AGENTS.md)，全局导航见 [主仓文档](../docs/INDEX.md)。
