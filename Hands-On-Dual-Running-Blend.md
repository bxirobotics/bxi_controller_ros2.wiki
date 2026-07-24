# 手把手 5：使用双状态运行混合

Transition 描述从状态机收到切换请求到目标状态正式进入之间，电机帧应该怎样生成。如果两边都是持续运行的模型，直接切换可能让 `qpos/kp/kd` 突变；只向一个固定进入姿态缓慢靠近，又会丢失两边的动态输出。

`running_blend` 正是为这种情况准备的：它在过渡期间采样源状态和目标状态的运行帧，再混合两侧 `qpos/kp/kd`。

## 状态能力

```python
class SinWaveState(RobotControlState, EntryFrameProvider, RunningFrameProvider):
    def get_entry_frame(self, ctx):
        return self._motor_frame(
            ctx.joint_nominal_pos, ctx.joint_kp, ctx.joint_kd
        )

    def sample_running_frame(self, ctx, dt, *, advance):
        next_elapsed = self.elapsed + dt if advance else self.elapsed
        qpos = self._calculate_qpos(ctx, next_elapsed)
        if advance:
            self.elapsed = next_elapsed
        return self._motor_frame(qpos, ctx.joint_kp, ctx.joint_kd)

    def on_update(self, ctx, dt):
        self._apply_frame(
            ctx, self.sample_running_frame(ctx, dt, advance=True)
        )
```

`advance=False` 时不得推进状态内部时间。

## 系统 profile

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

此共享 profile 位于系统 `elf3_state_machine.yaml`。

## Mod route

```yaml
routes:
  - from: com.bxi.basic_actions/normal
    event: activate
    to: sin_wave
    transition: dual_running_blend

  - from: sin_wave
    event: com.bxi.basic_actions/normal
    to: com.bxi.basic_actions/normal
    transition:
      profile: dual_running_blend
      duration: 1.0
```

代码主动返回：

```python
ctx.request_state(
    "com.bxi.basic_actions/normal",
    trigger="motion_finished",
    transition={
        "profile": "dual_running_blend",
        "duration": 0.5,
        "sample_from": False,
    },
)
```

## 混合和生命周期

```text
from_frame = 源运行帧，或过渡开始前最后电机帧
to_frame   = 目标运行帧，或目标进入帧
alpha      = curve(progress)
output     = from + (to - from) * alpha
```

目标先执行 `on_prepare()`，Session 再取进入帧。过渡完成才调用源 `on_exit()` 和目标 `on_enter()`；被中断时调用目标 `on_prepare_cancel()`。

## 常见问题

- 开启 `sample_from` 时源必须实现 `RunningFrameProvider`。
- 开启 `sample_to` 时目标必须实现 `RunningFrameProvider`。
- 目标始终需要 `EntryFrameProvider`。
- 动作进度跳快时检查 `advance_from/to`。
- 突跳时检查进入帧和目标进入后的首帧是否一致。
