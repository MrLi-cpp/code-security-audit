# 附录：推荐工具清单 & 速查命令 & 高危项速查卡

## A. 推荐工具清单

| 工具 | 适用场景 | 技术栈 |
|------|----------|--------|
| `npm audit` / `yarn audit` | 依赖漏洞扫描 | Node.js |
| `pip-audit` | 依赖漏洞扫描 | Python |
| `Snyk` | 依赖 + 容器 + 代码漏洞扫描 | 通用 |
| `Trivy` | 容器镜像、文件系统、Git 仓库漏洞扫描 | 通用 |
| `OWASP Dependency-Check` | 依赖漏洞扫描 | 通用 |
| `git-secrets` / `gitleaks` / `truffleHog` | Git 历史敏感信息泄露扫描 | 通用 |
| `depcheck` | 未使用依赖检测 | Node.js |
| `vulture` | 未使用代码检测 | Python |
| `jscpd` | 重复代码检测 | 通用 |
| `SonarQube` | 代码质量、安全、重复、覆盖率综合扫描 | 通用 |
| `ESLint` + `security` 插件 | 代码安全规则静态分析 | Node.js |
| `Bandit` | Python 代码安全静态分析 | Python |
| `sqlmap` | SQL 注入自动化测试 | 通用 |
| `Burp Suite` / `OWASP ZAP` | Web 漏洞综合渗透测试 | 通用 |

## B. 快速自查命令

```bash
# === 敏感信息扫描 ===
git log --all --full-history -- .env                    # .env 是否曾提交
gitleaks detect --source . --verbose                    # gitleaks 全历史扫描
grep -r -E "(password|secret|api_key|private_key)" \
  --include="*.js" --include="*.ts" --include="*.py" . \
  2>/dev/null | grep -v node_modules | grep -v ".env."

# === 依赖安全 ===
npm audit --audit-level=high                            # Node.js 高危漏洞
pip-audit                                               # Python 依赖漏洞

# === 未使用代码（Node.js）===
npx depcheck                                            # 检测未使用依赖
npx jscpd --min-lines 5 --min-tokens 70 --reporters console .  # 重复代码

# === 未使用代码（Python）===
vulture . --min-confidence 80                           # 检测未使用变量/函数

# === 数据库 ===
# MySQL: SHOW INDEX FROM your_table;                    # 检查索引
# PostgreSQL: \d your_table                            # 检查索引
EXPLAIN ANALYZE SELECT * FROM ...;                      # 分析查询计划

# === 部署安全检查 ===
curl -I -s https://your-domain.com | grep -i \
  "strict-transport-security\|x-frame-options\|x-content-type-options\|x-xss-protection"

# === Git 大文件排查 ===
git rev-list --objects --all | git cat-file \
  --batch-check='%(objecttype) %(objectname) %(objectsize) %(restpath)' | \
  awk '$1 == "blob" && $3 > 10485760 {print $3, $4}'
```

## C. 高危项速查卡（一票否决项）

以下检查项必须 **100% 通过**，任何一项未通过均不得合并至主分支或部署生产：

- [ ] **1-1-1** SQL 注入防护（参数化查询）
- [ ] **1-1-3** 命令注入防护
- [ ] **1-2-1** 登录态全覆盖
- [ ] **1-2-4** 水平越权防护
- [ ] **1-2-5** 垂直越权防护
- [ ] **1-3-1** 无硬编码密钥
- [ ] **1-3-3** 错误信息脱敏（生产环境）
- [ ] **1-4-1** 文件上传安全校验
- [ ] **1-5-1 / 1-5-3** XSS 防护（输出编码 + DOM 型）
- [ ] **1-5-4** CSRF 防护
- [ ] **2-1-3** 异步异常捕获（防止进程崩溃）
- [ ] **2-2-1** 原子操作（库存/余额等关键字段）
- [ ] **2-3-2** 状态机流转合法性
- [ ] **2-3-5** 数据库事务一致性
- [ ] **4-2-1** 生产调试模式关闭
- [ ] **4-2-4** HTTPS 强制 + HSTS
- [ ] **4-2-5** 端口暴露最小化
