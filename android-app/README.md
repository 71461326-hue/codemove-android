# 码传 Android 版（验证用）

这是一个最简 WebView 壳，直接加载电脑上的 `send.html`，用于把手机端做成可安装的 APK 验证效果。传输逻辑完全复用现有网页版，不改动原来的 Demo 代码。

## 使用条件

1. 电脑上运行 `server.js`：`node server.js`
2. 手机和电脑在同一个 WiFi。
3. 电脑防火墙放行 8080 端口。
4. 手机当前局域网 IP 是 `192.168.31.91`。如发生变化，修改：

   `app/src/main/java/com/example/codemove/MainActivity.java`

   中的 `SERVER_URL` 常量，然后重新编译。

## 已实现

- 加载手机发送页，生成 5 位码
- 手机选文件（支持多选）
- WebRTC 直传到电脑
- 电脑→手机双向接收（send.html 已支持）

## 编译方式

本机没有 Java / Gradle / Android SDK，无法直接生成 APK。可选：

- 用 GitHub Actions 编译（仓库根目录已带 `.github/workflows/build-apk.yml`）
- 或安装 Android Studio 后打开本目录编译

编译产物：`app/build/outputs/apk/debug/app-debug.apk`
