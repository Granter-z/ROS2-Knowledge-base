# ROS2 常见错误

## 编译错误

### build/install/log 跑到 src/ 里面了
```
colcon build 之后发现 build/、install/、log/ 出现在了 src/ 目录下
```
**原因**：在 `~/ros2_ws/src/` 里执行了 `colcon build`，正确应该在 `~/ros2_ws/` 里执行。

**正确结构：**
```
ros2_ws/
├── src/           ← 源代码放这里
├── build/         ← 编译产物（自动生成）
├── install/       ← 安装结果（自动生成）
└── log/           ← 编译日志（自动生成）
```

**错误结构：**
```
ros2_ws/
└── src/
    ├── build/      ← ❌ 错了！
    ├── install/    ← ❌ 错了！
    └── log/        ← ❌ 错了！
```

**修复方法：**
```bash
cd ~/ros2_ws
rm -rf src/build src/install src/log
colcon build
```

**记住**：`colcon build` 永远在 `~/ros2_ws/` 下执行，不在 `src/` 里！

---

### 找不到包
```
CMake Error: Could not find a package configuration file provided by "xxx"
```
**解决**：安装缺失的包
```bash
sudo apt install ros-humble-xxx
```

### 找不到头文件
```
fatal error: xxx.h: No such file or directory
```
**解决**：检查 CMakeLists.txt 中的依赖
```cmake
find_package(xxx REQUIRED)
ament_target_dependencies(my_node xxx)
```

## 运行时错误

### 忘记在 package.xml 声明依赖
```
import 了新的 ROS2 包，但没有在 package.xml 里声明
```
**解决**：在 `package.xml` 里添加 `<depend>` 标签
```xml
<depend>rclpy</depend>
<depend>std_msgs</depend>
<depend>example_interfaces</depend>
```

**简单记**：
```python
# 代码里 import 了什么，package.xml 就要声明什么
from std_msgs.msg import String       # → <depend>std_msgs</depend>
from example_interfaces.srv import AddTwoInts  # → <depend>example_interfaces</depend>
```

**注意**：虽然 ROS2 编译时不会报错，但发布给别人用时可能导致依赖缺失。

---

### 节点名称冲突
```
RuntimeError: Failed to create node: node already exists
```
**解决**：使用不同的节点名称或命名空间

### 话题不匹配
```
Could not understand message type
```
**解决**：检查消息类型是否一致

### 服务未找到
```
Service not available
```
**解决**：确认服务已启动，检查服务名称

### NameError: name 'xxx' is not defined
```
NameError: name 'String' is not defined
```
**解决**：缺少导入，加上对应的 import
```python
# 使用 String 时报错
from std_msgs.msg import String

# 使用其他消息类型同理
from std_msgs.msg import Int32, Float64, Bool
```

### No executable found
```
No executable found
```
**解决**：setup.py 里没有注册这个节点，检查 `console_scripts`
```python
entry_points={
    'console_scripts': [
        'topic_node1 = topic_pkg.topic_node1:main',
        'topic_node2 = topic_pkg.topic_node2:main',  # 别忘了注册
    ],
},
```
**注意**：每次加了新节点，都要在 setup.py 里注册，然后重新 `colcon build`。

## 环境问题

### Source 问题
```bash
# 检查环境
echo $ROS_DISTRO
echo $AMENT_PREFIX_PATH

# 重新 source
source /opt/ros/humble/setup.bash
source install/setup.bash
```

### 包路径问题
```bash
# 查看包位置
ros2 pkg prefix my_package

# 检查包是否存在
ros2 pkg list | grep my_package
```

### target already exists
```
error: target 'xxx' already exists
```
**原因**：`rosidl_generate_interfaces()` 被重复调用了（比如 msg 和 srv 分开写两次）

**解决**：把所有接口文件放在一次调用里：
```cmake
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Student.msg"
  "srv/MyAdd.srv"
  DEPENDENCIES std_msgs
)
```

### 修改 msg/srv/action 后编译不生效
```
修改了 .msg / .srv / .action 文件，重新 colcon build 后运行还是旧的
```
**原因**：typesupport 缓存没有自动清除

**解决**：
```bash
rm -rf build install log
colcon build
```

---

### Launch 文件找不到（安装问题）
```
file 'param.launch.py' was not found in the share directory of package 'xxx'
```
**原因**：launch 文件名在 setup.py 的 glob 中匹配不到（通常是文件名拼写错误）

**排查**：
```bash
# 检查 launch 文件是否在 install 目录
find install/xxx/share/xxx -name "*.launch.py"

# 检查源码中的 launch 文件名
ls src/xxx/launch/
```

**常见拼写错误**：`param.lanunch.py`（多了一个 n）→ `param.launch.py`

---

### Launch 参数文件路径错误
```
[WARNING] [launch_ros.actions.node]: Parameter file path is not a file: config/params.yaml
```
**原因**：launch 文件中用了相对路径 `'config/params.yaml'`，ROS2 launch 会相对于当前工作目录解析，而不是包目录。

**解决**：用 `get_package_share_directory()` 拼出绝对路径
```python
import os
from ament_index_python.packages import get_package_share_directory

config_dir = os.path.join(
    get_package_share_directory('my_package'), 'config')
param_file = os.path.join(config_dir, 'params.yaml')

# 然后用 param_file 作为 parameters
```

---

### setup.py 中 data_files glob 不匹配
```
安装后 share 目录中缺少文件（launch/config 等）
```
**原因**：`data_files` 中的 glob 模式和实际文件名不匹配

**排查**：
```python
# setup.py 中
glob.glob('launch/*.launch.py')  # 匹配 *.launch.py

# 但实际文件叫
param.lanunch.py  # ❌ 匹配不到

# 必须改成
param.launch.py   # ✅
```

**建议**：写完 launch 文件后，先 `colcon build`，然后检查 install 目录确认文件已安装。

## 调试技巧
1. 使用 `ros2 doctor` 检查环境
2. 使用 `ros2 topic echo` 查看消息
3. 使用 `ros2 node info` 查看节点连接
4. 查看日志文件 `~/.ros/log/`

## 相关概念
- [[ROS2 调试技巧]] - 调试方法
- [[ROS2 常用命令]] - 调试命令
- [[colcon 构建系统]] - 构建相关错误
