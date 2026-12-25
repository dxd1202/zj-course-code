# 寒假高中生具身智能活动 · 软件准备总清单

> **执行口径说明**：本文档用于查询依赖锁版本、必修补丁 `C1–C13`、预制工具 `A1–A18` 与样车验收项 `T1–T14`。实际操作时请同时遵守两点最新约定：① 借用小车复用实验室原装 TF 卡，部署采用**独立新建目录 + 独立 `masterpi` 环境**（严禁覆盖原有 `/root/thuei-1` 目录或 `base` 环境），1 号车先导出原始镜像留底，返校按任务书 `Z3` 原样复原；② 课程日程与课时以 [课程表与教学大纲.md](课程表与教学大纲.md) 为准，各车 IP 连便携路由器后实测登记，不提前写死。

> 依据工作区三份文档：《培训课程方案 v0.1》《项目实践方案 v0.1》《项目实践主题_守望核心 v0.1》，以及开源仓库 [thuasta/thuei-2](https://github.com/thuasta/thuei-2)。
>
> 培训范围：一天半，必做“巡线过 S 弯 → 超声波避障并重新寻线 → 抓绿色控制棒插入堆芯 → 返回主控室停 3 秒”；状态灯判读为拓展挑战；燃料组件转运、ArUco/二维码不纳入本次共同课时。
>
> 核心结论：**先把一套“金色机器人镜像”做稳定，再复制到每台车；不要让学生现场装环境。** 仓库能跑演示，但离完整任务还有差距，必须先修 10 余个兼容点并补 10 余个教学脚手架（详见第 4、5 节）。

---

## 0. 一页结论：活动前必须完成的 6 件事

| 优先级 | 必须产物 | 验收标准 |
|---|---|---|
| P0 | 1 台“金色样车”的系统镜像 | 断电重启后可 SSH、看 8080 视频流、I2C 扫到 0x7A/0x77、电机/舵机/急停均可用 |
| P0 | 修好的学生代码包 | `MasterPi.py` 不崩；巡线、避障、抓放演示可跑；不含教师参考解 |
| P0 | 独立的 8080 视频 + 9030 RPC 启动方式 | 没有官方 APP 也能用浏览器和预制 RPC 客户端启动/停止玩法 |
| P0 | 急停、环境自检、相机、阈值标定、日志工具 | 每个工具都在样车上实测通过 |
| P0 | 学生机/教师机工具包 + 离线资源 | SSH、VS Code Remote-SSH、MobaXterm、TightVNC 可用；断网也能恢复环境 |
| P0 | AI 使用规则和提示词卡 | 每个工位一张；学生知道红黄绿灯和“提问五件套” |

**不要做的事**：不在学生机上装全套 Anaconda；不在机器人上启用/升级 CANN、NPU、ROS、Docker；不把完整任务代码、完整答案或已调好的场地参数发给学生；不在活动前升级已经稳定的系统包。

---

## 1. 软硬件基线（据三份文档与仓库确认）

| 项目 | 基线 | 依据/备注 |
|---|---|---|
| 主控 | Orange Pi AI Pro（香橙派 AI Pro，文档主机名 `orangepiaipro-20t`） | 仓库使用 `OPi.GPIO`、`ai_pro_pin_map.py`、I2C 总线 7 |
| 系统 | Ubuntu 22.04 LTS aarch64（学校现成镜像优先） | 讲义出现 `(base) HwHiAiUser@orangepiaipro-20t`；以实机 `uname -a` 为准 |
| Python | Conda `base` 通常为 Python 3.9；克隆为独立环境 `masterpi` | 讲义要求 `conda create -n masterpi --clone base`；不要改 base |
| 摄像头 | USB 摄像头，UVC/V4L2，代码按 640×480 处理 | `/dev/video0`，OpenCV `VideoCapture(0)` 或 `-1` |
| 电机/舵机 | 4 路电机；机械臂 PWM 舵机 ID 1（夹爪）、3/4/5/6（关节） | 经扩展板 I2C 地址 `0x7A` 控制 |
| 超声波 | I2C 超声波，总线 7，地址 `0x77` | `HiwonderSDK/Sonar.py` |
| 通信端口 | SSH 22、VNC 5901、MJPEG 8080、JSON-RPC 9030 | `MasterPi.py`、`MjpgServer.py`、`RPCServer.py` |
| 仓库路径 | 代码硬编码 `/root/thuei-1/sdk-python` | 必须让 `/root/thuei-1` 指向实际的 `thuei-1` 目录 |
| 运动 | 视觉巡线、超声波避障、ArmIK 逆运动学 | 不使用红外/磁循迹；机械臂操作前车辆必须停稳 |

### 1.1 培训功能与软件对应关系

| 培训内容 | 现成程序 | 需要补的软件 |
|---|---|---|
| 开机自检、看视频流 | `MasterPi.py`、`MjpgServer.py`、`RPCServer.py` | 启动脚本、环境自检、急停、RPC 客户端 |
| 视觉巡线 | `Functions/VisualPatrol.py`、`lab_config.yaml` | 参数配置化、LAB/ROI 标定工具、补丁 |
| 超声波避障 | `Functions/Avoidance.py`、`HiwonderSDK/Sonar.py` | 阈值配置化、与巡线状态机对接、日志 |
| 机械臂抓放 | `ArmIK/ArmMoveIK.py`、`Functions/ColorSorting.py` | 可配置抓放动作封装、坐标标定、空跑保护 |
| 整合任务 | 仓库**没有** | `Functions/ReactorChallenge.py` 状态机骨架、教师参考解 |
| 拓展：状态灯 | `Functions/ColorDetect.py` 仅有通用颜色识别 | 固定 ROI 的蓝/绿判别、连续帧投票、分支状态 |
| 调试/复盘 | 无 | CSV 日志、参数卡、常见故障表 |

---

## 2. 机器人端软件清单

### 2.1 系统工具（每台车）

| 软件/组件 | 要求 | 用途 | 检查命令 |
|---|---|---|---|
| Ubuntu 22.04 aarch64 | 使用已配好的学校镜像；先备份再统一 | 基础系统 | `uname -m`、`lsb_release -a` |
| OpenSSH Server | 已安装、开机自启、允许 root SSH | 远程终端/VS Code | `systemctl status ssh` |
| git | 安装 | 拉取/更新代码（活动时优先用离线包） | `git --version` |
| i2c-tools | 安装 | 扫描 I2C 7 上的 0x7A/0x77 | `i2cdetect -l`、`i2cdetect -y -r 7` |
| v4l-utils | 安装 | 确认摄像头设备节点 | `v4l2-ctl --list-devices` |
| net-tools | 建议安装 | 兼容讲义里的 `ifconfig`；也可用 `ip addr` | `ifconfig` 或 `ip addr` |
| tightvncserver | 安装 | 需要看 OpenCV 窗口时使用；浏览器看视频可不装 | `vncserver :1 -geometry 1920x1080` |
| curl | 安装 | 测试 RPC/视频流 | `curl --version` |
| NetworkManager | 系统自带 | 配置 Wi-Fi、自动连接 | `nmcli con show` |
| Conda | 系统自带 | 管理 `masterpi` 环境 | `conda --version` |
| 系统时区/时间 | Asia/Shanghai，活动前校时 | 日志时间一致 | `date`、`timedatectl` |

```bash
sudo apt update
sudo apt install -y git openssh-server i2c-tools v4l-utils net-tools tightvncserver curl
sudo systemctl enable --now ssh
```

> 不要升级内核、桌面、CANN 或系统自带的 Python/Conda。活动前只补缺的包。

### 2.2 Python 依赖（在 `masterpi` 环境内）

完整文件见同目录 [requirements-orangepi.txt](requirements-orangepi.txt)。

| 包 | 建议锁定版本 | 用在哪 | 备注 |
|---|---|---|---|
| Python | 3.9.x | 全部代码 | 以镜像 Conda base 为准；不要混用系统 Python 2 |
| numpy | 1.26.4 | 图像、数组 | **必须 <2**；仓库使用 `np.int0`，NumPy 2 已移除 |
| opencv-python | 4.8.1.78 | 相机、颜色、轮廓、`imshow` | 装非 headless 版本；不要与 `opencv-contrib-python` 同时装 |
| pandas | 2.2.3 | `Avoidance.py` 的距离滤波 | 目前每帧建 DataFrame；功能可跑，性能优化另做 |
| PyYAML | 6.0.2 | `lab_config.yaml`、`Deviation.yaml` | 必需 |
| matplotlib | 3.8.4 | `ArmIK/ArmMoveIK.py` 顶层导入 | 设置 `MPLBACKEND=Agg`，避免 SSH 无显示时后端报错 |
| Pillow | 10.4.0 | `Functions/ImgAddText.py` | 可选但建议装 |
| smbus2 | 0.5.0 | 扩展板、超声波 I2C | 不要换成 `smbus` |
| OPi.GPIO | 0.5.2 | 蜂鸣器/GPIO；`Board.py` 顶层导入 | 保留仓库自定义 `ai_pro_pin_map.py` |
| json-rpc | 1.15.2 | 9030 RPC | pip 包名是 `json-rpc`，不是 `jsonrpcserver` |
| Werkzeug | 2.3.8 | RPC HTTP 服务 | 与旧写法 `@Request.application` 匹配，先锁定 |
| pytest | 可选 | 无硬件状态机测试 | 教师机/CI 用，学生机可不装 |

> 讲义里写的是 `opencv-python==4.6.0.66`，属于旧环境排障版本；本清单用 4.8.1.78 作为起始基线。若在金色样车上发现调用差异，回退到 4.6.0.66 也可以，但要与 `numpy==1.26.4` 一起锁定并实测；只换 OpenCV 而不记录版本的做法应避免。

**明确不需要**：`RPi.GPIO`、`rpi_ws281x`、`opencv-python-headless`、ROS、Docker、CANN/NPU 工具链、ArUco 额外包（本次培训不考二维码）。

### 2.3 建立独立环境与依赖锁定

```bash
# 先把本目录的 requirements-orangepi.txt 拷到 /root/thuei-2/
conda create -n masterpi --clone base
conda activate masterpi
pip install -r /root/thuei-2/requirements-orangepi.txt
echo 'export MPLBACKEND=Agg' >> ~/.bashrc
pip freeze > /root/thuei-2/requirements.lock.txt
```

要求：

- 全部安装、调试都在 `masterpi` 环境；确认命令提示符为 `(masterpi)`。
- 依赖锁文件、wheelhouse 和镜像一起归档；已装好但难以复现的环境不算有效交付。
- 若原镜像里的 OpenCV 已验证可用，不要盲目重装；只对新增机器做统一固化。
- 课后如需批量安装，优先用**同架构、同 Python 版本**的机器生成 wheelhouse：

```bash
# 在金色样车上执行一次，再把 wheelhouse 拷到 U 盘
conda activate masterpi
pip download -r requirements-orangepi.txt -d /root/offline/wheels
# 断网安装
pip install --no-index --find-links /root/offline/wheels -r requirements-orangepi.txt
```

### 2.4 驱动与硬件接口清单

| 链路 | 需要准备/确认的驱动或接口 | 检查方法与预期 | 备注 |
|---|---|---|---|
| USB 摄像头 | Linux 内核 `uvcvideo` + V4L2；无需厂商驱动 | `v4l2-ctl --list-devices` 能看到 USB Camera；`/dev/video0` 存在 | 同一时刻只能有一个进程占用相机 |
| 扩展板（电机/舵机/电池） | 内核 I2C 总线 7；用户态 `smbus2` | 以 root 执行 `i2cdetect -y -r 7`，应出现 `0x7A` | 地址不对先查线/供电/权限，不要改代码猜 |
| I2C 超声波 | 同一 I2C 7；`0x77` | 扫描应出现 `0x77`；`Sonar.getDistance()` 返回 0～5000 mm | 代码内除 10 得到 cm |
| 蜂鸣器/GPIO（可选） | `OPi.GPIO 0.5.2` + `ai_pro_pin_map.py` 的 `_BOARD` 映射 | `import HiwonderSDK.Board` 不报 `KeyError: 31` | 不用蜂鸣器时建议把 `Board.setBuzzer()` 设为 `pass`，避免 RPC 导入时触发 GPIO |
| 状态灯/GPIO | 本次不使用 AI Pro 的 NPU/CANN；板载 LED 由超声波模块控制 | `Sonar.setPixelColor()` 可用即可；扩展板 RGB 不可用 | `Board.py` 已注释 RGB；不要按树莓派方式装 `rpi_ws281x` |
| USB 串口调试（PC 端） | WCH CH340/CH343（或实际串口桥芯片）驱动 | Windows 设备管理器出现 `USB-SERIAL CH340 (COMx)`；macOS 出现 `/dev/tty.wchusbserial*` | MobaXterm 串口 115200；实际芯片以现场为准，备 CP210x |
| SSH/VNC | 无额外驱动；使用 OpenSSH、VNC Viewer | `ssh root@<IP>` 成功；VNC 连 `<IP>:1` | 网络与账号问题优先用串口排查 |
| Wi-Fi | 板载无线网卡 + NetworkManager | 重启后自动连到活动路由器 | 活动场地不要只依赖校园 802.1X |
| HDMI 桌面 | 板载显示驱动 | 接 HDMI0；默认桌面用户见讲义 | 不是必须；SSH+浏览器优先 |

> 关键说明：仓库通过 I2C 7 驱动扩展板，不使用树莓派的 `RPi.GPIO`；`ai_pro_pin_map.py` 已经给出 Orange Pi AI Pro 的物理排针映射。不要为了“修 GPIO”去覆盖这个文件或安装树莓派库。

### 2.5 网络、账号与端口

| 项 | 要求/做法 |
|---|---|
| 活动网络 | 单独路由器/AP，关闭 AP 隔离（Client Isolation），2.4/5 GHz 均可；不要依赖临时手机热点 |
| IP 规划 | 例：`192.168.50.101～120`，每台车固定 DHCP 预留；标签写“车位号 / IP / 主机名” |
| 自动连接 | 用 `nmcli con show` 确认活动 Wi-Fi 为 autoconnect；重启后能自动上线 |
| 账号 | 讲义默认：串口/SSH `root` / `Mind@123`，桌面 `HwHiAiUser` / `Mind@123`；活动前按场地要求统一口令，不要把密码写进学生可见提示词 |
| 端口 | 22 SSH、5901 VNC、8080 视频、9030 RPC |
| 防火墙 | 若启用 ufw，放行上述端口；若不启用，确认路由器只允许课堂设备访问 |
| 安全边界 | 9030 RPC **没有鉴权**；只在封闭课堂局域网开放，不映射公网、不做端口转发 |
| 浏览器 | 视频流 `http://<IP>:8080/?action=stream`，单帧 `http://<IP>:8080/?action=snapshot` |

---

## 3. 学生机 / 教师机软件清单

### 3.1 必装（Windows 10/11 机房）

| 软件 | 版本/来源 | 用途 | 检查 |
|---|---|---|---|
| MobaXterm Home Portable | 官网便携版 | SSH、串口、SFTP、X11；串口连接 115200 | 能连 `root@<IP>` 和 COM 口 |
| VS Code | 官网 System Installer 或 User Installer | 远程编辑/终端/调试 | `code --version` |
| VS Code 扩展：Remote - SSH | Microsoft，`ms-vscode-remote.remote-ssh` | 连上香橙派编辑代码 | 左下角显示 `<IP>` |
| VS Code 扩展：Python、Pylance | Microsoft | 远程语法检查与解释器选择 | 选择 `/usr/local/miniconda3/envs/masterpi/bin/python` 或实际路径 |
| TightVNC Viewer | 官网 | 看 OpenCV 窗口（可选） | 连 `<IP>:1` |
| OpenSSH Client | Windows 可选功能 | 终端 SSH | `ssh -V` |
| WCH CH34x 驱动 | WCH 官网，按实际桥接芯片 | 串口调试（无网络时排障） | 设备管理器出现 COM 口 |
| Chrome 或 Edge | 最新版 | 看 8080 MJPEG 视频流、AI 网页 | 打开 stream 不空白 |
| 7-Zip | 可选 | 解压离线资源 | — |

### 3.2 可选（Mac / Linux 教师机）

| 软件 | 用途 |
|---|---|
| 系统终端 + `screen`（macOS） | 串口调试：`sudo screen /dev/tty.wchusbserial* 115200` |
| VS Code + Remote - SSH | 统一编辑体验 |
| TightVNC Viewer / TigerVNC | 看远程桌面 |
| WCH CH34x macOS 驱动 | USB 串口识别 |
| Chrome/Edge | 8080 视频流、AI |

### 3.3 离线资源与安装策略

- **建议不要求学生在自己的电脑上装 Anaconda**：本次代码都在香橙派上运行；学生机只承担 SSH、编辑、浏览器和 AI 提问。这样一天半时间不被本地环境消耗。
- 每个工位（或每 2～3 人）准备一个离线 U 盘，内容至少包括：
  - `thuei-2` 仓库压缩包（不要依赖现场 GitHub）；
  - `requirements-orangepi.txt`、`requirements.lock.txt`、`wheels/`；
  - 金色镜像备份；
  - MobaXterm 便携版、VS Code 安装包、TightVNC Viewer、CH34x 驱动；
  - 本清单、学生 AI 提示词卡、应急排障表。
- VS Code 的 Python 扩展在远程端首次连接可能需要下载；教师机/机房提前缓存，或接受远程端离线功能退化（Remote-SSH 基本编辑仍可用）。
- 如果使用 GitHub Copilot/Qwen/Trae：仅在学生机上装，提前登录测试；不要把机器人 SSH 密码或代码仓库直接交给 Agent。

### 3.4 AI 工具准备

| 项 | 活动前动作 |
|---|---|
| AI 入口 | 选定一个浏览器可用的大模型问答入口（学校平台/商用网页/本地模型均可），在 D-3 前确认网络与并发可用 |
| 账号 | 现场统一学生账号或免登录入口；避免临时做 GitHub 学生认证、双重验证 |
| 规则 | 只用于 debug 和答疑；完整任务代码与完整方案由学生完成；实车验证保留 |
| 提示词 | 每工位打印《工位AI提示词卡》；教师备一份“助教系统提示词” |
| 隐私/边界 | 不上传姓名学号、密码、内网 IP、含人脸的图片、完整仓库；只贴报错片段和必要截图 |

---

## 4. 开源仓库兼容问题与必修补丁

仓库：`thuasta/thuei-2`，实际可用代码在 `thuei-1/sdk-python/`，但代码写死 `/root/thuei-1/sdk-python`。**先做路径映射**：

```bash
# 推荐：仓库放在 /root/thuei-2，再建立固定软链
cd /root
git clone https://github.com/thuasta/thuei-2.git thuei-2   # 或离线解压
ln -sfn /root/thuei-2/thuei-1 /root/thuei-1
readlink -f /root/thuei-1
# 预期：/root/thuei-2/thuei-1
```

> 如果 `/root/thuei-1` 已经存在，先确认其内容再改名备份，不要直接覆盖。

### 4.1 必修问题清单

| 编号 | 问题 | 证据（仓库文件） | 直接症状 | 预制修法 | 验证 |
|---|---|---|---|---|---|
| C1 | `Board` 里没有 `PixelColor` | `HiwonderSDK/Board.py` 仅注释了 `PixelColor`；`MasterPi.py:77-78`、`ColorSorting.py:130-131` 调用 `Board.PixelColor(...)` | `AttributeError: module 'HiwonderSDK.Board' has no attribute 'PixelColor'`，MasterPi 启动即崩 | 在 `Board.py` 增加打包 RGB 的函数（见下） | 跑 `MasterPi.py` 不崩；超声波灯可设置 |
| C2 | `Board.RGB` 不存在但多个玩法调用 | `ColorDetect.py:74-90`、`ColorSorting.py:78-94`、`ColorTracking.py`、`Color_Warning.py` | 启动玩法时报 `module 'HiwonderSDK.Board' has no attribute 'RGB'` | 将 `set_rgb(color)` 整体改为 `return`（不控制扩展板 RGB）；保留超声波灯即可 | 分别导入/启动 `ColorDetect`、`ColorSorting` 无报错 |
| C3 | 路径写死 | `MasterPi.py:94` 读取 `/home/pi/MiniPi/CameraCalibration/loading.jpg`；大量文件 `sys.path.append('/root/thuei-1/sdk-python/')` | 找不到加载图；换目录/仓库名就 import 失败 | 软链 `/root/thuei-1`；`MasterPi.py` 改成基于 `__file__` 的路径 | 从任意目录启动 `MasterPi.py` 均能找到 `loading.jpg` |
| C4 | `np.int0` 被 NumPy 2 移除 | `VisualPatrol.py:212`、`ColorDetect.py:274`、`ColorSorting.py:326`、`ColorTracking.py:243` | `AttributeError: module 'numpy' has no attribute 'int0'` | 锁 `numpy==1.26.4`；或全部改为 `cv2.boxPoints(rect).astype(int)` | 启动巡线/颜色识别无 `np.int0` 报错 |
| C5 | 单模块与主程序读取相机方式不同 | `VisualPatrol.py:251`、`ColorSorting.py:371` 读 8080 流；`Avoidance.py:192` 直接读第 0 路 | 不开 `MasterPi.py` 时巡线/分拣读不到流；开了主程序又抢相机 | 预制启动器（读 0 或读 `http://127.0.0.1:8080/?action=stream` 两种模式），并在文档注明“一个进程独占相机” | 单模块模式与主程序模式各跑一次 |
| C6 | `Camera.py` 用 `VideoCapture(-1)` | `Camera.py:36,66,72` | 某些镜像/多摄像头下打不开 | 改为 0，留环境变量 `THUEI_CAM` 覆盖 | `Camera().camera_open()` 读帧成功 |
| C7 | 没有完整任务程序 | 仓库没有 `ReactorChallenge.py`；`Running.py:18-29` 中 7、8 为 `None` | 8080 主程序缺少直接切入比赛任务的入口 | 新增 `Functions/ReactorChallenge.py` 骨架并注册到 `Running.py` 的 7 号 | RPC `LoadFunc(7)` + `StartFunc` 可启动/停止 |
| C8 | 9030 RPC 需心跳，且仓库无前端 | `Running.py:31-33` 心跳有效 15 s；`Running.py:94` 超时自动卸载；仓库无 APP/前端源码 | 用脚本启动任务后 15 s 自动停止；找不到“官方 APP” | 预制 `tools/rpc_task.py`：LoadFunc→StartFunc→每 5 s Heartbeat→Ctrl+C 停止；或教师拿到官方 APP | 任务连续运行 >30 s 不自动卸载 |
| C9 | `lab_adjust.py` 没有可拖动的阈值 | `Functions/lab_adjust.py` 只有固定阈值掩膜显示，没有 `createTrackbar` | 与课程 A3“现场拉阈值”不符，学生缺少交互调参方式 | 新建 `tools/lab_calibrate.py`：原始相机/图片 + LAB 滑块 + ROI + 保存 YAML | 现场改红色阈值后 YAML 持久化，重载生效 |
| C10 | `ColorSorting.py` 不是“抓棒入堆芯” | `ColorSorting.py:179-184` 是红/绿/蓝方块分拣坐标；`coordinate` 是固定值 | 直接拿它当比赛抓放会坐标错误、夹空/放歪 | 新建 `common/arm_actions.py`，配置化 `pick_pose/place_pose` 和夹爪开合；`ColorSorting` 只当 IK 调用参考 | 空跑不碰道具；标定后抓取/插入成功 |
| C11 | 无软件急停、无日志、无无硬件测试 | 仓库无相关文件 | 主程序卡死/异常时轮子继续输出；复盘依据不足 | 新建 `tools/emergency_stop.py`、`common/task_logger.py`、`tests/test_state_machine.py` | 任务运行时从第二条 SSH 执行急停，任务停止且四轮持续为 0；日志字段齐全 |
| C12 | 可选性能点 | `Avoidance.py:138-144` 每帧创建 `pandas.DataFrame` | 帧率低、SSH 调试卡 | 正式展示前若卡顿，改成固定长度 `deque` 均值/标准差；阈值逻辑保持原样 | 实测帧率提升且距离读数稳定 |
| C13 | 主程序退出不保证停轮 | `MasterPi.py:130-132` 只 `break` 出循环，没有 `finally` 停轮 | Ctrl+C/异常退出后扩展板可能保留最后速度 | 给 `MasterPi.main` 加 `try/finally`：卸载当前玩法、四轮全 0；启动脚本也必须能触发清理 | 运行中 Ctrl+C，车轮保持停止；再运行不异常 |

### 4.2 最小补丁代码

```python
# 1) HiwonderSDK/Board.py：补回 PixelColor（放在 setBuzzer 前即可）
def PixelColor(r, g, b):
    return (int(r) << 16) | (int(g) << 8) | int(b)

# 2) 不用扩展板 RGB 时：把各玩法中的 set_rgb 改成空实现
def set_rgb(color):
    return
```

```python
# 3) MasterPi.py：加载图不要写死到 /home/pi
import os
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
loading_picture = cv2.imread(os.path.join(BASE_DIR, "CameraCalibration", "loading.jpg"))
```

```python
# 4) NumPy 2 兼容（如暂不锁 numpy<2）
box = cv2.boxPoints(rect).astype(int)   # 替换 np.int0(cv2.boxPoints(rect))

# 5) Camera.py：优先用 0，并允许环境变量覆盖
import os
cam_index = int(os.getenv("THUEI_CAM", "0"))
self.cap = cv2.VideoCapture(cam_index)
```

```python
# 6) Running.py：注册新任务（先只注册骨架，不把教师解放进学生包）
import Functions.ReactorChallenge as ReactorChallenge
FUNCTIONS[7] = ReactorChallenge

# 7) MasterPi.py：退出兜底（示意，放在主循环外层 try/finally）
try:
    while True:
        ...
except KeyboardInterrupt:
    pass
finally:
    Running.unloadFunc()          # 停当前玩法
    for i in range(1, 5):
        Board.setMotor(i, 0)      # 四轮全 0
```

> 修改前先备份原文件：`cp file.py file.py.bak`。每个补丁只做一件事，并记录到教师维护表。不要直接改动 `thuei-1` 原始仓库后还声称它是“官方原版”；建议用独立分支或 `patched/` 覆盖层。

---

## 5. 需要预制的代码与配置（完整清单）

### 5.1 预制原则

| 层级 | 预制程度 | 内容 |
|---|---|---|
| 教师/基础设施 | **完整预制并实测** | 镜像、依赖、启动、自检、急停、相机/阈值标定、RPC 心跳客户端、日志、配置加载、状态机骨架、测试框架 |
| 学生 | **只给骨架和参数接口** | 状态转移实现、避障后重寻线、抓放坐标标定、拓展分支、记录卡；保留空白或 `TODO`，答案留空 |
| 教师专用 | **完整参考解，单独存放** | 任务完整实现、状态灯分支、标准测试结果；**不得出现在学生镜像/学生 U 盘** |

### 5.2 文件清单

> 下表相对路径均以 `/root/thuei-1/sdk-python/` 为根（`tools/`、`common/`、`config/`、`tests/` 等）；也可以把它们放在独立 `patched/` 覆盖层，但必须保证启动脚本显式加入 `PYTHONPATH`。教师参考解不要放进学生包。

| 编号 | 预制产物（建议路径） | 级别 | 作用与内容 | 验收 |
|---|---|---|---|---|
| A1 | `requirements-orangepi.txt`、`requirements.lock.txt` | P0 | 锁定机器人端依赖；见同目录文件 | `pip check` 通过；`numpy<2` |
| A2 | `bootstrap_orangepi.sh` | P0 | 幂等安装系统包、建软链、建 `masterpi` 环境、装依赖、写环境变量；base 保持原样 | 新机器执行一次后 `env_check.py` 通过 |
| A3 | `tools/env_check.py` | P0 | 检查架构/OS/Python、全部 import、numpy 版本、路径、I2C 0x7A/0x77、相机、8080/9030 端口（有则查） | 输出 Pass/Fail 表；退出码非 0 表示不合格 |
| A4 | `tools/camera_probe.py` | P0 | 用原始相机抓 640×480 快照到 `captures/`，打印帧率；不经过 8080 标注流 | 在场地灯光下能抓到红线/蓝绿灯/绿棒照片 |
| A5 | `tools/demo_all.py` | P0 | A1 演示：相机读一帧、超声波读一次、四轮短促动作、机械臂回安全位、夹爪开合；每步有 `finally` 停轮 | 垫起车轮后安全执行；Ctrl+C 立即停 |
| A6 | `tools/emergency_stop.py` | P0 | **不初始化相机**。先创建 `/tmp/thuei_estop` 停车标志，再尝试 RPC `StopFunc`→`UnloadFunc`（超时 1 s 不阻塞），再直接 `Board.setMotor(1..4,0)` 并重复保持 2 s；`--reset` 清除标志；物理电池/扩展板开关仍是最高优先级急停 | 任务运行时从第二条 SSH 执行：当前玩法停止、四轮持续为 0；静态下可重复执行 |
| A7 | `tools/rpc_task.py` | P0 | JSON-RPC 客户端：`LoadFunc(7)`→`StartFunc`→每 5 s `Heartbeat`→Ctrl+C 时 `StopFunc`/`UnloadFunc`；可指定 IP 与函数号 | 任务运行 >30 s 不被自动卸载；Ctrl+C 安全停 |
| A8 | `tools/lab_calibrate.py` | P0 | LAB 阈值工具：输入支持图片文件/原始相机；`cv2.createTrackbar` 调 L/A/B 上下限；显示掩膜与 ROI 框；保存/恢复 YAML；**不驱动电机机械臂** | 现场调红色与蓝/绿阈值并可复现；保存后重启生效 |
| A9 | `config/task_config.yaml` | P0 | 集中参数：模式、巡线颜色/速度/ROI/PID、超声波阈值、状态灯 ROI 与连续帧数、机械臂 home/pick/place 坐标、夹爪开合脉宽、超时、日志开关 | 任何可调参数不在业务代码里散落；加载失败明确报错 |
| A10 | `Functions/ReactorChallenge.py` | P0 | 五接口状态机**骨架**：`init/start/stop/exit/run`；状态枚举、超时、日志、异常停轮；抓放与拓展留 `TODO` | 可被 `Running.py` 7 号加载；只跑空状态机不撞车 |
| A11 | `common/arm_actions.py` | P0 | 数据驱动的 `home()`、`gripper(open/close)`、`move_to_pose(name)`、`pick_and_place(pick, place)`；检查 `setPitchRangeMoving` 返回 `False`；所有动作可中断 | 空跑不碰道具；坐标未标定时停止动作并报错 |
| A12 | `common/task_logger.py` | P1 | 每次运行一个 CSV：`t,run_id,state,line_cx,sonar_cm,light,action,result,note`；状态切换/抓放结果/超时都写 | 学生能用于复盘；文件按日期/车位命名 |
| A13 | `tests/test_state_machine.py` + `tests/fake_hw.py` | P0 | 不接硬件测试：伪相机返回合成红线/色块，伪超声波给序列，伪 Board 记录电机/舵机调用；验证状态转移、超时、急停、日志 | 在教师机或板上无硬件即可 `pytest` 通过 |
| A14 | `reference/teacher_solution/` | P0（仅教师） | 完整整合任务、状态灯拓展、标准测试脚本与结果；独立目录/分支 | 样车完整档 ≥1 次成功；拓展连续 3 次判对（若开设） |
| A15 | `vision/status_light.py` | P2（拓展） | 固定 ROI 蓝/绿判别；连续 N 帧一致才输出；置信度/无目标；只输出结果不直接控车 | 只在蓝/绿灯牌 ROI 上响应；不把绿棒/蓝道具误判 |
| A16 | `backup/` | P0 | 备份 `CameraCalibration/calibration_param.npz`、`map_param.npz`、`Deviation.yaml`、`lab_config.yaml`、原始补丁文件 | 覆盖前自动备份；可一键恢复 |
| A17 | `docs/student_card.md`、`docs/teacher_runbook.md` | P0 | 学生：接线、开关机、参数记录卡、AI 卡；教师：启动/关机、故障树、Top 5、恢复流程 | 打印张贴；新助教按文档能独立开机 |
| A18 | 金色镜像 + `wheels/` + 离线仓库包 | P0 | 每台车可恢复；断网可安装 | 抽一台车从镜像恢复并跑完整自检 |

### 5.3 状态机骨架要求（学生拿到空白处）

建议状态链：

```
IDLE
  └─ start → LINE_FOLLOW
                ├─（拓展）到岔路 → LIGHT_DECIDE → 选支路 → LINE_FOLLOW
                ├─ 超声波 < 阈值 → AVOID → SEARCH_LINE → LINE_FOLLOW
                ├─ 到控制棒架 → ALIGN_PICK → PICK → ARM_RAISE
                ├─ 到堆芯 → ALIGN_CORE → INSERT → ARM_HOME
                └─ 到终点 → RETURN_STOP → STOP
```

骨架必须满足：

- 五接口：`init()` 加载配置/回安全位；`start()` 重置状态；`stop()`/`exit()` 停轮并安全复位；`run(img)` 只做“看当前帧 + 状态步进”，不长时间阻塞。
- 异常处理：任何异常先 `MotorStop()`，再打印“状态 + 最后一行异常”；不要停在一个危险动作中途。`run(img)` 每帧先检查 `/tmp/thuei_estop`，存在则立即停轮并保持 `STOP`，直到教师清除标志。
- 单参数原则：所有速度、阈值、ROI、坐标、脉宽从 `task_config.yaml` 读；学生一次只改一个值，写记录卡。
- 机械臂仅在车停稳后动；抓放动作里每个 `setPitchRangeMoving` 都检查返回值。
- 状态超时：例如 `AVOID` 超过 N 秒强制停车并报告；不在场地里“无限找线”。
- 日志：状态切换、阈值、动作结果、超时都写入 CSV。
- 拓展：灯色只在固定 ROI 内判断，连续帧一致后二选一；判错就停车报告，不做“自行退回”的额外状态机（课程已删）。

### 5.4 配置示例（仅作占位，非调好参数）

```yaml
# config/task_config.yaml（示例骨架）
mode: full              # base / full / extension
line:
  color: red
  base_speed: 30        # 教学建议 25~35，现场再定
  roi: [[240, 280, 0, 640, 0.1], [340, 380, 0, 640, 0.3], [430, 460, 0, 640, 0.6]]
sonar:
  threshold_cm: 30
light:
  enabled: false
  roi: [null, null, null, null]   # x1,y1,x2,y2，在岔路停车位用相机标定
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
```

> `ColorSorting.py` 里的 `(-15,14,2)`、`(-18,9,3)` 等是实验室“红/绿/蓝方块分拣”的放置坐标，不是控制棒架/堆芯坐标；**不可照抄**。

---

## 6. 验收与自检（每台车/每工位）

### 6.1 环境自检

```bash
# 以 root 登录香橙派，激活环境
conda activate masterpi
cd /root/thuei-1/sdk-python

# 1) 系统与依赖
uname -m && python -V
python - <<'PY'
import cv2, numpy, pandas, yaml, matplotlib, smbus2, PIL, werkzeug
import OPi.GPIO as GPIO
from jsonrpc import JSONRPCResponseManager
print("cv2", cv2.__version__, "numpy", numpy.__version__)
assert numpy.__version__.startswith("1."), "numpy 必须 <2"
print("imports ok")
PY

# 2) I2C：应看到 0x7a 和 0x77
i2cdetect -y -r 7

# 3) 相机：应输出 True 和 640x480
v4l2-ctl --list-devices
python - <<'PY'
import cv2
cap = cv2.VideoCapture(0)
ok, frame = cap.read()
print(ok, None if frame is None else frame.shape)
cap.release()
PY

# 4) 板级模块（Board 导入会启用 GPIO 映射，必须 root）
python - <<'PY'
import HiwonderSDK.Board as Board
print("battery_mV", Board.getBattery())
from HiwonderSDK.Sonar import Sonar
s = Sonar()
print("sonar_mm", s.getDistance())
PY

# 5) 端口与 RPC（MasterPi 运行时）
ss -lntp | grep -E ':(22|5901|8080|9030)\b' || true
curl -s -X POST http://127.0.0.1:9030 -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"echo","params":["ok"],"id":1}'
```

### 6.2 功能验收表

| 编号 | 验收项 | 操作 | 通过标准 |
|---|---|---|---|
| T1 | 启动 | 上电，等登录提示符 | 60 s 内可 SSH；无报错 |
| T2 | 视频流 | 运行 `python3 MasterPi.py`，浏览器打开 `http://<IP>:8080/?action=stream` | 看到 640×480 实时画面，浏览器不卡死 |
| T3 | RPC + 心跳 | 运行预制 `tools/rpc_task.py`，启动 7 号任务 >30 s | 不自动卸载；Ctrl+C 后电机停 |
| T4 | 相机 | `tools/camera_probe.py` 保存一帧 | 能看清红线；场地灯下不过曝 |
| T5 | 超声波 | 手在探头前移动 | 距离随距离变化，噪声在可接受范围 |
| T6 | 电机 | `tools/demo_all.py`（垫起车轮） | 四轮动作方向符合编号；Ctrl+C 立即停 |
| T7 | 机械臂/夹爪 | `arm_actions.py` 空跑 home + 夹爪开合 | 不碰道具；无解坐标返回错误而非硬动 |
| T8 | 急停 | 用 7 号骨架任务运行时，从第二条 SSH 执行 `emergency_stop.py` | 任务进入 STOP 且四轮持续为 0（不是短暂停顿）；可重复执行；另测一次物理断电开关 |
| T9 | 巡线 | 现场红胶带前运行巡线演示 | 不脱线通过 S 弯；改一个参数有记录 |
| T10 | 避障 | 热点区前运行避障 | 不碰倒道具；演示后能重寻线（学生完成整合） |
| T11 | 抓放 | 固定停车位 + `arm_actions` 空跑/放道具 | 空跑无碰撞；实抓成功率记录 |
| T12 | 日志 | 运行任务 | CSV 有状态、距离、线中心、动作结果；可打开复盘 |
| T13 | 学生包边界 | 搜索学生镜像/目录 | 不含 `teacher_solution`、参考坐标、完整答案 |
| T14 | 断网恢复 | 抽一台车用金色镜像恢复 + 断网装 wheelhouse | 自检全过；不依赖 GitHub |

### 6.3 验收放行规则

- 任何一台车 T1～T8、T12、T13 未通过：**不进入学生活动**。
- 教师参考解至少完整档 1 次成功；若开拓展，连续 3 次判读正确并走对支路。
- 场地灯光下重新校准 `lab_config.yaml` 并拍照留档；不要把实验室阈值直接带到场地。
- 所有参数/坐标/画面备份到教师盘；学生只拿到初始参数和空白记录卡。

---

## 7. 与 AI 交流的提示词模板

### 7.1 课堂规则（与课程 A0 一致）

| 信号 | 可以做 | 不要做 |
|---|---|---|
| 绿灯 | 解释报错、解释概念、给 3 个排查方向 | 不上传隐私、不跳过实车验证 |
| 黄灯 | 要最小示例/伪代码，自己改写并验证 | 直接复制粘贴；让 AI 代写整段任务 |
| 红灯 | — | 要完整程序/完整方案；上传个人信息；跳过现场验证 |

### 7.2 学生“提问五件套”模板（打印到工位）

```text
我在做：<工位/模块，例如 巡线工位：VisualPatrol 的红色阈值>
现象/报错（预期 → 实际，贴最后 10 行）：
...
我已检查：
1. 电源/急停/接线：...
2. 运行环境与命令：...
3. 相关输出/数值：...
我改过（一次只改一处，原值 → 新值）：
...
我猜可能是：
...
请你：
1) 先判断属于“看不到 / 算不对 / 动不了”哪一类；
2) 给出最多 3 个验证步骤，每一步写清命令/操作和预期结果；
3) 不要直接给完整程序或完整方案；
4) 信息不足时，只问我最多 3 个问题。
```

### 7.3 学生用：概念解释

```text
你是高中生具身智能课程的助教。请用高一学生能懂的话解释【概念：例如 LAB 颜色空间 / ROI / PID / 逆运动学 / 状态机 / 超声波滤波】。
要求：
1) 用“输入—处理—输出”或生活类比说明；
2) 只给与小车相关的要点，不推导本科公式；
3) 给一个不超过 5 行的伪代码或图示；
4) 最后问我一个检查理解的小问题。
不要给完整巡线/抓放程序。
```

### 7.4 学生用：要最小示例（黄灯）

```text
我在学【函数/写法】，当前代码片段是：
<贴 10~30 行本人代码>
我希望你给一个最小可验证示例，只演示【单一知识点，例如 if 判断 / for 循环 / 读取一帧并转 LAB / 调用一次 setPWMServoPulse】。
要求：不超过 15 行；逐行用中文注释；告诉我预期输出；不要把它接到完整任务里。
```

### 7.5 学生用：报错诊断（带一个错误例子）

```text
我在修一个具身智能小车演示。报错如下：
Traceback (most recent call last):
  ...
AttributeError: module 'HiwonderSDK.Board' has no attribute 'RGB'
我的环境：Orange Pi AI Pro，conda 环境 masterpi，Python 3.9，numpy 1.26，opencv 4.8。
我已经确认：电源和接线正常；刚运行的是 Functions/ColorDetect.py；只改过参数，没有改过库。
我猜可能是：扩展板 RGB 相关代码被移除了，但玩法还在调用。
请给出：问题归类、证据、下一步只验证一件事的命令/操作和预期；不要直接重写整个文件。
```

### 7.6 学生用：看截图调 ROI/阈值（不得含人脸）

```text
这是一张 640×480 的巡线原始截图（ROI 在画面下部）。我要把红色引导线抠出来。
目前现象：<全黑 / 断裂 / 把反光当地板 / 把红色道具当线>。
我已经检查：<光源/胶带/ROI 范围/当前 LAB 上下限>。
请只给 2~3 个“改一个值再验证”的建议，说明每个值往哪个方向改、预期掩膜变化、如何判断是否过拟合；不要给完整程序。
```

### 7.7 学生用：让 AI 检查自己的思路（不给答案）

```text
下面是我为“巡线→避障→重新寻线→停车抓放→返回”画的状态机和分工（只贴我的方案）：
...
请不要替我写代码，也不要给最终方案。只指出：
1) 最可能漏掉的 2 个状态/交接条件；
2) 哪个条件会在实车上造成危险或死循环；
3) 我下一步应先在纸上验证什么。
```

### 7.8 教师用：课堂助教系统提示词

```text
你是“高中生具身智能实践活动”的课堂助教。学生使用 THUEI 麦轮视觉小车（Orange Pi AI Pro + USB 摄像头 + I2C 超声波 + 四自由度机械臂），任务限于：视觉巡线、超声波避障并重寻线、抓绿色控制棒插入堆芯、返回停车；状态灯为拓展。
严格遵守：
1) 只做 debug 和答疑；完整任务代码和完整方案留给学生；
2) 先判断问题类别：看不到（相机/阈值/ROI）→ 算不对（坐标/比例/停车位）→ 动不了（接线/驱动/无解）；
3) 每次只给 1 个可验证步骤，写清操作、预期输出、失败时下一步查什么；
4) 不给调好的整组参数；参数必须由学生在现场一次改一个并记录；
5) 涉及机械臂/电机，先提醒断电改线、垫起车轮、确认急停由同伴负责；
6) 缺信息时最多问 3 个问题。
输出格式：
【归类】...
【依据】...
【下一步验证】...
【预期】...
【若不符合】...
```

### 7.9 教师用：生成分层提示 / 不直接给答案

```text
请为以下学生问题生成三层提示，不要给完整代码：
学生问题：<贴问题与报错>
第一层：只指出现象归类和要检查的 1 个对象；
第二层：给验证命令/操作与预期结果；
第三层：给关键伪代码或不超过 5 行的最小示例。
每层都要求学生在实车上验证后才能看下一层。
```

```text
请为【状态机/避障后重寻线/抓放标定】设计 3 个由浅入深的小挑战，每个给出：
- 达标判据（可观察、可计时/计数）；
- 只改一个参数的入口；
- 常见失败现象与第一步排查；
不要提供完整实现。
```

### 7.10 教师用：生成 A0 判灯练习

```text
请生成 6 个高中生具身智能课堂场景，用于练习“AI 红黄绿”判断：
- 2 个绿灯（解释报错/概念）；
- 2 个黄灯（要最小示例、自己改写验证）；
- 2 个红灯（让 AI 写完整巡线+抓放程序、上传个人信息/跳过实车验证）。
每个场景给出：学生原话、正确灯色、理由、替代说法（绿灯/黄灯可做的版本）。
```

> 任何 AI 输出都必须由学生自己改写、在垫起车轮或安全区域验证后再上车；AI 不直接连接小车，也不替学生做最终判断。

---

## 8. 活动前排期（建议）

| 时间 | 工作 | 负责人 | 完成标志 |
|---|---|---|---|
| D-14 | 确认车辆/镜像/人数/场地网络；选定一台样车 | 课程负责人 + 技术助教 | 基线表确认 |
| D-12 | 在样车上建 `masterpi`、修 C1～C6、做自检/急停/启动脚本 | 技术助教 | T1～T8 通过 |
| D-10 | 完成状态机骨架、配置、标定工具、日志、无硬件测试 | 技术助教 | `pytest` 通过；学生包/教师包分离 |
| D-8 | 制作金色镜像并复制到每台车；登记车位/IP/序列号 | 技术助教 | 每台车 T1～T8 通过 |
| D-7 | 学生机装工具；准备离线 U 盘；AI 入口测试；打印工位卡 | 助教 | 断网可用；AI 可登录 |
| D-4 | 在真实场地布场：灯光、红线、道具；校 LAB 阈值和抓放坐标 | 主讲 + 助教 | 参考解完整档通过 |
| D-2 | 全流程彩排一次，记录 Top 5 故障；修订教师手册 | 全体 | 彩排记录、故障表 |
| D-1 | 冻结镜像/代码/配置；充电；贴 IP 标签；不再升级系统 | 技术助教 | 冻结清单签字 |
| 活动日早 | 逐台开机自检、重置参数、检查急停 | 助教 | T1～T8 通过后放行 |

---

## 9. 不在本次范围 / 仍需现场确认

| 项 | 结论 |
|---|---|
| 官方 APP/上位机前端 | 仓库里没有；需确认培训方是否另有安装包。没有时用“浏览器 8080 + 预制 RPC 客户端”替代 |
| 燃料组件转运 | 培训不排课时；不预制冷链代码，教师参考解可保留为比赛扩展 |
| ArUco/二维码 | 仓库旧培训文档有，但本次主题不使用；不需装 `opencv-contrib-python` |
| NPU/CANN/Ascend 推理 | 本次只用 OpenCV 传统视觉；不需要安装、训练或升级 |
| 机械臂抓放坐标 | 必须现场尺量 + 空跑标定；任何文档里的坐标都只作占位，最终值以实车标定为准 |
| 场地 LAB 阈值 | 必须现场根据灯光/胶带/道具重新标定；预制只提供工具、流程和初始值 |
| 官方镜像版本/车辆数量 | 文档未给；按实机 `uname -a`、`pip freeze` 锁定后复制 |
| 学生个人电脑 | 本次建议不装本地 Python/Anaconda；只需 SSH/浏览器/VS Code Remote-SSH 和 AI 网页 |

---

## 10. 参考资料

- [thuasta/thuei-2 仓库](https://github.com/thuasta/thuei-2)（含 `thuei-1/sdk-python` 与培训文档）
- [thuei-1 README](https://github.com/thuasta/thuei-2/blob/main/thuei-1/README.md)（路径、RGB、OpenCV 说明）
- [THUASTA 蜂鸣器报错及解决方案](https://thuasta.org/contests/THUDAEI1/buzzer/)（OPi.GPIO 31 引脚映射、`_BOARD` 用法）
- 工作区三份课程文档：《培训课程方案 v0.1.pdf》《项目实践方案 v0.1.pdf》《项目实践主题_守望核心 v0.1.pdf》
