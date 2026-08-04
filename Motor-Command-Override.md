# 运行时关节命令覆盖

ELF3 平台适配器提供一个具名关节 override 话题，用于调试新增关节、临时接入头部控制器，
或在不修改现有 29 自由度策略的情况下覆盖最终电机命令。它发生在状态输出已经解析成完整
Robot Layout 之后、`ActuatorCmds` 发布之前：

```text
当前 State / Transition 的 MotorFrame
  -> JointCommandResolver 补齐完整 Robot Layout
  -> actuators_cmds_override 按名称覆盖指定关节
  -> /simulation|hardware/actuators_cmds
```

Override 不会切换、暂停或重置状态机。当前状态和策略仍在后台正常运行；未被点名的关节继续
使用状态机本周期的输出。

## 话题与消息

| 环境 | 输入话题 |
| --- | --- |
| MuJoCo 仿真 | `/simulation/actuators_cmds_override` |
| 真机 | `/hardware/actuators_cmds_override` |

消息类型是 `communication/msg/ActuatorCmds`。每个数组都按 `actuators_name` 的顺序解释：

| 消息字段 | MIT 控制量 | 单位/要求 |
| --- | --- | --- |
| `actuators_name` | 关节语义主键 | 名称非空、不能重复，且必须存在于当前 Robot Layout |
| `pos` | `p_des` | rad；长度必须与名称数量相同 |
| `vel` | `v_des` | rad/s；建议显式发送，空数组按全 0 处理 |
| `kp` | `kp` | 非负；长度必须与名称数量相同 |
| `kd` | `kd` | 非负；长度必须与名称数量相同 |
| `torque` | `t_ff` | N·m；建议显式发送，空数组按全 0 处理 |

`pos/kp/kd` 不能省略。所有数值必须有限，数组长度错误、未知或重复关节名、NaN/Inf、负增益
都会使整条消息被原子拒绝，不会只应用其中一部分。

`MotorFrame` 内部和最终输出始终持有完整的五个 MIT 字段。旧状态只提供
`qpos/kp/kd` 时，框架会为 `vel/torque` 写入等长的 `float32` 全 0 数组；它们不是 `None`，
也不会沿用上一个周期的值。部分布局解析到完整 Robot Layout 时，缺失硬件关节的
`vel/torque` 同样为 0。

## 生命周期和安全规则

- 固定断流超时为 0.2 秒。发布端必须持续刷新，推荐 20–50 Hz。
- 消息停止或主动释放后，之前覆盖的五个 MIT 字段在 0.2 秒内插值回当前状态输出。
- 空 `actuators_name` 且所有命令数组也为空，表示主动释放。
- `com.bxi.basic_actions/zero_torque` 优先级更高，该状态下禁止 override。
- 首个合法机器人关节状态尚未建立 Robot Layout 时，override 会被忽略。
- 真机首次测试必须断使能或上吊架，并使用保守位置、增益和前馈力矩。

超时与释放插值是调试保护，不替代硬件急停、CAN 看门狗、关节限位或底层力矩饱和。

## 覆盖两个头部关节

启动仿真并进入 `normal` 后，下面的命令以 20 Hz 覆盖头部偏航和俯仰关节：

```bash
ros2 topic pub -r 20 \
  /simulation/actuators_cmds_override \
  communication/msg/ActuatorCmds \
  "{actuators_name: [head_z_joint, head_y_joint], pos: [0.35, -0.25], vel: [0.0, 0.0], kp: [16.747, 16.747], kd: [1.066, 1.066], torque: [0.0, 0.0]}"
```

这里 `head_z_joint=0.35 rad` 约为 20°，`head_y_joint=-0.25 rad` 约为 -14°。两者都在当前
MuJoCo 模型声明的关节范围内。按 `Ctrl+C` 停止发布后会触发断流释放。

也可以发送一次空消息立即请求释放：

```bash
ros2 topic pub --once \
  /simulation/actuators_cmds_override \
  communication/msg/ActuatorCmds \
  "{}"
```

真机使用完全相同的消息，只把话题前缀换成 `/hardware/`：

```text
/hardware/actuators_cmds_override
```

## 与 State 内部命令合成的区别

长期产品功能应优先在 `RobotControlState` 内使用 `JointCommandComposer`，明确模型、IK、轨迹
或 ROS 输入各自拥有的关节，并让命令参与状态生命周期。平台 override 更适合：

- 快速验证新增执行器和关节方向；
- 临时验证外部控制器输出；
- 在不改策略的情况下定位 29/31 自由度映射问题；
- 维护和诊断工具。

需要随 Mod 启停、参与 Transition 或进入状态图的控制逻辑，不应长期依赖全局 override 话题。

