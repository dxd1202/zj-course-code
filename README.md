# zj-course-code（「之江寻智」核心组私有课程代码仓）

清华大学自动化系 2027 寒假社会实践 **「之江寻智」** 课程方案 **「守望核心」** 专用代码仓库（仅核心组私有）。

> **安全边界**：本仓库包含 `reference/teacher_solution/`（教师完整参考解与已标定参数），**严禁直接拷给学生或放进学生镜像/U 盘**。导出学生包时只打包 `sdk-python/`（不含教师参考解）与必要补丁/说明。

## 目录结构（与备课任务书 `T1 / T2` 一一对应）

```text
zj-course-code/
├─ sdk-python/                  # 对应车上 /root/thuei-1/sdk-python/ 增量覆盖层
│  ├─ tools/                    # T1 (专人A): env_check / emergency_stop / rpc_task / lab_calibrate / demo_all / camera_probe
│  ├─ common/                   # T1 (专人A): task_logger.py  |  T2 (专人B): arm_actions.py
│  ├─ config/                   # T2 (专人B): task_config.yaml（占位参数）
│  ├─ Functions/                # T2 (专人B): ReactorChallenge.py（学生填空版骨架）
│  ├─ vision/                   # T2 (专人B): status_light.py（拓展挑战模块）
│  └─ tests/                    # T2 (专人B): test_state_machine.py + fake_hw.py（无硬件模拟测试）
├─ patches/                     # T1 (专人A): 针对 thuasta/thuei-2 的 C1–C13 兼容补丁
├─ reference/
│  └─ teacher_solution/         # T2 (专人B): 教师完整参考解与实测参数（严禁外发学生）
├─ scripts/                     # 部署软链、应用补丁、导出干净学生包等辅助脚本
├─ docs/                        # T1↔T2 接口约定、样车体检记录、排错速查（纯文本 Markdown）
├─ requirements.txt             # 锁死的 Python 依赖版本（masterpi Conda 环境）
└─ .gitignore
```

## 并行开工前必看

- 专人 A（`T1`，死线 `12.28 晚`）与专人 B（`T2`，死线 `12.29 晚`）按 [docs/T1_T2_interface_contract.md](docs/T1_T2_interface_contract.md) 对齐接口后各自并行开发。
- 硬件与环境基线：Orange Pi AI Pro（Ubuntu 22.04 aarch64，独立 Conda 环境 `masterpi` / Python 3.9），上游代码放 `/root/thuei-2`，须建软链 `/root/thuei-1 -> /root/thuei-2/thuei-1`。
- 依赖锁定见 [requirements.txt](requirements.txt)（`numpy==1.26.4` 必须 `<2`）。
- 端口：`SSH 22` / `VNC 5901` / `MJPEG 8080` / `JSON-RPC 9030`（仅限便携路由器局域网）。

## 协作约定

1. 不提交 `wheels/`、系统镜像、实拍视频、路由器密码、真实 IP 表或含个人隐私的文件。
2. 涉及实车标定的参数只写进 `reference/teacher_solution/`（现场按真实灯光重标），`sdk-python/config/task_config.yaml` 中保持占位参数。
3. 1.18 晚封版时打 Git tag（如 `v1.0-freeze`），便于 1.22–1.23 现场回溯。
