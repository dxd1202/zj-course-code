# sdk-python/common/

- `task_logger.py`（**技术 1 · T1**，A12）— 运行 CSV 日志记录器（`t,run_id,state,line_cx,sonar_cm,light,action,result,note`）
- `arm_actions.py`（**技术 3 · T2b**，A11）— 数据驱动机械臂封装（`home()` / `gripper()` / `move_to_pose()` / `pick_and_place()`，检查 `setPitchRangeMoving` 返回值；坐标为 `null` 拒绝执行）
