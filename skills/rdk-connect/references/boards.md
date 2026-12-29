# 板型与排错

先看驱动，再检查 SSH 端口、主机指纹、认证及设备树。ERR_SSH_AUTH_FAILED 时切勿盲目重试。串口只读采样可用 capture_ms 3000、timeout_ms 8000。

|板型|板载检测模型与检查项|
|---|---|
|X3|pyeasy_dnn，YOLOv5s v6，640×640 NV12，检查 .bin|
|X5|hbm_runtime，YOLO11n detect，640×640 NV12，检查 pydev_demo|
|S100 / S100P|hbm_runtime，匹配平台的 .hbm，检查 /opt/hobot/model|
|S600|YOLO11n detect 640×640 NV12，按核采集 BPU ratio，缺采记为未知|

型号来自设备树，核实系统版本和目标架构后再选择镜像。串口默认 115200，SSH 默认 22。
