# sdk-python/vision/（技术 2 · T2a）

- `line_patrol.py` — 红线 S 弯中心计算与巡线控制辅助（读 `task_config.yaml` 与 `lab_config.yaml`）
- `obstacle_avoid.py` — 超声波避障绕行与重新捕获红线辅助
- `status_light.py`（A15，拓展挑战用）— 限定 ROI 判读 20×20 cm 蓝/绿状态灯牌，连续 N 帧一致才输出；只输出结果，不直接控车
