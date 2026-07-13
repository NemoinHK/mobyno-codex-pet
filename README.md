# 摩比诺（Mobyno）— Codex v2 动态宠物

摩比诺是一只象牙白、木偶关节结构的小鲸。胸腹如微微开启的剧场舱门，内部藏着温暖的木质心核。角色灵感来自赫尔曼·麦尔维尔《白鲸记》中白鲸与人类执念的象征，以及卡洛·科洛迪《木偶奇遇记》中木偶被巨鲸吞入腹中的意象。

整体采用文学感的手绘玩具风：轮廓简洁，适合小尺寸动画；气质兼具深海般的幽暗执念与逃出生天的好奇心。画面不使用文字、阴影或分离特效。

![摩比诺动画总览](qa/contact-sheet.png)

## 规格

- 宠物 ID：`mobyno`
- 显示名称：`摩比诺（Mobyno）`
- Codex 精灵版本：`spriteVersionNumber: 2`
- 图集：8 × 11，共 88 个单元格
- 图集尺寸：1536 × 2288 px
- 单元格尺寸：192 × 208 px
- 文件格式：透明 WebP
- 标准动画：9 组
- 观看方向：16 个
- 未使用单元格：完全透明
- 透明像素隐藏 RGB 残留：0

## 标准动画

图集前 9 行依次包含：

1. `idle` — 待机
2. `running-right` — 向右奔跑
3. `running-left` — 向左奔跑
4. `waving` — 挥鳍
5. `jumping` — 跳跃
6. `failed` — 失败
7. `waiting` — 等待
8. `running` — 奔跑
9. `review` — 审阅

动画预览位于 [`qa/previews/`](qa/previews/)。

## 16 个观看方向

观看方向按顺时针排列：

- 第 10 行：N、NNE、NE、ENE、E、ESE、SE、SSE
- 第 11 行：S、SSW、SW、WSW、W、WNW、NW、NNW

![摩比诺方向检查](qa/direction-qa.png)

机器可读的方向映射见 [`qa/direction-map.json`](qa/direction-map.json)。

## 安装

将整个目录复制到：

```text
~/.codex/pets/mobyno
```

确保该目录至少包含：

```text
mobyno/
├── pet.json
└── spritesheet.webp
```

重新启动或刷新 Codex 后，在宠物选择界面选取“摩比诺（Mobyno）”。详细步骤见 [`INSTALL.md`](INSTALL.md)。

## 验证结果

最终图集已完成尺寸、网格、动画完整性、16 方向、透明背景、空白单元格和视觉一致性检查，未发现错误或警告。

- 完整 QA 报告：[`QA.md`](QA.md)
- 结构验证：[`qa/validation.json`](qa/validation.json)
- 视觉 QA：[`qa/visual-qa.json`](qa/visual-qa.json)
- 审阅结果：[`qa/review.json`](qa/review.json)
- 运行摘要：[`qa/run-summary.json`](qa/run-summary.json)
- 图集 SHA-256：`0795be3c91e8242e550984aa2714734b444135e61ad846ba5dba7e3efdac770d`

## 文件说明

- [`pet.json`](pet.json)：Codex 宠物清单
- [`spritesheet.webp`](spritesheet.webp)：最终透明动画图集
- [`INSTALL.md`](INSTALL.md)：安装说明
- [`QA.md`](QA.md)：验证摘要
- [`qa/`](qa/)：动画预览、方向图和机器可读验证资料

本仓库页面可直接提供给 ChatGPT 或其他能够读取公开网页的 AI，用于了解设计、规格、安装方式与验证结果。
