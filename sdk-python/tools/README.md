# sdk-python/tools/（技术 1 · T1）

存放 6 个必需的现场运维与调试工具（对应车上 `/root/thuei-1/sdk-python/tools/`）：

- `env_check.py`（A3）— 一键体检（Python/numpy、依赖 import、I2C `0x7A`/`0x77`、相机 640×480、端口状态）
- `emergency_stop.py`（A6）— 软件急停（**不初始化相机**，写 `/tmp/thuei_estop` + RPC 停 + 四轮置 0 保持 2 s；支持 `--reset`）
- `rpc_task.py`（A7）— RPC 启动与保活（`LoadFunc(7)` → `StartFunc` → 每 5 s 发 `Heartbeat` → `Ctrl+C` 停轮）
- `lab_calibrate.py`（A8）— 滑动条调 LAB/ROI 并保存 `lab_config.yaml`（不驱动电机和机械臂）
- `demo_all.py`（A5）+ `camera_probe.py`（A4）— 基础功能演示与原始画面抓拍
