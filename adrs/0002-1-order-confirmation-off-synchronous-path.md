# ADR 0002-1：将 `/orders` 的确认步骤移出同步请求路径

- 状态：Accepted
- 日期：2026-06-04

## 背景

这份 ADR 不是一条新的架构方向，而是 ADR 0002 的延伸。

ADR 0002 已经把 reservation 的 `confirm / cancel` 从同步下单路径里拆出去，让后台 worker 去处理 terminalization。
但在 `order-service` 的真实 `POST /orders` trace 里，我们还看到了一条过长的同步链路：

1. `validate user`
2. `reserve inventory`
3. `persist order`
4. `enqueue terminalization`

在这条链路里，真正拖长用户请求尾部的，不只是 reservation 终态处理本身，还包括 `order-service` 仍然把“确认结果”当成请求路径的一部分去处理的倾向。

## 与 ADR 0002 的关系

可以把两份 ADR 看成同一条链路上的两次切分：

- ADR 0002 关注的是：reservation 的 `confirm / cancel` 不能再阻塞前台请求
- ADR 0002-1 关注的是：`POST /orders` 不应该再等到“最终确认语义”都落地之后才返回

它们复用的是同一套 `durable queue + worker` 思路，但切开的边界不同：

- 0002 切的是 reservation terminalization
- 0002-1 切的是 order create path 的同步确认尾段

## 决策

我们将 `POST /orders` 的确认步骤改成异步终态处理。

### 新流程

1. `order-service` 校验用户
2. `order-service` 预留库存
3. `order-service` 在同一个数据库边界内创建 `pending` 订单，并 durable 地写入 terminalization task
4. `POST /orders` 立即返回，不再等待 `confirm / cancel`
5. 后台 worker 处理 terminalization task
6. worker 在 `confirm` 成功后把订单推进到 `confirmed / succeeded`

## 相关变更

- `application/flashsale/order-service/app/application/create_order_use_case.py`
- `application/flashsale/order-service/app/application/process_terminalization_task_use_case.py`
- `application/flashsale/order-service/app/adapters/order_postgres_unit_of_work.py`
- `application/flashsale/order-service/app/entrypoints/http_api.py`
- `application/flashsale/order-service/tests/unit/test_order_lifecycle.py`
- `application/flashsale/order-service/tests/interagtion/order_compose_integration.py`
- `application/flashsale/scripts/integration_test_support.py`
