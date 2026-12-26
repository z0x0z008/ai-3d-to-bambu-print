# 安装与使用

## 这是什么

一份技能包：把参考图 / 照片变成可上机 3D 打印的文件（AI 图生 3D → 实尺寸网格 → 切片出工程文件与 gcode → 几何 / 切片 / 配置回读 / GUI 四层验证）。主流程与具体平台、切片器、运行时解耦，各后端可替换。

## 安装

把整个目录解压到技能目录下，**保持目录名与结构不变**：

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

两个可选层级：

| 层级 | 位置 | 作用范围 |
|---|---|---|
| 用户级 | 用户数据目录的 `.workbuddy/skills/` | 全局，所有工作区可用 |
| 项目级 | 当前工作区的 `.workbuddy/skills/` | 仅该工作区 |

若已存在同名技能目录，**不要直接覆盖**——先比对差异再决定，避免丢失本地改动。

## 生效时机

技能在**会话启动时**扫描加载，安装完不会立刻出现在当前会话。开一个新会话后，用包含「参考图做成手办」「切出 3mf / gcode」「复核工程文件配置」这类意图的话触发；带「分色、免胶快拆、AMS」的意图会落到参数化分色拆件路线，不是本技能。

## 前置依赖

先按 `references/portability.md` 做环境探测，确认：

- 有可用的图生 3D 能力（多数在云端，把图片外传前须取得授权）
- 有切片器及其 CLI；机型 / 喷嘴、工艺 / 耗材预设可读取
- 运行时（Python / PowerShell 等）与脚本执行策略可用

`references/bambu-studio-cli.md` 是**已验证的切片后端参考实现**，不是唯一选择；换切片器或换生成服务时按 `portability.md` 找等价命令，主流程不变。

## 快速自检

1. 切片器 CLI 能 `--help`、能读出模型尺寸
2. 机型预设的平台尺寸放得下实尺寸模型
3. 工艺 / 耗材预设能被 CLI 加载（不报 invalid / not compatible）
4. 能导出工程文件并确认内嵌 gcode 与配置齐全
5. 能从工程文件回读配置，与导出命令结果一致
6. 能读出机型 `printable_area`、bbox 与面数，按热床占位核对单位并判断面数是否在本机上界内

## 使用边界

- 要求多色 AMS 分件、免胶快拆、卡扣装配 → 参数化建模路线；AI 生成的是单一网格，没有零件与装配接口
- 要求纯本地、不上传任何图片 → 图生 3D 通常在云端，只能改本地建模
- 尺寸以打印质量为前提、朝向以支撑耗材最少为标准；两者都须落到实测切片产物，见 `references/orientation-and-support-cost.md`
- 四层文件 / 配置验证全绿 ≠ 打印成功：还须核对输入图可打印性、面数与单位、薄壁与底面、挤出路径、支撑根部贴板与展示面落点等否决式证据，源头不合格回 ①② 重做，见 `references/cloud-3d-generation.md` 与 `references/verification-and-pitfalls.md`
