# ELF3 状态机、遥控器配置与扩展手把手教程

这份教程面向两类人：

- 只想加一个新动作、新按键、新状态的业务开发者。
- 想接入新遥控器、新协议、新输入设备的底层开发者。

教程按真实开发顺序组织：先理解数据流，再从一个 `sin()` 摆动状态开始，逐步加入按键绑定、私有变量、状态切换、过渡态、第一帧、自定义 action、自定义 driver 和发布保护。

本文不要求修改底层 `communication/msg/MotionCommands` 消息类型。新增状态、新遥控器、新按键，优先通过配置和状态类扩展。

## 0. 先看完整数据流

整体链路是：

```text
手柄 / 键盘 / 自定义遥控器
  -> InputDriver
  -> raw source，例如 js.axis.3、keyboard.normal、crsf.ch1
  -> sources，把 raw source 命名成业务可读 source
  -> controls，把不同设备混合成统一控制量
  -> outputs，把 controls 写入 MotionCommands
  -> remote_events，把 MotionCommands.btn_N/value 转成状态机 event
  -> RobotStateMachine
  -> 当前 RobotControlState 子类
  -> ctx.set_motor_target(qpos, kp, kd)
```

最重要的分层思想：

- `InputDriver` 只负责把物理输入变成标准化数值。
- `xbox_default.yaml` 负责把输入解释成统一控制量和输出。
- `elf3_state_machine.yaml` 负责定义状态、事件和状态转换。
- `RobotControlState` 子类只负责当前状态下怎么控制机器人。
- `state_machine.py` 是通用状态机库，不应该为了某个具体动作写死业务逻辑。

## 1. 文件职责

常用文件：

```text
src/remote_controller/config/xbox_default.yaml
src/remote_controller/src/main.cpp
src/remote_controller/src/input_driver.cpp
src/remote_controller/src/input_mapper.cpp
src/remote_controller/include/remote_controller/*.hpp

src/bxi_example_py_elf3/config/elf3_state_machine.yaml
src/bxi_example_py_elf3/config/release_protection.yaml
src/bxi_example_py_elf3/bxi_example_py_elf3/state_machine.py
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_state_base.py
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py
src/bxi_example_py_elf3/bxi_example_py_elf3/bxi_example_demo.py
```

推荐职责：

- `xbox_default.yaml`：遥控器配置。声明输入来源、混合 controls、输出到 `MotionCommands`。
- `input_driver.cpp`：内置 joystick / keyboard driver。小改动可以直接放这里。
- `input_mapper.cpp`：通用输入映射逻辑。一般不需要为了业务状态修改。
- `elf3_state_machine.yaml`：状态机配置。声明状态、事件、过渡方式、速度 profile。
- `state_machine.py`：通用状态机库。尽量保持机器人无关。
- `robot_state_base.py`：机器人相关的状态基类和通用过渡行为。
- `robot_states.py`：当前 example 已有状态。新状态多了以后，建议拆到独立文件后在这里导入。
- `bxi_example_demo.py`：ROS2 节点、模型加载、话题订阅发布、状态机运行上下文。
- `release_protection.yaml`：发布公开版时要移除的高危状态、模型 key 和动作文件。

## 2. 主线教程：从零添加一个 SinWaveState

我们先添加一个最简单的状态：进入状态后，让一个关节按 `sin()` 摆动。

这个例子不依赖模型文件，适合用来理解状态机、按键绑定、私有变量和过渡态。

### 2.1 新建状态文件

为了避免所有状态都堆在 `robot_states.py`，建议新状态放到独立文件。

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

    def on_update(self, ctx: BxiExample, dt: float) -> None:
        if self.base_qpos is None:
            self.base_qpos = ctx.joint_nominal_pos.copy()

        self.elapsed += dt
        qpos = self.base_qpos.copy()
        qpos[self.joint] += self.amplitude * math.sin(
            2.0 * math.pi * self.frequency * self.elapsed
        )

        ctx.set_motor_target(qpos, ctx.joint_kp, ctx.joint_kd)
```

这个类里有几个关键点：

- `ctx: BxiExample`：状态和当前节点强绑定，写成明确类型能获得代码提示。
- `state_machine.py` 仍然是泛型库，不依赖 `BxiExample`。
- `elapsed`、`base_qpos`、`joint`、`amplitude`、`frequency` 都是这个状态自己的私有数据，放在状态类内部。
- `get_first_frame()` 给过渡态使用。进入状态前，如果使用 `first_frame_switch`，状态机会先拿这一帧作为目标。

### 2.2 让状态类被加载

`build_robot_states()` 会从已导入的 `RobotControlState` 子类里找状态类。新文件里的类必须被导入。

打开：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py
```

在 import 区域加：

```python
from bxi_example_py_elf3.states.sin_wave_state import SinWaveState
```

如果你建立了 `states/` 目录，还需要确认有：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/states/__init__.py
```

可以是空文件。

还要打开：

```text
src/bxi_example_py_elf3/setup.py
```

把新子包加入 `packages`：

```python
packages=[
    package_name,
    f'{package_name}.inference',
    f'{package_name}.utils',
    f'{package_name}.states',
],
```

否则源码里能看到文件，但 `colcon build` 安装后 Python 可能找不到 `bxi_example_py_elf3.states`。

### 2.3 在状态机配置里注册状态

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

含义：

- `sin_wave`：状态名。状态机内部用这个名字跳转。
- `behavior: SinWaveState`：对应 Python 类名。
- `params`：传给 `SinWaveState.__init__()` 的关键字参数。
- `on_event.normal`：收到 `normal` 事件后切回 `normal`。
- `zero_torque: zero_torque`：简写形式，收到 `zero_torque` 事件后切到 `zero_torque`。

### 2.4 让 normal 可以切到 sin_wave

还是在 `elf3_state_machine.yaml`，找到 `states.normal.transitions.on_event`，添加：

```yaml
        sin_wave:
          to: sin_wave
          transition: soft_switch
```

现在状态图里有：

```text
normal --sin_wave--> sin_wave
sin_wave --normal--> normal
```

### 2.5 声明 remote event

状态机不直接判断键盘或手柄，它只接收事件名。事件名来自 `remote_events`。

在 `elf3_state_machine.yaml` 的 `remote_events:` 下添加：

```yaml
  sin_wave:
    slot: btn_10
    value: 5
```

含义：

```text
MotionCommands.btn_10 从其他值跳变到 5
  -> 产生 sin_wave event
  -> 当前状态如果配置了 sin_wave 转移，就执行对应转换
```

如果以后不想手写状态 id，可以继续不写 `id`。当前状态 id 会由 `build_robot_states()` 自动分配。只有需要兼容外部固定编号时才手动写 `id`。

### 2.6 在遥控器配置里绑定按键

打开：

```text
src/remote_controller/config/xbox_default.yaml
```

先给键盘加一个 source。找到 `sources.keyboard.signals`，添加：

```yaml
      keyboard.sin_wave: {from: keyboard.key, key: "0"}
```

这行要从左往右读：

```text
keyboard.sin_wave 这个业务 source
  由 keyboard.key 的 0 键产生
```

再把 source 变成 control。找到 `controls:`，添加：

```yaml
  keyboard.sin_wave: {type: bool, source: keyboard.sin_wave}
```

最后把 control 输出到 `MotionCommands.btn_10=5`。对于状态切换这种一次性命令，推荐放在 `outputs.edge`：

```yaml
  edge:
    - output: btn_10=5
      when: [keyboard.sin_wave]
```

`edge` 的语义是：条件从不满足变成满足时，输出一帧脉冲；下一帧自动回到 0。适合状态切换、启动系统命令这类一次性事件。

如果你希望手柄组合键和键盘都能触发同一个状态，可以写：

```yaml
  edge:
    - output: btn_10=5
      when:
        any:
          - [trigger.right, button.west]
          - [keyboard.sin_wave]
```

### 2.7 编译并运行

编译：

```bash
colcon build --symlink-install --packages-select remote_controller bxi_example_py_elf3
```

加载环境：

```bash
source install/setup.bash
```

启动键盘遥控器：

```bash
ros2 launch remote_controller remote_controller_keyboard.launch.py
```

启动机器人 example：

```bash
ros2 launch bxi_example_py_elf3 example_demo_hw.launch.py
```

观察遥控器输出：

```bash
ros2 topic echo /motion_commands
```

观察状态机信息：

```bash
ros2 topic echo /simulation/state_machine_info
```

如果使用了不同的 `topic_prefix`，状态机信息话题是：

```text
<topic_prefix>state_machine_info
```

## 3. 继续完善 SinWaveState

### 3.1 通过 YAML 调参数

状态类构造函数参数：

```python
def __init__(
    self,
    name: str,
    state_id: int,
    joint: int = 22,
    amplitude: float = 0.4,
    frequency: float = 1.0,
):
```

可以在 `elf3_state_machine.yaml` 里这样覆盖：

```yaml
  sin_wave:
    behavior: SinWaveState
    params:
      joint: 24
      amplitude: 0.25
      frequency: 1.5
```

规则：

- `name` 和 `state_id` 由框架传入，不要写进 `params`。
- `params` 里的字段必须是构造函数支持的关键字参数。
- 状态自己的私有变量放在 `self` 上，不要塞进 `ctx`。

### 3.2 用 after 自动返回

如果希望 `sin_wave` 运行 3 秒后自动回到 `normal`，不要在状态类里硬编码也可以，直接写 YAML：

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

`after` 是状态机层的自动转移。它的好处是状态类只描述动作本身，自动结束时间交给配置。

### 3.3 使用 speed_profile

`speed_profiles` 用来控制当前状态下速度输入如何缩放。

先定义 profile：

```yaml
speed_profiles:
  slow_demo:
    vx_scale: 0.3
    vx_min: -0.2
    vx_max: 0.2
    vy_scale: 0.2
    yaw_scale: 0.5
```

再挂到状态上：

```yaml
  sin_wave:
    behavior: SinWaveState
    speed_profile: slow_demo
```

注意：

- 状态通过 `speed_profile` 字段引用 profile 名。
- 如果状态没写 `speed_profile`，当前速度输入不会被这个状态接管。
- 如果写了不存在的 profile，节点会输出 warning，并且不应用速度缩放。

### 3.4 定义第一帧

`get_first_frame()` 用于进入状态前的过渡。它返回：

```text
(qpos, kp, kd)
```

例子：

```python
def get_first_frame(self, ctx: BxiExample) -> Optional[MotorFrame]:
    qpos = ctx.joint_nominal_pos.copy()
    qpos[self.joint] += self.amplitude
    return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)
```

配合 `first_frame_switch`：

```yaml
        sin_wave:
          to: sin_wave
          transition: first_frame_switch
```

这样切换到 `sin_wave` 时，会先进入目标状态的第一帧，再开始执行 `on_enter()` 和 `on_update()`。

### 3.5 单独覆盖某次 transition

常用过渡可以放到 `transition_profiles` 里复用。偶尔某个状态要单独调参数，可以直接写 inline transition：

```yaml
        sin_wave:
          to: sin_wave
          transition:
            base: first_frame_switch
            enter_duration: 0.3
            data:
              kp_start: zero
              kd_start: target
```

规则：

- `base` 表示继承哪个预设 profile。
- `enter_duration` 只覆盖进入侧过渡时间。
- `exit_duration` 只覆盖退出侧过渡时间。
- `data` 是过渡行为自己的私有数据，`state_machine.py` 只负责保存和透传，不理解里面的具体字段。

### 3.6 给状态添加 action

如果一个事件不切状态，只想让当前状态执行一个动作，用 `action`。

状态类里实现：

```python
def on_action(self, ctx: BxiExample, action_name: str) -> bool:
    if action_name != "toggle_sin_pause":
        return False

    self.playing = not self.playing
    return True
```

状态配置：

```yaml
  sin_wave:
    behavior: SinWaveState
    transitions:
      on_event:
        toggle_dance_pause:
          action: toggle_sin_pause
```

返回值规则：

- 返回 `True`：这个 action 已处理。
- 返回 `False`：状态机继续找全局 action handler。
- 都找不到时会报错，避免静默失效。

### 3.7 在代码里主动请求切状态

状态内部也可以主动切状态：

```python
ctx.request_state(
    "normal",
    trigger="sin_wave_finished",
    transition="soft_switch",
)
```

也可以带延迟：

```python
ctx.request_state(
    "normal",
    trigger="sin_wave_finished",
    transition={"base": "first_frame_switch", "enter_duration": 0.2},
    delay=0.5,
)
```

推荐原则：

- 固定的状态图关系优先写 YAML。
- 依赖运行时判断的转移可以写在状态代码里。

## 4. 遥控器 YAML 配置详解

遥控器配置文件是：

```text
src/remote_controller/config/xbox_default.yaml
```

推荐按这个顺序理解：

```text
sources  ->  curves  ->  controls  ->  outputs  ->  system
输入声明      曲线校准     统一控制量      写 MotionCommands   执行系统命令
```

### 4.1 sources：声明输入来源

`sources` 的职责是把底层输入命名成可读 source。

通用结构：

```yaml
sources:
  <group_name>:
    type: <driver_type>
    signals:
      <semantic.source.name>:
        from: <raw.source.name>
```

左边是业务可读 source，右边是 driver 产生的 raw source。

例子：

```yaml
sources:
  gamepad:
    type: joystick
    device: /dev/input/js0
    signals:
      gamepad.left_y: {from: js.axis.3, timeout_ms: 1000, failsafe: 0.0}
      gamepad.a: {from: js.button.0}

  keyboard:
    type: keyboard
    poll_timeout_us: 20000
    hold_ms: 200
    stop: space
    signals:
      keyboard.vx: {from: keyboard.axis, negative: s, positive: w}
      keyboard.sin_wave: {from: keyboard.key, key: "0"}
```

#### joystick / gamepad 字段

- `type: joystick` 或 `type: gamepad`：使用 Linux joystick driver。
- `device`：设备路径，例如 `/dev/input/js0`。
- `signals`：声明业务 source。
- `signals.<name>.from`：raw source，例如 `js.axis.3` 或 `js.button.0`。
- `signals.<name>.timeout_ms`：多久没有收到该 raw source 的连接心跳后触发 failsafe。`0` 或不写表示禁用。
- `signals.<name>.failsafe`：timeout 后写入的值，通常是 `0.0`。

`js.axis.N` 会由 driver 归一化到 `[-1, 1]`。

`js.button.N` 是按钮，按下为 `1.0`，松开为 `0.0`。

#### keyboard 字段

- `type: keyboard`：使用终端键盘 driver。
- `poll_timeout_us`：键盘轮询超时时间，单位微秒。
- `hold_ms`：按键 source 保持多久后自动归零。键盘没有真实 release 事件，所以需要这个字段。
- `stop`：哪个键清零运动轴，常用 `space`。
- `signals.<name>.from: keyboard.axis`：声明一个键盘模拟轴。
- `signals.<name>.negative`：让这个 source 输出 `-1.0` 的键。
- `signals.<name>.positive`：让这个 source 输出 `1.0` 的键。
- `signals.<name>.from: keyboard.key`：声明一个普通按键 source。
- `signals.<name>.key`：触发这个 source 的键。
- `signals.<name>.hold_ms`：覆盖单个 source 的保持时间。

支持的特殊键名：

```text
space
tab
esc / escape
```

其他按键通常写单字符，例如 `"1"`、`"q"`、`"w"`。

#### 自定义 driver 的 source

如果以后接 CRSF、串口、UDP 或其他遥控器，可以这样声明 source：

```yaml
sources:
  crsf:
    type: crsf
    signals:
      crsf.roll: {from: crsf.ch1, timeout_ms: 200, failsafe: 0.0}
      crsf.pitch: {from: crsf.ch2, timeout_ms: 200, failsafe: 0.0}
      crsf.throttle: {from: crsf.ch3, timeout_ms: 200, failsafe: 0.0}
      crsf.mode: {from: crsf.ch5, timeout_ms: 200, failsafe: 0.0}
```

这里的 `crsf.ch1`、`crsf.ch2` 是你的 `CrsfInputDriver` 负责写入的 raw source。

### 4.2 curves：曲线、死区和校准

`curves` 用来处理摇杆曲线、死区、校准。

例子：

```yaml
curves:
  stick:
    type: expo
    deadzone: 0.03
    expo: 0.2
    limit: [-1.0, 1.0]
    calibration:
      input: [-1.0, 0.0, 1.0]
      output: [-1.0, 0.0, 1.0]
```

字段：

- `type: expo`：指数曲线。`expo` 越大，中心越细腻。
- `type: piecewise`：分段线性曲线。
- `deadzone`：死区，小于等于该绝对值时输出 0。
- `expo`：指数曲线强度，范围 `[0, 1]`。
- `limit: [min, max]`：输出限幅。等价于 `min` 和 `max`。
- `min` / `max`：输出最小值和最大值。
- `calibration.input: [min, center, max]`：输入校准点。
- `calibration.output: [min, center, max]`：输出校准点。
- `calibration.clamp`：是否把输入限制在校准范围内，默认 true。
- `points`：`piecewise` 曲线点，必须按输入从小到大排序。

`piecewise` 例子，适合三档开关或非线性拨杆：

```yaml
curves:
  three_position:
    type: piecewise
    points:
      - [-1.0, -1.0]
      - [-0.2, 0.0]
      - [0.2, 0.0]
      - [1.0, 1.0]
```

### 4.3 controls：统一控制量

`controls` 把不同 source 统一成业务控制量。后面的 `outputs.when` 只应该判断 control，不应该直接判断 raw source。

#### analog control

例子：

```yaml
controls:
  move.vx:
    type: analog
    mix: max_abs
    sources:
      - source: gamepad.left_y
        direction: -1
        curve: stick
      - source: keyboard.vx
    deadzone: 0.03
    min: -1.0
    max: 1.0
    alpha: 0.03
```

字段：

- `type: analog`：连续模拟量。
- `source`：单个 source。
- `sources`：多个 source。
- `mix: max_abs`：取绝对值最大的输入。
- `mix: sum`：求和后限幅到 `[-1, 1]`。
- `mix: first_active`：按顺序取第一个非零输入。
- `direction`：方向，常用 `-1` 反向。
- `scale`：缩放。
- `offset`：偏移。
- `curve`：引用 `curves` 里的曲线。
- `deadzone`：control 层死区。
- `min` / `max`：输出范围。
- `alpha`：低通滤波系数，`1.0` 表示不滤波，越小越平滑。
- `expo`：control 层指数曲线。
- `invert`：是否取反。

#### bool control

按钮：

```yaml
controls:
  button.south: {type: bool, source: gamepad.a}
```

模拟轴当按钮：

```yaml
controls:
  trigger.left:
    type: bool
    source: gamepad.trigger_left
    threshold: 0.85
    hysteresis: 0.05
```

字段：

- `type: bool`：布尔控制量。
- `threshold`：大于阈值认为按下。
- `hysteresis`：迟滞，避免在阈值附近抖动。
- `invert`：反向。

#### enum control

三档开关、模式拨杆建议用 `enum`，不要硬写多个阈值按钮。

```yaml
controls:
  switch.mode:
    type: enum
    source: crsf.mode
    default: middle
    hysteresis: 0.03
    positions:
      low: [-1.0, -0.35]
      middle: [-0.34, 0.34]
      high: [0.35, 1.0]
```

字段：

- `type: enum`：枚举控制量。
- `default`：没有匹配区间时使用的值。
- `positions.<value>: [min, max]`：某个枚举值对应的模拟输入范围。
- `hysteresis`：当前枚举值的保持范围扩展，减少边界抖动。

使用 enum：

```yaml
when: [switch.mode=high]
```

或者：

```yaml
when:
  - equals:
      control: switch.mode
      value: high
```

#### 派生 bool control

如果某个组合键会被复用，可以在 `controls` 里定义一个派生 control：

```yaml
controls:
  command.sin_wave:
    type: bool
    expr:
      any:
        - [trigger.right, button.west]
        - [keyboard.sin_wave]
```

然后输出层只写：

```yaml
outputs:
  edge:
    - output: btn_10=5
      when: [command.sin_wave]
```

这样适合复杂项目。默认配置可以保持简单，不必为了一个只用一次的组合键专门声明 `command.*`。

### 4.4 outputs：写入 MotionCommands 或执行系统命令

`outputs` 是遥控器配置的最后一层。

```yaml
outputs:
  conflict_policy: first_wins
  publish_on_change: true

  analog:
    vel_des.x: move.vx
    vel_des.y: move.vy
    yawdot_des: move.yaw

  edge:
    - output: system.start
      when: [system.start]

  level:
    - output: btn_1=1
      when:
        any:
          - [shoulder.right, button.west]
          - [keyboard.normal]
```

#### outputs 顶层字段

- `conflict_policy: first_wins`：同一个 `btn_N` 被多个 binding 写入不同值时，保留先匹配的。
- `conflict_policy: last_wins`：后匹配的覆盖先匹配的。
- `conflict_policy: error`：冲突时报错。
- `publish_on_change: true`：只有 `MotionCommands` payload 变化时才发布。
- `publish_on_change: false`：固定 100Hz 发布。

`publish_on_change: true` 不应该让机器人因为摇杆不变而停下。遥控器节点不持续刷屏，但 `BxiExample` 会保持上一次收到的速度。真正的断联保护应该依赖 `timeout_ms/failsafe` 和 driver 的心跳。

#### outputs.analog

`analog` 写连续字段，推荐直接写 `MotionCommands` 字段路径：

```yaml
outputs:
  analog:
    vel_des.x: move.vx
    vel_des.y: move.vy
    vel_des.z: move.vz
    yawdot_des: move.yaw
    height_des: body.height
```

当前还支持这些简写：

```text
vx     -> vel_des.x
vy     -> vel_des.y
vz     -> vel_des.z
yaw    -> yawdot_des
height -> height_des
```

如果以后底层 `MotionCommands` 结构变化，优先改 `motion_commands_adapter.cpp`，不要把字段访问逻辑散落到各处。

`analog` 的高级写法：

```yaml
outputs:
  analog:
    vel_des.x:
      controls: [move.vx, autonomous.vx]
      mix: first_active
      scale: 1.0
      offset: 0.0
      limit: [-1.0, 1.0]
```

字段：

- `control`：单个 control。
- `controls`：多个 control。
- `mix`：`max_abs`、`sum`、`first_active`。
- `scale`：输出缩放。
- `offset`：输出偏移。
- `limit: [min, max]`：输出限幅。
- `min` / `max`：输出限幅。

#### outputs.level

`level` 是电平输出。条件满足时持续写目标值，条件不满足时自动回到 0。

```yaml
outputs:
  level:
    - output: btn_1=1
      when: [keyboard.normal]
```

适合：

- 需要保持的按钮状态。
- 组合键按住期间持续有效的命令。
- 兼容旧逻辑里按住按钮时 `btn_N` 保持为 1 的行为。

注意：`level` 不需要 `release_outputs`。当前逻辑会根据组合键是否满足自动决定输出值；不满足就回 0。

#### outputs.edge

`edge` 是上升沿输出。条件从 false 变成 true 时输出一次。

```yaml
outputs:
  edge:
    - output: btn_10=5
      when: [keyboard.sin_wave]
```

适合：

- 状态切换事件。
- `system.start` / `system.stop` 这类系统命令。
- toggle / pause 这类不应该每帧重复触发的命令。

对于 `btn_N=value`，`edge` 会在下一帧自动回 0。对于 `system.*`，只执行一次命令。

### 4.5 when 条件语法

最简单：

```yaml
when: [keyboard.normal]
```

多个条件同时满足：

```yaml
when: [shoulder.right, button.west]
```

任意一组满足：

```yaml
when:
  any:
    - [shoulder.right, button.west]
    - [keyboard.normal]
```

显式 pressed：

```yaml
when:
  - pressed: button.west
```

显式 released：

```yaml
when:
  - button.west
  - released: shoulder.left
  - released: shoulder.right
```

枚举等于：

```yaml
when:
  - switch.mode=high
```

或：

```yaml
when:
  - equals:
      control: switch.mode
      value: high
```

模拟量范围：

```yaml
when:
  - range:
      control: throttle
      min: 0.2
      max: 1.0
```

`when` 里引用的是 control 名，不是 raw source 名。

### 4.6 system：用 YAML 定义系统命令

`outputs.edge` 可以输出 `system.<name>`：

```yaml
outputs:
  edge:
    - output: system.start
      when: [system.start]
```

然后在 `system:` 里定义命令：

```yaml
system:
  start:
    - "mkdir -p /var/log/bxi_log"
    - "ros2 launch bxi_example_py_elf3 example_demo_hw.launch.py > /var/log/bxi_log/elf.log 2>&1 &"

  stop:
    - "pkill -f example_demo_hw.launch.py"
```

字段：

- `system.<name>` 是动作名。
- 每个动作是一个字符串数组。
- 遥控器节点按顺序执行这些 shell 命令。

系统互斥：

```yaml
system_mutexes:
  launch:
    acquire: start
    release: stop
```

含义：

- 执行 `system.start` 后，`launch` 锁定。
- 锁定期间再次执行 `system.start` 会被忽略。
- 执行 `system.stop` 后释放 `launch`。

执行系统命令后清零运动输入：

```yaml
system_reset_motion_after:
  - stop
```

## 5. 状态机 YAML 配置详解

状态机配置文件是：

```text
src/bxi_example_py_elf3/config/elf3_state_machine.yaml
```

顶层结构：

```yaml
initial_state: zero_torque

graph:
  validate: true
  export:
    dot: /tmp/elf3_state_machine.dot
    mermaid: /tmp/elf3_state_machine.mmd

remote_events:
  normal:
    slot: btn_1
    value: 1

transition_profiles:
  soft_switch:
    duration: 0.02
    exit_behavior: hold_last_motor
    enter_behavior: hold_last_motor

speed_profiles:
  normal:
    vx_scale: 1.0

states:
  normal:
    behavior: NormalState
```

### 5.1 initial_state

```yaml
initial_state: zero_torque
```

程序启动后进入的初始状态。必须是 `states:` 里存在的状态名。

### 5.2 graph

```yaml
graph:
  validate: true
  export:
    dot: /tmp/elf3_state_machine.dot
    mermaid: /tmp/elf3_state_machine.mmd
```

字段：

- `validate`：是否启动时检查状态图。
- `export.dot`：导出 Graphviz dot 文件。
- `export.mermaid`：导出 Mermaid 状态图。

自检会报告：

- 转移目标状态不存在。
- transition profile 不存在。
- 某个状态监听了未声明的 remote event。
- 从初始状态不可达的状态。
- 没有任何输出转移的状态。
- 纯 `after` 自动转移形成的循环。

warning 不一定中断，error 会阻止启动。

### 5.3 remote_events

`remote_events` 把 `MotionCommands` 的按钮槽位转成状态机事件。

```yaml
remote_events:
  sin_wave:
    slot: btn_10
    value: 5
```

字段：

- `sin_wave`：事件名。
- `slot`：读取哪个 `MotionCommands` 字段，例如 `btn_1`、`btn_10`。
- `value`：期望值。

触发逻辑：

```text
当前消息 slot == value
并且相比上一次这个 event 看到的值发生变化
  -> 触发 event
```

因此：

- `level` 输出按下后能触发一次，松开归 0，再按可以再次触发。
- `edge` 输出会自动发一帧目标值，然后归 0，很适合状态切换。

### 5.4 transition_profiles

`transition_profiles` 定义可复用的过渡方式。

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

字段：

- `duration`：同时设置退出侧和进入侧时长。
- `exit_duration`：退出旧状态时长。
- `enter_duration`：进入新状态时长。
- `exit_behavior`：旧状态过渡期间执行的行为名。
- `enter_behavior`：新状态过渡期间执行的行为名。
- `data`：过渡行为私有数据。

如果同时写了 `duration` 和 `enter_duration`，`enter_duration` 会覆盖进入侧。总过渡时长会取 `duration`、`exit_duration`、`enter_duration` 的最大值。

当前机器人基类里常用行为：

- `none`：不做特殊处理。
- `hold_last_motor`：保持上一帧电机目标。
- `first_frame_ramp_kp`：目标角度为新状态第一帧，`kp/kd` 按进度渐变。

`first_frame_ramp_kp` 的 `data`：

- `kp_start: current`：从当前 `ctx.kp_last` 开始。
- `kp_start: zero`：从 0 开始。
- `kp_start: target`：从目标 `kp` 开始。
- `kd_start` 同理。

这些字段不是 `state_machine.py` 的硬编码业务字段，而是 `robot_state_base.py` 中 `first_frame_ramp_kp` 行为自己解释的私有数据。

### 5.5 speed_profiles

`speed_profiles` 控制状态下速度输入缩放。

```yaml
speed_profiles:
  normal_run:
    vx_scale: 2.0
    vx_min: -1.0
    vx_max: 2.0
    vy_scale: 0.5
    yaw_scale: 1.0
```

字段：

- `vx_scale`：前后速度缩放。
- `vy_scale`：左右速度缩放。
- `yaw_scale`：转向速度缩放。
- `vx_min`：前后速度下限。
- `vx_max`：前后速度上限。

状态引用方式：

```yaml
states:
  normal_run:
    behavior: NormalRunState
    speed_profile: normal_run
```

### 5.6 states

完整例子：

```yaml
states:
  sin_wave:
    behavior: SinWaveState
    params:
      joint: 22
      amplitude: 0.4
      frequency: 1.0
    speed_profile: slow_demo
    transitions:
      on_event:
        normal:
          to: normal
          transition: soft_switch
        toggle_dance_pause:
          action: toggle_sin_pause
      after:
        - seconds: 3.0
          to: normal
          transition:
            base: first_frame_switch
            enter_duration: 0.2
```

状态字段：

- `behavior`：Python 状态类名。
- `id`：可选状态 id。通常不写，框架自动分配。
- `params`：传给状态类构造函数的参数。
- `speed_profile`：引用 `speed_profiles`。
- `transitions.on_event`：事件触发的转移或 action。
- `transitions.after`：进入状态一段时间后的自动转移或 action。

`on_event` 简写：

```yaml
zero_torque: zero_torque
```

等价于：

```yaml
zero_torque:
  to: zero_torque
  transition: instant
```

`on_event` 完整写法：

```yaml
recover:
  to: recover
  delay: 0.2
  transition:
    base: first_frame_switch
    enter_duration: 1.0
```

字段：

- `to`：目标状态。
- `delay`：事件触发后延迟多少秒开始切换。
- `transition`：过渡 profile 名，或 inline profile。
- `action`：执行 action，不切状态。

`after` 写法：

```yaml
after:
  - seconds: 3.0
    to: normal
    transition: soft_switch
```

字段：

- `seconds`：进入当前状态多少秒后触发。也支持写 `after`。
- `to`：目标状态。
- `transition`：过渡方式。
- `action`：到时间后执行 action。

### 5.7 inline transition 写法

推荐：

```yaml
transition:
  name: sin_wave_slow_entry
  base: first_frame_switch
  enter_duration: 0.1
```

也支持：

```yaml
transition:
  profile: first_frame_switch
  enter_duration: 0.1
```

或：

```yaml
transition:
  extends: first_frame_switch
  enter_duration: 0.1
```

推荐统一用 `base`，可读性最好。

inline transition 字段：

- `name`：可选，只用于日志、状态机信息和状态图显示。不写时会自动生成。
- `base` / `profile` / `extends`：继承哪个预设 profile。
- `duration` / `exit_duration` / `enter_duration`：覆盖时长。
- `exit_behavior` / `enter_behavior`：覆盖行为。
- `data`：覆盖或追加行为私有数据。

## 6. 自定义过渡行为

状态切换时，状态机会调用：

```text
旧状态.on_exit(ctx)
新状态.on_prepare_enter(ctx, from_state, transition)
过渡期间循环：
  旧状态.on_exit_transition(ctx, to_state, exit_progress, transition)
  新状态.on_enter_transition(ctx, from_state, enter_progress, transition)
过渡结束：
  新状态.on_enter(ctx)
```

因为进入侧在退出侧之后调用，所以如果两边都写电机目标，通常进入侧会覆盖退出侧。一般建议：

- 退出侧做保持、收尾、缓存。
- 进入侧决定最终过渡目标。

### 6.1 什么时候改 robot_state_base.py

如果某个过渡行为会被多个状态复用，写到：

```text
src/bxi_example_py_elf3/bxi_example_py_elf3/robot_state_base.py
```

例如当前的 `first_frame_ramp_kp` 就是通用行为。

### 6.2 什么时候只改某个状态类

如果过渡行为只服务一个状态，可以直接在状态类里覆盖：

如果你的状态文件还没有引入状态机类型，先加：

```python
from bxi_example_py_elf3.state_machine import StateBehavior, TransitionProfile
```

```python
def on_enter_transition(
    self,
    ctx: BxiExample,
    from_state: StateBehavior[BxiExample],
    progress: float,
    transition: TransitionProfile,
) -> None:
    if transition.enter_behavior != "sin_wave_blend":
        super().on_enter_transition(ctx, from_state, progress, transition)
        return

    qpos = ctx.joint_nominal_pos.copy()
    qpos[self.joint] += self.amplitude * progress
    kp = ctx.joint_kp * progress
    ctx.set_motor_target(qpos, kp, ctx.joint_kd)
```

然后 YAML：

```yaml
transition_profiles:
  sin_wave_blend:
    enter_duration: 0.3
    enter_behavior: sin_wave_blend
    data:
      start_gain: zero
```

### 6.3 data 字段怎么用

`transition.data` 是给行为的私有配置。

```yaml
transition:
  base: first_frame_switch
  enter_behavior: first_frame_ramp_kp
  data:
    kp_start: zero
    kd_start: target
```

状态代码读取：

```python
kp_start = str(transition.data.get("kp_start", "current"))
```

原则：

- `state_machine.py` 只负责合并、保存和传递 `data`。
- 具体字段由 `robot_state_base.py` 或状态类解释。
- 不要为了某个行为把 `enter_kp_start` 这类专用字段硬编码进 `TransitionProfile`。

## 7. 新增遥控器 driver

如果只是改键位、改组合键、改三档开关阈值，不需要写 driver，只改 YAML。

需要写 driver 的情况：

- 接入 CRSF / SBUS / 自定义串口协议。
- 接入 UDP / TCP 网络遥控器。
- 接入不是 Linux joystick 设备的 USB HID。
- 输入数据不是现有 keyboard / joystick driver 能直接提供的 raw source。

### 7.1 driver 的职责边界

driver 只做三件事：

1. 读取物理设备或协议帧。
2. 把值归一化成稳定 raw source，例如 `crsf.ch1`。
3. 调用 `InputMapper`：

```cpp
mapper_.set_signal("crsf.ch1", value);
```

driver 不应该写业务状态名，不应该知道 `back_flip`、`normal`、`btn_10=1` 这些业务含义。

业务含义放在 YAML：

```text
sources -> controls -> outputs
```

### 7.2 先设计 raw source 名

CRSF 示例：

```text
crsf.ch1
crsf.ch2
crsf.ch3
crsf.ch4
crsf.ch5
crsf.link
```

建议：

- 用协议或设备名作为前缀，例如 `crsf.`、`udp.`、`hid.`。
- 轴值统一归一化到 `[-1, 1]`。
- 按钮统一成 `0.0 / 1.0`。
- 三档开关仍然可以作为连续轴输出，让 `controls.enum` 去解释。

### 7.3 在 YAML 中声明这个 driver 的 source

```yaml
sources:
  crsf:
    type: crsf
    signals:
      crsf.roll: {from: crsf.ch1, timeout_ms: 200, failsafe: 0.0}
      crsf.pitch: {from: crsf.ch2, timeout_ms: 200, failsafe: 0.0}
      crsf.throttle: {from: crsf.ch3, timeout_ms: 200, failsafe: 0.0}
      crsf.yaw: {from: crsf.ch4, timeout_ms: 200, failsafe: 0.0}
      crsf.mode: {from: crsf.ch5, timeout_ms: 200, failsafe: 0.0}
```

然后 controls 可以这样写：

```yaml
controls:
  move.vx:
    type: analog
    source: crsf.pitch
    direction: -1
    curve: stick
    alpha: 0.03

  switch.mode:
    type: enum
    source: crsf.mode
    default: middle
    positions:
      low: [-1.0, -0.35]
      middle: [-0.34, 0.34]
      high: [0.35, 1.0]

  command.sin_wave:
    type: bool
    expr:
      any:
        - [switch.mode=high]
```

输出：

```yaml
outputs:
  edge:
    - output: btn_10=5
      when: [command.sin_wave]
```

### 7.4 如果 driver 需要设备参数

当前通用 `sources.<group>.signals` 可以声明 source，但如果新 driver 需要 `device`、`baudrate` 这类参数，你需要让 C++ config 保存它。

推荐在 `config.hpp` 加一个专用配置：

```cpp
struct CrsfConfig {
    std::string device = "/dev/ttyUSB0";
    int baudrate = 420000;
};

struct RemoteConfig {
    // ...
    CrsfConfig crsf;
};
```

然后在 `config.cpp` 的 `load_sources()` 里处理：

```cpp
if (type == "crsf") {
    config.crsf.device = get_or<std::string>(
        group_node,
        "device",
        config.crsf.device);
    config.crsf.baudrate = get_or<int>(
        group_node,
        "baudrate",
        config.crsf.baudrate);
}
```

YAML：

```yaml
sources:
  crsf:
    type: crsf
    device: /dev/ttyUSB0
    baudrate: 420000
    signals:
      crsf.roll: {from: crsf.ch1, timeout_ms: 200, failsafe: 0.0}
```

### 7.5 推荐的 driver 文件结构

不要把大型新 driver 全塞进 `input_driver.cpp`。

推荐新增：

```text
src/remote_controller/include/remote_controller/crsf_input_driver.hpp
src/remote_controller/src/crsf_input_driver.cpp
```

头文件：

```cpp
#pragma once

#include <memory>
#include <mutex>
#include <string>

#include "remote_controller/input_driver.hpp"

namespace remote_controller {

std::unique_ptr<InputDriver> create_crsf_input_driver(
    InputMapper &mapper,
    std::mutex &mapper_lock,
    DriverOutputHandler output_handler,
    DriverLogHandler log_handler);

}  // namespace remote_controller
```

在 `input_driver.cpp` 的 factory 里接入：

```cpp
#include "remote_controller/crsf_input_driver.hpp"

// ...

if (driver_type == "crsf") {
    return create_crsf_input_driver(
        mapper,
        mapper_lock,
        std::move(output_handler),
        std::move(log_handler));
}
```

在 `CMakeLists.txt` 里把新源文件加入 core library：

```cmake
add_library(${PROJECT_NAME}_core
  src/config.cpp
  src/input_driver.cpp
  src/input_mapper.cpp
  src/motion_commands_adapter.cpp
  src/crsf_input_driver.cpp
)
```

### 7.6 driver 主循环骨架

下面是结构骨架。`CrsfFrame`、`open_device()`、`wait_readable_with_timeout()`、`read_crsf_frame()`、`close_fd()` 需要按真实协议实现。

常用 include：

```cpp
#include <atomic>
#include <mutex>
#include <string>
#include <thread>
#include <utility>
#include <vector>

#include "remote_controller/crsf_input_driver.hpp"
```

示例骨架：

```cpp
class CrsfInputDriver : public InputDriver {
public:
    CrsfInputDriver(
        InputMapper &mapper,
        std::mutex &mapper_lock,
        DriverOutputHandler output_handler,
        DriverLogHandler log_handler)
        : mapper_(mapper),
          mapper_lock_(mapper_lock),
          output_handler_(std::move(output_handler)),
          log_handler_(std::move(log_handler))
    {
    }

    ~CrsfInputDriver() override
    {
        stop();
    }

    std::string name() const override
    {
        return "crsf";
    }

    void start() override
    {
        stop_flag_ = false;
        thread_ = std::thread(&CrsfInputDriver::run, this);
    }

    void stop() override
    {
        stop_flag_ = true;
        close_fd();
        if (thread_.joinable()) {
            thread_.join();
        }
    }

private:
    InputMapper &mapper_;
    std::mutex &mapper_lock_;
    DriverOutputHandler output_handler_;
    DriverLogHandler log_handler_;
    std::atomic<bool> stop_flag_{false};
    std::thread thread_;
    int fd_ = -1;

    void run()
    {
        while (!stop_flag_) {
            if (fd_ < 0) {
                open_device();
                continue;
            }

            if (!wait_readable_with_timeout()) {
                touch_runtime_sources();
                continue;
            }

            CrsfFrame frame;
            if (!read_crsf_frame(frame)) {
                continue;
            }

            std::vector<std::string> outputs;
            {
                const std::lock_guard<std::mutex> guard(mapper_lock_);
                append(outputs, mapper_.set_signal("crsf.ch1", normalize_channel(frame.ch[0])));
                append(outputs, mapper_.set_signal("crsf.ch2", normalize_channel(frame.ch[1])));
                append(outputs, mapper_.set_signal("crsf.ch3", normalize_channel(frame.ch[2])));
                append(outputs, mapper_.set_signal("crsf.ch4", normalize_channel(frame.ch[3])));
                append(outputs, mapper_.set_signal("crsf.ch5", normalize_channel(frame.ch[4])));
                mapper_.touch_runtime_sources_with_prefix("crsf.");
            }
            dispatch(outputs);
        }
    }

    void append(std::vector<std::string> &dst, const std::vector<std::string> &src)
    {
        dst.insert(dst.end(), src.begin(), src.end());
    }

    double normalize_channel(int value) const
    {
        // 按协议把原始通道值映射到 [-1, 1]。
        // 这里要根据真实 CRSF 范围实现。
        return 0.0;
    }

    void touch_runtime_sources()
    {
        const std::lock_guard<std::mutex> guard(mapper_lock_);
        mapper_.touch_runtime_sources_with_prefix("crsf.");
    }

    void dispatch(const std::vector<std::string> &outputs) const
    {
        if (!outputs.empty() && output_handler_) {
            output_handler_(outputs);
        }
    }
};
```

主循环要求：

- 读取必须能定期退出，不能永久阻塞在 `read()`，否则 Ctrl+C 无法停止。
- 推荐用 `select()`、`poll()`、非阻塞 fd 或带超时的读。
- 设备连接正常但值没变化时，也要调用 `touch_runtime_sources_with_prefix("crsf.")`，否则会被误判为 failsafe。
- 设备断开或长时间没有有效帧时，不要 touch，让 `timeout_ms/failsafe` 生效。

如果一个协议帧里包含很多通道，当前 `set_signal()` 会每写一个 raw source 就刷新一次 binding。第一版可以接受；如果组合键对同一帧内多个通道同步性要求很高，可以给 `InputMapper` 增加批量接口，例如 `set_signals(map<string, double>)`，一次写完再刷新。

### 7.7 启动新 driver

命令行：

```bash
ros2 run remote_controller remote_controller --driver crsf --config src/remote_controller/config/xbox_default.yaml
```

launch 文件里：

```python
arguments=["--driver", "crsf", "--config", remote_config, "__log_level:=debug"]
```

## 8. 发布保护：删除高危状态

保护配置位于：

```text
src/bxi_example_py_elf3/config/release_protection.yaml
```

示例：

```yaml
protected_states:
  back_flip:
    behavior:
      - FlipState
      - BackFlipState
    events: [back_flip]
    model_keys: [back_flip]
    files:
      - ../data/back_flip.npz

  forward_flip:
    behavior:
      - FlipState
      - ForwardFlipState
    events: [forward_flip]
    model_keys: [forward_flip]
    files:
      - ../data/forward_flip.npz
```

字段：

- `protected_states.<state>`：受保护状态名。
- `behavior`：要删除的 Python class。可以是字符串，也可以是数组。
- `events`：要删除的状态机事件。
- `model_keys`：要从 launch 模型字典和 demo node 模型初始化里删除的 key。
- `files`：额外要删除的动作数据、模型或其他文件。
- `paths`：可选，用于覆盖状态机配置、状态文件、demo node、launch glob 路径。

脚本会做的事：

- 从 `elf3_state_machine.yaml` 删除受保护状态。
- 删除指向受保护状态的 transitions。
- 删除只服务受保护状态的 `remote_events`。
- 删除 `robot_states.py` 中对应 class。
- 从 launch 的 `npz_file_dict` / `onnx_file_dict` 删除对应 model key。
- 从 `bxi_example_demo.py` 删除 `self.<model_key> = ...` 模型初始化代码块。
- 删除 `files` 声明的文件。
- 删除公开树里的 `release_protection.yaml` 和发布脚本。

保留规则：

- 如果非保护状态还引用某个 event、transition 或 output，脚本不会强删，会输出 warning。
- warning 不会中断脚本。
- `--self-check` 会检查已经确定删除的 token 是否还有残留。

运行：

```bash
python3 tools/sanitize_release.py \
  --manifest src/bxi_example_py_elf3/config/release_protection.yaml \
  --out dist/public_release \
  --self-check
```

更完整的发布脚本字段说明见仓库内：

```text
tools/README.md
```

## 9. 调试和验证

### 9.1 编译

```bash
colcon build --symlink-install --packages-select remote_controller bxi_example_py_elf3
```

### 9.2 单独看遥控器输出

手柄：

```bash
ros2 launch remote_controller remote_controller.launch.py
```

键盘：

```bash
ros2 launch remote_controller remote_controller_keyboard.launch.py
```

观察：

```bash
ros2 topic echo /motion_commands
```

### 9.3 看状态机

```bash
ros2 topic echo /simulation/state_machine_info
```

里面会包含：

- 当前状态名和 id。
- 是否正在 transition。
- transition 的 from / to / progress。
- pending transition。
- 本周期收到的 events。
- 当前速度命令。
- 状态图快照。

### 9.4 看状态图

默认配置会导出：

```text
/tmp/elf3_state_machine.dot
/tmp/elf3_state_machine.mmd
```

Mermaid 文件可以直接贴到支持 Mermaid 的 Markdown 查看器里。

### 9.5 常见问题

按键没反应：

- 检查 `sources.*.signals` 是否声明了 source。
- 检查 `controls` 是否引用了这个 source。
- 检查 `outputs.edge` / `outputs.level` 的 `when` 是否引用 control 名。
- 检查 `remote_events` 的 `slot/value` 是否和 output 一致。
- 检查当前状态的 `transitions.on_event` 是否监听这个 event。

状态类找不到：

- 确认类继承 `RobotControlState`。
- 确认类所在文件已经被 `robot_states.py` 导入。
- 确认 YAML 里的 `behavior` 和类名完全一致。

切状态时机器人突然软掉：

- 检查 transition 是否使用了合适的 `enter_behavior`。
- 如果用 `first_frame_ramp_kp`，确认目标状态实现了 `get_first_frame()`。
- 检查 `transition.data.kp_start` / `kd_start` 是否符合预期。

`publish_on_change: true` 下看不到连续消息：

- 这是预期行为。
- 临时调试可以改成 `publish_on_change: false`。
- 如果机器人因为输入不变而停下，问题通常在接收端逻辑或 failsafe 心跳，不应该靠持续刷相同消息解决。

摇杆不动一段时间触发 failsafe：

- driver 应该在设备仍然连接时调用 `touch_runtime_sources_with_prefix()`。
- 只有设备断联或长期没有有效帧时才应该让 `timeout_ms` 触发。

Ctrl+C 不能退出遥控器节点：

- 新 driver 不能永久阻塞在 `read()`。
- 使用 `select()` / `poll()` / 非阻塞 fd，并定期检查 `stop_flag_`。

多个输出写同一个 `btn_N`：

- 检查 `outputs.conflict_policy`。
- `first_wins` 适合默认配置。
- `error` 适合调试配置冲突。

## 10. 新增功能 checklist

新增状态：

```text
1. 写 RobotControlState 子类。
2. 确认类被 robot_states.py 导入。
3. 在 elf3_state_machine.yaml 的 states 注册状态。
4. 给可进入它的状态添加 transitions.on_event。
5. 在 remote_events 声明 event -> btn_N/value。
6. 在 xbox_default.yaml 添加 source/control/output。
7. 编译并观察 /motion_commands 和 /state_machine_info。
```

新增按键：

```text
1. sources 里声明物理输入产生的业务 source。
2. controls 里把 source 变成 bool/analog/enum。
3. outputs.edge 或 outputs.level 写入 btn_N/value 或 system.*。
4. 如果是状态切换，在 elf3_state_machine.yaml 的 remote_events 和 transitions 里接上。
```

新增遥控器 driver：

```text
1. 设计 raw source 命名，例如 crsf.ch1。
2. 在 YAML sources 里声明 semantic source -> raw source。
3. 在 controls/outputs 里复用现有业务控制逻辑。
4. 新增 driver 文件，实现 InputDriver。
5. driver 读取协议帧后调用 mapper_.set_signal()。
6. 连接正常但输入没变时调用 touch_runtime_sources_with_prefix()。
7. 在 create_input_driver() 注册 --driver 名。
8. 在 CMakeLists.txt 加入新源文件。
9. 编译并用 ros2 topic echo 验证。
```

新增保护状态：

```text
1. 在 release_protection.yaml 添加 protected_states.<state>。
2. 写 behavior / events / model_keys / files。
3. 运行 tools/sanitize_release.py --self-check。
4. 确认 dist/public_release 中没有受保护状态残留。
```
