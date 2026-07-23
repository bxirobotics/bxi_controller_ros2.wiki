# BXI Mod 开发文档

本 Wiki 对应当前 `dev` 分支的 Mod 架构，面向状态开发、模型接入、控制器配置和框架扩展。

> **第一次接触本项目？** 从 [创建第一个自定义状态 Mod](Hands-On-Custom-State) 开始。完成后，你会得到一个能够加载、校验和进入的两文件 Mod。

> **命令约定：** 本 Wiki 的源码开发命令默认从仓库根目录执行，并使用 `./tools/bxi-mod`。只有完成 `colcon build` 且执行 `source install/setup.bash` 后，才可以使用裸命令 `bxi-mod`。

## 新用户阅读路径

只按下面三步阅读，不需要先通读全部架构文档。

| 顺序 | 阅读内容 | 完成后能够 |
| --- | --- | --- |
| 1 | [创建第一个自定义状态 Mod](Hands-On-Custom-State) | 用 `mod.yaml + state.py` 新增一个动作 |
| 2 | [Mod 状态开发进阶指南](Mod-State-Development-Guide) | 判断应该使用 Pose、轨迹、模型还是完整状态 API |
| 3 | [绑定按键并接入路由](Hands-On-Controller-Binding) | 从键盘、手柄或 CRSF 触发自己的状态 |

如果加载或切换失败，直接进入 [调试、验证与常见问题](Debugging)。

## 按开发目标查找

| 我想完成的工作 | 直接阅读 |
| --- | --- |
| 新增固定姿态或公式轨迹 | [自定义状态参考](Custom-State) |
| 接入 ONNX、NPZ 或动作回放 | [模型动作教程](Hands-On-Model-State) |
| 管理模型资产和惰性资源 | [模型、资源与 launch](Model-And-Launch) |
| 修改按键、组合键或摇杆映射 | [遥控器 YAML 配置](Remote-Config) |
| 新增状态之间的切换方式 | [自定义过渡教程](Hands-On-Custom-Transition) |
| 配置双状态实时混合 | [双状态运行混合](Hands-On-Dual-Running-Blend) |
| 接入 UDP、串口或新输入协议 | [自定义输入 Driver 教程](Hands-On-Custom-Input-Driver) |
| 把仿真模型部署到真机 | [Sim2Real 教程](Hands-On-Sim2Real) |
| 组织多个 Mod、热重载和发布 | [工程化组合示例](Hands-On-High-Ceiling) |

所有专题教程集中在 [专题教程索引](Hands-On-Series)。

## 查配置和 API

| 参考手册 | 适合查询的问题 |
| --- | --- |
| [Mod 系统](Mod-System) | Mod 目录、依赖、命名空间、factory、Resource |
| [YAML 字段参考](YAML-Reference) | 某个 YAML 字段允许写什么 |
| [状态机基础配置](State-Machine-Config) | `initial_state`、`mod_paths` 和共享 transition profile |
| [自定义状态](Custom-State) | 生命周期、参数、MotorFrame 和状态能力 |
| [自定义过渡](Custom-Transition) | Transition API、配置读取和能力校验 |
| [自定义输入 Driver](Custom-Input-Driver) | InputDriver 接口、注册和断连契约 |

## 理解框架

- 想先知道各组件如何连接：阅读 [架构总览](Architecture)。
- 需要调试加载、每帧执行或热重载：阅读 [框架底层运行原理](Framework-Internals)。
- 从旧提交 `0f90a49` 升级：阅读 [版本迁移指南](Migration-From-0f90a49)。

## 四条开发原则

1. 简单状态从 `mod.yaml + state.py` 开始，需要资源或注册扩展时再增加 `plugin.py`。
2. Mod ID、状态名和 routes 是稳定契约；升级实现不要求修改这些名称。
3. 模型通过 `ResourceHandle` 惰性加载，按钮业务通过 YAML 映射，不挂到全局节点属性。
4. 新输入 Driver 只产生 raw signal，不直接引用状态名。
