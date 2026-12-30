# 日志观测栈（Loki + Promtail + Grafana）

链路：应用 stdout（生产 pino 输出 JSON）→ Docker 容器日志 → Promtail 读取容器 stdout → Loki 存储 → Grafana 查询。

## 生产部署（ECS，`/srv/mall`）

```bash
# 本地把配置传到 ECS
ssh -i ~/.ssh/你的.pem root@<ECS公网IP> "mkdir -p /srv/mall/deploy"
scp -i ~/.ssh/你的.pem -r deploy/observability root@<ECS公网IP>:/srv/mall/deploy/

# ECS 上执行
cd /srv/mall/deploy/observability
cp .env.example .env
vim .env                       # 改 GRAFANA_ADMIN_PASSWORD 为强密码
docker compose up -d
docker compose ps
curl -s http://127.0.0.1:3100/ready
```

## 访问 Grafana

Grafana/Loki 只监听 `127.0.0.1`，不暴露公网，通过 SSH 隧道访问：

```bash
ssh -i ~/.ssh/你的.pem -L 3001:127.0.0.1:3001 root@<ECS公网IP>
# 浏览器打开 http://localhost:3001
# 账号 admin / .env 里的 GRAFANA_ADMIN_PASSWORD
# Loki 数据源已通过 grafana-datasource.yml 自动配置
```

## 常用查询（Grafana Explore → Loki）

```logql
# chat 路由的请求日志
{service="customer-service"} | json | msg="收到对话请求"

# 按 reqId 串起同一次请求的所有日志（业务日志 + request completed）
{service="customer-service"} | json | reqId="<reqId>"

# 只看出错
{service="customer-service"} | level="error"
```

## 配置说明

- 采集范围：`promtail-config.yml` 用 Docker API 的 `filters: name≈customer-service` 只采名字包含 `customer-service` 的容器（生产是 `mall-customer-service-1`）。
  - 想采全站：删掉 `filters`，把静态 `service` 标签改成从 `__meta_docker_container_label_com_docker_compose_service` 取（见 git 历史）。
  - **不要**用 `relabel_configs` 的 `action: keep` 过滤：Promtail 3.5 的 Docker target 会忽略 drop 结果，仍把日志以空标签推给 Loki。
- 标签：`service`、`container`、`level`（由 pino 数字 level 映射）、`context`；`userId`/`sessionId`/`reqId` 基数高，留在日志正文用 `| json` 过滤，不要提成标签。
- 保留期：`loki-config.yml` 的 `limits_config.retention_period: 168h`（7 天），数据在 `loki-data` 卷。
- 应用前提：`docker-compose.prod.yml` 里 `customer-service` 已设 `NODE_ENV=production`，pino 才会输出 JSON 到 stdout（开发环境的 pino-pretty 输出无法被 json stage 解析，但非 JSON 行仍会保留，只是没有 `level`/`context` 标签）。
- 安全：Promtail 以只读方式挂载 `/var/run/docker.sock`（能看容器日志），Loki/Grafana 均只绑定 `127.0.0.1`。
- 更新配置：改完文件重新 `scp` 后在 ECS 上执行 `docker compose up -d`（Promtail 开了 `enable watchConfig`，但 compose 文件变更仍需 up）。
- Promtail 已被 Grafana 标记为维护期，后续可替换为 Grafana Alloy；当前 3.5.1 可正常工作。
