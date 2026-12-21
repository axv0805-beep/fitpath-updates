手机版更新发布目录

发布命令（在 frontend 目录）：
  node scripts/publish-mobile-update.mjs --notes "本次更新说明" --push

--push 会通过 gh 命令把本目录文件提交到公开仓库 fitpath-updates，
GitHub Pages 地址：https://axv0805-beep.github.io/fitpath-updates/update.json
App 内「设置 → 软件更新」已默认填写该地址，启动时自动检查新版本。

每次发布前需要同步修改：
  - frontend/src/version.ts 的 APP_VERSION_NAME / APP_VERSION_CODE
  - frontend/android/app/build.gradle 的 versionName / versionCode（+1）
然后重新离线构建前端、执行 npx cap sync android、构建 APK，再运行本脚本。
