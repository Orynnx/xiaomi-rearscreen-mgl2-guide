# 01. 原生 MGL2 管线与 glTF 拆件规范

小米系统 MAML 引擎内置了原生 `libmglnative2.so`，支持在普通 `.mrc`（ZIP 格式）中通过 `GLScene` / `ShaderElement` / GLSL 直接渲染 3D 网格，无需 WebGL 或 JS 运行时。

## 1. 最关键的 4 条引擎约束

在真实 `arm64` `libmglnative2.so` 上验证出的硬性约束：

1. **每个 `<Primitive glb="...">` 只加载一个 primitive**
   - 引擎每遇到一个 `<Primitive>` 标签会新建解析器并只调用一次 `popPrimitive()`。
   - **多 mesh GLB 不会自动画出全部部件**——必须提前离线拆成多个单 primitive GLB，在 `manifest.xml` 中逐个声明 `<Primitive>`，再由同一个 `RenderPass` 引用对应的 `<Painter>`。
2. **顶点属性槽位与 buffer 布局**
   - `COLOR_0` 映射到 GLSL vertex attribute **`location 5`**。
   - `TEXCOORD_0` 映射到 GLSL vertex attribute **`location 3`**。
   - 必须使用 **`VertexLayout.SEPARATE`（非交错布局）** 导出，否则 native 会读出乱色。
3. **剥离骨骼蒙皮流**
   - `JOINTS_0` / `WEIGHTS_0` 会触发 `Unrecognized vertex semantic` 错误。
   - 导出前必须剥离 skin 数据；若需要部件偏移（如眼球），显式通过 `uOffset` uniform 传入 rest translation。
4. **不要在 native 路径依赖 `<Texture2D>` 采样外部大图 atlas**
   - 模拟器 native 路径曾遇到 `std::bad_alloc`。
   - 更稳的方案是：Toon 毛发/身体优先使用顶点色 `COLOR_0`；眼睛、符号等小面积图案改用 GLSL 解析式硬边色块。

## 2. 使用 `tools/split_mgl.mjs` 离线拆件

本仓库提供的 [`tools/split_mgl.mjs`](../tools/split_mgl.mjs) 基于 `@gltf-transform`（仅离线构建需要 Node，运行时不需要）将多 mesh GLB 拆成单 primitive 部件：

- 移除 `JOINTS_0` / `WEIGHTS_0` 等未识别语义；
- 按 `VertexLayout.SEPARATE` 写回非交错 buffer；
- 输出每个 `mesh-XX.glb` 供 MAML `<Primitive>` 逐个引用。

参考成品 `sample/Orynnx-StarNap-3D.mrc` 的规模：共 **14 个单 primitive GLB**（12 个 Toon 部件 + 2 个眼球，约 11.8 万三角面），未启用任何骨骼动画，所有运动与形变全部由 GLSL + MAML 表达式实时驱动。
