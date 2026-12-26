# Bambu Studio CLI：预设、切片与 GUI

> 适用范围：本文件是技能里**已验证的切片后端参考实现**。其它切片器按 `references/portability.md` 找等价命令；文中的三处差异、错误码、命令模板与失效模式仅对该 CLI 成立。

## 定位安装与预设

只扫 C 盘默认路径会漏掉自定义安装目录。**用注册表卸载项定位更可靠**：

```
HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*
HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*
HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*
```
筛 `DisplayName -match "Bambu"`，取 `InstallLocation` / `DisplayIcon`。

预设目录：
- 系统：`<AppData>\BambuStudio\system\BBL\{machine,process,filament}\*.json`
- 用户：`<AppData>\BambuStudio\user\<userId>\{process,filament}\*.json`

先读用户预设的 `inherits` 与 `compatible_printers` 判断机型，再用 `--help` / `--info` 确认 CLI 可用。

## CLI 与 GUI 的三处差异（高频失败源）

GUI 靠目录结构和 `inherits` 推断预设类型与机型；CLI 靠 JSON 里的显式字段。

| 现象 | 根因 | 修法 |
|---|---|---|
| `The input preset file is invalid and can not be parsed.` (`return_code: -5`) | 用户预设缺 `type` 字段 | 在工作区做副本，补 `"type": "process"` / `"type": "filament"` |
| `process not compatible with printer.` | 用户预设缺 `compatible_printers`，CLI 不做隐式机型推断 | 副本补 `compatible_printers`，值照抄其 `inherits` 指向的系统预设 |
| `Unable to open the file <name>.3mf.tmp` / `Failed exporting 3mf files.` (`return_code: -13`) | `--export-3mf` 传了绝对路径，CLI 拼 `.tmp` 时生成非法路径 | 只给纯文件名，配合 `--outputdir` |

**不要改动用户 AppData 里的原预设**：在工作区创建补齐副本，参数逐字照抄，仅补元数据字段。副本也是复现输入，交付时保留。

另：BambuStudio 预设**所有值都必须是字符串**。把 `wall_loops: 2` 写成数字会报 `invalid json type for <key>` 并跳过该字段（不致命，但会静默退回继承默认值）。数组字段仍是数组。一次加载多个 process 文件容易触发 `input preset file is invalid`，优先用「一个 machine + 一个合并后的 process」。

## 命令模板

```powershell
$exe      = "<InstallLocation>\bambu-studio.exe"
$machine  = "<system>\BBL\machine\<机型>.json"
$settings = "$machine;<workdir>\<补齐后的 process>.json"
$filaments= "<workdir>\<补齐后的 filament>.json"   # 或系统 filament 预设
$out      = "<workdir>\<输出目录>"                  # 用新目录，避免覆盖
& $exe --load-settings $settings `
       --load-filaments $filaments `
       --slice 0 `
       --export-3mf "<name>.3mf" `
       --outputdir $out `
       "<workdir>\<实尺寸>.stl" 2>&1 | Out-String
```

常用参数速查：

| 参数 | 用途 |
|---|---|
| `--slice 0` | 切所有盘 |
| `--export-3mf <file>` | 导出工程（纯文件名） |
| `--outputdir <dir>` | 产物目录，gcode / result.json / 3mf 都落这里 |
| `--info` | 输出模型尺寸、面数、`manifold`、零件数、体积；用于面数上界与热床占位 / 单位核对 |
| `--export-settings <json>` | 从 3mf / 当前工程导出完整配置，用于回读核验 |
| `--export-png 1` | 从 3mf 导出盘面预览图 |
| `--load-settings` / `--load-filaments` | 加载 process/machine 与耗材预设，多个用分号 |
| `--ensure-on-bed` | 模型部分低于平台时抬升 |
| `--rotate-x` / `--rotate-y` / `--rotate` | 导入时绕 X / Y / Z 轴旋转；±90 得躺姿、25–30° 得倾斜候选、绕 Z 旋转做对角摆放，配合朝向优化使用 |
| `--scale <factor>` | 等比缩放模型；先按机型 `printable_area` 热床占位与原始 bbox 一次算出因子并禁止连续多次缩放，缩小后须复核质量门槛（最薄处下界、关键细节逐层存在、首层本体铺满、壁圈数、`warning_message`），别只为省耗材压尺寸 |
| `--no-check` | 跳过有效性检查 |

## 切片结果判定

读 `<outputdir>/result.json`：

- `error_string: "Success"`、`return_code: 0` → 成功
- `warning_message` 含 `floating regions` → 开树状支撑重切，直到警告为空
- `warning_message` 含 `Unsupported overhangs ... could not get support` 且 `tree(auto)` 已开 → 改走尺寸 / 朝向优化，见 `references/orientation-and-support-cost.md`
- `sparse_infill_density` / `wall_loops` / `layer_height` → 确认目标工艺真的生效；缩小尺寸后重点核 `wall_loops` 在细长截面是否仍排得下（质量门槛）
- `sliced_plates[0].objects[0].bbox` → 阶段 ④ 复核含支撑/skirt 的实际占用，核对是否在 `printable_area` 扣「边缘低温区余量 + 悬垂面积粗估的支撑落脚预留」后的可用区域内（超界即否决该朝向候选，回退尺寸或换朝向重切），并据此复核平台占位比、单位量级与阶段 ③ 粗估偏差；阶段 ③ 只按裸模型 bbox 估占位
- `sliced_plates[0].feature_type_times.Support` → 支撑打印时间（秒），同批次候选相对比较；gcode 中 `; FEATURE: Support` 段累加 E 值可作支撑挤出量代理，但与头部 `total filament length` 有系数差，只用于排序。`filament_density = 0` 时 `used_g = 0.00`，不要拿克数当指标

gcode 头部 `CONFIG_BLOCK` 可直接核对 `printer_settings_id` / `print_settings_id` / `filament_settings_id` / `enable_support` / `support_type` 等。

**挤出路径核对（配置回读一致 ≠ 实际按配置挤出）**：按 `; FEATURE: <名称>` 分段累加段内 `G0`/`G1` 的 `E` 值，与 `CONFIG_BLOCK` 的 `wall_loops` / `sparse_infill_density` / `enable_support` 交叉核对（只有外壁无内壁、填充挤出接近 0、封闭内腔出现 Support 走线均为异常）。同一分段还可统计首层模型本体覆盖范围、以及首层 Support 段根部走线的 X / Y 分布（核对重心覆盖与单侧偏载）。特征名与阈值以本机产物为准，详细判据与修法见 `references/verification-and-pitfalls.md`。

`--export-png 1` 给的是盘面合成俯视图，用于判断占位与支撑布局，**不能替代 GUI Preview 逐层检查薄壁细节**。

## 用 GUI 打开工程

用户要求"用 Bambu Studio 打开"时：

- 分离式启动的子进程会在宿主命令结束后被沙箱回收（进程消失）
- 改用**前台阻塞调用 + 后台任务**保持宿主命令运行：
  `& <exe> "<file.3mf>" 2>&1 | Out-String`，以 `run_in_background` 启动
- 用窗口标题确认加载完成（如 `* <project> - BambuStudio`），`Responding = True`
- 标题前的 `*` 表示 GUI 认为有未保存改动

## GUI 退出自动保存会剥离内嵌 gcode（实测失效模式）

带 `*` 的工程在 GUI 退出时**会自动保存**，用户无需按任何保存键。实测宿主后台任务结束、Bambu Studio 退出后，3mf 从 32MB 缩到 7.3MB：解包确认 `Metadata/plate_1.gcode`（86.8MB）被剥离，`slice_info.config` 从 1921 缩到 205 字节。文件仍能打开，但已是没有切片结果的工程，直接上机会踩坑。

同源风险：`--export-png` / `--export-settings` 这类以 3mf 为输入的命令可能覆盖同目录 `result.json`（变成几百字节的导出结果），切片成功证据随之丢失。

防护与恢复：

- **给 GUI 打开副本，或打开前先备份 3mf**；不要只靠"提醒用户别按保存键"
- 退出后核对 3mf 体积；必要时解包确认 `Metadata/plate_1.gcode` 与 `Metadata/project_settings.config` 仍在，并用 `--export-settings` 回读预设标识
- 已损坏时，用原参数重切到**新目录**恢复，先验证内嵌 gcode 与配置一致，再按授权做覆盖整理；恢复前不覆盖、不删除任何现有文件
