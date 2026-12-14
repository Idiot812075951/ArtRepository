# 德莱厄斯 · 原皮手办塔

[返回总目录](../../README.md) · [打开 Darius-Actions.blend](Darius-Actions.blend) · [共用塔基](../../Environments/SharedPlinth/README.md)

在主场景选中 `Armature`，从第 1 帧播放 `PREVIEW_All_Five`。时间轴为 1–243 帧，30 fps。角色网格为 `SK_Darius_Classic`，24 根骨骼中包含披风控制骨和拖尾挂点 `fx_edge`、`fx_hook`。

| 动作 | 动作编辑器中的名称 | 连播帧 | 关键帧（连播） |
| --- | --- | --- | --- |
| 普攻 | `A_Darius_Attack` | 1–28 | 13 命中 |
| Q 大杀四方 | `A_Darius_Q_Decimate` | 39–87 | 61 起转，67 命中 |
| W 致残打击 | `A_Darius_W_CripplingStrike` | 98–133 | 102 强化，116 命中 |
| E 无情铁手 | `A_Darius_E_Apprehend` | 144–174 | 155 钩住，157 回拉，161 到位 |
| R 诺克萨斯断头台 | `A_Darius_R_Guillotine` | 185–234 | 192 起跳，210 命中，211 落地 |

单段动作均从第 1 帧开始。要编辑流血标记，在右上角切换到 `Darius | Bleed • 流血标记` 场景。`SM_DariusBleed` 是每层的血滴，`SM_DariusCrest` 是满层斧徽。

主场景取自 `DariusClassic/Runtime/Darius-Actions.blend`，标记场景取自同目录的 `Darius-Bleed.blend`。两个场景都保存在本工程中。
