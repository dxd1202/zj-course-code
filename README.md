# zj-course-code（「之江寻智」核心组私有课程代码仓）

清华大学自动化系 2027 寒假社会实践 **「之江寻智」** 课程方案 **「守望核心」** 专用代码仓库（仅核心组私有）。

## 快速入口

- **AI 协作规范（用 Agent 开发自动加载）**：[AGENTS.md](AGENTS.md)
- **新手/选岗必看（3 分钟上手卡 + 总统筹盯盘口诀）**：[docs/ROLES_QUICKSTART.md](docs/ROLES_QUICKSTART.md)
- **共享分工与认领表（WPS 金山文档）**：https://365.kdocs.cn/l/cnBZVMQA3QAX
- **授课资料共享云盘（清华云盘，放 PPT / 真车视频 / 卡片与大文件）**：https://cloud.tsinghua.edu.cn/d/14cf20e337684860b4bc/
- **课程表（2 天共 12h）**：[docs/课程表与教学大纲.md](docs/课程表与教学大纲.md)（Day 1 上午大讲座 + 后三个半天小组实操）
- **全队备课任务书**：[docs/之江寻智_寒假实践备课任务书.md](docs/之江寻智_寒假实践备课任务书.md)
- **软件准备与验收清单**：[docs/软件准备清单_ai.md](docs/软件准备清单_ai.md)
- **工位 AI 提示词卡原稿**：[docs/AI提示词卡.md](docs/AI提示词卡.md)
- **技术接口约定（开工必读）**：[docs/T1_T2_interface_contract.md](docs/T1_T2_interface_contract.md)
- **补丁 `C1–C13` 跟踪表**：[patches/PATCH_LOG.md](patches/PATCH_LOG.md)
- **依赖锁定清单**：[requirements.txt](requirements.txt)（Orange Pi `masterpi` 环境，`numpy==1.26.4` 必须 `<2`）

> 大体积 PDF / PPT / docx 原稿继续放本地 `课程资料/` 或网盘，不入 Git；纯文本 `.md` 规范统一以本仓库 `docs/` 为准。

> **两条安全红线**：
> 1. **保密边界**：本仓库包含 `reference/teacher_solution/`（教师完整参考解与已标定参数），**严禁直接拷给学生或放进学生镜像/U 盘**。导出学生包时只打包 `sdk-python/`（不含教师参考解）与必要补丁/说明。
> 2. **还车原样复原（复用原装卡 + 隔离目录）**：借用的 12 台车复用实验室原装 TF 卡，全程采用 **独立文件夹 + 独立 Conda 环境 `masterpi`** 隔离开发，**不改动实验室原代码目录和 `base` 环境**（1 号车动手前先导 1 份原始镜像留底兜底）。实践结束还车前，删除我们的独立目录、`masterpi` 环境、便携路由器 Wi-Fi 配置及机身贴纸/临时胶带，确保原封不动归还。

---

## 一、目录结构与任务归属

```text
zj-course-code/
├─ sdk-python/                  # 对应车上隔离目录中的课程增量代码
│  ├─ tools/                    # 技术 1 (T1): env_check / emergency_stop / rpc_task / lab_calibrate / demo_all / camera_probe
│  ├─ common/                   # 技术 1 (T1): task_logger.py  |  技术 3 (T2b): arm_actions.py
│  ├─ vision/                   # 技术 2 (T2a): line_patrol / obstacle_avoid / status_light（拓展）
│  ├─ config/                   # 技术 3 (T2b): task_config.yaml（占位参数）
│  ├─ Functions/                # 技术 3 (T2b): ReactorChallenge.py（由完整版挖空生成的学生填空版）
│  └─ tests/                    # 技术 3 (T2b): test_state_machine.py + fake_hw.py（无硬件模拟测试）
├─ patches/                     # 技术 1 (T1): 针对 thuasta/thuei-2 的 C1–C13 兼容补丁与跟踪表
├─ reference/
│  └─ teacher_solution/         # 技术 3 (T2b): 教师完整参考解与实测参数（严禁外发学生）
├─ scripts/                     # 隔离部署、应用补丁、导出干净学生包等辅助脚本
├─ docs/                        # 3 分钟选岗上手卡、备课任务书、技术接口约定、软件准备清单
├─ requirements.txt             # 锁死的 Python 依赖版本（masterpi Conda 环境）
└─ .gitignore
```

---

## 二、任务书与分工表协作流程

1. **先在共享表认领**：打开 [ROLES_QUICKSTART.md](docs/ROLES_QUICKSTART.md) 3 分钟选岗，再到 [WPS 共享分工表](https://365.kdocs.cn/l/cnBZVMQA3QAX) 填姓名认领（课程组 5 人 = 3 技术 + 1 课件制作 + 1 总统筹；全套主题讲座与小车实操理论 PPT 由专人统一制作，正式上课时由全队多人分工主讲；打印装袋交公共池）。
2. **阶段一（前期开发与筹备，`1.3 晚` 元旦假期结束前收口）**：
   - **技术 1（`T1`）**、**技术 2（`T2a`）**、**技术 3（`T2b`）** 先对照 [docs/T1_T2_interface_contract.md](docs/T1_T2_interface_contract.md) 确认字段名和函数签名，各自在独立分支并行开发（**学生版代码采用“先写完整版验证 → 再复制挖空”**）。
   - 如开发过程中要改 `task_config.yaml` 字段名、急停协议或模块签名，**必须先在群里同步并更新接口约定文档**。
3. **阶段二（考试期异步接力）**：
   - 关键代码链路：`T1 + P3` → **`T5`**（技术 1 样车体检） → **`T6a`**（技术 2 调通移动视觉） → **`T6b`**（技术 3 调通机械臂全流程 + 录 4 段视频 + 同步挖空清理学生包） → **`P5`**（固化纯净学生包与 U 盘） → **`P6` 断网踩雷 & `P7` 其余 11 台车批量部署体检**。
   - `T6b` 清理学生包时，务必把已标定坐标和完整参考解留在 `reference/teacher_solution/` 或教师云盘，确认车上和学生 U 盘里**只有填空版骨架 + 占位参数**。
4. **做完顺手更新在线表**：每完成一个任务或一个子阶段，**同步去 WPS 共享表把进度改为「已完成」**，下游任务才会自动亮绿灯 `🟢前置已完可开工`。
5. **出发前封版**：彩排（`S2`）问题清零后，在 `main` 打 Git tag（如 `v1.0-freeze`），此后**严禁临时改代码或升级系统包**，进教室后只调配置参数。

---

## 三、Git 协作指引

### 1. 首次克隆仓库与参考上游代码（前提：已被拉进 Collaborators）

```bash
git clone git@github.com:dxd1202/zj-course-code.git
cd zj-course-code
```

> - 若提示权限不足，请找队长在 GitHub `Settings → Collaborators` 添加你的账号，并确认本机已配置 SSH key（也可改用 HTTPS 方式克隆）。
> - **参考上游代码 `thuasta/thuei-2`**：如需对照原仓库代码修补丁或看接口，请克隆到本仓库**外部的同级目录**（如 `../thuei-2`，地址 `https://github.com/thuasta/thuei-2`），不要克隆进 `zj-course-code/` 内部；修改后的上游文件按原相对路径拷贝进 `patches/files/`。
> - **运行无硬件测试**：仓库已配置 `pytest.ini`（自动将 `sdk-python` 加入 `pythonpath`），在仓库根目录直接执行 `pytest` 即可，无需在各文件中手写 `sys.path.append`。

### 2. 分支约定（简单够用，不搞复杂流程）

- `main`：稳定主干，只放已自测通过的代码，封版前尽量不直接往 `main` 硬推半成品。
- 功能分支命名：`feat/<任务号>-<简短英文>`，例如：
  - 技术 1：`feat/t1-patches-tools`
  - 技术 2：`feat/t2a-vision-move`
  - 技术 3：`feat/t2b-arm-reactor`
  - 小修小补：`fix/<简短说明>`（例如 `fix/estop-timeout`）
  - 文档更新：`docs/<简短说明>`

### 3. 日常开发 4 步

```bash
# ① 开工前先拉取最新 main
git checkout main
git pull origin main

# ② 创建或切到自己的分支
git checkout -b feat/t1-patches-tools   # 已有该分支时去掉 -b

# ③ 写完自测后检查并提交（提交前先看一眼 git status）
git status
git add <具体文件或目录>
git commit -m "feat(t1): add emergency_stop.py and rpc_task.py"

# ④ 推到 GitHub，在网页上提 Pull Request 合并到 main（另一位核心成员看一眼即可合并）
git push -u origin feat/t1-patches-tools
```

### 4. Commit 消息简洁规范

用 `类型(范围): 做了什么`，一眼能看懂即可：
- `feat(t1): ...` 新增功能/工具
- `fix(t2): ...` 修复 bug
- `docs: ...` 修改文档或接口约定
- `chore: ...` 目录调整、配置、忽略规则

### 5. 提交前避坑清单

- **绝对不要提交**：`wheels/`、`.whl`、系统镜像（`.img`）、实拍视频、运行日志/CSV、路由器密码、真实 IP 表（`device_ips.*`）、学生姓名学号等敏感信息。
- **遇到冲突不要慌**：先 `git pull origin main` 看冲突文件，保留正确逻辑后重新 `git add` + `git commit`；不确定时直接在群里喊对方一起看 1 分钟，不要强推 `git push -f`。
- **实车测试改动及时记录**：在 1 号样车联调期间调出来的非秘密修复，当天推回仓库，避免只留在小车 TF 卡里丢失。
- **换行符已统一**：仓库根目录已配 `.gitattributes`，强制 `.sh/.py/.yaml/.md` 使用 Linux `LF` 换行符，防止 Windows 提交的脚本在香橙派 Ubuntu 上报 `/bin/bash^M` 错误。
- **PR 自动带检查单**：在 GitHub 提 Pull Request 时会自动加载 `.github/pull_request_template.md`，合并前花 10 秒逐项打勾即可。

---

## 四、硬件与环境基线

- **小车平台**：Orange Pi AI Pro（Ubuntu 22.04 aarch64，独立 Conda 环境 `masterpi` / Python 3.9）+ Hiwonder MasterPi（麦轮底盘 + 四自由度机械臂 + USB 摄像头 + I2C 超声波）
- **隔离目录与还车原则**：复用实验室原装 TF 卡，部署前先检查原卡是否已存在 `/root/thuei-1`，**严禁覆盖实验室原有目录**；课程代码与补丁统一放在新建独立目录（如 `/root/zj-workspace`），启动时优先通过 `PYTHONPATH` 隔离运行（仅在确认原卡不存在 `/root/thuei-1` 时才可建临时软链，且返校 `Z3` 时删除）。
- **通信端口**：`SSH 22` / `VNC 5901` / `MJPEG 8080` / `JSON-RPC 9030`（仅限课堂便携路由器局域网开放）
- **IP 原则**：不提前写死各车 IP，连上活动便携路由器后实测分配并登记到 WPS 共享表 `Sheet3`
