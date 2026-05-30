# 创建 ROS2 包

## C++ 包（ament_cmake）
```bash
# 创建包
ros2 pkg create --build-type ament_cmake --node-name my_node my_package

# 包结构
my_package/
├── CMakeLists.txt
├── package.xml
├── include/
│   └── my_package/
├── src/
│   └── my_node.cpp
└── launch/
```

## Python 包（ament_python）
```bash
# 创建包
ros2 pkg create --build-type ament_python --node-name my_node my_package

# 包结构
my_package/
├── package.xml
├── setup.py
├── setup.cfg
├── resource/
│   └── my_package
├── my_package/
│   ├── __init__.py
│   └── my_node.py
└── test/
```

## package.xml 配置
```xml
<?xml version="1.0"?>
<package format="3">
  <name>my_package</name>
  <version>0.0.1</version>
  <description>My ROS2 package</description>
  <maintainer email="user@example.com">User</maintainer>
  <license>Apache License 2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>
  
  <depend>rclcpp</depend>
  <depend>std_msgs</depend>
  
  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

## CMakeLists.txt 配置
```cmake
cmake_minimum_required(VERSION 3.8)
project(my_package)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(my_node src/my_node.cpp)
ament_target_dependencies(my_node rclcpp std_msgs)

install(TARGETS
  my_node
  DESTINATION lib/${PROJECT_NAME})
```

## 创建自定义接口包

当你需要自定义消息类型时，需要两个包配合：

### 步骤
```
1. 创建接口包（ament_cmake）→ 定义 .msg 文件
2. 创建功能包（ament_python）→ 写 Python 代码
3. 编译接口包
4. 编译功能包
5. 运行
```

### 接口包（定义 .msg）
```bash
ros2 pkg create --build-type ament_cmake my_interfaces
```

> [!warning] 必须用 ament_cmake
> ROS2 规定：定义接口的包必须用 `ament_cmake`，不能用 `ament_python`

**包结构：**
```
my_interfaces/
├── CMakeLists.txt
├── package.xml
├── msg/
│   └── Student.msg    ← 自定义消息文件
└── ...
```

### 功能包（写 Python 代码）
```bash
ros2 pkg create --build-type ament_python topic_custom_demo
```

**包结构：**
```
topic_custom_demo/
├── topic_custom_demo/
│   ├── publisher.py
│   └── subscriber.py
├── setup.py
└── package.xml
```

### --node-name 说明
```bash
# 不加：只有空包结构，自己写代码
ros2 pkg create --build-type ament_python my_package

# 加：自动生成一个节点文件
ros2 pkg create --build-type ament_python my_package --node-name my_node
```

> [!tip] 建议不加
> 自己写代码更灵活，自动生成的还得改。

### 两包分工
| 包 | 构建类型 | 写什么 |
|---|---|---|
| my_interfaces（接口包） | ament_cmake | 只写 .msg 文件，不写 Python |
| topic_custom_demo（功能包） | ament_python | 写 Python 代码（发布/订阅） |

---

## 构建和运行

### 基本流程（三步）

每次运行自己编写的 ROS2 包，都需要经过以下三步：

**1. 编译（构建）**
```bash
cd ~/ros2_ws
colcon build --packages-select my_package
```

**2. 加载环境**
```bash
source install/setup.bash
```

**3. 运行节点**
```bash
ros2 run my_package my_node
```

> [!note] 注意
> `my_package` 和 `my_node` 要替换成自己包名和节点名。

### 一行命令搞定

每次打开新终端，可以一行搞定：
```bash
cd ~/ros2_ws && colcon build --packages-select my_package && source install/setup.bash && ros2 run my_package my_node
```

### 注意事项

- **每次改了代码**，都要重新 `colcon build`
- `source install/setup.bash` 只需要在**当前终端**执行一次
- 关闭终端后需要重新执行上述步骤
- Python 节点推荐用 `colcon build --symlink-install`，改代码后不用重新编译

### 查看节点信息

运行后可以另开终端查看：
```bash
ros2 node list          # 查看所有运行中的节点
ros2 topic list         # 查看所有话题
ros2 service list       # 查看所有服务
```

### 使用 launch 文件启动

如果有 launch 文件：
```bash
ros2 launch my_package launch_file.py
```

### 常见问题

| 问题 | 解决方法 |
|------|----------|
| `Package not found` | 确认已执行 `source install/setup.bash` |
| 编译报错 | 检查代码语法，查看错误信息 |
| 节点运行后无输出 | 检查 `main()` 函数是否有 `print` 或发布逻辑 |

## 相关概念
- [[colcon 构建系统]] - 构建工具
- [[ROS2 节点]] - 节点定义
- [[ROS2 Launch 文件]] - 启动配置
- [[ROS2 常见错误]] - 常见错误排查
