# ROS2 CLI 工具

## ros2cli 框架
ROS2 提供了统一的命令行工具框架，所有命令都以 `ros2` 开头。

## 调试工具
### ros2doctor
检查 ROS2 环境是否正常：
```bash
ros2 doctor
ros2 doctor --report
```

### ros2trace
跟踪 ROS2 通信：
```bash
ros2 trace
```

## 监控工具
### ros2node
节点管理：
```bash
ros2 node list
ros2 node info /node_name
```

### ros2topic
话题监控：
```bash
ros2 topic list
ros2 topic echo /topic_name
ros2 topic hz /topic_name
ros2 topic bw /topic_name
```

### ros2service
服务管理：
```bash
ros2 service list
ros2 service type /service_name
ros2 service call /service_name type args
```

### ros2action
动作管理：
```bash
ros2 action list
ros2 action type /action_name
ros2 action send_goal /action_name type goal
```

## 参数工具
### ros2param
参数管理：
```bash
ros2 param list
ros2 param get /node_name param_name
ros2 param set /node_name param_name value
ros2 param dump /node_name
ros2 param load /node_name params.yaml
```

## 包管理工具
### ros2pkg
包管理：
```bash
ros2 pkg list
ros2 pkg executables package_name
ros2 pkg create --build-type ament_cmake my_package
```

## 相关概念
- [[ROS2 常用命令]] - 更多常用命令
- [[colcon 构建系统]] - 构建工具
- [[ROS2 调试技巧]] - 调试方法
