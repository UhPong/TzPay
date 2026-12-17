# TzPay 商家接入指南

在本机启动 TzPay，以管理员身份从[商家管理](http://127.0.0.1:8790/#merchants)选择「接入新应用」。为应用设置唯一商家 ID、浏览器返回地址和后端通知地址。例如：

- 返回页面 `http://127.0.0.1:3000/payment/result`
- 通知接口 `http://127.0.0.1:3000/api/tzpay/webhook`

地址须使用同一端口、不同路径，不含查询参数。密钥只显示一次，保存到应用后端，切勿放进浏览器或提交到仓库。

## 创建订单

基础地址为 `http://127.0.0.1:8790/v1`。除健康检查外，发送请求头 `Authorization: Bearer <TZPAY_API_KEY>`。POST 使用 JSON。

```http
POST /v1/orders
Content-Type: application/json
Authorization: Bearer <TZPAY_API_KEY>

{"reference":"order_001","subject":"演示订单","amount":1000,"method":"auto"}
```

金额单位为分，示例对应 10 元虚拟余额。使用后端生成的唯一业务订单号，允许 1–64 个英文字母、数字、下划线或短横线。同一订单重试时保持参数一致。方式可选 auto、wallet 或 card。将用户导航到响应中的 checkoutUrl，待付订单有效期 15 分钟。

| 请求 | 作用 |
| --- | --- |
| GET /health | 检查服务 |
| GET /orders/{reference} | 查单 |
| POST /orders/{reference}/refund | 发送空对象 `{}` 全额退款 |
| GET /orders/{reference}/notifications | 查看通知投递次数和补发时间 |

## 对账与通知

浏览器返回时会附带 ref。由应用后端按订单号查单，核对用户归属、商家、金额和最新状态。只在 paid 时确认到账。用数据库事务和唯一订单号防止重复入账，refunded 时冲回已入账金额。

支付及退款会触发 order.paid 和 order.refunded 通知。以完整的 TZPAY_WEBHOOK_SECRET 为密钥，对 TzPay-Timestamp、英文句点和原始请求体依次计算 HMAC-SHA256。将小写十六进制结果与 TzPay-Signature 做恒定时间比较，时间戳允许前后 300 秒。

验签后按通知中的 order.reference 查单，按最新状态处理，避免乱序通知覆盖退款。保存完成后返回 2xx。超时或失败将触发重试。仅限虚拟演练，不能作为真实资金结算依据。