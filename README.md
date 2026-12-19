# 位置胶囊（LocationCapsule）发布仓库

本仓库只存放 **位置胶囊** Android 调试工具的安装包、签名更新清单与公开说明；不包含源代码、发布令牌或签名私钥。

## 最新版本：v1.5.7（versionCode 157）

| 变体 | 说明 | 大小 | 下载 |
| --- | --- | ---: | --- |
| lite | 全 ABI，无原生库；仅在线大模型 API | 318,584 字节 | [LocationCapsule_1.5.7_lite.apk](https://github.com/onesmor/location-capsule-releases/releases/download/capsule-v1.5.7/LocationCapsule_1.5.7_lite.apk) |
| full | 仅 arm64-v8a；内置 ONNX 与 llama.cpp 运行时 | 9,023,338 字节 | [LocationCapsule_1.5.7_full.apk](https://github.com/onesmor/location-capsule-releases/releases/download/capsule-v1.5.7/LocationCapsule_1.5.7_full.apk) |

- 签名更新清单：https://raw.githubusercontent.com/onesmor/location-capsule-releases/main/location_update.json
- 发布时间：2026-12-19
- 更新说明：1.5.7：修复中文句号导致相对移动/组合指令解析失败；地点库改为后台加载并在加载失败时可重试，消除冷启动首帧主线程解析；修复小组件/磁贴/快捷开关在进程被杀后残留状态导致首次点击无效；外部快捷方式/分享 Intent 只消费一次，旋转屏幕不重复执行；助手候选卡片未授权时不再虚假提示“已切换”；路线启动失败不再误报成功；启动失败回滚测试 Provider 与路线配置；地图选点清除旧地名气泡；自检与更新安装异常路径清理；发布流程新增自动清理旧交付包、旧 APK、build 缓存与临时文件。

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
