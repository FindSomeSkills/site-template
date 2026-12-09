# CHANGELOG

## 0.2.0 — 2026-12-09

运营分册 `docs/GROWTH-OPS.md`：从一个 AI 视频站的 5 周记录里抽出可迁移的部分。

- 十个漏斗事件与服务端上报；访客 ID、首访来源、内部号与机器人过滤
- 实验系统：按每访客收入判断、48 小时窗口、最小样本、10% 对照、价格服务端核
- 三维拆数、扣手续费、三窗口对照；6 小时同时段报警与回滚边界
- 热点页的正确用法与限制；退款政策、上线纪律、踩坑清单
- `PLAYBOOK.md` 增加第九节，指向这份分册

## 0.1.0 — 2026-11-25

第一个可运行骨架。

- Astro + 纯 CSS 主题：浅色默认，`?theme=dark` 覆盖，三态切换位留在脚本里
- `?shot=1` 与 `?embed=1` 两个模式；`_headers` 带 `frame-ancestors`
- 工具页、报错页两种页面形态，中英各一套
- sitemap 由 `site.mjs` 生成，条数参与验收
- `verify.mjs`：构建 + 逐页检查 + sitemap 对账 + 调 `visual-check`
- `visual-check.mjs`：2 语言 × 浅/深/无 JS，深色亮度 < 70、浅色 > 140
- `shoot.mjs`：按 main 边界裁切 2x 截图
- `deploy.mjs`：Cloudflare Pages
- `sync-template.mjs`：shared / owned 分离，站点按需接受模板更新
