# tools/

存放 6 个现场运维与调试工具（对应 `T1` 任务）：

1. `env_check.py` — 软链/依赖/摄像头/I2C/端口体检
2. `emergency_stop.py` — 急停（**不初始化相机**，写 `/tmp/thuei_estop` + RPC 停 + 四轮置 0 保持 2 s）
3. `rpc_task.py` — 任务启停与心跳（每 5 s 发心跳，防 15 s 超时自动卸载）
4. `lab_calibrate.py` — 滑块调 LAB/ROI（不驱动电机机械臂）
5. `demo_all.py` + `camera_probe.py` — 基础功能演示与摄像头探测
6. `task_logger.py` — CSV 任务日志记录
