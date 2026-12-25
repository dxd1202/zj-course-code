# T1 ↔ T2 接口约定（专人 A 与专人 B 并行开工基线）

> 依据：《之江寻智_寒假实践备课任务书》阶段一 `T1` / `T2` 及《软件准备清单_ai.md》第 4、5 节。  
> **原则**：A 与 B 按本约定各自并行开发，互不等待；如需改字段名或函数签名，先在群里同步并更新本文档。

---

## 1. 文件归属分工

| 负责人 | 任务 | 死线 | 负责文件 |
|---|---|---|---|
| **专人 A** | `T1` | `12.28 晚` | `patches/`（C1–C13 补丁）、`sdk-python/tools/env_check.py`、`sdk-python/tools/emergency_stop.py`、`sdk-python/tools/rpc_task.py`、`sdk-python/tools/lab_calibrate.py`、`sdk-python/tools/demo_all.py`、`sdk-python/tools/camera_probe.py`、`sdk-python/common/task_logger.py` |
| **专人 B** | `T2` | `12.29 晚` | `sdk-python/config/task_config.yaml`、`sdk-python/common/arm_actions.py`、`sdk-python/Functions/ReactorChallenge.py`（学生填空版）、`sdk-python/vision/status_light.py`（拓展）、`sdk-python/tests/test_state_machine.py`、`sdk-python/tests/fake_hw.py`、`reference/teacher_solution/`（教师参考解） |

---

## 2. `Running.py` 任务注册约定

- 在 `Running.py`（补丁 `C7`）中注册 **7 号任务**：
  ```python
  import Functions.ReactorChallenge as ReactorChallenge
  FUNCTIONS[7] = ReactorChallenge
  ```
- `tools/rpc_task.py` 默认调用 `LoadFunc(7)` → `StartFunc` → 每 `5 s` 发一次 `Heartbeat`（防 15 s 超时自动卸载）。

---

## 3. `Functions/ReactorChallenge.py` 五个标准函数签名

```python
def init() -> None:
    """加载 config/task_config.yaml，初始化日志与硬件句柄（不驱动车轮），机械臂回安全位。"""

def start() -> None:
    """重置状态机为 LINE_FOLLOW（或起始状态）、清空超时计时器。"""

def stop() -> None:
    """停止任务：四轮全部清零，状态切到 IDLE/STOP，刷新日志。"""

def exit() -> None:
    """卸载任务：调用 stop()，确保四轮清零并安全释放资源。"""

def run(img):
    """
    单帧非阻塞步进（由 MasterPi/Running 主循环逐帧调用）。
    参数：img (np.ndarray, BGR, 640x480)
    返回：img (np.ndarray, BGR, 640x480，可叠加状态文字/ROI 调试框)
    约束：
      1. 每帧最前面检查急停标志文件 /tmp/thuei_estop；存在则立即四轮置 0 并保持 STOP。
      2. 严禁长时间阻塞；单状态超过 timeouts.state_sec 强制停车并写日志。
      3. 任意异常先停轮（Board.setMotor(1..4, 0)），再打印“当前状态 + 最后一行异常”。
    """
```

---

## 4. `config/task_config.yaml` 字段名约定

> 严禁在业务代码里写死参数；所有占位默认值如下（**非实车标定值**）。

```yaml
mode: full              # base / full / extension
line:
  color: red
  base_speed: 30        # 教学建议 25~35，现场再定
  roi:
    - [240, 280, 0, 640, 0.1]
    - [340, 380, 0, 640, 0.3]
    - [430, 460, 0, 640, 0.6]
sonar:
  threshold_cm: 30
light:
  enabled: false
  roi: [null, null, null, null]   # x1, y1, x2, y2，在岔路停车位标定
  stable_frames: 3
arm:
  comment: "x,y,z 单位 cm；所有坐标必须现场标定，不可照搬 ColorSorting 的分拣坐标"
  home: [0, 8, 10, -90]
  pick: [null, null, null]
  place: [null, null, null]
  gripper_open_pulse: 1800
  gripper_close_pulse: 1450
  insert_wait_ms: 500
timeouts:
  state_sec: 8
logging:
  enabled: true
  dir: logs
```

---

## 5. 软件急停标志约定（`tools/emergency_stop.py` ↔ `ReactorChallenge.py`）

- 急停标志文件路径：`/tmp/thuei_estop`
- `tools/emergency_stop.py` 执行时：
  1. **不初始化相机**；
  2. 创建 `/tmp/thuei_estop`；
  3. 尝试 RPC `StopFunc` → `UnloadFunc`（超时 `1 s`，不阻塞）；
  4. 直接 `Board.setMotor(1..4, 0)` 循环保持 `2 s`。
- `tools/emergency_stop.py --reset`：删除 `/tmp/thuei_estop`。
- `ReactorChallenge.run(img)` 每帧先检查 `os.path.exists("/tmp/thuei_estop")`，存在则停轮并保持 `STOP`。

---

## 6. 日志字段约定（`common/task_logger.py`）

- CSV 表头固定为：
  ```text
  t,run_id,state,line_cx,sonar_cm,light,action,result,note
  ```
- 最小调用接口（供 `T2` 直接调用）：
  ```python
  class TaskLogger:
      def __init__(self, log_dir: str = "logs", run_id: str | None = None, enabled: bool = True): ...
      def log(self, state: str, line_cx=None, sonar_cm=None, light="", action="", result="", note="") -> None: ...
      def close(self) -> None: ...
  ```

---

## 7. 颜色阈值文件约定

- `tools/lab_calibrate.py` 保存与读取的 LAB 阈值文件沿用仓库 `lab_config.yaml`（路径 `/root/thuei-1/sdk-python/lab_config.yaml` 或相对覆盖层路径），不驱动电机和机械臂。
