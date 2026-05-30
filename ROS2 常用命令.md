# ROS2 常用命令

## 每次使用流程

> [!tip] 三步走：先 build，再 source，最后 run

### 完整流程（新终端打开后）
```bash
# 1. 加载系统 ROS2 环境
source /opt/ros/humble/setup.bash

# 2. 进入工作空间，编译
cd ~/ros2_ws
colcon build

# 3. 加载你的包的环境
source install/setup.bash

# 4. 运行节点
ros2 run 包名 节点名
```

### 快捷方式（一行搞定）
```bash
cd ~/ros2_ws && colcon build && source install/setup.bash
```

### 注意事项
- `source install/setup.bash` 只需要在**当前终端**执行一次
- **先编译，再设环境变量**，因为 `install/setup.bash` 是编译时生成的
- **新增节点/包后要重新 source**，不然找不到新节点
- 改了代码重新编译，如果没有新增节点，不用重新 source
- 关闭终端后需要重新执行上述步骤
- `ros2 run` 不限目录，source 之后哪里都能跑

---

## 节点管理
```bash
# 查看运行中的节点
ros2 node list

# 查看节点信息
ros2 node info /node_name

# 重映射节点名称
ros2 run my_package my_node --ros-args -r __node:=new_name
```

## 话题操作
```bash
# 查看所有话题
ros2 topic list

# 查看话题类型
ros2 topic type /topic_name

# 发布消息
ros2 topic pub /topic_name std_msgs/msg/String "data: 'Hello'"

# 订阅话题
ros2 topic echo /topic_name

# 查看话题频率
ros2 topic hz /topic_name
```

## 服务操作
```bash
# 查看所有服务
ros2 service list

# 查看服务类型
ros2 service type /service_name

# 调用服务
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 3, b: 5}"
```

## 动作操作
```bash
# 查看所有动作
ros2 action list

# 查看动作类型
ros2 action type /action_name

# 发送动作目标
ros2 action send_goal /fibonacci example_interfaces/action/Fibonacci "{order: 10}"
```

## 参数管理
```bash
# 查看参数列表
ros2 param list

# 获取参数值
ros2 param get /node_name param_name

# 设置参数值
ros2 param set /node_name param_name value

# 导出参数文件
ros2 param dump /node_name
```

## 包管理
```bash
# 查看已安装的包
ros2 pkg list

# 查看包的可执行文件
ros2 pkg executables package_name

# 创建新包
ros2 pkg create --build-type ament_cmake my_package
```

## 相关概念
- [[ROS2 CLI 工具]] - 更多调试工具
- [[colcon 构建系统]] - 构建相关命令
- [[ROS2 Launch 文件]] - 启动文件相关命令
