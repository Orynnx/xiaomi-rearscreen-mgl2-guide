# 04. 904×572 画布、自适应排版与 `var_config.xml`

## 1. 副屏分辨率与镜头安全区

在 Xiaomi 17 Pro 上实测副屏参数：
- 物理分辨率：**`904 × 572`**
- 左侧双摄参考中心（基于实机背屏截帧拟合圆）：
  - 上镜：`(140, 142)`，半径约 `129 px`
  - 下镜：`(140, 430)`，半径约 `129 px`
- 推荐进度弧半径 `142 px`、线宽 `3.5 px`，在靠内侧留出安全间隙；**不要在成包里画黑圆**。

## 2. 使用 `#view_width` 做自适应排版

如果 `manifest.xml` 直接写死 `screenWidth="904"` 和固定像素坐标（如 `w="904" h="572"`），在副屏 `904×572` 上显示正常，但在不同尺寸的预览容器里容易出现裁切或偏移。

**推荐写法**：像系统壁纸一样通过 `#view_width` 计算缩放系数（例如 `<Var name="sr" type="number" expression="(#view_width / 904)"/>`），把 2D 元素的位置与宽高统一乘以 `#sr`。

## 3. `var_config.xml` 写法（配合 MGL2 uniform）

把可调参数通过 `var_config.xml` 暴露出来后，即可在 `manifest.xml` 里直接把同名变量传给 MGL2 的 shader uniform（如灵敏度、腮红浓度、描线开关、背景主题）。

注意小米 `ParseEditMamlConfig` 读取的**准确属性名**：

| 控件 | 错误写法 | 正确写法 |
| --- | --- | --- |
| `OnOff` / `SeekBar` 标题 | `text="..."` | **`displayTitle="..."`** |
| `SeekBar` 范围 | `min="0" max="3"` | **`from="0" to="3"`** |

完整样例见 [`sample/var_config.xml`](../sample/var_config.xml)。
