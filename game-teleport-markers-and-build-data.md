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
- 出场动画用角色原本的光圈（颜色、半径一致）：脚下光圈 → 复制光圈上移的同时直接从原光圈拉出无顶无底的半透明光幕（光幕侧面是同半径、同光圈颜色的无光照面，不画竖棱，无厚壁不另套层）→ 若目标地图块未加载，圆筒停在原地等待，透明度和亮度按呼吸节奏渐变 → 地形就绪后先快速收细成一条 1 像素屏幕竖线，细线再从两头向中间收缩成一点并消失（入场反向）。圆筒上升/下降各 0.3s，其它运动各 0.1s，每阶段末尾停顿 0.1s。
- 入场动画反向：细竖线 → 圆筒张开 → 光圈从头顶降到脚下、圆筒随之缩短 → 脚下光圈消失。
- 目标 chunk 未加载时先通过流式 focus 加载目标 chunk 与邻域；传送动画本身就是读条过程，不另加 UI 进度条。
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
