# ai-3d-to-bambu-print

把参考图 / 照片变成可上机 3D 打印文件的通用技能包。

## 这是什么

端到端流程：AI 图生 3D → 实尺寸网格 → 切片出工程文件与 gcode → 几何 / 切片 / 配置回读 / GUI 四层验证。切片前可插入**尺寸质量门槛与朝向支撑成本优化**：先按质量定尺寸下界，再对候选朝向逐一试切、以支撑耗材最少定稿。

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
    └── orientation-and-support-cost.md
```

用户级（全局）或项目级（仅当前工作区）二选一。技能在**会话启动时**加载，安装后需开新会话才生效。详见 `INSTALL.md`。

## 六阶段工作流

| 阶段 | 关键动作 | 核验点 |
|---|---|---|
| ① 参考图 | 最干净的正视 / 设定图作主输入，其余图人工核验轮廓与细节 | 多图「结合」靠分工 |
| ② AI 图生 3D | 主图提交生成服务，下载 STL / OBJ / GLB 与预览图 | 预览图与参考图关键特征一致 |
| ③ 几何处理 | 归一化网格缩放到实尺寸，Z 贴地归零；按质量门槛确定候选尺寸下界与候选朝向集合 | 尺寸、`manifold`、零件数、面数、NaN；尺寸质量门槛与朝向集合规则见 `orientation-and-support-cost.md` |
| ④ 切片烘焙 | 先验证候选尺寸过质量门槛，再对候选朝向逐一试切、以支撑耗材最少定稿，最后正式重切；定位机型 / 工艺 / 耗材预设，切出工程文件 + gcode | 成功、返回码 0、无警告；保留各候选的「质量门槛 + 朝向支撑成本」对比证据 |
| ⑤ 配置回读 | 反向读出配置，核对预设标识与参数 | 导出配置与工程内配置一致 |
| ⑥ GUI 复核 | 打开工程文件，确认工艺 / 耗材下拉框 | 窗口标题、下拉框显示 |

## 文档索引

- `SKILL.md` — 能力契约、授权检查点、决策树、六阶段工作流
- `INSTALL.md` — 安装层级、生效时机、前置依赖、快速自检、使用边界
- `references/portability.md` — 环境探测清单、五个后端替换点、移植与分发注意
- `references/cloud-3d-generation.md` — 某次实测的云端生成接口约束与调用
- `references/bambu-studio-cli.md` — 已验证切片后端：预设、CLI 参数、CLI/GUI 差异、GUI 退出自动保存防护
- `references/verification-and-pitfalls.md` — 四层验证清单、错误定位表、实测环境限制
- `references/orientation-and-support-cost.md` — 尺寸质量门槛与朝向支撑成本优化：触发条件、CLI 变换参数、三类比较口径、两轮选择规则、首层代价复核

## 本次更新

把尺寸与朝向的决策规则明确为**「质量是前提，耗材是目标」**：

- `SKILL.md` 新增「两条硬判据」段与决策树「确定模型大小」分支；③④ 核验点、交付物清单、收尾条款同步补齐
- `references/orientation-and-support-cost.md` 新增「尺寸决策：质量为前提」章节（几何完整性、细节可分辨尺度、壁圈数、无新增警告四项可核验证据 + 回退规则）；比较口径明确 **Support E（支撑挤出量）为主判据**、Support 时间为校验；选择规则改为「先过门槛，再比耗材」两轮；对比表加「质量门槛」列；首层风险保留为观察项而非自动否决
- `verification-and-pitfalls.md` / `bambu-studio-cli.md` / `portability.md` / `cloud-3d-generation.md` / `INSTALL.md` 补质量门槛的核验点、错误定位与后端契约措辞
- 六阶段工作流与 frontmatter 触发描述未改动；交付仍止于文件 / 配置层可核验证据

## 边界

- 图片外传到云端前须取得授权；AI 生成的是单一网格，没有零件与装配接口概念
- 尺寸以打印质量为前提（质量门槛是否决式的），朝向以支撑耗材最少为标准（在合格候选内排序）；不得为省耗材压低尺寸
- 用公式推演尺寸或朝向的收益只能筛候选，不作结论；工艺参数是绝对量，不随模型缩放
- `references/` 里带「实测」「本环境」字样的是案例记录，不是运行前提；换环境按 `portability.md` 重新探测
