# 热重载

热重载用于在 demo 节点运行时更新状态机、状态代码和模型资源，减少频繁重启仿真或真机进程的成本。

实现代码在 `src/bxi_example_py_elf3/bxi_example_py_elf3/utils/hot_reload.py`。`bxi_example_demo.py` 里只保留 `/hot_reload` 参数、`load_models()` 声明和控制循环里的调用点。

## 1. 启用方式

热重载由 `BxiExample` 的 ROS 参数控制：

```python
{"/hot_reload": True}
```

仿真 launch 默认开启：

```text
src/bxi_example_py_elf3/launch/example_demo.launch.py
```

```python
{"/hot_reload": True}
```

硬件 launch 支持热重载，但默认关闭：

```text
src/bxi_example_py_elf3/launch/example_demo_hw.launch.py
```

```python
{"/hot_reload": False}
```

真机上可以临时改成 `True`，但必须慎重。热重载会替换运行时状态或模型对象，虽然模型加载已放到后台线程，但最终提交仍然发生在控制循环中；真机调试前应先在仿真里验证。

## 2. 支持热重载的内容

下面列的是源码位置。热重载实际监控的是当前进程正在执行的文件；如果没有使用 `--symlink-install`，通常是 `install/` 目录里的拷贝。

支持：

- `src/bxi_example_py_elf3/bxi_example_py_elf3/bxi_example_demo.py`
- `src/bxi_example_py_elf3/bxi_example_py_elf3/robot_states.py`
- `src/bxi_example_py_elf3/config/elf3_state_machine.yaml`
- 当前 `load_models()` 中声明的 `.onnx` / `.npz` 模型文件
- `src/remote_controller/config/xbox_default.yaml`

### 模型路径和模型文件

模型在 `bxi_example_demo.py` 的 `load_models()` 中声明：

```python
self.withoutarm: HumanoidGaitPolicyLiteIsaaclab = HumanoidGaitPolicyLiteIsaaclab(
    model_file("isaaclab_model/withoutarm.onnx")
)
```

运行时把它改成：

```python
self.withoutarm: HumanoidGaitPolicyLiteIsaaclab = HumanoidGaitPolicyLiteIsaaclab(
    model_file("isaaclab_model/new_withoutarm.onnx")
)
```

保存后，热重载会重新读取 demo 文件，并用新代码里的 `load_models()` 加载模型。

如果只是覆盖当前正在使用的 `.onnx` / `.npz` 文件，也会触发模型热重载。

模型加载在后台线程中完成；控制循环只在后台加载成功后快速替换 `self.normal`、`self.withoutarm` 这类模型属性，以降低 actuator 发布延迟。

### 状态代码

修改 `robot_states.py` 后，会重新加载状态类，并按当前状态机配置重建 `RobotStateMachine`。

如果当前状态名在新配置中仍然存在，热重载会尽量保持当前状态；如果当前状态已经不存在，会退回新配置的 `initial_state`。

### 状态机 YAML

修改 `elf3_state_machine.yaml` 后，会重新读取：

- `states`
- `remote_events`
- `transition_profiles`
- `default_transition`
- `speed_profiles`
- `initial_state`

状态机结构热重载是同步提交的。它通常比模型加载轻，但真机上仍然建议只在安全姿态、低风险状态下使用。

### 遥控器 YAML

`remote_controller` 会监控启动参数 `--config` 指向的 YAML 文件。默认 launch 使用：

```text
src/remote_controller/config/xbox_default.yaml
```

修改后重新 build，运行中的 `remote_controller` 会重新加载：

- `sources`
- `curves`
- `controls`
- `outputs`
- `system`
- `system_mutexes`
- `system_reset_motion_after`

解析失败时保留旧配置继续运行，并打印 `remote config hot reload failed`。

热重载会保留当前已经收到的输入信号值，避免替换配置时把摇杆状态全部清零。注意：如果只修改 joystick 的 `device` 路径，已经打开的设备不会自动重开，需要重启 `remote_controller`。

## 3. 不支持热重载的内容

不支持或不建议依赖热重载：

- launch 文件本身的改动，例如 `/topic_prefix`、`/state_machine_config`、`/hot_reload`
- ROS msg / srv 接口定义
- `setup.py`、package 安装规则
- `bxi_example_py_elf3/inference/` 下推理类实现代码
- 新增文件后没有通过当前运行环境可见的路径

改 launch 参数、接口定义或安装规则后，重启 launch；必要时重新 `colcon build`。

## 4. 编译方式

**热重载调试时不要使用 `--symlink-install` 编译程序。**

原因是 `--symlink-install` 会让运行进程直接看到 `src/` 下的文件变化。编辑器如果开启自动保存，代码还没改完整时就可能反复触发热重载，导致频繁加载模型、重建状态机或打印错误日志。

推荐用普通 build：

```bash
colcon build --packages-select bxi_example_py_elf3 remote_controller
```

这样运行进程监控的是 `install/` 目录里的拷贝。修改 `src/` 下代码时不会立刻触发热重载；等确认修改完成后再执行 `colcon build`，安装目录文件更新，运行中的 demo 节点或 `remote_controller` 再触发一次热重载。

推荐流程：

1. 修改 `src/` 下的 Python / YAML / 模型文件。
2. 确认编辑器保存完成。
3. 执行对应 package 的 `colcon build --packages-select ...`。
4. 观察 demo 节点日志中的热重载结果。

## 5. 真机使用建议

真机支持热重载，但默认关闭，原因是：

- 模型或状态代码错误会直接影响电机目标输出。
- 状态机结构变化可能改变当前可触发事件和过渡路径。
- 即使模型加载在后台线程中，最终替换模型对象仍发生在运行中的控制节点里。

建议流程：

1. 先在仿真 launch 中验证热重载后的行为。
2. 真机只在必要时临时开启 `/hot_reload`。
3. 开启前确认机器人处于稳定、低风险状态。
4. 避免在翻转、恢复、摔倒保护、复杂过渡过程中修改代码或模型。
5. 准备好急停或零力矩切换手段。

## 6. 日志

热重载成功时会看到类似日志：

```text
hot reloaded models
hot reloaded demo code and models
hot reloaded state machine at state 'normal'
remote config hot reloaded: ...
```

失败时会保留旧对象继续运行，并打印：

```text
hot reload models failed: ...
hot reload failed: ...
remote config hot reload failed: ...
```

看到失败日志后先修复 Python/YAML/模型路径错误，再保存文件触发下一次热重载。
