# ROS2 调试技巧

## 环境检查
```bash
# 检查 ROS2 环境
ros2 doctor
ros2 doctor --report

# 检查版本
echo $ROS_DISTRO
ros2 --version
```

## 节点调试
```bash
# 列出所有节点
ros2 node list

# 查看节点详细信息
ros2 node info /node_name

# 查看节点参数
ros2 param list /node_name
```

## 话题调试
```bash
# 列出所有话题
ros2 topic list

# 查看话题类型
ros2 topic type /topic_name

# 实时查看消息
ros2 topic echo /topic_name

# 查看发布频率
ros2 topic hz /topic_name

# 查看带宽使用
ros2 topic bw /topic_name
```

## 服务调试
```bash
# 列出所有服务
ros2 service list

# 查看服务类型
ros2 service type /service_name

# 手动调用服务
ros2 service call /service_name type args
```

## 动作调试
```bash
# 列出所有动作
ros2 action list

# 查看动作类型
ros2 action type /action_name

# 发送动作目标
ros2 action send_goal /action_name type goal
```

## 日志调试
```bash
# 查看日志目录
ls ~/.ros/log/

# 实时查看日志
tail -f ~/.ros/log/latest/ros2.log

# 在代码中记录日志
self.get_logger().info('消息')
self.get_logger().warn('警告')
self.get_logger().error('错误')
```

## 性能分析
```bash
# 使用 ros2 trace
ros2 trace

# 查看 CPU 和内存使用
top -p $(pgrep -f ros2)
```

## 常用工具
- **rqt** - 图形化调试工具
- **rviz2** - 3D 可视化工具
- **ros2 doctor** - 环境检查
- **ros2 topic echo** - 消息查看

## 相关概念
- [[ROS2 常见错误]] - 常见错误解决
- [[ROS2 常用命令]] - 调试命令
- [[ROS2 CLI 工具]] - CLI 工具详解
