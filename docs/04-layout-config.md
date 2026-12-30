# 04. 904×572 排版、双摄避让与 `var_config.xml`

## 1. 副屏物理尺寸与镜头安全区

在 Xiaomi 17 Pro 上实测副屏信息：
- 物理分辨率：**`904 × 572`**
- 静态预览图（浅色/深色）标准尺寸：**`904 × 572`**（与系统预装壁纸一致）
- 左侧双摄参考中心（基于实机背屏截帧拟合圆）：
  - 上镜：`(140, 142)`，半径约 `129 px`
  - 下镜：`(140, 430)`，半径约 `129 px`
- 推荐进度弧半径 `142 px`、线宽 `3.5 px`，在靠内侧留出安全间隙；**不要在成包里画黑圆**。

## 2. 避免详情页预览被放大裁切

**实机踩坑**：如果在 `manifest.xml` 里写死固定像素坐标：

```xml
<Widget version="1" type="awesome" screenWidth="904" scaleByDensity="false">
  <Image x="0" y="(#view_height-572)/2" w="904" h="572" .../>
</Widget>
```

在真背屏（`904×572`）上显示正常；但在主题壁纸主屏详情页（`MAMLViewRearContainer` 约 `1042×659`）里，由于宿主未设 `config.flags = 1`，`ScreenElementRoot.setupScale` 会使用**主屏宽度 `1220`** 计算缩放（`1220/904 = 1.35×`），导致画面被放大裁切。

**推荐做法**：
- 像系统壁纸一样用 `#view_width` 计算缩放比（例如 `<Var name="sr" type="number" expression="(#view_width / 904)"/>`），所有坐标/宽高乘以 `#sr`；
- 或在宿主侧 Hook `ScreenElementRoot.setupScale(Element)` 按 `config.viewWidth / mDefaultScreenWidth` 修正缩放。

## 3. `var_config.xml` 正确属性规范

小米 `com.miui.maml.widget.edit.ParseEditMamlConfig` 对属性名非常严格。**写错会导致开关没标题、滑块变成空槽：**

| 控件 | 错误写法 | 正确写法 |
| --- | --- | --- |
| `OnOff` / `SeekBar` 标题 | `text="..."` | **`displayTitle="..."`** |
| `SeekBar` 范围 | `min="0" max="3"` | **`from="0" to="3"`** |

可参考 [`sample/var_config.xml`](../sample/var_config.xml)：

```xml
<?xml version="1.0" encoding="utf-8"?>
<WidgetConfig version="1">
  <SeekBar name="cfgGyro" displayTitle="陀螺仪灵敏度 (0低 1中 2高 3关)" default="1" from="0" to="3" />
  <OnOff name="cfgAutoCal" displayTitle="唤醒自动校准中值" default="1" />
  <OnOff name="cfgInk" displayTitle="描线轮廓" default="1" />
  <SeekBar name="cfgBlush" displayTitle="腮红浓度 (0无 1淡 2中 3浓)" default="2" from="0" to="3" />
  <OnOff name="cfgBlink" displayTitle="自动眨眼" default="1" />
  <OnOff name="cfgHud" displayTitle="显示日期天气与步数" default="1" />
  <SeekBar name="cfgBg" displayTitle="背景主题 (0星眠蓝 1暮色紫 2暖霞粉 3极夜青)" default="0" from="0" to="3" />
  <SeekBar name="cfgSway" displayTitle="耳发晃动强度 (对数曲线 0-10)" default="6" from="0" to="10" />
</WidgetConfig>
```
