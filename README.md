# 小米背屏 MGL2 实时 3D 壁纸开发指南

这是一份聚焦于小米双屏设备（如 **Xiaomi 17 Pro / HyperOS 4**，副屏物理分辨率 `904 × 572`）**原生 `MGL2`（`GLScene` / `ShaderElement` / GLSL）实时 3D 背屏壁纸** 的开发资料。

**无需 `JsCanvas`、无需 WebView、无需运行时脚本引擎**——直接复用小米系统 MAML 引擎内置的 `libmglnative2.so`，在普通 `.mrc` 资源包里实时渲染 3D 网格、驱动重力视差与触摸形变。

![Xiaomi 17 Pro 副屏实时 3D 渲染实拍](assets/device-rear-3d.png)

## 效果展示

### MGL2 实时 3D（`Orynnx-StarNap-3D.mrc`）

| 亮屏待机 | 息屏（AOD） | 轻拍闭眼笑 |
| --- | --- | --- |
| ![亮屏待机](assets/full-preview-light.png) | ![息屏](assets/full-preview-dark.png) | ![轻拍闭眼笑](assets/full-pat.png) |

| 单侧拉脸形变 | 重力向左上方倾斜 | 重力向右倾斜 |
| --- | --- | --- |
| ![单侧拉脸](assets/full-pull.png) | ![左倾](assets/full-tilt-leftup.png) | ![右倾](assets/full-tilt-right.png) |

### 混合渲染对照（`Orynnx-StarNap.mrc`）

| 亮屏 | 息屏 | 捏脸与耳朵 | 亮息屏过渡 |
| --- | --- | --- | --- |
| ![亮屏](assets/starnap-day.png) | ![息屏](assets/starnap-aod.png) | ![捏脸与耳朵](assets/starnap-poses.png) | ![亮息屏过渡](assets/starnap-motion.png) |

## 成品样例

本仓库附带可直接参考的成品背屏卡片（`sample/`）：

| 文件 | 说明 |
| --- | --- |
| [`sample/Orynnx-StarNap-3D.mrc`](sample/Orynnx-StarNap-3D.mrc) | **纯 MRC 实时 3D 成品包**：MGL2 实时 3D 角色 + 玻璃时钟 + 电量弧 + 重力视差 + 触摸捏脸/眨眼 + `var_config.xml` |
| [`sample/Orynnx-StarNap.mrc`](sample/Orynnx-StarNap.mrc) | 混合渲染对照包（离线烘焙 30 姿态 + 实时运动层 + 玻璃折射时钟） |
| [`sample/var_config.xml`](sample/var_config.xml) | 适配 MAML 编辑器解析器的配置样例（`displayTitle` / `from` / `to`） |

## 目录结构

```text
xiaomi-rearscreen-mgl2-guide/
├── README.md
├── docs/
│   ├── 01-pipeline.md         # 原生 MGL2 管线与 glTF 单 primitive 拆件规范
│   ├── 02-shaders.md          # Linear→sRGB、硬边色块眼睛、单侧脸颊形变与 uniform 避坑
│   ├── 03-sensors-touch.md    # 重力视差、触摸脉冲/拖拽弹性表达式与息屏省电
│   └── 04-layout-config.md    # 904×572 画布、#view_width 自适应与 var_config.xml 写法
├── shaders/                   # 成品使用的 GLSL 着色器源码（paint/eye/ink/brow/part/sky）
├── tools/
│   └── split_mgl.mjs          # 多 mesh GLB → 单 primitive GLB 离线拆件脚本
├── sample/
│   ├── Orynnx-StarNap-3D.mrc
│   ├── Orynnx-StarNap.mrc
│   └── var_config.xml
├── assets/                    # 真机副屏实拍与姿态/过渡参考图
├── NOTICE.txt                 # 第三方开源声明（Glasmio 0.1.0, Apache-2.0）
└── Glasmio-LICENSE.txt
```

## 阅读顺序

1. [01. 原生 MGL2 管线与 glTF 拆件规范](docs/01-pipeline.md)
2. [02. GLSL 着色器、色彩空间与形变避坑](docs/02-shaders.md)
3. [03. 重力视差、实时触摸表达式与息屏控制](docs/03-sensors-touch.md)
4. [04. 904×572 画布、自适应排版与 `var_config.xml`](docs/04-layout-config.md)

## 验证范围

- **真机已验证**（Xiaomi 17 Pro `pandora` / HyperOS `OS4.0` / API 37）：
  - `904 × 572` 副屏实时 3D `Orynnx-StarNap-3D.mrc` 渲染、时钟/电量/步数更新；
  - MGL2 `libmglnative2.so` 的拆件、属性槽位、`VertexLayout.SEPARATE` 与 uniform 约束。
- 其他 HyperOS 版本或机型的原生 MGL2 行为需自行复测。

## 致谢与声明

- 玻璃折射、色散与边缘高光算法改编自 **Glasmio Glass 0.1.0**（Apache License 2.0），详见 [`NOTICE.txt`](NOTICE.txt) 与 [`Glasmio-LICENSE.txt`](Glasmio-LICENSE.txt)。
- 本资料为独立社区研究，与小米公司无隶属或背书关系。
