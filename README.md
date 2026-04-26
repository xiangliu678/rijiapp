# 幸福年龄

一个 Android 原生 MVP：在 App 内实时显示年龄，用桌面小组件显示年龄，并记录幸福时刻。

## 当前功能

- 输入生日，实时显示 `17.999998 岁` 这类小数年龄
- 新增幸福时刻日记
- 本地 Room 数据库保存日记
- 桌面小组件显示当前年龄
- 点击小组件进入 App

## 打开方式

1. 用 Android Studio 打开这个文件夹。
2. 等待 Gradle Sync 完成。
3. 运行 `app` 到模拟器或 Android 手机。
4. 长按桌面添加「幸福年龄」小组件。

桌面小组件会受 Android 系统限制，不能像 App 内一样每秒刷新；当前配置为系统允许时刷新，点击进入 App 后可以看到实时变化。

## 不安装 Android Studio 的打包方式

可以把项目上传到 GitHub，然后用 GitHub Actions 云端打包 APK：

1. 在 GitHub 创建一个新仓库。
2. 上传这个项目的全部文件。
3. 打开仓库的 `Actions` 页面。
4. 运行 `Build Android APK` 工作流。
5. 构建完成后，在页面底部下载 `happiness-age-debug-apk`。
6. 解压后把 `app-debug.apk` 发到 Android 手机上安装。

首次安装需要在手机设置里允许“安装未知来源应用”。
