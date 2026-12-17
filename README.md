# 第一节课：底盘控制与车辆转向

> 注意：每新开一个终端，都要先执行下面两句 source。

## 1. 终端1：启动机器人底盘
```bash
source /opt/ros/humble/setup.bash
source ~/wheeltec_ros2/install/setup.bash
ros2 launch turn_on_wheeltec_robot turn_on_wheeltec_robot.launch.py
```

如果串口打不开，先看设备：
```bash
ls /dev/wheeltec_controller
```
没有的话跑一次 udev 脚本：
```bash
sudo bash ~/wheeltec_ros2/src/turn_on_wheeltec_robot/wheeltec_udev.sh
```

## 2. 终端2：启动键盘控制
```bash
source /opt/ros/humble/setup.bash
source ~/wheeltec_ros2/install/setup.bash
ros2 run wheeltec_robot_keyboard wheeltec_keyboard
```

## 3. 终端3（可选）：验证话题和节点
```bash
source /opt/ros/humble/setup.bash
source ~/wheeltec_ros2/install/setup.bash
ros2 topic echo /cmd_vel
```
- 按 `j` / `l` 能看到 `angular.z` 正负变化，按 `k` 归零。
- 查看连接关系：
```bash
rqt_graph
```
