# 05. MGL2 完整接口面速查（`com.miui.maml.elements.mgl`）

本文档直接从 **`com.android.thememanager 11.6.2.2`（Xiaomi 17 Pro `pandora` / HyperOS `OS4.0` / API 37）** 中的 `com.miui.maml.elements.mgl` 全部 **27 个 Java 类** 静态扫描提取，列出该版本 MAML 引擎暴露的 XML 标签、属性与枚举值。其他 HyperOS 或主题壁纸版本可能存在增减，请以对应版本实测为准。

> **状态标注**：未标注的字段为“引擎源码中存在”；**实测**表示已在 `Orynnx-StarNap-3D.mrc` 真机运行验证。其余能力（如 `compute`、`ParticlePainter`、`RenderTexture`、`UniformBuffer`、`instanceCount`）尚未做单独真机验收。

---

## 1. `<GLScene>`（`GLSceneScreenElement.java`）

| 属性 | 可选值 / 说明 |
| --- | --- |
| `name` | 场景名（实测） |
| `x`, `y`, `w`, `h`, `frameRate`, `visibility`, `layerType` | 继承自屏幕元素（实测） |
| `viewType` | 宿主视图类型，如 `"texture"`（实测） |
| `transparent` | `"true"` / `"false"`（实测） |
| `depthFormat` | `"depth16"` / `"depth24"`（实测） |
| `stencilFormat` | 模板缓冲格式 |
| `bufferScale` | 渲染缓冲缩放 |
| `corePolicy` | `"auto"` / `"big"` / `"biggest"` / `"small"` / `"smallest"` |
| `useTexturePackageName` | 纹理包名选项 |

子标签支持：`Camera`、`Primitive`、`RenderMaterial`、`RenderPass`、`RenderTexture`、`Shader`、`Texture2D`、`Transform`、`UniformBuffer`。

---

## 2. `<Camera>`（`CameraElement.java`）

- 静态属性：`name`、`fov`、`nearClip`、`farClip`、`eye`、`center`、`up`（实测）
- 动态表达式属性：`fovExp`、`nearClipExp`、`farClipExp`、`eyeExp`、`centerExp`、`upExp`

---

## 3. `<Transform>`（`TransformElement.java`）

- 静态属性：`name`、`position`、`eulerAngle`、`scale`
- 动态表达式属性：`positionExp`、`eulerAngleExp`、`scaleExp`

---

## 4. `<Shader>`（`ShaderElement.java`）

| 属性 | 说明 |
| --- | --- |
| `name` | 着色器名（实测） |
| `vertex` | 顶点着色器路径（实测） |
| `fragment` | 片元着色器路径（实测） |
| `compute` | **计算着色器路径**（引擎源码支持，未实测） |
| `src` | 资源来源 |

---

## 5. `<RenderMaterial>`（`RenderMaterialElement.java`）

| 属性 | 说明 |
| --- | --- |
| `name` | 材质名（实测） |
| `shader` | 引用的 `<Shader>` 名（实测） |
| `vertex`, `fragment` | 可直接内联指定着色器 |
| `enableBlend` | 混合开关（实测） |
| `blendFunc` | 混合函数 |
| `enableDepthTest` | 深度测试开关（实测） |
| `enableDepthWrite` | 深度写入开关（实测） |
| `depthFunc` | 如 `"lequal"`（实测） |
| `cull` | `"none"` / `"back"`（实测） |

子标签：`Uniform`、`Texture`（详见 `GLChildElement.java`：`name`、`type`、`value`、`valueExp`、`index`、`count`、`condition`）。

---

## 6. `<Uniform>` 支持的全部类型（`GLUtils.java`）

| 标量 | 向量 | 矩阵 |
| --- | --- | --- |
| `float`（实测） | `float2`、`float3`（实测）、`float4`（实测） | `mat2`、`mat3`、`mat4` |
| `int`、`uint` | `int2`、`int3`、`int4`、`uint2`、`uint3`、`uint4` | — |
| — | `bool2`、`bool3`、`bool4` | — |

> **实机避坑**：尽管源码支持全部上述类型，在 vertex stage 使用 active 的标量 `float` uniform 曾在部分驱动/翻译路径触发 `std::bad_alloc` / `SIGSEGV`，建议统一打包成 `float4`。

---

## 7. `<UniformBuffer>`（`UniformBufferElement.java`）

- 源码存在独立的 `<UniformBuffer>`（UBO）定义，并可在 `<Painter uniformBuffer="...">` 上引用（未实测）。

---

## 8. `<Primitive>` 与 `<Vertex>`（`PrimitiveElement.java`）

| 属性 | 可选值 / 说明 |
| --- | --- |
| `name` | 网格名（实测） |
| `glb` | 单 primitive `.glb` 文件路径（实测） |
| `mod` | 图元模式：`"points"`、`"lines"`、`"lines_strip"`、`"triangle_fan"`、`"triangle_strip"`（默认三角形） |
| `indices` | 手动索引数组 |
| `count` | 顶点/索引数量 |

子标签 `<Vertex>` 支持手动声明顶点属性：`size`、`type`（`"byte"` / `"ubyte"` / `"short"` / `"ushort"` / `"int"` / `"uint"` / `"half"`）、`value`。

---

## 9. `<RenderTexture>`（`RenderTextureElement.java`）

支持离屏渲染 / FBO / MRT：

| 属性 | 可选值 / 说明 |
| --- | --- |
| `name` | 渲染目标名 |
| `width`（及高度相关属性） | 缓冲尺寸 |
| `colorFormat` | `"r8"`、`"rgba8"`、`"rgba16f"` |
| `depth` | `"depth"` / `"depth_stencil"` |
| `levels` | mipmap 层级 |
| `wrapMod` | `"repeat"` / `"mirrored_repeat"` |
| 附件槽位 | `"color0"` ~ `"color7"` |

---

## 10. `<Texture2D>`（`Texture2DElement.java`）

属性：`name`、`srcType`、`srcid`、`useVirtualScreen`（提示：在模拟器 native 路径中采样外部大图 atlas 曾触发 `std::bad_alloc`）。

---

## 11. `<RenderPass>`、`<Painter>` 与 `<ParticlePainter>`

- **`<RenderPass>`**（`RenderPassElement.java`）：属性 `name`、`deActive`、`mask`；子标签 `Painter`、`ParticlePainter`。
- **`<Painter>`**（`PainterElement.java`）：属性 `name`、`material`（实测）、`primitive`（实测）、`shader`、`vertex`、`fragment`、`uniformBuffer`、**`instanceCount`**（实例化绘制）。
- **`<ParticlePainter>`**（`ParticlePainterElement.java`）：内置粒子绘制器，属性包括 `name`、`shader`、`vertex`、`fragment`、`src`、`enablePreWarm`、`frequency`/`frequencyExp`、`life`、`scale`/`scaleExp`、`startSize`/`startSizeExp`。
