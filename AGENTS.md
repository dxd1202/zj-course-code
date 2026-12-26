---
description: 清华大学自动化系「之江寻智」2027寒假实践核心组私有代码仓（zj-course-code）AI 协作规范、工程约束与安全红线
---

# zj-course-code · AI 协作开发规范（AGENTS.md）

> 本文件面向所有克隆本仓库并借助 AI Agent（Antigravity / Cursor / Claude Code / Codex 等）协作开发的核心组成员。开始任何设计、编码或文档修改前，**必须先完整遵守以下约束**。

---

## 1. 项目一句话背景与任务边界

- **项目**：清华大学自动化系 2027 寒假社会实践「之江寻智」高中生 2 天具身智能实践营（Day 1 上午大规模讲座 + 后三个半天小组具身智能实操课），实操主题 **「守望核心」**（浙江嘉兴海盐秦山核电换料大修科普巡检演练，道具全为泡沫/塑料/木制模型）。
- **学生必做 4 步**：
  1. 主控室出发，沿 `20 mm` 哑光红线通过 S 弯（弯道半径 ≥25 cm）；
  2. 进入辐射热点区，超声波检测 `10×10×15 cm` 压重黄黑警示纸盒（1 个/场），绕行并**重新捕获红线**；
  3. 到控制棒位置前停稳，机械臂抓取 `4 cm` 绿色实心 EVA 控制棒方块，垂直插入 `5.0–5.5 cm` 浅绿堆芯凹槽并复位；
  4. 沿红线返回主控室，停稳静止 3 秒。
- **拓展挑战（选做，不占共同课时）**：
  5. 岔路口停车，限定 ROI 判读 `20×20 cm` 蓝/绿哑光硬卡纸指示牌（蓝=直行主线，绿=拐入约 40 cm 短支路检查点），连续 `stable_frames`（默认 3）帧判对后选方向；判错即停车报告，**不做“自行退回”状态机**。

---

## 2. 开工前必读文档（先读契约，再动代码）

1. [docs/03_技术接口约定.md](docs/03_技术接口约定.md) — **最高优先级接口契约**：明确了 `技术 1 / 技术 2 / 技术 3` 的文件归属、`Running.py` 7 号注册、`ReactorChallenge.py` 五接口签名、`task_config.yaml` 字段名、`/tmp/thuei_estop` 急停协议、`TaskLogger` CSV 字段与移动视觉调用约定。
2. [patches/PATCH_LOG.md](patches/PATCH_LOG.md) — 上游仓库 `thuasta/thuei-2` 的 `C1–C13` 兼容补丁跟踪表。
3. [docs/04_软件准备与验收清单.md](docs/04_软件准备与验收清单.md) — 软硬件基线、工具 `A1–A18` 与样车验收项 `T1–T14` 细则。
4. [docs/00_课程总方案.md](docs/00_课程总方案.md)、[docs/01_课程表.md](docs/01_课程表.md)、[docs/02_备课任务书与选岗指南.md](docs/02_备课任务书与选岗指南.md) 与 [docs/06_机房组网与VibeCoding部署指南.md](docs/06_机房组网与VibeCoding部署指南.md) — 课程总方案、日程表、5 人分工、机房 Harness 与各阶段任务细则。

### 2.1 充分复用上游 `thuei-2` 现成模块（禁止重复造轮子）

协作者本地通常在同级目录 `../thuei-2` 存有上游仓库（`https://github.com/thuasta/thuei-2`，核心代码位于 `thuei-1/sdk-python/`）。生成代码或文档前，**优先检查并复用以下上游现成资产**：
- **底盘与控制**：复用 `HiwonderSDK/mecanum.py`（`MecanumChassis`）与 `HiwonderSDK/PID.py`，不要从零手写麦轮四轮运动学解算；
- **配置读写**：`tools/lab_calibrate.py` 与视觉模块优先复用 `yaml_handle.py` 读写 `lab_config.yaml`，保证与原仓库格式 100% 兼容；
- **状态机接口模板**：参考 `Functions/EmptyFunc.py` 与 `Functions/Running.py` 对齐 `ReactorChallenge.py` 的 `init/start/stop/exit/run` 五接口；
- **硬件演示参考**：编写 `tools/demo_all.py` 时参考 `MecanumControl/Car_*_Demo.py` 及 `HiwonderSDK/MotorControlDemo.py`、`PWMServoControlDemo.py`、`Servo_test.py`；
- **机械臂调用**：参考 `ArmIK/ArmMoveIK.py` 的调用方式（但**严禁照抄** `Functions/ColorSorting.py` 中的分拣坐标）；
- **图文与讲义素材**：制作文档、排障卡或课件大纲时，可指引复⽤ `../thuei-2/培训文档/` 下的 `0_小车安装`、`1_开发工具`、`2_ssh`（含 VS Code SSH 截图）、`3_Camera and Ultrasound`、`4_wheels`（含 I2C/轮子编号图）、`5_ArmControl`；**跳过 `6_qrcode`**（不纳入本次课程）。

---

## 3. 目标硬件与运行环境基线

- **主控与系统**：香橙派 **Orange Pi AIpro（20T）**（主机名 `orangepiaipro-20t`，Ubuntu 22.04 LTS aarch64，独立 Conda 环境 `masterpi`，Python 3.9；最左侧为 DC 电源口、侧面带 Micro-USB 调试串口、仅 `HDMI0` 支持桌面输出）。
- **底盘与外设**：幻尔 **Hiwonder MasterPi** 麦轮底盘 + 5 舵机机械臂（舵机 ID `1` 为夹爪，`3/4/5/6` 为四自由度关节）+ USB 摄像头（`/dev/video0`，640×480）+ I2C 发光超声波（I2C 总线 `7`，扩展板 `0x7A`、超声波 `0x77`；香橙派与扩展板通过 40-pin 引脚 3/5/6 的 3 根公对母杜邦线通信）。
- **官方与上游参考文档**：
  - 幻尔 MasterPi 官方文档：https://docs.hiwonder.com/projects/MasterPi/en/latest/ ｜ Wiki：https://wiki.hiwonder.com/projects/MasterPi/en/latest/ （注：原厂标配树莓派，本车主板替换为香橙派 AIpro，驱动与 I2C 总线 7 以 `thuasta/thuei-2` 为准）
  - 香橙派 Orange Pi AIpro 官方资料与用户手册：http://www.orangepi.cn/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-AIpro.html ｜ 昇腾社区：https://www.hiascend.com/
  - 清华自动化系适配仓库：https://github.com/thuasta/thuei-2
- **通信端口**：`SSH 22`、`MJPEG 8080`、`JSON-RPC 9030`（9030 无鉴权，仅限课堂便携路由器局域网开放；全程免装 VNC，不依赖 `5901`）。
- **锁定依赖**（见 [requirements.txt](requirements.txt)）：
  - **`numpy==1.26.4`（必须 `<2`）**；
  - `opencv-python==4.8.1.78`（不安装 `opencv-contrib-python` 或 `opencv-python-headless`）；
  - `pandas==2.2.3`、`PyYAML==6.0.2`、`matplotlib==3.8.4`（配合 `MPLBACKEND=Agg`）、`Pillow==10.4.0`、`smbus2==0.5.0`、`OPi.GPIO==0.5.2`、`json-rpc==1.15.2`、`Werkzeug==2.3.8`。
- **严禁写死 IP**：任何脚本或配置都不得写死各台小车 IP，须通过命令行参数或环境变量传入。

---

## 4. 目录归属与多人协作边界

> 动手前先确认当前协作者承担的角色，**不要擅自修改其他角色负责的文件**；若确实需要修改跨模块接口或 `task_config.yaml` 字段名，必须同步更新 `docs/03_技术接口约定.md` 并提醒用户在群里通知搭档。

| 角色 | 任务 | 负责路径与产物 |
|---|---|---|
| **技术 1** | `T1`, `T5` | `patches/`（`C1–C13` 补丁放 `patches/files/` + 维护 `PATCH_LOG.md`）、`sdk-python/tools/`（6 个运维小工具）、`sdk-python/common/task_logger.py`、`scripts/sync_to_car.py` 与 `scripts/pull_from_car.py`（机房白名单门禁同步与日志/代码拉取） |
| **技术 2** | `T2a`, `T6a` | `sdk-python/vision/`（`line_patrol.py`, `obstacle_avoid.py`, `status_light.py`） |
| **技术 3** | `T2b`, `T6b` | `sdk-python/config/task_config.yaml`、`sdk-python/common/arm_actions.py`、`reference/teacher_solution/`（教师完整参考解）、`sdk-python/Functions/ReactorChallenge.py`（学生填空版骨架）、`sdk-python/tests/`（`fake_hw.py`, `test_state_machine.py`） |
| **课件制作** | `T3`, `T7` | 按 `docs/00_课程总方案.md` 与 `01_课程表.md` 制作 Day 1 下午至 Day 2 下午 6 节小车实操理论 PPT（Day 1 上午讲座由对应主讲自备，不纳入备课；体积大，上传 [清华共享云盘](https://cloud.tsinghua.edu.cn/d/14cf20e337684860b4bc/)，不入 Git） |
| **总统筹** | `T4` + 统筹 | `docs/` 协作规范与全电子版学生指南/记录卡/助教速查表、WPS 共享分工表同步、封版与还车复原核验 |

---

## 5. 不可触碰的工程与安全红线

### 5.1 教师答案与学生包严格隔离（最高红线）
- `reference/teacher_solution/` 存放教师完整参考解与实车标定后的真实坐标/阈值，**严禁以任何形式放进 `sdk-python/`、学生镜像或学生 U 盘**。
- **学生版代码生成原则**：先在 `reference/teacher_solution/` 写好完整参考解并跑通模拟测试/样车验证，**再复制挖空生成 `sdk-python/Functions/ReactorChallenge.py`**。
  - 挖空版必须完整保留：五接口（`init/start/stop/exit/run`）、每帧检查 `/tmp/thuei_estop`、状态超时保护、异常先停轮再报错、CSV 日志；
  - 仅挖空教学核心逻辑（避障重寻线、抓放调用、拓展状态灯分支）并附清晰中文 `TODO` 提示；`sdk-python/config/task_config.yaml` 中 `pick/place/light.roi` 必须保持 `null` 占位。

### 5.2 实验室硬件原样复原红线（复用原装卡 + 隔离目录）
- 12 台借用小车复用实验室原装 TF 卡，部署与脚本设计必须遵守 **“三隔离”**：
  1. 课程代码放在独立新建目录（如 `/root/zj-workspace`），部署前先检查原卡是否已有 `/root/thuei-1`，**严禁覆盖实验室原有代码目录**；`yaml_handle.py` 与 `CameraCalibration/CalibrationConfig.py` 必须改为基于 `__file__` 的相对路径（防止读写到实验室原 `/root/thuei-1`），启动时通过 `PYTHONPATH` 指向独立目录；若涉及打补丁，必须先备份 `.bak`；
  2. Python 依赖全部装在独立 Conda 环境 `masterpi`，**绝不修改原有 `base` 环境**，不升级内核/系统/CANN/ROS；
  3. 新增的 Wi-Fi 配置与 `~/.bashrc` 环境变量必须可逆（改 `~/.bashrc` 前留 `.bashrc.orig` 备份），方便返校执行 `Z3` 原封不动还车。

### 5.3 代码级硬件安全硬约束
1. **`tools/emergency_stop.py` 严禁初始化相机**：必须先写 `/tmp/thuei_estop` 标志文件 → 尝试 JSON-RPC `StopFunc`/`UnloadFunc`（超时 `1 s`，绝不阻塞）→ 直接循环 `Board.setMotor(1..4, 0)` 保持 `2 s`；支持 `--reset` 删除标志。
2. **所有运行循环与主程序退出必须停轮**：`MasterPi.py` 外层加 `try/finally` 卸载玩法且四轮清零；`ReactorChallenge.run(img)` 每帧首行检查 `/tmp/thuei_estop`，遇任何异常先 `Board.setMotor(1..4, 0)` 再打印“当前状态 + 最后一行异常”，绝不长时间阻塞。
3. **机械臂防硬掰**：`common/arm_actions.py` 严禁照抄上游 `ColorSorting.py` 的分拣坐标；每次调用 `setPitchRangeMoving` 必须检查返回 `False`（无解立刻停止并报错）；配置坐标为 `null` 时拒绝执行；机械臂仅在车辆完全停稳后动作。
4. **单职责安全边界**：`tools/lab_calibrate.py` 做成轻量网页版滑块只调阈值/ROI（不依赖 VNC 弹窗），**绝不驱动电机和机械臂**；`vision/status_light.py` 只输出判定结果，**绝不直接控车**；同一时刻只允许一个进程占用 `/dev/video0`。
5. **单参数配置化**：速度、ROI、超声波阈值、坐标、脉宽、超时时间全部从 `config/task_config.yaml` 读取，严禁硬编码在业务逻辑里。

### 5.4 明确不引入的技术与内容
- **严禁引入**：ROS、Docker、香橙派 CANN/NPU 工具链、ArUco/二维码、`opencv-contrib-python`、`RPi.GPIO`、`rpi_ws281x`、学生机本地 Anaconda、燃料组件转运任务、以及任何历史废弃硬件方案（Arduino/ESP32/STM32/PyBullet 等）。
- **面向学生的代码与注释**：保持大白话、结构直白易读，避免过度抽象或引入高中生难以理解的高阶语法/复杂并发框架。

---

## 6. Git 协作与输出规范

- **分支与提交（轻量协作）**：日常开工前先 `git pull origin main`，只改自己负责的目录，自测通过后直接 `git push origin main`；**仅在改动公共接口/他人目录或做较大改动想请搭档复核时**再拉分支（`feat/...`、`fix/...`、`docs/...`）提 PR。**严禁 `git push -f` 强推 `main`**；遇 Git 问题可多查 `README.md` 第四节速查表或直接向用户说明报错并协助安全处理。
- **跨平台换行符**：仓库已配置 `.gitattributes` 强制 `.sh/.py/.yaml/.md` 使用 Linux `LF` 换行符，编写 shell 脚本时确保符合 Ubuntu Bash 语法。
- **严禁提交进 Git**：`wheels/`、`.whl`、`.img`、压缩包、视频、运行日志/CSV、路由器密码、设备真实 IP 表（`device_ips.*`）、学生姓名学号或含人脸的图片。
- **文档与代码风格**：所有文档只保留干净的**最终版表述**，不要在正式文档中写入修订过程或“原方案/现改为”等讨论痕迹；实事求是、简洁务实。
