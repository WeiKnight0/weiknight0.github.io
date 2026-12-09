# WeiKnight Personal Site

个人主页与作品档案，基于 Astro 构建并部署于 GitHub Pages。学习笔记在独立仓库维护，本站仅提供入口。

## 本地运行

需要 Node.js >= 22.12：

```bash
npm ci
npm run dev:site   # 开发预览（热更新）
npm run dev        # 构建并启动静态预览（http://127.0.0.1:4321/）
npm run check      # 类型检查与测试
npm run verify     # 校验构建产物链接与资源
```

## 部署

推送到 `main` 自动通过 `.github/workflows/pages.yml` 构建并发布到 GitHub Pages（`dev` 仅运行检查与构建）。
