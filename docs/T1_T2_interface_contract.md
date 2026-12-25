# 技术 1 / 技术 2 / 技术 3 接口约定（并行开工基线）

> 依据：《之江寻智_寒假实践备课任务书》阶段一 `T1 / T2a / T2b` 及《软件准备清单_ai.md》第 4、5 节。  
> **原则**：三位技术专人按本约定各自在独立分支并行开发，互不干等；如需改字段名或函数签名，先在群里同步并更新本文档。

---

## 1. 文件归属分工

| 负责人 | 任务 | 参考节点 | 负责文件 |
|---|---|---|---|
| **技术 1** | `T1` | `1.3 晚`（元旦假期最后一天） | `patches/`（C1–C13 补丁）、`sdk-python/tools/env_check.py`、`sdk-python/tools/emergency_stop.py`、`sdk-python/tools/rpc_task.py`、`sdk-python/tools/lab_calibrate.py`、`sdk-python/tools/demo_all.py`、`sdk-python/tools/camera_probe.py`、`sdk-python/common/task_logger.py` |
| **技术 2** | `T2a` | `1.3 晚`（元旦假期最后一天） | `sdk-python/vision/line_patrol.py`（红线中心计算与巡线控制辅助）、`sdk-python/vision/obstacle_avoid.py`（超声波避障与重新寻线辅助）、`sdk-python/vision/status_light.py`（拓展：限定 ROI 蓝/绿灯牌判读） |
| **技术 3** | `T2b` | `1.3 晚`（元旦假期最后一天） | `sdk-python/config/task_config.yaml`、`sdk-python/common/arm_actions.py`、`reference/teacher_solution/`（先写完整参考解）、`sdk-python/Functions/ReactorChallenge.py`（由完整版复制挖空生成的学生填空版）、`sdk-python/tests/fake_hw.py`、`sdk-python/tests/test_state_machine.py` |

> **学生版生成方式**：技术 3 **先写好教师完整参考解**（`reference/teacher_solution/`），在模拟测试和 1 号样车上验证跑通后，**再复制挖空成学生填空版**（`sdk-python/Functions/ReactorChallenge.py`），确保底层安全框架完整、接口 100% 一致且难度可控。

---

## 2. `Running.py` 任务注册约定（技术 1 ↔ 技术 3）

- 在 `Running.py`（补丁 `C7`）中注册 **7 号任务**：
  ```python
  import Functions.ReactorChallenge as ReactorChallenge
  FUNCTIONS[7] = ReactorChallenge
  ```
- `tools/rpc_task.py` 默认调用 `LoadFunc(7)` → `StartFunc` → 每 `5 s` 发一次 `Heartbeat`（防 15 s 超时自动卸载）。

---

## 3. `Functions/ReactorChallenge.py` 五个标准函数签名（技术 1 ↔ 技术 3）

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

## 4. 移动视觉模块最小调用约定（技术 2 ↔ 技术 3）

- `vision/line_patrol.py`：提供无状态或轻量函数，输入 `(img, line_cfg, lab_cfg)`，返回 `(found: bool, line_cx: float | None, annotated_img)`，便于主状态机记录 `line_cx` 到日志并计算转向；
- `vision/obstacle_avoid.py`：提供避障与重寻线步进辅助（不长时间 `time.sleep` 阻塞主循环，由状态机逐帧步进并受 `timeouts.state_sec` 保护）；
- `vision/status_light.py`：输入 `(img, light_cfg, lab_cfg)`，内部维护连续帧计数，仅当连续 `stable_frames` 帧一致时返回 `"blue"` 或 `"green"`，否则返回 `None`（**只输出结果，不直接控车**）。

---

## 5. `config/task_config.yaml` 字段名约定（三方共享）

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

## 6. 软件急停标志约定（`tools/emergency_stop.py` ↔ `ReactorChallenge.py`）

- 急停标志文件路径：`/tmp/thuei_estop`
- `tools/emergency_stop.py` 执行时：**不初始化相机** → 创建 `/tmp/thuei_estop` → 尝试 RPC `StopFunc` → `UnloadFunc`（超时 `1 s`，不阻塞）→ 直接 `Board.setMotor(1..4, 0)` 循环保持 `2 s`；`--reset` 删除该标志。
- `ReactorChallenge.run(img)` 每帧先检查 `os.path.exists("/tmp/thuei_estop")`，存在则停轮并保持 `STOP`。

---

## 7. 日志与阈值文件约定

- `common/task_logger.py` CSV 表头固定为：`t,run_id,state,line_cx,sonar_cm,light,action,result,note`
  ```python
  class TaskLogger:
      def __init__(self, log_dir: str = "logs", run_id: str | None = None, enabled: bool = True): ...
      def log(self, state: str, line_cx=None, sonar_cm=None, light="", action="", result="", note="") -> None: ...
      def close(self) -> None: ...
  ```
- `tools/lab_calibrate.py` 保存与读取的 LAB 阈值沿用 `lab_config.yaml`，不驱动电机和机械臂。
