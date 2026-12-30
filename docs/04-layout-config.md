# 04. 画布排版与 `var_config.xml` 联动

## 1. 副屏画布尺寸与双摄安全区

以 **Xiaomi 17 Pro** 为例：
- 物理分辨率：**`904 × 572`**
- 左侧双摄参考区域（实测截帧拟合）：
  - 上镜中心：`(140, 142)`，半径约 `129 px`
  - 下镜中心：`(140, 430)`，半径约 `129 px`
- 绕镜头外缘画弧线时，建议半径 `142 px`、线宽 `3.5 px`；**不要在资源包内绘制黑色遮挡圆**。

## 2. `#view_width` 自适应比例

`manifest.xml` 建议避免把所有坐标写死为固定像素。参考系统写法：

```xml
<Var name="sr" type="number" expression="(#view_width / 904)" />
```

把 2D 元素的位置和宽高乘以 `#sr`，这样无论是 `904×572` 的真背屏还是不同尺寸的预览容器，排版都不会裁切偏移。

## 3. `var_config.xml` 语法与 MGL2 Uniform 联动

通过在 `.mrc` 根目录放置 `var_config.xml`，可以把参数直接暴露给小米原生 MAML 配置编辑器，并在 `manifest.xml` 里传给 GLSL uniform。

**实测必填属性名**（`com.miui.maml.widget.edit.ParseEditMamlConfig`）：

| 控件 | 正确属性名 | 常见错误写法 | 写错的后果 |
| --- | --- | --- | --- |
| `OnOff` / `SeekBar` 标题 | **`displayTitle`** | `text` | 开关/滑块无标题 |
| `SeekBar` 范围 | **`from` / `to`** | `min` / `max` | 最小值和最大值均为 `0`，滑块变空槽 |

完整样例见 [`sample/var_config.xml`](../sample/var_config.xml)：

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

在 `manifest.xml` 中声明同名默认变量并直接喂给 `<Uniform>`：

```xml
<Var name="cfgInk" expression="1" const="true" />
<Var name="cfgBg" expression="0" const="true" />
<!-- 传给 GLSL -->
<Uniform name="uBg" type="float4" valueExp="#backDX,#backDY,#cfgBg,0" />
```
