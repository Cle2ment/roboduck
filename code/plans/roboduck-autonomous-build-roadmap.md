# Roboduck 自主构建 Roadmap

> 前提：Roboduck 的机械与电子配置以 **HD1910M 版本为准**（Radxa ZERO 3W、15 个 HD1910M、BNO08x），不是 Pollen 的 XL330 方案，也不是 XGO-Duck 的 UNO Q 方案。
>
> 总体策略：**用 HD1910M 完成同构硬件接入，用 Pollen 建立长期控制与软件架构，用 XGO-Duck 补齐制造、装配和 Feetech 训练实践。先复现安全基线，再做自己的算法。**

## 1. 三个项目各自最值得利用的优点

| 项目 | 开源优势 | 最适合 Roboduck 参考的内容 | 不能直接照搬的部分 |
| --- | --- | --- | --- |
| **Pollen Robotics MicroDuck** | 产品化程度最高；控制、感知、手柄、远程访问、更新和回滚形成完整体系。`robotd` 独占电机与安全控制，50 Hz 控制环与 IPC 解耦；真实守护进程可直接连接 MuJoCo；另有 PPO、域随机化、ONNX 导出和策略清单机制。 | 服务边界、安全状态机、运动学/里程计、真实运行时仿真、策略管理、CI/OTA/健康检查。 | 当前运行时面向 XL330、总线 IMU 和定制 HAT；不能替换配置就让 HD1910M 工作。当前仓库也不是完整机械制造包。 |
| **HD1910M MicroDuck** | 与 Roboduck 硬件最接近；已经给出 FT-SCS 舵机驱动、BNO08x 独立 I²C 接入、接线、ID、零位/HOME、模型加载门禁、部署脚本、MuJoCo 和 HD1910M/BAM 训练环境。 | 首次上电、驱动与标定、61 维观测/14 维动作契约、参考 ONNX、仿真与部署、HD1910M 执行器建模。 | 机械/BOM/装配资料不完整；公开模型不是本仓库重新训练的产物；已有结果主要是仿真，不能当作实机验收。其软件基线较旧，不宜永远停留在该分叉。 |
| **XGO-Duck** | 制造资料最完整；有整机 BOM、STL/3MF、25 页装配指南、PCBA 原理图与生产资料、打印和故障排查文档。配套运行时提供浏览器校准，RL 项目提供 Feetech 1910/BAM 的适配经验。 | 采购核对、试打印、干装配、线束检查、逐舵机配置流程、构建记录，以及 Feetech 执行器训练参数的研究方法。 | UNO Q + STM32、QMI8658A、扩展板、舵机 ID/零位和运行时均与 Roboduck 不同；其 PCBA、增益和校准值不能复制到 HD1910M 硬件。 |

**结论：**三者不是可任意拼接的三个固件，而是三种不同硬件变体。Roboduck 应复用其**接口、方法和工具链**，而不是同时运行三套控制栈。模型维度相同也不代表策略兼容，几何、HOME、关节顺序、动作语义、执行器动态和标定必须同时匹配。

## 2. 推荐目标架构

```mermaid
flowchart TD
    Clients["手柄 / App / 自主行为 / 视觉交互"]
    Behavior["行为与技能状态机"]
    Policies["策略调度：walk / getup / pick …"]
    Robotd["50 Hz robotd<br>观测 → ONNX → 目标 → 安全限幅"]
    IO["RobotIo 硬件抽象层"]
    Servos["FT-SCS / HD1910M"]
    IMU["BNO08x / I²C4"]

    Clients -->|"仅发送运动意图"| Behavior
    Behavior --> Policies
    Policies --> Robotd
    Robotd --> IO
    IO --> Servos
    IMU -->|"姿态反馈"| IO
```

- **近期 bring-up：**先以 HD1910M 的 `duck-control` + `robotd` 为基线，减少新增变量。
- **长期维护：**将 HD1910M/BNO08x 驱动和标定适配到 Pollen 当前架构；不要让媒体、网络或自主行为直接访问电机。
- **全程只保留一个电机写入者。** Pollen 与 HD1910M 的两个 `robotd` 不得同时控制同一总线。
- **嘴部单独处理。** 基线策略输出 14 个关节，嘴是第 15 路；不要误把嘴加入 RL 动作数组。

## 3. 分阶段实施路线

### P0：造出可测试的硬件，并复现安全基线

| 步骤 | 主要工作与交付物 | 重点参考 | 进入下一步的验收门 |
| --- | --- | --- | --- |
| **0. 冻结基线与接口** | 锁定三个上游 commit、舵机批次、主控系统、模型哈希；编写 `roboduck_hw_profile`、关节名称表、坐标系和许可证清单。 | Pollen [`docs/policy-manifest.md`](../vendor/microduck/microduck/docs/policy-manifest.md)；HD [`README.md`](../vendor/microduck/microduck-hd1910m/README.md)、[`THIRD_PARTY.md`](../vendor/microduck/microduck-hd1910m/THIRD_PARTY.md)；XGO [`UPSTREAM.md`](../vendor/xgoduck/xgoduck_hardware/UPSTREAM.md)。 | 所有资产的来源和许可状态（包括“未明确”）均有记录；关节顺序、61 维观测、14 维动作、50 Hz、HOME 与动作后处理均有书面定义。 |
| **1. 机械采购、打印与干装配** | 建立 Roboduck 自己的精确 BOM；先试打舵机座/轴承位，再打印全套；完成无电干装配、活动范围与线束检查；实测整机及关键连杆质量、质心。 | **HD 为主：**关节 ID、URDF 和实际结构；**XGO 为方法参考：**[`BOM.md`](../vendor/xgoduck/xgoduck_hardware/BOM.md)、[`docs/PRINTING.md`](../vendor/xgoduck/xgoduck_hardware/docs/PRINTING.md)、[`Assembly_Guide.pdf`](../vendor/xgoduck/xgoduck_hardware/Assembly_Guide.pdf)、[`docs/BUILD_GUIDE.md`](../vendor/xgoduck/xgoduck_hardware/docs/BUILD_GUIDE.md)。 | 15 关节无卡滞，左右件与轴向正确，线缆全行程不夹线；实物尺寸和质量已记录。不要混用不同版本的 XGO 结构件。 |
| **2. 电源、电气与安全** | 按实物绘制 Roboduck 原理图和线束图；核算 2S 舵机电源、5 V 主控电源、压降和峰值电流；加入保险、总开关、外部断电/支撑工装和电压温度采集。 | **HD：**README 第 1 节的 URT-2、I²C4、舵机电源和 5 V 接线，且必须使用校正版接线；**XGO：**BOM/PCBA 的制造检查方法与故障排查流程，而非其电路参数。 | 断电检查极性/短路；空载、堵转风险和长时运行的电压/温升均受控；主控不因舵机负载掉电。 |
| **3. 单舵机与总线台架** | 每次只接一台舵机，按 HD 的 1–15 分配 ID；保存固件寄存器转储，确认波特率、模式、方向、反馈和故障项；再逐步扩展至 15 路；IMU 单独验证坐标轴与采样。 | HD [`microduck/duck-control`](../vendor/microduck/microduck-hd1910m/microduck/duck-control)、`scripts/configure.py` 和 `scripts/run_hardware.sh`；XGO 构建指南中的“一次一个舵机”和标签管理方法。 | 默认只读模式可稳定枚举所有设备；无重复 ID、丢帧和异常发热；急停/卸力行为经过支撑状态测试。**不使用 XGO 的 10–34 ID 或零位；优先原生 `feetech:` 后端，不依赖未发布的 `hd1910:` Python 桥。** |
| **4. 零位、HOME、IMU 与数字模型标定** | 逐关节测量 `zero_ticks/direction`；区分编码器零位与策略 HOME；测定 IMU 安装旋转；更新 URDF/MJCF 的几何、碰撞、质量、质心、惯量和执行器参数。 | HD README 第 2–4 节、[`robot_description/`](../vendor/microduck/microduck-hd1910m/robot_description)、[`radxa/installation.json`](../vendor/microduck/microduck-hd1910m/radxa/installation.json)；Pollen `kinematics/`、`odometry/` 和 BAM 模型思路。 | 示例配置不直接用于运动；静态关节方向、HOME、IMU 姿态和仿真/实物照片一致；标定文件可版本化、可备份。 |
| **5. 最小控制运行时** | 先打通“读取 → 观测 → 推理 → 限幅 → 写入”；实现使能、进入 HOME、保持、停止、卸力、跌倒保护、通信超时和日志；随后再拆出硬件抽象层。 | **HD：**`duck-control`、`robotd`、`robotd-params`；**Pollen：**[`robotd-design.md`](../vendor/microduck/microduck/docs/design/robotd-design.md) 的单一写入者、意图接口、安全权威与非阻塞控制环。 | 支撑状态下 HOME/保持/停止可靠；传感器或策略异常不会绕过安全层；控制周期、总线延迟和推理耗时可观测。 |
| **6. 仿真与回归测试** | 使用同一套真实控制代码连接 MuJoCo；建立固定基座协议测试与自由仿真测试，保存场景、随机种子、模型哈希和结果。 | HD [`docs/training.md`](../vendor/microduck/microduck-hd1910m/docs/training.md)、`scripts/build_sim.py`、`scripts/run_sim.py`、`docs/release_validation.json`；Pollen [`docs/robot/simulation.md`](../vendor/microduck/microduck/docs/robot/simulation.md)。 | HOME、嘴、行走命令、停止和技能切换有自动回归；自由仿真与固定基座结果分开报告，不把仿真写成实机通过。 |
| **7. 部署参考策略，完成首次实机行走** | 先校验并运行 HD 的参考 ONNX，再考虑自训；依次完成支撑 HOME、悬空小幅度、地面零速、低速前进/转向、停止与跌倒测试。 | HD `radxa/references/reference_runtime_20261005/` 和 `docs/skill_validation.json`；Pollen 策略清单的硬件/API 校验思路；XGO 运行时的分阶段校准流程。 | 记录速度跟踪、偏航、跌倒、关节温度、电压、总线延迟和成功率；未通过基线前不开始大规模 PPO。 |

### P1：形成自己的运动算法

| 步骤 | 主要工作与交付物 | 重点参考 | 进入下一步的验收门 |
| --- | --- | --- | --- |
| **8. 执行器辨识与 sim2real 对齐** | 用台架和实机日志辨识延迟、速度/扭矩限制、回差、电压降和温升；校准 BAM/HD1910M 参数，再确定域随机化范围。 | HD `microduck_rl` 的 BAM M6、电压、slew 与 transfer 测试；XGO [`xgoduck_rl`](https://github.com/LuwuDynamics/xgoduck_rl) 的 Feetech 1910 参数适配方法；Pollen [`microduck_rl`](https://github.com/pollen-robotics/microduck_rl) 的 sim2real 流程。 | 相同指令下仿真与实机的关键响应曲线可比较；随机化范围来自实测，而非随意扩大。 |
| **9. 自有 PPO 步态与技能训练** | 从速度步态单任务开始，固定观测/动作契约；完成训练、ONNX 导出、回放、扰动/地形/电压矩阵测试，再扩展起身、拾取等独立技能。 | **Pollen：**PPO、域随机化、ONNX 和策略发布；**HD：**`microduck_rl/src/mjlab_microduck/tasks` 的 HD1910M 任务与几何；**XGO：**HLS1910/BAM 参数和任务改造经验。 | 仿真消融、不同种子和扰动测试通过；实机从低速度/短时开始，与参考策略同条件对比，而非只展示最佳视频。 |
| **10. 技能编排与安全切换** | 建立 walk/stand/getup/pick 等状态机，明确进入姿态、退出姿态、超时、失败回退和技能间切换；策略只提出目标，安全层保留最终决定权。 | Pollen 策略 `kind`、slot、command encoding、entry/unwind 设计；HD `robotd` 的 HOME/保持/技能执行和模型元数据门禁。 | 任意技能均可停止；错误模型、异常初态和超时能安全拒绝或回退；切换不抢占总线。 |

### P2：交互、产品化与公开复现

| 步骤 | 主要工作与交付物 | 重点参考 | 进入下一步的验收门 |
| --- | --- | --- | --- |
| **11. 感知与自主交互** | 将相机、音频、ToF 和自主行为放在控制环之外；高层模块只发送速度、头部或技能意图，并设置看门狗与权限边界。 | Pollen `mediad`、`tofd`、`autod`、WebRTC、手柄和 [`architecture.md`](../vendor/microduck/microduck/docs/design/architecture.md)；XGO V5 结构仅作传感器安装空间参考。 | 媒体/AI 进程崩溃或网络断开不影响安全停止；感知延迟和控制延迟分别统计。 |
| **12. 验证、发布与开源闭环** | 建立 CI、硬件冒烟测试、版本化数据集、签名发布、健康门禁与回滚；公开 Roboduck 自己的 BOM/CAD、标定向导、训练配置和验收报告。 | Pollen `updaterd`、CI、发布/回滚；XGO `docs/BUILD_GUIDE.md` 的构建记录；HD `scripts/audit_release.py` 与发布验证 JSON。 | 另一台同配置设备能按文档复现；硬件、软件、标定和策略版本可追溯到同一次实验。 |

## 4. 建议形成差异化的创新方向

按“价值/风险”排序，不建议同时展开：

1. **主线：实测驱动的自适应数字孪生。** 自动采集舵机、IMU、电压和动作日志，辨识 HD1910M 参数并回流到 MuJoCo/PPO。相比直接套用权重，这最能形成 Roboduck 自己的算法成果。
2. **电压—温度—负载感知步态。** 将电源与热状态纳入安全调度或训练上下文，在性能、能耗和舵机寿命之间自适应；必须与固定步态做能耗、温升和成功率对照实验。
3. **自动标定与策略兼容检查。** 用结构化硬件 profile、关节方向检测、IMU 安装估计和模型 manifest，减少手工零位错误及“维度相同但策略错配”的风险。
4. **可恢复的复杂技能。** 以安全状态机连接步态、跌倒检测、起身和拾取，研究失败检测与回退，而不是只追求单个演示动作。
5. **主动感知交互。** 利用头颈 4 自由度做主动观察，让视觉/语音通过意图层影响行为；这是后续差异化方向，不应阻塞基础步态。

**推荐论文/项目主线：**“面向低成本 Feetech 双足机器人的实测驱动 sim2real 与安全自适应控制”。自动标定和可复现工具链可作为工程贡献，感知交互作为扩展实验。

## 5. 三条硬性原则

- **先证据后训练：**参考 ONNX 能运行不等于适合当前实机；仿真成功不等于实机成功；堵转扭矩不等于持续输出能力。
- **先安全后性能：**首次动作必须支撑、小幅度、可断电；任何远程、AI 或策略模块都不能绕过安全层。
- **先归属后发布：**逐文件确认代码、STL、ONNX、图片和 App 的许可；特别核查 HD 的第三方权重与 XGO 的许可状态，公开可下载不等于允许再分发或商用。

## 6. 当前最先要做的三个产物

1. `hardware/`：Roboduck 精确 BOM、接线图、线束图和实测机械参数。
2. `config/`：本机关节/IMU 标定、硬件 profile、策略 manifest 与哈希。
3. `validation/`：台架日志、仿真回归、实机验收矩阵和版本记录。

这三项完成后，再开始修改 PPO 奖励或扩展技能，成功率会明显高于直接从训练入手。
