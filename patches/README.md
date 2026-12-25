# patches/

存放针对上游仓库 `thuasta/thuei-2` 的必修补丁（`C1–C13`）及应用脚本，包括但不限于：

- `Board.py` 补回 `PixelColor`
- 各玩法屏蔽 `Board.RGB`
- `MasterPi.py` 加载图改相对路径并加 `try/finally` 退出四轮清零
- `np.int0` 改 `.astype(int)`
- `Camera.py` 默认索引改为 `0`
- `Running.py` 注册 7 号任务 `ReactorChallenge`
