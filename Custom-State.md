# 手把手添加自定义状态

本页从一个最简单的 `sin()` 摆动动作开始，完整演示如何新增一个状态类、注册到状态机、绑定按键、添加参数、私有变量、第一帧、自动退出和 action。

示例状态名：

```text
sin_wave
```

示例 Python 类：

```text
SinWaveState
```

## 1. 新状态应该放在哪里

当前已有状态在：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py
```

状态越来越多后，不建议继续把所有类堆进这个文件。推荐新建子目录：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/states/
```

示例文件：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/states/sin_wave_state.py
src/bxi_example_py_elf3/bxi_example_py_elf3/states/__init__.py
```

`__init__.py` 可以是空文件。

还要修改：

```text
src/bxi_example_py_elf3/setup.py
```

把子包加入 `packages`：

```python
packages=[
    package_name,
    f'{package_name}.inference',
    f'{package_name}.utils',
    f'{package_name}.states',
],
```

否则源码目录里存在文件，但安装后的 Python 包不一定包含 `states`。

## 2. 写最小状态类

新建：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/states/sin_wave_state.py
```

内容：

```python
from __future__ import annotations

import math
from typing import TYPE_CHECKING, Optional

import numpy as np

from bxi_example_py_elf3.robot_state_base import MotorFrame, RobotControlState

if TYPE_CHECKING:
    from bxi_example_py_elf3.bxi_example_demo import BxiExample


class SinWaveState(RobotControlState):
    def __init__(
        self,
        name: str,
        state_id: int,
        joint: int = 22,
        amplitude: float = 0.4,
        frequency: float = 1.0,
    ):
        super().__init__(name, state_id)
        self.joint = joint
        self.amplitude = amplitude
        self.frequency = frequency
        self.elapsed = 0.0
        self.base_qpos: Optional[np.ndarray] = None

    def on_enter(self, ctx: BxiExample) -> None:
        self.reset_loop(ctx)
        self.elapsed = 0.0
        self.base_qpos = ctx.joint_nominal_pos.copy()

    def get_first_frame(self, ctx: BxiExample) -> Optional[MotorFrame]:
        qpos = ctx.joint_nominal_pos.copy()
        return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)

    def get_motor_frame(self, ctx: BxiExample, dt: float) -> Optional[MotorFrame]:
        if self.base_qpos is None:
            self.base_qpos = ctx.joint_nominal_pos.copy()

        self.elapsed += dt
        qpos = self.base_qpos.copy()
        qpos[self.joint] += self.amplitude * math.sin(
            2.0 * math.pi * self.frequency * self.elapsed
        )

        return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)
```

重点：

- `ctx: BxiExample` 明确写出来，方便代码提示和类型检查。
- `state_machine.py` 仍然保持泛型，不依赖 `BxiExample`。
- `elapsed`、`base_qpos`、`joint`、`amplitude`、`frequency` 是状态私有变量，放在 `self` 上。
- `get_first_frame()` 给进入过渡使用。
- `get_motor_frame()` 是推荐的电机目标计算接口，返回 `(qpos, kp, kd)`。
- 没有特殊安全判断时，可以只实现 `get_motor_frame()`，让 `RobotControlState.on_update()` 自动调用 `ctx.set_motor_target()`。
- `get_transition_frame()` 给 `dual_running_blend` 这种双状态运行混合过渡使用；默认会复用 `get_motor_frame()`。

## 3. 导入状态类

打开：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py
```

在 import 区域加：

```python
from bxi_example_py_elf3.states.sin_wave_state import SinWaveState
```

`build_robot_states()` 会从已导入的 `RobotControlState` 子类里找行为类。只写文件但不导入，YAML 里的 `behavior: SinWaveState` 会找不到。

## 4. 在状态机 YAML 注册状态

打开：

```text
src/bxi_example_py_elf3/config/elf3_state_machine.yaml
```

在 `states:` 下添加：

```yaml
  sin_wave:
    behavior: SinWaveState
    params:
      joint: 22
      amplitude: 0.4
      frequency: 1.0
    transitions:
      on_event:
        normal:
          to: normal
          transition: soft_switch
        zero_torque: zero_torque
```

字段含义：

- `sin_wave`：状态名。
- `behavior: SinWaveState`：Python 类名。
- `params`：传给 `SinWaveState.__init__()` 的参数。
- `normal` event：切回 `normal`。
- `zero_torque: zero_torque`：简写，收到 `zero_torque` event 后切到 `zero_torque` 状态。

不要手写 `id`，除非外部系统必须依赖固定状态编号。当前框架会自动分配状态 id。

## 5. 给入口状态添加转移

假设从 `normal` 切到 `sin_wave`。

在 `states.normal.transitions.on_event` 里添加：

```yaml
        sin_wave:
          to: sin_wave
          transition: soft_switch
```

状态图现在是：

```text
normal --sin_wave--> sin_wave
sin_wave --normal--> normal
```

## 6. 声明 remote event

状态机只认识 event，不直接认识遥控器按键。

在 `remote_events:` 下添加：

```yaml
  sin_wave:
    slot: btn_10
    value: 5
```

含义：

```text
MotionCommands.btn_10 从其他值跳变到 5
  -> 产生 sin_wave event
```

## 7. 绑定键盘按键

打开：

```text
src/remote_controller/config/xbox_default.yaml
```

在 `sources.keyboard.signals` 添加：

```yaml
      keyboard.sin_wave: {from: keyboard.key, key: "0"}
```

在 `controls` 添加：

```yaml
  keyboard.sin_wave: {type: bool, source: keyboard.sin_wave}
```

在 `outputs.edge` 添加：

```yaml
    - output: btn_10=5
      when: [keyboard.sin_wave]
```

为什么用 `edge`：

- 状态切换是一次性事件。
- `edge` 条件满足时输出一帧，下一帧自动回 0。
- `RemoteEventAdapter` 看到 `btn_10` 跳变到 5，就触发一次 `sin_wave` event。

## 8. 同时绑定手柄组合键

如果希望键盘 `0` 或手柄组合键都能触发：

```yaml
outputs:
  edge:
    - output: btn_10=5
      when:
        any:
          - [trigger.right, button.west]
          - [keyboard.sin_wave]
```

如果这个组合键会在多处复用，可以先定义派生 control：

```yaml
controls:
  command.sin_wave:
    type: bool
    expr:
      any:
        - [trigger.right, button.west]
        - [keyboard.sin_wave]
```

然后：

```yaml
outputs:
  edge:
    - output: btn_10=5
      when: [command.sin_wave]
```

## 9. 用 YAML 调状态参数

`SinWaveState.__init__()` 支持：

```python
joint: int = 22
amplitude: float = 0.4
frequency: float = 1.0
```

YAML 里可以直接改：

```yaml
  sin_wave:
    behavior: SinWaveState
    params:
      joint: 24
      amplitude: 0.25
      frequency: 1.5
```

规则：

- `name` 和 `state_id` 由框架传入，不写进 `params`。
- `params` 字段必须和构造函数关键字参数匹配。
- 状态运行时私有变量放在 `self`，不要放到 `ctx`。

## 10. 添加自动返回

如果希望状态运行 3 秒后自动回到 `normal`，推荐写 YAML：

```yaml
  sin_wave:
    behavior: SinWaveState
    params:
      joint: 22
      amplitude: 0.4
      frequency: 1.0
    transitions:
      on_event:
        normal:
          to: normal
          transition: soft_switch
      after:
        - seconds: 3.0
          to: normal
          transition: soft_switch
```

这样状态类只负责动作本身，生命周期策略交给配置。

## 11. 在代码里主动切状态

如果结束条件依赖运行时，例如动作文件播放完、姿态不安全、模型状态达到某个阈值，可以在状态类里主动请求切换：

```python
ctx.request_state(
    "normal",
    trigger="sin_wave_finished",
    transition="soft_switch",
)
```

也可以使用 inline transition：

```python
ctx.request_state(
    "normal",
    trigger="sin_wave_finished",
    transition={"base": "first_frame_switch", "enter_duration": 0.1},
)
```

原则：

- 固定状态图写 YAML。
- 运行时判断写状态代码。

## 12. 定义第一帧

`get_first_frame()` 用于进入过渡。它返回：

```text
(qpos, kp, kd)
```

示例：

```python
def get_first_frame(self, ctx: BxiExample) -> Optional[MotorFrame]:
    qpos = ctx.joint_nominal_pos.copy()
    qpos[self.joint] += self.amplitude
    return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)
```

配合：

```yaml
transition: first_frame_switch
```

或：

```yaml
transition:
  base: first_frame_switch
  enter_duration: 0.3
```

进入状态前会先以新状态第一帧作为目标，并逐步增加 `kp/kd`。

## 13. 给状态添加 action

action 适合“不切状态，只改变当前状态内部行为”。

例如给 `SinWaveState` 加暂停：

```python
class SinWaveState(RobotControlState):
    def __init__(...):
        super().__init__(name, state_id)
        self.playing = True

    def on_update(self, ctx: BxiExample, dt: float) -> None:
        if self.playing:
            self.elapsed += dt
        # 后面继续用 self.elapsed 计算 qpos

    def on_action(self, ctx: BxiExample, action_name: str) -> bool:
        if action_name != "toggle_sin_pause":
            return False

        self.playing = not self.playing
        return True
```

YAML：

```yaml
  sin_wave:
    behavior: SinWaveState
    transitions:
      on_event:
        toggle_dance_pause:
          action: toggle_sin_pause
```

返回值：

- `True`：action 已处理。
- `False`：状态机继续找全局 action handler。
- 都找不到时会报错，避免静默失效。

## 14. 添加安全退出

很多动作需要姿态保护：

```python
def on_update(self, ctx: BxiExample, dt: float) -> None:
    if ctx.is_orientation_unsafe(ctx.current_quat_xyzw):
        ctx.request_state("zero_torque", trigger="safety")
        return

    # 正常动作逻辑
```

高危动作更应该在状态内部保留安全退出，而不是只依赖外部按键。

## 15. 使用模型状态作为动作

如果状态要调用模型，建议模式参考已有状态：

- 在 `on_prepare_enter()` 里预热模型。
- 在 `on_enter()` 里重置 timestep、私有变量。
- 在 `get_first_frame()` 里返回模型第一帧目标。
- 在 `get_motor_frame()` 里调用模型推理并返回 `(qpos, kp, kd)`。

结构：

```python
def on_prepare_enter(self, ctx: BxiExample, from_state, transition) -> None:
    super().on_prepare_enter(ctx, from_state, transition)
    ctx.preheat_model(ctx.my_policy, with_cmd_vel=True)

def on_enter(self, ctx: BxiExample) -> None:
    self.reset_loop(ctx)
    ctx.my_policy.timestep = ctx.my_policy.start_frame

def get_first_frame(self, ctx: BxiExample) -> Optional[MotorFrame]:
    return self._motor_frame(
        ctx.my_policy.target_dof_pos,
        ctx.my_policy.kps,
        ctx.my_policy.kds,
    )

def get_motor_frame(self, ctx: BxiExample, dt: float) -> Optional[MotorFrame]:
    qpos = ctx.my_policy.inference_step(...)
    return self._motor_frame(qpos, ctx.my_policy.kps, ctx.my_policy.kds)
```

如果需要新增模型对象，修改 `bxi_example_demo.py` 的模型加载，并确认 launch 里有对应模型 key。

## 16. 编译和运行

编译：

```bash
colcon build --symlink-install --packages-select bxi_example_py_elf3 remote_controller
```

加载环境：

```bash
source install/setup.bash
```

启动键盘遥控器：

```bash
ros2 launch remote_controller remote_controller_keyboard.launch.py
```

启动 example：

```bash
ros2 launch bxi_example_py_elf3 example_demo_hw.launch.py
```

观察状态机：

```bash
ros2 topic echo /simulation/state_machine_info
```

观察遥控器输出：

```bash
ros2 topic echo /motion_commands
```

## 17. 新状态 checklist

```text
1. 新建状态类，继承 RobotControlState。
2. 状态私有变量放 self。
3. ctx 类型直接写 BxiExample。
4. 实现 on_enter / on_update。
5. 如果需要过渡，提供 get_first_frame。
6. 在 robot_states.py 导入状态类。
7. 如果新建子包，更新 setup.py packages。
8. 在 elf3_state_machine.yaml 的 states 注册状态。
9. 给入口状态添加 transitions.on_event。
10. 在 remote_events 声明 event -> btn_N/value。
11. 在 xbox_default.yaml 绑定 source/control/output。
12. colcon build。
13. 观察 /motion_commands 和 /state_machine_info。
```
