# Mod 热重载

热重载会原子重建完整 `ModRuntime`，包括清单贡献、动态模块、状态对象、资源管理器、事件适配器和状态机。

## 启用

节点参数是 `/hot_reload`，默认 `false`。当前示例 launch 在参数表中明确写了 `False`；开发时将该项改成 `True`，或者直接运行节点并传参：

```bash
ros2 run bxi_example_py_elf3 bxi_example_py_elf3_demo \
  --ros-args -p /topic_prefix:=simulation/ -p /hot_reload:=true
```

代码每 1 秒比较一次文件集合和纳秒 mtime。

## 监控范围

- `/state_machine_config` 指向的系统 YAML。
- 安装包内置 `mods/` 根目录及所有文件。
- 系统 YAML `mod_paths` 中存在的所有根目录及文件。

因此新增/删除 Mod，修改清单、状态代码、插件或资产都会触发。遥控器 YAML 由 `remote_controller` 管理，不属于这个热重载器。

设置了 `enable: false` 的 Mod 也保留在监控范围内。修改为 `enable: true` 后会触发完整重建并加载该 Mod；反向修改则会在重建成功后卸载其状态、资源和动态模块。如果当前状态属于刚被禁用的 Mod，状态机会回退到系统配置的 `initial_state`。

## 原子重载过程

```text
检测文件变化（正在过渡则等待）
  -> 重新读取系统 YAML
  -> 发现、排序并加载所有 Mod
  -> 合成配置并完整校验
  -> 构建并绑定新状态
  -> 当前完整状态名仍存在时继续使用它
  -> 继承 RemoteEventAdapter 上次输入值
  -> 成功后解绑旧状态并关闭旧运行时
```

当前状态在新配置不存在时回退到系统 YAML 的 `initial_state`。

## 失败回滚

任何阶段失败都会解绑已创建的新状态、关闭新资源、移除新动态模块、恢复过渡插件和 Python exports，并继续使用旧状态机。日志输出 `Mod hot reload failed`。

旧运行时在新运行时完全可用前不会被关闭。

## 状态和资源契约

- `on_bind()` 创建的资源必须由 `on_unbind()` 释放。
- 资源对象持有外部句柄时应实现 `close()`。
- 插件加载函数不应启动后台线程或执行模型推理。
- `on_prepare()` 可以预热；切换取消时用 `on_prepare_cancel()` 回滚。
- 状态私有播放进度不会跨热重载保留。

## 日志

成功加载会报告 Mod、状态和事件数量，并逐个打印 Mod id、版本、根目录及依赖。成功重载使用 `hot reloaded` 前缀并打印保留的状态名。

## 开发建议

- 使用 `--symlink-install`。
- 大模型替换使用原子 rename，避免读到半写文件。
- 真机不要在高风险动作中修改 Mod。
- 核心 `utils/` 和内置 `transitions/` 不在 Mod 监控范围，修改后重启节点。
