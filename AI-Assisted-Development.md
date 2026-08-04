# 使用项目内置 Skill 进行 AI 辅助开发

项目源码内置了 `elf3-feature-development` Skill，用于约束 AI 按当前 ELF3
框架的真实 API、Mod 组织方式和工程规则开发功能：

```text
.agents/skills/elf3-feature-development/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── feature-planning.md
    ├── manifest-and-layout.md
    ├── state-and-lifecycle.md
    ├── models-resources-and-nodes.md
    ├── joints-transitions-and-inputs.md
    └── validation-and-release.md
```

它适用于新增、迁移、扩展、调试或审查以下内容：

- 机器人功能、状态、动作和控制模式；
- `mod.yaml`、event、route、action、speed profile 和 App manifest；
- `RobotControlState` 及 Pose、Procedural、Policy、MotionReplay 状态；
- 模型、Resource、Mod 子节点、ROS 话题和第三方运行依赖；
- 29/31/N 关节适配、MIT 五字段命令、命令合成和 Transition；
- 手柄按键规划、仿真验证、真机安全检查和 Mod 发布。

## 怎样使用

在项目仓库根目录启动支持项目级 Skill 的 AI 编程工具，然后直接描述需求即可。为了明确
要求使用本项目规则，也可以在请求中点名：

```text
使用项目内置的 elf3-feature-development Skill，
新增一个订阅 /cmd_vel 的导航控制状态，并规划手柄进入、退出和模式切换。
```

支持 `$SkillName` 语法的工具也可以写成：

```text
$elf3-feature-development 为 ELF3 增加一个可独立移植的视觉跟随功能。
```

能够扫描 `.agents/skills` 的 AI 会从
`.agents/skills/elf3-feature-development/SKILL.md` 发现该 Skill，并根据任务继续读取
`references` 中对应的资料。若使用的 AI 工具不支持 Skill 自动发现，应明确要求它：

1. 完整阅读 `.agents/skills/elf3-feature-development/SKILL.md`；
2. 按其中的任务路由阅读所需 reference；
3. 再开始规划或修改代码。

不要只复制一小段 Skill 到提示词里。主文件和 references 共同构成完整开发约束，并且会
随项目代码更新。

## Skill 会怎样组织功能

Skill 把“实现一个功能”作为目标，Mod 是默认的部署和移植边界，但不是为了创建 Mod 而
创建 Mod。AI 会先判断能否用一个额外 Mod 收齐状态、事件、路由、App 展示、依赖、节点
和资产；只有平台接入、全局 Input Driver、框架公共能力或已有功能缺陷才优先修改中央
代码。

典型规划链如下：

```text
用户功能
  -> 单 Mod 边界与依赖
  -> 物理按键组合
  -> btn_* 槽位和值
  -> event
  -> route 或 action
  -> RobotControlState 行为
  -> App manifest
  -> 仿真和真机分层验证
```

项目的 Xbox 默认配置已经预留 LB/RB/LT/RT 的全部状态与 A/B/X/Y 组合。开发新功能时，
AI 应先扫描启用 Mod 的 event 占用并复用预设 `btn_*` 值，不应每次重新修改遥控器配置。
App 的 state 图标和 action 图标应从
[Google Fonts Icons](https://fonts.google.com/icons) 选择准确的 Material Symbols 名称。

## API 查询顺序

Skill 要求 AI 不凭名称猜 API，按以下顺序查证：

1. 当前工作树的 `framework/mod_api` 公共导出和实现；
2. `src/bxi_example_py_elf3/mods` 中最接近需求的生产代码，以及仓库测试和加载校验；
3. 与当前代码仓库匹配的 Wiki 仓库；
4. Runtime 内部实现，仅用于理解行为或定位框架缺陷；
5. 对 ROS 2、消息包和厂商 SDK，查询项目实际版本对应的官方资料。

若源码、生产 Mod、测试和 Wiki 不一致，以当前检出的框架代码及实际加载行为为准，并应
明确指出文档漂移。客户 Mod 只依赖
`bxi_example_py_elf3.framework.mod_api`；策略实现还可以依赖公开的
`framework.inference`，不能导入 `framework.runtime` 内部接口。

## 推荐的提问方式

一个可执行的请求最好包含目标和约束，不需要提前替 AI 选择内部 API：

```text
使用 elf3-feature-development Skill，为机器人增加巡检功能。
它订阅 /inspection/target，在 normal 状态下通过一个未占用的预设组合键进入，
B 键切回手动控制；功能、节点和依赖尽量放在一个可移植 Mod 中。
先规划交互、故障退回和 App 展示，再实现并在仿真中验证。
```

也可以让 AI 先做只读审查：

```text
使用 elf3-feature-development Skill 审查 com.example.inspection，
优先报告危险电机输出、关节布局错误、线程竞态和部署依赖遗漏，不要修改文件。
```

## 人工验收仍然必要

Skill 能减少 API 猜测、功能散落和部署遗漏，但 AI 生成代码仍必须经过人工审查。至少
确认：

- event 的 `slot/value` 没有与启用 Mod 冲突；
- 状态对所有目标关节给出了正确的 MIT 五字段；
- callback 与控制线程之间没有不受保护的共享写入；
- 断流、模型失败、动作结束和取消都有明确去向；
- 构建、配置加载和所有进入/退出路径已在仿真验证；
- 真机测试时急停可达，先使用吊架、低增益和清空场地。

进一步阅读：

- [用 Mod API 4.0 开发第一个动作](Hands-On-Custom-State)
- [Mod 状态开发进阶指南](Mod-State-Development-Guide)
- [绑定按键并接入 Mod 路由](Hands-On-Controller-Binding)
- [Mod 公共 API](Mod-Public-API)
- [调试、验证与常见问题](Debugging)
