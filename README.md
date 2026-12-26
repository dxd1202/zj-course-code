# zj-course-code（「之江寻智」核心组私有课程代码仓）

清华大学自动化系 2027 寒假社会实践 **「之江寻智」** 课程代码与协作仓库（仅核心组私有）。

---

## 一、刚拿到仓库，怎么从零开始？（协作全流程）

第一次打开本仓库的同学，不用把所有文档一口气全看完，按下面 **5 步**走就能直接开工：

1. **5 分钟摸清全局并选岗**
   先看 [docs/00_课程总方案.md](docs/00_课程总方案.md)（知道这门课教什么、实操怎么做）和 [docs/02_备课任务书与选岗指南.md](docs/02_备课任务书与选岗指南.md) 前两节（看清 5 个角色各干什么），然后到 [WPS 共享分工表](https://365.kdocs.cn/l/coMrD14ennnR) 认领自己的角色和任务。
2. **按角色准备工具**
   - **技术 1 / 技术 2 / 技术 3**：确认队长已把你加进本仓库 Collaborators，按第四节命令把本仓库克隆到本地，并在**外部同级目录** `../thuei-2` 克隆上游旧仓库。推荐直接用 AI 编程工具（Antigravity / Cursor / Claude Code / Codex 等）打开 `zj-course-code/` 文件夹，会自动加载 [AGENTS.md](AGENTS.md) 里的全部规范与红线。不熟悉 Git 没关系，遇到报错随时查第四节命令速查或直接把报错贴给 AI 问。
   - **课件制作**：不用装 Git，直接在 GitHub 网页查看 `docs/` 文档即可，做好的 PPT 原稿与大文件传到 [清华共享云盘](https://cloud.tsinghua.edu.cn/d/14cf20e337684860b4bc/)。
3. **对齐接口，各自并行开工**
   三位技术同学开工前先花 10 分钟核对 [docs/03_技术接口约定.md](docs/03_技术接口约定.md) 里的文件归属、函数签名和 `task_config.yaml` 字段名；然后先 `git pull origin main` 拉取最新代码，只改自己负责的目录（让 AI 干活时，直接告诉它你的角色和任务编号，如“我是技术 2，做 `T2a`”）。
4. **自测 → 推送 `main` → 同步进度**
   代码写完后先在本地跑基本检查（如根目录运行 `pytest`、`git status` 确认没误加大文件/IP/隐私），**日常直接 `git commit` + `git push origin main` 即可**；只有要改公共文件（如 `task_config.yaml`、接口约定或他人目录）或大改动想请搭档把关时，再拉分支提 Pull Request。每次完成后顺手去 WPS 共享表勾进度，方便下游同学接棒。
   > **三大载体各管一摊**：**Git 仓库**管代码与权威文档 ｜ **WPS 共享表**管分工认领、任务进度与每台车实测 IP ｜ **清华云盘**管 PPT 原稿、真车演示视频、卡片排版等大文件。
5. **样车接力联调、封版与还车复原**
   按 `P3（1 号样车镜像备份与隔离环境） → T5（底层 8 项体检） → T6a（移动与视觉调通） → T6b（机械臂 4 步跑通、录素材并删净 1 号车教师答案）` 依次上车接力，样车期间的通用修复当天推回 `main`；出发前彩排完在 `main` 打 `v1.0-freeze` 封版；返校还车前执行 `Z3` 彻底清理恢复原状。

---

## 二、快速入口与文档导航

- **共享分工与认领表（WPS 金山文档）**：https://365.kdocs.cn/l/coMrD14ennnR
- **授课资料共享云盘（清华云盘，放 PPT / 真车视频 / 卡片原稿）**：https://cloud.tsinghua.edu.cn/d/14cf20e337684860b4bc/
- **AI 协作规范（用 Agent 打开本仓自动加载）**：[AGENTS.md](AGENTS.md)
- **核心文档（按 `00–06` 顺序查阅）**：
  0. [docs/00_课程总方案.md](docs/00_课程总方案.md) — 「守望核心」课程总方案（培养目标、主题场地道具、理论总览、实操详规、分工与验收规则）
  1. [docs/01_课程表.md](docs/01_课程表.md) — 2 天 4 半天完整课程表（对内对中学通用）
  2. [docs/02_备课任务书与选岗指南.md](docs/02_备课任务书与选岗指南.md) — 5 人选岗上手卡、总统筹盯盘口诀与全部任务细则
  3. [docs/03_技术接口约定.md](docs/03_技术接口约定.md) — 技术 1/2/3 并行开工接口契约（含白名单门禁同步协议）
  4. [docs/04_软件准备与验收清单.md](docs/04_软件准备与验收清单.md) — 依赖锁定、`C1–C13` 补丁、`A1–A18` 工具与 `T1–T14` 验收项
  5. [docs/05_工位AI提示词卡.md](docs/05_工位AI提示词卡.md) — 学生端电子版 AI 提示词卡原稿（DeepSeek + Roo Code 版）
  6. [docs/06_机房组网与VibeCoding部署指南.md](docs/06_机房组网与VibeCoding部署指南.md) — 机房组网、`VS Code Portable + Roo Code` Harness、双备份与门外场边启停台指南
- **补丁跟踪表与依赖清单**：[patches/PATCH_LOG.md](patches/PATCH_LOG.md) ｜ [requirements.txt](requirements.txt)

> **两条安全红线**：
> 1. **保密边界**：`reference/teacher_solution/` 存放教师完整参考解与实测参数，**严禁拷给学生或放进学生镜像/U 盘**。
> 2. **还车原样复原**：借用小车复用实验室原装 TF 卡，全程采用**独立目录 + 独立 Conda 环境 `masterpi`** 隔离（不动实验室原目录和 `base` 环境，1 号车先导原始镜像留底），返校前执行 `Z3` 彻底清理归还。

---

## 三、目录结构与职责归属

```text
zj-course-code/
├─ docs/                        # 00–06 核心权威文档（纯文本 Markdown）
├─ sdk-python/                  # 对应车上隔离目录中的课程增量代码
│  ├─ tools/                    # 技术 1 (T1): 6 个运维与调试工具
│  ├─ common/                   # 技术 1 (T1): task_logger.py  |  技术 3 (T2b): arm_actions.py
│  ├─ vision/                   # 技术 2 (T2a): line_patrol / obstacle_avoid / status_light
│  ├─ config/                   # 技术 3 (T2b): task_config.yaml（占位参数）
│  ├─ Functions/                # 技术 3 (T2b): ReactorChallenge.py（由完整版挖空生成的学生填空版）
│  └─ tests/                    # 技术 3 (T2b): test_state_machine.py + fake_hw.py
├─ patches/                     # 技术 1 (T1): 针对 thuasta/thuei-2 的 C1–C13 补丁与跟踪表
├─ reference/teacher_solution/  # 技术 3 (T2b): 教师完整参考解与实测参数（严禁外发学生）
├─ scripts/                     # 隔离部署、sync_to_car / pull_from_car 门禁同步、导出干净学生包与还车清理脚本
├─ pytest.ini                   # 无硬件测试路径配置（根目录直接运行 pytest）
├─ requirements.txt             # 锁定 Python 依赖（numpy==1.26.4 必须 <2）
├─ AGENTS.md                    # AI 协作者规范
└─ .gitignore / .gitattributes
```

---

## 四、Git 新手命令速查与上游复用

> **新手提醒**：Git 不熟完全没关系，遇到看不懂的提示或报错，**多查本节速查表、网上搜索，或者直接把报错原文复制给 AI 问“这是什么意思、下一步怎么操作”**（也可以直接让你的 AI 编程工具帮你执行 Git 命令）。记住一条保命底线：**没搞清楚后果前，不要随便敲 `git push -f` 或 `git reset --hard` 这类强制覆盖/丢弃命令**。

### 1. 首次一次性配置与克隆

```bash
# ① 第一次用 Git 时配置署名（只需做一次，把示例换成自己的）
git config --global user.name "你的名字或GitHub用户名"
git config --global user.email "你的GitHub邮箱"

# ② 克隆本仓库（SSH 方式，推荐；如果没配过 SSH 密钥，改用下面 HTTPS 那行）
git clone git@github.com:dxd1202/zj-course-code.git
# HTTPS 备用：git clone https://github.com/dxd1202/zj-course-code.git

# ③ 在外部同级目录克隆上游旧仓库（不要放进 zj-course-code/ 里面！）
git clone https://github.com/thuasta/thuei-2.git

# ④ 进入本仓库开始工作
cd zj-course-code
```

- **充分复用 `../thuei-2` 现成素材与模块（避免重复造轮子）**：
  - **课件制作 / 总统筹（做 PPT 与卡片）**：直接复用 `../thuei-2/培训文档/` 里的现成图文——`2_ssh/`（VS Code SSH 连车截图与步骤）、`3_Camera and Ultrasound/`（16 张相机/超声波图与视频）、`4_wheels/`（I2C 地址与四轮编号图）、`5_ArmControl/`（机械臂坐标与舵机图）、`0_小车安装/` 与 `1_开发工具/`（跳过 `6_qrcode/`）；
  - **技术 1（`T1`）**：写 `tools/demo_all.py` 参考 `MecanumControl/Car_*_Demo.py` 和 `HiwonderSDK/*Demo.py`；写 `tools/lab_calibrate.py` 复用 `yaml_handle.py` 保证 `lab_config.yaml` 格式兼容；
  - **技术 2（`T2a`）**：写巡线与避障直接复用 `HiwonderSDK/mecanum.py`（`MecanumChassis`）与 `HiwonderSDK/PID.py`，不必手算四轮转速；
  - **技术 3（`T2b`）**：对照 `Functions/EmptyFunc.py` 对齐 `Running.py` 五接口，参考 `ArmIK/ArmMoveIK.py` 的调用方式（严禁照抄 `ColorSorting.py` 坐标）。
- **运行无硬件测试**：仓库已配 `pytest.ini`，在仓库根目录直接执行 `pytest` 即可，无需在业务代码里手写 `sys.path.append`。

### 2. 日常提交四步曲（直接推 `main`）

我们只有 3 位同学写代码、且各自目录已经拆开，**日常直接推 `main` 最省心**：

```bash
# ① 每次开工前，先拉取队友的最新改动
git pull origin main

# ② 改完自己负责的文件并自测后，看看改动了哪些文件（防止误传大文件或别人文件）
git status
git diff            # 想看具体改了哪几行可以敲这个，按 q 退出查看

# ③ 只暂存自己改的文件并提交（把路径换成实际改的文件或目录，引号里写简短说明）
git add sdk-python/tools/ patches/PATCH_LOG.md
git commit -m "feat(t1): add emergency_stop.py and rpc_task.py"

# ④ 推送到 GitHub（推完顺手去 WPS 共享表勾一下进度）
git push origin main
```

### 3. 按需拉分支提 PR（仅在改公共文件或大改动时）

如果你要改动 `task_config.yaml`、`docs/03_技术接口约定.md`、别人的目录，或者做了较大的改动想请搭档先帮忙看一眼再合入 `main`，再按下面流程拉分支提 PR（建议分支名如 `feat/t1-patches-tools`、`fix/<说明>`、`docs/<说明>`）：

```bash
git pull origin main
git checkout -b fix/update-task-config      # 创建并切换到新分支
git add <具体文件或目录>
git commit -m "fix: update config field"
git push -u origin fix/update-task-config   # 推到 GitHub 后，网页会弹出提 PR 按钮
# 等 PR 在网页上合并完成后，切回 main 并同步最新代码：
git checkout main
git pull origin main
```

### 4. 新手高频排坑速查

| 场景 / 命令 | 作用说明 |
|---|---|
| `git status` | 最常用“体检命令”：看当前在哪个分支、改了哪些文件、有没有漏 `add` |
| `git log -n 5 --oneline` | 看最近 5 次提交记录，确认自己的提交是否成功 |
| `git restore <文件路径>` | 某文件改乱了、**还没 `git add`**，把它还原回上次提交的样子 |
| `git restore --staged <文件路径>` | 不小心 `git add` 错了文件，取消暂存（不会删你写的代码） |
| 推送报错 `rejected` / `fetch first` | 说明队友刚先推了新提交。先执行 `git pull --rebase origin main`，没报错再 `git push origin main` |
| 拉取时提示 `CONFLICT`（冲突） | 别慌，打开冲突文件或直接把提示贴给 AI / 发群里，两人确认保留哪版后再 `git add` + 继续提交 |

### 5. 提交避坑清单

- **严禁提交**：`wheels/`、`.whl`、`.img`、视频、日志/CSV、本地渲染的 `.html`、路由器密码、真实 IP 表（`device_ips.*`）、学生个人隐私。
- **不强推、勤拉取**：严禁 `git push -f`；样车联调期间的通用代码修复当天推回仓库；出发前彩排完在 `main` 打 `v1.0-freeze` 封版。
- **换行符已统一**：`.gitattributes` 已强制 `.sh/.py/.yaml/.md` 使用 Linux `LF`，避免香橙派执行脚本报 `/bin/bash^M` 错误。

---

## 五、硬件与环境基线

- **小车平台与型号**：主控板 **香橙派 Orange Pi AIpro（20T）**（Ubuntu 22.04 aarch64，独立 Conda 环境 `masterpi` / Python 3.9）+ 车体 **幻尔 Hiwonder MasterPi**（麦轮底盘 + 5 舵机机械臂 + USB 摄像头 + I2C 超声波；香橙派与扩展板间通过引脚 3/5/6 的 3 根公对母杜邦线通信，正常上电为香橙派亮 2 个黄灯 + 扩展板亮红灯）
- **官方与上游技术文档**：
  - 幻尔 MasterPi 官方文档：https://docs.hiwonder.com/projects/MasterPi/en/latest/ ｜ Wiki：https://wiki.hiwonder.com/projects/MasterPi/en/latest/ （原厂配树莓派，驱动与 I2C 总线 7 以 `thuasta/thuei-2` 适配为准）
  - 香橙派 Orange Pi AIpro 官方资料：http://www.orangepi.cn/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-AIpro.html ｜ 昇腾社区：https://www.hiascend.com/
  - 清华自动化系适配仓库（含全套中文培训文档）：https://github.com/thuasta/thuei-2
- **隔离部署原则**：复用原装卡，部署前先检查是否已存在 `/root/thuei-1`，**严禁覆盖实验室原有目录**；课程代码放新建独立目录（如 `/root/zj-workspace`），优先通过 `PYTHONPATH` 隔离运行（仅在确认无原 `/root/thuei-1` 时才建临时软链，还车 `Z3` 删除）
- **通信与网络**：`SSH 22` / `MJPEG 8080` / `JSON-RPC 9030`（仅限便携路由器局域网，全程免装 VNC）；不提前写死 IP，连网后实测登记至 WPS 表 `Sheet3`
- **备课期硬件节奏**：阶段一写代码无需硬件（纯电脑 + `pytest`）；阶段二真车联调核心需要 **1 号车 + 红胶带与简化道具 + 自备 TF 读卡器 + 正式便携路由器（中兴 AX3000 巡天版 `E2631`）**（单车调 `T5/T6` 可先用手机热点应急），待 `T6b` 定下间距且确认中学空间长宽后再定制 2 张**卷筒发货**哑光赛道喷绘布；助教分发 U 盘在 `P6` 踩雷时实测验通，详见 [docs/02_备课任务书与选岗指南.md](docs/02_备课任务书与选岗指南.md) 第二节「备课各阶段所需硬件速查」
