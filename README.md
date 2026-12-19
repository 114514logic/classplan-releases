# ClassPlan 更新仓库

这是课表待办 ClassPlan 的公开自动更新源，只保存安装包和更新元数据，不包含用户数据或课程表。

## 安装

从最新 Release 下载 `classplan.apk` 安装即可：

https://github.com/114514logic/classplan-releases/releases/latest

v1.7.0 及之后的版本会在打开应用时检查本仓库的最新 Release，也可以在应用内“设置 → 软件更新”手动检查。发现新版本后，点击下载并安装；Android 系统仍会要求确认一次。

## Release 文件

每个 Release 都包含：

- `classplan.apk`：签名的 APK 安装包
- `update.json`：版本号、版本名、APK 地址、SHA-256 和更新说明

`update.json` 示例：

```json
{
  "versionCode": 9,
  "versionName": "1.6.2",
  "apkUrl": "https://github.com/114514logic/classplan-releases/releases/download/v1.7.0/classplan.apk",
  "sha256": "...",
  "notes": "..."
}
```

应用会校验 SHA-256、包名、版本号和签名后再调起 Android 系统安装器。更新不会清除本地课表、待办、查询网站和设置。

## 发布

维护者使用源码目录里的 `publish-release.cmd` 构建并上传当前版本到本仓库。GitHub 令牌只保存在维护者本机，不包含在 APK 或本仓库中。