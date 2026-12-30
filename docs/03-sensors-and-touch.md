# 03. 传感器、触摸弹性与帧率控制

本页整理可直接复用的 MAML 表达式模式，用于把手机姿态、触摸和状态变化实时传递给 MGL2 uniform。

## 1. 重力传感器（无需额外权限）

```xml
<VariableBinders>
  <SensorBinder name="gravitySource" type="gravity" rate="1" threshold="0.02" enable="true">
    <Variable name="ovGravityX" index="0" type="double" default="0" />
    <Variable name="ovGravityY" index="1" type="double" default="0" />
    <Variable name="ovGravityZ" index="2" type="double" default="0" />
  </SensorBinder>
</VariableBinders>

<!-- 传感器有效判断 + 归一化到 [-1, 1] -->
<Var name="gravOn" expression="lt(0.04,abs(#ovGravityX)+abs(#ovGravityY)+abs(#ovGravityZ))" />
<Var name="gravX" expression="#gravOn*max(0-1,min(1,#ovGravityX/9.81))" />
<Var name="gravY" expression="#gravOn*max(0-1,min(1,#ovGravityZ/9.81))" />
```

- 读取 Android `TYPE_GRAVITY`（单位 m/s²），**无需申请网络、定位或存储权限**。
- 推荐使用 **`z` 轴**做上下俯仰输入（竖持手机时 `z` 自然接近 0，避免默认偏斜）。
- 息屏时通过 `SensorCommand` 发送 `turnOff` 注销监听，唤醒时 `turnOn` 恢复。

## 2. 瞬时点按脉冲公式

在交互热区的 `down`（而非 `up`）事件中记录 `#time_sys` 到 `liveAt`，即可得到约 `430 ms` 的阻尼余弦脉冲：

```xml
<Var name="liveT" expression="min(1,max(0,(#time_sys-#liveAt)/430))" />
<Var name="liveWave" expression="(1-#liveT)*(1-#liveT)*cos(#liveT*6.283185)" />
```

把 `#liveWave` 放入 `uPull.w`（或任意 `vec4` 分量），即可在 GLSL 中驱动瞬时挤压、抬头或闪光。

## 3. 拖拽弹性与松手回弹

- 按住时（`#grab = 1`）：按横向位移计算 `pressure`，限制在 `[minVal, maxVal]`。
- 松手瞬间（`up`）：保存当前 `releaseGrip` 和 `releaseT = #time_sys`。
- 松手后：用衰减余弦平滑回零：

```xml
<Var name="bounceT" expression="min(1,max(0,(#time_sys-#releaseT)/335))" />
<Var name="bounce" expression="#releaseGrip*(1-#bounceT)*(1-#bounceT)*cos(#bounceT*6.7)" />
<Var name="grip" expression="ifelse(#grab,#pressure,#bounce)" />
```

## 4. 动态帧率节能

无需全程 60 fps：
- **息屏（AOD）**：`<FrameRateCommand rate="0" />` 静止停帧，并配合 `<GLScene visibility="not(#aod)*...">` 关闭 3D 绘制；
- **亮屏待机**：降到低帧率（如 `12` fps）；
- **触发动画 / 充电 / 触摸拖拽**：临时切到 `30` 或 `60` fps，结束后延时降回。
