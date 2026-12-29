# 板型与排错

系统盘或目标身份不明确时终止。ERR_CONFIRM_TOKEN_REQUIRED 表示需要展示摘要并再次询问。令牌 90 秒有效且一次性。下载失败检查 Range、直接 HTTPS 链接和缓存摘要，不得复用另一目标的授权。

|板型|板载检测模型与检查项|
|---|---|
|X3|pyeasy_dnn，YOLOv5s v6，640×640 NV12，检查 .bin|
|X5|hbm_runtime，YOLO11n detect，640×640 NV12，检查 pydev_demo|
|S100 / S100P|hbm_runtime，匹配平台的 .hbm，检查 /opt/hobot/model|
|S600|YOLO11n detect 640×640 NV12，按核采集 BPU ratio，缺采记为未知|

型号来自设备树，核实系统版本和目标架构后再选择镜像。串口默认 115200，SSH 默认 22。
