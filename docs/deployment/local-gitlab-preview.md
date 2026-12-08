# 内网预览站部署（GitLab CI + Docker 镜像）

> 用途：在本地 GitLab 的 `main` 分支 push 后，自动构建 Docker 镜像并部署到**内网服务器**，
> 供运营、产品先评审；确认无误后再推送 GitHub，走原有 Actions 流程发布公网。
>
> 链路：Runner（shell executor）`docker build` → 推 GitLab Container Registry →
> 内网服务器 `docker pull` → `docker run`（独立容器名/端口/env，健康检查 + 自动回滚）。

## 架构与流程

```
本地开发
  └─ git push local main             （local = 自建 GitLab）
       └─ GitLab CI（Runner，内网，shell executor）
            ├─ build-image：docker build → push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
            └─ deploy：SSH 到服务器
                         ├─ docker login $CI_REGISTRY
                         ├─ docker pull 镜像
                         ├─ 替换容器（独立名称/端口/env 文件/内存上限）
                         ├─ 健康检查（失败自动回滚上一镜像）
                         └─ 清理本地归档标签（默认保留 3 个）
                         ↓
内网浏览器访问 http://<服务器内网IP>:3001
                         ↓
评审通过后：git push origin main    （origin = GitHub）
                         └─ 原有 GitHub Actions → 阿里云 ECS 公网发布
```

**隔离性设计**（服务器上还有其他服务时要关注）：

- 不修改 `/etc/docker/daemon.json`（修改会重启 daemon，影响其他容器）；
- 容器独立命名、独立端口、独立 env 文件、独立归档标签；
- 设置内存上限 `--memory 768m` 和日志轮转 `max-size=10m/max-file=3`；
- 只清理自己的 `deployed-*` 标签，绝不执行 `docker system prune` / `image prune`。

## 与公网发布的关系

建议在本地仓库配置两个远端：

```bash
git remote -v
# local     git@<内网 GitLab>:<group>/stationospro-docs.git
# origin    git@github.com:StationPC-Technology/stationospro-docs.git
```

- 日常提交只推 GitLab：`git push local main` → 内网预览站自动更新；
- 评审通过后再推公网：`git push origin main` → 触发现有 `.github/workflows/deploy.yml`；
- 不建议用 GitLab 的仓库镜像（Mirror）自动同步到 GitHub——那样会绕过「评审通过才发布」的门禁。

## 前置条件

- **GitLab 自建在内网**（或至少 Runner 与服务器内网互通）。`gitlab.com` 的公共 Runner 无法访问内网，不适用本方案。
- GitLab 已启用 **Container Registry**，且 Runner 与预览服务器都能访问其 HTTPS 地址。
- Runner 使用 **shell executor**，宿主机已安装 Docker，Runner 用户已加入 `docker` 组。
- 预览服务器已安装 Docker 与 `curl`，SSH 用户已加入 `docker` 组。
- 服务器内网 IP 固定（或内网 DNS 名称固定），因为 `NEXT_PUBLIC_SITE_URL` 在构建时内联。

## 1. GitLab Container Registry

在 GitLab 项目页面确认 **Packages & Registries → Container Registry** 可用。
自建 GitLab 的 Registry 地址由 `/etc/gitlab/gitlab.rb` 的 `registry_external_url` 决定，
CI 中通过内置变量 `$CI_REGISTRY` / `$CI_REGISTRY_IMAGE` 自动注入，无需手写。

> Registry 需要 HTTPS。若内网 Registry 只有 HTTP，Docker 需要 `insecure-registries`
> 配置（会重启 daemon）；本方案不推荐，建议给内网 Registry 配一个证书或使用内网域名 + 证书。

## 2. 服务器初始化（一次性）

以下命令在预览服务器上执行。

### 2.1 Docker 权限

```bash
# SSH 用户需要能执行 docker（加入 docker 组后需重新登录生效）
sudo usermod -aG docker <ssh用户>
# 重新登录后验证
docker info >/dev/null && echo "docker OK"
```

### 2.2 部署目录与运行时环境变量

```bash
sudo mkdir -p /opt/stationnas-docs-preview
sudo tee /opt/stationnas-docs-preview/preview.env >/dev/null <<'EOF'
FEEDBACK_API_URL=https://api.spcnasos.com/open-api/v1/feedback/help-center
FEEDBACK_API_TOKEN=<从生产环境复制>
EOF
sudo chmod 600 /opt/stationnas-docs-preview/preview.env
# CI 的 SSH 用户需要能读写该目录（存放部署脚本与 incoming 临时文件）
sudo chown -R <ssh用户>:<ssh用户组> /opt/stationnas-docs-preview
```

> 预览站保留文档反馈转发，关闭 PostHog（PostHog 是构建时变量，CI 里已置空）。
> 预览站提交的反馈会进入生产反馈系统；如需区分来源，请后端按 token 维度区分环境。

### 2.3 端口与防火墙

```bash
# 检查 3001 是否已被占用（被占用就改 PREVIEW_PORT）
ss -lntp | grep ':3001' || echo "3001 空闲"

# 只对办公网段开放（示例）
sudo ufw allow from 192.168.0.0/16 to any port 3001 proto tcp
# firewalld 示例：
# sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.0.0/16" port port="3001" protocol="tcp" accept'
# sudo firewall-cmd --reload
```

## 3. GitLab Runner

- 给 Runner 注册 tag `preview-deploy`（或修改 `.gitlab-ci.yml` 的 `default.tags`），否则 job 会一直 pending。
- shell executor：job 直接使用 Runner 宿主机的 Docker，不需要拉 `docker:dind` 镜像。
- Runner 用户必须在 `docker` 组：`sudo usermod -aG docker <runner用户>`，然后重启 Runner。
- 预拉基础镜像一次（之后走本地缓存）：

```bash
docker pull node:22-alpine
```

如果 Runner 机器拉取困难，可在能出网的机器上 `docker save` / `docker load`，或先把镜像推进内网 Registry，再用 `NODE_IMAGE` 变量指定内网地址（见下）。

- `npm ci` 默认使用 `https://registry.npmmirror.com`（通过 Dockerfile 的 `NPM_REGISTRY` 构建参数）。
  内网有私有源时，在 CI 变量里设置 `NPM_REGISTRY` 覆盖。

## 4. GitLab CI/CD 变量

在 GitLab 项目 → Settings → CI/CD → Variables 添加：

| 变量 | 类型 | 示例 | 说明 |
|---|---|---|---|
| `PREVIEW_SITE_URL` | Variable | `http://192.168.1.50:3001` | **构建时内联**，改值后需重新构建 |
| `PREVIEW_DEPLOY_HOST` | Variable | `192.168.1.50` | 服务器内网 IP 或内网 DNS |
| `PREVIEW_DEPLOY_USER` | Variable | `deploy` | SSH 用户（需在 docker 组） |
| `PREVIEW_SSH_PRIVATE_KEY` | **File** | 部署私钥 | 见 4.1 |
| `PREVIEW_SSH_KNOWN_HOSTS` | **File** | `ssh-keyscan` 输出 | 见 4.1 |
| `PREVIEW_REGISTRY_USER` | Variable | Deploy Token 用户名 | read_registry 权限 |
| `PREVIEW_REGISTRY_PASSWORD` | Variable（Masked） | Deploy Token 密码 | read_registry 权限 |
| `PREVIEW_DEPLOY_PORT` | Variable（可选） | `22` | SSH 端口 |
| `PREVIEW_DEPLOY_PATH` | Variable（可选） | `/opt/stationnas-docs-preview` | 部署目录 |
| `PREVIEW_PORT` | Variable（可选） | `3001` | 宿主机端口 |
| `PREVIEW_CONTAINER` | Variable（可选） | `stationnas-docs-preview` | 容器名 |
| `PREVIEW_ENV_FILE` | Variable（可选） | `/opt/stationnas-docs-preview/preview.env` | 运行时 env |
| `PREVIEW_CONTAINER_MEMORY` | Variable（可选） | `768m` | 容器内存上限 |
| `PREVIEW_KEEP` | Variable（可选） | `3` | 服务器本地归档保留数（单个镜像约 800MB） |
| `NODE_IMAGE` | Variable（可选） | `node:22-alpine` | 基础镜像地址 |
| `NPM_REGISTRY` | Variable（可选） | `https://registry.npmmirror.com` | npm 源 |

### 4.1 生成 SSH 密钥与 known_hosts

**在本地**生成专用密钥：

```bash
ssh-keygen -t ed25519 -C "gitlab-preview-deploy" -f ~/.ssh/stationnas-preview-deploy -N ""
```

把公钥写入服务器的 SSH 用户：

```bash
cat ~/.ssh/stationnas-preview-deploy.pub
# 服务器上执行：
# mkdir -p ~/.ssh && chmod 700 ~/.ssh
# echo 'ssh-ed25519 AAAA... gitlab-preview-deploy' >> ~/.ssh/authorized_keys
# chmod 600 ~/.ssh/authorized_keys
```

生成 known_hosts：

```bash
ssh-keyscan -p 22 192.168.1.50 > ~/.ssh/stationnas-preview-known_hosts
```

私钥内容与 known_hosts 分别填入 `PREVIEW_SSH_PRIVATE_KEY`、`PREVIEW_SSH_KNOWN_HOSTS`（**File** 类型）。

### 4.2 创建 Deploy Token

GitLab 项目 → Settings → Repository → Deploy tokens，新建：

- 名称：`preview-registry-read`
- 权限：勾选 `read_registry`
- 用户名/密码即 `PREVIEW_REGISTRY_USER` / `PREVIEW_REGISTRY_PASSWORD`

> 用 Deploy Token 而不是 `CI_JOB_TOKEN`，是为了让服务器上的凭据长期有效，方便手动回滚。

## 5. 首次部署

```bash
git push local main
```

在 GitLab → CI/CD → Pipelines 确认：

1. `build-image` 通过，镜像已推送到 Container Registry；
2. `deploy` 通过，日志末尾出现 `Deploy finished: <image>`；
3. 浏览器访问 `PREVIEW_SITE_URL`。

服务器侧检查：

```bash
docker ps --filter name=stationnas-docs-preview
docker logs --tail 100 stationnas-docs-preview
curl -I --noproxy '*' http://127.0.0.1:3001/
```

## 6. 日常发布流程

```bash
# 1) 内容/代码变更
git add -A && git commit -m "..."

# 2) 构建镜像并部署内网预览（评审用）
git push local main

# 3) 运营、产品确认后，发布公网
git push origin main
```

## 7. 回滚

**方式一（推荐）：重新运行旧版本流水线**

GitLab → CI/CD → Pipelines → Run pipeline，选择 `main` 分支并在变量中指定旧 commit；
或对历史 pipeline 使用 Retry。产物过期后会重新构建，构建参数必须仍然有效。

**方式二：服务器上手动回滚**

每次部署都会在服务器保留本地标签 `stationnas-docs-preview-image:deployed-<sha>`：

```bash
ssh deploy@192.168.1.50
docker image ls stationnas-docs-preview-image

docker rm -f stationnas-docs-preview
docker run -d --name stationnas-docs-preview \
  --restart unless-stopped \
  -p 0.0.0.0:3001:3000 \
  --env-file /opt/stationnas-docs-preview/preview.env \
  --label deploy.sha=<旧sha> \
  --label app=stationnas-docs-preview \
  --memory 768m \
  --log-opt max-size=10m --log-opt max-file=3 \
  stationnas-docs-preview-image:deployed-<旧sha>
```

## 8. 排障

| 现象 | 排查 |
|---|---|
| `build-image` 一直 pending | Runner 未注册 `preview-deploy` tag |
| `permission denied ... docker.sock` | Runner 用户未加入 `docker` 组，加入后重启 Runner |
| `docker login` 失败 | Deploy Token 权限是否为 `read_registry`、是否过期；Registry 是否 HTTPS |
| 拉取镜像很慢 | 确认服务器连的是内网 Registry；`docker pull` 手动测试 |
| 服务器拉基础镜像失败（构建阶段） | 预拉 `node:22-alpine`，或设置 `NODE_IMAGE` 为内网 Registry 地址 |
| `npm ci` 失败 | Runner 无法访问 npm 源；设置 `NPM_REGISTRY` 为内网源 |
| 端口冲突 | `ss -lntp \| grep :3001`，改 `PREVIEW_PORT` |
| 健康检查失败 | `docker logs --tail 100 stationnas-docs-preview`；常见为内存不足（调大 `PREVIEW_CONTAINER_MEMORY`）或 env 文件缺失 |
| 首页跳转到错误域名 | `PREVIEW_SITE_URL` 配置错误——构建时内联，改后需重新构建 |
| 服务器磁盘增长 | 脚本默认只保留 3 个 `deployed-*` 标签；可手动 `docker image ls` 核实 |

## 9. 已知限制

- **内网 HTTP**：没有 TLS，canonical/OG 地址为 `http://`，仅适合内网评审。
- **`NEXT_PUBLIC_SITE_URL` 构建时内联**：服务器 IP/端口变化后必须重新构建。
- **保留反馈转发**：预览站提交的反馈会进入生产反馈系统。
- **PostHog 关闭**：预览流量不进入生产分析数据。
- **不修改 Docker daemon 配置**：如果内网 Registry 只有 HTTP，本方案不适用（需要配 TLS 或内网域名）。
- **镜像体积**：每次构建包含精简后的 `node_modules`，服务器默认保留 3 个归档标签，注意磁盘余量。
