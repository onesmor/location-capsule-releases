# 位置胶囊（LocationCapsule）发布仓库

本仓库只存放 **位置胶囊** Android 调试工具的安装包、签名更新清单与公开说明；不包含源代码、发布令牌或签名私钥。

## 最新版本：v1.5.5（versionCode 155）

| 变体 | 说明 | 大小 | 下载 |
| --- | --- | ---: | --- |
| lite | 全 ABI，无原生库；仅在线大模型 API | 318,506 字节 | [LocationCapsule_1.5.5_lite.apk](https://github.com/onesmor/location-capsule-releases/releases/download/capsule-v1.5.5/LocationCapsule_1.5.5_lite.apk) |
| full | 仅 arm64-v8a；内置 ONNX 与 llama.cpp 运行时 | 9,019,164 字节 | [LocationCapsule_1.5.5_full.apk](https://github.com/onesmor/location-capsule-releases/releases/download/capsule-v1.5.5/LocationCapsule_1.5.5_full.apk) |

- 签名更新清单：https://raw.githubusercontent.com/onesmor/location-capsule-releases/main/location_update.json
- 发布时间：2026-12-19
- 更新说明：修复 Redmi K90 启动闪退（搜索按钮 ImageButton 类型转换异常）；修复首页三个 Tab 同时重叠显示；内置更新源切换为 GitHub 公开仓库 onesmor/location-capsule-releases。

## 应用内检查更新

- 客户端默认读取 `location_update.json`（ECDSA P-256 签名，先验签再解析）；
- 按已安装变体选择 lite/full APK，校验 HTTPS、SHA-256 和大小；
- 下载完成后通过 Android 系统 `PackageInstaller` 安装（覆盖升级需同一签名证书）；
- 首页启动每天最多静默检查一次，发现新版本才提示；设置页「版本与更新」可手动检查或切换自定义 HTTPS 更新源。

## 安装与合规提示

- 仅用于 Android 开发测试与位置调试，请勿用于考勤打卡、游戏改定位或欺骗性用途；
- 首次使用需授予定位/通知权限，并在系统开发者选项里把「位置胶囊」设为模拟位置信息应用；
- APK 签名证书 SHA-256：`29e513779337852ea0ba939330dfa0d87a731d5a051472c7360c70e70f63827f`。

## 发布

使用本地 `tools\sign_update.py` 生成签名清单，再运行 `tools\publish_update.py` 上传并匿名校验。
