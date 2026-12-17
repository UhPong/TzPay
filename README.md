# TzPay & GRAND ROYALE

Windows x64 本地演练工具。仅使用虚拟积分，不连接银行，不涉及真实支付、提现或真钱投注。请使用虚构资料和专用密码，切勿输入真实卡号或安全码。

## 下载 v1.0

[查看正式发行版与 SHA-256 校验清单](https://github.com/UhPong/TzPay/releases/tag/v1.0)

| 发行包 | 用途 | 运行程序 |
| --- | --- | --- |
| [TzPay Suite](https://github.com/UhPong/TzPay/releases/download/v1.0/TzPay-Suite-v1.0-Windows.zip) | 同时体验支付和游戏，支持一键启动 | TzPaySuite.exe |
| [TzPay](https://github.com/UhPong/TzPay/releases/download/v1.0/TzPay-v1.0-Windows.zip) | 独立支付演练、账户和商家管理 | TzPay.exe |
| [Grand Royale](https://github.com/UhPong/TzPay/releases/download/v1.0/GrandRoyale-v1.0-Windows.zip) | 独立游戏及虚拟账本 | GrandRoyale.exe |

只需选择一份 ZIP。GitHub 自动生成的 Source code 归档只包含说明文档。

## 使用

1. 将 ZIP 完整解压到可写目录。程序附带运行时，无需安装 Node.js。自有启动器未进行 Windows 代码签名。可用 PowerShell 的 `Get-FileHash 文件名.zip -Algorithm SHA256` 核对下载。
2. 双击上表对应的程序。服务只监听本机，请保持 8790–8793 端口可用。第一次注册的 TzPay 用户为本机管理员。
3. 独立游戏无需启动 TzPay。需要联动时，先在 TzPay 托盘菜单添加开始菜单快捷方式，即可从游戏托盘启动支付服务。
4. 关闭浏览器或合并启动器后，服务仍会运行。右键对应托盘图标即可分别退出。

支付数据保存在当前 Windows 用户的 `%LOCALAPPDATA%\TzPay\v1`，独立版与合并版共用。游戏账本保存在浏览器本地，清除站点数据会清除积分记录。

## 反馈

[提交问题](https://github.com/UhPong/TzPay/issues)。请提供 Windows 版本、发行包名称和复现步骤。请勿上传密码、密钥、银行卡信息或本机数据库。