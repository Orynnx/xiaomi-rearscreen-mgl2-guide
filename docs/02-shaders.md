# 02. GLSL 着色器、色彩空间与形变避坑

本仓库 [`shaders/`](../shaders/) 目录包含成品使用的全部 GLSL 源码。打包前建议去注释与多余空白（压缩为 ASCII 字符串写入 MAML）。

## 1. 毛色：Linear → sRGB 只编码一次

glTF 的 `COLOR_0` 按规范是**线性光（Linear）**，而 MGL2 输出到**非 sRGB 帧缓冲**。若直接输出 `vColor`，整张脸会明显发暗发灰。

[`shaders/paint.frag`](../shaders/paint.frag) 的做法是在所有颜色运算结束后调用一次标准 `toSrgb(c)`：

- `c <= 0.0031308`：`12.92 * c`
- 否则：`1.055 * pow(c, 1.0 / 2.4) - 0.055`

颜色调整顺序：
1. **点按暖色提亮**：在线性空间做加法；
2. **腮红 / 红晕**：在线性空间做乘性吸收 `c *= mix(vec3(1.0), vec3(1.0, 0.64, 0.68), rosy)`，保留红通道、吸收部分 G/B；使用静姿模型坐标 `vSkin = aPos` 插值，让红晕随网格一起转动和拉伸；
3. **最终输出**：统一经过一次 `toSrgb(c)`。

## 2. 眼睛：解析式硬边平涂色块

[`shaders/eye.frag`](../shaders/eye.frag) 直接按 sRGB 采样色表使用 `step` 输出纯色块，不经过 `toSrgb()`（避免二次 gamma 过曝）：

| 区域 | sRGB (0–255) |
| --- | --- |
| 上眼白底色 | `[216, 215, 229]` |
| 下眼白底色 | `[255, 253, 252]` |
| 虹膜上格（橙棕） | `[182, 120, 41]` |
| 虹膜下格（亮金） | `[255, 212, 84]` |
| 外轮廓深棕 | `[118, 71, 33]` |
| 竖瞳深棕 | `[116, 67, 29]` |
| 奶白高光 | `[255, 254, 247]` |

## 3. 单侧捏脸形变：隔离脸颊、保护眼球

- **眼球 [`eye.vert`](../shaders/eye.vert) 完全不施加脸颊高斯**，仅跟随整颗头的轻压扁、重力偏航和俯仰，避免拉脸时把眼珠拉扁。
- **脸颊 [`paint.vert`](../shaders/paint.vert) 严格隔离单侧**：
  - `m = max(0.0, sign(p.x) * side) * pull`
  - 只有被抓一侧的下脸颊软肉响应高斯位移，另一侧保持静止。
- **眯眼与闭眼笑**：不在顶点阶段变形眼球网格，而在 fragment 阶段随 `abs(pull)` 上移裁切阈值，露出底层眼睑；触发 `#active` 笑眼时隐藏睁眼色块。

## 4. Uniform 打包与 MAML 表达式避坑

- **避免在 vertex stage 放 active 的标量 `float` uniform**（部分 `arm64` 翻译/驱动路径曾直接 `bad_alloc` / `SIGSEGV`）。统一打包成 `vec4`：

| uniform | 分量 |
| --- | --- |
| `uMotion` | `(gravX, gravY, faceDX, faceDY)` |
| `uTouch` | `(side, pull, tapWave, time_s)` |
| `uRot` | `(cos(yaw), sin(yaw), cos(pitch), sin(pitch))` |
| `uJoy` | 仅 fragment 使用的标量 `#active` |

- **把 `sin`/`cos` 移到 MAML 表达式计算后传入 `uRot`**，vertex shader 只做线性运算，显著降低原生着色器编译压力。
- **逗号分隔 `valueExp` 时，首项表达式加完整括号**，例如 `(#side*2-1)`，避免 MAML 解析优先级异常。
