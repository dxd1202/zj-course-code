# C1–C13 补丁落地跟踪表（技术 1 / `T1` 维护）

> 对应 [docs/04_软件准备与验收清单.md](../docs/04_软件准备与验收清单.md) 第 4 节。推荐把改好的文件按原路径放在 `patches/files/` 下（或在每项注明 diff），由部署脚本自动备份原文件 `.bak` 再覆盖到隔离工作目录，避免人肉手改 13 处漏项。

| 编号 | 目标文件 | 修复要点 | T1 代码就绪 | T5 样车实测 |
|---|---|---|---|---|
| C1 | `HiwonderSDK/Board.py` | 补回 `PixelColor(r, g, b)` | [ ] | [ ] |
| C2 | `ColorDetect.py` / `ColorSorting.py` / `ColorTracking.py` / `Color_Warning.py` | `set_rgb()` 改为空实现 `return` | [ ] | [ ] |
| C3 | `MasterPi.py` / `yaml_handle.py` / `CameraCalibration/CalibrationConfig.py` | 将 `loading.jpg`、`lab_config.yaml`、`Deviation.yaml` 与 `calibration_param` 全部改为基于 `__file__` 的相对路径（消除 `/root/thuei-1/` 硬编码，防止污染实验室原目录） | [ ] | [ ] |
| C4 | `VisualPatrol.py` / `ColorDetect.py` / `ColorSorting.py` / `ColorTracking.py` | `np.int0(...)` 改为 `.astype(int)` | [ ] | [ ] |
| C5 | 启动方式/文档 | 明确单模块与主程序相机占用边界（不抢相机） | [ ] | [ ] |
| C6 | `Camera.py` | 默认索引改为 `0` 并支持 `THUEI_CAM` 覆盖 | [ ] | [ ] |
| C7 | `Running.py` | 注册 7 号任务 `Functions.ReactorChallenge` | [ ] | [ ] |
| C8 | `tools/rpc_task.py` | 9030 RPC 心跳保活（每 5 s，防 15 s 超时卸载） | [ ] | [ ] |
| C9 | `tools/lab_calibrate.py` | 轻量网页版滑块调 LAB/ROI 并保存 `lab_config.yaml`（免 VNC，不驱电机/机械臂） | [ ] | [ ] |
| C10 | `common/arm_actions.py` | 配置化抓放封装（不照搬 `ColorSorting` 坐标） | [ ] | [ ] |
| C11 | `tools/emergency_stop.py` + `common/task_logger.py` + `tests/` | 软件急停、CSV 日志、无硬件测试 | [ ] | [ ] |
| C12 | `Avoidance.py`（可选） | 若实测卡顿再将每帧 `DataFrame` 换为 `deque` | [ ] | [ ] |
| C13 | `MasterPi.py` | 主循环外加 `try/finally`，退出卸载玩法并四轮清零 | [ ] | [ ] |
