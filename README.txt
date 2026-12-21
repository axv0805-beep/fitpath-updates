手机版更新发布目录

1. 把本目录全部文件上传到支持 HTTPS 的静态托管（需允许跨域或直接使用任意静态站点）。
2. 在 App 内打开「设置 → 软件更新」，填写 update.json 的公开地址，例如：
   https://你的域名/fitpath/update.json
3. 之后每次改动：
   - 修改前端代码后，同步修改 android/app/build.gradle 的 versionCode（+1）与 versionName，
     以及 frontend/src/version.ts 中相同的版本号；
   - 重新执行离线构建与 APK 构建；
   - 重新运行本脚本并上传覆盖本目录。
   App 启动与点击「检查更新」时会对比 versionCode 并提示下载安装。
