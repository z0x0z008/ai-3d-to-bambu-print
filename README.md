# ai-3d-to-bambu-print

把参考图 / 照片变成可上机 3D 打印文件的通用技能包。

## 这是什么

端到端流程：AI 图生 3D → 实尺寸网格 → 切片出工程文件与 gcode → 几何 / 切片 / 配置回读 / GUI 四层验证 → 真机首层附着判据。切片前可插入**朝向与支撑成本优化**：对候选朝向逐一试切比较，再定稿。

主流程与具体平台、切片器、运行时解耦，各后端可替换（Bambu Studio CLI 为已验证的参考实现）。适用于「云端 AI 网格 + 单色整体打印」；要求多色 AMS 分件、免胶快拆、卡扣装配时改走参数化建模路线。

## 安装

把本仓库的 `SKILL.md`、`INSTALL.md`、`references/` 放到技能目录下，保持目录名 `ai-3d-to-bambu-print` 不变：

```
<技能目录>/ai-3d-to-bambu-print/
├── SKILL.md
├── INSTALL.md
└── references/
    ├── portability.md
    ├── cloud-3d-generation.md
    ├── bambu-studio-cli.md
    ├── verification-and-pitfalls.md
    ├── orientation-and-support-cost.md
    └── first-layer-validation.md
```

用户级（全局）或项目级（仅当前工作区）二选一。技能在**会话启动时**加载，安装后需开新会话才生效。详见 `INSTALL.md`。

## 七阶段工作流

| 阶段 | 关键动作 | 核验点 |
|---|---|---|
| ① 参考图 | 最干净的正视 / 设定图作主输入，其余图人工核验轮廓与细节 | 多图「结合」靠分工 |
| ② AI 图生 3D | 主图提交生成服务，下载 STL / OBJ / GLB 与预览图 | 预览图与参考图关键特征一致 |
| ③ 几何处理 | 归一化网格缩放到实尺寸，Z 贴地归零；确定候选尺寸与候选朝向集合 | 尺寸、`manifold`、零件数、面数、NaN；朝向集合规则见 `orientation-and-support-cost.md` |
| ④ 切片烘焙 | 先对候选朝向逐一试切比较支撑成本，再对选定朝向正式重切；定位机型 / 工艺 / 耗材预设，切出工程文件 + gcode | 成功、返回码 0、无警告；保留各候选的「朝向与支撑成本比较」证据 |
| ⑤ 配置回读 | 反向读出配置，核对预设标识与参数 | 导出配置与工程内配置一致 |
| ⑥ GUI 复核 | 打开工程文件，确认工艺 / 耗材下拉框 | 窗口标题、下拉框显示 |
| ⑦ 真机首层附着 | 上机打印，观察首层（**待验证**） | 物理层，无文件可作证；按判据与模板回填 |

## 文档索引

- `SKILL.md` — 能力契约、授权检查点、决策树、七阶段工作流
- `INSTALL.md` — 安装层级、生效时机、前置依赖、快速自检、使用边界
- `references/portability.md` — 环境探测清单、五个后端替换点、移植与分发注意
- `references/cloud-3d-generation.md` — 某次实测的云端生成接口约束与调用
- `references/bambu-studio-cli.md` — 已验证切片后端：预设、CLI 参数、CLI/GUI 差异、GUI 退出自动保存防护
- `references/verification-and-pitfalls.md` — 四层验证清单、错误定位表、实测环境限制
- `references/orientation-and-support-cost.md` — 朝向与支撑成本优化：触发条件、CLI 变换参数、三类比较口径、选择规则、首层代价复核
- `references/first-layer-validation.md` — 阶段⑦打印前核对、合格判据、待填模板、回填规则

## 本次更新

- 新增 `references/orientation-and-support-cost.md`：把「朝向 / 尺寸 → 支撑成本」从穷举试错变成有判据的流程，含 60mm 四朝向实测表与三类指标口径
- `SKILL.md` 决策树增加三条分支：悬垂警告开 `tree(auto)` 仍不消失、支撑占比高或换摆放、推演只筛候选；③④ 核验点补朝向集合与试切证据；收尾补「主交付版本变更时更新有效版本索引并重绑阶段⑦判据」
- `bambu-studio-cli.md` 参数表补 `--rotate-x/-y/--rotate/--scale`，结果判定补 `Unsupported overhangs` 分支与 `feature_type_times.Support` 口径
- 前端触发描述（frontmatter）未改动

## 边界

- 图片外传到云端前须取得授权；AI 生成的是单一网格，没有零件与装配接口概念
- 阶段⑦属物理层，未打印时不得填写实测结果
- 用公式推演尺寸或朝向的收益只能筛候选，不作结论；工艺参数是绝对量，不随模型缩放
- `references/` 里带「实测」「本环境」字样的是案例记录，不是运行前提；换环境按 `portability.md` 重新探测
