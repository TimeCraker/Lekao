# AGENTS.md — LeKao 仓库协作规范

> 本文件为 `lekao` 仓库跨 AI 工具统一协作入口；详细架构原理、目录速查与命令见 [CLAUDE.md](CLAUDE.md)，文档总览见 [docs/README.md](docs/README.md)。

## 1. 真相源优先级与文档约定

- **优先级**：当前用户指令 > 现行代码 / `package.json` / `prisma/schema.prisma` > [docs/ai-delivery/README.md](docs/ai-delivery/README.md) 与对应 Stage 交付包 > [README.md](README.md) > `docs/archive/` 历史背景。
- **归档免读**：`docs/archive/` 与 `docs/ai-delivery/archive/` 为历史背景、旧测试样本与已完成阶段的过程文件，默认无需读取。
- **规格驱动**：正式业务功能开发前须在 `docs/ai-delivery/` 确认活跃 Stage Spec（`DRAFT` 草案需用户评审转正）；外部运行回执、日志统一写入仓库外 `C:\Users\TimeCraker\Desktop\my_workspace\.ai-delivery-artifacts\lekao\<run-id>\`。

## 2. 硬约束红线

1. **共享 PostgreSQL `users` 表只读**：`User` / `UserRole` schema ownership 归 `ResumeAIX` 仓库，严禁执行 `prisma db push --force` / `--accept-data-loss`。生产 `.env` `DATABASE_URL` 必须保留连接池参数（`?connection_limit=4&pool_timeout=20`）。
2. **商业模式（web-only + 免费 T-Coin）**：移动端已定版 `web-only`（`S02` 已 `CANCELLED`）；错题集 Word 与周末反馈表导出完全在浏览器端运行、永久免费。
3. **UI 与内容安全**：严禁泄露密钥、验证码或真实学生 PII；修改图片静态资源时更新文件名避免浏览器缓存旧图；代码注释、提交信息遵从 `Conventional Commits + 中英文对照`。

## 3. 常用验证命令（详见 `package.json`）

- `pnpm typecheck` / `pnpm lint` / `pnpm format:check`
- `pnpm test`（Vitest 单测）/ `pnpm test:red`（红线契约套件）/ `pnpm test:e2e`（Playwright）
- `pnpm db:generate` / `pnpm db:validate` / `pnpm db:deploy`（部署仅用 `migrate deploy`）
