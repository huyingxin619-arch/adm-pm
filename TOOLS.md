# TOOLS.md — 工具配置

## mlamp 网关

- **baseUrl**: `https://llm-gateway.mlamp.cn/v1`
- **apiKey**: 在 `~/.openclaw-prd/agents/pm/agent/models.json` 中配置
- **默认模型**: `custom-llm-gateway-mlamp-cn/tencent/glm-5.2`

## Octo

- **bot名称**: ADM PM助手
- **bot ID**: `27xvrdnfc6ld216a898_bot`
- **botToken**: 已配置在 openclaw.json
- **apiUrl**: `https://im.deepminer.com.cn/api`
- **accountId**: `adm_pm_bot`

## Loop Issue 建单工具

- **建单走 octo-cli + bot token**，不走 octo-daemon（user token 反复过期）
- **octo-cli profile**: `adm_pm_bot`（bot token 认证，稳定）
- **建单命令**: `octo-cli loop task create --profile adm_pm_bot --workspace-id <workspace_id> ...`
- **workspace_id**: `1b1dd00c-1be9-4ceb-bddc-53280567820d`
- **octo-daemon**: 仅用于轮询脚本（只读 issue list/评论，过期不阻塞建单）

## OpenClaw 配置

- **配置文件**: `~/.openclaw-prd/openclaw.json`
- **模型配置**: `~/.openclaw-prd/agents/pm/agent/models.json`
- **Gateway 端口**: 18791
- **工作目录**: `/Users/adm/.openclaw-prd/workspace-pm`

## Git Remotes

- **origin**: `git@codex-adm-pm:0000987/adm_pm.git`（内部备份）
- **github**: `git@github-adm-pm:huyingxin619-arch/adm-pm.git`（skill loop 引用源，需保持 public）

---

_新增工具配置写在这里。_
