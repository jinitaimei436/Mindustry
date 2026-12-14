# 变更记录 (CHANGELOG)

> 本仓库 = 可构建的 Mindustry 分支，用于产出可安装的 APK。
> 纯源码（仅供 AI 阅读）在 [mindustry-src](https://github.com/jinitaimei436/mindustry-src)。

## v5.5 — 2026-12-14（战术 AI v2：高级条令与动态编组）

上游 `e2455298`「feat(ai): upgrade tactical AI to v2 with advanced doctrines and dynamic grouping」。
版本号由上游直接跳到 **v5.5**（`Version.forkVersion = v5.5`）。

### 战术 AI v2（改动最大）

| 文件 | 变化 |
|---|---|
| `ai/tactical/EnemyTheaterCommander.java` | +791/−111，战区指挥重构 |
| `ai/tactical/TacticalFieldGrid.java` | +701/−2，战场网格扩展 |
| `ai/tactical/TacticalUnitAI.java` | +640/−79，单位控制 |
| `ai/tactical/TacticalDoctrinePolicy.java` | +276/−20，条令 |
| `ai/tactical/TacticalStrategyPolicy.java` | +265/−2，战略策略 |
| `ai/tactical/TacticalWorldScanner.java` | +216/−100 |
| `ai/tactical/TacticalMicroPolicy.java` | +206/−4，微操 |
| `ai/tactical/TacticalFocusFireSelector.java` | +197/−25，集火 |
| `ai/tactical/EnemySquad.java` | +170/−22，编队 |
| `ai/tactical/TacticalAIDebugRenderer.java` | +222/−50，调试可视化 |
| `TacticalAIControllerHub` / `TacticalPathSolver` / `TacticalAIDebugFragment` | 配套调整 |

### 渲染与性能

| 文件 | 变化 |
|---|---|
| `graphics/RenderOptimizationPolicy.java` | +129/−48 |
| `graphics/BlockRenderer.java` | +71/−26 |
| `graphics/RenderOptimizer.java` | +26/−10 |
| `graphics/LightRenderer.java` | +3/−2 |
| `core/LogicOptimizationPolicy.java` | +63/−8 |
| `core/LogicOptimizer.java` | +20 |
| `world/blocks/campaign/LandingPad.java` | +65/−1 |
| `entities/comp/BuildingComp.java` | +23 |

### 构建

- 包名 `io.anuke.mindustry.v55`，桌面名 `Mindustry v5.5`
- 本次无文件删除，`core/src` 全量一致

## v5.1.2 — 2026-12-14（方块绘制缓存优化）

上游 `730ad815`「perf: optimize rendering performance with cached block draws」：

| 文件 | 变化 | 说明 |
|---|---|---|
| `world/draw/DrawTurret.java` | +40/−4 | 炮塔绘制缓存 |
| `world/blocks/defense/turrets/Turret.java` | +23 | 与上配套 |
| `graphics/RenderOptimizationPolicy.java` | +42/−1 | 新增缓存策略判定 |
| `graphics/RenderOptimizer.java` | +12 | 缓存接口 |
| `entities/part/RegionPart.java` | +5/−3 | 部件绘制微调 |
| `LandingPad` / `ForceProjector` / `OverdriveProjector` / `ItemBridge` | 各 +5~16 | 接入缓存路径 |
| `RenderOptimizationPolicyTests.java` | +41 | 覆盖新策略 |

目标是把重复的方块绘制结果缓存起来，减少每帧的绘制准备开销。

### 构建

- 包名 `io.anuke.mindustry.v512`，桌面名 `Mindustry v5.1.2`
- 本次无文件删除，`core/src` 全量一致

## v5.1.1 — 2026-12-14（补齐导入 + 渲染剖析增强）

### 修复（上游 4ddf602）

| 文件 | 修法 |
|---|---|
| `game/Teams.java` | 补 `import mindustry.core.World;` |
| `world/blocks/distribution/DirectionLiquidBridge.java` | 补静态导入（`tilesize`） |
| `world/blocks/distribution/Junction.java` / `power/PowerNode.java` | 补齐依赖导入 |

> 装包侧 v5.1 已临时打过前两处补丁，本版由上游正式修复覆盖，补丁退役。

### 性能剖析增强（上游 62c823a）

| 文件 | 变化 |
|---|---|
| `core/PerfDetailProfiler.java` | +266，新增更多细分类目 |
| `core/Renderer.java` | +101/−19，渲染阶段细分 |
| `graphics/BlockRenderer.java` | +35 |
| `graphics/Lod.java` / `RenderOptimizationPolicy` | 小幅调整 |
| `ui/fragments/PerformanceFragment.java` | +19/−2，面板展示新条目 |
| `core/Logic.java` | +14/−4 |

### 构建

- 包名 `io.anuke.mindustry.v511`，桌面名 `Mindustry v5.1.1`

## v5.1 — 2026-12-13（移除 StateOptimizer 与并行求解器，回到轻量结构）

### 删除（18 个文件）

| 模块 | 说明 |
|---|---|
| `core/StateOptimizer` + `StateOptimizationPolicy` | 状态层优化器整套移除 |
| `core/parallel/ParallelTargetSolver` + `Core` | 炮塔/修理索敌并行求解器 |
| `core/parallel/ParallelWorldSnapshot` + `Data` | 并行只读世界快照 |
| `core/parallel/TeamTreeParallelPlanner` / `ThreadScratch` | 并行索引规划与线程暂存 |
| `graphics/ParallelBlockCullPlanner` / `ParallelDrawCuller` / `ParallelDrawCullCore` / `ParallelLightBatchCore` | 渲染并行剔除与光照批处理 |
| 对应 6 个测试类 | — |

### 保留

- `PerfDetailProfiler`（v5.0.3 的细分剖析）
- `core/parallel/` 仅剩 `ParallelConfigPolicy` / `ParallelExecutorEngine` / `ParallelFrameScheduler` 三个骨架文件
- 战术 AI 异步扫描与战略异步求解（未受影响）

### 其他

| 文件 | 变化 |
|---|---|
| `LogicOptimizer` / `LogicOptimizationPolicy` | 大幅精简（−283 / −290） |
| `Logic` / `NetClient` / `NetServer` | 去掉优化器与快照相关调用 |
| `ControlPathfinder` | −47 |
| `BuildingComp` | +68/−24 |
| `FogControl` | +17/−41 |
| `Fires` | +13 |
| `Version.forkVersion` | **v5.1** |

### 构建

- 包名 `io.anuke.mindustry.v51`，桌面名 `Mindustry v5.1`
- 可与 v5.0.x / 原版共存

## v5.0.3 — 2026-12-12（细化性能剖析工具）

### 新增：`PerfDetailProfiler`

在原有 `PerfCounter` 之上增加二级计时，用于定位 `stateUpdate`/`render` 内部的真实开销：

| 接入点 | 说明 |
|---|---|
| `Logic` (+62) | 细分状态更新各阶段 |
| `Renderer` (+16) | 细分绘制阶段 |
| `Universe` (+7) | 全球化结算单独计时 |
| `LightRenderer` (+4) | 光照批次计时 |
| `PerformanceFragment` (+163/−14) | 面板展示细分条目 |
| `ClientLauncher` (+2) | 生命周期挂钩 |

另外调整了 `ParallelTargetSolver`（+68/−69）与 `ParallelWorldSnapshot`。

### 用法

设置里打开「显示性能」后，面板会多出细分条目；用于判断 `stateUpdate`（上一版实测 25 ms）
到底花在 `universe.updateGlobal` / `universe.update` / `teams.updateTeamStats` / `fogControl` / `sector.info` 哪一项。

### 构建

- 包名 `io.anuke.mindustry.v503`，桌面名 `Mindustry v5.0.3`
- 可与 v5.0.2 / v5.0.1 / 原版共存

## v5.0.2 — 2026-12-10（多核并行架构：渲染剔除 / 战术 AI / 战略结算）

### 新增：并行调度框架

| 文件 | 作用 |
|---|---|
| `core/parallel/ParallelExecutorEngine` | 工作线程池与任务调度（+649） |
| `core/parallel/ParallelFrameScheduler` | 帧内任务切分与提交时机 |
| `core/parallel/ParallelConfigPolicy` / `ParallelTargetSolver` | 并行度与目标核选择 |
| `core/parallel/ParallelWorldSnapshot` | 并行只读世界快照（避免跨线程锁） |
| `core/parallel/ThreadScratch` / `TeamTreeParallelPlanner` | 每线程暂存、并行索引规划 |

### 并行化的模块

| 模块 | 变化 |
|---|---|
| 方块渲染 | `BlockRenderer` 四叉树剔除并行化（+287/−39），`ParallelBlockCullPlanner` |
| 实体绘制 | `ParallelDrawCuller` / `ParallelDrawCullCore` 并行剔除（Groups.draw） |
| 光照 | `LightRenderer` 并行批次（+183/−5），`ParallelLightBatchCore` |
| 战术 AI | 扫描与寻路异步化：`TacticalAsyncScanSnapshot`、`TacticalPathSolver`(+206)、`TacticalWorldScanner`(+213) |
| 战略结算 | `StrategyAsyncSolver`（+353）、`GlobalStrategyManager`(+396) |
| 炮塔/修理 | `Turret`(+92)、`RepairTurret`(+40) 索敌并行 |

### 其他

- 新增多核规划文档 `core/src/multicore_plan/`（5 篇：调度框架、三阶段实施、联机确定性矩阵）
- 设置菜单新增并行相关开关
- 包名 `io.anuke.mindustry.v502`，桌面名 `Mindustry v5.0.2`

> 注意：`Version.forkVersion` 仍是 `v5.0`（上游未同步 bump），本仓库以 `VERSION` 为准。

## v5.0.1 — 2026-12-09（修复：Seq 直接访问越界）

### 修复

上游 `1791c04b`：把直接访问 `Seq.items[]` 的写法换成安全的 `get()`，避免越界/空指针。

| 文件 | 变化 |
|---|---|
| `core/LogicOptimizer.java` | +17/−9 |
| `core/StateOptimizer.java` | +12/−4 |
| `ai/BaseBuilderAI.java` | 1 处 |
| `ai/ControlPathfinder.java` | 3 处 |
| `core/NetClient.java` / `NetServer.java` | 各 2 处 |
| `game/Teams.java` / `game/strategy/GlobalStrategyManager.java` | 各 1 处 |

### 构建

- 包名 `io.anuke.mindustry.v501`，桌面名 `Mindustry v5.0.1`
- 与 v5.0、v4.6、原版均可共存

## v5.0 — 2026-12-09（全局性能优化 + 包名版本化）

### 性能优化（新增三个优化器）

| 模块 | 文件 | 作用 |
|---|---|---|
| 逻辑层 | `core/LogicOptimizer` + `LogicOptimizationPolicy` | 逻辑帧耗时热点收敛 |
| 状态层 | `core/StateOptimizer` + `StateOptimizationPolicy` | 状态更新与分配优化 |
| 渲染层 | `graphics/RenderOptimizer` + `RenderOptimizationPolicy` | 渲染路径优化 |

配套改动覆盖：`BlockRenderer`、`LightRenderer`、`Lod`、`Conveyor`、`Drill`、`GenericCrafter`、
`Turret`、`LiquidTurret`、`PowerNode`、`MendProjector`、`Teams`、`FogControl`、`GlobalStrategyManager`。

### 构建

| 项目 | 说明 |
|---|---|
| 包名 | `io.anuke.mindustry.v50`（按版本号自动后缀，可与旧版本共存） |
| 桌面名 | Mindustry v5.0 |
| 关闭后缀 | 构建时加 `-PnoPkgSuffix` 可产出行原包名 APK |

### 其他

- `Version.forkVersion` = v5.0，交接文档更新为 `docs/AI交接文档_v5.0.md`
- 设置菜单新增优化相关开关
- 新增测试：`LogicOptimizationPolicyTests` / `StateOptimizationPolicyTests` / `RenderOptimizationPolicyTests`

## v4.6 — 2026-12-08（战术 AI 性能优化 + 调试工具）

### 性能

| 模块 | 变化 |
|---|---|
| 战场网格 `TacticalFieldGrid` | 热路径数学重写，减少每帧运算 |
| 世界扫描 `TacticalWorldScanner` | 分片扫描重构（+264/−130），降低峰值开销 |
| 集火选择 `TacticalFocusFireSelector` | 扫描逻辑优化，零分配 |
| 单位控制 `TacticalUnitAI` | 每帧路径收敛、目标校验精简 |
| 战区指挥 `EnemyTheaterCommander` | 评估与编队流程整理（+115/−60） |
| `World` / `ConstructBlock` | 配套修正（+96/−37、+7/−3） |

### 新增：战术 AI 可视化调试

- `ai/tactical/TacticalAIDebugRenderer`：绘制编队、集结点、寻路结果、威胁热区
- `ui/fragments/TacticalAIDebugFragment`：设置里可开关的调试面板

### 其他

- `Version.forkVersion` = v4.6
- 交接文档更新为 `docs/AI交接文档_v4.6.md`

## v4.5 — 2026-12-08（战术 AI M1–M4 + 单位上限对齐）

### 新增：实验性战术 AI（赛普罗）

| 层 | 文件 | 说明 |
|---|---|---|
| L1 感知 | TacticalFieldGrid / TacticalWorldScanner | 4×4 降采样战场网格，分帧扫描，零 GC |
| L2 寻路 | TacticalPathSolver | 粗网格加权 A*，全局每帧 1 次 |
| L3 指挥 | EnemyTheaterCommander / EnemySquad / TacticalDoctrinePolicy / TacticalStrategyPolicy | 战区指挥官、编队、战术条令 |
| L4 微操 | TacticalUnitAI / TacticalMicroPolicy / TacticalFocusFireSelector / TacticalUnitProfile / TacticalDomain | 白名单接管单位，集火与微操策略 |
| 枢纽 | TacticalAIControllerHub | 生命周期、开关、控制器包装 |

默认关闭，规则开关 `rules.experimentalTacticalAi`，可在战役规则 / 设置中启用。

### 平衡

| 项目 | 原 → 新 |
|---|---|
| 核心单位上限 core-shard / core-foundation / core-nucleus | 8/16/24 → **20/30/40**（与指挥点容量对齐） |
| 跨区传送接收端科研 | 减半（v4.2.1 已合入，本版沿用） |

### 其他

- `Version.forkVersion` = v4.5
- 补入 v4.2 合并时漏掉的 `ConstructBlockDiminishingReturnsTests`
- `SettingsMenuDialog` / `CampaignRulesDialog` 增加战术 AI 开关

### 说明

本版由装包侧全量同步 `mindustry-src` 至 `ebd95725`，不再逐文件挑选。

## v4.2.1 — 2026-12-07（跨区传送接收端科研减半）

### 变更

| 项目 | 说明 |
|---|---|
| 初级跨区传送接收端 | researchCostMultiplier = 0.5f，科研消耗减半，建造花费不变 |
| 高级跨区传送接收端 | 同上 |

### 数值

| 接收端 | 钛（原 → 新） | 成套钛合计 |
|---|---|---|
| 初级 | 3.4k → 1.7k | 7.5k → 5.8k |
| 高级 | 6.4k → 3.2k | 14.4k → 11.2k |

其余建筑（巨浪区块电力枢纽、三个兵员发射台）科研与建造花费保持不变。
本版不含战术 AI（ai/tactical/），该子系统计划随 4.5 一并发布。

## v4.2 — 2026-12-06（核心less区块状态 + 大量底层重构）

### 变更

| 模块 | 说明 |
|---|---|
| 无核心区块 | `Sector` / `Planet` / `Logic` 用单位存在性追踪无核心区块状态 |
| 建筑重构 | `ConstructBlock` 大幅调整（+227/−18） |
| 教程覆盖 | `HintsFragment` Ground Zero 规则细化 + 手动覆盖（+127） |
| 星球界面 | `PlanetDialog`(+438/−108) |
| 空运系统 | `SectorTroopAirliftManager`(+181/−35)、`TroopLaunchPad`(+25/−12) |
| 战略层 | `GlobalStrategyManager` / `SectorProfileCompiler` / `PlanetNetworkSolver` / `StrategySimulationEngine` 等 |
| 开发工具 | `DevToolsModBundler` 内嵌 mod 更新 |

### 装包侧修复：动画帧命名（重要）

`TroopAirliftAssets.loadFrameSequence()` 拼键方式为 `basePrefix + "-" + i`（**数字前有连字符**），
而 v4.0.4/4.0.5 导入的兵员发射台动画用的是 `-bay0`（无连字符）→ 扫描在索引 0 就中断，**四段动画全部失效**。

本版已把 132 个动画帧重命名为代码要求的格式：

| 旧（失效） | 新（生效） |
|---|---|
| `<block>-bay0..7` | `<block>-bay-0..7` |
| `<block>-charge0..9` | `<block>-charge-0..9` |
| `<block>-launch0..15` | `<block>-launch-0..15` |
| `<block>-cooldown0..9` | `<block>-cooldown-0..9` |

> 区块电力枢纽（`surge-sector-power-hub-start0/sub-run0/...`）用的是它自己的扫描器，兼容无连字符写法，未受影响。
## v4.0.5 — 2026-12-06（兵员发射台起飞动画）

### 新增资源

`core/assets-raw/sprites/blocks/campaign/` 新增 **51 张**：

| 类型 | 数量 | 说明 |
|---|---|---|
| `<block>-launch0..15.png` | 每方块 16 张 | 起飞序列（对应 `launchFrames`） |
| `<block>-pod.png` | 每方块 1 张 | 飞行舱贴图（对应 `podRegion`） |

覆盖三个方块：`low-troop-launch-pad` / `high-troop-launch-pad` / `special-troop-launch-pad`。

### 命名映射

| 提供文件 | 导入为 |
|---|---|
| `basic-*-launch{N}` | `low-troop-launch-pad-launch{N}` |
| `advanced-*-launch{N}` | `high-troop-launch-pad-launch{N}` |
| `*-pod.png` | `<block>-pod.png` |

> 至此 `TroopLaunchPad` 的四段动画（`-bay` / `-charge` / `-launch` / `-cooldown`）全部有美术，起飞阶段不再回退到飞行舱占位图。
## v4.0.4 — 2026-12-06（兵员发射台美术资源）

### 新增资源

`core/assets-raw/sprites/blocks/campaign/` 下新增 **93 张** PNG（三个发射台，各 31 张）：

| 方块（代码内部名） | 尺寸 | 文件 |
|---|---|---|
| `low-troop-launch-pad` | 96×96 | 基础 / `-full` / `-charge`(发光) / `-charge0..9`(蓄能) / `-bay0..7`(待机循环) / `-cooldown0..9`(冷却) |
| `high-troop-launch-pad` | 128×128 | 同上 |
| `special-troop-launch-pad` | 160×160 | 同上 |

### 命名映射说明

上游美术按 `basic` / `advanced` 命名并按 `start` / `run` / `stop` 命名动画段，与代码接口不一致，导入时做了映射：

| 提供文件 | 导入为 |
|---|---|
| `basic-*` | `low-troop-launch-pad*`（方块注册名是 low，非 basic） |
| `advanced-*` | `high-troop-launch-pad*` |
| `-start0..9` | `-charge0..9`（蓄能阶段） |
| `-run0..7` | `-bay0..7`（待机循环） |
| `-stop0..9` | `-cooldown0..9`（冷却阶段） |
| `-glow` | `-charge`（单张加色发光层） |
| `-idle` | 未导入（代码无 idle 字段，基础贴图已覆盖） |
| `-full` | `-full` |

> 代码中 `-launch*`（起飞）序列暂无美术，该阶段回退为「基础贴图 + 飞行舱」。
## v4.0.3 — 2026-12-05（空运发射台 UI 与逻辑清理）

### 变更

| 模块 | 说明 |
|---|---|
| 空运发射台 | `TroopLaunchPad` 界面与逻辑重构（+239/−164），状态文案简化 |
| 星球界面 | `PlanetDialog` 移除多余的航线清除 / 发射按钮（+47/−75） |
| 开发工具 | `DevToolsModBundler` 内嵌 mod 更新，dev overlay 管理重构 |

### 未合并内容

- `_DEV_ONLY_DELETE_BEFORE_RELEASE/`（开发期专用）

### 复核

| 检查项 | 结果 |
|---|---|
| 历史修复保留（`fAggOuter` / `tierOkFinal` / `margin(8f)`） | ✅ 均在 |
| 接口静态方法 / short 装箱 | ✅ 无 |
## v4.0.2 — 2026-11-29（Ground Zero 与区块发射逻辑重构）

### 变更

| 模块 | 说明 |
|---|---|
| 教程清理 | `HintsFragment` 精简 Gro除非零（Ground Zero）教程提示（−62）+ `SectorPresets` 调整 |
| 发射规则 | 编号区块的发射规则简化；区块间发射增加**距离邻近**限制 |
| 生成器 | `SerpuloPlanetGenerator`、`PlanetGenerator`、`FileMapGenerator` 调整（+23/−14 等） |
| 多人协作 | `MultiSectorCoordinator` 增加 7 行同步逻辑 |
| UI | `PlanetDialog` 发射交互精简（+27/−77）、`ResearchDialog` 微调 |
| 核心 | `Control` / `Logic` 发射路径调整 |
| 开发工具 | `DevToolsModBundler` 内嵌 mod 更新 |

### 未合并内容

- `_DEV_ONLY_DELETE_BEFORE_RELEASE/`（开发期专用）

### 复核

| 检查项 | 结果 |
|---|---|
| 历史修复保留（`fAggOuter` / `tierOkFinal` / `margin(8f)`） | ✅ 均在 |
| 接口静态方法 / short 装箱 | ✅ 无 |
## v4.0.1 — 2026-11-29（性能优化）

### 变更

| 模块 | 说明 |
|---|---|
| 星球渲染预热 | `PlanetDialog` 增加 FBO/shader 预热，减少首次打开的卡顿（+72/−40） |
| 物流性能 | `SectorConveyorManager` 改用建筑列表遍历，替代全图 tile 扫描（+41/−16） |
| 开发工具 | `DevToolsModBundler` 内嵌 mod 版本更新、Rhino 环境绑定改进 |

### 未合并内容

- `_DEV_ONLY_DELETE_BEFORE_RELEASE/`（开发期专用，不进构建）

### 复核

| 检查项 | 结果 |
|---|---|
| 历史修复保留（`fAggOuter` / `tierOkFinal` / `margin(8f)`） | ✅ 均在 |
| 接口静态方法 / short 装箱 | ✅ 无 |
## v4.0 — 2026-11-29（开发者工具预装 + 区块部队管理）

### 变更

| 模块 | 说明 |
|---|---|
| 开发工具预装 | 新增 `DevToolsModBundler`：首次启动把「Serpulo 开发者与 QA 测试 Mod」以 **未启用** 状态预装进 mods 目录（zip 以 base64 内嵌在 Java 源码里，无需额外资源） |
| Mods 接入 | `Mods.java` 增加一处 `[DEV_ONLY]` 调用 |
| 部队管理 | `PlanetDialog` 在区块丢失时清理空运相关数据（+10） |
| 版本显示 | `Version` → `v4`，`MenuFragment` 版本文案微调 |

### 未合并内容

- `_DEV_ONLY_DELETE_BEFORE_RELEASE/`：开发期专用脚本与 mod 源码，不属于构建产物（发布前本就该删）

### 复核

| 检查项 | 结果 |
|---|---|
| 历史修复是否保留（`fAggOuter` / `tierOkFinal` / `margin(8f)`） | ✅ 均在 |
| `Comparator.comparing*` 等接口静态方法 | ✅ 无实际调用 |
| `addLast(item.id)` | ✅ 无 |
## v3.9 — 2026-11-27（跨区块部队空运）

### 新增

| 模块 | 说明 |
|---|---|
| 跨区块空运 | `SectorTroopAirliftManager`(1103) / `TroopAirliftMath`(1186) / `TroopAirliftAssets`(163) |
| 空运方块 | `world/blocks/campaign/TroopLaunchPad`(1002)：区块间单位投送 |
| 落地机制 | 落地后恢复单位编队；新增「落地部署」「轨道创伤」状态效果 |
| 滩头登陆 | 区块进入逻辑支持**无核心**登陆 |
| 扩展接口 | `CrossSectorTroopExtension` |
| UI | `PlanetDialog`(+1401/−236)、`HudFragment`(+55) |
| 测试 | `TroopAirliftTests`(401) |

### 同时合入（v3.2，此前未打包）

| 模块 | 说明 |
|---|---|
| 持久化优化 | 物流/电网管理器改为**增量脏状态持久化**，存档/退出时显式 flush（替代周期性全量序列化） |
| 战略层 | `PlanetNetworkSolver`(+105/−43)、`StrategySimulationEngine`(+42/−9) |

### 装包侧修复

`HudFragment.java:634/674`：`Table.pad(float)` 不存在（`pad` 是 `Cell` 的方法），改为 `Table.margin(float)`，共 2 处。

### 未合并内容

- `public/assets/aistudio/*.jpg`（AI Studio 截图残留）
- `AI交接文档_v3.2.md`（交接文档，不属于构建内容）

### 装包侧复核

| 检查项 | 结果 |
|---|---|
| `Comparator.comparing*` / `List.of` / `Map.of` 实际调用 | ✅ 无（新代码注释里还主动声明了遵守该约束） |
| `addLast(item.id)`（short 未强转） | ✅ 无 |
| `SurgeSectorPowerHub` 的 `mindustry.type` import | ✅ 保留 |
## v3.1 — 2026-11-22（全球物流强制化 + 跨区块扩展接口）

### 变更

| 模块 | 说明 |
|---|---|
| 全球物流强制化 | `CampaignRules` 调整，物流不再依赖开关；`Universe` 移除了旧的批次结算逻辑（−57 行） |
| 跨区块扩展接口 | 新增 `CrossSectorExtension` / `CrossSectorConveyorExtension` / `CrossSectorPowerExtension` |
| 战略层 | `GlobalStrategyManager`、`SectorProfileCompiler`、`PlanetNetworkSolver`、`SectorStrategyProfile` 增强 |
| 区块物流 | `SectorConveyorManager` / `SectorConveyorMath` 解析与配对逻辑增强 |
| 测试 | 新增 `RealTimeSettlementTests` |

### 装包侧复核

| 检查项 | 结果 |
|---|---|
| `Comparator.comparing*` 等 Java 8 接口静态方法 | ✅ 无 |
| `addLast(item.id)`（short 未强转） | ✅ 无 |
| `SurgeSectorPowerHub` 的 `mindustry.type` import | ⚠️ 上游 src 仍缺失，构建仓库保留已修版本（该文件本版未改动，不受影响） |
## v3.0 — 2026-11-22（存档持久化 + UI/连线修复）

### 新增 / 修复

| 内容 | 说明 |
|---|---|
| 存档持久化 | 新增 `SaveWriteEvent` / `SaveLoadEvent` 监听，区块电网与物流状态随存档读写 |
| 手动保存 | `Universe` 中实现手动触发保存 |
| 重载一致性 | `PowerGraph` 增加电力枢纽校验，读档后确保电网拓扑一致 |
| UI 修复 | `PlanetDialog` 布局与电力连线逻辑调整（+198/−146） |
| 物流管理器 | `SectorConveyorManager` 端口/配对逻辑重构（+54/−39） |
| 电网管理器 | `SectorPowerGridManager` 读写与校验增强（+79/−13） |

### 装包侧检查

- 版本号 `forkVersion = v3.0`，`VERSION` 同步为 `3.0`
- 复查既有两类构建坑，均未复发：
  - 无 `Comparator.comparing*` / `List.of` / `Map.of` 等 Java 8 接口静态方法
  - 无 `addLast(item.id)`（`short` 未转 `int`）
## v2.8.3 — 2026-11-22（修复：点「配对」必闪退 / 跨区块电网潜在闪退）

### 症状（用户实测）

打开「资源视野」→ 点「配对」→ 必定闪退。logcat：

```
java.lang.NoClassDefFoundError: Failed resolution of: Ljava/util/Comparator$-CC;
  at SectorConveyorMath$PlanetConveyorTopology.getSectorPorts(SectorConveyorMath.java:378)
  at SectorConveyorManager.getAvailableAdjacentTargets(SectorConveyorManager.java:213)
  at PlanetDialog.showPortPairingDialog(PlanetDialog.java:1932)
```

### 根因

代码使用了 **Java 8 接口静态方法** `Comparator.comparingInt(...)`：

```java
out.sort(Comparator.comparingInt(p -> p.portNumber));
```

本项目 `minSdk = 21`（< 24）且未启用 core library desugaring，构建时 R8 把调用重写为对合成类
`java.util.Comparator$-CC` 的调用，但该类未被打进 APK → 运行到该行即 `NoClassDefFoundError`。

### 修复

改为显式比较器 lambda，不再依赖接口静态方法：

| 文件:行 | 修改 |
|---|---|
| `SectorConveyorMath.java:378` | `Comparator.comparingInt(p -> p.portNumber)` → `(a, b) -> Integer.compare(a.portNumber, b.portNumber)` |
| `SectorPowerGridMath.java:604` | `Comparator.comparingInt(n -> n.sectorId)` → `(a, b) -> Integer.compare(a.sectorId, b.sectorId)` |

> 第二处尚未被玩家触发（跨区块电网的多节点排序路径），属同类潜在地雷，一并修掉。
> 全仓库已确认无其他 `Comparator.comparing*` / `List.of` / `Map.of` 等接口静态方法用法。
## v2.8.2 — 2026-11-22（修正：区块传送带方块贴图方向）

### 问题

v2.8.1 导入区块传送带方块贴图时，把 `input` / `output` 与代码里的 `receiver` / `sender` 映射反了：
发射端（sender）错用了接收端的美术，接收端（receiver）错用了发射端的美术，UI 图标（`-full`）也随之装反。

### 修复

8 张贴图全部对调：

| 原提供文件 | v2.8.1（错误） | v2.8.2（正确） |
|---|---|---|
| `*-sector-input.png` | `*-sector-conveyor-receiver.png` | **`*-sector-conveyor-sender.png`** |
| `*-sector-output.png` | `*-sector-conveyor-sender.png` | **`*-sector-conveyor-receiver.png`** |

方块内部名、尺寸、代码均未改动，仅替换贴图文件内容。
## v2.8.1 — 2026-11-22（区块传送带物流 + 外观更新）

### 新增功能

| 模块 | 内容 |
|---|---|
| 区块传送带物流 | `SectorConveyorManager` / `SectorConveyorMath`：跨区块物品传输 |
| 4 个新方块 | `basic-sector-conveyor-sender/receiver`（3×3）、`advanced-sector-conveyor-sender/receiver`（4×4） |
| 平衡调整 | 移速修饰、EMP 效果、超速投影器数值微调 |
| UI | 星球界面新增区块物流相关面板 |

### 美术资源

- **替换**：`surge-sector-power-hub*` 全部 38 张（新版 vanilla 风格，128×128）
- **新增**：区块传送带方块 8 张

> 提供的贴图按 `input/output` 命名，代码中的方块名是 `receiver/sender`，导入时做了对应映射：
> `sector-input → sector-conveyor-receiver`（物品流入本区块）、`sector-output → sector-conveyor-sender`（流出到跨区块网络）。
> `basic` 为 96×96（3×3），`advanced` 为 128×128（4×4），与代码 `size` 一致。
## v2.5 — 2026-11-22（跨区块电网 + 单位编队 + 电力枢纽方块）

### 新增功能

| 模块 | 内容 |
|---|---|
| `game/power/` | 跨区块电网：`SectorPowerGridManager` / `SectorPowerGridMath`，多区块实时电力与共享蓄电池互通 |
| `world/blocks/power/SurgeSectorPowerHub` | 4×4「巨浪区块电力枢纽」方块，每区块限 1 座，半径 20 格并入跨区块电网（纯传输无蓄电） |
| 动画控制器 | 启动 / 运行 / 关闭三态状态机 + 帧序列自动扫描（`HubAnimationController`） |
| `ai/formation/` | 单位编队系统：`FormationManager` / `FormationMath` / `TacticalFormation` |
| `net/FormationPacket` | 编队同步网络包 |
| UI | 星球界面「电力视野」面板、单位指挥面板「编队」区块、方块状态条 |

### 美术资源（本次导入）

`core/assets-raw/sprites/blocks/power/` 下新增 38 张 128×128 PNG：

- `surge-sector-power-hub.png`（基础外观）+ `-full.png`（图标）
- `-idle.png`（待机）、`-glow.png`（加色发光层）
- `-start0..11.png`（启动 12 帧）
- `-run0..11.png`（运行循环 12 帧）
- `-stop0..9.png`（关闭 10 帧）

> 命名严格匹配 `SurgeSectorPowerHub.load()` 的自动扫描规则：`<块名>-<前缀><连续编号>`，起始 0、不跳号。

### 装包侧处理

- 合并 `1a08d281`（2.5 主功能）与 `1c4338bd`（动画控制器）两个上游提交
- 未合并上游删除的 `.github/`、`VERSION`（构建仓库自带）
## v2.0.1 — 2026-11-22（V2 多区块合作系统）

### 新增（上游 AI 交付）

- `core/src/mindustry/game/coop/` 全新包：多区块合作协调、区块占用、远端区块桥接、战役数据分片传输、权限
- `net/CampaignPacket`：战役相关网络包
- `NetServer` / `NetClient` / `Net` / `NetConnection` / `Control` / `GameState` / `WorldReloader`：多人战役同步改造
- `PlanetDialog` / `HostDialog` / `PlayerListFragment` / `ResearchDialog` 等 UI 适配
- `tests/.../MultiSectorCoopTests.java`：新增单元测试

### 合并时的处理（装包侧）

- **未采用上游自带的 `.github/workflows/build-apk.yml`**：它缺少 `tools:pack` 步骤，会重新制造「缺图集闪退」
- **未合并** `public/assets/aistudio/*.txt`（AI Studio 导出残留）与 src 仓库的 `README.md`
- `JsonIO.java` 的 6 处 `java.util.Map.Entry` 已沿用之前的修复（V2 代码里已正确）

### 两个闪退问题的最终处置（已固化进仓库，不再依赖 CI 补丁）

| 问题 | 修复位置 |
|---|---|
| `AbstractMethodError: arc.Application.addListener`（R8 未脱糖） | `android/build.gradle`：AGP `8.2.2 → 8.13.2`，保持 `minifyEnabled = true` |
| `FileNotFoundException: sprites/sprites.aatls`（图集没进包） | `android/build.gradle`：新增 `mergeDebugAssets/mergeReleaseAssets dependsOn ':tools:pack'` |

> 也就是说：现在任何人 clone 本仓库直接执行 `./gradlew android:assembleDebug`，都能得到可正常启动的 APK，不再需要 CI 里的临时补丁。
## v1.6.2 — 2026-11-22（修复：进入游戏 1 秒后闪退）

### 症状

v1.6.1 启动正常，但进入加载界面约 1 秒后崩溃：

```
arc.util.ArcRuntimeException: Error reading pack file: sprites/sprites.aatls
  at arc.graphics.g2d.TextureAtlas$TextureAtlasData.<init>(TextureAtlas.java:365)
  at mindustry.ClientLauncher.update(ClientLauncher.java:236)
Caused by: java.io.FileNotFoundException: sprites/sprites.aatls
```

### 根因（构建顺序 bug）

`android/build.gradle` 只声明了 `assembleDebug.dependsOn ':tools:pack'`，**没有约束 `mergeDebugAssets`**。
实际执行顺序变成：

```
02:56:45  > Task :android:mergeDebugAssets     ← 先把 assets 打进 APK（此时还没有图集）
02:57:23  > Task :tools:pack                   ← 之后才生成 sprites.aatlas / .aatls / .png
```

结果 APK 里只有 13 张零散 PNG，没有 `sprites.aatls`，进主菜单读图集即崩。

### 修复

- CI 中**先单独执行 `./gradlew tools:pack`**，再执行 `android:assembleDebug`，确保图集先落盘
- CI 校验步骤增加两项硬性检查，任一缺失即构建失败：
  - APK 内必须存在 `assets/sprites/sprites.aatl*`
  - dex 内必须存在 `Application$-CC`（脱糖伴随类）

### 说明

- 代码与 v1.6 / v1.6.1 完全一致，仍然只改构建流程
- 这类问题在本地开发时不出现（本地已有生成好的图集），只在干净 CI 环境暴露
## v1.6.1 — 2026-11-22（紧急修复：启动闪退）

### 问题

v1.5 / v1.6 安装后**一打开就闪退**：

```
java.lang.AbstractMethodError: abstract method "void arc.Application.addListener(arc.ApplicationListener)"
  at arc.backend.android.AndroidApplication.init(AndroidApplication.java:112)
  at mindustry.android.AndroidLauncher.onCreate(AndroidLauncher.java:58)
```

### 根因

为绕开 AGP 8.2 的 `merged_java_res/base.jar` bug，之前的 CI 在构建前把 `minifyEnabled` 关掉了。
但 **R8 同时负责 default interface method 的脱糖**（`android/build.gradle` 里本来就有注释警告这一点），
关掉后 `arc.Application` 的默认方法退化为抽象方法，启动即 `AbstractMethodError`。
这是**装包配置错误，不是 1.6 代码的问题**。

### 修复

- **升级 AGP 8.2.2 → 8.13.2**（真正的原因：8.2.2 的 R8 读不到 `merged_java_res/base.jar`，后续版本已修）
- 恢复 R8 开启（`minifyEnabled = true`、`shrinkResources = true`），不再 sed 覆盖 `android/build.gradle`
  并额外提供 Java 资源文件作为兜底
- CI 增加校验：检查 APK 的 dex 中是否有 `Application$-CC` 脱糖伴随类，缺失即视为构建失败

### 说明

- 代码与 v1.6 完全一致，仅构建配置变化
- 本版产物**开启 R8**，体积应明显小于 v1.6 的 61 MB
## v1.6 — 2026-11-22

战斗节奏平衡系统 + 战略层增强。改动 14 个文件（12 改 + 2 新增），约 +1120 行。

### 新增

| 文件 | 说明 |
|---|---|
| `core/src/mindustry/content/CombatPaceBalancer.java` | 新增：全局战斗节奏修饰器，按难度缩放伤害、波次间隔、建造速度 |
| `tests/src/test/java/mindustry/content/CombatPaceBalancerTests.java` | 新增：对应单元测试（354 行） |

### 修改

| 文件 | 说明 |
|---|---|
| `game/Rules.java` (+25) | 支持战斗节奏修饰的幂等应用 |
| `io/JsonIO.java` (+153) | 序列化能力增强（供平衡配置读写） |
| `core/ContentLoader.java` (+1) | 注册相关类型 |
| `core/Version.java` (+2) | 版本信息更新 |
| `maps/Map.java` (+4) | 小改 |
| `game/CampaignRules.java` (+3) | 新增字段 |
| `game/strategy/GlobalStrategyManager.java` (+159/−17) | 战略调度增强 |
| `game/strategy/SectorProfileCompiler.java` (+59/−18) | 产线编译增强 |
| `game/strategy/core/PlanetNetworkSolver.java` (+176/−56) | 物流求解器增强（多跳/环链处理） |
| `game/strategy/core/StrategySimulationEngine.java` (+31/−12) | 模拟引擎增强 |
| `game/strategy/core/SectorStrategyProfile.java` (+13) | 区块画像字段扩展 |
| `game/strategy/core/LogisticsRoute.java` (+5/−1) | 路由字段扩展 |

### 说明

- `editor/DrawOperation.java`、`editor/OperationStack.java`、`graphics/Voronoi.java` 在 AI Studio 同步时只有权限位变动、内容无差异，已忽略。
- 1.6 代码由上游 AI 在 AI Studio 生成，经 `mindustry-src` 仓库中转合并进本仓库。

## v1.5 — 2026-11-21

首个可安装构建（debug，未混淆，包名 `io.anuke.mindustry`）。
对应 APK：Release 附件 `mindustry-v1.5-debug.apk`。

> 版本号说明：本版最初标记为 v1.0，已按要求统一更正为 **v1.5**（跳过 v1.1–v1.4）。旧标签与旧 Release 均已删除，APK 二进制内容未变。

### 新增功能（相对官方 `19a0f40d`）

| 文件 | 说明 |
|---|---|
| `core/src/mindustry/game/strategy/` | 全新包：全球物流图求解器、事件驱动模拟引擎、区块产线编译器、战略派兵/AI 预留接口（9 个类） |
| `CampaignRules.java` | 新增 `globalLogistics` 开关，默认 `true` |
| `SectorInfo.java` | 新增 `strategyProfile` 字段；退出战场时编译产线画像 |
| `Universe.java` | 秒级 tick 接入 `GlobalStrategyManager`；开启物流后关闭原版批次结算 |
| `tests/src/test/java/GlobalLogisticsTests.java` | JUnit 5 单元测试 —— **已在 CI 通过**（tests:test，2m30s） |
| `.github/workflows/build-apk.yml` | 云端构建 Debug APK 的工作流 |

### 构建修复（原始交付包无法编译）

1. `GlobalStrategyManager.ensureProfile()`：lambda 捕获了会被重新赋值的局部变量 → 改用 `final` 局部变量
2. `build-apk.yml`：`android-actions/setup-android@v3` 在新版 runner 上失败（`Failed to find package 'tools'`）→ 改用 runner 预装 SDK + 直接调用 `sdkmanager`
3. debug 构建关闭 R8：AGP 8.2 的 `merged_java_res/base.jar` 缺失 bug

### 仓库治理

- 关闭上游的 `Deployment` 工作流：它由 `v*` 标签触发，需要 Anuken 的私有 token，在 fork 中必然失败（曾导致 v1.0 标签触发一次红色邮件）

### 已知限制

- debug 未混淆包，体积约 61 MB，启动略慢
- 关闭 R8 后缺少 default interface 脱糖，**API < 24（Android 7 以下）可能崩溃**；Android 7+ 正常
- `globalLogistics` 没有 UI 开关，只有代码默认值；实际效果**未经真机验证**
- `tests/` 单元测试已在 CI 通过（含 GlobalLogisticsTests）

---

## 版本规则

- 版本号形如 `v1.5`、`v1.6`，每次上游 AI 交付并成功装包后递增
- 每次打包在 git 打同名 tag，并把 APK 附到同名 Release（不走 30 天过期的 Actions artifact）
- 文件改动一律记录在上表，避免新旧版本混淆
