# 开发环境设置

## Git Hooks

本仓库的 Git hooks 存放在 `.githooks/`（而非默认的 `.git/hooks/`），需要在克隆仓库后手动启用一次：

```
git config core.hooksPath .githooks
```

启用后，`pre-commit` hook 会对本次提交涉及的 Markdown 文档自动执行 `npx prettier --write` 并重新暂存。
