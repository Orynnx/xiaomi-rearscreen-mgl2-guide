# 02. GLB 预处理与 GLSL 着色器规范

## 1. 准备任意 `.glb` 模型

`libmglnative2.so` 对 glTF/GLB 输入有 3 条硬约束：

1. **单 primitive**：一个 `.glb` 文件只包含 1 个 mesh、1 个 primitive。多部件模型先用 [`tools/split_mgl.mjs`](../tools/split_mgl.mjs) 离线拆分（依赖 `@gltf-transform`，仅构建期使用 Node）。
2. **非交错 buffer 布局**：写出时必须使用 **`VertexLayout.SEPARATE`**。交错布局（Interleaved）会导致 native 读取顶点色出现乱色。
3. **移除蒙皮语义**：删除 `JOINTS_0` 和 `WEIGHTS_0`，否则报 `Unrecognized vertex semantic`。部件相对偏移通过 `uOffset`（`float3` uniform）传入。

## 2. GLSL 顶点属性槽位（Attribute Locations）

在 MGL2 引擎中，以下槽位是固定的：

| glTF 语义 | GLSL `location` | 常见类型 |
| --- | --- | --- |
| `POSITION` | `0` | `vec3` |
| `NORMAL` | `1`（视导出而定） | `vec3` |
| `TEXCOORD_0` | **`3`** | `vec2` |
| `COLOR_0` | **`5`** | `vec3` / `vec4` |

## 3. 最小可用着色器模板

**`basic.vert`**

```glsl
#version 300 es
layout(location = 0) in vec3 aPos;
layout(location = 5) in vec4 aColor;

uniform vec4 uRot;    // cos(yaw), sin(yaw), cos(pitch), sin(pitch)
uniform vec4 uMotion; // gravX, gravY, offsetX, offsetY

out vec3 vColor;

void main() {
    float cy = uRot.x, sy = uRot.y;
    float cp = uRot.z, sp = uRot.w;

    vec3 p = aPos;
    // 绕 Y 轴偏航
    float x1 = p.x * cy + p.z * sy;
    float z1 = -p.x * sy + p.z * cy;
    // 绕 X 轴俯仰
    float y2 = p.y * cp - z1 * sp;
    float z2 = p.y * sp + z1 * cp;

    vColor = aColor.rgb;
    // 简化投影示例：按需要换成标准 MVP 矩阵
    gl_Position = vec4(x1 * 0.35 + uMotion.z, y2 * 0.55 + uMotion.w, -z2 * 0.1, 1.0);
}
```

**`basic.frag`**

```glsl
#version 300 es
precision mediump float;
in vec3 vColor;
out vec4 fragColor;

vec3 toSrgb(vec3 c) {
    c = clamp(c, 0.0, 1.0);
    return mix(c * 12.92, 1.055 * pow(c, vec3(1.0 / 2.4)) - 0.055, step(vec3(0.0031308), c));
}

void main() {
    fragColor = vec4(toSrgb(vColor), 1.0);
}
```

## 4. 色彩空间规则：Linear → sRGB 只编码一次

- glTF 的 **`COLOR_0` 是线性空间（Linear）**；
- MGL2 输出到**非 sRGB 帧缓冲**；
- 因此：所有顶点色光照、提亮、乘性吸收（如染色/红晕）都在线性空间完成后，在 fragment 末尾调用**一次** `toSrgb()`；
- 如果某个着色器直接使用从图片吸管取样的 sRGB 色值（例如纯色块眼睛、UI 图案），**不要再经过 `toSrgb()`**，否则会二次 gamma 过曝。

## 5. 原生 GLSL 常见坑清单

| 坑 | 现象 | 解决方法 |
| --- | --- | --- |
| vertex stage 使用标量 `float` uniform | `std::bad_alloc` / `SIGSEGV`（尤其在 ARM 翻译/部分驱动下） | 统一打包成 `vec4`（`float4`），标量仅放在 fragment |
| vertex shader 内调用大量 `sin`/`cos` | 原生着色器编译压力大或不稳定 | 在 MAML `valueExp` 算好 `cos(#yaw),sin(#yaw)` 传给 `uRot` |
| `<Texture2D>` 加载大图 atlas | native 路径可能出现 `std::bad_alloc` | 优先用顶点色 `COLOR_0` 或解析式硬边色块（`step`） |
| `valueExp` 逗号分隔多值 | 首项表达式解析异常 | 给首项表达式加完整括号，例如 `(#side*2-1)` |
| 着色器含中文注释或多余空白 | 体积增大、部分加载器异常 | 打包前压缩为纯 ASCII、去注释和多余空白 |
| 多部件同时做局部变形 | 两侧一起被拉歪 | 用 `max(0.0, sign(p.x) * side)` 严格隔离受力侧；独立部件（如眼球）用单独 vertex shader 不参与变形 |

完整实战着色器可直接查阅 [`shaders/`](../shaders/)（共 11 个 `.vert` / `.frag` 文件）。
