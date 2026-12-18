# Microduck：Pollen 原方案 vs HD1910M 方案技术对比

> **固定版本**
> - Pollen 上游：`microduck-pollenrobotics` @ `da34a2212ae12eddfd73d0dfbf924f291aaf1dc9`（workspace `0.18.9`，2026-11-06）
> - HD1910M：`microduck-hd1910m` @ `59d5117d2aa6428150d55250bb8c692b46d818f1`（2026-10-06）
> - 范围：只比较这两个子模块的代码、配置、文档与可验证的一手资料；不修改任何子模块。
>
> **证据口径**
> - `[事实]`：仓库代码、配置、文档或可复算数据直接支持。
> - `[推断]`：由多处事实组合得出，未由仓库显式声明。
> - `[未确认]`：仓库没有足够证据，或需要实机/外部资料才能确认。
> - 文中路径均相对主仓库根；行号为该固定提交下的行号。
> - 下文 **HD** = `microduck-hd1910m` 方案；**Pollen** = `microduck-pollenrobotics` 上游方案。
> - 只有一手数值才给数字；仓库没有的价格、续航、实测步速、整机尺寸/重量一律标“未公开/无法确认”。

---

## 0. 结论摘要

1. **这不是“新一代 duck”对“旧一代 duck”。** 两者共享同一套 alpha 机械/运动学平台：15 个关节、相同关节名与限位、相同外壳/连杆网格来源；HD1910M 主要是**执行器与电子架构的替换**，不是新构型。`[事实]`（`microduck-hd1910m/robot_description/microduck.urdf:42,485,539` 仍引用 `xl330.stl`、`elec_rpi_robot_hat_pcb.stl`、`pcb__raspberry_pi_zero_2_w.stl`；关节名/限位与 Pollen MJCF 一致）
2. **HD1910M 的软件基线是 Pollen `microduck 0.10.0` 的分叉快照，不是 0.18.9。** 它的 `microduck-hd1910m/microduck/Cargo.toml` 声明 `0.10.0`，而当前上游是 `0.18.9`。因此要区分两类缺失：**一类是 0.11–0.18.9 才进入上游的能力（如遥测、复发策略、双层配置等，属版本漂移）**；**另一类是 0.10 已有源码但本发布不构建的能力（如 OTA、BLE、媒体、ToF、padd 等，属发布裁剪）**。两者都不能简单记成“HD1910M 的设计创新/主动删除”。`[事实/推断]`（`microduck-hd1910m/microduck/Cargo.toml:72`；`microduck-pollenrobotics/Cargo.toml:83`；`microduck-hd1910m/THIRD_PARTY.md:14` 明确说导出工作区含未提交修改、不能仅凭上游 HEAD 重建）
3. **HD1910M 的真正技术贡献是“执行器层重写 + 策略契约门禁 + 显式标定/只读默认”，而不是新步态算法。** 四个部署 ONNX 来自 LuwuDynamics `xgoduck_runtime_arduino`，BAM M6 参数来自外部 `hd1910_rl`，底盘/观测契约来自 Pollen；仓库内的新实现是 FT-SCS 原生驱动、BNO085 I2C/SH-2 接入、按模型 HOME/哈希/关节顺序的加载校验，以及一个 Rust App 后端。`[事实]`
4. **HD1910M 在执行器数据表指标上有优势：** HD-1910-C001 数据表转录为 21 g、34×20×23 mm、320:1、4096 计数、4.0–8.4 V、7.4 V 堵转 1.47 N·m；以 Robotis 官方 XL330-M288 为参照，后者为 18 g、20×34×26 mm、288.4:1、4096 计数、3.7–6.0 V、6.0 V 堵转 0.60 N·m。按 6.0 V 同压比较，HD1910M 的数据表堵转约为 XL330-M288 的 2 倍，且原生适配 2S。Pollen 仓库未钉死 XL330 子型号，且堵转不等于持续可用扭矩，实机收益仍需测试。`[事实/未确认]`（本地数据表转录 `microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json:2-45`；Robotis 官方 XL330-M288 页面）
5. **但 HD1910M 这一版没有实机验收。** 发布验证 JSON 明确写 `hardware_tested_this_release: false`，动作记录也写“没有操作物理机器人”；起身只有前侧初态成功样本，翻滚后是动态落地保持而非静态站稳。`[事实]`（`microduck-hd1910m/docs/release_validation.json:3,17-22`；`microduck-hd1910m/docs/update_20261006.md:18-25`）
6. **产品能力上，HD1910M 是“控制内核研究平台”，Pollen 是“完整机器人产品/平台”。** HD1910M 发布物只构建 `robotd`、`robotctl` 和 App 后端；相机、音频、ToF、BLE、OTA、游戏手柄、NFC、远程访问均不在发布链路。`[事实]`（`microduck-hd1910m/scripts/build.sh:15-19`；`microduck-hd1910m/scripts/install_service.sh:16-20`）
7. **HD1910M 的默认网络姿态不安全：** 默认绑定 `0.0.0.0:38880`、显式 `unset MICRODUCK_APP_TOKEN`、并要求 `MICRODUCK_APP_ALLOW_OPEN_LAN=1`，即无认证局域网控制。`[事实]`（`microduck-hd1910m/scripts/run_hardware.sh:14-16`；`microduck-hd1910m/microduck_app/backend/src/main.rs:398-402`）
8. **许可证是 HD1910M 的硬约束：** 仓库根没有 LICENSE；四个 ONNX 的上游固定提交未附 LICENSE，仓库自己写“公开再分发/商用授权需另行确认”；APK 无源码。`[事实]`（`microduck-hd1910m/THIRD_PARTY.md:3,10,12`；`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:54`）
9. **选型结论：** 要做产品、远程遥操作、相机/音频、长期维护 → 用 Pollen 主线；要研究 HD1910M 执行器、基于 COTS 电子件复现、单机局域网实验 → HD1910M 是有价值的参考实现；若长期采用 HD1910M，建议把它的 `RobotIo`/FT-SCS 后端**回流到当前 Pollen**，而不是维护 0.10 分叉。`[推断]`

---

## 1. 对比基线、版本与仓库边界

### 1.1 三个基线，不要混为一谈

| 基线 | 角色 | 版本/来源 | 对本报告的含义 |
|---|---|---|---|
| Pollen `microduck` | “duck 的大脑”：守护进程、控制环、更新、媒体、App 传输 | `0.18.9`，commit `da34a22` | 软件/系统对比的主基线 |
| Pollen 硬件 alpha | 15 自由度双足 + 定制 HAT/面板的整机 | 本仓库不含 CAD；由 `microduck-pollenrobotics/deploy/robotd.toml` 的 `zero3`/`beta`/`face-board-v1` 与 MJCF 体现 | 机械/电子对比的“原方案” |
| LuwuDynamics `xgoduck_runtime_arduino` | HD1910M 四个 ONNX、BNO085 观测习惯、参考运行时 | 固定 commit `8cdbbd8…` | **HD1910M 的策略与部分控制语义真正来源**；不能把这些说成 HD1910M 首创 |
| `ReferenceDynamics/hd1910_rl` | BAM M6 参数参考 | 固定 commit `326d77a…` | HD1910M 的 RL 执行器模型来源；非本机辨识 |

证据：`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:2-16`；`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/cpu_hd1910_bam.py:1-8`；`microduck-hd1910m/THIRD_PARTY.md:7-11`。

> **来源不一致：** M6 参数的代码注释明确指向 `ReferenceDynamics/hd1910_rl` 的固定提交，而顶层 `THIRD_PARTY.md:11` 写的是 `LuwuDynamics/xgoduck_rl`。本报告采用更具体的代码注释描述当前实现，但保留这一溯源冲突；在作者澄清前，不应把两条来源记录合并为同一仓库。

> **关键判断：** 谈“HD1910M 的创新”时，必须扣除三层外来物：Pollen 的底盘/观测契约、xgoduck 的权重与参考控制、Rhoban BAM/ReferenceDynamics 的执行器模型。剩下的才是本仓库的集成与工程实现。

### 1.2 版本与仓库边界

| 维度 | Pollen（`microduck-pollenrobotics`） | HD1910M（`microduck-hd1910m`） |
|---|---|---|
| 仓库定位 | 上游“brain”仓库；硬件 CAD/结构不在其中；RL 在独立 `microduck_rl`；App 在独立 `microduck-app` | 本地集成快照：内嵌 `microduck` 分叉、`microduck_rl` 分叉、App 后端、第三方权重、本地文档/验证 |
| 版本 | workspace `0.18.9` | 内嵌 workspace `0.10.0` |
| 提交历史 | 1524 commits（`git rev-list --count HEAD`） | 5 commits，全部 2026-10-06 |
| CI | GitHub Actions；release 在 CI 签名 | 仓库根无 `.github/`；无 CI 配置 |
| 许可 | 根 `LICENSE` Apache-2.0 | 根无 LICENSE；仅 `microduck/LICENSE`、`microduck_rl/LICENSE` 保留 Apache-2.0 |
| 发布形态 | 签名 release、健康门、回滚、boot counter、golden 回退 | `out/arm64/bin` + tar.gz + APK；`rsync` 传输，无签名/回滚 |
| 文档 | `docs/design/` 一机制一页，明确“文档拥有机制” | README/训练/验证为主；内嵌的 `microduck/docs/` 是 0.10 旧文档，已与实现不一致 |

证据：`microduck-pollenrobotics/CONTRIBUTING.md:8-21,64-67,162-188`；`microduck-pollenrobotics/LICENSE:1-5`；`microduck-hd1910m/THIRD_PARTY.md:3-14`；`microduck-hd1910m/microduck/Cargo.toml:72`；`microduck-pollenrobotics/Cargo.toml:83`。

### 1.3 版本漂移甄别：哪些不是 HD1910M 的“取舍”

HD1910M 的分叉基线是 0.10.0。以下能力在 0.11–0.18.9 才进入上游，**不能**当作 HD1910M 主动删除：

- 双层配置（`/etc/robot/robotd.toml` + `/var/lib/robot/robotd.toml`）与 `adopt_base_edits`：`microduck-pollenrobotics/docs/design/architecture.md:110-142`，HD 分叉的 `microduck-hd1910m/microduck/robotd-params/src/lib.rs` 没有这些符号。
- 复发/LSTM 策略契约：`microduck-pollenrobotics/docs/recurrent-policies.md:1-30`；HD 的 `run()` 只喂 `obs` 一个输入（`microduck-hd1910m/microduck/duck-control/src/policy.rs:640-660`），不支持 Pollen 的 `h_in/c_in` 状态契约。
- `netpadd`、`pad-imu`、`pad-map`、`nfc`、`duck-ether`、`spaces` 这些目录只在 Pollen 侧存在；`tof` 在 HD 有旧版目录但未构建（`diff -rq` 结果）。
- WebRTC/远程访问/更新引擎的后续安全与恢复改进：Pollen `microduck-pollenrobotics/docs/design/remote-webrtc.md`、`microduck-pollenrobotics/docs/design/updater-design.md`；HD 内嵌的是旧版本。

**但以下缺失是发布链路的事实，不论原因：**

- HD 的 `microduck-hd1910m/scripts/build.sh:15-19` 只构建 `robotd`、`robotctl`、`microduck-app-server`；`btd/configd/updater/mediad/tofd/padd` 源码虽在，但不产出、不安装（`nfc`/`netpadd` 等目录则只在 Pollen 侧）。
- `microduck-hd1910m/scripts/install_service.sh:16-20` 只安装一个 `microduck-hd1910.service`，`ExecStart` 是 `microduck-hd1910m/scripts/run_hardware.sh`，`Restart=no`。
- 因此“HD1910M 没有 OTA/BLE/相机/音频”在**发布物层面是事实**；其中多少是分叉基线导致、多少是作者主动裁剪，仓库没有说明，标 `[推断]`。

### 1.4 文档归属原则的应用

Pollen 的 `microduck-pollenrobotics/AGENTS.md:7-13` 规定“一个机制只由一个设计页拥有”。本报告按此引用：

- 服务拆分/IPC/safety 权威 → `microduck-pollenrobotics/docs/design/architecture.md`
- 控制环/总线/策略/安全 → `microduck-pollenrobotics/docs/design/robotd-design.md`
- 更新引擎 → `microduck-pollenrobotics/docs/design/updater-design.md`
- 仿真 twin → `microduck-pollenrobotics/docs/design/simulation.md`
- 策略通道 → `microduck-pollenrobotics/docs/policy-manifest.md` / `microduck-pollenrobotics/docs/design/policy-channel-design.md`

HD1910M 的内嵌文档不满足这一点：`microduck-hd1910m/microduck/docs/design/robotd-design.md:10-13` 仍写“only the v2 imu_to_dxl board”，`microduck-hd1910m/microduck/deploy/robotd.toml:16-19` 仍写 `/dev/ttyS2`。这些页面在分叉后**不再拥有机制**，报告只把它们当作“旧基线文档”，不作为 HD1910M 行为依据。HD1910M 的行为依据优先用它的 README、`radxa/` 配置、`scripts/` 与 Rust 源码。

---

## 2. 硬件代际与整机

### 2.1 是否同代、是否可直接比较

**结论：同一机械代际，不同执行器/电子代际；可在关节/底盘层面直接比较，但不能称为“新一代 duck”。**

支持“同代”的事实：

- 关节名完全一致：`left_hip_yaw/roll/pitch`、`left_knee`、`left_ankle`、`neck_pitch`、`head_pitch`、`head_yaw`、`head_roll`、`mouth`，左右对称，共 15。`microduck-hd1910m/microduck/duck-control/src/model.rs:9-40` 与 `microduck-pollenrobotics/duck-control/src/model.rs` 的 `JOINT_NAMES` 同源。
- 关节限位一致，例如左髋 yaw `-0.436…0.523 rad`、左膝 `±1.57 rad`：`microduck-hd1910m/robot_description/microduck.urdf:132-137,240-245` 对 `microduck-pollenrobotics/kinematics/assets/alpha/robot_walk.xml:24-25,42-43`。
- HD 的 URDF 仍引用 `xl330.stl`（15 次）、`elec_rpi_robot_hat_pcb.stl`、`pcb__raspberry_pi_zero_2_w.stl`、`np_f970.stl`、`speaker.stl`：`microduck-hd1910m/robot_description/microduck.urdf:42,485,539,548`。这说明几何/外壳来自原 Pi Zero 2W + XL330 方案，而不是为 HD1910M/Radxa 重新建模。`[事实]`
- 两侧 MJCF 的 15 个 body 质量合计分别为约 `0.744 kg`（Pollen）与 `0.737 kg`（HD），同一量级；Pollen README 给整机约 25 cm / 800 g，HD 没有整机称重。`[事实/可复算]`

支持“不同代”的事实：

- 执行器从 Dynamixel XL330 系列换成 Feetech HD1910M（协议、电压、寄存器、增益语义全变）。
- IMU 从“总线上的 `imu_to_dxl` v2 板（LSM6DSV16X，SFLP）”换成“独立 I2C BNO085（SH-2）”。
- 控制板从定制 RPI Robot HAT/面板换成 COTS USB-UART + 降压模块 + 直接接线。

**因此：**

- “HD1910M 比 Pollen 新”只在**执行器/电源匹配**意义成立，不是整机代际更新。
- “HD1910M 的机械结构是它自己的创新”不成立；它是 Pollen alpha 几何的复用。`[事实]`

### 2.2 整机自由度与运动能力

| 能力 | Pollen 0.18.9 | HD1910M | 说明 |
|---|---|---|---|
| 总自由度 | 15 舵机：双腿各 5 + 颈/头 4 + 嘴 1 | 15 舵机，同分布 | 嘴不在 14 维策略动作内 |
| 策略动作 | 61 观测 → 14 动作 | 61 → 14，同一布局 | 契约同源 |
| 行走 | `velstand.onnx`，零指令站立 | `hd1910_walk.onnx`，含头部控制 | 权重来源不同 |
| 站立/坐下 | `alpha_stand.onnx`、`alpha_sitstand.onnx` | `stand=none`、`sitstand=none` | HD 无坐站策略 |
| 拾取 | `alpha_ground_pick.onnx`（A 键） | `hd1910_pick.onnx`（4 s，嘴部阶段联动） | HD 自述“实验功能，非抓取成功保证” |
| 踢球 | `ball_kick_left/right.onnx` | 无 | `microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:49-53` 列为 unavailable |
| 翻滚 | `roulade.onnx` | `hd1910_roulade.onnx`（1.9 s） | 均为前向翻滚 |
| 起身 | 站立/起身策略与 fall reflex | `recovery` = `hd1910_getup.onnx`（13 s） | HD 仅前侧初态仿真成功 |
| 轮式模式 | `policy.mode="roller"` + `roller.onnx` | 无 | HD 没有轮式策略/预设 |
| 头部/嘴 | 策略命令 + 独立嘴控制 | App 直接 `robot.head`/`robot.mouth` | HD 的嘴“仅显示动画”（README:76） |
| 语音/合唱/Theremin | 有（合成音色、chorale、ToF theremin） | 无 | 音频配置关闭 |

证据：`microduck-pollenrobotics/README.md:49-66`；`microduck-pollenrobotics/deploy/robotd.toml:142-175`；`microduck-hd1910m/README.md:3,122-133`；`microduck-hd1910m/radxa/reference_native.toml:5-33`；`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:49-53`。

**运动能力的关键限定：**

- HD 的 `vx=0.30 m/s`、`vy=0.04 m/s`、`vyaw=0.8 rad/s` 是 **App 命令上限**，不是实测步速；`vy=0.04` 意味着侧移几乎被禁用。`[事实]`（`microduck-hd1910m/microduck_app/backend/src/main.rs:26-29,41-45`）
- Pollen 的 `vx=0.4/vy=0.3/vyaw=1.0` 是 **手柄请求上限**，同样不是实测能力。`[事实]`（`microduck-pollenrobotics/deploy/robotd.toml:658-664`）
- HD 自述“仍有直行偏航，拾取回稳待完善”。`[事实]`（`microduck-hd1910m/README.md:76`）

### 2.3 机械结构、骨架/外壳/CAD

| 项 | Pollen | HD1910M |
|---|---|---|
| 本仓库是否含 CAD | 否；只有 MJCF 运动学/动力学 XML 与网格引用 | 有 STL + URDF，但无 STEP 等参数化 CAD 源；STL 可打印/可做网格编辑，实机制造适用性未验证 |
| 文件形态 | `microduck-pollenrobotics/kinematics/assets/alpha/*.xml`，MJCF 带 inertial | `microduck-hd1910m/robot_description/microduck.urdf` + 38 个 STL；URDF **无 inertial**，只有 visual |
| 网格来源 | 原设计 | 复用原设计：`xl330.stl` ×15、`pcb__raspberry_pi_zero_2_w.stl`、`elec_rpi_robot_hat_pcb.stl`、`np_f970.stl`、`speaker.stl` |
| 适配件 | — | 仓库未列出 HD1910M 转接支架、BNO 支架、URT-2/降压模块固定件；爆炸图只显示关节编号 |
| 装配说明 | 产品文档，不在仓库 | README 接线表 + 照片 + 爆炸 GIF；无螺钉/力矩/线序 BOM |

证据：`microduck-hd1910m/robot_description/microduck.urdf:42,485,539,548`；`microduck-hd1910m/docs/release_validation.json:45-48`（70 个 visual mesh 引用，全部可解析）；`microduck-pollenrobotics/kinematics/assets/alpha/robot_walk.xml:1-80`。

**判断：**

- HD 的 URDF 是**视觉/运动学**模型，不可用于动力学；HD 的动力学模型是 `microduck-hd1910m/microduck_rl/src/mjlab_microduck/robot/microduck/robot_walk.xml`（MJCF）。两套模型并存且来源不同，存在漂移风险。`[推断]`
- HD 的 URDF 仍用 XL330 与 Pi Zero 的网格，说明它**没有为 HD1910M/Radxa 重新做结构 CAD**；实物是否直接安装在同一舵机位，仓库没有给出孔位/输出轴/连接器对照。`[事实/未确认]`
- “机械可直接互换”不成立为结论；只能说“同一外壳/连杆家族、外形包络相近”。`[推断]`

### 2.4 执行器、电机、减速与驱动

| 参数 | Robotis XL330-M288（规格参照；Pollen 仓库未钉子型号） | Feetech HD-1910-C001（HD1910M 使用） | 对比 |
|---|---|---|---|
| 质量 | 18 g | 21 g | HD +3 g/台，15 台 +45 g |
| 外形尺寸 | 20×34×26 mm（官方 W×H×D） | 34×20×23 mm（数据表三轴） | 同一包络量级，轴向不同 |
| 减速比 | 288.4:1 | 320:1 | HD 略高 |
| 编码器 | 12 bit，4096/rev（AS5601） | 12 bit，4096/rev | 相同分辨率 |
| 工作电压 | 3.7–6.0 V（推荐 5.0 V） | 4.0–8.4 V | **HD 原生适配 2S；XL330 被超压使用** |
| 堵转扭矩 | 0.42 N·m @3.7 V；0.52 @5.0 V；0.60 @6.0 V | 0.88 @4.8 V；1.18 @6.0 V；1.47 @7.4 V | 6 V 同压约 2.0×；HD 7.4 V 值是 XL 6 V 上限值的约 2.45× |
| 额定扭矩 | 未在官方页给统一值 | 0.216 @4.8 V；0.294 @6.0 V；0.363 @7.4 V | HD 数据更完整 |
| 空载转速 | 76/103/123 rpm @3.7/5/6 V | 73/92/113 rpm @4.8/6/7.4 V | 同量级 |
| 通信 | Dynamixel Protocol 2.0，TTL 半双工，最高 4 Mbps | FT-SCS，TTL 半双工 8N1，默认 1 Mbps | 协议不兼容 |
| 控制模式 | 位置/电流/电流位置/PWM 等 | mode 4 “pure position PD” | HD 只用位置 PD |
| 反馈 | 位置/速度/电流/电压/温度/状态 | 位置/速度/负载/电压/温度/状态 | 都能满足 50 Hz 控制 |
| 默认 ID/波特率 | ID 1 / 57 600 | ID 1 / 1 Mbps | 都需先改 ID |

证据：Robotis 官方 XL330-M288 页面（<https://emanual.robotis.com/docs/en/dxl/x/xl330-m288/>）；`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json:2-45`；`microduck-hd1910m/microduck/duck-control/src/feetech.rs:17-23,583-597`。

**Pollen 的“超压”事实：**

- Pollen 代码明确写“servos are fed the 2S battery, not a regulated 5 V”，电池满电按 8.2 V，并把 `shutdown` 的输入电压位清掉，避免 15 台舵机在满电时自锁。`[事实]`（`microduck-pollenrobotics/duck-control/src/model.rs:113-131,157-176`）
- XL330 官方额定输入上限是 6.0 V。`[事实]`（Robotis 页面）
- 因此 Pollen 是在**超出官方额定电压**使用 XL330，并以关闭保护位的方式维持运行。长期寿命/保修影响仓库未讨论，标 `[推断/未确认]`。这不是 HD1910M 的“攻击”，而是解释为什么 2S 原生舵机对这台机器有吸引力。

**HD1910M 的增益语义：**

- `gain=200` 在 HD 路径上不是 XL330 的 kP，而是一个**兼容性令牌**：`fixed_gain()` 只接受 200，其它值直接报错“unsupported XL330 gain conversion”。`[事实]`（`microduck-hd1910m/microduck/duck-control/src/feetech.rs:583-587`）
- 真正的 PD 是每帧写入的临时寄存器：腿/头 P=6、D=20，嘴 P=10、D=20；不写 EEPROM。`[事实]`（`microduck-hd1910m/microduck/duck-control/src/feetech.rs:48-51,720-735`）
- 因此 HD 控制器**失去了 Pollen 的 kP 调度能力**（站立/技能/行走不同增益），只能靠固定 PD + 目标限幅/EMA。`[事实/推断]`

### 2.5 主控、控制板、操作系统、供电、散热

| 项 | Pollen | HD1910M |
|---|---|---|
| SoC/主板 | Radxa Zero 3W，RK3566（4×Cortex-A55，0.8 TOPS NPU） | 同为 Radxa Zero 3W / RK3566 |
| 支持板型 | `zero3`、`beta`、`face-board-v1` | 本方案硬件仅 `zero3`（Radxa Zero 3W） |
| 控制板 | 定制 RPI Robot HAT / 面板：舵机电源、`imu_to_dxl` v2、TLV320AIC3104、ToF、LED | COTS：URT-2/CH343 USB-UART、D-SUN 降压、GY-BNO08X、直接接线；无定制 PCB |
| OS | Armbian 26.2.1 Minimal / Debian 13；生产可用 Yocto A/B 镜像 | Ubuntu 22.04/24.04（glibc ≥2.35），普通 systemd，无 A/B |
| 舵机供电 | 2S 电池直供（NP-F550，满 8.2 V，空 6.6 V） | 外部 7.4–8.4 V 直供 TTL-BUS V1+/G− |
| 主板供电 | 板载 HAT 从电池取电 | 外部电源经 D-SUN 降压到 5.0 V → 针脚 4/9 |
| 电量计 | 无 ADC/燃料计；用舵机总线电压换算 | 同样无燃料计；用舵机电压；`battery_empty_shutdown=false` |
| 散热 | 无风扇；文档记录 95–97 °C 节流，检测器限 2 Hz | 无风扇/无板级温度遥测；只读舵机温度 |
| 尺寸/重量 | README：约 25 cm、800 g | 未公开；MJCF 15 body 合计 0.737 kg，整机未称重 |

**一个值得注意的接线图修订：** `docs/images/01_overview.png` 的原始电源标注为 7.4–8.5 V，后用红字修正为“HD1910M 实际输入须 ≤8.4 V”。这不是软件问题，但说明早期接线稿存在**超出舵机规格上限**的标注；实际接线必须以修正版/丝印为准。`[事实/图像观察]`（`microduck-hd1910m/README.md:21` 也提醒“原始接线图存在端子连线错误，不可按其连线接电”）

证据：`microduck-pollenrobotics/README.md:25-27`；`microduck-pollenrobotics/deploy/robotd.toml:24-31,335-344,457-459`；`microduck-pollenrobotics/docs/project/idle-cpu.md:146-148`；`microduck-pollenrobotics/docs/project/npu-bringup.md:3`；`microduck-hd1910m/README.md:9-21,116`；`microduck-hd1910m/scripts/configure.py:40-46`；`microduck-hd1910m/radxa/reference_native.toml:34-40`；`microduck-hd1910m/docs/images/01_overview.png`（observer：D-SUN、GY-BNO08X、URT-2/CH343、7.4–8.4 V）。

**散热判断：**

- 同一 SoC、同一外壳量级；Pollen 的重负载来自 `mediad`/ISP/编码/检测器，文档有 95–97 °C 与 408 MHz 节流的实测记录。`[事实]`
- HD 没有 `mediad`/NPU 负载，热风险理论上更低；但它也没有板级温度/节流遥测，无法在软件里判断。`[推断]`
- 两个仓库都未见主动散热配置；实物是否另有散热措施为 `[未确认]`。

### 2.6 摄像头、IMU、麦克风/扬声器、屏幕/LED、无线与其他传感器

| 项 | Pollen | HD1910M | 备注 |
|---|---|---|---|
| 摄像头 | IMX219（Pi Cam v2）于 zero3；beta 用 GC2093；1080p30/720p30 H.264 over WebRTC | 硬件接线支持 22-pin/0.5 mm CSI；**发布链路无相机服务/无图像路径**；型号未在文本中给出 | HD 的相机模组仅照片可见，型号 `[未确认]` |
| IMU | `imu_to_dxl` v2 上的 LSM6DSV16X，SFLP 四元数，50 Hz 与舵机同一 `sync_read`；beta 另有头 IMU LSM6DSV16X；zero3 HAT 另有 BMI088（默认关） | GY-BNO08X（BNO085），I2C4 地址 0x4B，SH-2 报告，请求 100 Hz；主机侧安装旋转 + 陀螺 EMA 0.5 | HD 无第二 IMU |
| 麦克风 | TLV320AIC3104 codec（I2C3，400 kHz），麦克风 + 扬声器；pet-detect CNN | 无音频服务；`audio.enabled=false`；URDF 仍保留 `speaker.stl` | HD 的扬声器只是几何遗留 |
| 扬声器 | 有；合成音色/chorale | 无可用软件路径 | — |
| 屏幕 | 本仓库无显示服务/屏幕协议 | 本仓库无显示服务/屏幕协议 | 两者都没有可编程 LCD 的证据 |
| LED | beta/face-board-v1 有 12 颗面部 LED + 状态/电量灯；zero3 无面部 LED | 无 LED 协议/驱动（`microduck-hd1910m/microduck/duck-ipc-proto/src/` 无 `led.rs`；Pollen 有 `microduck-pollenrobotics/duck-ipc-proto/src/led.rs`）；只有 Radxa 板载指示灯 | 不能把“Pollen 有 LED”当成所有板型都有 |
| 无线 | WiFi（NetworkManager）+ BLE（`btd`）+ NFC（`nfcd`；beta 板载或 USB CLRC663） | WiFi（OS 管理）；BLE 源码在但不构建；无 NFC | HD 的 USB-C2 被舵机适配器占用 |
| ToF | VL53L5CX 或 VL53L8CX，8×8，I2C/SPI；可选 | 无 | Pollen 也注明“多数 duck 未装” |
| 其他 | 舵机电压/温度/负载、RSSI、相机、NPU 检测 | 舵机电压/温度/负载、BNO | HD 传感器面窄得多 |

证据：`microduck-pollenrobotics/deploy/robotd.toml:335-344,406-433,467-481,564-627`；`microduck-pollenrobotics/duck-control/src/imu.rs:1-17`；`microduck-pollenrobotics/docs/project/media-bringup.md:65-66`；`microduck-pollenrobotics/tof/src/sensor.rs:8-10`；`microduck-pollenrobotics/docs/design/architecture.md:383-408`；`microduck-hd1910m/microduck/duck-control/src/bno08x.rs:1-2,175-180,228`；`microduck-hd1910m/scripts/configure.py:44-45`；`microduck-hd1910m/README.md:15,34-36`。

### 2.7 零件与组件清单、型号、数量、可采购性、加工与装配

#### 2.7.1 关键型号与数量（只列有证据的）

| 件 | Pollen | HD1910M |
|---|---|---|
| 主控 | Radxa Zero 3W / RK3566 ×1 | Radxa Zero 3W ×1 |
| 舵机 | Dynamixel XL330 系列 ×15（仓库未钉具体子型号；M288 为同系列参考规格） | Feetech HD1910M / HD-1910-C001 ×15 |
| IMU | LSM6DSV16X（`imu_to_dxl` v2）×1；beta 另有头 IMU | GY-BNO08X（BNO085）×1 |
| 相机 | IMX219 ×1（zero3） | CSI 模组 ×1，型号未确认 |
| 音频 | TLV320AIC3104 ×1 | 无可用 codec |
| ToF | VL53L5CX/8CX ×1（可选） | 无 |
| 舵机适配 | 定制 HAT 上的总线/电源 | URT-2/CH343 USB-UART ×1 |
| 电源 | NP-F550 2S Li-ion（约 7.2 V 标称） | 外部 7.4–8.4 V 电源；D-SUN 降压 ×1 |
| 结构 | 注塑/打印件（不在仓库） | 38 个 STL（复用原设计） |

证据：`microduck-pollenrobotics/deploy/robotd.toml:24-48,335-344`；`microduck-pollenrobotics/duck-control/src/model.rs:101-109,157-176`；`microduck-hd1910m/README.md:9-19`；`microduck-hd1910m/docs/images/01_overview.png`、`04_photo_imu_power.png`、`05_photo_usb_servo_camera.png`（observer）。

#### 2.7.2 可采购性

- **Pollen：** XL330、IMX219、NP-F550、VL53L5CX 都是标准件；真正的复刻门槛是定制 HAT/面板与整机结构件，仓库不含其原理图/PCB/CAD。`[事实/推断]`
- **HD1910M：** 除打印件外基本是 COTS（Radxa、HD1910M、GY-BNO08X、URT-2、D-SUN、CSI 模组），相较定制 HAT，小批量复现的采购门槛预计更低；具体库存、价格和精确 SKU 仍需采购确认。`[推断/未确认]`
- **价格：** 两个仓库都没有 BOM 价格；本报告不给成本数字，也不做“更便宜”的断言。`[事实]`

#### 2.7.3 加工与装配

- HD 的装配信息是“接线表 + 照片 + 爆炸图 + 舵机 ID 映射”，**没有**螺钉清单、力矩、线长、压接/端子规格、舵机 ID 设置步骤、零位工装。`[事实]`
- HD 的 `microduck-hd1910m/radxa/installation.json` 示例把 15 个关节的 `zero_ticks` 全设为 2048、`calibration_verified=false`，明确只是只读接线示例；运动必须另用本机标定文件。`[事实]`（`microduck-hd1910m/radxa/installation.json:1-8`；`microduck-hd1910m/README.md:48`）
- Pollen 的装配是产品流程，不在本仓库；仓库里的可维护性亮点是“换舵机自动识别/写入 ID 与寄存器”。`[事实]`（`microduck-pollenrobotics/docs/robot/cheatsheet.md:506-510`）
- HD 用 ID 1–15；Pollen 的“工厂新舵机 ID 1 @57 600”恰好是 HD 的右踝 ID。HD 没有 adoption 逻辑，换舵机必须先离线改 ID。`[推断]`（`microduck-pollenrobotics/duck-control/src/model.rs:105-109`；`microduck-hd1910m/radxa/installation.json`）

---

## 3. 电子架构、接线、通信总线、实时控制、安全与校准

### 3.1 总线拓扑

**Pollen：**

```mermaid
flowchart TD
    Robotd["robotd 控制线程"]
    Bus["/dev/ttyS2 · 1 Mbps<br>Dynamixel Protocol 2.0"]
    IMU["ID 200：imu_to_dxl v2<br>LSM6DSV16X，SFLP 四元数"]
    Left["ID 20–24<br>左腿 5 舵机"]
    Head["ID 30–34<br>颈 / 头 / 嘴 5 舵机"]
    Right["ID 10–14<br>右腿 5 舵机"]

    Robotd --> Bus
    Bus --> IMU
    Bus --> Left
    Bus --> Head
    Bus --> Right
```

- 16 个设备共享一条 UART；一次 fast sync read（0x8A）+ 一次 sync write；IMU 与舵机在同一事务里。`[事实]`（`microduck-pollenrobotics/docs/design/robotd-design.md:21-44,145-157,320-334`）
- 端口独占：`TIOCEXCL` + advisory lock；`serial-getty@ttyS2` 必须 mask。`[事实]`（`microduck-pollenrobotics/docs/design/robotd-design.md:46-80`）
- 启动时断言 EEPROM 寄存器：`return_delay_time=0`、`baud_rate=3`、`pwm_slope=255`、`shutdown=52`；膝盖 homing offset `-512`。`[事实]`（`microduck-pollenrobotics/duck-control/src/model.rs:113-146`）

**HD1910M：**

```mermaid
flowchart TD
    Radxa["Radxa ZERO 3W"]
    UART["URT-2 / CH343 USB-UART"]
    Bus["TTL-BUS V1+ / G− · 1 Mbps<br>FT-SCS 半双工"]
    Servos["15 × HD1910M<br>ID 1–15，G / V1 / S 级联"]
    IMU["GY-BNO08X<br>0x4B，SH-2，100 Hz"]

    Radxa -->|"USB-C2 HOST"| UART
    UART --> Bus
    Bus --> Servos
    Radxa -->|"I²C4"| IMU
```

- 舵机与 IMU 分属两条物理总线；IMU 不再占用舵机事务。`[事实]`
- 串口 1 Mbps；`serialport` 同时持有 flock/TIOCEXCL。`[事实]`（`microduck-hd1910m/microduck/duck-control/src/feetech.rs:590-597`）
- 只写目标位置寄存器 42/43；44/45 在 HD1910 是电流而非 XL330 的时间参数。`[事实]`（`microduck-hd1910m/microduck/duck-control/src/feetech.rs:1052-1053`）
- 扭矩寄存器 40、P/D 50–51、反馈 56–70、告警 65；只写 RAM，不写 EEPROM。`[事实]`（`microduck-hd1910m/microduck/duck-control/src/feetech.rs:4-5,220,720-735,1059-1100`）
- **分叉遗留：** 共享 `microduck-hd1910m/microduck/duck-control/src/model.rs` 仍保留 Dynamixel 的 `JOINT_IDS=[20,21,22,23,24,30,31,32,33,34,10,11,12,13,14]`、`IMU_DXL_ID=200`、`BAUD_RATE=1_000_000` 等常量；Feetech 实际使用 `microduck-hd1910m/radxa/installation.json` 的 1–15。旧 `microduck-hd1910m/microduck/duck-control/src/bus.rs`（Dynamixel 实现）也仍在源码树中。`[事实]`（`microduck-hd1910m/microduck/duck-control/src/model.rs:15-20,77-95`；`microduck-hd1910m/microduck/duck-control/src/lib.rs:12-18`；`microduck-hd1910m/microduck/robotd/src/main.rs:1104-1145`）这不会进入 Feetech 运行时路径，但会增加阅读/维护时的误判风险。`[推断]` 另有一条 `Hd1910Io`（`microduck-hd1910m/microduck/duck-control/src/hd1910.rs:1-3`）通过 Unix socket 调 Python bridge 的旧路径；生产配置用 `feetech:`，不走它。

### 3.2 时序与实时性

| 项 | Pollen | HD1910M |
|---|---|---|
| 控制频率 | 50 Hz | 50 Hz（`[control] hz=50`） |
| 总线事务 | 每 tick 一次 fast sync read + 一次 sync write；每秒一次电压/温度 | 控制 50 Hz；反馈线程 100 Hz（`SCHEDULED_PERIOD=10 ms`）；目标写入预算 3 ms，提交确认 20 ms，陈旧目标 100 ms |
| 总线所有权 | 控制线程独占；`robotd init` 走锁；systemd 单实例 | `microduck-hd1910m/scripts/run_hardware.sh` 用 `flock` 锁；单 `robotd`；有 `init` 子命令但 Feetech 路径明确拒绝（要求 daemon 模式） |
| 实时性 | 专用 tokio runtime；非 RT 内核；无 SCHED_FIFO 证据 | 独立反馈线程 + deadline；非 RT 内核；无 SCHED_FIFO 证据 |
| 观测延迟 | 50 Hz，训练按该延迟 | 50 Hz；反馈 100 Hz；参考策略要求 coherent snapshot 标志 |
| 失步处理 | 健康门：achieved Hz、stall、连续错误 | 陈旧目标拒绝、反馈新鲜度 80 ms、告警重试 5 次、故障锁存 |

证据：`microduck-pollenrobotics/docs/design/robotd-design.md:145-157`；`microduck-pollenrobotics/deploy/robotd.toml:56-120`；`microduck-hd1910m/radxa/reference_native.toml:3-4`；`microduck-hd1910m/microduck/duck-control/src/feetech.rs:17-23,240-300`；`microduck-hd1910m/microduck/robotd/src/main.rs:926-930`；`microduck-hd1910m/scripts/run_hardware.sh:10-12`。

**判断：**

- 两者都不是硬实时；HD 的 100 Hz 反馈 + 50 Hz 控制在纸面上比 Pollen 的“每 tick 一次 16 设备事务”更宽松，但它把 IMU 拆到 I2C，减少了舵机总线占用。`[推断]`
- HD 的 3 ms 目标写入预算 + 20 ms 提交确认是明确的工程约束；Pollen 用 `return_delay_time=0` 和 fast sync read 把 16 设备压进 20 ms。两者解决的是同一个问题，方法不同。`[事实/推断]`

### 3.3 安全机制

| 机制 | Pollen | HD1910M | 评价 |
|---|---|---|---|
| 命令超时/死手 | `deadman_ms=500`，只清零速度，保持站立 | `deadman_ms=300`；App 侧 300 ms 过期；watchdog 300 ms 发 stop | HD 更短，但只到 App/robotd 层 |
| 跌倒检测 | projected gravity + 去抖；`limp_fall=true`，落地前卸力 | `microduck-hd1910m/microduck/duck-control/src/fall.rs` 存在，但生产配置 `limp_fall=false` | HD 实际未启用跌倒卸力 |
| 关节限幅 | 舵机范围 + 软件 clamp + 非有限值拒绝 | 读舵机固件行程上下限；`reference_native` 下饱和到固件范围；非有限值拒绝 | 两者都有；HD 依赖每台舵机的固件限位 |
| 扭矩校验 | 启动/恢复流程；`shutdown` 保护位 | 使能前读 40，全开/全关才继续；写后回读；部分使能拒绝 | HD 的扭矩校验更显式 |
| 过温 | 舵机温度 + 电池/板温；`battery_empty_shutdown=true` | 读每舵机温度；超过固件 max_temp 判帧无效；`battery_empty_shutdown=false` | HD 有温度读，但不做整机保护 |
| 电压适应 | `voltage_adapt=true`，按包压缩放动作 | `voltage_adapt=false` | HD 失去该补偿 |
| 权限/认证 | unix socket 0660 + `allow_uids/gids`；BLE 配对加密；WebRTC token | unix socket 0660；HTTP/WS 可选 token；默认 LAN 无 token | HD 默认不安全 |
| 急停/复位 | 手柄 Select、`robot.rest`、`robot.shutdown`、舵机重启 | App `stop`/`clear_fault`；软件层无物理急停入口（硬件是否另有断电开关未确认）；`clear_fault` 需 robotd | HD 依赖手机 |
| 掉电 | 电池空自动坐下断电 | 无自动断电 | HD 有过放风险 |
| 故障日志 | journald + update log + vetbook | journald + feedback JSON | HD 无寿命记录 |

证据：`microduck-pollenrobotics/deploy/robotd.toml:244-334`；`microduck-pollenrobotics/docs/design/architecture.md:523-539`；`microduck-pollenrobotics/docs/design/robotd-design.md:583-590`；`microduck-hd1910m/radxa/reference_native.toml:37-40`；`microduck-hd1910m/microduck_app/backend/src/main.rs:74,398-402,420-426`；`microduck-hd1910m/microduck/duck-control/src/feetech.rs:1059-1100`；`microduck-hd1910m/microduck/robotd/src/main.rs:62`。

### 3.4 校准

| 项 | Pollen | HD1910M |
|---|---|---|
| 编码器零位 | 舵机 `homing_offset`（膝盖 -512）+ EEPROM 断言；换舵机自动写入 | `microduck-hd1910m/radxa/installation.json` 的 `zero_ticks`/`direction`；`q = direction × (ticks − zero_ticks) × 2π/4096` |
| 策略 HOME | 全局 `DEFAULT_POSITION`；policy manifest 只覆盖 `action_scale` 等 | 每个 ONNX 的 `default_joint_pos`；输入用 `q − HOME` |
| IMU 安装 | 板上固定；SFLP 自融合 | `imu_mount_wxyz` 四元数；主机侧旋转 + EMA |
| 校准门禁 | 启动时写寄存器；换舵机自动识别 | `calibration_verified` + `imu_pose_verified` 必须为 true 才允许 `allow_motion`；示例文件故意为 false |
| 自动标定 | 有换舵机 adoption；固定 homing offset 写入寄存器，初始工装流程不在本仓库 | 无自动标定；必须手工测量/填写 |
| EEPROM | 写（受控） | 不写；每次启动只写 RAM |
| 失败模式 | 新舵机 ID 1/57 600 可被识别 | 未验证 ID/寄存器直接拒绝；不会“猜” |

证据：`microduck-pollenrobotics/duck-control/src/model.rs:113-146`；`microduck-pollenrobotics/docs/robot/cheatsheet.md:506-510`；`microduck-hd1910m/README.md:46-56`；`microduck-hd1910m/radxa/installation.json:1-25`；`microduck-hd1910m/scripts/configure.py:40-46`；`microduck-hd1910m/microduck/duck-control/src/feetech.rs:92-100,205-210,700-735`。

**判断：**

- HD 的校准哲学是“显式、可审计、默认只读”，对研究和复现是优点；代价是每台机器都要手工标定 15 个关节 + IMU 安装，且没有标定向导/工装。`[事实/推断]`
- Pollen 的哲学是“产品化、自动 adoption、少让用户碰寄存器”，代价是写 EEPROM 和依赖舵机固件行为。`[事实/推断]`

---

## 4. 软件语言与架构、服务、网络、协议、App、音频/视觉/AI

### 4.1 语言与服务拆分

| 项 | Pollen | HD1910M |
|---|---|---|
| 语言 | Rust（守护进程/库/CLI）+ Python（RL/工具）+ C/GStreamer（媒体） | Rust（robotd/robotctl/App 后端）+ Python（参考策略/部署/RL） |
| 进程模型 | 7 个核心守护进程：`robotd`、`configd`、`updaterd`、`btd`、`padd`、`mediad`、`tofd`；另有 `netpadd`、`nfcd` | 2 个进程：`robotd` + `microduck-app-server` |
| 隔离原则 | `robotd` 独占电机；`configd/updaterd/btd` 必须在 `robotd` 死时存活；`mediad` 崩溃不拖垮电机 | 没有恢复路径拆分；App 后端与 robotd 同生共死（`wait -n`） |
| IPC | Unix socket + JSON-RPC 2.0 NDJSON，一服务一 socket | Unix socket + JSON-RPC 2.0 NDJSON，仅 robotd |
| API 版本 | `API_VERSION=51` | `API_VERSION=23`；App 硬编码 23 |
| 配置 | `/etc/robot/robotd.toml` 基础层 + `/var/lib/robot/robotd.toml` 用户层（0.18.9） | 单一 `params.toml`（由 `microduck-hd1910m/radxa/reference_native.toml` 生成） |
| 日志 | tracing → stderr → journald；启动首行带 build/rev/exe | tracing → journald；无 update log/vetbook |

证据：`microduck-pollenrobotics/docs/design/architecture.md:18-20,81-91,110-142,224-236`；`microduck-pollenrobotics/duck-ipc-proto/src/lib.rs:525`；`microduck-hd1910m/microduck/duck-ipc-proto/src/lib.rs:276`；`microduck-hd1910m/microduck_app/backend/src/main.rs:299`；`microduck-hd1910m/scripts/run_hardware.sh:21-25`。

### 4.2 网络、远程访问、协议、App/交互

| 项 | Pollen | HD1910M |
|---|---|---|
| 本地发现 | BLE 广播 + `duckctl`；WebRTC 控制台由机器人自己提供 | UDP 38882 自定义广播 `MICRODUCK_DISCOVER_V1` + `/api/discover` |
| 近场配置 | BLE GATT（`btd`）+ `configd`；WiFi 扫码/配对 PIN | 无 BLE 服务；WiFi 由 OS 配置；SSH 部署 |
| 控制通道 | WebRTC data channel（control/teleop）+ unix socket；BLE 子集 | HTTP/WS `:38880`；可选 token；无 TLS |
| 远程 | Hugging Face 设备流 + rendezvous + TURN relay；可从数据中心连 | 无 NAT 穿透/中继；仅 LAN |
| 相机/音频传输 | H.264 over WebRTC；麦克风/扬声器双向 | 无 |
| App | 独立 `microduck-app` 仓库；BLE + WebRTC | APK `com.microduck.control 0.1.2`，debug 签名，**前端源码未上传** |
| 控制权 | 明确的 authority arbitration；本地/物理可抢占远程 | 单 client `owner` + `epoch`；后到者需 `claim_control`；无物理手柄 |
| 安全默认 | socket ACL + BLE 配对 + WebRTC token | 默认 `0.0.0.0` 无 token（`microduck-hd1910m/scripts/run_hardware.sh:14-16`） |

证据：`microduck-pollenrobotics/docs/design/architecture.md:412-492,523-539`；`microduck-pollenrobotics/docs/README.md:24,50`；`microduck-pollenrobotics/docs/design/remote-webrtc.md`（摘要见 architecture 5.2）；`microduck-hd1910m/microduck_app/backend/src/main.rs:124-172,394-437`；`microduck-hd1910m/docs/release_validation.json:38-44`；`microduck-hd1910m/README.md:97`。

### 4.3 音频、视觉、AI

| 能力 | Pollen | HD1910M |
|---|---|---|
| 语音合成/音色 | 有（`sounds` crate，按机器人个性） | 无 |
| 合唱/多机同步 | 有（BLE 发现、无共享时钟） | 无 |
| 麦克风事件 | pet-detect CNN（挠头声） | 无 |
| 相机感知 | duck detector（RKNN NPU / ONNX CPU fallback） | 无 |
| ToF 交互 | theremin、手掌距离 | 无 |
| 策略推理 | ONNX Runtime，CPU；支持 LSTM | ONNX Runtime，CPU；仅前馈；四个模型哈希固定 |
| 训练 | 独立 `microduck_rl`（MuJoCo/PPO） | 内嵌 `microduck_rl`（mjlab/PPO + BAM M6） |

证据：`microduck-pollenrobotics/deploy/robotd.toml:335-364,391-465`；`microduck-pollenrobotics/docs/project/npu-bringup.md:1-15`；`microduck-pollenrobotics/docs/recurrent-policies.md:1-30`；`microduck-hd1910m/README.md:122-133`；`microduck-hd1910m/docs/training.md:1-15`。

### 4.4 运动控制、RL、仿真、URDF、部署

| 项 | Pollen | HD1910M |
|---|---|---|
| 控制核心 | `duck-control`：model/bus/IMU/obs/policy/safety；`robotd` 只做进程外壳 | 同源 `duck-control`，但替换了 I/O 与策略加载 |
| 策略选择 | 优先级：roulade > kick > ground pick > sit/rise > stand > walk；命令幅值选站立 | 参考模式：walk/pick/getup/roulade；无 stand/sit/kick；M6 试验模式另有一套 |
| 动作后处理 | `action_scale=0.9`；头/腿低通 0.5/0.7；电压适应；站立/技能增益切换 | 参考模式强制 `action_scale=1.0`、无外部低通、`gain=200` 令牌；策略内部 EMA 0.45（roulade 0.15） |
| HOME | 全局 `DEFAULT_POSITION` | 每个 ONNX `default_joint_pos` |
| 训练 | 外部 `microduck_rl`；与部署同一观测契约 | 内嵌 `microduck_rl`；BAM M6；但部署的是 xgoduck reference 权重，**不是本地 PPO 检查点** |
| 仿真 | `microduck-pollenrobotics/scripts/duck-sim`：真实 daemons + MuJoCo body；可多 duck 容器；50.0/50.0 Hz 实测 | `microduck-hd1910m/scripts/run_sim.py`：真实 `robotd` + App 后端 + MuJoCo body；单机；固定基座用于协议测试 |
| URDF/MJCF | MJCF 是运动学/动力学单一来源；无 URDF | URDF 仅 visual（无 inertial）+ MJCF 用于 RL；两套模型 |
| 部署 | 签名 release + systemd + 健康门 + 回滚；`microduck-pollenrobotics/scripts/dev-push.sh` | `microduck-hd1910m/scripts/build.sh arm64` + `rsync` + venv ORT + `microduck-hd1910m/scripts/run_hardware.sh`；无签名/回滚 |
| OTA | 有 | 无 |
| 日志/诊断 | journald、`robotctl health/monitor`、update log、vetbook、telemetry | journald、`/api/health`、`robotctl monitor`、feedback JSON |
| 测试（仓库记录，未在本次审查中复跑） | 942 tests + 60 board assertions + CI | 367 Rust + 7 backend + 12 Python；无 CI；`hardware_tested=false` |

证据：`microduck-pollenrobotics/CONTRIBUTING.md:18-45,64-67`；`microduck-pollenrobotics/docs/design/simulation.md:1-30`；`microduck-pollenrobotics/docs/project/slice-2-bringup.md:27-31`；`microduck-hd1910m/docs/training.md:3-15`；`microduck-hd1910m/scripts/run_sim.py:1-40`；`microduck-hd1910m/docs/release_validation.json:3,17-22`；`microduck-hd1910m/docs/update_20261006.md:9-14`。

**HD1910M 的“训练—部署”关系要看清：**

- 发布的四个 ONNX 是“未修改的 Reference 四个 ONNX”，不是本机 PPO 续训检查点；训练目录里的 M6 环境是研究环境。`[事实]`（`microduck-hd1910m/docs/training.md:3-5`）
- 生产配置 `reference_native=true`，策略路径是 `reference_runtime_20261005/hd1910_*.onnx`；M6 试验默认关闭（`supported_m6=false`）。`[事实]`（`microduck-hd1910m/radxa/reference_native.toml:5-15`）
- 因此不能把“HD1910M 有 RL 训练代码”理解为“部署模型由该训练代码产出”。这是一个**参考权重适配 + 研究训练环境**的组合。`[事实/推断]`
- `microduck-hd1910m/radxa/reference_policy.py` 是同一契约的 Python 参考实现（观测拼装、HOME 换算、EMA、技能切换），用于协议/回放测试；生产控制路径是 Rust。`[事实]`（`microduck-hd1910m/radxa/reference_policy.py:1-10`）

### 4.5 OTA、日志、诊断、测试

| 项 | Pollen | HD1910M |
|---|---|---|
| 发布签名 | CI 内 minisign；每个 release 目录带 `version.toml` | 无 |
| 原子切换 | `releases/<ver>/` + `current` symlink | 无；`rsync` 到新目录 |
| 健康门 | achieved Hz/stall/连续错误；失败自动回滚（可配） | 无 |
| 回滚 | `update rollback`、boot counter、golden 回退 | 无；手工保留旧目录 |
| 日志 | journald + 持久 update log | journald；`journalctl -u microduck-hd1910` |
| 诊断 | `robotctl health/monitor`、vetbook、telemetry | `/api/health`、`robotctl monitor`、feedback JSON |
| 测试 | 单测 + board-test 60 断言 + 真实故障注入 | 协议/仿真测试；无实机；3 个外部模型测试默认忽略 |
| 服务监督 | 每服务 systemd unit + watchdog/restart | 单 unit，`Restart=no` |

证据：`microduck-pollenrobotics/docs/design/updater-design.md:1-40`；`microduck-pollenrobotics/docs/design/architecture.md:75-79,554-648`；`microduck-pollenrobotics/docs/README.md:24`；`microduck-pollenrobotics/CONTRIBUTING.md:64-67`；`microduck-hd1910m/scripts/install_service.sh:16-20`；`microduck-hd1910m/scripts/deploy.py:30-41`；`microduck-hd1910m/docs/release_validation.json:3-15`。

### 4.6 开源、许可、文档、复刻难度、维护成熟度、扩展性

| 维度 | Pollen | HD1910M |
|---|---|---|
| 代码许可 | Apache-2.0 | 子目录 Apache-2.0；根无 LICENSE；App 无源码 |
| 权重许可 | 策略在 HF，仓库有 policy manifest 契约；各模型许可需按具体 Hub 仓库另查，不能由代码 Apache-2.0 推定 | 上游固定提交无 LICENSE；仓库自述再分发/商用需另行确认 |
| 文档 | 一机制一页，设计与项目记录分离 | README/训练/验证为主；内嵌 0.10 文档已过时 |
| 复刻难度 | 软件可复刻；定制 HAT/结构件是门槛 | 硬件 COTS 易采购；标定/舵机 ID/结构适配是门槛 |
| 维护成熟度 | 1524 commits、CI、release、board tests | 5 commits、无 CI、单次集成快照 |
| 扩展性 | policy channel（HF）、API 版本、社区策略、多传输 | 四个模型硬编码哈希；任务/硬件 profile 门禁；App 闭源 |
| 可审计性 | 高 | 中：代码/配置可审计，但权重/App 不可 |

证据：`microduck-pollenrobotics/LICENSE:1-5`；`microduck-pollenrobotics/docs/README.md:29-56`；`microduck-pollenrobotics/docs/robot/cheatsheet.md:184-308`；`microduck-hd1910m/THIRD_PARTY.md:3-14`；`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:49-55`；`microduck-hd1910m/docs/release_validation.json:38-44`。

---

## 5. 同功能替代/平替矩阵

### 5.1 判定规则（先定义，避免把“相似名字”说成平替）

| 层级 | 含义 | 本报告中的例子 |
|---|---|---|
| **D1 直接替换 / BOM drop-in** | 同封装、同引脚、同协议、同电气/固件语义，换件不改系统 | **未发现** |
| **D2 同角色系统级替换** | 功能角色相同，但协议/供电/寄存器/增益/标定全变，必须改驱动与系统 | HD1910M ↔ XL330 |
| **A 架构重设计** | 连接关系/总线/进程边界改变 | BNO085 + 独立 I2C 替代总线 IMU；USB-UART；单进程 vs 多守护进程 |
| **N 新增** | 原方案没有的新机制 | App UDP 发现；哈希固定策略门禁 |
| **X 发布缺失** | 当前 HD 发布链路无对应；可能来自版本漂移或发布裁剪，不预设为主动删除 | OTA、WebRTC、ToF、音频、BLE |
| **S 软件等价** | 同一契约/接口，换实现或换权重 | 61/14 观测契约；四个 reference 权重 |
| **— 无对应** | 没有可比的对应物 | NFC、面部 LED（zero3 也无） |

**结论先行：HD1910M 对 XL330 是 D2，不是 D1。** 它不是 pin-compatible，也不是 BOM drop-in；不同协议、不同电压、不同寄存器、不同增益语义、不同 ID 方案。`[事实]`

### 5.2 硬件与电子

| # | 原方案组件/机制 | HD1910M 对应项 | 层级 | 收益 | 代价与风险 | 证据 |
|---|---|---|---|---|---|---|
| H1 | Dynamixel XL330 ×15 | Feetech HD1910M ×15 | **D2** | 2S 原生；6 V 数据表堵转约 2×；7.4 V 数据表值约为 XL330-M288 6 V 值的 2.45×；基础规格较齐，但动态/热参数仍未知 | 协议/驱动/标定全换；+45 g；增益语义丢失；无实机验证 | `microduck-pollenrobotics/duck-control/src/model.rs:101-146`；`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json:2-45` |
| H2 | Dynamixel Protocol 2.0 + rustypot 1.8 + fast sync read 0x8A | 手写 FT-SCS 0x82/0x83，1 Mbps | **D2** | 不依赖 rustypot 的 V1 解析；逐帧校验 alarm + reg65；写预算可控 | 自维护协议栈；无 fast sync read 等价物；错误恢复逻辑需自己证明 | `microduck-pollenrobotics/duck-control/Cargo.toml:39-46`；`microduck-hd1910m/microduck/duck-control/src/feetech.rs:1-5,17-23` |
| H3 | `imu_to_dxl` v2（id 200，LSM6DSV16X，SFLP，同一 sync_read） | GY-BNO08X（0x4B，I2C4，SH-2，100 Hz） | **A** | COTS；不占舵机总线；融合四元数；安装旋转可配 | 第二条总线/线束；主机侧 EMA；无板级同步采样；安装标定 | `microduck-pollenrobotics/duck-control/src/imu.rs:1-17`；`microduck-hd1910m/microduck/duck-control/src/bno08x.rs:1-2,175-180` |
| H4 | 定制 RPI Robot HAT / 面板（舵机电源、音频 codec、ToF、LED、IMU） | URT-2/CH343 + D-SUN 降压 + 直接接线 | **A** | COTS、可替换、无 PCB NRE | 失去集成电源/音频/ToF/LED；接线/接地/EMI 风险；装配更繁琐 | `microduck-pollenrobotics/deploy/audio/aic3104-i2c3.dts:1-30`；`microduck-hd1910m/docs/images/01_overview.png`（observer） |
| H5 | 舵机 ID 20–34/10–14；工厂新舵机 ID1@57.6k 可 adoption | ID 1–15；无 adoption | **D2** | 编号直观 | 换舵机必须先离线改 ID；工厂 ID 1 与右踝冲突；“新舵机自动识别”能力丢失 | `microduck-pollenrobotics/duck-control/src/model.rs:105-109`；`microduck-pollenrobotics/docs/robot/cheatsheet.md:506-510`；`microduck-hd1910m/radxa/installation.json` |
| H6 | EEPROM 寄存器断言 + 膝盖 homing offset | 不写 EEPROM；`zero_ticks/direction` 文件 | **A** | 不磨损/不锁死舵机；标定可版本化 | 每台手工标定；无工装；配置错就整体不动 | `microduck-pollenrobotics/duck-control/src/model.rs:113-146`；`microduck-hd1910m/microduck/duck-control/src/feetech.rs:96-100,700-735` |
| H7 | kP 调度（200/160，站立 0.8×） | 固定 P6/D20（嘴 10/20），`gain=200` 令牌 | **X（能力）** | 简单、可预测；避免错误 kP 写入 | 失去站立/技能/行走不同增益；`gain` 参数名不副实 | `microduck-pollenrobotics/deploy/robotd.toml:181-190`；`microduck-hd1910m/microduck/duck-control/src/feetech.rs:48-51,583-587` |
| H8 | `voltage_adapt=true` | `voltage_adapt=false` | **X** | 避免错误缩放 | 包压下降时步态响应变化；参考权重未训练该补偿 | `microduck-pollenrobotics/deploy/robotd.toml:232-236`；`microduck-hd1910m/radxa/reference_native.toml:22` |
| H9 | 2S 直供 XL330（超官方 6 V 额定） | 2S 直供 HD1910M（额定 4.0–8.4 V） | **D2** | 电气匹配更好；不需要关闭过压保护 | 仍需确认 8.4 V 上限与瞬态；数据表值未实测 | `microduck-pollenrobotics/duck-control/src/model.rs:157-176`；Robotis 页面；`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json:21-24` |
| H10 | 无燃料计，舵机电压换算 8.2–6.6 V | 同样无燃料计；`battery_empty_shutdown=false` | **S（降级）** | 复用同一换算 | 不自动断电，存在过放风险 | `microduck-pollenrobotics/duck-control/src/model.rs:157-190`；`microduck-hd1910m/radxa/reference_native.toml:38` |

### 5.3 软件与系统

| # | 原方案组件/机制 | HD1910M 对应项 | 层级 | 收益 | 代价与风险 | 证据 |
|---|---|---|---|---|---|---|
| S1 | 7 守护进程 + 每服务 systemd + 恢复路径 | `robotd` + App 后端，单 unit | **A/X** | 部署简单；依赖少 | 无 configd/updaterd/btd 恢复路径；单点崩溃 | `microduck-pollenrobotics/docs/design/architecture.md:18-20,60-65`；`microduck-hd1910m/scripts/install_service.sh:16-20` |
| S2 | JSON-RPC API v51 + 多传输 | JSON-RPC v23 子集 + HTTP/WS | **X（能力）** | App 简单 | 与 Pollen 客户端不兼容；无 BLE/WebRTC 传输 | `microduck-pollenrobotics/duck-ipc-proto/src/lib.rs:525`；`microduck-hd1910m/microduck/duck-ipc-proto/src/lib.rs:276` |
| S3 | 签名 release + 健康门 + 回滚 + golden | `rsync` + venv + systemd | **X** | 无签名/密钥管理负担 | 无回滚/健康门/防砖；`Restart=no` | `microduck-pollenrobotics/docs/design/updater-design.md:1-40`；`microduck-hd1910m/scripts/deploy.py:30-41` |
| S4 | BLE 配网/配对 + `configd` | WiFi/SSH；无 BLE 服务 | **X** | 少一个守护进程 | 首次配网需 Linux 技能；无手机配网 | `microduck-pollenrobotics/docs/design/architecture.md:81-91,412-437`；`microduck-hd1910m/scripts/build.sh:15-19` |
| S5 | WebRTC 相机/音频/遥操作 | 无 | **X** | 无媒体栈/带宽成本 | 不能看/听/远程驾驶 | `microduck-pollenrobotics/docs/design/architecture.md:440-492`；`microduck-hd1910m/scripts/build.sh:15-19` |
| S6 | ToF theremin/深度 | 发布链路无；旧 `tof` 源码仍内嵌但不构建 | **X** | 少一条 I2C/驱动 | 失去深度交互 | `microduck-pollenrobotics/deploy/robotd.toml:391-433`；`microduck-hd1910m/scripts/build.sh:15-19` |
| S7 | 音频/语音/chorale/pet-detect | 无（`audio.enabled=false`） | **X** | 无 codec 依赖 | 失去声音与麦克风事件 | `microduck-pollenrobotics/deploy/robotd.toml:335-364`；`microduck-hd1910m/radxa/reference_native.toml:34-36` |
| S8 | duck detector（NPU/CPU） | 无 | **X** | 无 NPU/热负担 | 无视觉感知 | `microduck-pollenrobotics/docs/project/npu-bringup.md:1-15`；`microduck-hd1910m/scripts/build.sh:15-19` |
| S9 | 手柄 `padd`/`netpadd` + pad IMU | 无；仅手机 App | **X** | 少输入栈 | 无物理手柄；演示依赖手机 | `microduck-pollenrobotics/CONTRIBUTING.md:78-86`；`microduck-hd1910m/scripts/build.sh:15-19` |
| S10 | NFC 配对 | 无 | **X** | 少硬件 | 无触碰配对 | `microduck-pollenrobotics/nfc/src/main.rs:1-6`；HD 无对应文件 |
| S11 | 61/14 观测/动作契约 | 同 61/14 | **S** | 可复用同一类策略；HD 的四个权重即按此契约 | 动作后处理/增益/HOME 语义不同，不能直接互换权重 | `microduck-pollenrobotics/duck-control/src/obs.rs:1-60`；`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:8-16` |
| S12 | alpha 策略集（velstand/sitstand/ground_pick/kick/roulade/roller） | xgoduck 四模型（walk/pick/getup/roulade） | **S（子集）** | 行走/拾取/起身/翻滚可用 | 无坐站/踢/轮式；起身仅前侧；无 stand 网络 | `microduck-pollenrobotics/deploy/robotd.toml:167-175`；`microduck-hd1910m/radxa/reference_native.toml:9-15`；`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:49-53` |
| S13 | 全局 HOME + policy manifest `action_scale` | 每模型 `default_joint_pos` + 哈希固定 | **S/N** | 异构策略可各自 HOME；防错配 | 硬编码四哈希；换权重需改代码 | `microduck-pollenrobotics/deploy/robotd.toml:162-175`；`microduck-hd1910m/microduck/duck-control/src/policy.rs:455-490` |
| S14 | 动作缩放 0.9 + 头/腿低通 0.5/0.7 | 缩放 1.0 + 无外部低通 + EMA 0.45/0.15 | **S（不同训练配方）** | 匹配 xgoduck 参考权重 | 不能直接套用 Pollen alpha 权重；参数语义变了 | `microduck-pollenrobotics/deploy/robotd.toml:181-197`；`microduck-hd1910m/microduck/robotd/src/control.rs:82-86,712-718` |
| S15 | 跌倒卸力/自动起身 | 跌倒检测存在但 `limp_fall=false` | **X（配置）** | 避免误触发 | 摔倒后不卸力；依赖策略自己恢复 | `microduck-pollenrobotics/deploy/robotd.toml:244-334`；`microduck-hd1910m/radxa/reference_native.toml:39` |
| S16 | 电池空自动断电 | 关闭 | **X（配置）** | 避免误关机 | 过放风险 | `microduck-pollenrobotics/deploy/robotd.toml:330-333`；`microduck-hd1910m/radxa/reference_native.toml:38` |
| S17 | 真实 daemons + MuJoCo 的 duck-sim（多机/容器） | 真实 `robotd` + App + MuJoCo（单机） | **S/N** | 控制代码在环；无需另写 mock | 无多机/容器；固定基座模式不能证明自由站立 | `microduck-pollenrobotics/docs/design/simulation.md:1-30`；`microduck-hd1910m/scripts/run_sim.py:1-40`；`microduck-hd1910m/docs/release_validation.json:17-22` |
| S18 | MJCF 单一模型 | URDF（visual）+ MJCF（RL） | **A** | URDF 可供工具链/可视化 | 两套模型漂移；URDF 无 inertial，不能做动力学 | `microduck-pollenrobotics/kinematics/assets/alpha/robot_walk.xml`；`microduck-hd1910m/robot_description/microduck.urdf`；`microduck-hd1910m/docs/release_validation.json:45-48` |
| S19 | Hub policy channel + manifest | 本地四文件 + 哈希门禁 | **X/N** | 防错配、可审计 | 不能从 Hub 换策略；扩展需改代码 | `microduck-pollenrobotics/docs/robot/cheatsheet.md:184-308`；`microduck-hd1910m/microduck/duck-control/src/policy.rs:455-490` |

---

## 6. 创新点表

> 说明：**“本仓库内首次实现”不等于“行业首创”**。没有检索到更早同源代码的，标“未确证”，不称首创。

| # | 类别 | 内容 | 是否确证为 HD1910M 首创 | 依据/说明 |
|---|---|---|---|---|
| I1 | 硬件 | 在 Pollen alpha 底盘上换装 HD1910M（2S 原生；6 V 同压数据表堵转约 2×） | **未确证（且不是全新构型）** | 底盘来自 Pollen，四个权重来自 LuwuDynamics xgoduck；这些证据不能证明或否定谁最先完成机械换装，故只能确认本仓库的集成实现；`microduck-hd1910m/THIRD_PARTY.md:7-10` |
| I2 | 硬件 | BNO085 I2C + SH-2 的原生 Rust 接入（0x4B，100 Hz，安装旋转，陀螺 EMA） | **未确证** | 实现见 `microduck-hd1910m/microduck/duck-control/src/bno08x.rs:1-2,74-78,175-180,228`；未检索更早同源；BNO085 本身是通用器件 |
| I3 | 集成 | 手写 FT-SCS 传输：逐帧 alarm + reg65 校验、3 ms 写预算、100 Hz 反馈、陈旧目标拒绝 | **未确证** | `microduck-hd1910m/microduck/duck-control/src/feetech.rs:1-5,17-23,240-300`；工程实现明确，但无“首创”证据 |
| I4 | 集成 | 不写 EEPROM、默认只读、`calibration_verified`/`imu_pose_verified` 门禁 | **未确证** | `microduck-hd1910m/microduck/duck-control/src/feetech.rs:92-100`；`microduck-hd1910m/scripts/configure.py:40-46`；安全工程做法，非行业首创 |
| I5 | 集成 | 四个 reference ONNX 的 SHA256 硬编码 + 关节顺序 + 每模型 HOME 校验 | **未确证** | `microduck-hd1910m/microduck/duck-control/src/policy.rs:455-490`；比 Pollen 的全局 HOME 更细，但“哈希固定权重”是常见供应链做法 |
| I6 | 集成 | ONNX `task_id`/`hardware_profile`/`deployment_ready` 元数据门禁，阻止 XL330 策略误装到 HD | **未确证** | `microduck-hd1910m/microduck/duck-control/src/policy.rs:300-380`；明确的防错配设计，无首创证据 |
| I7 | 软件/控制 | 参考模式强制 `action_scale=1.0`、无外部低通、`gain=200` 令牌，匹配 xgoduck 权重 | **否** | 来自 xgoduck 参考运行时；`microduck-hd1910m/microduck/robotd/src/control.rs:82-86`；`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:10-16` |
| I8 | 软件/控制 | 四类 I/O 后端（Dynamixel / Python bridge / native Feetech / sim）按端口前缀选择 | **未确证** | `microduck-hd1910m/microduck/robotd/src/main.rs:1104-1145`；架构上灵活，但不是新算法 |
| I9 | 研究 | BAM M6 执行器模型 + 数据表 provisional profile + 仿真延迟/电压 | **否（复用+工程化）** | BAM 来自 Rhoban；M6 参数来自 ReferenceDynamics/hd1910_rl；`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/cpu_hd1910_bam.py:1-8`；`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json:5` |
| I10 | 研究 | 真实 `robotd` 二进制 + App 后端跑 MuJoCo body 的单机 sim | **否** | Pollen `duck-sim` 已是同一思路且更强（多机/容器）；`microduck-pollenrobotics/docs/design/simulation.md:1-30` |
| I11 | 工程复用 | 复用 Pollen 的 61/14 观测契约、关节名、底盘几何、MJCF/URDF 网格 | **否** | `microduck-pollenrobotics/duck-control/src/obs.rs` 与 HD 同源；`microduck-hd1910m/robot_description/microduck.urdf` 仍引用 XL330/Pi 网格 |
| I12 | 交互 | Rust axum App 后端：WS 状态流、单 client owner、epoch/time 过期、UDP 发现 | **未确证** | `microduck-hd1910m/microduck_app/backend/src/main.rs:20-40,124-172,394-437`；通用 Web 控制模式，无首创证据 |

**总体判断：** HD1910M 的“创新”主要是**集成创新与工程复用**，没有证据证明它是硬件构型或控制算法首创。把它描述成“HD1910M 发明了新步态/新机器人”会错误归因 Pollen 的底盘/观测契约与 xgoduck 的权重/参考运行时。`[推断]`

---

## 7. 优势、劣势、权衡、适用场景与选型建议

### 7.1 HD1910M 的优势

1. **执行器电气匹配更好。** HD1910M 额定 4.0–8.4 V，直接吃 2S；XL330 额定 3.7–6.0 V，Pollen 靠关闭过压保护位在 2S 上运行。`[事实]`
2. **数据表堵转指标更高。** 6 V 同压下为 1.18 N·m vs XL330-M288 的 0.60 N·m；HD 在 7.4 V 下为 1.47 N·m。它为抬腿/起身/翻滚提供更大的瞬时过载潜力，但堵转不是持续输出指标，实际收益必须结合温升、回差、寿命和实机动作测试判断。`[事实/推断]`
3. **COTS 电子，替换路径更简单。** Radxa、URT-2、GY-BNO08X、D-SUN 都是通用模块，不依赖定制 HAT；但精确 SKU、当前库存和采购价格仍需确认。`[事实/未确认]`
4. **原生 Rust 控制路径。** 生产路径不经过 Python；`robotd` 直接讲 FT-SCS，依赖面比 Pollen 的 GStreamer/媒体栈小。`[事实]`
5. **标定与来源可审计。** 显式 `microduck-hd1910m/radxa/installation.json`、SHA256 固定权重、`calibration_verified` 门禁、默认不写 EEPROM；对论文复现/实验记录友好。`[事实]`
6. **策略契约门禁严格。** 关节顺序、HOME、任务族、硬件 profile 都在加载时检查。M6 实验路径特意要求 `deployment_ready=false`，与“仅限受支持台架实验、非生产验收”的定位一致，可避免把未完成部署认证的模型误当正式策略；这不是笔误，也不表示生产模型应以 `false` 发布。`[事实]`
7. **总线故障处理细。** 逐帧 alarm/reg65、部分使能拒绝、扭矩回读、目标饱和到固件行程、3 ms 写预算；这些是实机调试会咬人的点。`[事实]`
8. **单机部署简单。** 两个进程、一个 systemd unit、一个 HTTP 端口；没有 7 个守护进程的编排成本。`[事实]`

### 7.2 HD1910M 的劣势/回归

1. **没有实机验收。** `hardware_tested_this_release=false`；所有动作结论来自 MuJoCo/协议测试。`[事实]`
2. **发布链路不提供相机/音频/ToF/LED/NFC/手柄能力。** 只有 `robotd` + App 后端；相机只是接线，音频关闭，LED 协议都没有。`[事实]`
3. **没有 OTA/回滚/健康门。** `rsync` 传输，`Restart=no`，无签名、无 boot counter、无 golden 回退。`[事实]`
4. **默认网络不安全。** 无 token 的 `0.0.0.0:38880`，仅靠“可信局域网”约定。`[事实]`
5. **标定负担重。** 15 个关节零位/方向 + IMU 安装四元数全手工；没有标定向导/工装；示例文件故意不可运动。`[事实]`
6. **失去 Pollen 的增益/电压/跌倒/电池保护。** `gain` 变成令牌，`voltage_adapt=false`，`limp_fall=false`，`battery_empty_shutdown=false`。`[事实]`
7. **运动能力是子集。** 无坐站、踢球、轮式；起身仅前侧；翻滚是动态保持；直行偏航未解。`[事实]`
8. **分叉冻结在 0.10.0。** 失去 0.11–0.18.9 的更新/遥测/复发策略/双层配置；BLE/媒体/ToF 在 0.10 已有源码但本发布未构建；内嵌文档已过时。`[事实/推断]`
9. **App/权重不可完全复现。** APK 无源码、debug 签名；四个 ONNX 上游无 LICENSE。`[事实]`
10. **执行器模型未辨识。** BAM M6 参数是外部参考，`status=datasheet_based_provisional_NOT_calibrated`，且本地 M6 JSON 的 `actuator` 字段写的是 `sts3215`（`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/hd1910_1910_m6.json:1`）；仿真与实机有 sim2real gap。`[事实]`
11. **维护面薄。** 5 个提交、无 CI、无上游同步历史；长期维护成本高。`[事实]`

### 7.3 权衡

| 取舍 | 得到 | 失去 |
|---|---|---|
| HD1910M 换 XL330 | 2S 原生、扭矩、COTS | 协议/驱动/标定/增益语义全换；+45 g；无实机验证 |
| COTS USB-UART + I2C IMU | 可替换、无定制板 | 线束/接地/EMI；失去同一总线同步采样；装配复杂 |
| 不写 EEPROM + 显式标定 | 安全、可审计、不锁舵机 | 手工标定；换舵机必须先改 ID；无 adoption |
| 四模型哈希固定 | 防错配、可复现 | 不能从 Hub 换策略；扩展需改代码 |
| 少守护进程 | 部署简单 | 无恢复路径/OTA/BLE/媒体隔离 |
| LAN HTTP/WS | 简单、手机可用 | 无远程/NAT/TLS/默认认证 |
| 复用 Pollen 底盘 | 成本低、几何成熟 | 结构/CAD 未更新；URDF 仍 Pi/XL330 网格 |

### 7.4 适用场景

**适合 HD1910M：**

- 研究 HD1910M 执行器在双足小机器人上的表现（扭矩、热、延迟、磨损）。
- 单机、可信局域网、有 Linux/SSH 能力的实验室。
- 需要“真实控制代码在环”的 MuJoCo 验证，且不需要相机/音频。
- 作为“如何把一个新舵机接进 Pollen 控制核心”的参考实现。

**不适合 HD1910M：**

- 产品/客户交付、无人值守、远程遥操作、公共网络。
- 需要相机/麦克风/扬声器/ToF/LED/NFC/手柄的演示。
- 需要 OTA、回滚、健康门、多机编队。
- 需要坐站/踢球/轮式/全姿态起身的动作集。
- 需要明确再分发/商用许可的发布。

### 7.5 选型建议

1. **要完整机器人能力 → Pollen 0.18.9 主线。** 它的更新/媒体/远程/测试/文档是产品级；HD1910M 在这些维度是明显回退。
2. **要评估 HD1910M → 用 HD1910M 作为“执行器参考实现”，但不要把它当产品基线。** 先在自己的台架上复测堵转/温升/延迟/回差，再谈步态。
3. **要长期用 HD1910M → 把 `FeetechIo`/BNO085/标定门禁回流到当前 Pollen**，作为一个新的 `RobotIo` 后端 + 板型配置；这样保留 updater/BLE/媒体/远程，而不是维护 0.10 分叉。
4. **要复现论文/实验 → HD1910M 的显式标定与哈希固定有价值**，但必须先解决权重许可与实机验证；否则只能作为内部研究快照。
5. **安全底线：** 不要把 HD1910M 默认的 `0.0.0.0:38880` 无 token 模式暴露到任何不可信网络；至少设置 `MICRODUCK_APP_TOKEN` 并绑定回环/内网。`[事实/建议]`

---

## 8. 事实/推断/未确认清单

| 编号 | 陈述 | 级别 | 依据 |
|---|---|---|---|
| F1 | 两者共享 15 关节 alpha 几何与关节名/限位 | 事实 | `microduck-hd1910m/robot_description/microduck.urdf:42,485,539` vs `microduck-pollenrobotics/kinematics/assets/alpha/robot_walk.xml:24-43` |
| F2 | HD 的 workspace 是 0.10.0，Pollen 是 0.18.9 | 事实 | `microduck-hd1910m/microduck/Cargo.toml:72`；`microduck-pollenrobotics/Cargo.toml:83` |
| F3 | HD 发布物只构建 robotd/robotctl/App 后端 | 事实 | `microduck-hd1910m/scripts/build.sh:15-19` |
| F4 | HD 本版无实机测试 | 事实 | `microduck-hd1910m/docs/release_validation.json:3` |
| F5 | HD 四个 ONNX 来自 xgoduck 固定 commit | 事实 | `microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:2-6` |
| F6 | HD 的 BAM M6 参数是外部参考、未辨识 | 事实 | `microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json:5`；`microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/cpu_hd1910_bam.py:1-8` |
| F7 | HD 默认无认证 LAN 控制 | 事实 | `microduck-hd1910m/scripts/run_hardware.sh:14-16` |
| F8 | HD 根目录无 LICENSE，权重上游无 LICENSE | 事实 | `microduck-hd1910m/THIRD_PARTY.md:3,10`；`microduck-hd1910m/radxa/references/reference_runtime_20261005/manifest.json:54` |
| F9 | Pollen 用 2S 直供 XL330，超出官方 6 V 额定 | 事实 | `microduck-pollenrobotics/duck-control/src/model.rs:157-176`；Robotis 页面 |
| F10 | Pollen 有签名 OTA/健康门/回滚 | 事实 | `microduck-pollenrobotics/docs/design/updater-design.md:1-40` |
| I1 | HD 的缺失中一部分是 0.10 分叉导致，而非主动裁剪 | 推断 | 版本号 + `microduck-hd1910m/THIRD_PARTY.md:14` |
| I2 | HD 的相机/音频/LED 硬件即使存在也无软件路径 | 推断 | `microduck-hd1910m/scripts/build.sh` 无 mediad；`microduck-hd1910m/radxa/reference_native.toml:34-36` |
| I3 | HD 的 URDF 不能用于动力学 | 推断 | `microduck-hd1910m/robot_description/microduck.urdf` 无 inertial；MJCF 才有 |
| I4 | HD 的 +45 g 电机质量已进入仿真质量修正 | 推断 | `microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/replica_mass_20261002.json:13` |
| I5 | Pollen 的超压使用可能影响寿命 | 推断 | 官方额定 6 V vs 2S 8.2 V（`microduck-pollenrobotics/duck-control/src/model.rs:157-176`） |
| U1 | HD 的 CSI 相机具体型号 | 未确认 | `microduck-hd1910m/README.md:15` 只说 22-pin；照片无法辨认 |
| U2 | HD 的电池型号/容量 | 未确认 | 照片无电池；`microduck-hd1910m/README.md:13-14` 只写外部 7.4–8.4 V |
| U3 | HD 的整机尺寸/重量 | 未公开 | `microduck-hd1910m/microduck_rl/src/mjlab_microduck/actuator/replica_mass_20261002.json:12` 的 `whole_robot_measured_mass_kg=null` |
| U4 | HD 的实测步速/续航/温升 | 未公开 | 无实机数据（`microduck-hd1910m/docs/release_validation.json:3`） |
| U5 | HD 的精确分叉上游 commit | 未确认 | `microduck-hd1910m/THIRD_PARTY.md:14`；无上游 remote/history |
| U6 | HD1910M 与 XL330 的安装孔/输出轴是否直接兼容 | 未确认 | 仓库未给孔位/轴/连接器对照 |
| U7 | Pollen 的定制 HAT/结构件是否开源可采购 | 未确认 | 本仓库不含 CAD/原理图 |
| U8 | 两方案 BOM 成本 | 未公开 | 无价格数据 |

---

## 9. 来源索引

### 9.1 Pollen（`microduck-pollenrobotics`）

> 本节条目省略前缀 `microduck-pollenrobotics/`；完整路径为该前缀加条目。

- `README.md:25-27,49-66` — 25 cm/800 g、RK3566、50 Hz、15 舵机；行走/翻滚/拾取/起身/坐/踢/轮式。
- `CONTRIBUTING.md:8-21,35,64-67,77-117` — Rust 1.89/1.94、942 tests、60 board assertions、服务/库布局。
- `LICENSE:1-5` — Apache-2.0。
- `docs/design/architecture.md:18-20,43-58,75-91,110-142,169-209,224-236,256-276,383-408,412-492,523-539` — 服务拆分、Dynamixel 总线、状态归属、JSON-RPC、socket ACL、LED、API/传输、远程、safety 权威。
- `docs/design/robotd-design.md:10-13,21-44,46-80,145-157,271-334,583-590` — 只支持 alpha/v2 板、总线拓扑、端口独占、tick、fast sync read、跌倒。
- `docs/design/updater-design.md:1-40` — 更新目标/非目标、签名/原子/回滚。
- `docs/design/simulation.md:1-30` — duck-sim twin。
- `docs/robot/cheatsheet.md:184-308,506-510,553-589` — 策略通道、换舵机 adoption、vetbook。
- `docs/robot/install-dev.md:16-17` — Armbian 26.2.1 Minimal。
- `docs/project/slice-2-bringup.md:27-31` — 50.0 Hz、3/15022 missed。
- `docs/project/media-bringup.md:65-66` — IMX219/OV5647。
- `docs/project/npu-bringup.md:3` — RK3566 0.8 TOPS。
- `deploy/robotd.toml:24-48,56-120,142-197,232-334,335-344,391-481,564-627,648-700` — 板型、总线、控制、策略/增益/电压、安全、音频、ToF/头 IMU、媒体、手柄限幅。
- `deploy/audio/aic3104-i2c3.dts:1-30` — TLV320AIC3104 / RPI Robot HAT / I2C3 400 kHz。
- `duck-control/src/model.rs:101-146,157-190` — XL330/1 Mbps/寄存器/膝盖 homing/电池 8.2–6.6 V。
- `duck-control/src/imu.rs:1-17` — LSM6DSV16X SFLP，12 字节块。
- `duck-control/src/safety.rs:40` — XL330 位置范围。
- `duck-control/src/obs.rs:1-60` — 61 维观测布局。
- `duck-ipc-proto/src/lib.rs:525` — API_VERSION 51。
- `kinematics/assets/alpha/robot_walk.xml:1-80` — MJCF 质量/关节/限位。
- `tof/src/sensor.rs:8-10` — VL53L5CX/VL53L8CX。
- `nfc/src/main.rs:1-6` — CLRC663/ST25R100。
- 官方/外部：<https://github.com/pollen-robotics/microduck>、<https://github.com/pollen-robotics/microduck_rl>、<https://github.com/pollen-robotics/microduck-app>、<https://pollen-robotics.com/microduck>、<https://huggingface.co/pollen-robotics/microduck-policies>、<https://github.com/pollen-robotics/duck_detector>、<https://github.com/pollen-robotics/microduck-gst-plugins>。

### 9.2 HD1910M（`microduck-hd1910m`）

> 本节条目省略前缀 `microduck-hd1910m/`；完整路径为该前缀加条目。

- `README.md:3,9-19,29-40,46-56,74-78,82-97,99-118,122-133,137-144` — 接线、ID、零位、HOME、APK、构建/部署、模型/目录。
- `THIRD_PARTY.md:3-14` — 来源/许可边界。
- `docs/training.md:3-15` — 发布权重不是本地 PPO 检查点；训练/部署核对项。
- `docs/update_20261006.md:9-26` — 测试数、无实机、起身/翻滚指标、后侧失败。
- `docs/release_validation.json:3-48` — `hardware_tested=false`、367 tests、APK debug、URDF 70 refs。
- `radxa/reference_native.toml:3-40` — 50 Hz、四模型、scale/lowpass/voltage、audio/safety。
- `radxa/installation.json:1-25` — 15 关节 ID/zero/direction、IMU mount、verified=false。
- `radxa/references/reference_runtime_20261005/manifest.json:2-55` — xgoduck 来源、simulation_only、61/14、哈希、EMA、license。
- `radxa/reference_policy.py:1-10,60-120,150-220` — 参考策略契约/校准/观测/EMA。
- `microduck/duck-control/src/feetech.rs:1-5,17-23,48-51,92-100,583-597,700-735,1048-1100` — FT-SCS、预算、增益、校准门、目标写入。
- `microduck/duck-control/src/bno08x.rs:1-2,175-180,228` — BNO085 SH-2、0x4A/0x4B、100 Hz。
- `microduck/duck-control/src/model.rs:9-40,77-95,107-127` — 15 关节、旧 Dynamixel ID/常量、电池。
- `microduck/duck-control/src/policy.rs:300-380,455-490` — 元数据门禁、四哈希、joint_names/HOME。
- `microduck/robotd/src/control.rs:82-86,712-718` — 参考模式约束、EMA。
- `microduck_app/backend/src/main.rs:20-40,74,124-172,299,394-437` — 命令校验/限幅、过期、发现、API 23、token/bind。
- `scripts/build.sh:15-19` — 只构建三个二进制。
- `scripts/install_service.sh:16-20` — 单 unit、Restart=no。
- `scripts/deploy.py:30-41` — rsync，不重启、不改标定。
- `scripts/configure.py:40-46` — 生成 feetech 配置、0x4B、allow_motion。
- `scripts/run_hardware.sh:10-25` — flock、0.0.0.0、unset token、两个进程。
- `microduck_rl/src/mjlab_microduck/actuator/reference_hd1910_profile.json:2-45` — HD-1910-C001 数据表参数/`provisional_NOT_calibrated`。
- `microduck_rl/src/mjlab_microduck/actuator/cpu_hd1910_bam.py:1-8` — 外部 HLS1910 M6 参考、非本机辨识。
- `microduck_rl/src/mjlab_microduck/actuator/replica_mass_20261002.json:2-14` — 未称重、+45 g 修正、质量不确定。
- `robot_description/microduck.urdf:42,485,539,548` — 仍引用 XL330/Pi Zero/RPI HAT/speaker 网格。
- 图像（observer 观察）：`docs/images/01_overview.png`（D-SUN、GY-BNO08X、URT-2/CH343、7.4–8.4 V、未通电验证）、`docs/images/04_photo_imu_power.png`、`docs/images/05_photo_usb_servo_camera.png`。
- 官方/外部：<https://github.com/zhuoligetu123/microduck-hd1910m>、<https://github.com/LuwuDynamics/xgoduck_runtime_arduino/tree/8cdbbd84710d856581982c9eaf0d5e2970666232/python>、<https://github.com/Rhoban/bam>。
- 器件官方：<https://emanual.robotis.com/docs/en/dxl/x/xl330-m288/>。

---

## 10. 限制与自校验

### 10.1 本报告的限制

1. **没有实机。** 所有关于 HD1910M 的动作/热/延迟结论都只到代码、配置、仿真记录层面；本报告不替代实机验收。
2. **没有价格。** 两个仓库都没有 BOM 报价，本报告不做成本比较。
3. **没有续航/步速/整机重量。** Pollen 只有 README 的 25 cm/800 g；HD 的 `whole_robot_measured_mass_kg` 为 null。
4. **没有精确分叉 commit。** HD 的 `THIRD_PARTY.md:14` 明确说源码来自含未提交修改的工作区；0.10.0 只是 workspace 版本，不能证明分叉点。
5. **没有 App/权重内部。** APK 无源码；ONNX 只做了字符串级元数据检查（`task_id` 不存在，`default_joint_pos`/`joint_names` 存在），没有做图级数值审计。
6. **没有硬件 CAD/原理图。** Pollen 仓库不含；HD 只有 STL/URDF，没有 STEP/装配图。
7. **图像结论来自 observer。** 型号/接线以照片可读丝印为准；不可读处未猜。
8. **Pollen 的板型差异。** 面部 LED/NFC/头 IMU 只在 beta/face-board-v1 上成立；zero3 没有面部 LED。报告已按板型限定。

### 10.2 已执行的校验

- `git submodule status` 确认两个子模块固定在用户指定 commit：`59d5117…`、`da34a22…`。
- `diff -rq --exclude=.git` 对比 Pollen 与 HD 内嵌 `microduck`，确认新增/缺失文件与“源码在但不构建”的边界。
- `git rev-list --count HEAD`：Pollen 1524、HD 5；HD 全部提交日期为 2026-10-06。
- 读取并核对 `Cargo.toml` 版本：Pollen 0.18.9、HD 0.10.0。
- 解析 `reference_hd1910_profile.json`、`replica_mass_20261002.json`、`manifest.json` 的 JSON 字段；确认 `provisional_NOT_calibrated`、`whole_robot_measured_mass_kg=null`、`simulation_only=true`、`licensing` 文本。
- 对 URDF 做网格引用/ inertial 检查：70 个 visual mesh refs、15 次 `xl330.stl`、`pcb__raspberry_pi_zero_2_w.stl`/`elec_rpi_robot_hat_pcb.stl`/`speaker.stl`、无 inertial。
- 对 MJCF 的 15 个 mass 属性求和：Pollen 0.744 kg、HD 0.737 kg（仅 body，不含未建模件）。
- 用 `nl -ba` 核对报告中引用的行号。
- 只写本文件；未修改任何子模块或其他文件。

---

*报告完。*
