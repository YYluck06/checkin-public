# checkin-public

签到工作流运行器。**这里只有 workflow，不含任何脚本和凭据。**

实际代码在私有库 [`YYluck06/checkin`](https://github.com/YYluck06/checkin)，workflow 通过 `PRIVATE_REPO_TOKEN` 检出后执行。

## 为什么拆两个库

- 私有库跑 Actions 消耗免费额度（每月 2000 分钟），公开库不限量
- 公开库的 workflow 文件所有人可见，但 `secrets.*` 不可见、日志里自动打码
- 脚本源码留在私有库，公开库只暴露「什么时候跑、跑什么参数」

## 需要配置的 Secrets

`Settings → Secrets and variables → Actions`

### 必填

| Secret | 说明 |
|---|---|
| `PRIVATE_REPO_TOKEN` | 能读私有库 `YYluck06/checkin` 的 PAT（Fine-grained，只勾 Contents: Read） |

### 签到凭据（二选一）

**方式 A：账号密码**（推荐，不会过期）

| Secret | 说明 |
|---|---|
| `XINGCHI_EMAIL` / `XINGCHI_PASSWORD` | 星驰API 登录邮箱与密码 |
| `OPENMINDS_EMAIL` / `OPENMINDS_PASSWORD` | OpenMinds |
| `OMNIAI_EMAIL` / `OMNIAI_PASSWORD` | OmniAi |

**方式 B：Token**（会过期，需手动更新）

| Secret | 说明 |
|---|---|
| `XINGCHI_TOKEN` / `OPENMINDS_TOKEN` / `OMNIAI_TOKEN` | 浏览器 `localStorage.auth_token` |
| `TOKEN` | 三站同号时统一用一个 |

### 代理（可选）

| Secret | 说明 |
|---|---|
| `PROXY_URI` | 节点链接，如 `vless://...`、`socks5://user:pass@host:port` |
| `CHECKIN_PROXY` | 现成代理，如 `http://127.0.0.1:22822` |
| `PROXY_SUB` | 订阅链接 |
| `SINGBOX_PORT` | 本地转发端口，默认 2080 |

> 日志里代理地址只显示协议名（`socks5://***`），IP / 端口 / 密码全部隐藏。

### 通知（可选）

| Secret | 说明 |
|---|---|
| `TG_BOT_TOKEN` | Telegram Bot Token |
| `TG_CHAT_ID` | 接收消息的 chat id |

## 保活

每次运行都会更新 `time.txt` 并提交。GitHub 对 60 天无提交的仓库会暂停定时任务，这个提交就是为了防止它。

## 手动触发

`Actions → 每日签到 → Run workflow`

- `only`：只跑某一站
- `dry_run`：只看状态不领取
- `dump`：打印接口原始 JSON（调试用）
