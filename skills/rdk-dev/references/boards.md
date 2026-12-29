# 板型与排错

使用 timeout_s 60 起步。检查 exit_code、stdout 和 stderr。端口冲突可开启 auto_fallback 并记录实际端口。上传前检查目的目录及权限，TROS 环境缺失时先验证 setup.bash。

|板型|板载检测模型与检查项|
|---|---|
|X3|pyeasy_dnn，YOLOv5s v6，640×640 NV12，检查 .bin|
|X5|hbm_runtime，YOLO11n detect，640×640 NV12，检查 pydev_demo|
|S100 / S100P|hbm_runtime，匹配平台的 .hbm，检查 /opt/hobot/model|
|S600|YOLO11n detect 640×640 NV12，按核采集 BPU ratio，缺采记为未知|

型号来自设备树，核实系统版本和目标架构后再选择镜像。串口默认 115200，SSH 默认 22。
