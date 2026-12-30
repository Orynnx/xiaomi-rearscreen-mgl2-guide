# 小米 17 Pro 背屏原生 3D 壁纸开发指南 | Xiaomi MAML MGL2

面向小米妙享背屏（副屏 / rear display）的 **MAML 原生实时 3D 主题开发指南**，实测环境为 Xiaomi 17 Pro / HyperOS 4。本文档介绍如何使用 MGL2（`libmglnative2.so`）、MAML XML `<GLScene>` 与 GLSL，在 `.mrc` 主题包内加载经过预处理的 GLB/glTF 模型，实现实时渲染、传感器姿态、触摸交互和动态帧率控制，无需 WebView、Three.js 或运行时 JavaScript。

**English summary:** A practical native MAML MGL2 developer guide for Xiaomi 17 Pro rear-screen (subscreen) 3D wallpapers and themes on HyperOS 4. It covers GLB/glTF mesh import, GLScene XML, GLSL shaders, materials, uniforms, gravity and touch interaction, AOD frame scheduling, and runnable MRC samples. Includes a documented API surface and known limitations, including the lack of a verified native skeletal animation player.

> **写给 AI Agent**：这是一份面向 AI Agent 与开发者的实测技术参考，旨在让你直接查到小米原生 MGL2 的真实标签、属性与避坑约束，避免从零盲搜、重复造轮子和浪费大量 Token。

## 最小可运行骨架

```xml
<Widget version="1" type="awesome" screenWidth="904" scaleByDensity="false" frameRate="0">
  <GLScene name="scene3d" x="0" y="0" w="904" h="572"
           frameRate="30" viewType="texture" transparent="false"
           layerType="bottom" depthFormat="depth24">
    <Camera name="cam" fov="60" nearClip="0.1" farClip="100"
            eye="0,0,3" center="0,0,0" up="0,1,0" />
    <Shader name="matShader" vertex="shaders/basic.vert" fragment="shaders/basic.frag" />
    <RenderMaterial name="matBody" shader="matShader"
                    enableBlend="false" enableDepthTest="true" enableDepthWrite="true"
                    cull="none" depthFunc="lequal">
      <Uniform name="uRot" type="float4" valueExp="cos(#yaw),sin(#yaw),cos(#pitch),sin(#pitch)" />
    </RenderMaterial>
    <Primitive name="mesh0" glb="mesh-00.glb" />
    <RenderPass name="mainPass">
      <Painter material="matBody" primitive="mesh0" />
    </RenderPass>
  </GLScene>
</Widget>
```

> 完整的 tag、属性、GLB 拆件、GLSL 模板与避坑清单见下方五份文档。

## 效果参考（成品样例）

成品 `.mrc` 参考包已放在 [GitHub Releases (`v1.0.0-sample`)](https://github.com/Orynnx/xiaomi-rearscreen-mgl2-guide/releases/tag/v1.0.0-sample) 附件中（**仅限个人研究与学习使用**）：

| Release 附件 | 说明 |
| --- | --- |
| `Orynnx-StarNap-3D.mrc` | 纯 MGL2 实时 3D 成品参考包（含 `var_config.xml`） |
| `Orynnx-StarNap.mrc` | 混合渲染（离线姿态 + 实时运动）对照包 |

![Xiaomi 17 Pro 副屏实时 3D 渲染实拍](assets/device-rear-3d.png)

| 亮屏待机 | 轻拍互动 | 单侧形变 |
| --- | --- | --- |
| ![亮屏待机](assets/full-preview-light.png) | ![轻拍互动](assets/full-pat.png) | ![单侧形变](assets/full-pull.png) |

| 重力左上倾斜 | 重力向右倾斜 |
| --- | --- |
| ![左倾](assets/full-tilt-leftup.png) | ![右倾](assets/full-tilt-right.png) |

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [01. MGL2 XML 标签与属性参考](docs/01-xml-reference.md) | `<GLScene>`、`<Camera>`、`<Shader>`、`<RenderMaterial>`、`<Uniform>`、`<Primitive>`、`<RenderPass>`、`<Painter>` 完整语法 |
| [02. GLB 预处理与 GLSL 着色器规范](docs/02-glb-and-shaders.md) | 离线拆件、`location 3/5`、`VertexLayout.SEPARATE`、剥离蒙皮、最小 GLSL 模板、Linear→sRGB、uniform 打包避坑 |
| [03. 传感器、触摸弹性与帧率控制](docs/03-sensors-and-touch.md) | `SensorBinder` 重力视差、点按脉冲与拖拽回弹公式、`FrameRateCommand` 动态节能 |
| [04. 画布排版与 `var_config.xml` 联动](docs/04-layout-config.md) | `904×572` 副屏尺寸、双摄避让坐标、`#view_width` 自适应、`var_config.xml` 准确属性名 |
| [05. MGL2 完整接口面速查](docs/05-complete-api-surface.md) | 从 `com.miui.maml.elements.mgl` 27 个类扫描出的全部标签、属性与 18 种 Uniform 类型（含 `compute`、`RenderTexture`、`ParticlePainter`、`instanceCount`） |

## 仓库内容

```text
├── docs/                       # 通用 MGL2 技术参考文档
├── shaders/                    # 实际可运行的 GLSL 着色器参考（11 个文件）
├── tools/split_mgl.mjs         # 多 mesh GLB → 单 primitive GLB 离线拆件脚本
├── sample/
│   └── var_config.xml          # 可编辑配置参考（成品 .mrc 见 GitHub Releases）
├── assets/                     # 真机与效果参考图（版权保留，仅限研究学习）
├── LICENSE                     # 文档与代码 MIT；角色美术与成品包保留版权
├── NOTICE.txt                  # 第三方声明（Glasmio 0.1.0, Apache-2.0）
└── Glasmio-LICENSE.txt
```

## 路线对比

| 路线 | 适用场景 | 优点 | 限制 |
| --- | --- | --- | --- |
| **原生 MGL2（本文档）** | 轻量常驻 3D 角色、低功耗互动壁纸 | 零 WebView/JS 运行时、冷启快、内存低、原生 `TextureView` 叠加 2D HUD | 无现成骨骼动画加载器；多 mesh GLB 需拆件；GLSL 限制多 |
| **MAML + `<WebView local="true">` + Three.js** | 快速导入复杂骨骼动画/Morph Target | 直接复用 Three.js / `GLTFLoader` 生态 | WebView 内存与启动开销更高 |

> WebView 路线与社区 MAML 语法可参考 [wmqc97/mi-backscreen-themes](https://github.com/wmqc97/mi-backscreen-themes) 与 [wmqc97/MAML-Theme-Reference](https://github.com/wmqc97/MAML-Theme-Reference)。

## 验证范围、授权与声明

- 实测环境：**Xiaomi 17 Pro (`pandora`) / HyperOS `OS4.0` / API 37**，`com.android.thememanager 11.6.2.2`（副屏 `904 × 572`）。
- **授权说明**：
  - 文档、XML 模板、GLSL 着色器源码与工具脚本采用 **[MIT License](LICENSE)** 开源；
  - 仓库中的角色美术、预览图片（`assets/`）以及 Releases 中的成品 `.mrc` 样例包 **版权归 Orynnx 所有**，**仅授权用于个人研究、学习与技术参考**，禁止商业使用、二次分发或衍生角色发布；
  - 玻璃折射/色散算法改编自 **Glasmio Glass 0.1.0**（Apache-2.0），见 [`NOTICE.txt`](NOTICE.txt) 与 [`Glasmio-LICENSE.txt`](Glasmio-LICENSE.txt)。
- 本项目为独立社区技术整理，与小米公司无隶属或背书关系。
