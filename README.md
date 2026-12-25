# zj-course-code（「之江寻智」核心组私有课程代码仓）

清华大学自动化系 2027 寒假社会实践 **「之江寻智」** 课程方案 **「守望核心」** 专用代码仓库（仅核心组私有）。

> **安全边界**：本仓库包含 `teacher_solution/`（教师参考解与已标定参数），**严禁直接拷给学生或放进学生镜像/U 盘**。导出学生包时只打包 `student_pkg/`、`tools/` 及必要说明。

## 目录结构

```text
zj-course-code/
├─ patches/           # 针对 thuei-2 的 C1–C13 必修补丁与说明
├─ tools/             # 6 个现场运维与调试工具
├─ student_pkg/       # 学生填空版骨架与占位参数（可交付学生）
├─ teacher_solution/  # 教师完整参考解、实测坐标与阈值（严禁外发学生）
├─ scripts/           # 部署软链、打包学生包、清理镜像等辅助脚本
├─ docs/              # 环境搭建、排错速查、交接说明（纯文本 Markdown）
├─ requirements.txt   # 锁死的 Python 依赖版本（masterpi Conda 环境）
└─ .gitignore
```

## 硬件与环境基线

- 小车平台：Orange Pi AI Pro（Ubuntu 22.04 aarch64）+ Hiwonder MasterPi（麦轮底盘 + 四自由度机械臂 + USB 摄像头 + I2C 超声波）
- 上游代码：`/root/thuei-2`（须建立软链 `/root/thuei-1 -> /root/thuei-2/thuei-1`）
- Python 环境：独立 Conda 环境 `masterpi`（Python 3.9），依赖锁定见 [requirements.txt](requirements.txt)
- 端口：`SSH 22` / `VNC 5901` / `MJPEG 8080` / `JSON-RPC 9030`（仅限便携路由器局域网）

## 协作约定

1. 不提交 `wheels/`、系统镜像、实拍视频、路由器密码、真实 IP 表或含个人隐私的文件。
2. 涉及实车标定的参数只写进 `teacher_solution/`（现场按真实灯光重标），`student_pkg/` 中保持占位参数。
3. 1.18 晚封版时打 Git tag（如 `v1.0-freeze`），便于 1.22–1.23 现场回溯。
