# ADR 0003：将 `order-worker` 从 `order-api` 中拆分，并为各服务引入独立 DB pool 配置

- 状态：Accepted
- 日期：2026-06-04

## 背景

ADR 0002 和 ADR 0002-1 已经把最重的同步尾段从 `POST /orders` 的前台请求路径里移走：

- 0002 将 reservation 的 `confirm / cancel` 终态处理移到后台 worker
- 0002-1 进一步把 `/orders` 的确认尾段从同步路径里拆出去

但在真实 trace 和 Grafana Drilldown 里，我们又看到了新的瓶颈形态：

- `process terminalization batch` 会出现 20s 甚至更长的尖峰
- `POST /orders` 的 p90 会被拉高到数秒
- `terminate reservation` 会维持在 2-5s 左右
- 这些慢链路与前台下单请求发生在同一时间窗口

这说明问题不只是某个 SQL 慢，而是前台请求和后台 worker 仍然在同一个 `order-service` 进程 / Pod 里争抢资源。

当前结构里，`order-service` 同时承担：

1. HTTP API：`POST /orders`、`GET /orders`、health probes
2. 后台 worker：`process terminalization batch`

这会导致几类争用同时存在：

- 同一个 Pod 的 CPU 和线程调度
- 同一个应用级 DB connection pool
- 同一个 Postgres
- 同一批热点订单 / reservation / product 行
- 同一个 downstream `product-service` capacity

即使 queue 已经 durable，worker 仍然可能把前台请求拖慢，因为它和 API 还绑在一起。

## 决策

我们将做两层隔离：

1. 将 `order-service` 拆成两个 workload：
   - `order-api`
   - `order-worker`
2. 为 `user-service`、`product-service`、`order-api`、`order-worker` 引入独立 DB pool 配置

## 相关变更

- `application/flashsale/order-service/app/main.py`
- `application/flashsale/order-service/app/entrypoints/http_api.py`
- `application/flashsale/order-service/app/entrypoints/worker_main.py`
- `application/flashsale/order-service/app/db_pool.py`
- `application/flashsale/order-service/app/adapters/order_postgres_repository.py`
- `application/flashsale/order-service/app/adapters/terminalization_task_postgres_repository.py`
- `application/flashsale/order-service/app/adapters/order_postgres_unit_of_work.py`
- `application/flashsale/product-service/app/db_pool.py`
- `application/flashsale/product-service/app/locking/inventory.py`
- `application/flashsale/product-service/app/repositories.py`
- `application/flashsale/user-service/app/db_pool.py`
- `application/flashsale/user-service/app/repositories.py`
- `charts/flashsales/templates/order-deployment.yaml`
- `charts/flashsales/templates/order-worker-deployment.yaml`
- `charts/flashsales/templates/service-configmaps.yaml`
- `charts/flashsales/values.yaml`
