# android-build-test

最小安卓测试项目，用来验证 GitHub Actions 云端构建是否通畅。

- 单模块、纯 Java、无运行时第三方依赖，包名 `com.example.helloworld`
- compile/target SDK 34，minSdk 24，AGP 8.5.2
- 推送到 main 后，GitHub Actions 会用 JDK 17 + Gradle 8.7 打调试 APK、跑单元测试，并把 APK 上传为构建产物（保留 14 天）

本地用 Android Studio 打开时，先运行一次 `gradle wrapper` 生成 Wrapper 再构建。
