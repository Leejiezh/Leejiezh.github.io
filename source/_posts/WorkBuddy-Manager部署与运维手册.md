---
title: "WorkBuddy Manager + workbuddy2api 部署与运维手册"
top: false
cover: false
img: /medias/featureimages/workbuddy-cover.jpg
toc: true
mathjax: false
date: 2026-11-29 19:55:36
password:
summary: 在 Ubuntu 上部署 WorkBuddy Manager 管理端与 workbuddy2api 上游网关的完整运维手册，覆盖架构、安装、首次登录、HTTPS 反代、配置更新、日常运维、故障排查与安全基线。
tags:
  - WorkBuddy
  - 部署运维
  - Docker
categories:
  - 运维
---

# WorkBuddy Manager + workbuddy2api 部署与运维手册

> **适用系统**：Ubuntu 22.04 / 24.04（x86_64）
> **部署形态**：管理端 WorkBuddy Manager 跑在宿主机（systemd），上游 workbuddy2api 跑在 Docker
> **基线版本**：v2.11.14（2026-11-11 发布）
> **文档核对日期**：2026-11-13
>
> 本文命令默认使用 `sudo`，目录使用官方默认值：
> 管理端 `/opt/workbuddy-manager`，上游 `/opt/workbuddy2api`。
> 如果你在安装时改了 `APP_DIR` / `UPSTREAM_DIR`，请把下文路径相应替换。

---

## 0. 快速开始（TL;DR）

```bash
# 0.1 确认 Docker 与 Compose 已安装
docker --version && docker compose version

# 0.2 下载发布包（国内网络慢可看 3.1 的镜像写法）
cd /root
wget https://github.com/ithtelab/workbuddy-manager/releases/download/v2.11.14/workbuddy-manager-v2.11.14.tar.gz

# 0.3 校验 sha256（必须与发布页一致）
sha256sum workbuddy-manager-v2.11.14.tar.gz
# v2.11.14 期望值：38e87a9feceb6af1e968d4656f7126bfc96ab69610ca70496b98e54641671beb

# 0.4 解压并一键安装
tar xzf workbuddy-manager-v2.11.14.tar.gz
cd workbuddy-manager-v2.11.14
sudo bash deploy/install.sh
```

安装完成后：

```bash
# 取初始管理员密码（用户名固定为 admin）
sudo cat /opt/workbuddy-manager/data/initial-admin-password.txt

# 本机自检
curl -s http://127.0.0.1:7864/api/healthz
curl -s http://127.0.0.1:7863/healthz
```

管理端只监听 `127.0.0.1:7864`，从自己电脑访问用 SSH 隧道：

```bash
ssh -N -L 7864:127.0.0.1:7864 你的用户名@服务器IP
# 然后在本机浏览器打开 http://127.0.0.1:7864
```

登录后第一件事：**设置 → 管理用户 → 修改 admin 密码**。

---

## 1. 架构与部署形态

### 1.1 两个服务分别是什么

| 组件 | 作用 | 本文部署方式 | 监听地址 |
|---|---|---|---|
| **workbuddy2api** | 上游网关：账号池调度、令牌刷新、OpenAI 兼容反代 | Docker 容器 `workbuddy2api` | `127.0.0.1:7863` |
| **WorkBuddy Manager** | 管理面板 + 对外网关：扫码纳管、签到保活、密钥分发、`/v1` 反代、日志统计 | 宿主机 systemd 服务 `workbuddy-web` | `127.0.0.1:7864` |

### 1.2 请求链路

```
下游客户端（OpenAI SDK / Claude Code / Cursor …）
        │  Bearer wbk_xxx（管理端分发的网关密钥）
        ▼
WorkBuddy Manager  :7864   ── 鉴权、配额、IP/模型白名单、日志、/v1 反代
        │  上游 api_key（内部使用，不用发给客户端）
        ▼
workbuddy2api 容器 :7863   ── 账号选择、并发控制、熔断、令牌刷新
        │
        ▼
腾讯 CodeBuddy / copilot.tencent.com
```

> **重要**：下游客户端应指向**管理端的 `/v1`**（`http://服务器:7864/v1` 或
> `https://你的域名/v1`），不要直接指向 `7863`。7863 的 `api_key` 是内部凭据，
> 直接暴露会绕过管理端的密钥、配额、IP 白名单和审计。

### 1.3 本文形态与“全容器”形态的区别

你当前 WSL 里是「管理端容器 + 上游容器」；本文采用官方推荐的「管理端 systemd +
上游 Docker」。两者数据目录和端口一致，主要差别：

| 项目 | 本文（systemd） | 全容器 |
|---|---|---|
| 管理端进程 | 宿主机 `workbuddy-web.service` | `workbuddy-manager` 容器 |
| 管理端代码位置 | `/opt/workbuddy-manager`（可写） | 容器可写层 |
| 面板一键更新 | 直接写 `/opt` 并重启服务 | 写容器层；**更新后不要 `docker compose up -d`**，否则退回镜像旧代码 |
| 管理端连上游 | `127.0.0.1:7863` | Docker 网络服务名 `http://workbuddy2api:7863` |

本文后续只讲 systemd 形态；全容器形态的注意事项见附录 C。

---

## 2. 部署前检查

### 2.1 最低要求

| 项目 | 要求 | 说明 |
|---|---|---|
| CPU / 内存 | 1 核 / 1 GB 起，建议 2 GB | 上游 Go 编译时内存占用较高 |
| 磁盘 | `/opt` 至少 3 GB 可用 | 镜像 + 源码 + 数据 + 日志 |
| 系统 | Ubuntu 22.04 / 24.04，x86_64 | 22.04 自带 Python 3.10，24.04 自带 3.12 |
| Python | ≥ 3.9 | 安装脚本会检查 |
| Docker | Engine + Compose v2 | 上游只提供 Docker 部署方式 |
| 端口 | `7863`、`7864` 未被占用 | 默认只绑回环 |
| 外网 | 能访问腾讯接口与 GitHub | 扫码授权、更新需要 |

### 2.2 逐项检查命令

```bash
# 系统与架构
lsb_release -a
uname -m

# Python（需要 ≥3.9）
python3 --version

# Docker 与 Compose（需要有 docker compose 子命令）
docker --version
docker compose version

# 端口占用（无输出或只有 grep 自身 = 空闲）
ss -ltnp | grep -E ':(7863|7864)\b' || echo "7863/7864 空闲"

# 资源
df -h /opt
free -h

# 时区（建议 Asia/Shanghai，定时签到按本地小时执行）
timedatectl
```

如果 `docker compose version` 报错，按你的 Docker 安装方式补装 Compose 插件：

```bash
# Docker 官方仓库安装的 Docker
sudo apt install -y docker-compose-plugin

# Ubuntu 发行版自带的 docker.io（部分版本）
sudo apt install -y docker-compose-v2
```

### 2.3 时区与时间同步

```bash
sudo timedatectl set-timezone Asia/Shanghai
sudo timedatectl set-ntp true
timedatectl
```

### 2.4 网络预检

```bash
# 腾讯接口（扫码、上游调用）
curl -I -m 10 https://copilot.tencent.com

# GitHub（下载发布包、一键更新）
curl -I -m 10 https://github.com
curl -I -m 10 https://api.github.com
```

国内机器访问 GitHub 经常超时，不影响“先离线装好”，但会影响后续一键更新。
两种处理方式见 **3.1（下载走镜像）** 和 **7.3（更新走镜像/代理）**。

---

## 3. 正式部署

### 3.1 下载发布包

**方式一：直连 GitHub（推荐先试）**

```bash
cd /root
VERSION=v2.11.14
wget -O workbuddy-manager-${VERSION}.tar.gz \
  https://github.com/ithtelab/workbuddy-manager/releases/download/${VERSION}/workbuddy-manager-${VERSION}.tar.gz
```

**方式二：走 GitHub 加速镜像（国内推荐）**

```bash
cd /root
VERSION=v2.11.14
wget -O workbuddy-manager-${VERSION}.tar.gz \
  https://gh-proxy.com/https://github.com/ithtelab/workbuddy-manager/releases/download/${VERSION}/workbuddy-manager-${VERSION}.tar.gz
```

> 镜像只负责下载；装完之后程序自身的“一键更新”也可以配置镜像，
> 见本文 7.3。`gh-proxy.com` 不可用时可以换 `gh-proxy.org` 或其他可信加速服务。

**方式三：本机下载后上传**

如果服务器完全访问不了 GitHub，可以在能上网的电脑上下载
`workbuddy-manager-v2.11.14.tar.gz`，再用 `scp` 上传：

```bash
scp workbuddy-manager-v2.11.14.tar.gz 你的用户名@服务器IP:/root/
```

### 3.2 校验发布包

```bash
cd /root
sha256sum workbuddy-manager-v2.11.14.tar.gz
```

v2.11.14 的官方 sha256：

```
38e87a9feceb6af1e968d4656f7126bfc96ab69610ca70496b98e54641671beb
```

必须与
<https://github.com/ithtelab/workbuddy-manager/releases/tag/v2.11.14>
发布说明里的“产物校验（sha256）”一致。**不一致就不要解压安装**，重新下载。

解压后也可以再用发布包里的脚本核对一次：

```bash
tar xzf workbuddy-manager-v2.11.14.tar.gz
cd workbuddy-manager-v2.11.14
bash deploy/verify-release.sh ../workbuddy-manager-v2.11.14.tar.gz \
  38e87a9feceb6af1e968d4656f7126bfc96ab69610ca70496b98e54641671beb
```

### 3.3 执行一键安装

```bash
cd /root/workbuddy-manager-v2.11.14
sudo bash deploy/install.sh
```

安装脚本会依次完成：

1. **预检**：root 权限、Python ≥3.9、Docker / Compose、端口占用、目录合法性
2. **安装上游**：
   - 使用发布包内自带的 `upstream/` 源码（无需联网拉源码）
   - 生成 `config.json`，写入随机 `api_key`
   - 把 `auths/`、`data/` 属主设为 `10001:10001`
   - 把 compose 端口收敛为 `127.0.0.1:7863`
   - `docker compose up -d --build` 构建并启动容器，等待 `/healthz` 就绪
3. **安装管理端**：
   - 创建服务账号 `workbuddy`（uid 10001；若 10001 已被占用会退回 root 并警告）
   - 复制代码到 `/opt/workbuddy-manager`，创建 venv 并安装 Python 依赖
   - 注册 `workbuddy-web.service`，把 `workbuddy` 加入 `docker` 组
   - 写入 polkit 规则，允许服务账号重启自己的 unit（一键更新需要）
   - 启动服务并等待初始密码写入日志/文件
4. **验证**：检查管理端与上游连通性，打印访问地址与初始密码

首次执行时，上游 Go 构建需要几分钟（取决于机器性能和网络），属正常现象。

#### 可选安装参数

| 变量 / 参数 | 默认值 | 说明 |
|---|---|---|
| `APP_DIR` | `/opt/workbuddy-manager` | 管理端目录 |
| `UPSTREAM_DIR` | `/opt/workbuddy2api` | 上游目录 |
| `MANAGER_PORT` | `7864` | 管理端端口 |
| `UPSTREAM_PORT` | `7863` | 上游端口 |
| `PY` | `/usr/bin/python3` | Python 解释器 |
| `UPSTREAM_SRC` | 发布包内 `upstream/` | 指定其他上游源码（目录 / tar.gz / zip） |
| `--skip-upstream` | 否 | 已有上游，只装管理端 |

示例：

```bash
sudo APP_DIR=/opt/wbm UPSTREAM_DIR=/srv/workbuddy2api \
  MANAGER_PORT=7864 UPSTREAM_PORT=7863 \
  bash deploy/install.sh
```

> 改了目录或端口后，本文所有路径/端口都要同步替换。

### 3.4 安装后验证

```bash
# 管理端服务状态
systemctl status workbuddy-web --no-pager

# 上游容器
sudo docker ps --filter name=workbuddy2api

# 管理端存活
curl -s http://127.0.0.1:7864/api/healthz
# 期望：{"ok":true,"service":"workbuddy-manager"}

# 上游存活（无需鉴权）
curl -s http://127.0.0.1:7863/healthz
# 期望包含 total / healthy 等账号数信息

# 管理端到上游的连通性（含上游状态）
curl -s http://127.0.0.1:7864/healthz
```

如果 `workbuddy-web` 没起来：

```bash
sudo journalctl -u workbuddy-web -n 100 --no-pager
```

### 3.5 可选：使用预构建的上游镜像

不想在服务器上编译 Go 时，可以改用官方发布的上游镜像。把
`/opt/workbuddy2api/docker-compose.yml` 里的 `build: .` 换成：

```yaml
services:
  wb2api:
    image: ghcr.io/ithtelab/workbuddy2api:<版本>
    # 其余 container_name / restart / ports / volumes 保持不变
```

然后：

```bash
cd /opt/workbuddy2api
sudo docker compose pull
sudo docker compose up -d
```

注意事项：

- 镜像 tag 以 Release 页为准；长期运行建议钉版本号，不要用 `latest`
- 改用镜像后，面板“一键更新”不再维护上游源码；升级上游 = 改 `image:` 的 tag +
  `docker compose up -d`
- 镜像里不带真实配置，`config.json` 仍由宿主机挂载

---

## 4. 首次登录与使用

### 4.1 获取初始密码

安装脚本会打印，也会落盘：

```bash
sudo cat /opt/workbuddy-manager/data/initial-admin-password.txt
```

或者从日志里找：

```bash
sudo journalctl -u workbuddy-web | grep -A3 '初始管理员'
```

用户名固定为 `admin`。**修改密码后，这个明文文件会被自动删除。**

### 4.2 登录并修改密码

从本机通过 SSH 隧道访问：

```bash
ssh -N -L 7864:127.0.0.1:7864 你的用户名@服务器IP
```

浏览器打开 `http://127.0.0.1:7864`，用 `admin` + 初始密码登录，然后：

**设置 → 管理用户 → 修改密码**

建议同时确认：

- **设置 → 系统**：`WB_SECURE_COOKIE` 在 HTTPS 环境下应为 `true`（或保持 `auto` 且反代正确透传 `X-Forwarded-Proto`）
- **设置 → 安全**：按需配置入站 IP 白名单
- **设置 → 上游**：确认上游地址是 `http://127.0.0.1:7863`，状态为“正常”

### 4.3 添加账号（扫码）

1. 进入 **账号** 页
2. 点右上角 **添加账号**
3. 用微信 / QQ 扫码并授权
4. 授权成功后会自动签到、写入 `/opt/workbuddy2api/auths/` 并重载上游
5. 稍等片刻，账号会出现在列表中，积分与有效期自动刷新

> 扫码是交互式的，无法在安装脚本里自动化。二维码加载需要服务器能访问腾讯接口；
> 如果二维码出不来，先在服务器上执行 `curl -I https://copilot.tencent.com` 检查出网。

### 4.4 创建网关密钥

进入 **密钥** 页 → **新建密钥**，按需设置：

- **限定版本**：国内版 / 国际版 / 不限制
- **绑定上游**：配置了多个上游时用于账号池隔离
- **有效期**：留空或 0 = 永不过期
- **最大 IP 数 / IP 白名单**
- **模型白名单**
- **Token 配额 / 积分配额**：两者独立，任一超限即拒绝

密钥明文**只在创建时展示一次**，请立即保存。格式形如 `wbk_xxxxxxxx`。

### 4.5 下游接入

#### OpenAI 兼容（Chat Completions）

```bash
curl https://wb.example.com/v1/chat/completions \
  -H "Authorization: Bearer wbk_xxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5.2",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": true
  }'
```

Python：

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://wb.example.com/v1",
    api_key="wbk_xxxxxxxx",
)
```

#### Anthropic Messages（Claude Code / Cursor / Cline）

```bash
export ANTHROPIC_BASE_URL=https://wb.example.com       # 根路径，不带 /v1
export ANTHROPIC_AUTH_TOKEN=wbk_xxxxxxxx
export ANTHROPIC_MODEL=glm-5.2
```

#### 查询密钥剩余额度

```bash
curl https://wb.example.com/v1/usage -H "Authorization: Bearer wbk_xxxxxxxx"
```

该接口只读面板已记录的数字，不会向上游发起请求，额度用尽/过期时也能查。
适合放进自己的监控脚本。

---

## 5. 远程访问与 HTTPS（可选但推荐）

**默认只监听回环，这是安全基线，不要为了省事改成 `0.0.0.0` 直接暴露。**

### 5.1 方案一：SSH 隧道（无域名、临时使用）

```bash
ssh -N -L 7864:127.0.0.1:7864 你的用户名@服务器IP
```

本机浏览器访问 `http://127.0.0.1:7864`。关闭 SSH 连接即断开。

适合：只给自己用、临时管理、服务器没有公网域名。

### 5.2 方案二：Nginx + HTTPS（公网访问）

前提：域名已解析到服务器，80/443 可访问。

1）安装 Nginx 与 Certbot：

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
```

2）创建站点配置：

```bash
sudo tee /etc/nginx/sites-available/workbuddy.conf >/dev/null <<'NGINX'
server {
    listen 80;
    server_name wb.example.com;

    # 必须大于管理端请求体上限（WB_GATEWAY_MAX_BODY_MB，默认 32 MB）
    client_max_body_size 64m;

    location / {
        proxy_pass http://127.0.0.1:7864;

        proxy_set_header Host              $host;
        # 管理端判定真实来源 IP 的首选依据
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";

        # 流式对话需要较长超时
        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
NGINX

sudo ln -sf /etc/nginx/sites-available/workbuddy.conf /etc/nginx/sites-enabled/workbuddy.conf
sudo nginx -t
sudo systemctl reload nginx
```

3）申请证书并自动改成 HTTPS：

```bash
sudo certbot --nginx -d wb.example.com
```

4）在管理端 `.env` 里确认 Cookie 走 Secure：

```bash
# /opt/workbuddy-manager/.env
WB_SECURE_COOKIE=true
```

保存后重启：

```bash
sudo systemctl restart workbuddy-web
```

> 用 1Panel / 宝塔等面板时，反代目标填 `http://127.0.0.1:7864`，
> 并确保它透传 `X-Real-IP`、`X-Forwarded-For`、`X-Forwarded-Proto`，
> 超时至少 300 秒。不同面板的默认值不一定正确，配完用下面的“验证”确认。

#### 验证真实 IP 是否生效

```bash
# 不带密钥请求一次 /v1/usage（会 401），然后看管理端「安全 → IP 访问日志」
curl -s https://wb.example.com/v1/usage
# 新增记录的来源 IP 应该是你的公网 IP，而不是 127.0.0.1 或 CDN 网段
```

### 5.3 前面套了 Cloudflare 时

只设置 `X-Real-IP $remote_addr` 不够：请求经过 CDN 时 `$remote_addr` 是 CDN
边缘节点，所有用户会被记成同一个 IP。需要用 Nginx 的 `realip` 模块还原：

```bash
{
  curl -fsS https://www.cloudflare.com/ips-v4
  curl -fsS https://www.cloudflare.com/ips-v6
  echo
  echo 'real_ip_header CF-Connecting-IP;'
  echo 'real_ip_recursive on;'
} | sed -E '/^[0-9a-fA-F:.]+\/[0-9]+$/ { s/^/set_real_ip_from /; s/$/;/ }' \
  | sudo tee /etc/nginx/conf.d/cloudflare-realip.conf

sudo nginx -t && sudo systemctl reload nginx
```

要点：

- `set_real_ip_from` 只能限定为 CDN 网段，不能写 `0.0.0.0/0`
- CF 网段会变化，建议每月更新一次
- 应用侧不用改，`X-Real-IP` 仍指向 `$remote_addr`，此时它已是真实客户端 IP

### 5.4 防火墙

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

**不要把 7863 / 7864 放进防火墙放行列表。** 它们已经绑定在 `127.0.0.1`，
公网访问不到；需要远程管理时走 SSH 隧道或反代。

> 注意：Docker 发布端口走的是 iptables 的 `DOCKER` 链，会绕过 `ufw` 的 `INPUT`
> 规则。本文的 compose 已把上游端口收敛为 `127.0.0.1:7863`，所以不受影响；
> 如果你手工改成了 `7863:7863`，`ufw deny 7863` 是挡不住的。

---

## 6. 配置修改指南

### 6.1 配置分层：先搞清楚改哪里

| 配置类型 | 位置 | 修改方式 | 生效方式 |
|---|---|---|---|
| 账号、密钥、模型映射、定时任务、IP 规则 | 管理面板 | 页面操作 | 保存即生效（部分会重载上游） |
| 管理端进程参数（端口、Cookie、代理、更新源等） | `/opt/workbuddy-manager/.env` | 编辑文件 | `systemctl restart workbuddy-web` |
| systemd 运行参数（监听地址、端口、沙箱） | `/etc/systemd/system/workbuddy-web.service` | 编辑 unit | `daemon-reload` + `restart` |
| 上游账号池参数（并发、熔断、冷却、调度） | `/opt/workbuddy2api/config.json` | 面板或编辑文件 | 重启上游容器 |

> **优先用面板**：面板写入的配置和手改的是同一份 `config.json`，
> 但面板会做校验并自动重载上游，降低改坏的风险。

### 6.2 管理端 `.env`

安装脚本只会复制 `.env.example`，不会自动创建 `.env`。需要时：

```bash
sudo cp /opt/workbuddy-manager/.env.example /opt/workbuddy-manager/.env
sudo chown root:workbuddy /opt/workbuddy-manager/.env
sudo chmod 640 /opt/workbuddy-manager/.env
sudo nano /opt/workbuddy-manager/.env
sudo systemctl restart workbuddy-web
```

常用变量：

| 变量 | 默认 | 说明 |
|---|---|---|
| `WB_MANAGER_HOST` | `127.0.0.1` | 管理端监听地址；不要轻易改 `0.0.0.0` |
| `WB_MANAGER_PORT` | `7864` | 管理端端口（**改端口还要改 unit 的 ExecStart**，见 6.3） |
| `WB_SECURE_COOKIE` | `auto` | HTTPS 环境建议 `true`；`auto` 依赖反代透传协议头 |
| `WB_SESSION_DAYS` | `1` | 会话总时长上限（天） |
| `WB_SESSION_IDLE_HOURS` | `12` | 空闲多久失效（小时），0 = 关闭空闲判定 |
| `WB2API_BASE` | `http://127.0.0.1:7863` | 上游地址，systemd 形态保持回环 |
| `WB2API_KEY` | 空 | 留空则自动读 `/opt/workbuddy2api/config.json` 的 `api_key` |
| `WB2API_MODE` | `docker` | 上游运行方式：`docker` / `systemd` / `native` |
| `WB2API_CONTAINER` | `workbuddy2api` | 上游容器名 |
| `WB_AUTH_DIR` | `/opt/workbuddy2api/auths` | 账号授权目录 |
| `WB_UPSTREAM_CONFIG` | `/opt/workbuddy2api/config.json` | 上游配置文件 |
| `WB_UPSTREAM_DIR` | `/opt/workbuddy2api` | 上游源码目录（更新、脚本用） |
| `WB_DATA_DIR` | `/opt/workbuddy-manager/data` | 管理端数据目录 |
| `WB_GITHUB_MIRROR` | 空 | 更新镜像，如 `https://gh-proxy.com/` |
| `WB_GITHUB_TOKEN` | 空 | 提高 GitHub API 限额；走镜像时不发送 |
| `WB_UPDATE_PROXY` | 空 | 一键更新下载代理，如 `http://127.0.0.1:7890` |
| `WB_HTTP_PROXY` | 空 | 面板访问腾讯等外部接口的出口代理 |
| `WB_TRUST_PROXY` | `1` | 是否采信反代头 |
| `WB_TRUSTED_PROXY_CIDRS` | 回环 | 反代不在本机时，把反代网段加进来 |
| `WB_GATEWAY_RATE_PER_MIN` | `120` | 每密钥每分钟请求上限，0 = 不限 |
| `WB_GATEWAY_MAX_BODY_MB` | `32` | 网关请求体上限（反代 `client_max_body_size` 要更大） |
| `WB_TAP_ENABLED` | `0` | v2.11.14 新增：调用抓包，默认关闭 |
| `WB_TAP_RETENTION_DAYS` | `7` | 抓包保留天数 |
| `WB_SYNC_UPSTREAM` | 空（视为 1） | 一键更新时是否同步上游源码；自己改过就设 0 |
| `WB_SYNC_DEPLOY` | `1` | 一键更新时是否同步 `deploy/`；改过 unit 可设 0 |
| `WB_ADMIN_PASSWORD` | 空 | 仅**首次启动**生效；随机密码会落盘 |

> `EnvironmentFile` 里的值会覆盖 unit 里同名的 `Environment=` 默认值。
> 但 `ExecStart` 里的 `--port 7864` 是硬编码的，**改端口必须同时改 unit**。

### 6.3 修改监听地址 / 端口

默认配置（推荐保持）：

- 管理端：`127.0.0.1:7864`
- 上游：`127.0.0.1:7863`

如果确实要改管理端端口：

```bash
sudo sed -i 's/7864/新的端口/g' /etc/systemd/system/workbuddy-web.service
sudo systemctl daemon-reload
sudo systemctl restart workbuddy-web
```

如果确实要改上游端口，需要同时改三处：

1. `/opt/workbuddy2api/docker-compose.yml` 的端口映射
2. `/opt/workbuddy-manager/.env` 的 `WB2API_BASE`
3. `/etc/systemd/system/workbuddy-web.service` 的 `WB2API_BASE`（如果 unit 里有）

然后：

```bash
cd /opt/workbuddy2api && sudo docker compose up -d
sudo systemctl daemon-reload
sudo systemctl restart workbuddy-web
```

### 6.4 上游 `config.json`

文件：`/opt/workbuddy2api/config.json`
权限：属主 `workbuddy`，容器以只读方式挂载。

修改前先备份：

```bash
sudo cp /opt/workbuddy2api/config.json \
  /opt/workbuddy2api/config.json.bak-$(date +%F-%H%M)
```

常用字段：

| 字段 | 示例 | 作用 |
|---|---|---|
| `listen` | `":7863"` | 容器内监听端口，**不要改**（改了容器映射也要改） |
| `api_key` | 随机 32 位十六进制 | 管理端连上游用；改它会导致两边不一致 |
| `cooldown.soft_rate` | `"600s"` | 模型级软限流初始冷却 |
| `cooldown.soft_rate_max` | `"2h"` | 软限流最长冷却 |
| `schedule.checkin_hours` | `[9, 21]` | 每天签到的小时（当地时间） |
| `schedule.checkin_enabled` | `true` | 是否启用自动签到 |
| `schedule.travel_enabled` / `activity_enabled` / `keepalive_enabled` / `school_enabled` / `cat_enabled` | `true` | 其他自动任务开关 |
| `admin.enabled` | `false` | 是否允许管理端在线执行停用/冷却/清冷却等操作 |
| `global.enabled` | `true` | 是否启用全局上游 |
| `pool.max_in_flight` | `3` | **单账号**最大并发 |
| `pool.max_in_flight_global` | `2` | 全局并发上限 |
| `pool.breaker_threshold` | `3` | 连续失败多少次触发熔断 |
| `pool.breaker_cooldown` | `"30m"` | 熔断初始冷却 |
| `pool.degrade_threshold` | `5` | 降级阈值 |
| `pool.expiring_soon` | `"168h"` | 积分临期预警窗口 |
| `session_sticky.enabled` | `true` | 同一会话粘性到同一账号 |
| `session_sticky.ttl` | `"30m"` | 粘性时长 |
| `upstream.timeout_seconds` | `120` | 上游请求超时 |
| `upstream.idle_timeout_seconds` | `300` | 流式空闲超时 |
| `prompt.mode` | `"passthrough"` | 提示词处理模式 |
| `upstash.url` / `upstash.token` | 空 | 可选的多实例共享状态 |

修改流程：

```bash
# 1. 备份
sudo cp /opt/workbuddy2api/config.json /opt/workbuddy2api/config.json.bak

# 2. 编辑
sudo nano /opt/workbuddy2api/config.json

# 3. 校验 JSON（不通过就别重启）
python3 -m json.tool /opt/workbuddy2api/config.json >/dev/null && echo "JSON OK"

# 4. 重启上游生效
cd /opt/workbuddy2api && sudo docker compose restart

# 5. 验证
curl -s http://127.0.0.1:7863/healthz
```

> 面板「设置 → 上游配置」保存后会自动写这份文件并尝试重载容器。
> 手改和面板改不要同时进行，避免互相覆盖。

### 6.5 面板内常用设置

| 想做的事 | 面板位置 |
|---|---|
| 加账号、签到、测活、重登 | 账号 |
| 新建/编辑密钥、看配额与白名单 | 密钥 |
| 看账号健康度、冷却、有效期 | 仪表盘 |
| 调整签到/旅行/活跃/保活时间 | 设置 → 定时任务 |
| 多上游、上游地址与 api_key | 设置 → 上游 |
| 模型别名映射 | 设置 → 模型映射 |
| 入站 IP 白/黑名单、审计日志 | 安全 |
| 管理用户、改密码 | 设置 → 管理用户 |
| 一键更新、GitHub 镜像/Token | 设置 → 系统更新 |
| 调用抓包（v2.11.14） | 日志 → 调用抓包 |

### 6.6 修改配置的安全流程

1. 先备份对应文件
2. 能通过面板改的，优先用面板
3. 改 JSON/环境变量后做格式校验
4. 重启后立即检查：`systemctl status`、两个 `healthz`、面板能否登录
5. 出问题就用备份回滚，再重启

---

## 7. 后续如何更新

### 7.1 方式一：面板一键更新（推荐）

登录管理端 → **设置 → 系统更新**，选择：

| 模式 | 作用 | 适用场景 |
|---|---|---|
| **全部更新** | 上游 + 管理端 | 常规升级 |
| **仅上游** | 只更新 workbuddy2api | 上游有修复 / 新模型 |
| **仅管理端** | 只更新控制台 | 界面或管理功能升级 |

更新在后台执行，页面会显示进度和日志，期间服务可能短暂重启，页面会自动重连。

**会保留**：账号授权（`auths/`）、上游配置（`config.json`）、管理端数据库、密钥与日志。
**会校验**：发布包的 sha256 与文件大小；不一致会拒绝安装。

### 7.2 方式二：命令行更新

```bash
cd /opt/workbuddy-manager
sudo ./venv/bin/python deploy/update.py --target both
```

`--target` 可选：`manager` / `upstream` / `both`。

更新完成后检查：

```bash
cat /opt/workbuddy-manager/.version
systemctl status workbuddy-web --no-pager
cd /opt/workbuddy2api && sudo docker compose ps
curl -s http://127.0.0.1:7864/api/healthz
```

### 7.3 国内网络：让更新走镜像或代理

方式一：面板 **设置 → 系统更新 → GitHub 镜像加速**，填：

```
https://gh-proxy.com/
```

方式二：写进 `/opt/workbuddy-manager/.env`：

```dotenv
WB_GITHUB_MIRROR=https://gh-proxy.com/
# 或者用你自己的代理
# WB_UPDATE_PROXY=http://127.0.0.1:7890
```

然后重启管理端：

```bash
sudo systemctl restart workbuddy-web
```

补充说明：

- 版本检测与发布包下载会**先走镜像、失败自动回退直连**
- 走镜像时不会发送 `WB_GITHUB_TOKEN`（镜像会把请求转给第三方）
- 如果只是 GitHub API 限流导致“检测更新失败（403）”，可以配置
  `WB_GITHUB_TOKEN`（只需公共仓库 Releases 只读权限），额度从 60 次/小时
  提升到 5000 次/小时

### 7.4 更新失败 / 更新后打不开面板

先看日志：

```bash
sudo journalctl -u workbuddy-web -n 150 --no-pager
cd /opt/workbuddy2api && sudo docker compose logs --tail=100
```

**救砖方法：用新发布包重跑安装脚本。**

```bash
cd /root
# 下载并校验新版本，步骤同第 3 节
tar xzf workbuddy-manager-vX.Y.Z.tar.gz
cd workbuddy-manager-vX.Y.Z
sudo bash deploy/install.sh
```

重跑安装脚本会：

- 更新 `/opt/workbuddy-manager` 里的代码与依赖
- 重新生成 systemd unit
- **保留**已有的 `/opt/workbuddy2api/config.json`、`auths/`、`data/`
- **保留** `/opt/workbuddy-manager/data/`（数据库、用户、密码）

如果只是上游容器坏了：

```bash
cd /opt/workbuddy2api
sudo docker compose up -d --build
sudo docker compose logs --tail=100
```

> 更新失败时不要先删 `data/` 或 `auths/`，那会丢账号和面板数据。
> 先备份，再排查。

### 7.5 更新注意事项

- 面板显示“有新版本”不代表必须马上更新；先看 Release 说明里的破坏性变更
- 更新前建议做一次备份（见 8.2）
- 自己改过上游源码：在 `.env` 设 `WB_SYNC_UPSTREAM=0`，否则更新会覆盖你的修改
- 自己改过 systemd unit：设 `WB_SYNC_DEPLOY=0`，否则 `deploy/` 会被同步覆盖
- 更新后如果面板正常但上游异常，先看 `docker compose logs`，再重跑上游构建

---

## 8. 日常运维

### 8.1 常用命令

| 操作 | 命令 |
|---|---|
| 管理端状态 | `systemctl status workbuddy-web --no-pager` |
| 管理端日志（实时） | `sudo journalctl -u workbuddy-web -f` |
| 管理端日志（今天） | `sudo journalctl -u workbuddy-web --since today` |
| 重启管理端 | `sudo systemctl restart workbuddy-web` |
| 上游状态 | `cd /opt/workbuddy2api && sudo docker compose ps` |
| 上游日志（实时） | `cd /opt/workbuddy2api && sudo docker compose logs -f --tail=100` |
| 重启上游 | `cd /opt/workbuddy2api && sudo docker compose restart` |
| 重建上游 | `cd /opt/workbuddy2api && sudo docker compose up -d --build` |
| 管理端存活 | `curl -s http://127.0.0.1:7864/api/healthz` |
| 上游存活 | `curl -s http://127.0.0.1:7863/healthz` |
| 上游账号池状态 | 见下方命令 |
| 磁盘占用 | `df -h /opt && sudo du -sh /opt/workbuddy*` |

查看上游账号池状态（需要 `api_key`）：

```bash
KEY=$(sudo python3 -c "import json;print(json.load(open('/opt/workbuddy2api/config.json'))['api_key'])")
curl -s -H "Authorization: Bearer $KEY" http://127.0.0.1:7863/status | python3 -m json.tool
```

> 这条命令会把 `api_key` 放进 shell 变量，不要把它贴到工单、群聊或日志里。

### 8.2 备份与恢复

#### 必须备份的内容

| 路径 | 内容 | 丢失后果 |
|---|---|---|
| `/opt/workbuddy2api/auths/` | 每个账号的授权凭据 | 需要重新扫码 |
| `/opt/workbuddy2api/config.json` | 上游配置 + `api_key` | 需要重新配置，管理端连不上上游 |
| `/opt/workbuddy2api/data/` | 账号池状态 `state.json` | 丢失冷却/积分等运行状态 |
| `/opt/workbuddy-manager/data/` | `manager.db`、`users.json`、初始密码文件 | 丢失密钥、日志、用户、会话 |
| `/opt/workbuddy-manager/.env` | 管理端环境变量（若有） | 丢失自定义配置 |

#### 备份命令

为了 SQLite 数据一致，先停服务再打包：

```bash
# 1. 停止写入
sudo systemctl stop workbuddy-web
cd /opt/workbuddy2api && sudo docker compose stop

# 2. 打包（固定文件名，避免跨分钟时分两次写入不同文件）
BK=/root/wb-backup-$(date +%F-%H%M).tar.gz
sudo tar czf "$BK" \
  -C /opt \
  workbuddy2api/auths \
  workbuddy2api/config.json \
  workbuddy2api/data \
  workbuddy-manager/data

# 如果创建了 .env，一并加入
[ -f /opt/workbuddy-manager/.env ] && sudo tar rf "$BK" -C /opt workbuddy-manager/.env

# 3. 恢复服务
sudo systemctl start workbuddy-web
cd /opt/workbuddy2api && sudo docker compose start
```

备份文件含账号凭据和会话密钥，**必须**：

```bash
sudo chmod 600 /root/wb-backup-*.tar.gz
# 建议再拷贝到另一台机器或对象存储
```

#### 恢复步骤

```bash
# 1. 停服务
sudo systemctl stop workbuddy-web
cd /opt/workbuddy2api && sudo docker compose down

# 2. 解包（会覆盖同名文件，先确认备份是对的）
sudo tar xzf /root/wb-backup-YYYY-MM-DD-HHMM.tar.gz -C /opt

# 3. 恢复属主
sudo chown -R 10001:10001 /opt/workbuddy2api/auths /opt/workbuddy2api/data
sudo chown workbuddy:workbuddy /opt/workbuddy2api/config.json
sudo chown -R workbuddy:workbuddy /opt/workbuddy-manager/data
[ -f /opt/workbuddy-manager/.env ] && sudo chown root:workbuddy /opt/workbuddy-manager/.env

# 4. 启动
cd /opt/workbuddy2api && sudo docker compose up -d
sudo systemctl start workbuddy-web

# 5. 验证
curl -s http://127.0.0.1:7864/api/healthz
curl -s http://127.0.0.1:7863/healthz
```

#### 定期备份

可以加一条 root 的 cron（每周日 04:00）：

```cron
0 4 * * 0 root /bin/bash -c 'systemctl stop workbuddy-web; cd /opt/workbuddy2api && docker compose stop; tar czf /root/wb-backup-$(date +\%F).tar.gz -C /opt workbuddy2api/auths workbuddy2api/config.json workbuddy2api/data workbuddy-manager/data; cd /opt/workbuddy2api && docker compose start; systemctl start workbuddy-web'
```

> cron 里的 `%` 需要转义成 `\%`。更稳妥的做法是写成独立脚本再调用。

### 8.3 账号与权限维护

账号文件位置：

```bash
ls -l /opt/workbuddy2api/auths/
# 形如 workbuddy-<uid>.json，权限应为 -rw-------，属主 10001
```

如果出现 `Permission denied` 或面板显示账号数为 0：

```bash
sudo chown -R 10001:10001 /opt/workbuddy2api/auths /opt/workbuddy2api/data
sudo chmod 600 /opt/workbuddy2api/auths/*.json 2>/dev/null || true
cd /opt/workbuddy2api && sudo docker compose restart
```

> 不要手工编辑账号 JSON 文件；重新扫码或从备份恢复即可。

### 8.4 日志与磁盘

- 管理端日志：`journalctl -u workbuddy-web`
- 上游日志：`docker compose logs`
- 管理端数据库：`/opt/workbuddy-manager/data/manager.db`（含 WAL 文件）
- 启动抓包后：抓包数据也会写入管理端数据库，注意 8.2 的备份体积和磁盘余量

查看占用：

```bash
sudo du -sh /opt/workbuddy-manager/data /opt/workbuddy2api/data
sudo du -sh /var/lib/docker
```

清理日志（不要删数据库）：

```bash
sudo journalctl --vacuum-time=14d
```

---

## 9. 故障排查

### 9.1 快速对照表

| 现象 | 最可能的原因 | 处理 |
|---|---|---|
| 服务器上 `curl 127.0.0.1:7864` 正常，自己电脑打不开 | 只监听回环 | 用 SSH 隧道或配 Nginx 反代 |
| 打开 `http://服务器:7863` 显示 `404 page not found` | 正常现象 | 7863 是纯 API，没有网页 |
| 面板显示“反代上游不可用” | 上游容器没起 / 端口不通 / api_key 不一致 | 看 `docker compose ps`、`healthz`、`config.json` |
| 扫码后账号没出现 | `auths/` 权限不对 / 上游没重载 | 查权限、看上游日志、重启上游 |
| 保存设置后上游没重载 | 管理端服务账号不在 docker 组 | 见 9.4 |
| 请求报 503、日志有 `server misbehaving` | Docker DNS 瞬断 | 见 9.3 |
| 首次构建很久 / 失败 | Go / Alpine / APK 源慢 | 见 9.5 |
| 更新检测失败（403 / timeout） | GitHub 限流或网络 | 配 `WB_GITHUB_TOKEN` / 镜像，见 7.3 |
| 更新后面板打不开 | 新代码/依赖问题 | 用新发布包重跑 `install.sh`，见 7.4 |
| 忘记管理员密码 | 初始密码文件被改密后删除 | 见 9.6 |

### 9.2 7863 返回 404 是正常的

`7863` 是上游网关，只提供 API，没有网页。可用的接口：

```bash
curl -s http://127.0.0.1:7863/healthz
curl -s -H "Authorization: Bearer $KEY" http://127.0.0.1:7863/status
curl -s -H "Authorization: Bearer $KEY" http://127.0.0.1:7863/v1/models
```

管理端已经把上游状态可视化，日常不需要直接开 7863。

### 9.3 上游日志出现 `lookup copilot.tencent.com ... server misbehaving`

这是 Docker 内置 DNS（`127.0.0.11`）转发失败，常见于宿主机 DNS 抖动或
`systemd-resolved` 异常。处理：

```bash
# 1. 先确认容器内 DNS 是否恢复
sudo docker exec workbuddy2api nslookup copilot.tencent.com

# 2. 如果持续失败，给 Docker 配置公共 DNS
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "dns": ["223.5.5.5", "119.29.29.29"]
}
EOF
sudo systemctl restart docker

# 3. Docker 重启后把上游拉起来
cd /opt/workbuddy2api && sudo docker compose up -d

# 4. 验证
curl -s http://127.0.0.1:7863/healthz
```

> 重启 Docker 会影响本机所有容器；有 `restart: unless-stopped` 的会自动恢复，
> 其他容器请自行确认。

### 9.4 面板操作上游时报 permission denied

管理端以 `workbuddy` 用户运行，需要能访问 `/var/run/docker.sock`。安装脚本
默认已把它加入 `docker` 组。检查：

```bash
id workbuddy
sudo -u workbuddy docker ps
```

如果第二条报权限错误：

```bash
sudo usermod -aG docker workbuddy
sudo systemctl restart workbuddy-web
```

> `docker` 组等价于宿主 root。如果你不接受这个权限，可以在安装时用
> `WBM_NO_DOCKER_GROUP=1` 跳过，但面板的“重载上游 / 一键更新上游”功能会降级，
> 需要到宿主机手动执行 `docker compose` 命令。

### 9.5 首次构建慢或失败

上游 Dockerfile 已默认使用国内友好的源：

- Go 模块：`GOPROXY=https://goproxy.cn,direct`
- Alpine 包：`APK_MIRROR=mirrors.aliyun.com`

仍失败时可以显式指定：

```bash
cd /opt/workbuddy2api
sudo docker compose build \
  --build-arg GOPROXY=https://goproxy.cn,direct \
  --build-arg APK_MIRROR=mirrors.aliyun.com
sudo docker compose up -d
```

管理端 Python 依赖装得慢/失败时，给 pip 换源后重跑安装脚本：

```bash
sudo PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple \
  bash /root/workbuddy-manager-v2.11.14/deploy/install.sh
```

或者先写全局 pip 配置：

```bash
sudo mkdir -p /etc/pip
sudo tee /etc/pip/pip.conf >/dev/null <<'EOF'
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
EOF
```

### 9.6 忘记管理员密码

先看初始密码文件是否还在（改过密码后会被删除）：

```bash
sudo ls -l /opt/workbuddy-manager/data/initial-admin-password.txt
```

如果文件不存在，只能重置管理用户：

```bash
# 1. 备份（必须）
sudo systemctl stop workbuddy-web
sudo cp /opt/workbuddy-manager/data/users.json \
  /opt/workbuddy-manager/data/users.json.bak-$(date +%F-%H%M)

# 2. 删除用户文件，重启后会重新生成 admin 和随机密码
sudo rm /opt/workbuddy-manager/data/users.json
sudo systemctl start workbuddy-web

# 3. 读取新密码
sudo cat /opt/workbuddy-manager/data/initial-admin-password.txt
```

> 这会清空所有管理用户并使现有会话失效；业务数据（密钥、日志）在
> `manager.db` 中不受影响，但请先备份 `users.json` 再操作。

### 9.7 二维码加载不出来

管理端生成授权链接需要访问腾讯接口。先在服务器上确认出网：

```bash
curl -I -m 10 https://copilot.tencent.com
sudo docker exec workbuddy2api wget -qO- http://127.0.0.1:7863/healthz
```

如果服务器本身访问不了腾讯，需要配置代理（`/opt/workbuddy-manager/.env`）：

```dotenv
WB_HTTP_PROXY=http://127.0.0.1:7890
```

然后重启管理端。注意 `WB_HTTP_PROXY` 只影响管理端访问外部接口，内网与回环
目标始终直连。

### 9.8 更新检测失败

- **403**：GitHub API 未认证限额（60 次/小时/IP）用完了。配置 `WB_GITHUB_TOKEN`
- **timeout / 卡在 0%**：配 `WB_GITHUB_MIRROR` 或 `WB_UPDATE_PROXY`，见 7.3
- 确认服务器时间准确：`timedatectl`，时间偏差过大会导致 TLS 失败

---

## 10. 安全基线

部署完成后，至少确认以下几点：

1. **管理端只监听回环**：`ss -ltnp | grep 7864` 应看到 `127.0.0.1:7864`
2. **上游只监听回环**：`ss -ltnp | grep 7863` 应看到 `127.0.0.1:7863`
3. **公网只开放 22 / 80 / 443**，管理面通过 HTTPS 反代访问
4. **修改 admin 初始密码**，使用强密码
5. **每个下游单独发密钥**，按需设置 IP / 模型白名单和配额；定期轮换
6. **不要分享** `auths/`、`config.json`、`data/`、`.env` 和备份包
7. **定期备份**并校验能恢复
8. **谨慎开启调用抓包**：它会保存完整对话内容，默认关闭
9. **理解 docker 组风险**：安装脚本把 `workbuddy` 加入 docker 组是为了面板能
   管理上游容器；这等价于宿主 root。不接受时用 `WBM_NO_DOCKER_GROUP=1` 安装
10. **保持系统更新**：`sudo apt update && sudo apt upgrade`

> 管理端默认不暴露 `/docs` 和 `/openapi.json`（`WB_ENABLE_DOCS=0`）。
> 需要调试 API 时临时改为 1，用完改回。

---

## 附录 A：目录与端口清单

```
管理端  /opt/workbuddy-manager          :7864（127.0.0.1）
  ├─ server/        后端代码
  ├─ web/out/       前端静态产物
  ├─ deploy/        安装/更新脚本
  ├─ venv/          Python 虚拟环境
  ├─ .env           可选环境变量
  └─ data/
      ├─ manager.db                   SQLite 主库
      ├─ users.json                   管理用户 + 会话密钥（0600）
      └─ initial-admin-password.txt   初始密码（改密后删除）

上游    /opt/workbuddy2api              :7863（127.0.0.1）
  ├─ docker-compose.yml
  ├─ config.json                     上游配置 + api_key
  ├─ auths/                          账号授权文件（10001:10001，0600）
  └─ data/state.json                 账号池运行状态

systemd  /etc/systemd/system/workbuddy-web.service
```

| 端口 | 服务 | 是否对公网 |
|---|---|---|
| 7864 | WorkBuddy Manager | 否（走反代/隧道） |
| 7863 | workbuddy2api | 否 |
| 80 / 443 | Nginx | 是（按需） |
| 22 | SSH | 是（建议限制来源） |

---

## 附录 B：命令速查

```bash
# 状态
systemctl status workbuddy-web --no-pager
cd /opt/workbuddy2api && sudo docker compose ps
curl -s http://127.0.0.1:7864/api/healthz
curl -s http://127.0.0.1:7863/healthz

# 日志
sudo journalctl -u workbuddy-web -f
cd /opt/workbuddy2api && sudo docker compose logs -f --tail=100

# 重启
sudo systemctl restart workbuddy-web
cd /opt/workbuddy2api && sudo docker compose restart

# 更新
cd /opt/workbuddy-manager
sudo ./venv/bin/python deploy/update.py --target both

# 备份（停服后）
sudo systemctl stop workbuddy-web
cd /opt/workbuddy2api && sudo docker compose stop
sudo tar czf /root/wb-backup-$(date +%F-%H%M).tar.gz -C /opt \
  workbuddy2api/auths workbuddy2api/config.json workbuddy2api/data \
  workbuddy-manager/data
sudo systemctl start workbuddy-web
cd /opt/workbuddy2api && sudo docker compose start

# 权限修复
sudo chown -R 10001:10001 /opt/workbuddy2api/auths /opt/workbuddy2api/data
cd /opt/workbuddy2api && sudo docker compose restart

# 版本
cat /opt/workbuddy-manager/.version
```

---

## 附录 C：与当前 WSL 全容器部署的差异

| 项目 | 本文（官方推荐） | 你当前 WSL |
|---|---|---|
| 管理端 | systemd `workbuddy-web` | `workbuddy-manager` 容器 |
| 管理端镜像/代码 | 发布包代码 + venv | `ghcr.io/ithtelab/workbuddy-manager:latest` |
| 上游 | `/opt/workbuddy2api` + 本地构建 | 同左，但与管理端共享 Docker 网络 |
| 管理端连上游 | `127.0.0.1:7863` | `http://workbuddy2api:7863` |
| 数据目录 | `/opt/workbuddy-manager/data` | `/opt/workbuddy-manager/data`（bind mount） |
| 更新后注意 | 直接写 `/opt`，重启服务即可 | **不要** `docker compose up -d`，否则退回镜像旧代码 |

> 如果你以后想把当前 WSL 的管理端从 v2.11.12 升到 v2.11.14：
> 容器形态请在面板里用“一键更新”，不要用 `docker compose up -d` 重建；
> 升级镜像本身要用发布包里的 Dockerfile 构建。

---

## 附录 D：参考链接

- 项目主页：<https://github.com/ithtelab/workbuddy-manager>
- 部署指南：<https://github.com/ithtelab/workbuddy-manager/blob/main/deploy/README.md>
- 使用指南：<https://github.com/ithtelab/workbuddy-manager/blob/main/docs/usage.md>
- 更新日志：<https://github.com/ithtelab/workbuddy-manager/blob/main/CHANGELOG.md>
- 发布包：<https://github.com/ithtelab/workbuddy-manager/releases>
- v2.11.14 校验值：`38e87a9feceb6af1e968d4656f7126bfc96ab69610ca70496b98e54641671beb`

> 官方文档会随版本更新，本文与 v2.11.14 的发布包核对过；
> 升级到新版本后，若 `deploy/install.sh` 或 `.env.example` 有变化，以发布包内为准。
