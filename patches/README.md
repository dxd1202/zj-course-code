# patches/（T1 · 专人 A）

存放针对上游仓库 `thuasta/thuei-2` 的必修补丁（`C1–C13`）。

- 补丁逐项勾选进度见 [PATCH_LOG.md](PATCH_LOG.md)
- **推荐落地方式**：把修改后的上游文件按原相对路径放进 `patches/files/`（如 `patches/files/HiwonderSDK/Board.py`），配合 `scripts/` 一键备份 `.bak` 后覆盖到车上 `/root/thuei-1/sdk-python/`，确保任何人上样车都能 100% 复现、不漏项。
