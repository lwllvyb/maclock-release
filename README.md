# MacLock

带着手机离开，Mac 自动锁屏。回到桌前时，MacLock 尝试唤亮显示器，方便你使用 Apple Watch、触控 ID 或密码解锁。

[下载最新版本](https://github.com/lwllvyb/maclock-release/releases/latest) · macOS 13 及以上 · Apple Silicon 和 Intel

**仅凭 iPhone 靠近无法自动解开 macOS 系统锁屏。** MacLock 不收集、保存或输入你的登录密码。如有 Apple Watch，可按 [Apple 的说明](https://support.apple.com/zh-cn/102442) 打开自动解锁。Mac 进入深度睡眠后可能需要轻触键盘。

## 安装与首次验证

1. 下载名称以 `-universal.zip` 结尾的 Mac 压缩包，解压后将 MacLock 拖到「应用程序」。本版本使用临时签名，未经 Apple 公证。首次打开可能受系统限制，请先核对来源和校验值，参阅 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。请勿关闭系统安全保护。
2. 打开 MacLock，允许蓝牙。选择附近可见的 BLE 设备并连接，或使用下方的 iPhone 扫码方式。关掉窗口后，点菜单栏中的 ML 可重新打开。
3. 点「测试锁屏」，按系统提示授予辅助功能权限，再次点击，确认 Mac 真的进入系统锁屏。快捷键为 Control-Command-Q。若无法锁屏，请先解决权限问题。
4. 把设备放在距 Mac 约 1 米的位置，等信号稳定后校准。先用默认 3 米、8 秒。把设备放回桌边，勾选启用，连续三次有效近距离采样后应显示「在附近 · 已开启保护」。
5. 带着手机走开并返回，查看锁定、唤亮和解锁。蓝牙关闭或设备失联也会在保护生效后触发锁屏，默认等待 15 秒。在自己的设备上完成实测前，请保留系统自动锁定。

蓝牙强度受机身摆放、墙壁和人体遮挡影响。1、3、5 米均是估算值。手机留在桌上时，MacLock 无法判断人是否离开。开始扫描 40 秒后如未找到目标，可点「重新扫描」。

## 两种连接方式

- **直接连接**只需 Mac 端。使用 CoreBluetooth 设备标识跟踪，适合持续广播或允许连接的设备。部分 iPhone 广播不可见、没有名称或标识会改变。请先核对拿起和放下手机时信号是否随之变化。
- **MacLock Link** 适合长期跟踪同一台 iPhone。安装包为 iOS 16+ 的未签名 IPA，需要自行签名和设备配置，无法直接点开安装。打开 Mac 端的「iPhone 扫码」，用 Link 扫描两分钟内有效的二维码，等待已验证的读数。二维码含配对密钥，请勿转发。不要在应用切换器中强制退出 Link。换机时请在两端忘记设备。

扫码配对后可选 30 秒隐私遮屏。遮屏只覆盖桌面，**此时系统仍未锁定**，不适合公共场所。短时间返回会自动撤掉遮屏。超时或失联会请求系统锁屏，之后必须正常认证。

## 更新与隐私

Mac 端使用 Sparkle 定期检查 GitHub Releases，也可点「检查更新」。新版下载后会校验 Ed25519 签名，经确认后安装并重启应用。更新后可能需要重新授权辅助功能。iPhone 端需要单独签名更新。

配对密钥保存在本机钥匙串。距离判断在本地完成。更新检查会访问 GitHub，蓝牙读数不会上传到服务器。配对验证不能消除无线中继风险，也无法证明持有手机者的身份。

## 校验下载

在同一目录下载两个安装包、`appcast.xml` 和 `SHA256SUMS`，执行 `shasum -a 256 -c SHA256SUMS`。安装后可运行以下只读检查。最后一项会回放模拟信号，不触发实际锁屏。

```sh
codesign --verify --deep --strict --verbose=2 /Applications/MacLock.app
lipo -archs /Applications/MacLock.app/Contents/MacOS/MacLock
/Applications/MacLock.app/Contents/MacOS/MacLock --self-test
```

首版在 Linux 上交叉编译，通过逻辑回放和包结构校验。尚未完成真实 Mac 与 iPhone 的蓝牙、锁屏及升级实测。
