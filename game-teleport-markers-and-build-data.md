# 传送标记、人物模型档位与分阶段建筑数据

## 实施状态（第一切片）

- 人物档位与营地摆放已落地：主角默认 2.7k；27k 原版与 1k（1,002 三角形）对比角色在营地内。
- 标记与传送已落地：`mark`/`teleport` 命令、标记随快照持久化、出场/入场光圈与圆筒光幕动画、目标 chunk 未加载时流式加载等待。
- 分阶段建筑输入 schema 已在 `BuildingPlacement` 与建造编辑器方案中落地：墙/房屋方案导出并持久化进场景快照、启动恢复；填充进度暂未驱动部分几何、装饰仍是占位。
- 上帝模式从上方空投仅记录，尚未实现。

## 人物模型档位

- 默认可玩角色用 2.7k 模型（`stylized-mannequin-rigged-light.glb`，2,674 三角形）。
- 27k 原版（`stylized-mannequin-rigged.glb`，26,756 三角形）保留，作为原本对比角色。
- 新增 1k 档（`stylized-mannequin-rigged-1k.glb`，约 1,000 三角形）作为第三个对比角色。
- 人物放回营地：2.7k 主角在出生点，27k 与 1k 在营地内附近；外圈动物不变。

## 位置标记与传送

- 个人标记是场景本地用户数据：`mark [name]`、`mark list`、`mark remove <id>`、`teleport <id|name>`（别名 `tp`），标记写入场景快照。
- 可建造的传送阵是另一套机制：作为所有用户可见的特殊建筑；和个人标记互不相干，是否启用取决于玩法；上帝模式下没有限制。已实现为 `BuildingPlacement` 的特殊 kind `teleport_array`（带名称、底座+立柱几何），存在共享世界建筑列表 `SceneSnapshot.buildings`；命令 `array add [name]`、`array list`、`array remove <id>`、`array teleport <id|name>`。
- 出场动画用角色原本的光圈（颜色、半径一致）：脚下光圈 → 复制光圈上移的同时直接从原光圈拉出无顶无底的半透明光幕（光幕侧面是同半径、同光圈颜色的无光照面，底边在角色站立面上：站地面时贴地形，站树上/建筑顶时是脚底高度的平环，不会从地面拉到树上；不画竖棱，无厚壁不另套层）→ 若目标地图块未加载，圆筒停在原地等待，透明度和亮度按呼吸节奏渐变 → 地形就绪后先快速收细成一条 1 像素屏幕竖线，细线再从两头向中间收缩成一点并消失（入场反向）。圆筒上升/下降各 0.3s，其它运动各 0.1s，每阶段末尾停顿 0.1s。收细成线、线收成点过程中加色发光光晕递增，停顿阶段保留发光线/亮点，入场反向递减。
- 入场动画反向：细竖线 → 圆筒张开 → 光圈从头顶降到脚下、圆筒随之缩短 → 脚下光圈消失。
- 旁观模式下的传送技能：默认键位 T，开启后鼠标下出现贴地光标（圆圈，中心一条垂直短线，武装期间不显示默认箭头指针），左键点击传送到该点，再按 T/Esc/右键取消；调用与标记传送相同的分阶段传送流程。光标投影对站立面做射线拾取（地形 + 树冠平台/草顶/建筑顶面），点树冠可传送到树上；高处命中的光标平画在平台高度。
- 目标 chunk 未加载时先通过流式 focus 加载目标 chunk 与邻域，Loading/Collapse 期间内容层也围绕目标点流式加载；Loading 还要等高处目标（树冠平台、建筑顶）的站立支撑加载（3 秒超时后落到实际支撑面）；传送动画本身就是读条过程，不另加 UI 进度条。位移走流命令 `Command::Teleport`，由移动算子设置位置与脚底高度。
- 传送时被传送者静止（输入捕获 + 速度/位置锁定）；光幕侧面不可攻击，水平攻击被挡，从上方开口向下仍可命中（`TeleportState::attack_blocked_from`）。
- 启动/场景加载没有传送动画；上帝模式使用从上方空投：上帝模式的标记/传送阵传送跳过光圈动画，等待地形后把角色放到目标上方 18m 下落；`airdrop <x> <z>` 仅上帝模式，直接坐标空投。

## 大地图性能

- 2km 地图约 16k chunk：地形候选只在 focus 邻域扫描；高度图脏碰撞体只重建可见 chunk 且丢弃高度图脏标记（流式地形自带碰撞体）。
- 植被按 chunk 确定性散布、跨帧渐进生成；`TreeCollisions` 用稳定 cell 索引的 `BTreeMap`，草丛平台按 chunk 维护。
- 实测 debug 版世界场景从约 4–5fps 提升到约 24fps 稳态（arena 约 30fps）。

## 分阶段建筑用户数据

- 保存每阶段用户输入，不保存最终节点数据。
- `StagedBuildingInputs`：kind、stage、墙的 curve（点+手柄）与 closed、thickness、height、房屋的 foundations（形状/中心/半尺寸/旋转/隔断）、decorations（占位空列表）、fill_progress。
- 墙：阶段一曲线（控制点位置与切线手柄，位置/角度/长短都在曲线信息里，是否闭合）；阶段二厚度高度；阶段三装饰（暂无）；阶段四进度（Filled 为 1.0，之前阶段 0.0）。
- 房屋：foundations 轮廓 + 高度 + 阶段，同样导出/恢复。
- 建造编辑器方案（BuildState）通过 `staged_data`/`restore_staged` 存取，随快照保存在 `staged_plans`，启动时恢复到 BuildState，由现有 build 系统重建网格和碰撞体。

2027-01-02 裁决（ludifex ADR-0038）：传送成为普通战斗技能，不再只是上帝模式特权——旁观地面光标技能限制距离（可视区域）与时间；解锁视角时可切视角设传送点（更慢、按距离耗魔法）；传送阵作为建造物保留建造成本/激活等限制；上帝模式的标记/传送阵仅保留为编辑器工具。2027-01-03 裁决（ludifex ADR-0041）修订：定点模式不受视野限制，每次到达点自动记录进历史并可单字母命名保存（后续加快速操作专用 UI）；传送阵也属定点模式，不消耗自己的空间势能；上帝模式只取消空间势能限制，没有其他特殊传送规则。信标模式（飞雷神）停用：战斗传送靠模式节奏——动作未结束时切旁观施放无前摇，到达切代入取消后摇立刻可攻击（快到极致可远距离斩击），瞬移需要空间势能。

## 想法：静止积攒空间势能（2027-01-02）

静止不动积攒「空间势能」，可用于传送；具体数值对玩家隐藏。上帝模式取消限制（无限，编辑器特权不设消耗）；传送阵属于定点模式，不消耗自己的空间势能。势能是静止的回报，让原地等待成为战术动作而不是消极状态。传送不属于法术和武技的范围，空间势能是自己的独立体系。

## 传送的流处理（ADR-0041，设计未实现）

- 不分两个流事件：一条施放命令带两个时间参数 `Command::TeleportCast { target, grounded, windup_ticks, recovery_ticks }`（tick，64 Hz，内容数据）；位移仍是独立世界命令 `Command::Teleport { feet, grounded }`，由算子在前摇结束时发给移动算子。
- `TeleportOperator`（按角色 keyed）内部相位 `Idle -> Windup{remaining} -> Transit -> Recovery{remaining} -> Idle`；加载等待是引擎源观测 `TeleportArrived`，只触发进入恢复，不计入任何一半时间。表现层看每 tick 的 `TeleportMirror { phase, remaining_ticks, windup_ticks, recovery_ticks }` 和桥接的一次性相位消息（TeleportStarted/TeleportArrived/TeleportEnded Finished|Cancelled）。
- 模式不进流：没有 ModeChanged 事件。施放当 tick 若 env 为旁观且动作仍活跃（`MoveStarted`/`MoveEnded` 派生的 action_active keyed 事实）则前摇归零；恢复阶段每 tick 读 env，第一次看到代入就取消剩余后摇、攻击门控同 tick 打开（算子排在战斗动作算子之前）。旁观下后摇走满。
- 传送不重置动作状态机（移除现在收到 Teleport 就 reset 的行为），进行中的动作继续倒数并在目的地结算；恢复门控在恢复结束/取消前挡住新攻击。回放/黄金测试记录每 tick 的 StreamEnv 快照。
- 没有 source 到 sink 的直连：`TeleportArrived` 由固定 tick 引擎传感器在目标 chunk/支撑就绪时产生、带 tick 进 inbox，算子消费后只经 outbox 把镜像和相位消息送到表现层。现有 app `TeleportState` 相位机改为纯表现层：读 mirror/消息，不再往 `CommandInputQueue` 注入位移、不再 pin 角色状态、不再决定玩法计时；位移由 `TeleportOperator` 同 tick 下游事件发给移动算子；已加载目标也走 `Transit` 等下一 tick 观测，不设捷径分叉；恢复取消只由算子读 `StreamEnv` 决定。
