# ELF3 状态机与遥控器扩展教程

本文是一份手把手教程，目标是从一个最简单的 `sin()` 摆动动作开始，逐步扩展到真实工程里需要的状态、遥控器按键、私有变量、过渡态、第一帧、action、自定义过渡行为和保护状态发布。

教程里的示例状态叫 `SinWaveState`。它不依赖动作模型，只用一个简单的正弦函数控制某个关节摆动，适合作为学习状态机和遥控器配置的最小例子。

## 1. 先理解几个文件

本教程主要会改这些文件：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_state_base.py
src/bxi_example_py_elf3/config/elf3_state_machine.yaml
src/remote_controller/config/xbox_default.yaml
src/bxi_example_py_elf3/config/release_protection.yaml
```

各文件职责：

- `robot_states.py`：写具体机器人状态，例如 `NormalState`、`DanceState`、`SinWaveState`。
- `robot_state_base.py`：写所有机器人状态共用的基类逻辑，例如 `RobotControlState`、`get_first_frame()` 默认行为、通用进入过渡行为。
- `state_machine.py`：通用状态机库。通常不应该为了某个机器人动作去改它。
- `elf3_state_machine.yaml`：业务状态机配置，定义有哪些状态、状态之间怎么切换、遥控事件如何映射。
- `xbox_default.yaml`：遥控器和键盘配置，定义输入来源、统一 controls、最终输出到 `MotionCommands` 的字段。
- `release_protection.yaml`：发布公开版时，哪些高危状态、模型和动作文件需要从公开分支移除。

数据流大致是：

```text
手柄 / 键盘
  -> remote_controller
  -> MotionCommands.btn_N / vel_des / yawdot_des
  -> BxiExample
  -> RemoteEventAdapter
  -> RobotStateMachine
  -> 当前 RobotControlState
  -> ctx.set_motor_target(qpos, kp, kd)
```

注意：`communication/msg/MotionCommands` 是底层兼容消息，不需要为了新增状态修改它。新增状态通常只需要新增 `btn_N` 映射和状态机配置。

## 2. 第一个动作：SinWaveState

我们先做一个最小状态：进入状态后，让某个关节围绕初始姿态做正弦摆动。

### 2.1 在 robot_states.py 里添加状态类

打开：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py
```

在任意具体状态类附近添加：

```python
class SinWaveState(RobotControlState):
    def __init__(
        self,
        name: str,
        state_id: int,
        joint: int = 22,
        amplitude: float = 0.4,
        frequency: float = 1.0,
        duration: float = 0.0,
    ):
        super().__init__(name, state_id)
        self.joint = joint
        self.amplitude = amplitude
        self.frequency = frequency
        self.duration = duration
        self.elapsed = 0.0
        self.base_qpos = None

    def on_enter(self, ctx: BxiExample) -> None:
        self.reset_loop(ctx)
        self.elapsed = 0.0
        self.base_qpos = ctx.joint_nominal_pos.copy()

    def on_update(self, ctx: BxiExample, dt: float) -> None:
        self.elapsed += dt

        qpos = self.base_qpos.copy()
        qpos[self.joint] += self.amplitude * math.sin(2.0 * math.pi * self.frequency * self.elapsed)

        ctx.set_motor_target(qpos, ctx.joint_kp, ctx.joint_kd)

        if self.duration > 0.0 and self.elapsed >= self.duration:
            ctx.request_state("normal", trigger="sin_wave_finished", transition="soft_switch")
```

这个状态做了几件事：

- `__init__()`：保存参数和私有变量。
- `on_enter()`：每次进入状态时重置计时器，并记录基础姿态。
- `on_update()`：每个控制周期更新正弦目标角度。
- `ctx.set_motor_target()`：把目标关节角度、`kp`、`kd` 交给主节点发布。
- `duration > 0`：如果配置了自动退出时间，时间到了就回到 `normal`。

### 2.2 私有变量为什么放在状态类里

`elapsed`、`base_qpos`、`amplitude`、`frequency` 都是 `SinWaveState` 自己的东西，应该放在状态类内部。

不要把这类变量塞进 `BxiExample`，否则状态多了以后会很难维护。

推荐：

```python
class SinWaveState(RobotControlState):
    def __init__(...):
        self.elapsed = 0.0
        self.base_qpos = None
```

不推荐：

```python
ctx.sin_wave_elapsed = 0.0
ctx.sin_wave_base_qpos = ...
```

## 3. 在状态机 YAML 里注册状态

打开：

```text
src/bxi_example_py_elf3/config/elf3_state_machine.yaml
```

在 `states:` 下面添加：

```yaml
  sin_wave:
    behavior: SinWaveState
    params:
      joint: 22
      amplitude: 0.4
      frequency: 1.0
      duration: 3.0
    transitions:
      on_event:
        normal:
          to: normal
          transition: soft_switch
        zero_torque: zero_torque
```

字段说明：

- `sin_wave`：状态名，后面状态转移会引用它。
- `behavior: SinWaveState`：对应 `robot_states.py` 里的 Python 类名。
- `params`：传给 `SinWaveState.__init__()` 的关键字参数。
- `transitions.on_event.normal`：收到 `normal` 事件时回到 `normal` 状态。
- `zero_torque: zero_torque`：简写形式，收到 `zero_torque` 事件时切到 `zero_torque`。

## 4. 让 normal 可以切到 sin_wave

还是在 `elf3_state_machine.yaml`，找到：

```yaml
  normal:
    behavior: NormalState
    speed_profile: normal
    transitions:
      on_event:
```

在 `on_event` 里添加：

```yaml
        sin_wave:
          to: sin_wave
          transition: soft_switch
```

现在状态机知道：

```text
normal --sin_wave事件--> sin_wave
```

## 5. 把 MotionCommands 映射成 sin_wave 事件

状态机不直接识别手柄按键，它识别事件名。事件名来自 `remote_events`。

在 `elf3_state_machine.yaml` 的 `remote_events:` 下添加：

```yaml
  sin_wave:
    slot: btn_10
    value: 5
```

含义是：

```text
收到 MotionCommands.btn_10 == 5 的跳变
  -> 产生 sin_wave 事件
  -> 状态机按配置切换到 sin_wave
```

注意：`btn_10` 可以承载多个值。已有例子里：

```yaml
back_flip:
  slot: btn_10
  value: 1
forward_flip:
  slot: btn_10
  value: 2
applause:
  slot: btn_10
  value: 3
hello:
  slot: btn_10
  value: 4
```

所以这里用 `value: 5`。

## 6. 给键盘和手柄绑定 sin_wave

打开：

```text
src/remote_controller/config/xbox_default.yaml
```

这个文件分三层：

```text
sources  -> 声明输入来源
controls -> 把输入变成统一控制量
outputs  -> 把控制量写到 MotionCommands
```

### 6.1 添加键盘 source

在 `sources.keyboard.signals` 里添加：

```yaml
      keyboard.sin_wave: {from: keyboard.key, key: "0"}
```

含义：

```text
键盘按下 0
  -> source keyboard.sin_wave = 1
```

### 6.2 添加 control

在 `controls:` 里添加：

```yaml
  keyboard.sin_wave: {type: bool, source: keyboard.sin_wave}
```

含义：

```text
source keyboard.sin_wave
  -> control keyboard.sin_wave
```

这里名字一样是为了好读，但它们属于不同层：

- source：输入层信号。
- control：统一控制层信号。

### 6.3 添加 output

在 `outputs.level` 里添加：

```yaml
    - output: btn_10=5
      when:
        any:
          - [trigger.right, button.west]
          - [keyboard.sin_wave]
```

含义：

```text
按住右扳机 + X
  或者
按键盘 0
  -> MotionCommands.btn_10 = 5
```

条件不满足时，`btn_10` 会自动回到 `0`。

## 7. 验证按键链路

先启动遥控器节点：

```bash
ros2 launch remote_controller remote_controller.launch.py
```

或键盘模式：

```bash
ros2 launch remote_controller remote_controller_keyboard.launch.py
```

观察 `MotionCommands`：

```bash
ros2 topic echo /motion_commands
```

按下键盘 `0` 或手柄组合键后，应看到：

```text
btn_10: 5
```

松开后应看到：

```text
btn_10: 0
```

如果 `outputs.publish_on_change: true`，没有变化时不会持续刷屏。需要固定频率观察时，可以临时改成：

```yaml
outputs:
  publish_on_change: false
```

## 8. 验证状态机切换

启动机器人业务节点后，观察状态机信息：

```bash
ros2 topic echo /simulation/state_machine_info
```

如果 launch 里使用了其他 `topic_prefix`，话题名可能不同。默认规则是：

```text
<topic_prefix>state_machine_info
```

触发 `sin_wave` 后，应该看到：

```json
"current": {
  "name": "sin_wave"
}
```

也可以看状态机导出的图：

```text
/tmp/elf3_state_machine.dot
/tmp/elf3_state_machine.mmd
```

## 9. 给状态添加 speed_profile

`speed_profile` 决定当前状态是否接收遥控器速度输入。

如果状态没有写 `speed_profile`：

```text
vx = 0
vy = 0
dyaw = 0
```

也就是说，这个状态不接受速度控制。

如果希望 `SinWaveState` 运行时也能读取遥控器速度，例如根据 `vx` 调整摆动幅度，可以先给它绑定一个已有 profile：

```yaml
  sin_wave:
    behavior: SinWaveState
    speed_profile: normal
    params:
      joint: 22
      amplitude: 0.4
      frequency: 1.0
```

或者新增一个 profile：

```yaml
speed_profiles:
  sin_wave_slow:
    vx_scale: 0.5
    vx_min: -0.5
    vx_max: 0.5
    vy_scale: 0.3
    yaw_scale: 0.8
```

再引用：

```yaml
  sin_wave:
    behavior: SinWaveState
    speed_profile: sin_wave_slow
```

注意：速度 profile 只会通过 `states.<state>.speed_profile` 显式引用，不会按状态名自动匹配。

## 10. 用遥控速度影响动作

如果你希望摇杆控制正弦动作的幅度，可以在 `on_update()` 里读取：

```python
ctx.current_cmd_vel
```

示例：

```python
def on_update(self, ctx: BxiExample, dt: float) -> None:
    self.elapsed += dt

    speed_scale = 1.0 + abs(float(ctx.current_cmd_vel[0]))
    qpos = self.base_qpos.copy()
    qpos[self.joint] += (
        self.amplitude
        * speed_scale
        * math.sin(2.0 * math.pi * self.frequency * self.elapsed)
    )

    ctx.set_motor_target(qpos, ctx.joint_kp, ctx.joint_kd)
```

这样向前推摇杆时，摆动幅度会变大。

## 11. 用 YAML after 自动退出

前面我们在代码里写了：

```python
if self.duration > 0.0 and self.elapsed >= self.duration:
    ctx.request_state("normal", trigger="sin_wave_finished", transition="soft_switch")
```

如果你不需要根据复杂逻辑判断结束，只是固定几秒后退出，可以把自动退出写在 YAML：

```yaml
  sin_wave:
    behavior: SinWaveState
    params:
      joint: 22
      amplitude: 0.4
      frequency: 1.0
      duration: 0.0
    transitions:
      after:
        - seconds: 3.0
          to: normal
          transition: soft_switch
      on_event:
        normal:
          to: normal
          transition: soft_switch
```

选择建议：

- 固定时间结束：优先用 YAML `after`。
- 动作内部条件结束：用 `ctx.request_state()`。
- 模型动作播放到末尾：通常在代码里判断。

## 12. 定义第一帧 get_first_frame

当使用 `first_frame_switch` 时，进入过渡会读取目标状态的第一帧：

```python
def get_first_frame(self, ctx):
    return qpos, kp, kd
```

对 `SinWaveState` 来说，第一帧应该对应 `elapsed = 0`，即：

```text
sin(0) = 0
```

所以第一帧就是基础姿态。

在 `SinWaveState` 里添加：

```python
def get_first_frame(self, ctx: BxiExample) -> Optional[MotorFrame]:
    qpos = ctx.joint_nominal_pos.copy()
    return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)
```

需要确认 `robot_states.py` 顶部已经有：

```python
from typing import Optional
from bxi_example_py_elf3.robot_state_base import MotorFrame, RobotControlState
```

现在可以把进入 `sin_wave` 的 transition 改成：

```yaml
        sin_wave:
          to: sin_wave
          transition: first_frame_switch
```

或者内联覆盖时间：

```yaml
        sin_wave:
          to: sin_wave
          transition:
            base: first_frame_switch
            enter_duration: 0.3
```

如果只覆盖 `enter_duration` 或 `exit_duration`，并且不写 `duration`，总过渡时长会按覆盖后的两侧时长重新计算。

如果你想总过渡时间更长，要显式写：

```yaml
transition:
  base: first_frame_switch
  duration: 0.8
  enter_duration: 0.3
```

## 13. 使用 transition.data

`state_machine.py` 不应该知道 `kp_start`、`kd_start` 这类机器人控制细节。它只负责透传：

```yaml
data:
  ...
```

`first_frame_switch` 的配置示例：

```yaml
transition_profiles:
  first_frame_switch:
    exit_duration: 0.02
    enter_duration: 0.1
    exit_behavior: hold_last_motor
    enter_behavior: first_frame_ramp_kp
    data:
      kp_start: zero
      kd_start: target
```

`robot_state_base.py` 里会读取：

```python
transition.data.get("kp_start", "current")
transition.data.get("kd_start", "target")
```

自定义过渡行为时，也应该使用 `transition.data` 放私有参数。

## 14. 使用 action 控制状态内部行为

`action` 适合控制当前状态内部行为，比如：

- 暂停 / 继续。
- 重置 phase。
- 切换摆动方向。
- 改变幅度档位。

### 14.1 给 SinWaveState 添加暂停变量

修改 `__init__()`：

```python
self.playing = True
```

修改 `on_enter()`：

```python
self.playing = True
```

修改 `on_update()`：

```python
if self.playing:
    self.elapsed += dt
```

完整片段：

```python
def on_update(self, ctx: BxiExample, dt: float) -> None:
    if self.playing:
        self.elapsed += dt

    qpos = self.base_qpos.copy()
    qpos[self.joint] += self.amplitude * math.sin(2.0 * math.pi * self.frequency * self.elapsed)
    ctx.set_motor_target(qpos, ctx.joint_kp, ctx.joint_kd)
```

### 14.2 实现 on_action

```python
def on_action(self, ctx: BxiExample, action_name: str) -> bool:
    if action_name == "toggle_sin_pause":
        self.playing = not self.playing
        return True

    if action_name == "reset_sin_phase":
        self.elapsed = 0.0
        return True

    return False
```

返回值含义：

- `True`：这个 action 已经被当前状态处理。
- `False`：当前状态不认识这个 action，状态机会继续找全局 action handler；如果都找不到会报错。

### 14.3 在状态机 YAML 里绑定 action

在 `sin_wave.transitions.on_event` 下添加：

```yaml
        toggle_sin_pause:
          action: toggle_sin_pause
        reset_sin_phase:
          action: reset_sin_phase
```

然后在 `remote_events` 里添加事件：

```yaml
  toggle_sin_pause:
    slot: btn_10
    value: 6
  reset_sin_phase:
    slot: btn_10
    value: 7
```

再到 `xbox_default.yaml` 里输出对应 `btn_10` 值：

```yaml
    - output: btn_10=6
      when: [keyboard.toggle_sin_pause]

    - output: btn_10=7
      when: [keyboard.reset_sin_phase]
```

上面的写法先用键盘触发，比较不容易和现有手柄组合冲突。如果要换成手柄组合，先检查 `outputs.level` 里有没有其他 binding 写同一个 `btn_N` 值，或者有没有同一组按键已经被占用。

## 15. 完整 SinWaveState 示例

最后，`SinWaveState` 可以整理成这样：

```python
class SinWaveState(RobotControlState):
    def __init__(
        self,
        name: str,
        state_id: int,
        joint: int = 22,
        amplitude: float = 0.4,
        frequency: float = 1.0,
        duration: float = 0.0,
    ):
        super().__init__(name, state_id)
        self.joint = joint
        self.amplitude = amplitude
        self.frequency = frequency
        self.duration = duration
        self.elapsed = 0.0
        self.playing = True
        self.base_qpos = None

    def on_enter(self, ctx: BxiExample) -> None:
        self.reset_loop(ctx)
        self.elapsed = 0.0
        self.playing = True
        self.base_qpos = ctx.joint_nominal_pos.copy()

    def get_first_frame(self, ctx: BxiExample) -> Optional[MotorFrame]:
        qpos = ctx.joint_nominal_pos.copy()
        return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)

    def on_update(self, ctx: BxiExample, dt: float) -> None:
        if self.playing:
            self.elapsed += dt

        qpos = self.base_qpos.copy()
        qpos[self.joint] += self.amplitude * math.sin(
            2.0 * math.pi * self.frequency * self.elapsed
        )

        ctx.set_motor_target(qpos, ctx.joint_kp, ctx.joint_kd)

        if self.duration > 0.0 and self.elapsed >= self.duration:
            ctx.request_state("normal", trigger="sin_wave_finished", transition="soft_switch")

    def on_action(self, ctx: BxiExample, action_name: str) -> bool:
        if action_name == "toggle_sin_pause":
            self.playing = not self.playing
            return True

        if action_name == "reset_sin_phase":
            self.elapsed = 0.0
            return True

        return False
```

## 16. 完整状态机 YAML 片段

```yaml
remote_events:
  sin_wave:
    slot: btn_10
    value: 5
  toggle_sin_pause:
    slot: btn_10
    value: 6
  reset_sin_phase:
    slot: btn_10
    value: 7

states:
  normal:
    behavior: NormalState
    speed_profile: normal
    transitions:
      on_event:
        sin_wave:
          to: sin_wave
          transition:
            base: first_frame_switch
            enter_duration: 0.3

  sin_wave:
    behavior: SinWaveState
    speed_profile: normal
    params:
      joint: 22
      amplitude: 0.4
      frequency: 1.0
      duration: 3.0
    transitions:
      on_event:
        normal:
          to: normal
          transition: soft_switch
        zero_torque: zero_torque
        toggle_sin_pause:
          action: toggle_sin_pause
        reset_sin_phase:
          action: reset_sin_phase
```

## 17. 完整遥控器 YAML 片段

```yaml
sources:
  keyboard:
    signals:
      keyboard.sin_wave: {from: keyboard.key, key: "0"}
      keyboard.toggle_sin_pause: {from: keyboard.key, key: "p"}
      keyboard.reset_sin_phase: {from: keyboard.key, key: "r"}

controls:
  keyboard.sin_wave: {type: bool, source: keyboard.sin_wave}
  keyboard.toggle_sin_pause: {type: bool, source: keyboard.toggle_sin_pause}
  keyboard.reset_sin_phase: {type: bool, source: keyboard.reset_sin_phase}

outputs:
  level:
    - output: btn_10=5
      when:
        any:
          - [trigger.right, button.west]
          - [keyboard.sin_wave]

    - output: btn_10=6
      when: [keyboard.toggle_sin_pause]

    - output: btn_10=7
      when: [keyboard.reset_sin_phase]
```

实际写入 `xbox_default.yaml` 时，不要重复创建顶层 `sources`、`controls`、`outputs`，而是把对应条目合并到现有位置。

## 18. 自定义过渡行为

已有的过渡行为包括：

- `none`：不做额外处理。
- `hold_last_motor`：保持上一帧电机目标。
- `first_frame_ramp_kp`：进入目标状态第一帧，按 progress 增加 `kp/kd`。

如果你想为 `SinWaveState` 写一个专属过渡，比如目标角度也从上一帧平滑插到第一帧，可以写一个新的 `enter_behavior`：

```yaml
transition_profiles:
  sin_pose_blend:
    enter_duration: 0.5
    exit_behavior: hold_last_motor
    enter_behavior: sin_pose_blend
    data:
      curve: smoothstep
      kp_start: current
      kd_start: target
```

然后在 `SinWaveState` 或 `RobotControlState` 里处理：

```python
def on_enter_transition(self, ctx, from_state, progress, transition):
    if transition.enter_behavior == "sin_pose_blend":
        self._enter_sin_pose_blend(ctx, progress, transition)
        return

    super().on_enter_transition(ctx, from_state, progress, transition)
```

示例实现：

```python
def _enter_sin_pose_blend(self, ctx, progress, transition):
    first_frame = self.get_first_frame(ctx)
    if first_frame is None:
        ctx.hold_last_motor_target()
        return

    qpos_target, kp_target, kd_target = self._motor_frame(*first_frame)

    curve = transition.data.get("curve", "linear")
    alpha = min(max(float(progress), 0.0), 1.0)
    if curve == "smoothstep":
        alpha = alpha * alpha * (3.0 - 2.0 * alpha)

    qpos = ctx.pos_last + (qpos_target - ctx.pos_last) * alpha
    kp = ctx.kp_last + (kp_target - ctx.kp_last) * alpha
    kd = kd_target

    ctx.set_motor_target(qpos, kp, kd)
```

原则：

- 不要为了 `sin_pose_blend` 去给 `TransitionProfile` 加新字段。
- 私有参数放到 `transition.data`。
- 具体状态或机器人基类自己解释 `transition.data`。

## 19. 保护状态配置

如果某个状态是高风险动作，不希望公开发布版包含它，可以写进：

```text
src/bxi_example_py_elf3/config/release_protection.yaml
```

示例：

```yaml
protected_states:
  sin_wave:
    behavior:
      - SinWaveState
    events: [sin_wave, toggle_sin_pause, reset_sin_phase]
    model_keys: []
    files: []
```

如果状态使用了模型或动作文件，也要写：

```yaml
protected_states:
  risky_motion:
    behavior:
      - RiskyMotionState
      - RiskyMotionBaseState
    events: [risky_motion]
    model_keys: [risky_motion]
    files:
      - ../data/risky_motion.npz
```

字段说明：

- `behavior`：需要从 `robot_states.py` 删除的类名。支持数组，因为有些状态有基类。
- `events`：需要从 `remote_events` 和 transition 引用中删除的事件。
- `model_keys`：需要从 launch/model dict 中删除的模型 key。
- `files`：需要从公开版删除的动作数据、模型或其他文件。

发布脚本会尽量删除受保护状态相关内容。如果某个不受保护状态仍然引用了这些 event 或 transition，脚本应该保留并输出 warning，而不是直接失败。

## 20. 构建与运行

修改 Python 或 YAML 后，先做语法检查：

```bash
python3 -B -m py_compile \
  src/bxi_example_py_elf3/bxi_example_py_elf3/state_machine.py \
  src/bxi_example_py_elf3/bxi_example_py_elf3/robot_state_base.py \
  src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py \
  src/bxi_example_py_elf3/bxi_example_py_elf3/bxi_example_demo.py
```

构建：

```bash
colcon build \
  --paths src/remote_controller src/bxi_example_py_elf3 \
  --packages-select remote_controller bxi_example_py_elf3 \
  --symlink-install --merge-install
```

加载环境：

```bash
source install/setup.bash
```

启动遥控器：

```bash
ros2 launch remote_controller remote_controller.launch.py
```

键盘模式：

```bash
ros2 launch remote_controller remote_controller_keyboard.launch.py
```

启动机器人业务节点：

```bash
ros2 launch bxi_example_py_elf3 example_demo_hw.launch.py
```

观察遥控器输出：

```bash
ros2 topic echo /motion_commands
```

观察状态机：

```bash
ros2 topic echo /simulation/state_machine_info
```

## 21. 常见问题

### 21.1 按键按了但状态不切换

按这个顺序查：

1. `xbox_default.yaml` 是否真的输出了对应 `btn_N=value`。
2. `/motion_commands` 里是否能看到这个值。
3. `elf3_state_machine.yaml` 的 `remote_events` 是否映射了这个 `btn_N=value`。
4. 当前状态的 `transitions.on_event` 是否允许响应该事件。
5. 状态名和事件名是否拼错。

### 21.2 状态类找不到

确认：

```yaml
behavior: SinWaveState
```

和 Python 类名完全一致：

```python
class SinWaveState(RobotControlState):
```

### 21.3 参数传不进去

YAML：

```yaml
params:
  amplitude: 0.4
```

Python 构造函数必须有同名参数：

```python
def __init__(..., amplitude: float = 0.4):
```

### 21.4 transition 时间没有按预期覆盖

如果这样写：

```yaml
transition:
  base: first_frame_switch
  enter_duration: 0.1
```

只覆盖进入侧时长，总时长会重新按 `exit_duration` 和 `enter_duration` 计算。

如果你显式写了：

```yaml
duration: 0.5
```

那么总过渡会保持 `0.5` 秒。

### 21.5 没有速度控制

检查当前状态是否写了：

```yaml
speed_profile: normal
```

没有 `speed_profile` 的状态会清零 `vx / vy / dyaw`。

### 21.6 publish_on_change 下看不到持续消息

`outputs.publish_on_change: true` 时，遥控器节点只在 payload 变化时发布。这样可以减少占用 `/motion_commands`，也方便其他节点临时发布命令。

调试时可以临时改成：

```yaml
outputs:
  publish_on_change: false
```

## 22. 新增状态检查清单

添加一个新状态时，按这个清单走：

- 在 `robot_states.py` 新增状态类。
- 状态类继承 `RobotControlState`。
- 私有变量放在状态类内部。
- 在 `on_enter()` 重置运行时变量。
- 在 `on_update()` 调用 `ctx.set_motor_target()`。
- 需要平滑进入时实现 `get_first_frame()`。
- 在 `elf3_state_machine.yaml` 的 `states` 注册状态。
- 从某个已有状态添加 transition 到新状态。
- 在 `remote_events` 添加事件映射。
- 在 `xbox_default.yaml` 添加 source、control、output。
- 需要速度控制时配置 `speed_profile`。
- 需要暂停/重置等状态内部操作时实现 `on_action()`。
- 需要私有过渡参数时放进 `transition.data`。
- 高危动作写入 `release_protection.yaml`。
- 运行 `py_compile`。
- 观察 `/motion_commands`。
- 观察 `/simulation/state_machine_info`。
