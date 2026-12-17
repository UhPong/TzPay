# TzPay

**Windows 本地支付开发与联调工具**

[下载 TzPay v1.0](https://github.com/UhPong/TzPay/releases/download/v1.0/TzPay-v1.0-Windows.zip)　·　[发行说明与校验值](https://github.com/UhPong/TzPay/releases/latest)　·　[商家接入指南](INTEGRATION.md)　·　[反馈问题](https://github.com/UhPong/TzPay/issues)

TzPay 帮助开发者在本机测试从创建订单、跳转收银台到订单回查和退款的完整流程。关掉收银台后，商家后端仍可通过 Webhook 收到结果。

## 快速开始

1. 下载 Windows x64 免安装包，完整解压到可写目录，双击 `TzPay.exe`。
2. 在[账户中心](http://127.0.0.1:8790/)创建本地账户。首个账户拥有管理员权限。
3. 通过托盘菜单打开示例商家，创建第一笔测试订单。在交易记录中查看状态、流水和退款结果。

## 开发与联调

| 功能 | 用途 |
| --- | --- |
| 收银台 | 测试余额、信用卡演练、余额不足、拒付和取消 |
| 商家管理 | 注册本地应用，生成 API 和 Webhook 密钥，暂停或恢复接单 |
| 订单接口 | 按业务订单号创建、查询和全额退款，同号重试可避免重复下单 |
| 异步通知 | 验证支付和退款事件，查询投递结果，测试失败补发 |

## 运行与数据

程序自带运行时，使用本机端口 8790–8792。右键托盘图标可添加开始菜单快捷方式或停止服务。账户数据位于 `%LOCALAPPDATA%\TzPay\v1`。请保护此目录，反馈问题时不要上传数据库或密钥。

仅限本机开发演练。所有余额均为虚拟数据，不连接银行，不产生真实扣款。请勿输入真实卡片资料。启动器未进行 Windows 代码签名，下载后可使用 `Get-FileHash .\TzPay-v1.0-Windows.zip -Algorithm SHA256` 核对发行页校验值。