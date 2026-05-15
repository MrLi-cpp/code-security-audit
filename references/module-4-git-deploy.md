# 模块四：版本控制与部署安全（Git & Deployment Audit）

> 涵盖提交记录检查、部署与运行时安全配置。

## 4.1 提交记录检查

| # | 检查项 | 优先级 | 检查方法 |
|---|--------|--------|----------|
| 4-1-1 | **敏感信息历史泄露**：使用 `git-secrets`/`gitleaks`/`truffleHog` 扫描本次分支提交历史 | 【高危】 | 在 CI/CD 中集成扫描，即使文件已删除 Git 历史仍可恢复 |
| 4-1-2 | **提交信息规范**：遵循 Conventional Commits，无 `fix bug`、`update` 等模糊描述 | 【建议】 | 检查最近 20 条 commit message 可读性 |
| 4-1-3 | **大文件误提交**：无视频/二进制/日志文件（>10MB）误提交 | 【建议】 | 使用 `git rev-list --objects --all | git cat-file --batch-check` 检查 |

## 4.2 部署与运行时

| # | 检查项 | 优先级 | 检查方法 |
|---|--------|--------|----------|
| 4-2-1 | **调试模式关闭**：生产环境已关闭调试模式（`NODE_ENV=production`、`DEBUG=False`） | 【高危】 | 检查生产环境变量，确认调试中间件未加载 |
| 4-2-2 | **HTTP 方法限制**：仅暴露必要的 HTTP 方法，关闭 TRACE/OPTIONS 滥用 | 【建议】 | 检查 Nginx/Apache/网关配置中的 `limit_except` |
| 4-2-3 | **HTTPS 与 HSTS**：强制 HTTPS（80→301→443），响应头含 `Strict-Transport-Security` | 【必查】 | 使用 `curl -I https://your-site.com` 检查 |
| 4-2-4 | **安全响应头**：已配置 `X-Content-Type-Options`、`X-XSS-Protection`、`Referrer-Policy`、`CSP` | 【中危】 | 使用 securityheaders.com 或 `curl` 检查 |
| 4-2-5 | **端口暴露最小化**：仅暴露必要端口（80/443/22），数据库/Redis/管理后台不公网暴露 | 【高危】 | 使用 `nmap` 或云安全组配置检查 |
| 4-2-6 | **服务版本隐藏**：隐藏 Web 服务器版本号，错误页不暴露技术栈 | 【建议】 | 检查响应头中 `Server: nginx/1.18.0` 等版本泄露 |
