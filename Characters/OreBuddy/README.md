# OreBuddy 采矿机器人

[返回总目录](../../README.md)

## 当前游戏模型与采矿动作

[OreBuddy.blend](OreBuddy.blend)

后期 V8 机体和采矿动作的编辑入口。背包和两条工具臂分属不同集合。

在 Blender 中按名称查找：

| 类型 | 名称 |
| --- | --- |
| 集合 | `V8_Tracks` |
| 集合 | `V7_DrillArm` |
| 集合 | `V7_ClawArm` |
| 集合 | `V7_CargoBackpack` |
| 动作 | `AN_OB07_Mine_Loop_V8` |

归档来源为 `OREBUDDY07_V8_YellowDominant_MineAnimV8_03.blend`。

## 早期刚性骨架与夹爪动作

[ClawAnimation.blend](ClawAnimation.blend)

旧骨架的整套动作源。独立夹爪动作及全套连播在这个工程里。

在 Blender 中按名称查找：

| 类型 | 名称 |
| --- | --- |
| 对象 | `ARM_OB07_RigidSkeleton` |
| 动作 | `AN_OB07_Claw` |
| 动作 | `AN_OB07_Test_All` |

归档来源为 `OREBUDDY07_RigidSkeleton_AnimSet_V13_RotateClaw.blend`。

## 早期履带与物体枢轴动画

[TrackPivots.blend](TrackPivots.blend)

按物体枢轴驱动的早期机械工程。可查看左右履带片的独立动作与工具挂点。

在 Blender 中按名称查找：

| 类型 | 名称 |
| --- | --- |
| 对象 | `SOCKET_DrillTip` |
| 对象 | `PVT_Body` |
| 动作 | `OB07_Track_R_TreadPadLoop_22Action` |

归档来源为 `OREBUDDY07_UE_READY.blend`。

## 原始细分件与模块分组

[ModularSculpt.blend](ModularSculpt.blend)

保留原始锁定集合与按头、机身、钻臂、夹爪和履带划分的工作集合，适合查找或重制细部。

在 Blender 中按名称查找：

| 类型 | 名称 |
| --- | --- |
| 集合 | `TRIPO_ORIGINAL_LOCKED` |
| 集合 | `TRIPO_WORKING_CLEANUP` |
| 集合 | `MODULE_DrillArm` |
| 集合 | `MODULE_TracksBase` |

归档来源为 `OREBUDDY07_Tripo_Cleanup_02_ModuleSort.blend`。

## 早期机体设计方案库

[DesignVariants.blend](DesignVariants.blend)

V6.3 工程同时保存多代设计集合。用于回看硬表面造型、肩线和钻臂方案。

在 Blender 中按名称查找：

| 类型 | 名称 |
| --- | --- |
| 集合 | `V6_3_OREBUDDY07_ArmSimplifyToolBoost` |
| 集合 | `V5_OREBUDDY07_Blockout` |
| 集合 | `V2_Rig` |

归档来源为 `OREBUDDY07_V6_3_ArmSimplifyToolBoost.blend`。
