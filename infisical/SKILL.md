# Infisical

开源安全基础设施平台：密钥、证书、加密钥匙、特权访问、AI agent 访问一站式管理。

官方仓库：https://github.com/Infisical/infisical
文档：https://infisical.com/docs/documentation/getting-started/introduction

## 什么时候用

- 应用密钥散在 `.env`、CI、云平台各处，需要集中管理、版本化、轮换、防泄漏。
- 需要动态/短期凭据（如数据库临时账号），而不是长期静态密码。
- 要管 X.509 证书签发续期、代码签名，或自建 KMS 做加解密/签名。
- 管数据库、SSH、Kubernetes 等特权访问，要审批、会话记录、凭据轮换。
- 给 AI agent 调 LLM/GitHub/Slack 等 API，但不想把真实凭据交到 agent 手里（Agent Vault）。
- 扫仓库/本地文件里误提交的密钥，并用 pre-commit hook 拦住。

## 安装方式（需用户确认后才装）

- Infisical Cloud：https://app.infisical.com/login 免费注册（README 称最快方式）；涉及账号/付费需用户确认。
- 自托管：部署选项见 https://infisical.com/docs/self-hosting/overview ；已自托管的用 Upgrade Tool 规划升级。
- 本地跑（需 Git 与 Docker）：

```console
# Linux/macOS
git clone https://github.com/Infisical/infisical && cd "$(basename $_ .git)" && cp .env.example .env && docker compose -f docker-compose.prod.yml up
# Windows (Command Prompt)
git clone https://github.com/Infisical/infisical && cd infisical && copy .env.example .env && docker compose -f docker-compose.prod.yml up
```

起来后在 http://localhost:80 创建账号。

## 核心用法

- **Secrets Management**：按项目/环境（如 development、production）管密钥；Secret Syncs 同步到 GitHub、Vercel、AWS Secrets Manager 等，配合 Terraform、Ansible；版本化与 Point-in-Time Recovery 可回滚；Secret Rotation 定期轮换 PostgreSQL/MySQL/AWS IAM 等凭据；Dynamic Secrets 按需生成临时凭据；Secret Sharing 用限时/限次链接分享。
- **交付到应用**：Kubernetes Operator 把密钥送进工作负载并自动 reload；Infisical Agent 不改代码逻辑注入密钥；CLI 把密钥注入本地开发与 CI/CD；各语言 SDK（Node、Python、Go、Ruby、Java、.NET、PHP、Rust、C++）与 API。
- **Secret Scanning**：扫 GitHub/GitLab/Bitbucket 全历史与每次 push；本地 CLI 扫文件/目录/git 历史（140+ 种密钥类型）：

```console
infisical scan --verbose
infisical scan install --pre-commit-hook
```

- **Certificate Management**：内部私有 CA 层级，或接 Let's Encrypt、DigiCert、Microsoft AD CS 等外部 CA；profile/policy 控签发，enrollment 支持 API、ACME、EST、SCEP；续期、吊销（CRL）、库存、到期告警；证书同步到 AWS Certificate Manager、Azure Key Vault；Code Signing 签容器/安装包并留审计。
- **KMS**：钥匙留在 Infisical、应用经 API 用；创建/轮换/导入导出；encrypt/decrypt、sign/verify、MAC；KMIP 接存储/数据库；Kubernetes 静态加密、Sigstore Cosign 签名。
- **PAM**：用户用 SSO 身份，Infisical 即时 broker 到 PostgreSQL、SSH、Kubernetes、Windows AD 等；会话录制回放、凭据定时轮换、浏览器直连 SSH/RDP/数据库、访问需审批、特权账号发现导入。
- **Agent Vault**：agent 请求经代理在网络边界附上真实凭据，agent 本身拿不到密钥；Access Bundles 分组可调服务，Sessions 发限时授权（CLI 给 cron/容器/CI，API 给自有代码），Session Logs 加密存自有 S3。
- **Honey Tokens**：放诱饵凭据，有人用立即告警。

## 平台能力

- 用户认证 SSO/LDAP、SCIM 供给；机器身份支持 Kubernetes/GCP/Azure/AWS/OIDC/Universal Auth。
- RBAC、额外权限、临时访问、访问申请、审批流；审计日志可流式导出到外部日志服务。
- Gateway 无需开入站连接即可达私有网络资源。

## 注意事项/限制

- 本仓库 MIT 许可证，但 `ee` 目录为 premium enterprise 功能，需 Infisical license；托管 Cloud 与自托管 Enterprise 为付费线，使用前需用户确认。
- 安全漏洞不要开 GitHub issue 或发公开论坛，走 https://infisical.com/vulnerability-disclosure 私下报告。
- 自托管意味着密钥数据在自己基础设施上，运维与备份责任也在自己；本地试跑的 `.env` 含配置，勿提交仓库。
- README 只给功能地图，具体命令与配置以官方文档为准，不要凭记忆编 CLI 参数。
