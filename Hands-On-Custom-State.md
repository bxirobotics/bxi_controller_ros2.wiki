# 手把手 1：从零添加自定义状态 Mod

本课创建 `com.example.sin_wave`，从基础走路状态进入正弦摆动，再按正常模式键返回。

> **适合第一次接触框架的开发者。** 本课只涉及两个文件，不要求先理解 Resource、Transition 或状态机内部实现。

## 完成结果

完成本课后，你将得到：

- 一个可被自动发现的 `com.example.sin_wave` Mod；
- 一个带强类型参数的 `ProceduralState`；
- 一组能够随节点启动完成加载和校验的状态与 routes。

## 先理解状态基类

`RobotControlState` 是框架的核心状态基类。状态机要求每个状态工厂最终返回它的实例，并通过它提供的 `on_bind/on_prepare/on_enter/on_update/on_exit/on_unbind` 生命周期执行控制逻辑。

本课使用的 `ProceduralState` 继承自 `RobotControlState`。它不是另一套状态系统，只是替初学者实现了时间累计、进入帧、运行帧和 `on_update()`。当这些默认行为不满足需求时，可以直接改为继承 `RobotControlState`，Mod ID、状态名和 routes 都不需要变化。

## 1. 建立目录

先确认终端位于仓库根目录：

```bash
cd ~/bxi_rl_controller_ros2_example
```

手工建立 Mod 目录：

```bash
mkdir -p src/bxi_example_py_elf3/mods/com.example.sin_wave
```

```text
src/bxi_example_py_elf3/mods/com.example.sin_wave/
  mod.yaml
  state.py
```

## 2. 写状态

`state.py`：

```python
from dataclasses import dataclass
import math

from bxi_example_py_elf3.framework.mod_api import ProceduralState


@dataclass(frozen=True)
class SinWaveParams:
    joint: str = "left_knee_pitch"
    amplitude: float = 0.25
    frequency: float = 0.5


class SinWaveState(ProceduralState[SinWaveParams]):
    Params = SinWaveParams

    def __init__(self, name, state_id, params=None):
        super().__init__(name, state_id, params)
        self._joint_index = None

    def gains(self, ctx):
        return ctx.last_motor_frame.kp, ctx.last_motor_frame.kd

    def compute_frame(self, ctx, elapsed):
        if self._joint_index is None:
            self._joint_index = ctx.robot_layout.index(self.params.joint)
        last = ctx.last_motor_frame
        frame = self.frame(ctx, last.qpos)
        frame.qpos[self._joint_index] += self.params.amplitude * math.sin(
            2.0 * math.pi * self.params.frequency * elapsed
        )
        return frame
```

`ProceduralState` 已经实现进入帧、运行帧、时间重置和正常电机输出。`advance=False` 由基类保证不推进 `elapsed`。这里显式选择沿用上一控制帧的 kp/kd，因此本教程只从正常受控状态进入；如果状态可从零力矩模式进入，必须提供自己的非零安全增益。

## 3. 写清单

`mod.yaml`：

```yaml
schema: 1
id: com.example.sin_wave
name: 正弦摆动
version: 1.0.0
api: ">=2,<3"
enable: true
entrypoint: null
visibility: public
requires:
  - id: com.bxi.basic_actions
    version: ">=1,<2"
conflicts: []
python_exports: []
runtime_requirements:
  python: []
  ros: []
  system: []

events:
  activate: {slot: btn_10, value: 8}

states:
  sin_wave:
    factory: state:SinWaveState
    label: 正弦摆动
    priority: 100
    group: Customer
    icon: waves
    params:
      joint: left_knee_pitch
      amplitude: 0.25
      frequency: 0.5

routes:
  - from: com.bxi.basic_actions/normal
    event: activate
    to: sin_wave
    transition: first_frame_switch

  - from: sin_wave
    event: com.bxi.basic_actions/normal
    to: com.bxi.basic_actions/normal
    transition: dual_running_blend
```

这里的 Transition 描述的是：从状态机收到切换请求到目标状态正式进入之间，每个控制周期应该怎样生成电机帧。之所以不能一律直接切换，是因为两个状态的 `qpos/kp/kd` 可能不连续，直接换成目标输出可能让机器人突然动作。`first_frame_switch` 先用目标进入帧逐步建立控制力，`dual_running_blend` 则混合两边的运行帧；`ProceduralState` 已经提供了这两种过渡需要的帧能力。

`entrypoint: null` 让约定 factory 根据类上的 `Params` 自动构造 dataclass，所以不需要 `plugin.py`；其余描述头字段同样需要显式填写。

## 4. 构建和验证

```bash
colcon build --packages-select bxi_example_py_elf3 \
  --symlink-install --merge-install
source install/setup.bash
```

启动日志应包含：

```text
Mod com.example.sin_wave@1.0.0
```

状态完整名是 `com.example.sin_wave/sin_wave`。此时还没有遥控器输出 `btn_10=8`，可先用测试发布或继续第 3 课完成绑定。

## 检查清单

1. `factory: state:SinWaveState` 的模块和类存在。
2. 跨 Mod 引用有完整名称和 `requires`。
3. 参数名与 dataclass 字段一致、类型正确。
4. `ProceduralState` 的 `advance=False` 不推进 elapsed。
5. index 与现有状态错开；若冲突会自动调整并告警。

下一课：[模型动作状态](Hands-On-Model-State)。

要继续把这个状态逐步升级成模型、Resource、自定义 Transition、ROS 和 Driver，进入 [Mod 状态开发进阶指南](Mod-State-Development-Guide)。
