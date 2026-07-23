# 手把手 5：使用双状态运行混合过渡

`running_blend` 在过渡期间分别采样源状态和目标状态的运行帧，再混合两侧 `qpos/kp/kd`。

它适合步态切到动作、动作平滑返回步态，以及两个模型状态之间切换。

## 1. 状态能力

参与动态采样的状态实现 `RunningFrameProvider`：

```python
class SinWaveState(RobotControlState, EntryFrameProvider, RunningFrameProvider):
    def get_entry_frame(self, ctx: BxiExample) -> MotorFrame:
        return self._motor_frame(
            ctx.joint_nominal_pos,
            ctx.joint_kp,
            ctx.joint_kd,
        )

    def sample_running_frame(
        self,
        ctx: BxiExample,
        dt: float,
        *,
        advance: bool,
    ) -> MotorFrame | None:
        next_elapsed = self.elapsed + dt if advance else self.elapsed
        qpos = self._calculate_qpos(ctx, next_elapsed)
        if advance:
            self.elapsed = next_elapsed
        return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)

    def on_update(self, ctx: BxiExample, dt: float) -> None:
        self._apply_frame(
            ctx,
            self.sample_running_frame(ctx, dt, advance=True),
        )
```

目标状态还必须实现 `EntryFrameProvider`，用于启动时得到稳定目标，以及目标采样暂时返回 `None` 时的后备帧。

## 2. profile

```yaml
transition_profiles:
  dual_running_blend:
    type: running_blend
    duration: 0.3
    curve: smoothstep
    sample_from: true
    sample_to: true
    advance_from: false
    advance_to: false
```

- `sample_from`：动态采样源状态。
- `sample_to`：动态采样目标状态。
- `advance_from/to`：采样是否推进对应状态内部时间。
- `curve`：`linear`、`smoothstep` 或 `smootherstep`。

默认建议两侧 `advance=false`，让过渡只是观察当前输出。确实希望动作在过渡期间播放时，再明确开启对应 advance。

## 3. 使用

```yaml
applause_event:
  to: applause
  transition: dual_running_blend
```

返回时覆盖时长：

```yaml
normal_event:
  to: normal
  transition:
    profile: dual_running_blend
    duration: 1.0
```

代码主动请求：

```python
ctx.request_state(
    "normal",
    trigger="motion_finished",
    transition={
        "profile": "dual_running_blend",
        "duration": 0.5,
        "sample_from": False,
    },
)
```

## 4. 混合规则

每周期：

```text
from_frame = 源状态运行帧，或过渡开始前最后电机帧
to_frame   = 目标状态运行帧，或目标进入帧
alpha      = curve(progress)
output     = from + (to - from) * alpha
```

`qpos`、`kp`、`kd` 三组数组分别混合。

## 5. 生命周期

目标状态先执行 `on_prepare()`，随后 Session 才获取进入帧和 provider。过渡期间源状态仍是 current，但其普通 `on_update()` 不会运行；动态帧由插件直接请求。

完成顺序：

```text
source.on_exit()
current = target
target.on_enter()
```

如果活动过渡被安全 event 中断，则调用 `target.on_prepare_cancel()`，不会调用目标状态 `on_enter()`。

## 6. 常见问题

启动时报能力错误：

- 开启 `sample_from` 时源状态必须实现 `RunningFrameProvider`。
- 开启 `sample_to` 时目标状态必须实现 `RunningFrameProvider`。
- 目标状态始终必须实现 `EntryFrameProvider`。

动作进度跳太快：

- 检查 `advance_from` / `advance_to`。
- 确认 `advance=False` 时状态没有修改 timestep、history 或 elapsed。

过渡中出现突跳：

- 检查两侧 `MotorFrame` shape。
- 检查进入帧是否与目标状态真正启动后的输出一致。
- 检查目标 `on_enter()` 是否把输出重置到另一帧。

采样返回 `None`：

- 源侧自动使用开始前最后电机帧。
- 目标侧自动使用 `get_entry_frame()`。

## 7. 检查清单

1. 两侧按配置实现运行帧能力。
2. 目标实现进入帧能力。
3. `advance` 语义严格遵守。
4. 采样函数不直接写电机。
5. 安全 event 能中断活动过渡。
