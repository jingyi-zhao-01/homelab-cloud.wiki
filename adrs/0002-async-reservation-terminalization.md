# ADR 0002：将 Reservation 的 Confirm / Cancel 移出同步下单路径

- 状态：Accepted
- 日期：2026-06-04

## 背景

ADR 0001 已经去掉了一次同步商品查询，并把默认锁模式切到 `pessimistic`，这让热点路径有所改善。但 post-deploy perf lane 仍然暴露出第二个瓶颈：

- `reserve` 会持有热点行锁较长时间，导致订单请求在热点商品上排队数十秒
- client 和 k6 往往会在 `order-service` 完成整条 `reserve -> persist order -> confirm/cancel` 链路前就超时
- client 已经放弃后，后端仍可能继续执行延迟到达的 `confirm` 或 `cancel`
- teardown、reset、expire 逻辑随后可能与这些晚到的 terminalization 调用发生竞态
- 最终表现为可避免的 `404`、终态日志噪音，以及“库存状态变化”和“订单状态变化”之间更大的故障窗口

这不是一个“只有高压测档位才会暴露”的问题。即使是最保守的 smoke lane，也已经出现了需要把 terminalization 从同步路径拆出去的信号。

直接证据：

- GitHub Actions run：[`Flashsales Deploy` / `Postdeploy Runtime Gates` / `Concurrency Smoke (10 TPS)`](https://github.com/jingyi-zhao-01/homelab-cloud/actions/runs/26942234571/job/79486795441)
- 这条 job 页面显示：
  - lane 名称是 `Concurrency Smoke (10 TPS)`
  - `Process completed with exit code 2`
  - job 在 `2026-06-04` 失败，持续约 `7m 40s`

它说明的问题不是“10 TPS 很高”，而是：

- 当前热点路径的单位请求成本依然偏重
- `confirm/cancel` 的消费速度仍可能落后于前台请求进入速度
- 一旦 terminalization 积压，请求超时、重试、迟到调用和 teardown/reset 竞态就会连锁放大

当前 `order-service` 的同步路径是：

1. 校验用户
2. 在 `product-service` 里 `reserve` 库存
3. 持久化一笔 `pending` 订单
4. 处理支付
5. 同步调用 `confirm` 或 `cancel`
6. 更新订单最终状态

问题的关键不只是“有些 handler 是阻塞的”。更本质的问题是：reservation 的 terminalization 仍然绑定在单次请求生命周期里。

## 决策

我们将把 reservation 的 terminalization 移到异步路径。

### 目标形态

`order-service` 仍负责创建订单记录，并决定最终想要的业务结果，但它不再让 client 请求阻塞在对 `product-service` 的同步 `confirm` / `cancel` 调用上。

新的流程是：

1. `order-service` 先完成库存 `reserve`，并把订单持久化为 `pending`
2. `order-service` 决定期望的终态动作：
   - 支付成功时执行 `confirm`
   - 持久化失败或支付失败时执行 `cancel`
3. `order-service` 在与订单状态变更一致的持久化边界内，写入一条 durable 的 terminalization task
4. 后台 worker 消费这条 task，并调用 `product-service /reservations/{id}/confirm` 或 `/cancel`
5. worker 在成功后标记 task 完成；遇到瞬时失败时安全重试；重复执行应保持幂等无害

## 相关变更

- `application/flashsale/order-service/queue.py`
- `application/flashsale/order-service/app/service.py`
- `application/flashsale/order-service/app/repositories.py`
- `application/flashsale/order-service/app/repository_postgres.py`
- `application/flashsale/order-service/app/repository_postgres_terminalization.py`
- `application/flashsale/product-service/app/main.py`
- `application/flashsale/product-service/app/service.py`
- `application/flashsale/product-service/app/repositories.py`
