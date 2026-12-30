# 03. 重力视差、实时触摸表达式与息屏控制

除了 3D 网格本身，背屏交互手感取决于**低延迟重力视差 + 按下即响应的弹性脉冲 + 息屏彻底停更省电**。

## 1. 重力传感器（零额外权限）

在 `manifest.xml` 的 `<VariableBinders>` 中声明：

```xml
<SensorBinder name="gravitySource" type="gravity" rate="1" threshold="0.02" enable="true">
  <Variable name="ovGravityX" index="0" type="double" default="0" />
  <Variable name="ovGravityY" index="1" type="double" default="0" />
  <Variable name="ovGravityZ" index="2" type="double" default="0" />
</SensorBinder>
```

- 读取 Android `TYPE_GRAVITY`（m/s²），**无需申请网络、定位或存储权限**。
- 传感器不可用时三轴默认为 `0`，画面停在静止姿态。
- 建议用 `z` 轴作为前后倾输入（竖持时自然接近 0），避免用户正常拿手机时画面永久偏移。

## 2. 实时触摸脉冲与拖拽弹性

不要只依赖 `up` 事件或切换静态帧，建议在 `down` 事件立刻记录 `#touch_begin_time` 和 `#touch_x`：

- **瞬时点按脉冲（约 430 ms）**：
  `liveWave = (1 - liveT)^2 * cos(2π * liveT)`
  驱动微小的挤压（`scaleX` / `scaleY`）与朝向手指的倾斜，立即产生反馈。
- **按住挤脸 / 外拉拖拽**：
  `grip` 随按住时长/横向拖拽距离连续变化，直接传入 `uTouch.y`（`pull`），松手后沿弹性衰减归零。

![捏脸与耳朵姿态参考](../assets/starnap-poses.png)

## 3. 亮息屏过渡与省电

- 进入息屏（`enterAod`）时：
  1. 发送 `SensorCommand` `turnOff` **注销重力监听**；
  2. 所有视差位移与偏置乘清醒系数 `air = max(0, 1 - progress)` 淡回零；
  3. 停止手势响应，时间移至全屏中心，角色切至静态息屏态。
- 唤醒（`exitAod`）时：发送 `SensorCommand` `turnOn` 恢复传感器监听。

![亮息屏过渡参考](../assets/starnap-motion.png)
