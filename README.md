# light

一个极简 Android 应用：打开后只做一件事 —— **显示纯白，并把屏幕亮度拉到最高，不自动熄屏锁屏**。

`dark` 的反向版本（参考 [AlexIllinois2/dark](https://github.com/AlexIllinois2/dark)）：dark 让屏幕一个像素都不发光，light 让所有像素满亮度发光，可当手电筒、补光灯、拍图打光板用。

## 安装

```bash
adb install -r app/build/outputs/apk/release/app-release.apk
```

或者把该 APK 传到手机上点开安装。release 已挂 debug 签名，可直接安装。

- 包名 `app.light`，版本 1.0，minSdk 23（Android 6.0+），targetSdk 34
- CI 打 tag 会自动构建并发布 APK 到 GitHub Release

## F-Droid

本仓库已提供 F-Droid 上架元数据：根目录 `.fdroid.yml`（构建配方）、`fastlane/metadata/android/`
（中英双语介绍、更新日志、图标与宣传图）以及 `LICENSE`（GPL-3.0-or-later）。

- 收录后可在 [F-Droid](https://f-droid.org/) 客户端搜索 `light`（包名 `app.light`）安装，
  页面入口：[f-droid.org/packages/app.light](https://f-droid.org/packages/app.light/)。
- 可用 `fdroid build` 在仓库根目录直接从源码构建，或把本仓库提交到 F-Droid / IzzyOnDroid 等仓库。

## 打开后发生什么

| 行为 | 说明 |
| --- | --- |
| 全屏纯白 `#FFFFFFFF` | 所有像素以最大亮度发光 |
| 亮度锁最高 | 窗口亮度设为 1.0，无视系统当前亮度设置 |
| 沉浸式全屏 | 状态栏、导航栏全部隐藏；窗口铺进刘海/挖孔区域，系统栏颜色透明，任何情况下顶部都是白色 |
| 保持常亮 | 一直亮屏显示纯白，不自动熄屏、不自动锁屏 |
| 启动画面纯白 | Android 12+ 的闪屏图标被替换为透明，点开瞬间就是白的 |

## 退出

从屏幕底部/侧边向内滑，临时唤出导航栏后返回；或者直接用手势返回 / 多任务键。

## 想改

- 不想锁最高亮度：删掉 `MainActivity.java` 里 `params.screenBrightness = 1f;` 那三行
- 不想常亮（允许自动熄屏）：删掉 `window.addFlags(FLAG_KEEP_SCREEN_ON);` 那一行

## 重新构建

环境需要 JDK 21 + Android SDK（platform `android-35`、build-tools `35.0.0`）。项目自带 Gradle 9.9.3 wrapper，
用系统 `JAVA_HOME` 和 `ANDROID_HOME`（或根目录 `local.properties` 里的 `sdk.dir`）即可，无需单独装 Gradle：

```bash
bash build.sh                # 默认构建 release，产出 app/build/outputs/apk/release/app-release.apk
bash build.sh debug          # 构建 debug，产出 app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleRelease    # 等价于 bash build.sh
python tools/make_icons.py   # 重新生成白底黑字 "light" 启动图标
```

`tools/build_apk.sh` 是早期直接调 aapt2 / javac / d8 / zipalign / apksigner 的手工构建脚本，现已由 Gradle 取代，保留备查。
也可以直接用 Android Studio 打开根目录（`app/` 是标准 Gradle 模块，AGP 9.5.3 + Java 21）。

## 签名

release 构建已在 `app/build.gradle` 里挂 `signingConfig signingConfigs.debug`，产物 `app-release.apk` 用 debug key 签名，可直接安装、覆盖安装。
debug key 是 Android 标准调试密钥（一般位于 `~/.android/debug.keystore`），换机器构建时签名可能不同，覆盖安装需先卸载。
旧版本曾用 `keystore/light.jks`（PKCS12，别名 `light`，密码 `lightlight`）以 v2 + v3 方案签名，但该 keystore 未随仓库保留。

## 图标

![图标](docs/icon.png)

白底黑字「light」，192px 传统图标 + 自适应图标（前景黑色文字卡在 66dp 安全圆内，
圆形、圆角方形等任何遮罩下都不会被裁切）。预览图见 `docs/icon.png`。

## 目录结构

```
app/src/main/
  AndroidManifest.xml
  java/app/light/MainActivity.java    # 全部逻辑：纯白 + 沉浸式 + 亮度 1.0 + 常亮
  res/values/themes.xml               # 纯白主题（含启动画面）
  res/mipmap-*/                       # 启动图标
build.sh                              # Gradle 构建入口（./gradlew assembleXxx）
gradlew / gradlew.bat                 # Gradle 9.9.3 wrapper
gradle/wrapper/                       # wrapper jar 与配置
app/build.gradle                      # 模块配置（AGP 9.5.3 / compileSdk 35 / Java 21）
tools/
  build_apk.sh                        # 早期手工构建脚本（已被 Gradle 取代，备查）
  make_icons.py                       # 图标生成脚本
docs/icon.png                         # 图标预览图
app/build/outputs/apk/release/        # 构建产物（app-release.apk，debug 签名）
local.properties                      # 本地 SDK 路径（git 忽略，需按本机环境配置）
```
