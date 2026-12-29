# 板型与排错

无相机许可时指定 offline。preview_port 默认为 8080。ERR_BPU_UNAVAILABLE 时按步骤核对 Python、NumPy、OpenCV、设备节点、模型和官方样图。分别记录 latency_ms、fps 和原始 bpu_samples。

|板型|板载检测模型与检查项|
|---|---|
|X3|pyeasy_dnn，YOLOv5s v6，640×640 NV12，检查 .bin|
|X5|hbm_runtime，YOLO11n detect，640×640 NV12，检查 pydev_demo|
|S100 / S100P|hbm_runtime，匹配平台的 .hbm，检查 /opt/hobot/model|
|S600|YOLO11n detect 640×640 NV12，按核采集 BPU ratio，缺采记为未知|

型号来自设备树，核实系统版本和目标架构后再选择镜像。串口默认 115200，SSH 默认 22。
