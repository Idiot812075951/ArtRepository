# 吞星魔族 · 第一组紫色怪物

[返回总目录](../../README.md) · [打开 StarDevourers.blend](StarDevourers.blend)

在 `Star Devourers | 01` 场景从第 1 帧播放四只怪物的演示。时间轴为 1–512 帧，30 fps。选择对应骨架，在动作编辑器中切换单段动作或恢复连播。

| 怪物 | 骨架与网格 | 独立动作前缀 | 连播 |
| --- | --- | --- | --- |
| 啃星仔 | `Rig_Imp`、`SK_Imp` | `AS_Biped_` | `SHOW_Imp` |
| 疾影兽 | `Rig_Runner`、`SK_Runner` | `AS_Quadruped_` | `SHOW_Runner` |
| 晶甲兽 | `Rig_Crystal`、`SK_Crystal` | 优先 `AS_Crystal_`，其余用 `AS_Quadruped_` | `SHOW_Crystal` |
| 吞星大王 | `Rig_King`、`SK_King` | 优先 `AS_King_`，其余用 `AS_Biped_` | `SHOW_King` |

## 35 段独立动作

双足和四足各有 11 段基础动作。晶甲兽与吞星大王各有 6 段专属动作，吞星大王另有 `AS_King_Roar`。四条 `SHOW_` 连播单独保存，编辑独立动作不会自动更新连播。

| 演示内容 | 动作后缀与连播起始帧 |
| --- | --- |
| 待机、移动、攻击 | `Idle` 1、`Move` 59、`Attack` 150 |
| 受击、眩晕、击飞、落地 | `Hit` 191、`Stun` 210、`Airborne` 280、`Land` 305 |
| 倒地、躺地、起身 | `KnockDown` 328、`DownLoop` 348、`GetUp` 369 |
| 首领咆哮、死亡 | `Roar` 402、`Death` 462 |

用 `Display_` 空物体调整展示站位。`Color` 存放顶点底色，`Finish` 的 RGB 通道依次控制粗糙度、金属度和自发光强度。

归档来源为 `Monsters/StarDevourers/StarDevourers.blend`。
