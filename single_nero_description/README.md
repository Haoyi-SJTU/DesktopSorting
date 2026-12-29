# NERO 单臂模型

本目录包含七自由度 NERO 机械臂、双指夹爪和腕部 RealSense D435，可整体复制到其他位置。基座底面中心固定在世界原点，七个关节角均为零时，机械臂沿世界 +Z 方向伸直。夹爪闭合时，指尖高度为 891.31 mm。

| 用途 | 模型文件 | 使用方式 |
| --- | --- | --- |
| 本地 URDF 导入 | [single_nero_isaac.urdf](urdf/single_nero_isaac.urdf) | 保持 `urdf/` 和 `meshes/` 两个目录相邻 |
| Isaac Sim / OpenUSD | [single_nero_isaac.usd](urdf/single_nero_isaac.usd) | 已内嵌网格和材质，可单独复制 |
| ROS 2 / RViz2 | [single_nero.urdf](urdf/single_nero.urdf) | 使用 `package://single_nero/` 引用包内网格 |

![NERO 单臂零位正视图和侧视图](单臂.png)

两指对称开合时，设置 `gripper_joint1 = d` 和 `gripper_joint2 = -d`，其中 `0 ≤ d ≤ 0.05`，单位为米。D435 包含机身、支架和安装坐标系，未配置图像传感器仿真。相机惯性参数沿用原模型的估计值。

## 在 ROS 2 中查看

将整个 `single_nero` 目录放入 ROS 2 工作空间的 `src/`，加载 ROS 2 环境并安装依赖后，在工作空间根目录运行以下命令。

```bash
colcon build --packages-select single_nero
source install/setup.bash
ros2 launch single_nero display.launch.py
```
