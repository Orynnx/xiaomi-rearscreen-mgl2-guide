# 05. HyperOS 4 打包、宿主机制与实机坑清单

记录在 **Xiaomi 17 Pro / HyperOS `OS4.0`** 上实测验证的宿主机制与踩坑点，供开发调试参考。

## 1. `.mrc` 包结构要求

- `.mrc` 本质是标准 ZIP，顶层放置 `manifest.xml`、可选 `var_config.xml`、`preview/`（如 `preview_rearscreen_0.png`、`preview_rearscreen_dark_0.png`）以及 GLB/图片资源。
- 避免路径穿越、重复大小写路径（`Manifest.xml` 与 `manifest.xml`）及异常压缩比。

## 2. 跨 UID 共享目录与权限

在实测机型上：
- 主题壁纸 `com.android.thememanager`：`uid=6101 (system_theme)`
- 背屏中心 `com.xiaomi.subscreencenter`：`uid=10213 (u0_a213)`
- 二者共同读写 `/data/system/theme_magic/users/0/rearScreen/`（SELinux 标签相同：`u:object_r:theme_data_file:s0:c512,c768`）。

**常见坑**：
- Java `File.createTempFile` / `mkdir` 默认产生 `0600` / `0700`，会导致另一个宿主直接 `EACCES` 无法读取 `runtime.json` 或进入壁纸目录。
- 参考系统自身策略：`runtime.json` 需要 `0666`（或 `0777`），壁纸目录建议 `0777`（以便 `system_theme` 写入 `editConfig`），静态资源文件 `0644`。
- 注意：主题壁纸 `RearScreenRuntimeRepository` 在解析 `runtime.json` 出错时会**直接删除该文件**，务必谨慎操作。

## 3. `rearScreen.db` 与 `runtime.json` 双端同步

- 主题壁纸的「背屏个性化」列表页读取自自身 Room 数据库 **`rearScreen.db`**（表 `rearScreenMine`），**不会自动发现**外部直接写入 `runtime.json` 的新条目。
- 相反，主题壁纸在 `RearScreenSettingActivity` 等页面保存状态时，会用 `rearScreen.db` 的内容原地写回 `runtime.json`，导致尚未入库的新壁纸条目被冲掉。
- 若使用 Xposed 模块桥接导入，建议在主题壁纸进程中监听 `runtime.json` 变化并实时同步到 `rearScreen.db`。

## 4. `metadata.mrm` 与详情页预览路径

- 详情页 `RearScreenWallpaperView` 会根据 `metadata.mrm` 的 `localId` / `assemblyId` 到以下目录读取内置预览文件名：
  `.../Android/data/com.android.thememanager/files/MIUI/theme/.data/preview/theme/<resId>/`
- 若 `metadata.mrm` 缺少 `localId`，会拼出 `/preview/theme/null/preview_rearscreen_0.png` 并报错。
- 补齐 `localId`、`assemblyId`、本地化 `titles` / `designers` / `descriptions`、`builtInPreviews` / `builtInThumbnails`、`isRearScreenEditable`、`isThirdParties: true`，并把 `runtime.json` 的 `isDownload` 设为 `true`（否则按钮会显示「下载」）。

## 5. 可编辑配置 `editConfig` 与已知限制

- 可编辑壁纸通过 `runtime.json` / `rearScreen.db` 的 `mamlEditConfigPath` 指向 `<壁纸目录>/editConfig`。
- **已知限制**：本地导入的 `.mrc` 不含线上 `productId` 与 `.mra` 授权文件，在主题壁纸详情页直接点击「应用」时，主题壁纸会尝试联网调用 `downloadRights` 返回 HTTP `400`（`DRM_ERROR_RIGHT_FILE_NOT_EXISTS`），导致流程在写入 `editConfig` 前中止。
- 工程上建议在自己的管理 App 中直接提供 `var_config.xml` 配置编辑、写入 `editConfig`，再经由背屏中心应用生效。
