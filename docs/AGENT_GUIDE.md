# 桌面分拣机械臂｜Agent 调研与实施指南

> v2.0 · 2026-12-29 · 面向负责调研、部署、调试和验收的 agent  
> **最终交付**为由真实视频重建并标定的分拣仿真环境、能在其中执行的抓取放置轨迹、由演示训练并独立评测的策略。三个结果都要交付。  
> **当前状态**为设计指导。本版审阅时项目根目录只有本指南和空的 `prompt.md`。下文的项目脚本、数据、模型、指标和目录都是实施目标或示例，尚未在本项目跑通。

## 0. 接手后先做什么

**首轮复现路线**。多视图 RGB 先对比 MapAnything Apache 与 COLMAP。具备实测深度和相机位姿时，优先建立 RGB-D 融合基线。两条路线共用 SAM 2.1 实例掩码、OpenCV 标定和 Open3D 几何处理，随后接 MuJoCo、MoveIt 2 MTC 与 robomimic。最终选择由 §1 的实测对照决定。

1. 读本节和 §1，盘点实际文件、算力、机器人和素材。把已知事实、假设、待补的观测分开记录。若仓库已有后续实现，以实际文件和最近一次可复现报告更新状态。
2. 用 §2 判断视频能支持哪些结论。先拿一个静态片段、一个可抓刚体、一个目标框和一把夹爪试通。建议用两个类别和两个料框验证错分判据，正式目标映射由实际任务清单给定。
3. 按 §3 复现上游示例。真实数据缺失时，并行做许可核对、官方示例、合成几何测试和仿真夹取测试。只暂停依赖缺失信息的步骤，一次列出需要补充的最少数据。
4. 依据 §4–§9 逐步接入真实场景。先验证坐标和单次执行，再批量生成演示，最后训练和评测。每次更换上游输入，都要按 §10 追踪受影响的产物。
5. 按 §11–§12 提交证据和下一步。**“场景可看”“尺寸可信”“规划有解”“接触抓稳”“策略能独立完成”是五个不同结论。** 逐项标记，不得互相代替。

| 工作阶段 | 对应用户步骤 | 必须产出 | 进入下一阶段的依据 |
|---|---|---|---|
| P0 数据与环境 | 准备 | 输入清单、许可清单、数据划分、环境锁、官方示例日志 | 能解释相机运动、尺度来源及缺口 |
| P1 视频重建 | ① video2world | 每帧相机、三维几何、实例与背景、可见性记录 | 多视图、深度或已知模板支持几何，实例能单独移动 |
| P2 真实监督标定 | ② sim2real calibration | 内外参、米制资产、桌面、料框、基座与物体关系、独立误差 | 在未参与拟合的实测量上通过检查 |
| P3 仿真搭建 | ② 的仿真验证 | 可重建场景、传感器、控制器、重置和判成功接口 | 同一场景能稳定重置，投影、运动学和接触一致 |
| P4 抓放规划 | ③ pick and place | 定时关节轨迹、夹爪命令、仿真回放、失败记录 | 抓取、搬运、放置、退出全过程实测通过 |
| P5 训练与评测 | 项目训练目标 | 数据集、训练配置、策略权重、独立闭环评测 | 新进程可加载策略，在留出场景完成分拣 |

**执行边界。** 默认只做离线处理、仿真与训练。可以读取已有真机日志作为监督。未经单独明确授权，不连接控制端、不向真机发指令。导出的轨迹仅标记仿真验证范围。训练默认指分拣策略训练，场景拟合和生成演示均不能替代它。

## 1. 如何选择 SOTA 开源方法

### 1.1 先筛许可和改动范围

以公开可复现的先进方法为候选，以成熟开源实现作对照。以下顺序是**优先验证顺序**。没有同条件数据前，不宣布某个组合最优。每次准备锁版时重复以下检查。

- 追溯论文或项目页 → 作者仓库 → 具体提交或发行包 → 权重版本与模型卡 → 必需依赖、数据和资产。记录许可原文链接、获取方式、再分发约束，以及能否脱离托管服务在本地复现。论文、排行榜和仓库星数不能代替实现。
- 本指南对“完全开源方法”采用严格口径。核心算法与必要软件组件须有明确开源许可，所需权重与示例资产须有明确允许相应用途、修改及分发的条款。仅研究、仅非商用、带领域限制、仅提供闭源 SDK/API 或许可未明的组件不进入执行链。用户自采视频、测量值和自有资产按使用授权管理，不默认公开。
- 操作系统、驱动、CUDA 等平台依赖单列披露，避免把开源方法宣称成全部底层软件均开源。若交付也要求全开源运行时，需额外验证 CPU 或其他开放后端能完成相同任务。不要把未经测试的替代后端写成已兼容。
- 允许添加路径与配置管理、格式转换、标注提示、坐标变换、进程编排、任务和环境封装、日志、验收测试。调用上游现成估计器、规划器和训练器。新增网络、损失函数、重建或抓取算法、求解器及物理引擎改造超出范围。若必须大改，先换候选。确需小补丁，存 `patches/` 并附原提交、差异、理由与回归结果。

### 1.2 首轮候选及分工

| 环节 | 优先验证的实现 | 对照、限制和选择证据 |
|---|---|---|
| 多视图 RGB | [MapAnything](https://github.com/facebookresearch/map-anything) 显式指定 [facebook/map-anything-apache](https://huggingface.co/facebook/map-anything-apache) | 对比 [COLMAP SfM/MVS](https://github.com/colmap/colmap)。再查 [Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3) 中许可合适的 BASE/SMALL。比较独立距离、轮廓、覆盖率和资源消耗，预测的米制深度仍需实测 |
| RGB-D 与表面 | [Open3D RGB-D TSDF](https://www.open3d.org/docs/release/tutorial/pipelines/rgbd_integration.html) 配实测深度和逐帧位姿 | 有深度优先保留传感器基线。无实测深度用多视图估计，保存置信度和未知区域。可选外观渲染单独评测 |
| 实例分割 | [SAM 2.1](https://github.com/facebookresearch/sam2#license) 以点或框提示并沿视频传播 | 需要自动定位时评估本地 [Grounding DINO Tiny](https://huggingface.co/IDEA-Research/grounding-dino-tiny) 加 SAM 2.1。对同类多件检查漏检、遮挡和 ID 交换 |
| 标定与资产定位 | [OpenCV ChArUco](https://docs.opencv.org/4.x/da/d13/tutorial_aruco_calibration.html)、[PnP 与手眼标定](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) | 已知 CAD 可用 [Open3D 全局配准与 ICP](https://www.open3d.org/docs/release/tutorial/pipelines/global_registration.html)。需要新物体 6D 位姿模型时，先按 [BOP](https://bop.felk.cvut.cz/) 的模态和任务筛选 |
| 动力学与碰撞 | [MuJoCo](https://github.com/google-deepmind/mujoco) 与 MJCF，碰撞代理用基本体或 [CoACD](https://github.com/SarahWeiii/CoACD) | 高吞吐需求再比较 [ManiSkill](https://github.com/mani-skill/ManiSkill#license)，逐个核对任务和资产。比较重置、接触稳定性、单步开销和桥接成本 |
| 抓取与运动规划 | [MoveIt 2 Task Constructor](https://github.com/moveit/moveit_task_constructor)（MTC）配 [OMPL](https://github.com/ompl/ompl)，复杂点云可测 [GPG](https://github.com/atenpas/gpg) | 并行规划比较 [cuRobo](https://github.com/NVlabs/curobo)，无 ROS 时评估 [MPlib](https://github.com/haosulab/MPlib)。固定机器人、候选、碰撞场景和时限，比完整回放成功率及耗时 |
| 模仿学习 | [robomimic](https://github.com/ARISE-Initiative/robomimic) 的 BC 或 BC-RNN 先验证数据，再评估 [Diffusion Policy](https://robomimic.github.io/docs/tutorials/training_diffusion_policy.html) | 同一传感输入、数据划分和训练预算，比较闭环完成率、推理延迟与碰撞。若更换成其他先进策略，沿用同一评测 |
| 端到端复用 | [InSpatio-R2S2R](https://github.com/inspatio/InSpatio-R2S2R)、[RialTo](https://github.com/real-to-sim-to-real/RialToPolicyLearning) | 先看能否原样复用采集、资产导出或演示接口。核对依赖和适用机器人，整套系统的许可与适配成本单独评估 |

**原方案中的受限项。** [VGGT](https://github.com/facebookresearch/vggt#license) 的原权重和商用版本条款不同，后者仍有用途限制。[原版 2DGS](https://github.com/hbb1/2d-gaussian-splatting/blob/main/LICENSE.md)、[FoundationPose](https://github.com/NVlabs/FoundationPose/blob/main/LICENSE) 和 [GraspNet baseline](https://github.com/graspnet/graspnet-baseline/blob/main/LICENSE) 均有非商用或研究限制。[Isaac Sim](https://github.com/isaac-sim/IsaacSim#license) 要分别核对仓库、Kit 和资产条款。以上内容保留为资料，不作为本项目默认安装、评测或故障回退。禁止把某个仓库的代码许可套给同名的全部权重。

### 1.3 调研到定版

1. 按当前日期检索近一年论文和作者发布，沿引用回溯强基线。保存检索日期、关键词、候选版本、开放组件、可用输入、已知失败案例和上游 issue。检索词可用 `feed-forward metric 3D reconstruction`、`real-to-sim manipulation`、`6-DoF grasp generation`、`collision-aware motion generation` 和 `visuomotor imitation learning`。
2. 对影响成败且有多个可行方案的环节，至少实测一个成熟基线和一个先进候选。只剩一个合规实现时写清淘汰依据和证据缺口。先用公开样例，再用同一批项目验证片段。每次只换一个组件。
3. 锁定输入帧、分辨率、标定监督、人工提示预算、物体集合、随机种子和硬件。区分 RGB 与 RGB-D、已知与未知 CAD、自动与手工分割、真值状态与视觉输入。记录预热、端到端耗时中位数和 P95、峰值显存、失败数与人工耗时。
4. 先淘汰不满足许可、输入、改动范围、任务精度或资源上限的方案。对其余方案优先比较留出验证场景的完整分拣表现，再考虑延迟、稳定性与维护成本。保留失败样本和基线命令。选择完成后才解封测试集，不根据测试结果调参。

将结论写入 `logs/decisions.md`，示例如下。未运行的数字留空。

```text
日期 / 阶段 / 任务与模态 / 算力和时间预算
论文与官方仓库 / tag + commit / 权重 revision + 摘要 / 代码、权重、数据、依赖许可链接
基线和候选 / 同条件说明 / 验证集 ID / 指标文件 / 失败样本 ID
选择或淘汰理由 / 适配内容和行数 / 已知局限 / 回退版本 / 触发复评的条件
```

## 2. P0｜判断现有数据能做什么

### 2.1 先分辨相机怎么动

第一视角可能来自腕部、头戴或手持设备。第三视角可能来自固定机位，也可能是手持环拍。**相机的安装关系决定外参求法，平移视差和深度决定几何能否恢复。** 同一项目可使用不同的扫描相机和工作相机，分别标定并通过共同基准对齐。

| 已有输入 | 可执行路线 | 缺失时的处理 |
|---|---|---|
| 有平移视差的单目视频，物体静止 | 多视图重建，借助板、已知基线或实测距离定尺度 | 没有度量监督时保留重建单位，不能报告毫米误差 |
| 腕部 RGB 或 RGB-D，相机刚性安装 | 对齐时间戳，使用机器人正运动学和手眼变换获得逐帧相机位姿 | 无关节或法兰日志时先作自由移动相机处理，不能声称已完成手眼标定 |
| 固定单目、相机只旋转或基线极小 | 已知 K、锚点及 CAD 或尺寸时做受约束摆放，桌面单应性只定位桌面上的点 | 重复帧不能恢复未知完整形状。补一次移动扫描、第二个同步视角或深度。单视图生成的背面标为推测 |
| 固定 RGB-D | 反投影可见表面。用已知模板或补拍解决遮挡 | 融合相同视点可降噪，背面仍未知。不要用缺失面推断可夹取间隙 |
| 已有分拣动作视频，物体在动 | 分出动作前后的静止片段，分别建图。用动态掩码剔除手、臂和已移动物体 | 没有稳定片段时先建静态背景并单独扫描物体。不得将运动轨迹融合为一个刚体 |
| 只有实拍画面，无基座关系 | 在标定板系恢复场景，先做虚拟基座仿真 | 缺少基座到板或相机的测量时，真实机械臂相对位置为 `unknown`。单独标记阻塞项 |

### 2.2 采集与清单

下列数值是首轮采集建议，可据设备调整。每次改变变焦、对焦、分辨率、裁切、镜头或支架，建立新的相机配置 ID。

- **视频**。建议 1080p、30 fps 起，保留原始时间基和曝光信息。静态环拍约 30–90 秒，尽量覆盖物体两侧、顶部、桌边和料框内壁。相邻清晰帧约 60% 以上重叠，包含不同高度和平移。弱纹理桌面可放带纹理垫，记录厚度。反光、透明、细薄、柔性物体单列，不默认刚体重建有效。
- **尺度与定位**。实测打印后 ChArUco 的格长、标记长和板平整度，记录字典、格数、角点顺序和板轴。内参采集约 20–40 张不同距离、倾斜和边缘覆盖的图。用于场景对齐的板要在重建帧可见且静止，或有独立测量的桥接变换。单独拍过一次内参板不能给任意场景定尺度。
- **独立真值**。另留一组未参与拟合的物体长宽高、桌面检验点或基座系目标位置，记录测量工具、误差及 ID。保留验证用人工实例轮廓。料框测内腔、底高、壁厚、开口和相对桌面位姿，不能只量外侧。
- **手眼样本**。腕相机看固定板，固定相机看末端刚性携带的板。建议至少 15 组有效姿态并另留 3–5 组，包含绕至少两条不平行轴的转动和不同距离。每组同步保存图像、时间戳、关节名及角度或法兰位姿。仅平移、绕单一轴或只有固定相机看固定板都不足以求未知手眼关系。
- **同步与深度**。保存原始 PTS、时间单位、时钟域、偏移估计、匹配误差和丢帧表。先处理关节角跨周期跳变，再插值到曝光时间，超出日志范围的帧弃用并记数。RGB-D 记录深度单位、无效值、两路内外参和配准目标。深度、RGB 与掩码必须在同一像素网格。
- **机器人与任务**。获取实际 URDF/Xacro、网格、SRDF 或碰撞禁用对、安装变换、限位、工具中心点、夹爪行程与驱动映射。记录物体唯一 ID、类别、对称性、材质、质量来源、允许姿态、目标料框和最大回合时长。型号未知时只用明确标记的合成夹具验证接口。

**数据拆分先于调参。** 标定按采集批次或姿态组划分拟合、验证和留出检查。重建留出连续视角区间，防止近重复帧泄漏。训练按物理场景、布局及母轨迹分组后再做增广，同一母轨迹的变体只能出现在一个集合。若只有一段视频，明确能检验的是同场景视角或布局变化，不能报告跨场景泛化。

### 2.3 工作目录与记录

```text
AGENT_GUIDE.md
data/raw/<capture_id>/                 原视频、深度、测量表和机器人描述，只读
data/manifests/<capture_id>.json       路径、校验和、时间基、相机与物体清单
configs/                               采集、任务、候选、容差、划分、随机种子
third_party/                           锁定版本的上游检出，保持源码干净
adapters/  scripts/  tests/  patches/  项目适配、编排、测试与必要的小补丁
envs/  logs/decisions.md               依赖锁、许可证据与选型历史
outputs/<run_id>/
  run.json  logs/                      输入快照、命令、环境、阶段报告与状态
  p0/  p1/  p2/  p3/  p4/  p5/         各阶段工件，见 §10
```

原始文件只读。仅从上游可信来源下载代码、模型和数据，在隔离目录核实来源、许可和摘要后再加载。不要把用户视频上传到外部演示站点。每次试验用新的 `run_id`，记录父运行和复用的文件摘要，失败时保留原始日志。路径统一 UTF-8、相对根目录、正斜线，命令中加引号。对中文路径支持差的构建工具，在已授权的 ASCII 工作路径复现并记录映射，无需改名或移动原项目。

## 3. 部署与最小验证

### 3.1 环境策略

先记录系统、CPU 架构、可用内存、磁盘、GPU/驱动、Python 和编译器。用小样测峰值再增加帧数或批量，不假定本机有独显或指定显存。Windows 可先做数据盘点、标定和 MuJoCo 无渲染测试。ROS 2 主示例按 Ubuntu 24.04 与 Jazzy 准备，WSL 或远程机需分别验证 GPU、可视化、路径和文件权限。

以下为 **Bash 上游命令示例**，分环境执行。先按锁定版本的 README 和 `--help` 确认参数。每个示例从注明的工作目录开始。环境变量均由执行 agent 赋值，使用绝对路径。不要在 raw 目录运行脚本。无官方 demo 的库先运行维护者示例或下述最小测试，再用项目小样。禁止从示例输出推断自有场景已经通过。

| 环境 | 建议起点 | 退出检查 |
|---|---|---|
| `geo` | Python 3.11，单一 OpenCV wheel、Open3D、NumPy，系统 COLMAP 独立安装 | ChArUco API 存在，COLMAP 能生成稀疏模型，TSDF 示例可提面 |
| `map`、`seg` | 依各仓库建独立环境，MapAnything 可从 Python 3.12 试起。按各自兼容表安装 PyTorch 和 torchvision | 对小样检查输出形状、设备、耗时与峰值显存 |
| `sim` | 独立 Python 环境安装 MuJoCo。模型与引擎分别锁版 | XML 加载、步进、重置通过后再测渲染 |
| `plan` | 系统 ROS 2 和 MoveIt 二进制包。cuRobo 或 MPlib 另建环境 | 官方虚拟机器人示例有解，能导出关节路径 |
| `learn` | robomimic 源码检出、匹配的 PyTorch 和 HDF5 依赖 | 小批量训练、存档与重载能完成 |

每个环境在初次成功后保存 `python -m pip freeze --all`、`python -m pip check`、系统包版本和可用的环境导出。源码依赖记录 `git rev-parse HEAD`、子模块提交和补丁，权重记录来源、修订号与 SHA-256。有 CUDA 扩展时分别记录驱动、工具链和 `torch.version.cuda`。复现时以锁定版本建干净环境，不混用 ROS 系统 Python、Conda 与其他项目的扩展。

### 3.2 标定、重建与分割

有视频时先用 [ffprobe](https://ffmpeg.org/ffprobe.html) 检查视频流。以下命令只读输入，`VIDEO` 是原始文件的绝对路径。逐帧时间可用 `-show_frames` 导出并与解码器核对。可变帧率视频禁止用帧号除以平均帧率代替曝光时间。

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,avg_frame_rate,r_frame_rate,time_base,start_time,duration -of json "$VIDEO"
```

先按 [COLMAP 安装指南](https://colmap.github.io/install.html) 选择含所需功能的版本，再在独立的 `geo` 环境执行下列检查。若已有其他 OpenCV 包，建新环境，避免多个 wheel 同时写入 `cv2`。

```bash
python -m pip install numpy opencv-contrib-python-headless open3d
python -m pip check
python -c "import cv2,open3d as o; print(cv2.__version__,o.__version__); assert hasattr(cv2.aruco,'CharucoDetector') and hasattr(cv2,'calibrateHandEye')"
colmap -h
```

先用 [COLMAP 官方样例](https://colmap.github.io/datasets.html)。下例为单个固定焦距相机的**稀疏重建测试**。`FRAMES` 只含无动态干扰的样例帧，`SFM` 为不存在的新输出目录。接自己的数据时按 §5 添加标定参数和排除掩码。

```bash
set -e
test -d "$FRAMES" && test -n "$SFM" && mkdir "$SFM" || exit 1
mkdir "$SFM/sparse"
colmap feature_extractor --database_path "$SFM/db.db" --image_path "$FRAMES" --ImageReader.single_camera 1
colmap sequential_matcher --database_path "$SFM/db.db"
colmap mapper --database_path "$SFM/db.db" --image_path "$FRAMES" --output_path "$SFM/sparse"
```

看实际子模型目录，逐个用 `colmap model_analyzer --path "$MODEL"` 检查注册数和残差。多个断开的模型不能直接合并。按[官方 CLI](https://colmap.github.io/cli.html) 对选定模型执行 `image_undistorter → patch_match_stereo → stereo_fusion` 获取稠密结果。先检查构建是否支持 CUDA PatchMatch，纯 CPU 稀疏测试成功不能证明稠密阶段可用。

从项目根检出源码，分支或提交由 §1 决定。以下演示 MapAnything。`MAP_REF` 应为已核实的提交，`MAP_OUT` 用新目录。

```bash
set -e
test -n "$MAP_REF" && test -d "$FRAMES" && test -n "$MAP_OUT" && test ! -e "$MAP_OUT" || exit 1
git clone https://github.com/facebookresearch/map-anything.git third_party/map-anything
cd third_party/map-anything
git checkout --detach "$MAP_REF"
python -m pip install -e ".[colmap]"
python scripts/demo_colmap.py --help
python scripts/demo_colmap.py --images_dir "$FRAMES" --output_dir "$MAP_OUT" --apache
```

检查[导出示例](https://github.com/facebookresearch/map-anything/blob/main/scripts/demo_colmap.py)的 `images/`、`sparse/` 和实际加载的权重名。缺少 `--apache` 的版本先核查模型加载路径，不能直接去掉参数。示例导出的图像已预处理。需要深度融合时按 §5 用推理 API 另存逐帧数据。

在 `seg` 环境从 [SAM 2 官方安装说明](https://github.com/facebookresearch/sam2) 检出锁定版本，从仓库根运行 `python -m pip install -e .`。下载与配置配套的 SAM 2.1 权重，先跑 `notebooks/video_predictor_example.ipynb`。用两个不同 ID 提示同类物体，检查传播到遮挡后是否串号。保留提示、时间和人工修正记录。

### 3.3 仿真、规划与学习

**MuJoCo**。在 `sim` 环境按 [Python 文档](https://mujoco.readthedocs.io/en/stable/python.html) 安装。用 [Menagerie Panda](https://github.com/google-deepmind/mujoco_menagerie/tree/main/franka_emika_panda) 的未改场景做合成测试，先查[单模型许可](https://github.com/google-deepmind/mujoco_menagerie/blob/main/franka_emika_panda/LICENSE)。`PANDA_SCENE` 指向该目录下的 `scene.xml`。下例是项目建议的最小检查。

```bash
set -e
python -m pip install mujoco
python - "$PANDA_SCENE" <<'PY'
import sys, mujoco as mj, numpy as np
m = mj.MjModel.from_xml_path(sys.argv[1])
d = mj.MjData(m)
mj.mj_resetDataKeyframe(m, d, m.key("home").id)
mj.mj_step(m, d, nstep=100)
assert d.time > 0 and np.isfinite(d.qpos).all() and np.isfinite(d.qvel).all()
print(mj.__version__, m.nq, m.nu, d.time)
PY
```

**MoveIt 2**。按[环境说明](https://moveit.picknik.ai/main/doc/tutorials/getting_started/getting_started.html) 准备发行版，在隔离的仿真 ROS 环境按 [MTC 教程](https://moveit.picknik.ai/main/doc/tutorials/pick_and_place_with_moveit_task_constructor/pick_and_place_with_moveit_task_constructor.html) 选择匹配的 `moveit-task-constructor-core`、`-demo`、`-visualization` 包。先查可用包，勿把开发分支和不同发行版二进制混装。两个终端分别运行以下命令。

```bash
# 终端 A，保持运行
source /opt/ros/jazzy/setup.bash
ros2 launch moveit_task_constructor_demo demo.launch.py
```

```bash
# 终端 B，等待 A 就绪
source /opt/ros/jazzy/setup.bash
ros2 launch moveit_task_constructor_demo run.launch.py exe:=pick_place_demo
```

在 RViz 或日志逐阶段检查解、抓取时附着、放置后分离。这里验证规划，物理回放另在 §7–§8 进行。若改用 cuRobo，按[对应版本接口](https://github.com/NVlabs/curobo)复现官方示例。v2 已更换公共 API，复用 v1 示例时上游建议锁 `v0.7.8`，不能把旧脚本直接套到主分支。

**robomimic**。在锁定的源码根按[安装文档](https://robomimic.github.io/docs/introduction/installation.html)执行 `python -m pip install -e .`。先按[入门教程](https://robomimic.github.io/docs/introduction/getting_started.html)复现 Lift 低维 BC 调试训练，样例数据先审许可。若样例资产不合规，使用经审查的最小 HDF5 夹具走同一上游训练入口并报告替代范围。自有数据命令见 §9。

## 4. 所有阶段共用的坐标与单位

### 4.1 变换方向

使用列向量，`T_A_B` 把 B 系的齐次点变到 A 系，`p_A = T_A_B · p_B`，`T_A_C = T_A_B · T_B_C`。刚体变换存 4×4 行数组，末行为 `[0,0,0,1]`。旋转满足正交性且行列式为 +1。对外文件使用矩阵，必要的四元数在边界写明顺序并归一化。角度 rad，时间 s，标定后长度 m，质量 kg。

| 符号 | 定义和约束 |
|---|---|
| `R` | 重建坐标系。每次独立重建有自己的 ID，单位可为任意尺度 |
| `W` | 项目世界系，右手、Z 向上。基座水平且已知时可取 W=B。否则固定到已测量的水平基准，显式保存 `T_W_B` |
| `B`、`E`、`G` | 机器人基座、法兰、夹爪 TCP。由模型或工具标定确定 `T_E_G`。法兰与 TCP 分开 |
| `C`、`D` | RGB 相机光学系和深度光学系。OpenCV 约定 X 右、Y 下、Z 前，深度对齐记录 `T_C_D` |
| `A` | 标定板局部系，按实际板角点定义。板若随末端移动，不能同时作为固定世界锚点 |
| `O`、`L` | 单个物体与单个料框的局部系。每个网格的原点、朝向和局部到世界变换必须可追溯 |

- `T_W_O = T_W_C · T_C_O`，`T_W_G = T_W_B · T_B_E(q) · T_E_G`。规划器若以法兰为目标，使用 `T_B_E_goal = inv(T_W_B) · T_W_G_goal · inv(T_E_G)`。
- [COLMAP 外参](https://colmap.github.io/format.html)为世界到相机 `T_C_R`。统一存为 `T_R_C = inv(T_C_R)`，相机中心为 `-R_CRᵀ t_CR`。MapAnything 的 `camera_poses` 已是 OpenCV 相机到重建系，直接使用。
- 仅转换相机局部轴时，MuJoCo 相机沿本地 −Z 看、+Y 向上，`T_W_Cgl = T_W_Ccv · diag(1,-1,-1,1)`。若传给 API 的是世界到相机矩阵，先求逆或相应左乘。世界轴变化另算。
- OpenCV 路径使用像素中心为整数的约定。[COLMAP FAQ](https://colmap.github.io/faq.html) 中首像素中心为 `(0.5,0.5)`。直接传主点时 OpenCV 转 COLMAP 加 0.5，反向减 0.5。先确认封装是否已转换。裁切、补边和缩放记录实际像素变换 `H`，同一投影模型下 `K_new = H · K_old`。非线性去畸变另存映射。

### 4.2 在接入视频前做四项测试

1. 设 `T_W_C` 的旋转为 `diag(1,-1,-1)`，平移为 `(0.45,0,0.8)` m。桌面点 `(0.45,0,0)` 变到相机系应为 `(0,0,0.8)`，落在主点。若 `fx=fy=800` px，世界 X 增 1 cm 时像素向右 10 px，世界 Y 增 1 cm 时向上 10 px。
2. 设重建相机中心 `(45,0,80)`，尺度 `s=0.01`，对齐旋转为单位阵、平移为零。中心应变为 `(0.45,0,0.8)` m，旋转行列式仍为 1。
3. 用已知非单位安装变换生成多组非共轴运动的无噪声手眼样本。分别走 §6 两条分支，比较恢复值和留出闭环。人为反转一个输入时测试应失败。
4. 用同一组随机合法关节角，在运动学库、规划器和仿真中分别求 TCP 位姿。核对关节名顺序、零点、单位、安装变换和工具偏置。再测夹爪全开、半开、闭合的总开口。

## 5. P1｜从视频生成可分离 3D 资产

### 5.1 输入整理

1. 将帧号、原始 PTS、秒时间戳、来源相机、划分、清晰度和丢弃原因写入 `p0/frames.csv`。按时间零填充文件名。用清晰度、基线和覆盖选关键帧，先在 8–20 帧试验，随后按质量增加。保留桌面基准和目标物不同视角。切镜头或物体移动时分段。
2. 已有内参就提前执行 §6.1。选原图加畸变模型，或去畸变图加新内参和零畸变。固定焦距才共享内参。有实测 K 时优先用，网络预测作对照。若 P2 更新该模型，回到此处重生成受影响的帧和几何。
3. 用 SAM 2 视频预测器为物体、料框、机械臂和动态干扰分配不重复 ID。检查首尾、转向和遮挡后的帧。排除运动区域，保留静止待抓物体。COLMAP 特征掩码按相对路径附加 `.png`，如 `0001.jpg.png`，黑色为排除。稠密深度和融合要单独应用掩码。

### 5.2 根据输入选择几何来源

| 路径 | 执行动作 | 必查事项 |
|---|---|---|
| 多视图前馈模型 | 按[官方 API](https://github.com/facebookresearch/map-anything#quick-start)运行 `model.infer`。保存各视图 `intrinsics`、`camera_poses`、`depth_z`、`mask` 和 `conf`，附处理后的图像大小及帧映射 | `depth_z` 为光轴深度，`depth_along_ray` 为射线长度。预测低置信区域不作碰撞精度依据。只把输出当作待验证的几何估计 |
| COLMAP | 真实特征提取和匹配 → 稀疏重建与束调整 → 去畸变 → 多视图深度与稠密融合 | 连续视频用顺序匹配，少量无序视图可以全匹配。对每个连通模型分别报告覆盖。保留实际观测轨迹和重投影残差 |
| 传感器 RGB-D | 标定配准 → 逐帧相机位姿 → 过滤无效深度 → Open3D 融合 | 位姿可来自腕部正运动学、固定锚点 PnP 或现成 RGB-D 配准。缺位姿不能把不同视角当成一个相机直接叠加 |

**只在有真实对应关系时做几何精化。** [MapAnything 的 COLMAP 导出器](https://github.com/facebookresearch/map-anything/blob/main/mapanything/utils/colmap_export.py)可由预测 3D 点反投影生成 2D 观测。用这些观测回算自身残差会高估质量。若复用已知位姿，按 [COLMAP 已知位姿流程](https://colmap.github.io/faq.html)建立真实特征与匹配数据库，保证 `image_id` 一致，提供相机和图像位姿，以空或有效轨迹文件起步，调用 `point_triangulator` 后再决定是否束调整。固定可信参数，保留精化前后独立误差。

### 5.3 生成背景和逐物体资产

- 将掩码映射到对应深度图。用可见性、遮挡和深度一致性筛选有效像素。用带 ID 的掩码分别融合实例和静态背景，保留相机帧来源。不能把没有深度的单个掩码直接当三维点。
- 使用 Open3D 的 TSDF 体融合或多视图点云网格化。若在 W 中融合，传 `T_C_W = inv(T_W_C)`。以米为单位的浮点光轴深度设 `depth_scale=1.0`，毫米整数设 `1000.0`。根据实际深度单位设定截断距离、体素和截断带宽。尚无尺度时可先在 R 中提面，所有阈值用重建单位，P2 后再按米制需要重建。
- 输出每个物体的局部点云、视觉网格、颜色或纹理、局部原点定义、可见面覆盖和未观测区域。另存桌面平面、背景和各料框。移除背景中的同一物体和机器人残影，避免可动物体被固定副本挡住。
- 缺失底面可使用实测 CAD 或经验证的基本体代理，记录每个面的来源。未知区域影响抓取或净空时优先补拍。补洞、对称补全和生成式外观不得写成实测几何。视觉网格无需一律水密，依赖体积计算惯量时要验证封闭性或采用独立测量。

**P1 检查**。分别报告候选帧数、有效位姿数、被剔除的原因、独立可用视图数和各实例覆盖。用留出视角叠加轮廓和特征，人工检查桌边重影、薄壁和实例 ID。对无特征轨迹的模型报告独立几何误差，不能用“输出了所有帧位姿”证明注册成功。保留 `p1/cameras.json`、`p1/instances.json` 与三维资产。

## 6. P2｜用真实观测标定场景

这里沿用项目名 sim2real calibration，实际工作是用真实相机、尺寸和机器人观测校正仿真场景。标定前声明参考系、拟合样本与独立检验样本。保留初始值、校正量、误差分布和失败样本。

### 6.1 相机内参和图像域

对每个相机配置使用 OpenCV `CharucoDetector.detectBoard → board.matchImagePoints → calibrateCamera`。保存原始 `K_raw`、畸变模型与系数、分辨率和板参数。鱼眼按对应投影模型处理。检查每幅图误差和边缘残差分布，避免仅中心区域拟合良好。

在留出图上固定内参，使用 `solvePnP` 估计板位姿 `T_C_A`，独立角点可按 ID 分成姿态拟合和重投影检查两组。用 `projectPoints` 投回相同图像域，记录像素 RMSE、P95 和有效点数。记录去畸变后的 `K_rect` 与裁切，禁止再次应用原始畸变。相机焦距、图像映射或板轴变化时重新检查外参与几何。

### 6.2 世界、基座和相机外参

优先使用可测的刚性关系。以下所有机器人平移、板尺寸和 PnP 平移统一为米。记 `F_i = T_B_E(q_i)`，`P_i = T_C_A(i)`。OpenCV `calibrateHandEye` 的两组输入均拆为旋转和平移数组，按同一时间和顺序配对。

| 采集方式 | 求解输入与输出 | 留出数据上的不变量 |
|---|---|---|
| 腕相机，板固定在外部 | 输入 `F_i, P_i`，得到 `X = T_E_C`。逐帧 `T_W_C(i) = T_W_B · F_i · X` | `F_i · X · P_i = T_B_A` 恒定 |
| 相机固定，板固定在末端 | 将机器人输入整体求逆，包括平移。输入 `inv(F_i), P_i`，得到 `Y = T_B_C`。`T_W_C = T_W_B · Y` | `inv(F_i) · Y · P_i = T_E_A` 恒定 |
| 固定相机看已测位置的固定板 | 已知 `T_B_A` 时直接 `T_B_C = T_B_A · inv(P_i)`，无需手眼运动 | 多次测量应给出一致的 `T_B_C`，用独立基座点复核 |
| 手持或头戴相机 | 已知 `T_W_A` 且板可见时 `T_W_C(i) = T_W_A · inv(P_i)`。其余帧通过已对齐的重建位姿连接 | 比较独立帧的 PnP、重建相机中心和朝向 |

用训练姿态求解，验证姿态选择 Park、Tsai 等上游实现，最后用留出组报告误差。以拟合组确定的固定关系为参考，用 `Δ = inv(T_ref) · T_check` 的平移范数和旋转角度量残差。不能把不变量的离散度等同于绝对精度，还要用基座系独立测点检查。板随相机一起固定、运动退化或时间误差过大时重新采集。

基座关系未知时允许 `W` 取水平板系，`T_W_B = null`。虚拟基座只放到仿真配置中并标注 `synthetic`，不能回填到真实标定。扫描相机和工作相机分开时，要用共同基准证明两个拍摄时段场景未移位，或重新定位已移动的实例。

### 6.3 度量尺度和重建对齐

1. 为 R 和 W 建立同名 3D 对应点。可用带 ID 板角点在有平移视差的多帧中三角化、配准深度反投影，或匹配独立已知的相机中心。仅一个 2D 角点给出一条射线。单条已知距离只约束尺度，桌面法向也不能确定平面内原点和偏航。
2. 至少取三个不共线对应点，实际应分散到工作区各处并尽量跨高度。若靠平面板定位，核对上方法向、正深度及板外检验点。用 [Open3D 点对点估计器](https://www.open3d.org/docs/release/python_api/open3d.pipelines.registration.TransformationEstimationPointToPoint.html)的 `with_scaling=True` 求相似变换。以 R 为源、W 为目标，检查异常点、残差和覆盖。已校验米制 RGB-D 则锁 `s=1` 做刚性对齐。
3. 设上游结果左上块为 `sQ`，分离正尺度 `s` 和纯旋转 `Q`，平移为 `b`。按下式一次性变换。所有写入 `T_*_*` 的旋转均不得含缩放。

```text
点坐标                  p_W = s · Q · p_R + b
对 X ∈ {C, O} 的朝向    R_W_X = Q · R_R_X
对 X ∈ {C, O} 的原点    t_W_X = s · Q · t_R_X + b
局部资产顶点            v_O_m = s · v_O_recon
```

4. 已在 R 中局部化的资产，平移和局部顶点按上式处理一次。若先把全部点转为 W 后再建米制局部网格，或资产本来就是米制 CAD，不再缩放局部顶点。模型和机器人描述中的毫米另做单位转换，记录源单位与转换次数。
5. 用未参与拟合的长度检查 `abs(L_est - L_ref) / L_ref`。同时检查桌面各处的绝对三维位置误差，尤其是抓取位置和框口。整体尺度正确而局部偏差大时，回查畸变、位姿漂移或几何形变，不能对每个物体单独拉伸来通过检查。

### 6.4 物体、桌面和料框

- **同一静态场景切出的实例**。保留网格局部化时的原点与基轴 `T_R_O`，按 §6.3 得到 `T_W_O`。不要对已知来源的实例再做一次自由配准。移动或重新居中网格时，给位姿补偿逆变换。
- **独立 CAD、重新摆放或遮挡明显**。已知 3D–2D 对应用 PnP 并检查正深度。拥有同尺度 3D 目标点时用 Open3D 的 FPFH、RANSAC 初始化和点到面 ICP 精化。若先得到 `T_C_O`，用同帧 `T_W_O = T_W_C · T_C_O`。仅 RGB 轮廓且没有几何约束时保留多解或补观测。
- **固定结构**。用背景桌面点拟合归一化平面 `n·p + d = 0`，朝上定向。桌面倾角对照实测，不强行校成水平。记录料框 `T_W_L`、局部内腔、壁厚、底面和开口方向。桌面、框和对象都要进入规划碰撞场景。
- **真实监督**。按物体、视角和距离分别比较可见轮廓 IoU、实测尺寸、中心或抓取关键点位置误差。用未参与融合的人工轮廓，遮挡部分按相同可见性处理。对称物体只比较可观测姿态或对称等价类。外观拟合不能替代位置检验。

**把误差与抓取难度联系起来**。例如，40 mm 宽的方块在 50 mm 的预抓开口中居中时，理想单侧余量只有 5 mm。若横向定位不确定度已达 5 mm，还没有给转角、网格误差和跟踪误差留出空间。应改善标定、换抓取姿态或调整可用开口，并在仿真中复核，不能只看全局平均值。

**P2 交付**。保存 `p2/calibration.json`、米制局部网格、相机时序、检验点残差和真实叠加图。结果区分 `metric_scene`（场景定尺度）与 `base_registered`（已独立验证基座关系）。只通过前者可继续虚拟仿真，完整真实标定仍标为受阻。

## 7. P3｜搭建可回放、可训练的仿真环境

### 7.1 从一份标定结果生成两个场景

分别导出 MuJoCo 的 `scene.xml` 和规划器的碰撞场景。两者引用同一资产清单、初始关节、工具、左右指模型、基座变换与目标框定义。用文件桥即可完成首轮联调，不要求 ROS、MuJoCo 和学习库在同一进程。每次导出生成 `scene_id` 和内容摘要。

1. **机器人**。优先复用对应型号的已验证 MJCF 或从 URDF 导入，并按 [MuJoCo 建模文档](https://mujoco.readthedocs.io/en/stable/modeling.html)核对关节类型、顺序、轴、限位、惯性、执行器、耦合关节、自碰撞与 TCP。增加自由物体后重建 keyframe，不能沿用旧的 `qpos` 长度。
2. **视觉和碰撞**。背景、桌面和框固定，每个待抓刚体有独立自由度。视觉网格不参与接触且不重复计入质量。碰撞使用基本体或凸分解部件。料框用底板和各壁组合，保留开口，避免整框凸包封死内腔。可视化两类几何和规划器代理，核验实际指尖和净空。
3. **动力学**。优先用称重、重心和材料试验。未知质量、惯量、摩擦、阻尼、接触参数逐项标明 `measured / estimated / assumed`，保存取值和来源。改变网格尺度后重查惯量。通过静置、落体、滑移、夹持测试确定合理范围，不能靠任意加大摩擦或夹持力刷成功率。
4. **相机**。读取 §6 对应图像域的内外参和分辨率。腕相机挂在法兰并使用 `T_E_C`，固定相机挂在世界。按[相机参考](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-camera)核对主点、焦距和渲染方向。相机接口不能表示的畸变应在图像域统一处理。用实拍留出帧叠加检查，不能只对齐视场角。
5. **控制**。以 `joint_names` 建立规划器关节、仿真关节和执行器之间的显式映射。物理步长 `sim_dt_s` 与控制周期 `control_dt_s` 分开，先用整数倍子步并记录保持方式、驱动参数和限幅。通过 `ctrl` 等真实控制接口跟踪目标。仅初始化或重置可直接写状态。

**典型单位错误**。在 Menagerie 的[标准 Panda XML](https://github.com/google-deepmind/mujoco_menagerie/blob/main/franka_emika_panda/panda.xml) 中，两指各移动 0–0.04 m，`actuator8` 的目标范围为 0–255。该版本名义指令对应 `255 × 总开口米数 / 0.08`。仅用于此模型，先实测方向、饱和与接触后开口。夹爪闭合指令和夹住物体时的实测开口分别记录。

### 7.2 对训练和评测暴露的最小接口

| 接口目标，待实现 | 行为 |
|---|---|
| `reset(seed, layout_id)` | 由确定的初始状态恢复关节、物体、控制器和相机，清除上一回合状态，静置后输出初始观测和场景摘要 |
| `step(action)` | 执行一个控制周期，返回观测、奖励、任务终止、超时截断和包含接触与失败原因的 info |
| `snapshot()` | 保存复现所需的状态、控制器、资产版本和随机数状态。相同版本重载后检查短时回放差异 |
| `evaluate()` | 只读计算每物体是否进入指定框、是否稳定释放、是否错分或碰撞，输出整桌任务结果 |

**P3 检查顺序**。空桌与机器人 → 标准块 → 一个真实重建实例 → 多物体与料框。固定种子重置，检查自碰撞、初始穿透、静置漂移、自由落体、指尖接触、限位内已知无碰撞姿态的 FK 和相机投影。保存控制跟踪误差和接触日志。先用已知测试动作检查夹爪，再在 P4 验证完整规划，不让 P3 和 P4 互相等待。

## 8. P4｜生成并验证抓取放置轨迹

### 8.1 规划输入和抓取候选

- 冻结回合起点，包括实际 `q0`、夹爪开口、物体和框位姿、静态障碍物及场景摘要。目标由 `object_id → bin_id` 指定。先检查物体能否穿过框口、手指能否退出、当前位置和目标是否可达。
- 规则物体复用 MTC 的 `GenerateGraspPose`、`ComputeIK` 和上游抓取模板，按夹爪 TCP 与物体几何配置采样。复杂物体可将米制点云送入已核验的 GPG 等开源生成器。记录点云所在系、视点、夹爪指宽、指长、开口、接近轴和闭合轴。GPG 仓库按 README 在 `build/` 内测试 `./generate_candidates ../cfg/params.cfg "$CLOUD_PCD"`。
- 每个候选统一为 `object_id, T_W_G, width_m, approach_axis_G, closing_axis_G, score, source`。单位向量注明正方向。验证开口余量、手指与桌面的间隙、预抓和抓取 IK、抬起路线及放置可行性。保留每个淘汰原因和候选序号。

### 8.2 用上游规划阶段组织动作

| 阶段 | 指令和状态 | 接触与失败处理 |
|---|---|---|
| 到预抓点 | `CurrentState → MoveTo(open) → Connect`，携带完整障碍物世界 | 根据接近轴、几何和误差余量选距离。不可达换候选 |
| 接近与闭合 | `MoveRelative` 沿接近轴，末端到位后闭指 | 只在允许窗口放行指定指面与目标接触。夹空、夹偏、超时单独记录 |
| 抬起与搬运 | `ModifyPlanningScene` 附着工件，`MoveRelative` 抬起后 `Connect` | 从独立障碍中移除同一对象，附着几何继续与环境碰撞检查。不得忽略携物扫掠体 |
| 下放与释放 | `GeneratePlacePose → ComputeIK`，下放到合法支撑位，打开夹爪 | 物体与指定支撑面可接触。校验框壁、已放物体和手指退路。放稳后分离并恢复碰撞规则 |
| 退出与下一件 | 退到安全间隙，必要时回到起始姿态 | 用执行后真实仿真状态更新规划场景。若对象滑移或环境变动，丢弃失效后续段并重规划 |

**保持抓取偏置**。规划时先用候选姿态计算，抓稳后再用实测姿态复核。求 `T_G_O = inv(T_W_G) · T_W_O`。先在框内计算满足支撑、朝向和净空的物体目标 `T_W_O_goal = T_W_L · T_L_O_goal`，再得 `T_W_G_goal = T_W_O_goal · inv(T_G_O)`。MTC 的目标是物体还是 TCP 取决于阶段配置，只补偿一次。若执行抓取偏置与规划差异过大，重新求解搬运和放置。

**附着的边界**。规划器用附着几何预测搬运碰撞。仿真中物体必须由夹爪接触和摩擦带动，不得焊接、瞬移、逐帧写关节角或手动固定工件来计成功。抓持需检查接触、开口、抬升高度和物体相对夹爪的滑移。闭指等待按反馈或超时触发。

### 8.3 时间参数化与物理回放

1. 检查每段起终点、位置和速度连续性。对无时标路径用上游[时间参数化](https://moveit.picknik.ai/main/doc/examples/time_parameterization/time_parameterization_tutorial.html)实现，保留夹爪动作和停顿。限制关节速度、加速度、可用的 jerk 与接触段 TCP 速度。参数来自模型和任务配置，不能用任意固定速度替代。
2. 平滑与重采样可能改变路径。按最终时标检查全轨迹，包括段边界、夹爪开合及携物状态。优先使用连续碰撞检测，否则按几何净空加密采样，报告最小间距、最大采样间隔与离散检测的局限。
3. 从相同初态交给 P3 控制器逐周期回放，记录指令、实测关节、TCP、物体、触点、跟踪误差、失败时间和视频。如果起点或场景摘要不符，先重新规划。回放成功与规划有解分别记录。
4. 在一个回合内按固定顺序或已声明的排序规则处理全部物体，更新框内占用。预先配置重试预算，分别报告首试、允许重试和整桌成功率。失败样本保留，不从分母删除。

**成功判据**。目标物体的完整几何在指定框可用内腔内，满足姿态要求，已脱离夹爪并在规定时间内持续静止，机械臂成功退出，无未许可接触、掉落或错分。按框局部系检查几何边界，不能只看物体中心。整桌成功要求所有指派均完成且先前物体未被后续动作带出。

## 9. P5｜从规划演示训练分拣策略

### 9.1 数据与任务

默认先做状态输入的行为克隆（BC）基线，再比较序列策略。观测至少要能区分当前待分拣物体、目标框、机器人状态与相关障碍物。若由外层任务逻辑指定下一件物体，明确策略负责单次抓放，分别报告单件策略和含调度器的整桌结果。需要从图像决策时另训视觉策略，注明相机、分辨率、帧率、是否借助检测器及提示成本。

1. 用 P4 在不同可行布局重新规划并物理回放。将通过成功判据的回合写入演示集，其他回合进入失败库。布局、物体、母轨迹、生成器版本和种子可追溯。不要整体平移关节序列作为新演示。
2. 每个含 T 个控制周期的回合保存 T+1 个观测和 T 个动作。样本 `(obs_t, action_t, obs_{t+1})` 的动作是产生下一状态的实际控制目标，不能用下一帧实测关节值冒充。保持夹爪开合的时序，区分终止和超时。
3. 首版动作可用按关节名排序的绝对位置目标加夹爪总开口，保存单位和可逆归一化。训练与推理共用控制频率、动作缩放、观察历史、裁切和颜色顺序。若使用仿真物体真值，标注 `state_oracle`，不计入纯视觉成绩。不得把未来帧、专家路径或成功标志喂给策略。
4. 只在训练集计算统计量。域随机化范围来自标定误差、实测物性或声明的假设，逐项扰动布局、质量、摩擦、光照、相机和延迟。先验证随机化后的初态可用，记录无效重置数量。测试布局和种子提前冻结。

### 9.2 HDF5、训练入口和复现

按 [robomimic 数据结构](https://robomimic.github.io/docs/datasets/overview.html)导出。仓库版本如有差异，保留映射说明并用该版加载器实际取一批验证。

```text
/data                             属性 total、env_args（JSON 字符串）
/data/demo_0                      属性 num_samples = T
/data/demo_0/obs/<key>            T 行，取原始观测 0 到 T-1
/data/demo_0/next_obs/<key>       T 行，取原始观测 1 到 T
/data/demo_0/actions              [T, n_arm+1]，最后一列为夹爪目标
/data/demo_0/rewards              [T]
/data/demo_0/dones                [T]
/mask/train、/mask/valid          互不相交的 demo 名列表
```

另存原始回合、仿真快照、终止原因、布局和数据划分清单。`total` 是各回合步数之和。`env_args` 按锁定版本填写环境名、类型和初始化参数。独立测试布局单独保存，不能被训练加载器默认扫入。

从对应版本复制 `robomimic/exps/templates/bc.json` 到项目配置。匹配观测键、动作键、`train.hdf5_filter_key`、验证开关、`train.hdf5_validation_filter_key`、输出目录、保存周期和种子。自定义 MuJoCo 环境尚未接入时，先关闭 `experiment.rollout.enabled` 验证训练通路。完整评测使用[环境适配接口](https://robomimic.github.io/docs/modules/environments.html)或在外部加载策略后调用 P3 接口，不能伪装成其他环境。

在 robomimic 仓库根执行。`DATA` 是训练和验证 HDF5，`CFG` 是本次配置，正式训练使用独立运行目录。

```bash
set -e
test -f "$DATA" && test -f "$CFG" || exit 1
python robomimic/scripts/get_dataset_info.py --dataset "$DATA"
python robomimic/scripts/train.py --config "$CFG" --dataset "$DATA" --debug
```

先取少量固定演示检查能否过拟合和回放，确认损失有限、夹爪动作方向正确。正式运行去掉 `--debug`，保存完整命令、学习曲线、最佳及末次 checkpoint。比较 Diffusion Policy 时使用[对应模板和配置](https://github.com/ARISE-Initiative/robomimic/blob/master/robomimic/config/diffusion_policy_config.py)，匹配 `seq_length` 与预测长度、`frame_stack` 与观测长度。该[实现](https://github.com/ARISE-Initiative/robomimic/blob/master/robomimic/algo/diffusion_policy.py)要求送入模型的动作在 `[-1,1]`，记录缩放与反变换，避免重复归一化。记录一次预测执行的步数及真实推理延迟。

### 9.3 独立闭环评测

- 根据验证集选择 checkpoint，固定后用新进程重载。只从环境实时获取输入，按同一控制器执行输出动作。策略运行期间不调用专家纠错。若启用重规划、人工干预或后处理保护，另列混合系统成绩和干预次数。
- 给规划专家、BC 和先进候选相同的初始快照、物体指派、时限及判成功函数。记录每回合结果、延迟、碰撞、错分、超时及视频。若训练了多个种子，报告各自结果和离散程度。
- 损失下降、数据条数或 debug 训练通过只能说明局部进度。P5 完成需要实际的策略文件、可复现训练配置、独立策略回放和未见布局上的指标。真机迁移不在本次验收范围内。

## 10. 文件接口与自动检查

### 10.1 先实现这些契约

下表是**待实现**的最小交接内容。每项附 `schema_version`、`run_id`、生成配置和来源文件摘要，可以共用 `run.json`。所有引用路径相对本次输出根目录，外部原始输入通过 manifest ID 引用。每次消费前做 JSON Schema、文件存在性和数值语义三类检查。

| 工件 | 至少包含 |
|---|---|
| `run.json`、`p0/frames.csv` | 输入 ID、软件和资产版本、数据划分、帧与时间戳、任务和容差、随机种子、每阶段状态 |
| `p1/cameras.json`、`p1/instances.json` | 图像和深度路径、相机模型及域、位姿和尺度状态、对象 ID、各帧掩码、局部化变换、背景及未知区域 |
| `p2/calibration.json` | 基座、相机、重建对齐、桌面、米制局部资产索引、料框、监督来源、独立残差和验证状态 |
| `p3/scene.xml`、`p3/scene.json` | 模型、物理参数及来源、传感器、控制器、关节名和执行器映射、规划碰撞几何、目标映射、初态与重置接口 |
| `p4/<episode_id>/` | `trajectory.json`、初态、候选与规划日志、实测状态和接触时序、逐步事件、视频、判定与失败原因 |
| `p5/` | 数据集、分组清单、归一化统计、训练配置、权重、逐回合评测、汇总表和失败视频索引 |

以下三个 JSON 是**互相关联的合成测试片段**，用于检验解析、相机变换和时间序列。数值仅供单元测试，实际标定与全程轨迹需另行生成。生产校验器必须拒绝 `example_only=true` 的工件参与正式评测。

### 10.2 重建相机

```json
{
  "schema_version": "2.0",
  "example_only": true,
  "run_id": "fixture_01",
  "reconstruction_id": "scan_1",
  "units": "recon_unit",
  "camera_convention": "opencv",
  "frames": [{
    "frame_id": "f012",
    "camera_id": "scan_cam",
    "t_s": 0.4,
    "image": "p1/images/f012.png",
    "image_domain": "rectified",
    "size_wh": [1280, 720],
    "K": [[800,0,639.5],[0,800,359.5],[0,0,1]],
    "distortion_model": "none",
    "distortion": [],
    "T_R_C": [[1,0,0,45],[0,-1,0,0],[0,0,-1,80],[0,0,0,1]]
  }]
}
```

### 10.3 标定与米制资产

```json
{
  "schema_version": "2.0",
  "example_only": true,
  "run_id": "fixture_01",
  "world_frame": "base_link",
  "units": "m",
  "T_W_B": [[1,0,0,0],[0,1,0,0],[0,0,1,0],[0,0,0,1]],
  "alignment": {
    "reconstruction_id": "scan_1",
    "s_m_per_unit": 0.01,
    "Q": [[1,0,0],[0,1,0],[0,0,1]],
    "b_m": [0,0,0]
  },
  "camera": {
    "camera_id": "scan_cam",
    "mount": "free",
    "intrinsics_ref": "p1/cameras.json",
    "poses": [{
      "frame_id": "f012",
      "T_W_C": [[1,0,0,0.45],[0,-1,0,0],[0,0,-1,0.8],[0,0,0,1]]
    }]
  },
  "table_plane_W": [0,0,1,0],
  "objects": [{
    "id": "cube_01",
    "visual": "p2/cube_01/visual.obj",
    "collision": ["p2/cube_01/hull.obj"],
    "dims_m": [0.04,0.04,0.04],
    "T_W_O": [[1,0,0,0.45],[0,1,0,0],[0,0,1,0.02],[0,0,0,1]]
  }],
  "bins": [{
    "id": "bin_A",
    "T_W_L": [[1,0,0,0.4],[0,1,0,0.25],[0,0,1,0.01],[0,0,0,1]],
    "inner_min_L_m": [-0.08,-0.06,0],
    "inner_max_L_m": [0.08,0.06,0.10]
  }],
  "residual_report": "p2/residuals.json"
}
```

外参按安装方式校验。`free` 要逐帧位姿，`fixed` 要单个 `T_W_C`，`wrist` 要 `T_E_C`、同步关节和 FK 来源。若同时缓存推导出的相机位姿，核对闭环。多个相机可将同结构按 `camera_id` 建索引。实际标定还须保留原始 K、畸变和图像处理参数，不能只留去畸变模型。

### 10.4 定时轨迹

```json
{
  "schema_version": "2.0",
  "example_only": true,
  "run_id": "fixture_01",
  "scene_id": "scene_01",
  "episode_id": "ep_001",
  "object_id": "cube_01",
  "bin_id": "bin_A",
  "control_mode": "joint_position",
  "joint_names": ["joint1","joint2","joint3","joint4","joint5","joint6","joint7"],
  "control_dt_s": 0.02,
  "time_s": [0.0,0.02,0.04],
  "q_cmd_rad": [[0,0,0,-1.57,0,1.57,-0.78],[0,0,0,-1.57,0,1.57,-0.78],[0,0,0,-1.57,0,1.57,-0.78]],
  "gripper_width_cmd_m": [0.08,0.08,0.08],
  "segments": [{"name":"pre_grasp_hold","start_idx":0,"end_idx_exclusive":3}],
  "verification": {"status":"not_run","success":null}
}
```

- 此例是七旋转关节机械臂的三步保持指令。关节数量按模型读取，若含直线关节，改用明确逐关节单位的字段和新版 schema。总开口单列，不重复放入手臂向量。实测 `q` 和开口另存。
- 令 `T = len(time_s)`。时间从 0 严格递增，等周期模式校验相邻差值，命令长度均为 T，每个关节向量长度与名称表一致，分段为左闭右开且完整无重叠。最后一条动作执行完后再采一次观测。多物体任务按子任务记录对象、目标框和时间范围。
- 拒绝非有限值、负尺度、重复 ID、越界动作、错误矩阵、丢失文件、图像与内参分辨率不符、模型或时间基不一致。检查视觉与碰撞共用局部原点，对象、框、场景摘要和起点均可追溯。
- 如果模板只通过语法检查，不能报告“schema 已通过”。先实现校验器和正反测试，特意注入 mm/m 混用、位姿倒置、乱序时间戳、错误关节名及重复划分，验证对应检查确实拒绝。

### 10.5 变更后的重跑范围

帧选择、内参、畸变或时钟变更从 P1 复查，必要时从 P0 重新同步。尺度、锚点或手眼变更从 P2 重算。碰撞体、控制器或物性变更从 P3 重放。轨迹或目标分配变化从 P4 重新生成示范。观测、动作编码或划分变化重新导出训练数据并重训。对旧缓存比对依赖摘要，禁止把新标定与旧验证混用。

## 11. 验收与排障

### 11.1 先冻结判据，再批量跑

**下表是本指南建议的首轮工程目标，均未实测，需按项目数据和硬件验证。** 先在 `configs/acceptance.yaml` 记录对象尺寸、最小夹取余量、最窄路径间隙、测量精度、统计口径与调整理由。若工作区误差超过可用间隙，即使平均值达标，也要单列失败并限制对应任务。无证据记 `unknown`，确实不适用记 `N/A` 并给理由。

| 范围 | 建议起点 | 必附证据 |
|---|---|---|
| P0 覆盖 | 核心帧都有相机 ID、时间戳、图像域和划分。使用机器人日志的帧均有有效同步 | 清单、覆盖缩略图、丢帧和时间误差表 |
| P1 几何 | SfM 主模型注册率 ≥90%，真实特征重投影 RMSE ≤1 px。其他路线用留出实测点和覆盖率 | 固定关键帧列表、分母、漏注册帧、至少 3 个有条件取得的独立视角或实际可用数 |
| P2 标定 | 留出板角点 RMSE ≤0.5 px，独立长度相对误差 ≤1%。有手眼时留出闭环平移和转角中位数分别 ≤2 mm、≤0.5° | 按位置报告中位数、P95、最大值和样本数。额外报告基座系检验点误差，不能用手眼闭环替代 |
| P2 场景 | 桌面点到平面 RMSE ≤2 mm，各物体可见轮廓 IoU ≥0.85，抓取关键点误差 P95 初设 ≤5 mm 且小于任务容差 | 实测长宽高、框内腔、叠加图、独立三维测点和测量不确定度 |
| P3 仿真 | 10 次重置及落体测试无持续穿透或发散。相同姿态的两套 FK 平移差 ≤1 mm、转角差 ≤0.2° | 初态、FK 表、静置轨迹、控制跟踪和接触日志 |
| P4 轨迹 | 标准块小样 10 次全流程通过后扩大测试。至少 100 个冻结布局，整桌首试成功率初设 ≥90% | 所有回合结果、各类失败、速度与间隙检查、典型成功和失败视频 |
| P5 策略 | 先从少量多样演示验证学习曲线，再按验证结果扩大。至少 100 个同分布留出布局，整桌独立完成率初设 ≥85% | 数据量与覆盖、训练种子、checkpoint、相同布局下专家和策略逐回合对照 |

任务文件必须给出稳定时间、线速度及角速度阈值、接触白名单、超时和重试上限。例如可用连续 0.5 s 内线速度低于 0.01 m/s、角速度低于 0.1 rad/s 作为静止的初值，验证适合当前对象后再锁定。

**分母规则**。先冻结有效初态清单。无候选、IK 失败、无路径、控制超时、夹空、掉落、错框、非许可接触都计失败。程序崩溃和无效重置分别记数，未补齐的计划回合标为未完成，禁止只汇总已成功回放的轨迹。报告 `成功数/总数`、百分比和二项比例置信区间。重复同一布局不同种子时同时报告独立布局数。按物体、遮挡和目标框分组，分别给出规划有解率、首试成功率、重试后成功率和整桌完成率。

### 11.2 按最早出现差异的环节定位

| 症状 | 最小检查 | 后续动作 |
|---|---|---|
| 包能导入但运行失败 | 记录解释器路径、wheel 平台、驱动、torch 与扩展版本 | 在隔离环境复现上游最小样例，按兼容矩阵回退，避免全局升级 |
| 显存不足或推理异常慢 | 记录图像尺寸、帧数、实际后端与峰值 | 减少关键帧，使用官方低显存选项。分块需重叠视图和显式对齐，不能直接拼点云 |
| 桌面重影、模型断裂 | 看相机中心轨迹、匹配连通性、动态掩码和镜头变化 | 补平移视差、分段、修正内参。换前馈模型也要重测留出误差 |
| 外观好但尺寸不准 | 查实际测距、板长、深度单位和 `s` 的应用次数 | 用另一实测长度交叉验证，定位全局比例问题或局部畸变 |
| 投影镜像或恒定偏移 | 跑 §4.2，查 c2w/w2c、像素中心、裁切与重复去畸变 | 单相机单点通过后再查多视角 |
| 固定板在基座系漂移 | 画闭环残差随时间、关节角和速度的变化 | 查手眼输入方向、板是否松动、时间偏移和法兰定义 |
| 同类物体串号、移动后有残影 | 查掩码传播、背景和物体网格是否重复 | 在遮挡处重新提示，重新融合被污染帧，检查碰撞副本 |
| 规划器一直无解 | 区分起点碰撞、无候选、无 IK、路径超时和框口封闭 | 在空场用相同工具和目标验证可达性，逐件恢复障碍，正式结果必须用完整场景 |
| 规划无碰撞但回放失败 | 同帧叠加两套几何、附着状态、命令与实测轨迹 | 查代理尺寸、工具偏置、时标重采样、控制滞后和目标状态更新 |
| 抓住即滑落或弹飞 | 看指尖接触、夹爪实测开口、惯量、时间步和增益 | 先在已知标准块上隔离问题，再按实测物性修正 |
| 训练收敛但闭环差 | 单条演示重放，逐步比较数据和推理输入 | 查动作错一帧、归一化两次、观测泄漏、动作块延迟与训练分布 |

## 12. Agent 收工、复现与交接

每次运行用 `pass / fail / blocked / not_run` 记录阶段结论，另标 `synthetic / real_calibrated / sim_verified` 等证据范围。只完成官方 demo 时不能标项目阶段通过。失败时保留最小复现和替代路线。每阶段报告写入 `outputs/<run_id>/logs/pN_report.md`。

```markdown
# 阶段报告
- 运行 ID、提交、环境锁、输入和上一阶段状态
- 使用的方法、许可依据、与对照方案的差异
- 工作目录、可复制的完整命令、配置、随机种子
- 产物路径、版本、摘要、结构和语义检查结果
- 验收表，含指标定义、预设目标、实测值、分子分母和证据路径
- 异常样本、最小复现、已尝试的修复与未解决原因
- 人工介入、未经验证的假设、影响范围、下一步和所需最少输入
```

最终在干净环境中做两次复验。

1. **重建到回放**。从新的视频清单、标定观测、机器人和任务配置开始，复现 P0–P4。检查单物体和整桌回放。若没有新采集，只能报告原数据复现与留出布局验证。
2. **数据到策略**。从已记录的演示重建 HDF5，复现训练入口，加载交付权重跑独立 P5 测试。比较事件顺序、物理误差和成功率。涉及随机算法时声明复现容差。

交付 `README.md`、实际可运行的分步命令或编排入口、环境与许可清单、版本化标定结果、仿真场景、控制与任务配置、轨迹与回放证据、演示集、策略权重、指标和阶段报告。无法随包分发的合法外部依赖只给合规取得方式及校验值。最后单列哪些结论已有真实测量支持、哪些仅在仿真中验证、哪些目标尚未达成。
