# sdk-python/tests/（技术 3 · T2b）

- `fake_hw.py` + `test_state_machine.py`（A13）— 无硬件模拟测试，使用虚拟相机/超声波/扩展板在普通电脑上跑 `pytest`，验证状态切换、超时保护、急停生效与日志输出。
