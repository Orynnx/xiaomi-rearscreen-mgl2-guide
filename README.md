# 小米背屏 MGL2 实时 3D 壁纸开发指南

这是一份面向小米双屏设备（如 **Xiaomi 17 Pro / HyperOS 4**，副屏物理分辨率 `904 × 572`）的 **纯 `.mrc` 原生实时 3D 背屏壁纸开发方法** 公开资料。

**无需 `JsCanvas`、无需 WebView、无需运行时脚本引擎**——直接复用小米系统 MAML 引擎内置的 **`MGL2`（`GLScene` / `ShaderElement` / GLSL）** 管线，在普通 `.mrc` 资源包里实时渲染 3D 模型、驱动重力视差与触摸形变，并可与 2D 时钟、天气、电量、步数图层叠加。

![Xiaomi 17 Pro 副屏实时 3D 渲染实拍](assets/device-rear-3d.png)

## 成品样例（可直接参考）

本仓库附带已验证的成品背屏卡片（`sample/`）：

| 文件 | 说明 |
| --- | --- |
| [`sample/Orynnx-StarNap-3D.mrc`](sample/Orynnx-StarNap-3D.mrc) | **纯 MRC 实时 3D 成品包**：MGL2 实时 3D 角色 + 玻璃时钟 + 电量弧 + 重力视差 + 触摸捏脸/眨眼 + `var_config.xml` |
| [`sample/Orynnx-StarNap.mrc`](sample/Orynnx-StarNap.mrc) | 混合渲染参考包（离线烘焙 30 姿态 + 实时运动层 + 玻璃折射时钟） |
| [`sample/var_config.xml`](sample/var_config.xml) | 经真机验证的小米原生编辑器配置样例（`displayTitle` / `from` / `to`） |

![主题壁纸详情页实时预览对齐效果](assets/device-detail-scaled.png)

## 目录结构

```text
xiaomi-rearscreen-mgl2-guide/
├── README.md
├── docs/
│   ├── 01-pipeline.md         # 原生 MGL2 管线与 glTF 单 primitive 拆件规范
│   ├── 02-shaders.md          # Linear→sRGB、硬边色块眼睛、单侧脸颊形变与 uniform 避坑
│   ├── 03-sensors-touch.md    # 重力视差、触摸脉冲/拖拽弹性表达式与息屏节能
│   ├── 04-layout-config.md    # 904×572 双摄避让、var_config.xml 规范与详情页缩放
│   └── 05-packaging-debug.md  # HyperOS 4 打包、跨 UID 权限、rearScreen.db 与实机坑清单
├── shaders/                   # 成品使用的 GLSL 着色器源码（paint/eye/ink/brow/part/sky）
├── tools/
│   └── split_mgl.mjs          # 多 mesh GLB → 单 primitive GLB 离线拆件脚本
├── sample/
│   ├── Orynnx-StarNap-3D.mrc
│   ├── Orynnx-StarNap.mrc
│   └── var_config.xml
├── assets/                    # 亮屏、息屏、捏脸、过渡与真机截屏
├── NOTICE.txt                 # 第三方开源声明（Glasmio 0.1.0, Apache-2.0）
└── Glasmio-LICENSE.txt
```

## 阅读顺序

1. [01. 原生 MGL2 管线与 glTF 拆件规范](docs/01-pipeline.md)
2. [02. GLSL 着色器、色彩空间与形变避坑](docs/02-shaders.md)
3. [03. 重力视差、实时触摸表达式与息屏控制](docs/03-sensors-touch.md)
4. [04. 904×572 排版、双摄避让与 `var_config.xml`](docs/04-layout-config.md)
5. [05. HyperOS 4 打包、宿主机制与实机坑清单](docs/05-packaging-debug.md)

## 验证范围与边界

- **真机已验证**（Xiaomi 17 Pro `pandora` / HyperOS `OS4.0` / API 37）：
  - `904 × 572` 副屏实时 3D `Orynnx-StarNap-3D.mrc` 渲染、时钟/电量/步数更新；
  - `com.android.thememanager`（`11.6.2.2`）与 `com.xiaomi.subscreencenter`（`RELEASE-1.0.2612101509`）的跨 UID 目录权限、`rearScreen.db` 与 `runtime.json` 关系、`preview/theme/<resId>/` 镜像路径；
  - `var_config.xml` 属性解析规范（`displayTitle` / `from` / `to`）；
  - 详情页 `MAMLViewRearContainer` 与 `ScreenElementRoot.setupScale` 的预览缩放行为。
- **未宣称**：
  - 所有结论均基于上述系统与应用版本，其他 HyperOS 版本或机型需自行复测；
  - 第三方本地导入的 `.mrc` 不含线上 `productId` 与 `.mra` 授权文件，在主题壁纸详情页直接点「应用」可能触发 `DRM_ERROR_RIGHT_FILE_NOT_EXISTS` / HTTP `400`（见 [05. 打包与实机坑清单](docs/05-packaging-debug.md)）。

## 致谢与声明

- 玻璃折射、色散与边缘高光算法改编自 **Glasmio Glass 0.1.0**（Apache License 2.0），详见 [`NOTICE.txt`](NOTICE.txt) 与 [`Glasmio-LICENSE.txt`](Glasmio-LICENSE.txt)。
- 本资料为独立社区研究，与小米公司无隶属或背书关系。
