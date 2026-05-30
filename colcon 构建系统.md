# colcon 构建系统

colcon 是 ROS2 的官方构建工具，用于编译和管理工作空间。

## 基本命令
```bash
# 构建所有包
colcon build

# 推荐：Python 节点用 symlink-install，改代码后不用重新编译
colcon build --symlink-install

# 构建指定包
colcon build --packages-select my_package

# 构建并行数
colcon build --parallel-workers 4

# 构建后 source 环境
colcon build && source install/setup.bash
```

## 构建选项
```bash
# 仅构建 CMake 包
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release

# 清理构建
colcon build --cmake-clean-cache

# 详细输出
colcon build --event-handlers console_direct+
```

## 测试
```bash
# 运行所有测试
colcon test

# 运行指定包测试
colcon test --packages-select my_package

# 查看测试结果
colcon test-result --all
```

## 工作空间结构
```
workspace/
├── src/          # 源代码
├── build/        # 构建文件
├── install/      # 安装文件
└── log/          # 日志文件
```

## 环境配置
```bash
# Source 工作空间
source install/setup.bash

# 检查环境
echo $AMENT_PREFIX_PATH
echo $COLCON_PREFIX_PATH
```

## 修改 msg/srv/action 后的清理

修改接口文件后，typesupport 缓存不会自动更新，需要手动清理：
```bash
rm -rf build install log
colcon build
```

## 常见问题
1. **构建失败** - 检查依赖是否安装
2. **找不到包** - 确认 source 了 install/setup.bash
3. **缓存问题** - 使用 --cmake-clean-cache 清理
4. **target already exists** - rosidl_generate_interfaces() 被重复调用，合并为一次

## setup.py 中的 data_files

`data_files` 告诉 ROS2 哪些文件需要安装到 share 目录：

```python
data_files=[
    ('share/ament_index/resource_index/packages',
        ['resource/' + package_name]),
    ('share/' + package_name, ['package.xml']),
    ('share/' + package_name + '/launch',
        glob.glob('launch/*.launch.py')),      # ← launch 文件
    ('share/' + package_name + '/config',
        glob.glob('config/*.yaml')),           # ← 配置文件
],
```

**关键点**：`glob.glob()` 是在 `colcon build` 时执行的，如果文件名和 glob 模式不匹配，文件不会被安装。

**验证文件是否安装**：
```bash
find install/xxx/share/xxx -name "*.launch.py"
find install/xxx/share/xxx -name "*.yaml"
```

## 相关概念
- [[创建 ROS2 包]] - 创建新包
- [[ROS2 工作空间]] - 工作空间组织
- [[ROS2 常用命令]] - 相关命令
