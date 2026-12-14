# 深蓝 · 重装反击手办塔

[返回总目录](../../README.md) · [打开 Sineva-Classic.blend](Sineva-Classic.blend) · [共用塔基](../../Environments/SharedPlinth/README.md)

这个工程收录 SimpleTD 的手办版。MineLearning 的原角色和套装动作见[深蓝](../Sineva/README.md)。

| 场景 | 动作 | 用途 |
| --- | --- | --- |
| 00 连续演示 | `A_SN_00_Showcase` | 1–696 帧，含背防、展盾、格挡和反击 |
| 01 普攻 | `A_Sineva_BasicAttack` | 1–28 帧循环，第 9 帧为 Attack 标记 |
| 02 姿势检查 | `POSE \| Sineva • Review` | 第 1、21、41、61、82、101 帧查看各姿势 |

在场景 00 选中 `RIG | Sineva • Combat`，在动作编辑器切换 15 段独立动作。骨架有 32 根骨骼，按 24 fps 播放。查看盾面编号和观察窗可跳到连播第 399 帧，盾击命中在第 427 帧。

| 状态 | 动作名 |
| --- | --- |
| 待机、普攻、背防 | `A_SN_Idle`、`A_SN_BasicAttack`、`A_SN_RearBlock` |
| 钩爪、刺网 | `A_SN_V`、`A_SN_G` |
| 展开与收起 | `A_SN_X_On`、`A_SN_X_Off` |
| 展盾期间 | `A_SN_X_Attack`、`A_SN_X_V`、`A_SN_X_G` |
| 回盾、格挡、持盾、盾击、收回 | `A_SN_X_Up`、`A_SN_X_Block`、`A_SN_X_Hold`、`A_SN_X_Bash`、`A_SN_X_Down` |

归档来源为 `SinevaClassic/Sineva-Classic.blend`。
