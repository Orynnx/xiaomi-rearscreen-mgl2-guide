# 01. MGL2 XML 标签与属性参考

以下所有标签与属性均经真机 `libmglnative2.so` 实测可用，可作为编写 `.mrc` 内 `manifest.xml` 的速查表。

## 层级结构

```text
Widget
└── GLScene
    ├── Camera
    ├── Shader (1..N)
    ├── RenderMaterial (1..N)
    │   └── Uniform (0..N)
    ├── Primitive (1..N)
    └── RenderPass (1..N)
        └── Painter (1..N)
```

---

## `<GLScene>`

定义 3D 渲染视口与宿主图层。

| 属性 | 示例值 | 说明 |
| --- | --- | --- |
| `name` | `"scene3d"` | 场景唯一名称 |
| `x`, `y`, `w`, `h` | `"0"`, `"(#view_height-572)/2"`, `"904"`, `"572"` | 视口位置与尺寸，支持 MAML 表达式 |
| `frameRate` | `"30"` | 场景渲染帧率上限 |
| `viewType` | `"texture"` | 使用 `TextureView`（`GLTextureContainerView`）承载，便于与 2D 图层混合 |
| `transparent` | `"false"` / `"true"` | 是否透明背景（叠加在底层图片上方时设为 `true`） |
| `layerType` | `"bottom"` | 与 2D MAML 图层的叠放层级 |
| `depthFormat` | `"depth24"` | 深度缓冲格式 |
| `visibility` | `"not(#aod)*lt(#dim,1)"` | 可见性表达式；息屏时隐藏可停掉 3D 渲染 |

---

## `<Camera>`

| 属性 | 示例值 | 说明 |
| --- | --- | --- |
| `name` | `"cam"` | 相机名 |
| `fov` | `"60"` | 垂直视场角（度） |
| `nearClip`, `farClip` | `"0.1"`, `"100"` | 近/远裁剪面 |
| `eye` | `"0,0,3"` | 相机位置 `x,y,z` |
| `center` | `"0,0,0"` | 注视目标 `x,y,z` |
| `up` | `"0,1,0"` | 上方向向量 |

---

## `<Shader>`

声明一对顶点/片元着色器，路径相对于 `.mrc` 根目录。

```xml
<Shader name="toonPaint" vertex="shaders/paint.vert" fragment="shaders/paint.frag" />
```

---

## `<RenderMaterial>`

将 `<Shader>` 与渲染状态、Uniform 绑定在一起。

| 属性 | 可选值 / 示例 | 说明 |
| --- | --- | --- |
| `name` | `"toonBody"` | 材质名，供 `<Painter>` 引用 |
| `shader` | `"toonPaint"` | 对应的 `<Shader>` `name` |
| `enableBlend` | `"true"` / `"false"` | 是否开启 Alpha 混合 |
| `enableDepthTest` | `"true"` / `"false"` | 是否开启深度测试 |
| `enableDepthWrite` | `"true"` / `"false"` | 是否写入深度缓冲 |
| `cull` | `"none"` / `"back"` | 面剔除；实体描边（Backface Hull）通常用 `cull="back"` |
| `depthFunc` | `"lequal"` | 深度比较函数 |

---

## `<Uniform>`

放在 `<RenderMaterial>` 内部，每帧将常量或 MAML 表达式传入 GLSL。

| 属性 | 说明 |
| --- | --- |
| `name` | GLSL 中的 uniform 变量名 |
| `type` | `float`、`float3`、`float4` |
| `value` | 静态常量（如 `"-0.884,-0.537,0.968"`） |
| `valueExp` | 动态 MAML 表达式（多值用英文逗号分隔） |

```xml
<Uniform name="uMotion" type="float4" valueExp="#gravX,#gravY,#posX,#posY" />
<Uniform name="uRot" type="float4" valueExp="cos(#yaw),sin(#yaw),cos(#pitch),sin(#pitch)" />
<Uniform name="uOffset" type="float3" value="-0.884,-0.537,0.968" />
<Uniform name="uJoy" type="float" valueExp="#joyEnv" />
```

> **重要避坑**：不要在 vertex shader 中放 active 的标量 `float` uniform；详见 [02. GLB 与 GLSL 规范](02-shaders.md)。

---

## `<Primitive>`

加载单个 `.glb` 文件中的**第一个** primitive。

```xml
<Primitive name="part00" glb="mesh-00.glb" />
```

- 每个 `<Primitive>` 标签都会新建 parser 并只调用一次 `popPrimitive()`；
- **多 mesh GLB 必须先用 [`tools/split_mgl.mjs`](../tools/split_mgl.mjs) 拆成单 primitive GLB**，再逐个声明。

---

## `<RenderPass>` 与 `<Painter>`

按声明顺序执行绘制调用。典型顺序：背景 quad → 不透明本体 → 局部部件 → 眼睛/高光 → 描边（`cull="back"`）。

```xml
<RenderPass name="mainPass">
  <Painter material="sky" primitive="bgQuad" />
  <Painter material="toonBody" primitive="part00" />
  <Painter material="eyeL" primitive="part01" />
  <Painter material="inkBody" primitive="part02" />
</RenderPass>
```
