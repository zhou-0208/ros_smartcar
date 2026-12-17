第一节课(底盘控制+车辆转向):
1.初始化：
source /opt/ros/humble/setup.bash
source ~/wheeltec_ros2/install/setup.bash
2.终端1：启动机器人底盘
ros2 launch turn_on_wheeltec_robot turn_on_wheeltec_robot.launch.py
#如果串口打不开，先看设备：ls /dev/wheeltec_controller
#没有的话跑一次udev脚本：sudo bash ~/wheeltec_ros2/src/turn_on_wheeltec_robot/wheeltec_udev.sh
3.终端2：启动键盘控制
ros2 run wheeltec_robot_keyboard wheeltec_keyboard
4.终端3（可选）：验证话题和节点
source /opt/ros/humble/setup.bash
source ~/wheeltec_ros2/install/setup.bash
ros2 topic echo /cmd_vel
#按j/l时能看到angular.z正负变化、按k归零
#看wheeltec_keyboard->/cmd_vel->底盘节点是否连上
rqt_graph
