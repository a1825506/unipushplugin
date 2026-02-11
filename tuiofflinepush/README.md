# TUIOfflinePush

腾讯云 IM 离线推送组件，支持在 UniApp 项目中接入，实现多厂商离线推送（小米、华为、荣耀、OPPO、VIVO、魅族、Google FCM 等）。

## 功能

- 多厂商推送通道：小米、魅族、OPPO、VIVO、华为、荣耀、FCM
- 与腾讯云 IM SDK（imsdk-plus）配合，上报 token、前后台状态
- UniApp 原生插件形态，使用 `src/main/uniapp` 下 Manifest 与源码

## 集成方式

### 方式二：AAR

1. 构建 AAR：
   ```bash
   ./gradlew :tuiofflinepush:assembleRelease
   ```
   或导出到 `tuiofflinepush/outputs/`：
   ```bash
   ./gradlew :tuiofflinepush:exportAar
   ```

uni-app 调用参考：https://nativesupport.dcloud.net.cn/NativePlugin/course/android.html
## 依赖

- Android：minSdk 21，targetSdk 33
- 必选：`com.tencent.imsdk:imsdk-plus:7.0.3754`
- UniApp 模式：需主工程提供 `uniapp-v8-release.aar`（compileOnly），并依赖 fastjson
- 各厂商推送：TPNS 对应子模块（xiaomi、meizu、oppo、vivo、huawei、honor 等）及华为 HMS Push

具体版本见 `build.gradle` 中 `dependencies`。

## 配置说明

- 各厂商推送需在对应开放平台申请应用并获取 appid/key，在应用内或 Manifest 中配置
- VIVO 等可在 UniApp 插件参数中配置（如 `package.json` 中的 `parameters`）

## 目录结构

```
tuiofflinepush/
├── src/main/
│   ├── java/          # 推送核心逻辑（厂商适配、配置、解析等）
│   ├── uniapp/        # UniApp 插件入口（Module、AppProxy、Manager）
│   ├── res/
│   └── uniapp/AndroidManifest.xml（主 Manifest）
├── libs/              # uniapp-v8-release.aar（UniApp 模式）
├── build.gradle
└── README.md
```

