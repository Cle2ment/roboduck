# MicroDuck HD1910M 开源完整性与 duck 实体复刻差距审查

> 审查对象：本地子模块 `microduck-hd1910m`，固定提交 `59d5117d2aa6428150d55250bb8c692b46d818f1`（2026-10-06，提交信息 “MicroDuck HD1910M native runtime, RL integration, deployment and APK release”）。
>
> 审查日期：2026-11-07。
>
> 审查方式：只读静态审查；逐文件阅读 README、docs、`robot_description`、`microduck`、`microduck_rl`、`microduck_app`、`radxa`、`scripts`、`sim`、`tests`；用 `git ls-files`、`git lfs ls-files`、`rg`、`nl`、`jq` 核对实际文件与行号；对 `docs/source_manifest.json` 用 Git blob 重新计算 SHA256；对官方外链做 HTTP/API 探测；对 6 张接线/装配图片做独立视觉观察。未运行大型训练、未构建 ARM64 包、未连接实机。

## 0. 结论

### 0.1 结论等级定义

本报告把“代码能跑”和“实体可复刻”分开评估，等级定义如下：

| 等级 | 定义 | 判定标准 |
| --- | --- | --- |
| 完整 | 独立第三方只依赖仓库公开内容，即可完成从零件采购/加工到整机装配、标定、部署和验收 | 机械源文件、BOM、电子/线束、固件/调试、标定、软件、验证、许可全部可执行且可复核 |
| 部分完整 | 某些层完整，但存在不可替代的缺口；可复现软件或改造现有实机，不能从零造出同型整机 | 至少一个关键层需要外部资料、反向工程或原厂支持 |
| 不完整 | 核心层（机械设计、BOM、电子、标定之一）缺失，且仓库内没有等价替代 | 不购买/借用原机就无法完成实体复刻，或无法安全地让实机运动 |

### 0.2 总判定

**对“从零复刻 duck 实体”：不完整。**

**对“复现/二次开发软件、控制与训练栈”：部分完整。**

**对“复现原始四个 ONNX 的训练权重”：不完整。**

项目实际开放的是**软件与控制层**：Rust 运行时、RL 训练环境、MuJoCo 仿真、URDF/STL 视觉模型、四个固定 ONNX、部署脚本和 APK 二进制。它**没有**开放 HD1910M 的机械设计源文件、BOM、电子/线束设计、舵机调试与固件版本、整机标定数据、App 源码和训练检查点。上游 Pollen Robotics 的 README 也明确把硬件指向购买链接：“Everything you need to run a Microduck is here. If you want one, get yours here.”（`microduck-hd1910m/microduck/README.md:25-30`）；注意该商品是上游自有 Microduck（XL330 方案），不是本仓库的 HD1910M 变体，引用它只说明“硬件不在代码仓库”这一惯例。

### 0.3 分场景结论

| 场景 | 结论 | 说明 |
| --- | --- | --- |
| A. 已有一台同型 HD1910M 实机，只想跑通软件 | 部分完整 | 可编译 `robotd`/`robotctl`/App 后端，使用四个 ONNX；但仍需自行完成 I²C4、串口别名、15 路舵机 ID/固件核对和本机标定；App 只有二进制 APK，没有源码 |
| B. 从零采购零件、加工、装配一台 HD1910M | 不完整 | 无 CAD 源文件、无 BOM、无装配/线束/电源图、无标定流程；URDF/MJCF 仍是上游 XL330 几何，不是 HD1910M 实机 |
| C. 复现四个 ONNX 的训练过程/权重 | 不完整 | 仓库明确说不含优化器、训练日志、W&B 数据和候选权重；ONNX 不能当 PPO 检查点续训（`microduck-hd1910m/docs/training.md:3-5`） |
| D. 商用再分发/二次销售 | 高风险，需单独授权 | 仓库无顶层 LICENSE；网格 STL 的上游许可为 CC BY-NC-SA 4.0；四个 ONNX 的上游固定版本未附 LICENSE |

### 0.4 关键发现（按影响排序）

1. **机械层没有可编辑源文件。** 仓库只有 STL 网格（`robot_description` 38 个、`microduck_rl` 资产 43 个、testbench 11 个，共 92 个），没有 STEP/IGES/F3D/FCStd/3MF/SCAD 等可编辑 CAD；`.part` 只是 Onshape 元数据，MJCF 注释中的 Onshape 文档链接匿名访问只落到登录页/API 403。
2. **没有 BOM。** README 只列了 5 类连接关系；可辨认的模块（D-SUN 降压、GY-BN008X、URT-2/CH343）没有精确型号、数量、供应商、线径、保险、连接器或电池型号。
3. **URDF/MJCF 不是 HD1910M 实机模型。** URDF 只有 14 个关节、0 个 `<inertial>`、0 个 `<collision>`，所有 `<limit effort="1">` 统一为固定值（未按实际舵机能力/限位填写），且没有嘴部关节；MJCF 仍用 `xl330` 网格和上游 “old CAD” 质量，只做了 45 g 电机质量修正。
4. **标定文件是只读示例，不是可用标定。** `radxa/installation.json` 的 `calibration_verified` 和 `imu_pose_verified` 均为 `false`，15 个关节的 `zero_ticks` 全是 2048；`configure.py` 在 `--allow-motion` 时强制拒绝该文件；仓库没有从零标定的工具或步骤。
5. **舵机固件/调试链未闭合。** 参数文件明确把 HD1910 的寄存器、P/D、电流/热模型、固件版本列为 unknown；`feetech.rs` 启动时只接受特定 mode-4 寄存器布局，不匹配就报 “unverified HD1910M mode-4 firmware/registers”；没有舵机 ID/波特率/模式设置工具或步骤。
6. **App 只有二进制。** `.gitignore` 排除 `microduck_app/web/` 与 `microduck_app/android/`；README 和 `release_validation.json` 都写明 App 源码未上传；APK 是内部调试签名。
7. **许可链不完整。** 仓库没有顶层 LICENSE；`THIRD_PARTY.md` 把 RL 基础工程及几何写成 Apache-2.0，但上游 `LICENSE-MODELS.md` 明确把 `.stl` 网格定为 CC BY-NC-SA 4.0；四个 ONNX 上游固定提交无 LICENSE；`duck_detect.rknn` 等二进制资产没有来源/许可说明。
8. **部署脚本与本地硬件不一致。** 本地是 Feetech HD1910M + BNO08x I²C4 + USB 串口；上游 `setup-board.sh` 仍假设 Dynamixel 总线 `/dev/ttyS2`，并明确说 IMU 走 Dynamixel 总线而不是 I²C；脚本不启用 I²C4，也没有 `/dev/hd1910-servo` 的 udev 规则。
9. **没有实机验收。** `docs/release_validation.json` 明确 `hardware_tested_this_release: false`；`docs/video_validation.json` 也是 `hardware: false`。现有验证是仿真/固定基座/软件协议，不是实机步态或安全验收。
10. **仓库自校验清单已漂移。** 708 个 manifest 条目中 707 个 Git blob 哈希匹配，`README.md` 不匹配；manifest 中的 README 哈希对应上一提交 `d63a5fe`，与当前 `59d5117` 不一致，和 `THIRD_PARTY.md:14` “发布提交及文件校验清单才是依据”的说法冲突。

## 1. 审查范围、方法与证据规则

### 1.1 范围

审查覆盖以下目录/文件：

- 顶层：`README.md`、`THIRD_PARTY.md`、`.gitignore`、`docs/`（含 `docs/images/`）。
- 机械/模型：`robot_description/`（URDF、38 个 STL、`servo_ids.json`）。
- 本地适配与模型：`radxa/`（`installation.json`、`reference_native.toml`、`reference_policy.py`、四个 ONNX 与 `manifest.json`）。
- 运行时：`microduck/`（Rust workspace、`duck-control`、`robotd`、`robotctl`、`deploy/`、`scripts/`、`docs/`）。
- 训练/仿真：`microduck_rl/`（`pyproject.toml`、`uv.lock`、`tasks/`、`actuator/`、`robot/`、`scripts/`、`tests/`）。
- App/部署：`microduck_app/`、`scripts/`、`sim/`、`tests/`。
- 验证记录：`docs/release_validation.json`、`docs/skill_validation.json`、`docs/video_validation.json`、`docs/source_manifest.json`。

### 1.2 方法

- 用 `git ls-files` 统计受控文件：**709 个**；仓库工作区约 **82 MB**。
- 用 `git lfs ls-files` 检查 LFS：无输出；无 `.gitattributes`；ONNX/STL/GIF 等大文件直接存放在 Git 中。
- 子模块：本子模块内部无 `.gitmodules`；父仓库把本目录作为子模块管理，不影响本报告。
- 用 `rg`、`nl`、`jq` 读取和定位；所有行号均对应上述固定提交。
- 用 `git show HEAD:<path>` 取 Git blob 重新计算 SHA256，避免 Windows `core.autocrlf=true` 造成的 CRLF 哈希误判。
- 用 GitHub API/HTTP 检查官方外链、release 资产、上游 LICENSE-MODELS 与 Onshape 文档可达性（2026-11-07）。
- 用独立视觉观察核对 6 张接线/装配图；报告中引用图片中可见的文字与自述，不把渲染图当成工程图。

### 1.3 证据标签

为严格区分“没找到”和“确实不存在”，本报告对每个缺口标注：

- `[仓库确认缺失]`：仓库受控文件、目录、清单中确实没有；可用 `git ls-files`/文件读取复核。
- `[文档未说明]`：仓库没有写，但不能据此断言物理上不存在（例如保险丝、线径、供应商）。
- `[待实机/外部验证]`：需要实物、厂商、上游仓库或第三方测量才能确认。
- `[推断]`：由已确认事实推出的高置信判断，报告中会说明推理链。

## 2. 仓库实际内容清单与证据

### 2.1 版本库与资产概况

| 项目 | 实际情况 | 证据 |
| --- | --- | --- |
| 提交 | `59d5117d2aa6428150d55250bb8c692b46d818f1` | `git log -1` |
| 受控文件 | 709 个 | `git ls-files \| wc -l` |
| 仓库大小 | 约 82 MB | `du -sh` |
| Git LFS | 未使用 | `git lfs ls-files` 无输出；无 `.gitattributes` |
| 子模块 | 子模块内部无 | 无 `.gitmodules` |
| 顶层 LICENSE | 无 | `git ls-files` 顶层只有 `README.md`、`THIRD_PARTY.md`、`.gitignore` |
| CI 工作流 | 无 | `git ls-files` 无 `.github/`；`microduck` 目录也没有被跟踪的 `.github/` |
| 代码规模 | 146 个 `.rs`，约 10.2 万行；186 个 `.py`；77 个测试路径；42 个 `.md` | `git ls-files` + `wc -l`（含 vendored/生成代码，仅作规模参考） |

### 2.2 各层内容清单

| 层 | 仓库内容 | 证据 | 完整度 |
| --- | --- | --- | --- |
| 机械设计 | `robot_description` 仅 38 个 STL 网格（全仓库 92 个）；无 STEP/IGES/FCStd/F3D/3MF/SCAD；无 2D 工程图 | `robot_description/meshes/`；`git ls-files` 扩展名筛查 | 参数化设计与工程图缺失；STL 的实机对应性和可打印装配未验证 |
| BOM/采购 | 无 BOM 文件；README 只列 5 类连接；图片可辨认部分模块 | `README.md:3,9-15`；`docs/images/01_overview.png`、`04_photo_imu_power.png`、`05_photo_usb_servo_camera.png` | 缺失 |
| 电子/线束 | 有接线表、实物照片、IMU 针脚、URT-2 端子说明；无原理图、线束图、保险/线径/电源预算 | `README.md:9-19`；图片自述“未进行实物通电验证”；无 schematic/harness 文件 | 部分 |
| 装配 | 有爆炸图/关节编号；无紧固件清单、扭矩、轴承压装、走线、公差 | `README.md:29-40`；`docs/images/gif_final_frame.png` 自述“URDF 原始几何 / 非拆装尺寸图” | 缺失（仅示意） |
| 舵机/固件 | 无舵机固件、无烧录工具、无 ID/波特率设置步骤；有寄存器校验代码 | `microduck/duck-control/src/feetech.rs:690-708`；`reference_hd1910_profile.json:92-100` | 缺失/高风险 |
| 控制运行时 | Rust `duck-control`、`robotd`、`robotctl`、`microduck_app/backend` | `microduck/` 目录；`microduck_app/backend/src/main.rs` | 部分完整（软件层） |
| 模型/策略 | 4 个 ONNX（各 776 KB），SHA256 全部匹配；无训练检查点 | `radxa/references/reference_runtime_20261005/`；`manifest.json`；本地 SHA 复算 | 可运行，不可复训 |
| 仿真 | MJCF 场景、资产、BAM/M6 配置、sim body server | `microduck_rl/src/mjlab_microduck/robot/microduck/`；`scripts/build_sim.py`、`run_sim.py` | 部分完整（几何非实机） |
| 训练 | mjlab/PPO 环境、任务注册、导出/发布代码、`uv.lock` | `microduck_rl/pyproject.toml`、`tasks/`、`scripts/` | 代码完整，权重/日志缺失 |
| App | 只有 Rust HTTP/WS 后端；无 Android/Web 源码；APK 二进制在 release | `.gitignore:27-28`；`README.md:97,145`；`docs/release_validation.json:38-44` | 缺失源码 |
| 部署 | 交叉编译、SSH 传输、配置生成、systemd 安装脚本 | `scripts/build.sh`、`deploy.py`、`configure.py`、`install_service.sh` | 部分（与本机硬件有偏差） |
| 标定 | 只有占位 `installation.json` 和离线分析脚本；无标定向导 | `radxa/installation.json:2-7,9-23`；`microduck_rl/scripts/calibrate_static_home.py:1-8` | 缺失 |
| 验证 | 软件测试、固定基座仿真、视频；无实机 | `docs/release_validation.json:3,18-20`；`docs/video_validation.json:2` | 部分（仅仿真） |
| 许可 | 两个 Apache-2.0 LICENSE；无顶层 LICENSE；缺 `LICENSE-MODELS.md` | `microduck/LICENSE`、`microduck_rl/LICENSE`；`THIRD_PARTY.md:7-14` | 不完整 |

### 2.3 四个 ONNX 的完整性

本地四个模型文件均存在，且与 `radxa/references/reference_runtime_20261005/manifest.json` 的 SHA256 全部一致：

- `hd1910_walk.onnx`：`5727b909d5ea1a0f9ff63bf4cea9707339dea6a522374c7a120da633605b923f`
- `hd1910_getup.onnx`：`c414f2bd84b0a79b89f0ba6997135eb45e4ecd9df9271ea989c237864027b2a3`
- `hd1910_pick.onnx`：`f34e990dda785e9a8c53890bdcd0f7f1d457592691fd3703f3776b48fb2d14b8`
- `hd1910_roulade.onnx`：`8adb1e6bc3f5eef751ce4edbf940f6d5a25fdec3ec4a798e1d9ca135c8248e97`

但 `manifest.json` 明确写的是 `"simulation_only": true`、`"weights_modified": false`，来源是 LuwuDynamics `xgoduck_runtime_arduino` 的固定提交；并记录 `"licensing": "No repository LICENSE found at pinned commit; local evaluation copy, redistribution rights not established."`（`radxa/references/reference_runtime_20261005/manifest.json:6,49-55`）。**文件完整不等于授权完整**。

### 2.4 链接、LFS、子模块与清单核查

| 检查项 | 结果 | 证据 |
| --- | --- | --- |
| README 相对链接/图片 | 全部存在 | 对 `README.md` 中所有相对链接和 `![]()` 图片做存在性检查，均解析到仓库文件 |
| GitHub Release 资产 | 存在 | `zhuoligetu123/microduck-hd1910m` 最新 release 含 APK、ARM64 tar.gz、视频/GIF；与 `Cle2ment/microduck-hd1910m` 同为 `59d5117` |
| Onshape CAD 链接 | 匿名不可取 | 登录页/API 403；见 A1 |
| Git LFS | 未使用 | `git lfs ls-files` 无输出；无 `.gitattributes` |
| 子模块 | 无（本子模块内） | 无 `.gitmodules` |
| 内容清单 | 漂移 | 708 条中 707 条匹配；`README.md` 与 manifest 不一致；见 B9 |

### 2.5 实机控制与安全现状

仓库确实有一套实机安全代码，不是“只有演示脚本”：

- `microduck/duck-control/src/safety.rs:14-30` 的模块说明列出：拒绝 NaN 目标、按执行器行程 clamp、命令 deadman、跌倒判定是报告而非规则、stop 不是 limp。
- `microduck/duck-control/src/feetech.rs:220-221` 以 10 Hz 轮询扭矩使能状态；`:953-963` 读取位置/温度/电压，位置越界或温度超过该 ID 的 `max_temp` 就报错；`:1039-1049` 写目标前逐关节检查固件限位。
- 但本地发布配置把两项保护关掉了：`radxa/reference_native.toml:37-41` 中 `battery_empty_shutdown = false`、`limp_fall = false`、`deadman_ms = 300`、`gain_limp = 200`。这意味着本发布不会因电池低电自动关机，也不会在跌倒时自动卸力；`gain_limp` 在 `limp_fall=false` 时实际不参与。
- 仓库没有硬件急停/断电开关的 BOM、接线或测试说明；软件 stop/deadman 不能替代物理急停。
- 没有实机测试记录（见 B5），因此这些安全路径在 HD1910M 实机上是否按预期工作，仍是 `[待实机/外部验证]`。

## 3. 端到端复刻链路覆盖矩阵

图例：**完整** = 仓库内可独立执行并复核；**部分** = 有可用材料但需外部补充/改造；**无** = 关键交付物缺失。

| 阶段 | 仓库覆盖 | 等级 | 主要证据 | 结论/缺口 |
| --- | --- | --- | --- | --- |
| 1. 机械设计 | 参考 STL 网格 + URDF | 无（有参考网格） | `robot_description/meshes/` 38 个 STL；无 STEP 等；`robot_walk.xml:2-3` 指向 Onshape；`replica_mass:10,13` 说 “old CAD XL330” | 缺少参数化源文件和工程图；无法确认现有 STL 与 HD1910M 实机装配相符，也没有支架、舵盘、轴承座的制造公差 |
| 2. 采购/BOM | README 连接表 + 部分实物照片 | 无 | `README.md:3,9-15`；`docs/images/01_overview.png`、`05_photo_usb_servo_camera.png` | 缺精确 SKU、数量、供应商、线材/连接器/紧固件/电池/相机 |
| 3. 加工/制造 | 只有 STL | 无 | `git ls-files` 无 CAD/工程图；无打印参数 | 无法确定材料、填充、方向、公差、后处理 |
| 4. 电子/线束/电源 | 接线表、针脚、URT-2 端子、照片 | 部分 | `README.md:11-15`；`01_overview.png` 的电源分支/警告；`04_photo_imu_power.png` 的针脚 | 无原理图、线束图、保险、线径、DC-DC 额定、电池连接器/充电器、接地/回流设计 |
| 5. 装配 | 爆炸图、ID 表 | 无 | `README.md:31-38`；`gif_final_frame.png` 自述 “URDF 原始几何 / 非拆装尺寸图” | 无紧固件/扭矩/压装/走线/干涉检查 |
| 6. 固件/烧录/舵机调试 | 有总线协议实现；无固件/烧录/调试工具 | 无/部分 | `feetech.rs:1-3,690-708`；`reference_hd1910_profile.json:92-100` | 不知道固件版本；不能设置 15 个 ID/波特率/mode/P-D；板端 OS 也未提供镜像 |
| 7. 模型/控制 | Rust 控制栈、四个 ONNX、仿真 | 部分 | `microduck/duck-control`、`robotd`；`radxa/reference_policy.py`；`microduck_rl` | 控制代码可用；模型几何/惯量/执行器参数不是实机；标定缺失 |
| 8. 部署 | 构建、SSH 传输、systemd | 部分 | `scripts/build.sh`、`deploy.py`、`install_service.sh`、`run_hardware.sh` | `setup-board.sh` 与本地 Feetech/I²C4 不匹配；无 udev；socket 路径与 `robotctl` 默认不一致 |
| 9. 标定 | 占位文件 + 离线分析 | 无 | `installation.json:2-7,9-23`；`configure.py:33-34`；`calibrate_static_home.py:1-8` | 没有 zero_ticks/方向/IMU 安装的测量与写入流程 |
| 10. 验证 | 软件测试、固定基座仿真、视频 | 部分 | `release_validation.json:3,18-20`；`video_validation.json:2` | 无实机走/停/跌倒/温升/电池验收；直行偏航等限制已自述 |

## 4. 缺口清单

### 4.1 阻塞实体复刻

#### A1. 机械 CAD 源文件与工程图

- **等级**：阻塞。
- **类型**：`[仓库确认缺失]` + `[推断]`（HD1910M 适配件没有源文件）。
- **已有证据**：
  - 全仓库只有 STL 网格（`robot_description/meshes/` 38 个；`microduck_rl` 资产 43 个；testbench 11 个，共 92 个）；`git ls-files` 没有任何 `.step`、`.stp`、`.iges`、`.f3d`、`.FCStd`、`.3mf`、`.scad` 文件，也没有 PDF/DXF/DWG 工程图。
  - MJCF 注释和 `config_mjcf_*.json` 指向同一个 Onshape 文档：`https://cad.onshape.com/documents/804927696f06d877f3f1803e/w/5b75db19292e71970de02dee/e/ef6e972847fec8d82570b35e`（`microduck_rl/src/mjlab_microduck/robot/microduck/robot_walk.xml:2-3`）。
  - `.part` 文件只是 Onshape 元数据（`documentId`、`elementId`、`partId`），不是几何：`microduck_rl/src/mjlab_microduck/robot/microduck/assets/trunk_base.part:3-11`。
  - `replica_mass_20261002.json` 明确写 “Assume old CAD used XL330 nominal 18 g”“Keep CAD aggregate inertias plus existing 45g motor correction”（`microduck_rl/src/mjlab_microduck/actuator/replica_mass_20261002.json:10,13`），说明现有 CAD 是上游 XL330 版本，不是 HD1910M 的机械适配。
- **缺什么**：
  - 可编辑的整机 CAD（STEP 或可共享的 Onshape 文档），至少包含：机身、左右腿、踝、颈/头、嘴、HD1910M 舵机支架、舵盘/连杆、轴承座、电池仓、相机/IMU 支架。
  - 2D 工程图：关键配合尺寸、孔位、公差、轴承压装、舵机轴与舵盘配合、打印/加工说明。
  - 装配爆炸图对应的零件编号和紧固件清单。
- **影响**：STL 可以作为打印或网格编辑的起点，但仓库没有证明这些网格就是 HD1910M 实机的可装配制造版本，也没有给出配合、公差和工艺；因此无法仅凭仓库确认打印件能与真实舵机、轴承和紧固件匹配。要得到可维护、可修改、可验收的复刻设计，仍需取得源设计，或对原机和现有网格进行反向测绘与实装验证。
- **需要补充的可交付物/渠道**：
  - `cad/` 下的 STEP + 2D PDF/DXF；或作者将 Onshape 文档设为可复制/可导出，并给出版本号。
  - 通过本仓库作者/Onshape 文档所有者获取；若涉及上游 Pollen 设计，注意上游网格为 CC BY-NC-SA 4.0（见 B7），商用需单独授权。
- **外链核查**：该 Onshape URL 匿名访问返回登录页，API `GET /api/documents/<id>` 返回 403（2026-11-07 检查）。不能据此断言文档不存在，但**不能作为公开可复制的 CAD 源**。`[待外部验证]`

#### A2. BOM/采购规格

- **等级**：阻塞。
- **类型**：`[仓库确认缺失]` + `[文档未说明]`。
- **已有证据**：
  - README 只给出顶层选型：“Radxa ZERO 3W + 飞特 HD1910M ×15 + BNO08x”（`README.md:3`）和 5 类连接（`README.md:9-15`）。
  - 图片可辨认：D-SUN 降压模块、GY-BN008X IMU、URT-2/CH343 转接板、15 路 HD1910M 舵机、22-Pin/0.5 mm FPC 相机（`docs/images/01_overview.png`、`04_photo_imu_power.png`、`05_photo_usb_servo_camera.png`）。
  - `replica_mass_20261002.json:3-8` 给出部分数量：大轴承 10 个（3.7 g/个，腿 8、头 roll 2）、小轴承 2 个（1.8 g/个，每踝 1）、Radxa ZERO 3W 裸板 20 g、背部电池 110 g。
  - 舵机参数文件给出型号 `HD-1910-C001`、15 个、尺寸 34×20×23 mm、质量 21 g、7.4 V 等（`reference_hd1910_profile.json:2-21`）。
  - 没有任何 BOM/采购清单文件；`git ls-files` 无 `bom`、`hardware`、`sourcing`、`supplier` 等文件。
- **缺什么**：
  - 精确 SKU/数量/供应商/替代料：Radxa ZERO 3W 的 RAM/eMMC/无线版本；15 个 HD1910M（型号命名还有 `HD1910M` 与 `HD-1910-C001` 的差异，需确认同一 SKU）；URT-2/CH343 转接板；GY-BN008X 具体板型；相机模组型号与 FPC 长度/方向；DC-DC 模块型号与额定电流；电池型号/插头/充电器；保险丝/开关；轴承型号（仅 “22×16×4” 等尺寸）；螺丝/螺母/铜柱/线材/端子。
  - 电源预算：15 个舵机的堵转/额定电流、线径、连接器额定、地线回流路径、保险规格。仓库没有给出这些计算。
- **影响**：采购结果不可重复；容易买到不同固件/不同尺寸的舵机或不同相机；电源/线束规格不足会导致掉电、过流、舵机损坏。
- **需要补充的可交付物/渠道**：
  - `BOM.csv`（位号/名称/型号/数量/供应商/单价/替代料/关键参数）+ `power-budget.md`。
  - 供应商：Feetech 官方或其授权代理（HD-1910-C001 数据表）、Radxa/Armbian 官方、相机/IMU 模块厂商；具体链接需作者提供，仓库当前没有。

#### A3. 加工与装配工艺

- **等级**：阻塞。
- **类型**：`[仓库确认缺失]` + `[文档未说明]`。
- **已有证据**：
  - 只有 STL；没有打印材料、填充率、层高、支撑、方向、后处理、螺纹嵌入、公差配合。
  - `docs/images/gif_final_frame.png` 的页脚自述 “URDF 原始几何 / 非拆装尺寸图”，且图中没有紧固件、扭矩、装配顺序。
  - README 只有舵机 ID 表和 “按图对齐连杆和机身” 的说明（`README.md:31-48`），没有扭矩、螺丝规格、轴承压装、线束走向。
- **缺什么**：
  - 装配手册：零件编号、装配顺序、螺丝规格/数量/扭矩、轴承/舵盘压装、线束固定、左右件区分、相机/IMU 安装方向。
  - 制造文件：3MF/STL 分件、打印参数、材料（PLA/PETG/尼龙等）、加工公差、表面处理。
- **影响**：即使买到零件，装配一致性和关节间隙不可控；轴承/舵机轴配合错误会直接损坏零件。
- **需要补充的可交付物/渠道**：
  - `assembly/`：分步图文 + 扭矩表 + 打印配置（如 Prusa/Orca 工程文件）。
  - 由作者提供实际装配记录；或购买原机后反向测量，但会引入测量误差。`[待实机/外部验证]`

#### A4. 整机标定（关节零位、方向、IMU 安装）

- **等级**：阻塞。
- **类型**：`[仓库确认缺失]` + `[文档未说明]`。
- **已有证据**：
  - `radxa/installation.json:2-7`：`"calibration_verified": false`、`"imu_pose_verified": false`、`"purpose": "Read-only wiring/mapping example. Use the device's verified calibration for motion."`
  - 15 个关节的 `zero_ticks` 全部是 2048，`direction` 只有 ±1 的示例值（`radxa/installation.json:9-23`）。
  - `scripts/configure.py:33-34`：只要 `--allow-motion` 且两个 verified 标志不为 true，就直接报错 “Use the actual verified device calibration; example is read-only”。
  - `microduck_rl/scripts/calibrate_static_home.py:1-8` 明确说：“Loaded position errors are validation residuals, NOT encoder zero corrections… This one pose cannot identify PD, friction, inertia, dynamic delay or mechanical offsets.”
  - 没有标定向导、没有“如何测量 zero_ticks”的步骤、没有写入 `installation.json` 的工具（仓库强调不自动写 EEPROM）。
- **缺什么**：
  - 每关节 zero_ticks 的测量方法（工装/治具、参考姿态、允许误差、重复性判据）。
  - 方向判定方法（正方向、符号、与 URDF 轴一致）。
  - IMU 安装四元数/基向量的测量与验证方法（`imu_mount_wxyz` 当前是示例值）。
  - 标定结果写入格式、版本管理、换舵机/换 IMU 后的重标流程。
- **影响**：没有可用标定就不能安全使能；错误的 zero_ticks/方向会让 HOME 姿态瞬间顶到限位或跌倒。
- **需要补充的可交付物/渠道**：
  - `calibration/` 工装说明 + `calibrate_installation.py`（只写 JSON，不自动写 EEPROM）+ 验收记录模板。
  - 以实机测量为准；仓库现有的 `static_home_20261004/reference.json` 是研究记录，不是标定文件（其 `applied_encoder_offset_rad` 全 0，且 `limits` 明确说“one loaded pose cannot identify zero”）。

#### A5. 舵机固件、ID/波特率/模式调试

- **等级**：阻塞（至少高风险；没有它无法让 15 个舵机按预期应答）。
- **类型**：`[文档未说明]` + `[待实机/外部验证]`。
- **已有证据**：
  - `reference_hd1910_profile.json:5`：`"status": "datasheet_based_provisional_NOT_calibrated"`。
  - 同文件 `:92-100` 的 `unknown` 列表明确列出：“HD1910-specific register addresses, encodings and firmware revision”“Mode 4 P/D defaults…”“Mode 4 current limit behavior…”“End-to-end command/readback latency…”。
  - `microduck/duck-control/src/feetech.rs:690-708` 在启动时读取 40 字节配置，校验 `row[0] == 3`、`row[1]` 范围、`row[2..5] == [0,10,31]`、`row[5] == id`、`row[8] != 0`、`row[30] == 1`、`row[33] == 4`，不匹配就报 “ID {id}: unverified HD1910M mode-4 firmware/registers”。
  - 仓库没有舵机 ID/波特率设置工具、没有厂商配置软件说明、没有固件版本要求；`reference_hd1910_profile.json:27-29` 只说默认 1 Mbps、默认 ID 1。
- **缺什么**：
  - 明确的舵机固件版本/批次要求，以及“如何把 15 个舵机设成 ID 1..15、1 Mbps、mode 4、正确 P/D/限位”的步骤。
  - 厂商调试工具/命令（Feetech 官方工具或串口协议脚本），以及失败排查（不同批次寄存器差异）。
- **影响**：新买的舵机默认 ID 全是 1，直接接总线会地址冲突；固件/寄存器不匹配会被运行时拒绝；无法判断是硬件、固件还是配置问题。
- **需要补充的可交付物/渠道**：
  - `servo-commissioning.md` + 设置脚本（只写 ID/波特率/模式，谨慎处理 EEPROM）。
  - Feetech 官方数据表/配置工具；仓库内的 `HD-1910-C001` 数据表 A/0（2026-09-07）未附文件或 URL。

#### A6. 电子/线束/电源设计

- **等级**：阻塞（安全相关）。
- **类型**：`[文档未说明]` + `[仓库确认缺失]`。
- **已有证据**：
  - README 接线表给出：IMU 针脚 1/6/27/28、舵机 USB-C2→URT-2、舵机电源 7.4–8.4 V→V1+/G−、主板 5 V→针脚 4/GND 9、相机 22-Pin CSI（`README.md:9-15`）。
  - 图片进一步给出：D-SUN 降压、GY-BN008X 的 PS1=PS0=0、URT-2 下排 3 针 SCS/TTL、15 路菊花链、电源从电源处分支共地（`01_overview.png`、`04_photo_imu_power.png`、`05_photo_usb_servo_camera.png`）。
  - 图片自述 “未进行实物通电验证”（`01_overview.png` 页脚），说明连作者也未把该接线作为已通电验证的方案。
  - 仓库没有原理图、线束图、保险丝、开关、线径、连接器型号、DC-DC 额定电流、电池保护/充电器、地回流分析。
  - 电池信息不一致：代码注释写 “NP-F550, 2S Li-ion”（`microduck/duck-control/src/model.rs:107-112`），而 URDF/MJCF 网格名是 `np_f970`（`robot_description/meshes/np_f970.stl`；`replica_mass:10`）。
- **缺什么**：
  - 原理图/接线表（含连接器针序、线色、线径、保险、开关、接地拓扑）。
  - 电源预算与热设计：15 舵机峰值/持续电流、DC-DC 额定、电池放电能力、线损、连接器降额。
  - 电池型号/插头/充电器/低压 cutoff 的实际配置。
- **影响**：电源/地线设计不当会导致掉电、复位、舵机过流、IMU 受扰；没有保险/开关会增加起火/损坏风险。
- **需要补充的可交付物/渠道**：
  - `electronics/`：原理图 PDF、harness 图、BOM 连接器、power-budget.xlsx。
  - 由作者提供实际线束照片/测量；或按实物反向绘制。`[待实机/外部验证]`

### 4.2 高风险（不一定立即阻塞，但会导致复刻失败/返工/不可维护）

#### B1. URDF/MJCF 不是 HD1910M 实机模型

- **等级**：高。
- **类型**：`[仓库确认缺失]` + `[推断]`。
- **已有证据**：
  - `robot_description/microduck.urdf` 共 760 行：`<joint` 14 个、`<inertial>` 0 个、`<collision>` 0 个、`<limit>` 14 个且全部 `effort="1" velocity="20"`，这组统一值未按 HD1910 实际能力/限位填写；没有 `mouth` 关节（`grep -c` 结果；`robot_description/microduck.urdf:132-760`）。
  - 15 个舵机 ID 中有 `mouth`（`robot_description/servo_ids.json:18`），但 URDF 只有 14 个关节。
  - MJCF 使用 `mesh="xl330"` 共 15 处（`robot_walk.xml:96-223` 等），并包含 `pcb__raspberry_pi_zero_2_w`、`elec_rpi_robot_hat_pcb` 等上游电子件网格（`robot_walk.xml:483-539`）。
  - `replica_mass_20261002.json:10,13` 明确说原 CAD 是 XL330，质量策略是 “CAD aggregate inertias plus existing 45g motor correction”。
  - 舵机参数文件给出的 HD1910 尺寸是 34×20×23 mm（`reference_hd1910_profile.json:11-15`）；而 `xl330.stl` 的轴对齐包围盒约 29×20×34 mm（本次用二进制 STL 顶点复算，仅作尺寸差异佐证）。
  - README 却把 `robot_description` 描述为 “三视图对应 URDF、网格和舵机编号数据”（`README.md:141`）。
- **缺什么**：
  - 按 HD1910M 实机重建的 URDF/MJCF：15 个关节（含嘴）、真实连杆几何、碰撞体、惯量/质心、关节限位、舵机实际尺寸与安装位置。
  - 实测整机质量/质心/惯量，替换 “XL330 + 45 g 修正” 的名义值。
- **影响**：仿真中的碰撞、惯量、关节限位与实机不一致；用该 URDF 做的零位三视图/监控姿态可能误导装配；策略在仿真里学到的接触/动力学与实机有差距。
- **需要补充**：`robot_description/as-built/`：HD1910M 网格 + 15 关节 URDF + MJCF + 质量/惯量测量记录。
- **备注**：URDF 无 `<inertial>`/`<collision>` 这一点是**确认缺失**；“与实机不一致”是**高置信推断**，依据是网格名、质量修正说明和尺寸差异。

#### B2. 执行器辨识参数为空/外部参考

- **等级**：高。
- **类型**：`[仓库确认缺失]` + `[待实机/外部验证]`。
- **已有证据**：
  - `microduck_rl/config/hd1910_identification.json:4-13`：`status` 为 “physical gains and drivetrain identification pending; not a trained model”，`stiffness_nm_per_rad`、`damping_nm_s_per_rad`、`armature_kg_m2`、`frictionloss_nm`、`viscous_damping_nm_s_per_rad`、`delay_steps` 全部 `null`。
  - `reference_hd1910_profile.json:92-100` 列出 8 类 unknown，包括寄存器、P/D、电流限制、热包络、转子惯量、摩擦、延迟、每关节零位/COM/惯量、8.4 V 性能、编码器位置。
  - `static_home_20261004/simulation.json` 的 `hardware_parameters_identified` 为 `false`。
- **影响**：BAM/M6 参数是外部参考/数据表近似，不是本机辨识；sim2real 的增益、摩擦、延迟和热行为不可信；训练出的步态迁移到实机需要重新调参。
- **需要补充**：台架辨识报告（阶跃/正弦/自由摆/堵转/温升），输出可用的 `hd1910_identification.json` 与证据。

#### B3. 部署脚本与本地硬件不匹配

- **等级**：高（接近阻塞）。
- **类型**：`[仓库确认缺失]` + `[文档未说明]`。
- **已有证据**：
  - `microduck/scripts/setup-board.sh:108-111` 明确写：“our IMU rides the Dynamixel bus rather than I²C”，只启用 `uart2-m0`，不启用 I²C4。
  - `microduck/deploy/robotd.toml:15-19` 仍把总线写成 `/dev/ttyS2`（Dynamixel/IMU 板共用）。
  - 本地实际配置是 Feetech：`scripts/configure.py:36-38` 写 `imu_bus='/dev/i2c-4'`、`imu_address=75`、`port` 默认 `/dev/hd1910-servo`、`servo_gain_profile='reference_runtime'`。
  - README 只说 “先启用板端 I²C4，并确认运行用户有串口/I²C 权限”（`README.md:116`），没有给命令；仓库没有 `/dev/hd1910-servo` 的 udev 规则（`rg` 全仓库只找到 README/`configure.py` 的引用）。README 提供 `--port /dev/serial/by-id/...` 作为绕过，但仍需用户自己找到稳定路径。
  - 本地 `run_hardware.sh` 只启动 `robotd` + `microduck-app-server`，不启动 `configd`/`btd`/`mediad`/`padd`/`tofd`；`build.sh` 也只构建 `robotd`、`robotctl`、App 后端（`scripts/build.sh:15-19`）。相机只在 README 接线表出现，本发布没有构建/启动 `mediad`，因此相机流不在该运行时内。
- **影响**：新板按仓库脚本走会得到 Dynamixel 配置，无法打开 Feetech 总线/IMU；用户必须手工改 I²C4、串口别名和权限，容易失败。
- **需要补充**：
  - 面向 HD1910M 的 `setup-hd1910.sh`：启用 I²C4、安装 udev 规则（`/dev/hd1910-servo`）、设置 `robot` 组串口/I²C 权限、安装 ONNX Runtime、验证 `/dev/i2c-4` 与串口。
  - 或提供预配置的板端镜像/首次启动脚本。

#### B4. `robotctl` 默认 socket 与本地运行脚本不一致

- **等级**：中/高（影响诊断和验收）。
- **类型**：`[仓库确认缺失]` + `[推断]`。
- **已有证据**：
  - `scripts/run_hardware.sh:13,21` 把 `robotd` socket 设为 `$ROOT/local/robotd.sock`。
  - `microduck/robotctl/src/main.rs:82-85` 的 `--robot-socket` 默认是 `/run/robotd.sock`；`duck-ipc-proto/src/lib.rs:320` 也是 `/run/robotd.sock`。
  - 仓库没有文档说明本地运行时要用 `robotctl --robot-socket local/robotd.sock`；README 也没有把 `robotctl health` 作为本地验收步骤。
- **影响**：按上游 cheatsheet 运行 `robotctl health`/`monitor` 会连不上本地 `robotd`，看起来像“服务没起来”；增加复刻调试成本。
- **需要补充**：统一 socket 路径，或在 `run_hardware.sh`/README 中显式传 `--robot-socket`，并加一条启动后健康检查。

#### B5. 没有实机验证

- **等级**：高。
- **类型**：`[仓库确认缺失]` + `[待实机/外部验证]`。
- **已有证据**：
  - `docs/release_validation.json:3`：`"hardware_tested_this_release": false`；`:18-20`：`physical_hardware: false`、`gait_qualified: false`。
  - `docs/video_validation.json:2`：`"hardware": false`；`:42-47` 的仿真直行记录 `mean_body_vx_m_s=0.242`、`yaw_change_deg=-163.98`，即明显偏航。
  - `docs/skill_validation.json:32`：`"hardware": false`。
  - README 自己写 “仍有直行偏航，拾取回稳待完善，嘴部仅显示动画”“不能据此宣称实机或全工况验收”（`README.md:76`）。
- **影响**：无法证明实机步态、停止、跌倒保护、温升、电池续航；本轮可核验的验收记录是仿真/固定基座/视频，不是实机测试记录。
- **需要补充**：实机验收报告：测试场地、初态、命令、持续时间、失败次数、急停、温度/电压、视频原始文件与日志。

#### B6. App 源码、签名与后端安全

- **等级**：高（影响可用性/可维护性，不阻塞基础控制）。
- **类型**：`[仓库确认缺失]` + `[文档未说明]`。
- **已有证据**：
  - `.gitignore:27-28` 排除 `/microduck_app/web/`、`/microduck_app/android/`。
  - `README.md:97`：“只有 API 后端，无浏览器版 App 源码”；`README.md:145`：“App/Android 源码均不上传”。
  - `docs/release_validation.json:38-44`：APK 包名 `com.microduck.control`、版本 `0.1.2`、`"source_uploaded": false`、`"internal debug-signed build"`。
  - `microduck_app/backend/src/main.rs:395-402`：非 loopback 绑定且无 token 时，只有设置 `MICRODUCK_APP_ALLOW_OPEN_LAN=1` 才允许；`run_hardware.sh:14-16` 恰好设置了该变量并 `unset MICRODUCK_APP_TOKEN`。
  - `main.rs:428-433` 的静态目录默认 `../web/dist`，但仓库没有 `microduck_app/web/`。
- **影响**：不能从源码重建/审计 App；不能生成生产签名；默认 LAN 控制无鉴权，只适合可信网络；浏览器端无 UI。
- **需要补充**：Android/Web 源码、签名与发布流程、API 文档；或明确只支持 APK 二进制并给出安全部署边界。

#### B7. 许可证与第三方资产授权不完整

- **等级**：高（法律/再分发）。
- **类型**：`[仓库确认缺失]` + `[文档未说明]`。
- **已有证据**：
  - 顶层没有 LICENSE；`git ls-files` 只有 `microduck/LICENSE`、`microduck_rl/LICENSE`、`microduck/tof/vendor/LICENSE.txt`。
  - `THIRD_PARTY.md:7-14` 声称 Rust 基础工程和 RL 基础工程及几何是 Apache-2.0；但上游 `microduck_rl` 的 `LICENSE-MODELS.md` 明确把 `src/mjlab_microduck/robot/microduck/assets/*.stl` 和 `xl330_test_bench/assets/*.stl` 定为 **CC BY-NC-SA 4.0**，其余 MJCF XML、`config_mjcf_*.json`、`.part` 为 Apache-2.0（`https://github.com/pollen-robotics/microduck_rl/blob/develop/LICENSE-MODELS.md`）。
  - 本地快照没有 `LICENSE-MODELS.md`；`microduck_rl/README.md` 也没有上游的 License 段落（上游 develop README 第 268-275 行）。
  - 上游 `microduck_rl` README（main，`https://github.com/pollen-robotics/microduck_rl/blob/main/README.md`）另称 “Hardware design files are licensed under Creative Commons BY-SA-NC”，但本次核查时上游两个仓库的树中没有跟踪硬件设计文件，本地也没有；这句话不能替代实际的 CAD/BOM 交付。注意它与 `LICENSE-MODELS.md` 的 “CC BY-NC-SA 4.0” 措辞不完全一致，商用前需向权利人确认具体适用范围。
  - 四个 ONNX 的 `manifest.json:49-55` 明确写没有找到上游 LICENSE，再分发/商用权利未确立。
  - `microduck/duck-detect/models/duck_detect.rknn`、`microduck/robotctl/assets/duck.bin` 等二进制资产没有来源/许可说明；`THIRD_PARTY.md` 未覆盖。
- **影响**：仓库整体不能被视为一个统一许可的开源项目；商用/再分发网格和权重有明确风险；下游无法判断哪些文件可用。
- **需要补充**：
  - 顶层 `LICENSE`（明确本项目集成层/脚本/后端/文档的许可）。
  - `LICENSE-MODELS.md` + 逐资产清单（STL、URDF、MJCF、ONNX、RKNN、音频、图片、视频、APK）。
  - 四个 ONNX 的上游授权证明或替换为可再分发权重；商用需单独联系权利人。

#### B8. 文档与代码仍残留上游 Dynamixel/XL330 假设

- **等级**：中/高（误导调试）。
- **类型**：`[文档未说明]` + `[推断]`。
- **已有证据**：
  - `microduck/duck-control/src/model.rs:14-19` 仍写 “Dynamixel IDs”，ID 为 20-34；而实际 `installation.json` 是 1-15。
  - `microduck/duck-control/src/bus.rs:1-13` 标题 “The Dynamixel bus”，描述 `rustypot` XL330。
  - `microduck/docs/design/robotd-design.md:251-258` 讲 XL330 的 EEPROM `return_delay_time/baud_rate/pwm_slope/shutdown`。
  - `microduck_rl/src/mjlab_microduck/publish/manifest.py:28` 的 `ROBOT` 元数据仍写 `"servos": "xl330"`。
  - `microduck/deploy/robotd.toml:15-19` 仍写 `/dev/ttyS2`。
  - 本地实际代码 `feetech.rs:1-3` 才是 HD1910M/FT-SCS；`reference_native.toml` 用 `feetech:`。
- **影响**：维护者/复刻者可能按上游文档去改 Dynamixel 寄存器或接 `/dev/ttyS2`，与本地硬件不符；发布自定义策略时元数据也可能不匹配。
- **需要补充**：把本地 HD1910M 路径与上游保留路径明确分层（例如 `docs/hd1910m/` 与 “upstream legacy” 标注），更新 `publish` 元数据，或在 README 增加“哪些文档不适用于 HD1910M”的清单。

#### B9. `docs/source_manifest.json` 已漂移

- **等级**：中/高（可追溯性）。
- **类型**：`[仓库确认缺失]`（指清单与当前提交不一致）。
- **已有证据**：
  - `docs/source_manifest.json:3` 记录 `README.md` 的 SHA256 为 `c5f1e0ad...`。
  - 本次对 708 个 manifest 条目按 `git show HEAD:<path>` 重新计算：707 个匹配，`README.md` 不匹配；`c5f1e0ad...` 对应上一提交 `d63a5fe` 的 README，而当前提交是 `59d5117`。
  - `THIRD_PARTY.md:14` 说 “发布提交及文件校验清单才是本次集成快照的依据”。
- **影响**：仓库自带的完整性清单不能证明当前发布；对供应链/复现审计是硬伤。
- **需要补充**：重新生成 manifest，并在 CI 或 `scripts/audit_release.py` 中加“manifest 必须与 HEAD 一致”的检查。

#### B10. 没有 CI 工作流

- **等级**：中。
- **类型**：`[仓库确认缺失]`。
- **已有证据**：
  - `git ls-files` 无 `.github/`；`microduck/README.md:20` 仍引用上游 CI badge；`microduck/CONTRIBUTING.md` 描述 CI 行为。
  - `microduck/scripts/board-test.sh`、`systemd-test.sh`、`dev-push.sh` 等存在，但没有可执行的 workflow 定义。
- **影响**：无法从快照复现发布构建/测试矩阵；“测试通过”只能依赖作者自述。
- **需要补充**：GitHub Actions/GitLab CI 或一个本地 `make check`/`just` 入口，覆盖 Rust 测试、Python 协议测试、模型 SHA、manifest 校验、ARM64 交叉编译。

#### B11. 安全默认值与硬件急停未闭环

- **等级**：高（实机安全）。
- **类型**：`[文档未说明]` + `[待实机/外部验证]`。
- **已有证据**：
  - 安全代码存在：`safety.rs:14-30`、`feetech.rs:220-221,953-963,1039-1049`（见 2.5）。
  - 本地配置关闭了两项保护：`radxa/reference_native.toml:37-41` 的 `battery_empty_shutdown=false`、`limp_fall=false`；`gain_limp=200` 在 `limp_fall=false` 时不生效。
  - README 没有硬件急停/断电开关的接线、BOM 或测试方法；没有实机安全验收记录（`release_validation.json:3`）。
- **影响**：低电不会自动关机，跌倒不会自动卸力；调试/首次运动时若只依赖软件 stop，风险高于有物理急停的方案。
- **需要补充**：安全需求/风险分析、推荐配置、物理急停或可触及断电开关、跌倒/低电/过温的实机测试记录。

#### B12. 拾取/嘴部功能仍是实验性

- **等级**：中/高（功能承诺）。
- **类型**：`[文档未说明]` + `[待实机/外部验证]`。
- **已有证据**：
  - `README.md:129`：`hd1910_pick.onnx` 是 “实验功能，非抓取成功保证”。
  - `README.md:76`：“嘴部仅显示动画”；`README.md:133`：嘴是独立第 15 路，不在 14 维 RL 动作内。
  - 没有抓取力/电流闭环、抓取成功判据或嘴部机构 BOM/装配说明。
- **影响**：“拾取”更接近预设动作演示，不是可复现的抓取功能；复刻者不应把 `pick.onnx` 当作抓取保证。
- **需要补充**：嘴部机构 CAD/BOM、舵机连杆、软颚材料、抓取测试协议（物体尺寸/重量/成功率）。

### 4.3 体验/工程改善（不阻塞复刻）

#### C1. 视觉纹理与材质

- **类型**：`[文档未说明]`。
- **现状**：URDF 只用 `<material><color rgba=...>`，MJCF 用 `material rgba`；没有纹理贴图。`release_validation.json:45-49` 只验证 70 个视觉网格引用可解析。
- **影响**：渲染/演示够用，但不影响实体；若要做高保真数字孪生，需要纹理/材质。
- **建议**：提供可选 `textures/` 与 PBR 材质；不列为复刻阻塞。

#### C2. 可选配件（轮子/滚筒/球）未纳入主模型

- **类型**：`[文档未说明]`。
- **现状**：`microduck_rl` 资产有 `rim.stl`、`tire.stl`、`roller_blade.stl`，`robot_description/meshes` 没有；README 只讲行走/拾取/起身/翻滚，没有滚筒配件装配说明。
- **影响**：主复刻不需要；若要做“ rollers”模式，缺装配/控制说明。
- **建议**：单独 `accessories/` 文档与 BOM。

#### C3. App 使用与 API 文档

- **类型**：`[文档未说明]`。
- **现状**：README 只给 APK 下载和 `http://IP:38880`；后端有 `/ws`、`/api/health`、`/api/discover`，但没有 API schema/示例；发现端口 38882/38890 未文档化。
- **影响**：第三方无法可靠写客户端；只能依赖 APK。
- **建议**：OpenAPI/AsyncAPI 或 `docs/app-api.md` + 示例客户端。

#### C4. 多语言与文档结构

- **类型**：`[文档未说明]`。
- **现状**：顶层中文 README + 上游英文 docs 混排；`microduck/docs` 29 个文件主要是上游英文，且部分与本地硬件不符。
- **影响**：复刻者容易读错路径/总线；建议增加 `docs/hd1910m/` 索引，标注“适用于本地/仅上游”。

#### C5. 大文件与仓库体积

- **类型**：`[文档未说明]`。
- **现状**：82 MB，ONNX/STL/GIF 直接入库，无 LFS；`docs/images/app_preview.gif` 6.7 MB、`mujoco_preview.gif` 7.4 MB。
- **影响**：克隆慢，但不是复刻阻塞；Release 资产已另存。
- **建议**：可选 LFS 或把演示 GIF 仅放 Release。

## 5. 从零复刻最低补充包

以下“最低补充包”按“没有它就无法完成实体复刻/安全运动”排序。不是要求全部由作者提供；也可通过购买原机、厂商资料或第三方测量补齐，但必须可复核。

| 编号 | 交付物 | 最低内容 | 验收方式 | 建议来源 |
| --- | --- | --- | --- | --- |
| M1 | 整机 CAD 包 | STEP/可复制 Onshape + 2D 工程图 + 分件 STL/3MF；含 HD1910M 支架/舵盘/轴承座/头嘴/电池仓/相机/IMU 支架 | 关键孔位/配合尺寸可测量；装配无干涉 | 作者/Onshape 所有者；注意 CC BY-NC-SA |
| M2 | BOM | 型号/数量/供应商/替代料/关键参数；含 15 舵机、Radxa 版本、URT-2、IMU、相机、DC-DC、电池/充电器、轴承、紧固件、线材/端子、保险/开关 | 按 BOM 可 100% 采购；到货型号与固件一致 | 作者 + 厂商/代理 |
| M3 | 装配/制造包 | 装配顺序、螺丝规格/扭矩、轴承压装、走线、打印材料/填充/方向/公差 | 按文档可重复装配；关节全行程无干涉 | 作者实装记录 |
| M4 | 电子/线束包 | 原理图、harness 图、针序/线色/线径、接地/回流、电源预算、保险/开关、DC-DC 额定 | 通电前评审；空载/负载电压、温升在设定范围 | 作者 + 硬件工程师复核 |
| M5 | 舵机调试包 | 固件版本要求、ID 1..15/1 Mbps/mode 4/P-D/限位设置步骤、厂商工具或脚本 | 15 个 ID 全部应答；寄存器校验通过；无 alarm | Feetech 官方/作者 |
| M6 | 标定包 | zero_ticks/方向测量工装与步骤、IMU 安装测量、`installation.json` 生成/校验工具、重标流程 | `calibration_verified=true`、`imu_pose_verified=true`；`configure.py --allow-motion` 成功；三点复测一致 | 作者 + 实机测量 |
| M7 | as-built 模型包 | HD1910M 15 关节 URDF/MJCF，含碰撞/惯量/质心/限位；实测质量/COM | 模型尺寸与实机卡尺/称重一致；仿真 HOME 与实机 HOME 对齐 | 作者 + 实测 |
| M8 | 部署包 | 板端 OS 镜像或 `setup-hd1910.sh`：I2C4、udev `/dev/hd1910-servo`、权限、ONNX Runtime、服务 unit；`robotctl --robot-socket` 说明 | 新板一条命令起来；`robotctl health` 通过；重启后仍可用 | 作者 |
| M9 | 验证包 | 实机测试报告：走/停/急停/跌倒/起身/翻滚/拾取、温度/电压、失败统计、原始日志/视频 | 按报告可复现；明确失败边界 | 作者/复刻者 |
| M10 | 许可包 | 顶层 LICENSE、`LICENSE-MODELS.md`、逐资产清单、ONNX 授权证明 | 法务/再分发审查通过 | 作者/权利人 |

## 6. 推荐复刻顺序与验收门槛

### 6.1 顺序

1. **先取得参考实物或完整测量数据**：没有 CAD 的情况下，先买一台同型机/借机，测量整机尺寸、关节轴线、舵机安装孔、质量/质心；否则 M1/M7 无法可靠补齐。
2. **采购与来料检验**：按 M2 采购；先确认 15 个舵机的型号、固件、ID 设置能力；确认 Radxa 版本、URT-2、IMU、相机、DC-DC、电池。
3. **机械加工/打印 + 干装配**：按 M1/M3 做零件；先不装电，检查关节全行程、轴承配合、左右件、嘴部开合。
4. **电气/线束台架**：按 M4 做线束；先空载测 5 V/7.4 V，再逐个舵机/IMU 上电；确认共地、保险、急停/断电方式。
5. **单总线/IMU bring-up**：只读模式扫描 15 个 ID、1 Mbps、mode 4、限位/温度；确认 `/dev/i2c-4` 读到 BNO08x，重力模长约 1 g。
6. **标定**：按 M6 测 zero_ticks/方向/IMU 安装；生成 `installation.json`；先用只读模式验证 `q = direction × (ticks − zero_ticks) × 2π/4096`。
7. **整机装配与安全静态测试**：装壳/走线；确认 HOME 姿态不顶限位、急停/断电可用、舵机温度/电流正常。
8. **软件部署**：按 M8 在新板部署；先 `configure.py` 不带 `--allow-motion`，确认只读健康；再带 `--allow-motion`。
9. **仿真对照**：用 `scripts/build_sim.py`/`run_sim.py` 跑同一 HOME/命令，比较关节符号、限位、观测维度；确认仿真不是“另一个机器人”。
10. **实机低幅度测试**：吊架/软垫上先试 HOME、单关节、停止；再低速走/转向；最后才做起身/翻滚/拾取。
11. **验收记录**：按 M9 记录；把失败边界写回 README，不把一次成功样本当全工况保证。

### 6.2 建议验收门槛

这些门槛是**建议**，仓库当前没有提供；数值阈值应由作者/硬件工程师按实际舵机、电源和场地确定，不能凭空猜测。

| 阶段 | 门槛 |
| --- | --- |
| G0 参考测量 | 整机尺寸、关节轴线、质量/质心记录完整；与 URDF/MJCF 对齐 |
| G1 采购 | BOM 100% 到货；15 个舵机型号/固件/批次一致；关键连接器/线材规格匹配 |
| G2 机械 | 全行程无干涉；轴承/舵盘压装到位；左右件/嘴部动作正常；紧固件按扭矩表 |
| G3 电气 | 7.4–8.4 V 总线在负载下不跌落超出设定；5 V 稳定；保险/开关/急停有效；无异常温升 |
| G4 总线/IMU | 15 个 ID 全部应答 1 Mbps/mode 4；限位/温度可读；无 alarm；IMU 重力模长≈1 g、姿态方向正确 |
| G5 标定 | `calibration_verified=true`、`imu_pose_verified=true`；`configure.py --allow-motion` 成功；三点复测 zero 误差在设定范围 |
| G6 控制 | HOME 平滑进入并保持 ≥60 s；stop 保持；deadman 生效；无 NaN/超限；`robotctl health` 通过（注意 socket） |
| G7 步态 | 软垫/吊架下低速前进/后退/侧移/转向；急停有效；记录偏航/跌倒；无过热/过流 |
| G8 技能 | 起身/翻滚/拾取仅在软垫、有人看护下测试；记录成功率和失败初态；不宣称全工况 |
| G9 复现 | 全新 clone 可 `build.sh native`、跑协议测试、模型 SHA 校验；manifest 与 HEAD 一致 |
| G10 App/网络 | APK 可连接；LAN 控制有 token 或明确可信网络边界；无未授权控制 |

## 7. 该项目实际开放的是哪一层

**开放的是“软件 + 控制 + 训练 + 仿真 + 视觉模型”层，不是“可制造硬件”层。**

具体来说：

- **开放/可复现**：Rust 控制栈（`duck-control`、`robotd`、`robotctl`）、App 后端、RL 训练环境（mjlab/PPO）、MuJoCo 场景、四个 ONNX、部署脚本、URDF/STL 视觉模型、部分接线说明。
- **不开放/不可复现**：HD1910M 机械 CAD、BOM、电子/线束/电源设计、舵机固件/调试、整机标定、App 源码、训练检查点/日志、实机验证报告、完整许可。
- **因此**：它更像“围绕一台已存在/需外购的 HD1910M 机器人做的软件集成快照”，而不是一个从零件到整机的 open-hardware 项目。上游 Pollen README 的 “get yours here” 也印证硬件是产品而非仓库交付物（`microduck-hd1910m/microduck/README.md:29-30`）；但需注意上游卖的是 XL330 版 Microduck，不是本地 HD1910M 变体，不能把两者混为一谈。

## 8. 来源索引

### 8.1 本地来源（相对主仓库根目录）

- `microduck-hd1910m/README.md`：接线、舵机 ID、URDF 零位、HOME、APK、编译/部署、模型与源码范围；关键行 3、9-19、21-27、31-48、54-56、74-76、82-97、99-118、122-145。
- `microduck-hd1910m/THIRD_PARTY.md`：来源与许可边界；关键行 7-14。
- `microduck-hd1910m/.gitignore`：ONNX 例外与 App 源码排除；14-15、27-28。
- `microduck-hd1910m/docs/training.md`：训练不可复现说明；3-5、31-33。
- `microduck-hd1910m/docs/release_validation.json`：无实机、APK 源码未上传、URDF 验证；3、18-20、38-44、45-49、120-126。
- `microduck-hd1910m/docs/skill_validation.json`：起身/翻滚单样本；17-33。
- `microduck-hd1910m/docs/video_validation.json`：仿真、直行偏航；2、42-47。
- `microduck-hd1910m/docs/source_manifest.json`：README 哈希漂移；3。
- `microduck-hd1910m/robot_description/microduck.urdf`：14 关节、无惯量/碰撞、统一固定限位值；2-760（关键 132-137、753-759）。
- `microduck-hd1910m/robot_description/servo_ids.json`：15 个 ID（含 mouth）；1-20。
- `microduck-hd1910m/robot_description/meshes/`：38 个 STL；无 CAD。
- `microduck-hd1910m/radxa/installation.json`：占位标定；2-7、9-23。
- `microduck-hd1910m/radxa/reference_native.toml`：四模型路径、控制/安全；1-41。
- `microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json`：模型来源/许可/仿真限制；6、8-16、49-55。
- `microduck-hd1910m/microduck/README.md`：上游软件层定位与购买硬件；25-30。
- `microduck-hd1910m/microduck/duck-control/src/feetech.rs`：HD1910 模式 4、寄存器校验、温度/电压/限位；1-3、220-221、690-708、953-963、1039-1049。
- `microduck-hd1910m/microduck/duck-control/src/safety.rs`：NaN/clamp/deadman/fall 安全层；14-30。
- `microduck-hd1910m/microduck/duck-control/src/model.rs`：Dynamixel ID/电池注释；14-19、107-112。
- `microduck-hd1910m/microduck/duck-control/src/bus.rs`：Dynamixel 总线标题；1-13。
- `microduck-hd1910m/microduck/docs/design/robotd-design.md`：XL330 EEPROM 说明；251-258。
- `microduck-hd1910m/microduck/deploy/robotd.toml`：`/dev/ttyS2`；15-19。
- `microduck-hd1910m/microduck/scripts/setup-board.sh`：Dynamixel/无 I²C4；108-111。
- `microduck-hd1910m/microduck/robotctl/src/main.rs`：默认 `/run/robotd.sock`；82-85。
- `microduck-hd1910m/microduck_app/backend/src/main.rs`：绑定/token/静态目录；395-402、428-433。
- `microduck-hd1910m/scripts/build.sh`：只构建 robotd/robotctl/App 后端；15-19。
- `microduck-hd1910m/scripts/configure.py`：只读/标定拒绝/I²C4；33-39。
- `microduck-hd1910m/scripts/deploy.py`：模型检查、排除 installation.json；26-28、34。
- `microduck-hd1910m/scripts/run_hardware.sh`：socket/无 token LAN；13-16、21-24。
- `microduck-hd1910m/scripts/package.sh`：发布包内容；6-8。
- `microduck-hd1910m/scripts/audit_release.py`：manifest 生成与排除规则；18、24、37。
- `microduck-hd1910m/microduck_rl/README.md`：四个固定 ONNX、非续训检查点、验收边界；3、31、33-35。
- `microduck-hd1910m/microduck_rl/pyproject.toml`：依赖、Python 3.12、`uv.lock`、BAM git 源；16-38、88-106。
- `microduck-hd1910m/microduck_rl/config/hd1910_identification.json`：辨识字段为 null；4-13。
- `microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json`：HD1910 数据表/unknown；5、11-15、92-100。
- `microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/replica_mass_20261002.json`：XL330 old CAD/45 g 修正；3-13。
- `microduck-hd1910m/microduck_rl/src/mjlab_microduck/robot/microduck/robot_walk.xml`：Onshape 链接、惯量、碰撞；2-3、86、164。
- `microduck-hd1910m/microduck_rl/src/mjlab_microduck/robot/microduck/assets/*.part`：Onshape 元数据；`trunk_base.part:3-11`。
- `microduck-hd1910m/microduck_rl/src/mjlab_microduck/publish/manifest.py`：`servos: xl330`；28。
- `microduck-hd1910m/microduck_rl/scripts/calibrate_static_home.py`：不是零位修正；1-8。
- `microduck-hd1910m/docs/images/01_overview.png`：接线总图；页脚自述“未进行实物通电验证”。
- `microduck-hd1910m/docs/images/04_photo_imu_power.png`：IMU/电源实物接线；针脚/PS1=PS0=0/共地警告。
- `microduck-hd1910m/docs/images/05_photo_usb_servo_camera.png`：URT-2/舵机/相机；V1/G、SCS/TTL、22-Pin CSI。
- `microduck-hd1910m/docs/images/gif_final_frame.png`：爆炸图；页脚“URDF 原始几何 / 非拆装尺寸图”。
- `microduck-hd1910m/docs/images/URDF零位三视图.png`：q=0 静态参考，无尺寸。
- `microduck-hd1910m/docs/images/HOME三视图.png`：ONNX default_joint_pos 的 HOME，无装配信息。

### 8.2 官方/外部来源（2026-11-07 核查）

- Pollen Robotics `microduck`：`https://github.com/pollen-robotics/microduck`；README 明确软件层与购买硬件（本地副本 `microduck/README.md:25-30`）。
- Pollen Robotics `microduck_rl`：`https://github.com/pollen-robotics/microduck_rl`；默认分支 `develop`，Apache-2.0。
- 上游模型许可：`https://github.com/pollen-robotics/microduck_rl/blob/develop/LICENSE-MODELS.md`；`.stl` 为 CC BY-NC-SA 4.0，MJCF/config/`.part` 为 Apache-2.0。
- 四个 ONNX 来源：`https://github.com/LuwuDynamics/xgoduck_runtime_arduino/tree/8cdbbd84710d856581982c9eaf0d5e2970666232/python`；固定提交；本地 `manifest.json` 记录该提交无 LICENSE。
- Onshape 文档（MJCF 注释）：`https://cad.onshape.com/documents/804927696f06d877f3f1803e/w/5b75db19292e71970de02dee/e/ef6e972847fec8d82570b35e`；匿名访问落到登录页，API 403，不能作为公开 CAD 源。
- Release 资产：`https://github.com/zhuoligetu123/microduck-hd1910m/releases/latest`；APK、ARM64 tar.gz、视频/GIF 存在；仓库与 `Cle2ment/microduck-hd1910m` 同为提交 `59d5117`。
- Armbian Radxa Zero 3 镜像说明：`https://www.armbian.com/radxa-zero-3/`（上游 `microduck/docs/robot/install-dev.md:17` 引用）。
- Pollen 产品页（可选背景）：`https://pollen-robotics.com/microduck/`；页面把软件栈标为 Apache-2.0，硬件作为商品销售；本地 HD1910M 是不同执行器方案，不能直接等同于该商品。

## 9. 限制说明

1. **静态审查**：本次没有运行 `cargo build/test`、`uv sync`、训练、ARM64 交叉编译或任何实机测试；`docs/release_validation.json` 的测试结论是作者自报，未独立复跑。
2. **“缺失”含义**：`[仓库确认缺失]` 只表示在固定提交的受控文件中没有找到；不排除作者本地工作区、Onshape 账户、私有 release 或未上传资料中存在。`[文档未说明]` 不等于物理上不存在。
3. **图片证据**：接线/装配图由独立视觉观察读取；报告只引用可见文字和结构。图片本身自述 “未进行实物通电验证”，因此不能把图当作已通电验证的接线方案。
4. **CAD 可达性**：Onshape 文档匿名访问返回登录页/API 403；无法确认其内容是否已更新为 HD1910M，也无法确认授权。`[待外部验证]`
5. **模型/权重**：四个 ONNX 的 SHA256 与本地清单一致；但没有独立验证其来源仓库的授权，也没有复跑推理精度/实机效果。
6. **成本/性能**：本报告不估算 BOM 成本、续航、力矩裕度、步态速度或兼容性；这些需要实测/报价。报告中的尺寸/质量数字仅来自仓库参数或文件复算，并已标注。
7. **行号**：所有本地行号对应 `59d5117`；上游行号对应 2026-11-07 的 `develop`/`main` 页面，未来可能变化。
8. **Windows 行尾**：审查环境 `core.autocrlf=true`；哈希校验使用 `git show HEAD:<path>` 的 blob，避免 CRLF 误判。`README.md` 的 manifest 漂移是真实内容差异，不是行尾问题。
