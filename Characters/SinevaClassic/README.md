# 深蓝 · 重装反击手办塔

[返回总目录](../../README.md) · [打开 Sineva-Classic.blend](Sineva-Classic.blend) · [共用塔基](../../Environments/SharedPlinth/README.md)

这个工程收录 SimpleTD 的手办版。MineLearning 的原角色和套装动作见[深蓝](../Sineva/README.md)。

| 场景 | 动作 | 用途 |
| --- | --- | --- |
| 00 连续演示 | `A_SN_00_Showcase` | 1–696 帧，含背防、展盾、格挡和反击 |
| 01 普攻 | `A_Sineva_BasicAttack` | 1–28 帧循环，第 9 帧为 Attack 标记 |
| 02 姿势检查 | `POSE \| Sineva • Review` | 第 1、21、41、61、82、101 帧查看各姿势 |

场景 00 打开时停在第 390 帧，可查看右腰挂位、盾面编号和观察窗。选中骨架 `RIG | Sineva • Combat`，在动作编辑器搜索 `A_SN_`，可切换 18 段独立动作。骨架有 32 根骨骼，按 24 fps 播放。查看连播时切回 `A_SN_00_Showcase`。

| 状态 | 动作名 |
| --- | --- |
| 待机、普攻、背防 | `A_SN_Idle`、`A_SN_BasicAttack`、`A_SN_RearBlock` |
| 钩爪、刺网 | `A_SN_V`、`A_SN_G` |
| 展开与收起 | `A_SN_X_On`、`A_SN_X_Off` |
| 展盾期间 | `A_SN_X_Attack`、`A_SN_X_V`、`A_SN_X_G` |
| 回盾、格挡、持盾、盾击、收回 | `A_SN_X_Up`、`A_SN_X_Block`、`A_SN_X_Hold`、`A_SN_X_Bash`、`A_SN_X_Down` |
| 盾击追击、格挡反击、钩爪连招 | `A_SN_X_Bash_Attack`、`A_SN_X_Block_Bash_Attack`、`A_SN_X_V_Bash_Attack` |

持盾普攻、持盾 Q 和 W、格挡、盾击及三个连段都从 `A_SN_X_Hold` 起势，结束后回到举盾。动作名中的 G 对应 Q，V 对应 W，Bash 对应 E，X 对应 R。

| 场景 00 连播帧号 | 动作节点 |
| --- | --- |
| 222–282 | 展盾后持盾普攻，第 262 帧攻击 |
| 399–469 | 第 403 帧格挡，第 423 帧盾击，第 449 帧追击 |
| 487–576 | 持盾 W，第 518 帧收拢，第 530 帧盾击，第 556 帧追击 |
| 576–638 | 持盾 Q，第 605 帧离手，第 638 帧回稳 |
| 670–697 | 收盾回背，第 697 帧与循环首帧相同 |

归档来源为 `SinevaClassic/Sineva-Classic.blend`。
