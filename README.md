# 到站 · Daozhan

**专注一趟车程，不是一条进度条。**

一个只在真机上跑、不联网也能用的安卓专注自律 App。选一趟车 → 出发 → 屏幕上是真实卫星地图上的线路行程（列车钉在屏幕正中，相机锁定）→ 忍不住打开被拦的 App 会被请回行程 → 撑到终点出一张车票。数据全部存在本机，不登录、不上传、没有付费墙。

**Focus for one ride — not a progress bar.** An Android focus app that runs offline and keeps everything on the device.

---

## 下载 / Download

- 官网 / Homepage：https://dcno4kph7dmi.doubao.link/app/app_17mybcaz5cu
- 安装包 / APK：Releases 页
- 源码 / Source：本仓库 · MIT

要求 / Requires：Android 7.0+（minSdk 26），arm64-v8a / armeabi-v7a。

## 权限 / Permissions

| 权限 | 用途 |
| --- | --- |
| 使用情况访问 `PACKAGE_USAGE_STATS` | 看当前前台是哪个 App，用来判断要不要拦 |
| 无障碍服务 `BIND_ACCESSIBILITY_SERVICE` | 更及时地拿到前台切换（与上面二选一即可） |
| 悬浮窗 `SYSTEM_ALERT_WINDOW` | 5 秒停顿页那一层 |
| 通知 `POST_NOTIFICATIONS` | 行程中的常驻通知 |
| 无定位权限 | 地图是预先写好的线路，不需要 GPS |

## 它怎么运作 / How it works

- **地图**：MapLibre Native + Esri 栅格瓦片（免 key，带署名）。`textureMode` 必须关闭，否则部分系统会整窗合成两份。
- **线路**：`tools/routes_src/<城市>/*.csv` → `tools/build_routes.py` → `app/src/main/assets/routes/**/*.geojson`，会校验站点是否落在折线上、站序是否单调、相邻站间距是否离谱。
- **计时**：一律用 `SystemClock.elapsedRealtime()`，掉帧、息屏都不影响专注时间；到站判定在服务里跑。
- **拦截**：`Foreground` 拿前台包名，命中被拦集合就弹停顿页；「回到行程」会真的 `killBackgroundProcesses` 把被拦 App 关掉。
- **暂停**：输密码暂停后完全不设限 —— 不弹拦截页、不关 App、不记被拦回；计时与线路同时冻住。
- **密码**：本趟临时密码（可选，可跳过）＋ 通用密码。半路被拦只认本趟临时密码；结束整趟、暂停这类会破坏行程的动作，只要存过任意一个密码就必须输。
- **更新**：启动时读官网页里 `<script id="dao-update">` 的 JSON 块，比对 `versionCode`；设置里有「自动检查更新」开关和「检查更新」按钮。
- **玻璃**：`ui/glass/GlassSurface.kt` 是唯一入口，Token 在 `design/Tokens.kt`；地图页用 `PixelCopy` 只抓浮层所在带区做模糊，不糊整屏。

## 自己编 / Build

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
gradle :app:assembleDebug        # 产物 app/build/outputs/apk/debug/app-debug.apk
gradle :app:testDebugUnitTest    # 几何单测
python3 tools/build_routes.py    # 重建线路资产并输出校验报告
```

依赖：AGP 8.5.2 / Kotlin 1.9.24 / Compose BOM 2024.06 / MapLibre 11.12.2 / Room 2.6.1。

## 线路资产 / Routes

首尔 10 条、枣庄 6 条（京沪高铁、BRT 走廊、台儿庄、山亭、滕州、高铁接驳）。坐标取自公开地图/政务数据，**是按站点顺序连成的折线，没有逐段测绘**，放大到街道级可能偏离真实道路几百米。

## 免责 / Notes

- 卫星影像版权：影像 © Esri · Maxar · Earthstar Geographics，界面里保留署名。
- 自用工具，无账号体系、无遥测。

MIT License.
