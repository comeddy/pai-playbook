---
ko_hash: aebda468a077b0d1965f1e375aaf8866c74b8f88
---
# 新消息

_owner: Youngjin · updated: 2026-11 · volatility: 高_

> **L0 TL;DR**: 精选 AWS Physical AI 新文章并连接现有支柱。以下为**原文发布日期**，列表确认日为 **2026-11-04**。实习路径见[工作坊与资料](workshops.md)。

按官方原文摘要，不代表独立复现性能数字。未验证技术候选继续由 [Radar](radar.md)管理。

> **re:Invent 2026（11/30–12/4，拉斯维加斯）**：已从完整场次目录中[挑选](#reinvent-2026) 45 个 Physical AI、仿真、模型训练、数据、边缘、AgentCore 相关场次。

## 近期资料一览

| 发布日期 | 资料 | 关联 |
|---|---|---|
| 2026-12-18 | [面向 Physical AI 感知的视觉-语言模型微调](#vlm-perception) | [P2](pillar-2.md) · [P1](pillar-1.md) |
| 2026-12-16 | [OpenCV AI Competition 2026 获奖作品 —— Graviton 上的视觉处理](#opencv-competition-2026) | [P4](pillar-4.md) |
| 2026-12-16 | [从云端运营机器人 —— AWS 发布 ROS 2 用 IoT Bridge](#iot-bridge-ros2) | [P4](pillar-4.md) · [自主机群运营](#fleet-task-planning) |
| 2026-12-11 | [边缘-云端协同迈向自主实验室 — NVIDIA DAQIRI 与 AWS](#daqiri-autonomous-lab) | [P4](pillar-4.md) |
| 2026-12-09 | [用 3D LiDAR 和 AWS 测量客流](#lidar-foot-traffic) | [P4](pillar-4.md) |
| 2026-12-09 | [AWS Smart Machines —— 用多模态物理智能实现工业设备自主诊断与安全监控](#smart-machines) | [P4](pillar-4.md) · [P5](pillar-5.md) |
| 2026-12-08 | [机器人能力变了,权限却没变?—— 能力变化后的权限复核](#robot-permissions) | [P5](pillar-5.md) · [P4](pillar-4.md) |
| 2026-12-05 | [AWS re:Invent 2026 Physical AI 回顾](#reinvent-2026-recap) | [re:Invent 场次](#reinvent-2026) · [Toolchain](#toolchain) · [Radar](radar.md) |
| 2026-11-30 | [从 VR 遥操作到可扩展的 Physical AI 数据生成](#vr-teleop-data-gen) | [P1](pillar-1.md) · [CloudXR 6](#cloudxr-6) |
| 2026-11-24 | [AWS re:Invent 2026 上的 Physical AI](#reinvent-2026-post) | [re:Invent 场次](#reinvent-2026) |
| 2026-11-20 | [用 Hugging Face LeRobot 在 Amazon SageMaker AI 上训练 VLA 模型](#lerobot-vla-sagemaker) | [P2](pillar-2.md) · [π0](workshops.md#pi0-guide) |
| 2026-11-18 | [在 AWS 上大规模检测 3D LiDAR 点云中的目标](#lidar-object-detection) | [P3](pillar-3.md) · [P1](pillar-1.md) |
| 2026-11-18 | [Physical AI 自主机群运营 —— 为多台机器人分配任务的智能体](#fleet-task-planning) | [P5](pillar-5.md) · [P4](pillar-4.md) |
| 2026-11-13 | [Built in Europe —— 欧洲 500 名 Physical AI 创始人调查](#built-in-europe) | [高管简报](exec.md) |
| 2026-11-12 | [RobCo 的视觉流水线 —— Ray on SageMaker HyperPod](#ray-hyperpod-vision) | [P1](pillar-1.md) · [P2](pillar-2.md) |
| 2026-11-03 | [NVIDIA CloudXR 6 on AWS —— 将数字孪生流式传输到 XR 头显](#cloudxr-6) | [P1](pillar-1.md) · [P3](pillar-3.md) |
| 2026-10-28 | [Archetype AI Newton —— 将工业传感器数据转化为运营智能](#archetype-newton) | [P4](pillar-4.md) · [P5](pillar-5.md) |
| 2026-10-28 | [AWS × RLWRLD —— 为明日的劳动力打造 Physical AI](#aws-rlwrld-workforce) | [Radar](radar.md) · [P2](pillar-2.md) |
| 2026-10-28 | [Visual Asset Management System 2.6 发布](#vams-2-6) | [P3](pillar-3.md) · [P4](pillar-4.md) |
| 2026-10-07 | [AWS Physical AI Toolchain 发布](#toolchain) | [P1](pillar-1.md) · [P2](pillar-2.md) · [P3](pillar-3.md) · [P5](pillar-5.md) · [Radar](radar.md) |
| 2026-10-06 | [3D Gaussian Splatting 行业应用案例](#gaussian-splatting) | [P3](pillar-3.md) · [P4](pillar-4.md) |
| 2026-10-02 | [Isaac Lab on AWS — 从仿真到策略注册](#isaac-lab-aws) | [P3](pillar-3.md) · [Isaac Lab](workshops.md#isaac-lab) |
| 2026-09-28 | [NVIDIA Cosmos 3 on AWS](#cosmos-3) | [P1](pillar-1.md) · [P2](pillar-2.md) · [P3](pillar-3.md) |
| 2026-09-10 | [在 SageMaker HyperPod EKS 上微调 π0](#pi0-hyperpod) | [P2](pillar-2.md) · [π0](workshops.md#pi0-guide) |
| 2026-09-09 | [Telexistence 的 DreamZero 实验](#telexistence-dreamzero) | [P1](pillar-1.md) · [P2](pillar-2.md) · [P4](pillar-4.md) |
| 2026-08-12 | [Luminous Robotics：太阳能板安装 AI](#luminous) | [P3](pillar-3.md) · [P4](pillar-4.md) |
| 2026-08-10 | [WIRobotics：人形机器人工具使用学习](#wirobotics) | [P2](pillar-2.md) · [P4](pillar-4.md) |
| 2026-07-31 | [OpenUSD 与 SDMA 工业数字孪生实现](#openusd) | [P3](pillar-3.md) · [OpenUSD](workshops.md#spatial) |
| 2026-07-17 | [Edge Impulse 与 AWS — 结合边缘推理与云端智能](#edge-impulse-aws) | [P4](pillar-4.md) · [P5](pillar-5.md) |
| 2026-07-15 | [Config：机器人训练数据增强](#config) | [P1](pillar-1.md) |

## 面向 Physical AI 感知的视觉-语言模型微调 { #vlm-perception }

**发布日期：2026-12-18 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/fine-tuning-vision-language-models-to-power-physical-ai-perception/) `[4]` · ⏳ 待原文核对（自动扫描 2026-12-23）**

原题为 "Fine-Tuning Vision-Language Models to Power Physical AI Perception"，从标题看，讨论用于 Physical AI 感知环节的 VLM[^vlm] 微调。

**阅读时需确认的范围**：本次会话未读到正文，仅从仓库的自动监控 issue（#41，订阅源比对结果）确认了标题、发布日期和 URL。所用模型、AWS 服务、数据、代码是否公开及性能数据均未确认，向客户转述前必须阅读原文。🔗 链接未验证（egress）。

**下一步行动**：核对原文后与 P2 微调、P1 数据准备关联 —— [P2](pillar-2.md) · [P1](pillar-1.md)。

## OpenCV AI Competition 2026 获奖作品 —— Graviton 上的视觉处理 { #opencv-competition-2026 }

**发布日期：2026-12-16 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/opencv-ai-competition-2026-winners-see-real-gains-with-graviton-on-aws/) `[4]` · ⏳ 待原文核对（自动扫描 2026-12-23）**

介绍 AWS 赞助的 OpenCV AI Competition 2026 获奖作品（原题 "OpenCV AI Competition 2026 winners see real gains with Graviton on AWS"）。据 [OpenCV 官方获奖公告](https://opencv.org/the-winners-of-opencv-ai-competition-2026/)，参赛作品共 522 件，大奖作品 Thalweg 运行在 AWS Graviton 与 COOL（Cloud-Optimized OpenCV Library）上。

**阅读时需确认的范围**：这是竞赛结果介绍文章，不是参考架构，也不是机器人实机验证。本次会话未读到 AWS 文章正文，支撑标题中 "real gains" 的数据与测量条件未确认。上述作品数与获奖信息来自 OpenCV 公告页的搜索结果。🔗 链接未验证（egress）。

**下一步行动**：评估边缘或基于 Arm 的视觉预处理成本时参考 —— [P4](pillar-4.md)。

## 从云端运营机器人 —— AWS 发布 ROS 2 用 IoT Bridge { #iot-bridge-ros2 }

**发布日期：2026-12-16 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/operate-your-robots-from-the-cloud-with-iot-bridge-for-ros-2-on-aws/) `[4]` · ⏳ 待原文核对（自动扫描 2026-12-21）**

介绍将 ROS 2[^ros] 机器人与 Physical AI 设备连接到 AWS IoT 的新开源 ROS 2 包 "IoT Bridge for ROS 2 on AWS"。它由若干桥接节点组成，把话题映射到 AWS IoT Core（MQTT）、参数映射到设备影子、服务映射到命令、动作映射到 AWS IoT Jobs；默认拒绝所有云端访问，需要通过允许列表自行配置暴露范围。既可作为 AWS IoT Greengrass 组件运行，也可在没有 Greengrass 运行时的情况下作为独立传输层运行，原文建议摄像头图像、点云等大流量数据改用单独的 ROS bag 上传器。

**阅读时请确认的范围**：AWS 官方技术发布文章（以包·架构介绍为主）。"开源"这一描述是原文自身的表述；本次会话因 aws.amazon.com、github.com 整体不可达（受本会话网络策略限制）而未能直接访问原文或代码仓库，无法确认仓库的确切路径或许可证 —— 是否真为公开仓库、具体路径与许可证为何，需要负责人核对原文。本次会话获得的资料中没有给出实测延迟·吞吐量基准或客户生产部署案例，因此不臆造 —— 这是参考包介绍，不是实测性能报告。🔗 本次会话因全局 egress 被阻断（无法连接 aws.amazon.com·github.com）而无法直接核对原文及链接 200 状态，改以 WebSearch 交叉确认 —— 链接未验证（egress）。

**下一步**：P4 边缘机器人连接·机群运营 · 与现有"Physical AI 自主机群运营"模式相连 — [P4](pillar-4.md) · [自主机群运营](#fleet-task-planning)。

## 边缘-云端协同迈向自主实验室 — NVIDIA DAQIRI 与 AWS { #daqiri-autonomous-lab }

**发布日期: 2026-12-11 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/) `[4]` · ⏳ 原文核对待定（自动扫描 2026-12-15）**

介绍了一个两层循环：NVIDIA DAQIRI 在边缘实时处理光谱数据，仅将标记的异常上传至 AWS 进行重新训练，再把更新后的模型下发回边缘。边缘硬件为运行 DAQIRI 与 PyTorch 容器的 NVIDIA DGX Spark，边缘端不持有 AWS 凭证、仅通过隧道访问 AWS，较大规模或重复性训练交给 Amazon SageMaker AI 训练作业处理。原文将此称为迈向完全自主实验室的"第一步"。

**阅读时需确认的范围**: 这是 AWS 与 NVIDIA 联合撰写的技术文章（以架构说明为主）。本次会话（aws.amazon.com 全局不可达）未能确认是否存在公开代码仓库 —— 需要 owner 核对原文。"迈向自主实验室的第一步"是原文自身的表述；本次会话获取的资料中没有真实实验室运行的吞吐量/准确率数据或客户生产案例，因此不编造相关数字。应将边缘-云端分离设计声称的延迟/成本优势视为设计理由，而非实测基准。🔗 本次会话遭遇全局 egress 阻断（aws.amazon.com DNS/连接不可达，curl HTTP 000），无法直接访问原文或做 200 校验 —— 改用 WebSearch 交叉核实。链接未验证（egress）。

**下一步行动**: P4 边缘推理/重训练循环 — [P4](pillar-4.md)。

## 用 3D LiDAR 和 AWS 测量客流 { #lidar-foot-traffic }

**发布日期：2026-12-09 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/measuring-foot-traffic-with-3d-lidar-and-aws/) `[4]` · ⏳ 待原文核对（自动扫描 2026-12-22）**

讲解将 3D LiDAR 连接到 Raspberry Pi 或 NVIDIA Jetson 等边缘设备，在现场处理点云，仅把匿名化的 2D 位置轨迹经 AWS IoT Core → Amazon Data Firehose → Amazon S3 发送，用于分析动线、占用与停留时间。

**阅读时请确认的范围**：AWS 官方技术文章。原文案例是在会议展位制作的原型，而非门店。基于规则与阈值，在遮挡·密集场景下可能较弱，离开区域后返回的人会被计为新访问。未确认到公开代码仓库。本次仅通过搜索结果确认。🔗 链接未验证（egress）。

**下一步**：P4 边缘感知 → 云端汇总模式参考 — [P4](pillar-4.md)。

## AWS Smart Machines —— 用多模态物理智能实现工业设备自主诊断与安全监控 { #smart-machines }

**发布日期: 2026-12-09 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/aws-smart-machines-autonomous-diagnosis-for-industrial-fleets/) `[4]` · ⏳ 原文核对待定（自动扫描 2026-12-15）**

介绍参考架构 "AWS Smart Machines"，为建筑/工业设备（演示规模为 20 台挖掘机）增加基于传感器与视觉的自主诊断和实时安全监控。AWS IoT Core 与 IoT SiteWise 采集遥测数据；一旦触发阈值，基于 Strands Agents（运行于 Amazon Bedrock AgentCore）构建的诊断代理会汇总 SiteWise 遥测、DynamoDB 维护记录以及 Bedrock Knowledge Bases 中的手册内容，给出根因判断，再由语音代理通过电话转达给现场技术人员。文章将其定位为开源参考实现（aws-samples），供其他设备制造商改造使用。

**阅读时需确认的范围**: 这是 AWS 官方参考架构/演示文章。20 台挖掘机是演示规模环境,并非真实客户机队运营 —— 本次会话获取的资料中没有误报率、诊断准确率、技术人员现场验证时长等实测指标，因此不编造相关数字。已确认存在开源示例仓库（aws-samples/sample-smart-machines-physical-hybrid-ai），但其许可证与代码细节本次会话（全局 egress 阻断）未能直接核实 —— 需要 owner 核对原文。🔗 本次会话遭遇 aws.amazon.com 全局不可达（curl HTTP 000，WebFetch ENOTFOUND），无法直接访问原文或做 200 校验 —— 改用 WebSearch 交叉核实。链接未验证（egress）。

**下一步行动**: P4 边缘部署·现场机队运营 · P5 智能体编排（Bedrock AgentCore） — [P4](pillar-4.md) · [P5](pillar-5.md)。

## 机器人能力变了,权限却没变?—— 能力变化后的权限复核 { #robot-permissions }

**发布日期: 2026-12-08 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/when-robot-capabilities-change-but-permissions-dont/) `[4]` · ⏳ 原文核对待定（自动扫描 2026-12-15）**

探讨这样一个问题：当机器人模型更新后开始完成此前失败的任务（例如打开抽屉）时，即使硬件、操作员和权限规则都没有变化,机器人实际能做的事（capability）也可能已经扩大。文章套用 AWS Well-Architected 的威胁建模指南（工作负载变化时应重新审视威胁模型），为机器人/安全团队给出一套五步复核流程，用于在模型更新后检查新能力是否仍在操作员的授权范围内，并记录是否放行的决定。举例的检查项之一是物体识别白名单（考虑到模型对物体的识别结果可能改变，需要做误识别与模糊匹配的测试）。

**阅读时需确认的范围**: 这是 AWS 官方治理/安全模式文章,以复核流程为主,而非代码示例。文中没有具体客户事故或实测数据 —— 这是一篇通用原则与流程说明文章，不是针对某次具体部署的实测报告。本次会话获取的资料未能完整确认五个复核步骤的全部细节以及与 AWS 服务的具体衔接方式（例如 IAM/AgentCore 权限如何配置）—— 需要 owner 核对原文。🔗 本次会话遭遇 aws.amazon.com 全局不可达（curl HTTP 000，WebFetch ENOTFOUND），无法直接访问原文或做 200 校验 —— 改用 WebSearch 交叉核实。链接未验证（egress）。

**下一步行动**: P5 智能体治理·安全 · P4 现场部署权限管理 — [P5](pillar-5.md) · [P4](pillar-4.md)。

## AWS re:Invent 2026 Physical AI 回顾 { #reinvent-2026-recap }

**发布日期: 2026-12-05 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/physical-ai-at-aws-reinvent-2026-the-recap/) `[4]` · ⏳ 待原文核对 (自动扫描 2026-12-09)**

这是 re:Invent 2026（11/30–12/4）结束后发布的官方回顾文章，总结了 Physical AI 相关的发布、场次与展示。文章回顾了以 AWS Physical AI Toolchain（2026-10 发布）为核心的 40 多场相关场次，以及包括 RLWRLD 在内的初创企业展示，并介绍了与 MassRobotics、NVIDIA 共同举办的 Physical AI Fellowship 第三期申请（2026-11-30 开放申请，2027-01-29 截止）。报道还引用 CEO Matt Garman 的发言，称 AWS 计划在未来两年再投入 200 万颗 NVIDIA GPU 用于 Physical AI 的扩展。

**阅读时需确认的范围**：这是一篇官方活动回顾文章（以场次·展示总结为主）。"再投入 200 万颗 GPU"的数字来自引用 CEO 发言的报道，本次会话获取的资料中没有具体的部署时间表或工作负载占比，因此不在此处杜撰——应将其读作管理层的前瞻性发言，而非实测数据。Physical AI Fellowship 申请是通过 MassRobotics 网站开放的公开项目；文中提到的 AWS Forward Deployed Engineering 据悉仅通过客户团队提供，并非公开自助服务。初创企业展示中的演示性能数字均为厂商自行展示，并非独立验证。本次会话因全局 egress 阻断（curl HTTP 000，WebFetch aws.amazon.com ENOTFOUND）无法直接访问原文，改用 WebSearch 交叉核实——发布日期按活动结束日（12/4）之后推测，确切日期与具体数字需 owner 核对原文确认。🔗 链接未验证（egress）。

**下一步**：与现有的 [re:Invent 2026 场次列表](#reinvent-2026) · [AWS Physical AI Toolchain](#toolchain) · [Radar](radar.md) 中的 Trainium3/Odyssey 条目相互参照。

## 从 VR 遥操作到可扩展的 Physical AI 数据生成 { #vr-teleop-data-gen }

**发布日期: 2026-11-30 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/from-vr-teleoperation-to-scalable-physical-ai-data-generation/) `[4]` · ⏳ 待与原文对照（自动扫描 2026-12-04）**

作者 Mona Fathollahi 是 AWS PACE 团队的 Solutions Prototyper。文章介绍了一个将"机器人交互采集"与"视觉渲染"分离、以降低机器人示范（遥操作）数据采集成本的两阶段流程。第一阶段是基于 VR 的示范采集：Python 遥操作桥读取物理主控臂（leader arm）的关节角度并流式传输到 Unity。第二阶段是在 AWS 上的可扩展渲染：将 Unity 搭建的虚拟工作空间在 Blender 中重建后，再渲染录制的片段。所有实验均使用 us-west-2 区域的 EC2 g5.xlarge 实例。

**阅读时需确认的范围**：官方 AWS 技术文章（以架构·流程说明为主）。本次会话（全局 egress 阻断，无法直接访问 aws.amazon.com）未能确认代码是公开仓库还是仅限客户团队路径——需要 owner 核对原文确认。渲染成本、吞吐量、数据采集速度的具体数字未出现在本次会话获取的搜索摘要中，因此不在此处杜撰。文章描述的是 Unity·Blender 上的示范采集·渲染流程，不涉及用该数据训练出的策略在实机上的成功率，也没有客户生产案例。🔗 本次会话因全局 egress 阻断（curl HTTP 000，WebFetch aws.amazon.com ENOTFOUND）无法直接访问原文或做 curl 200 验证，改用 WebSearch 交叉核实——链接未验证（egress）。

**下一步行动**：P1 数据采集·生成 · 与现有 CloudXR 6 遥操作条目相连 — [P1](pillar-1.md) · [CloudXR 6](#cloudxr-6)。

## AWS re:Invent 2026 上的 Physical AI { #reinvent-2026-post }

**发布日期: 2026-11-24 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/physical-ai-at-aws-reinvent-2026/) `[4]` · ⏳ 待核对原文 (自动扫描 2026-11-29)**

AWS Physical AI、机器人与自主系统专家组织（WWSO）发布的活动预告文章，介绍其在 re:Invent 2026（11/30–12/4，拉斯维加斯）现场的场次、动手实践工作坊、chalk talk 与现场演示。文章还涵盖场次目录之外的展会内容：Expo 展区的 Physical AI Showcase（自主移动机器人、实时数字孪生、延迟低于 100ms 的边缘设备、创业公司展示）、AI League 展位的机器人动手演示，以及建筑·房地产行业的专题讨论与圆桌会议。

**阅读时需确认的范围**: 这是一篇活动前的预告文章——原文自己说明场次编号、时间与地点可能变动，需以现场官方目录为准再次确认。本页已有的 [re:Invent 2026 场次列表](#reinvent-2026) 是从完整活动目录中逐一挑选出的详细表格，而这篇文章是 AWS Physical AI 团队自己策划的现场内容（Expo 展示、展位演示、行业圆桌等目录中没有的部分）——两者并不重复。文中没有给出实测性能数字或客户生产案例。本次会话因全局 egress 封锁无法直接访问 aws.amazon.com 原文，通过搜索引擎摘要（作者 Dario Macagnano，2026-11-24）交叉确认——仍需 owner 核对原文。

**下一步行动**: 与现有的 [re:Invent 2026 场次列表](#reinvent-2026) 一并参考。

## 用 Hugging Face LeRobot 在 Amazon SageMaker AI 上训练 VLA 模型 { #lerobot-vla-sagemaker }

**发布日期：2026-11-20 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/train-vla-models-with-hugging-face-lerobot-on-amazon-sagemaker-ai/) `[4]` · ⏳ 待原文核对（自动扫描 2026-11-28）**

介绍了用 Hugging Face LeRobot 框架在 Amazon SageMaker AI 上对 VLA[^vla] 策略进行后训练的参考方案。一个容器镜像（AWS PyTorch DLC 2.10 + LeRobot 0.6.1）和一个入口脚本同时支持 SageMaker Training Jobs（单/多 GPU、EFA、托管 Spot、断点续训）与 SageMaker HyperPod EKS（Kubeflow PyTorchJob）两条路径，并提供 NVIDIA GR00T N1.7、π0.5、ACT 的预设配置。代码公开在 [aws-samples/generative-ai-on-amazon-sagemaker](https://github.com/aws-samples/generative-ai-on-amazon-sagemaker/tree/main/examples/lerobot-vla-training-sagemaker) 仓库（配套 PR 已于 2026-11-17 合并）。

**阅读时请确认的范围**：这是一篇官方 AWS 参考指南（以架构·代码为主），公开 GitHub 仓库，并非仅限客户团队的内部路径。文中说明 GR00T·π0.5 骨干需要获得授权的 Hugging Face 令牌，ACT 则不需要。文中未给出真实客户生产部署案例或实机成功率数据——这是一篇训练流水线指南，不是性能基准测试文章。本次会话因全局 egress 封锁无法直接访问原文，发布日期按搜索引擎索引时点推测（约 2026-11-20 前后；配套 GitHub PR 已于 2026-11-17 合并）——确切日期需 owner 对照原文确认。

**下一步行动**：P2 模型训练 · π0 工作坊阅读路径 —— [P2](pillar-2.md) · [π0](workshops.md#pi0-guide)。

## 在 AWS 上大规模检测 3D LiDAR 点云中的目标 { #lidar-object-detection }

**发布日期：2026-11-18 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/detect-objects-in-3d-lidar-point-clouds-at-scale-on-aws/) `[4]` · ⏳ 待原文核对（自动扫描 2026-12-22）**

介绍一条事件驱动管道：上传 E57、LAS/LAZ、PLY、KITTI 格式的大型扫描数据后，按场景密度分块并执行 3D 目标检测与分割。在 Amazon EKS 上用 KEDA 扩缩 CPU·GPU 工作节点，并使用 S3、DynamoDB 与 Cognito。

**阅读时请确认的范围**：AWS 官方技术文章。文中给出公开示例仓库（aws-samples/sample-point-cloud-object-detection-on-aws）—— 仅通过搜索确认其存在，许可证未确认。这是处理扫描数据的管道，并非对机器人实时感知性能的验证。本次仅通过搜索结果确认。🔗 链接未验证（egress）。

**下一步**：P3 数字孪生中基于扫描的场景构建·P1 3D 数据标注的候选 — [P3](pillar-3.md) · [P1](pillar-1.md)。

## Physical AI 自主机群运营 —— 为多台机器人分配任务的智能体 { #fleet-task-planning }

**发布日期: 2026-11-18 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/physical-ai-for-autonomous-fleet-operations-multi-robot-task-planning-on-aws/) `[4]` · ⏳ 待原文核对 (自动扫描 2026-11-22)**

介绍一种运行在 Amazon Bedrock AgentCore Runtime 上的规划智能体模式：接收自然语言目标后，决定由哪台机器人执行哪项任务。现场按区域（zone）划分，规划器只把任务分配给对应区域的机器人，每个技能执行后都有验证步骤。若机器人无响应，其结果被视为"未知"，任务会重新分配给同区域的其他机器人或报告为未完成；人工操作员可通过签名命令绕过规划器直接批准或恢复作业。该模式通过 AWS IoT Core 与机器人通信，并被描述为架设在现有机群管理系统之上。

**阅读时需确认的范围**：AWS 官方技术模式文章（以架构·代码示例为主）。原文未给出实际客户生产部署案例或实测延迟·成功率数据 —— 这是参考模式说明，不是经过验证的部署案例。该文似乎是此前"Strands Agents·Bedrock AgentCore·NVIDIA GR00T·Hugging Face LeRobot"边缘到云文章（AWS Open Source Blog）的后续模式。本次运行（全局 egress 封锁）未能确认是否存在公开代码仓库 —— 需 owner 对照原文确认。

**下一步行动**：P5 智能体编排 · P4 现场机群运营 —— [P5](pillar-5.md) · [P4](pillar-4.md)。

## Built in Europe —— 欧洲 500 名 Physical AI 创始人调查 { #built-in-europe }

**发布日期: 2026-11-13 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/built-in-europe-what-500-founders-tell-us-about-scaling-physical-ai/) `[4]` · ⏳ 待原文核对 (自动扫描 2026-11-22)**

介绍 AWS Startups 与 Strand Partners 联合推出的报告，基于对欧洲七个市场（英国·法国·DACH·北欧·比荷卢·南欧等）500 名 Physical AI 创业公司创始人与高管的调查，并辅以投资者·企业买家·AWS 专家访谈。51% 的受访者已将技术投入商业部署（14% 达到规模化），73% 全部或部分在云端训练，71% 认为仿真与合成数据至关重要。受访者提到的剩余制约包括多模态数据管道管理（64%）、大规模仿真与训练算力成本（58%）、边缘延迟（57%）以及冗长的企业采购周期；文章将 AWS Physical AI Toolchain 定位为对这些缺口的回应。

**阅读时需确认的范围**：这是 AWS Startups 主导的调查类市场报告，不是技术架构文章。51%·73%·71% 等数据均为 AWS·Strand Partners 自行调查所得的受访者统计，不是独立实测 —— 原文未说明受访者选取方式或潜在样本偏差。完整报告以可下载的 PDF 公开，不是账户团队专属渠道。

**下一步行动**：供欧洲客户对话·市场背景参考 —— [高管简报](exec.md)。

## RobCo 的视觉流水线 —— Ray on SageMaker HyperPod { #ray-hyperpod-vision }

**发布日期: 2026-11-12 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/scaling-physical-ai-vision-pipelines-with-ray-on-amazon-sagemaker-hyperpod/) `[4]` · ⏳ 待原文核对 (自动扫描 2026-11-22)**

介绍慕尼黑的自主工业机器人公司 RobCo 如何用 Amazon SageMaker HyperPod 上的 Ray 扩展其机器人计算机视觉训练流水线。Ray 集群由 Amazon EKS 编排，Karpenter 针对 CPU·GPU 混合负载自动扩缩容。

**阅读时需确认的范围**：客户案例介绍文章。原文是否给出具体的吞吐量或成本改善数据需 owner 对照原文确认 —— 本次运行仅查看了搜索摘要。该文聚焦视觉数据处理·训练流水线，不涉及实机机器人部署成果。

**下一步行动**：P1 数据管道 · P2 分布式训练 —— [P1](pillar-1.md) · [P2](pillar-2.md)。

## NVIDIA CloudXR 6 on AWS —— 将数字孪生流式传输到 XR 头显 { #cloudxr-6 }

**发布日期: 2026-11-03 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/streaming-physical-ai-digital-twins-and-immersive-experiences-to-xr-headsets-with-nvidia-cloudxr-6-on-aws/) `[4]` · ⏳ 待 owner 原文核对 (本地会话 2026-11-04 已读 RSS 全文)**

介绍在 Amazon EC2 GPU 实例上运行 NVIDIA CloudXR 6 的 AWS 示例（[aws-samples/sample-cloudxr6-on-aws](https://github.com/aws-samples/sample-cloudxr6-on-aws)）。CloudXR 6 可将 GPU 渲染的 OpenXR 内容流式传输到轻量 XR 头显。Physical AI 方面的用途包括数字孪生[^dtwin]评审、仿真场景验证，以及在仿真中通过遥操作采集策略训练用演示数据；文中还提到 NVIDIA Isaac GR00T 端到端工作流中的 Isaac Sim XR 遥操作示例。架构为 CloudFront（入口与 CloudXR.js Web 客户端）→ ECS Fargate 信令代理（Cognito 认证、DynamoDB 实例注册表）→ Local Zone 或区域中的 EC2 GPU 池，媒体流在头显与 GPU 实例之间通过 UDP 直接传输。客户端支持 Apple Vision Pro（原生）和 Meta Quest·Pico（浏览器 WebRTC）两条路径。

**阅读时需确认的范围**: AWS 示例发布文章（架构与部署指南）。延迟数据来自 AWS 自身的一次测试 —— 洛杉矶 Local Zone 的 g7e 实例向同在洛杉矶的 Meta Quest 3 推流，约 90 FPS，pose-to-render 延迟[^p2r]约 35 ms（网络往返约 8–9 ms），高于 NVIDIA 目标值（20–30 ms）、低于上限（100 ms）。若要在韩国复现，需另行确认首尔区域或邻近 Local Zone 的 GPU 实例可用性并实测延迟。文中没有客户生产案例。

**下一步**: P1 遥操作数据采集 · P3 数字孪生评审 — [P1](pillar-1.md) · [P3](pillar-3.md).

## Archetype AI Newton —— 将工业传感器数据转化为运营智能 { #archetype-newton }

**发布日期: 2026-10-28 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/industrial-sensor-data-to-operational-intelligence-with-archetype-ai-on-aws/) `[4]` · ⏳ 待 owner 原文核对 (本地会话 2026-11-04 已读 RSS 全文)**

介绍将 Archetype AI 的物理世界模型 Newton 部署到 AWS，从振动·压力·温度·电流·雷达·视频等多模态传感器信号中进行异常检测、运行状态监控和作业验证的合作伙伴文章。Newton 为 80 亿（8B）参数模型，可蒸馏为面向边缘的 8,500 万（85M）参数模型。平台从 [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-pjqoobj6vnbhm) 部署到客户账户中的专用 VPC，运行在 Amazon EKS（CPU·GPU 节点组）以及 S3·Aurora PostgreSQL·ElastiCache 之上。边缘代理部署到本地和工业边缘硬件，可选用 AWS IoT Greengrass·Outposts；云端采集路径为 IoT Core·Kinesis Data Streams·MSK。

**阅读时需确认的范围**: 合作伙伴（Archetype AI）解决方案介绍文章。所有性能数据均为厂商自报，并非独立实测 —— 泵状态检测"最高 90% 准确率（少量标注样本）"、齿轮箱故障检测"99% 准确率·比传统方式部署快 80%"、施工现场 12,000 小时视频分析案例，均未给出客户名称。"无需针对任务训练即可使用（zero-shot）"同样是厂商说法。它是工业设备传感器解读模型而非机器人策略，因此更贴近本手册的边缘运维·监控方向，而非机器人训练方向。

**下一步**: P4 边缘部署（Greengrass·Outposts）· P5 运维监控 — [P4](pillar-4.md) · [P5](pillar-5.md).

## AWS × RLWRLD —— 为明日的劳动力打造 Physical AI { #aws-rlwrld-workforce }

**发布日期: 2026-10-28 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/aws-rlwrld-building-the-workforce-of-tomorrow-with-physical-ai/) `[4]` · ⏳ 待原文核对 (自动扫描 2026-11-02)**

AWS 与 RLWRLD 合作系列的第二篇文章，是 2026-06-22 第一篇（"Putting Dexterous Robots to Work"）的后续。文章介绍 RLWRLD 已成为 AWS Validated Partner，并在 AWS Marketplace 上架两款产品，还涉及针对劳动力短缺场景（搬箱子、商品拣选、货架补货）的 PoC 计划，以及通过 AWS Physical AI 路演形成的客户管道。文章还引用了 RLDX-1 以约 20% 的训练算力达到与领先基础模型相当性能的说法。

**阅读范围**: AWS·RLWRLD 官方合作系列文章（客户合作介绍性质）。"AWS Validated Partner"与 Marketplace 上架是合作伙伴项目身份，不是实际部署成果。搬箱子·商品拣选·货架补货 PoC 在原文中描述为"计划"（planned）阶段，并非已投入实际运行。"约 20% 算力达到相当性能"的说法引用了 RLWRLD 自家技术博客，属于厂商自行表述，与 Radar 中 RLDX-1 条目已有的自行公布基准性质相同——不是独立实测。本次会话因全局 egress 封锁无法直接访问 aws.amazon.com 原文，改用多条独立搜索结果（标题·日期·核心表述一致）交叉核对——具体数字仍需 owner 对照原文确认。

**后续行动**: 连接现有 RLDX-1 Radar 条目 · P2 模型训练 — [Radar](radar.md) · [P2](pillar-2.md).

## Visual Asset Management System 2.6 发布 { #vams-2-6 }

**发布日期: 2026-10-28 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/visual-asset-management-system-2-6-release/) `[4]` · ⏳ 待原文核对 (自动扫描 2026-11-02)**

VAMS 是 AWS Physical AI·PACE 团队打造的开源 3D/空间资产管理加速器，2.6 被称为自 2.0（2024-06）以来"最大的一次更新"。本次重新设计了编排层，新增多文件·多资产执行、全局执行视图、上传触发自动工作流，并加入 AWS European Sovereign Cloud 部署模板、Amazon Cognito OIDC 联合登录、更细粒度的 IAM 角色定制、默认拦截型 WAF，以及资产生命周期·逐版本变更历史等溯源追踪功能。演示内容包括语义搜索、浏览器内 SuperSplat（高斯泼溅[^3dgs]）编辑器、IFC BIM 查看器、地理空间地图搜索，以及 NVIDIA Cosmos text-to-world 工作流。代码在 [GitHub awslabs/visual-asset-management-system](https://github.com/awslabs/visual-asset-management-system) 开源。

**阅读范围**: 官方开源方案更新文章。"自 2.0 以来最大的更新"是 AWS 自己的说法，文章未给出实际客户生产环境采用成果或性能数字。这是公开仓库，不是客户团队专属路径——任何人都能从 GitHub 获取。本次会话因全局 egress 封锁无法直接访问 aws.amazon.com 原文，改用搜索结果片段与 GitHub 发布标签（2.6.0 于 2026-09-11 至 2.6.6 于 2026-10-30）交叉核对——发布日期（2026-10-28）同样以搜索结果片段为准，需 owner 对照原文确认。

**后续行动**: P3 数字孪生与场景重建 · P4 real-to-sim 候选 — [P3](pillar-3.md) · [P4](pillar-4.md).

## AWS Physical AI Toolchain 发布 { #toolchain }

**发布日期: 2026-10-07 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/introducing-aws-physical-ai-toolchain/) `[3]`**

在 AWS 上运行从数据采集、合成数据、训练、仿真验证到边缘部署的 Physical AI 开发周期的参考架构、IaC 与部署自动化集合。它将 NVIDIA GR00T（VLA 训练）、Isaac Sim、Isaac Lab、Cosmos、OSMO 连接到 S3、EKS、AWS Batch、SageMaker、EC2、IoT Greengrass（Jetson 部署），每个组件对应一个 Terraform 模块，可逐个引入。数据使用 Zarr→LeRobot，边缘使用 ONNX、ROS 2 等开放格式。代码：[aws-samples 仓库](https://github.com/aws-samples/sample-the-physical-ai-toolchain-on-aws)。

**阅读范围**: 官方参考架构。文章自述提供的是"基础设施模式，而非完成的机器人行为"。GR00T 示例使用 27 条 UR3 pick-and-place 演示，用于确认能否运行；"数小时而非数周"是 AWS 方面的说法。需要 GPU 配额（SageMaker 与 EC2）、NGC API 密钥和 Hugging Face 令牌，实验后须执行清理（tear down）以停止计费。

**后续行动**: 先引入一个瓶颈环节 — P1 数据 · P2 训练 · P3 仿真 · P5 编排（Strands 智能体层）· Radar 队列条目 — [P1](pillar-1.md) · [P2](pillar-2.md) · [P3](pillar-3.md) · [P5](pillar-5.md) · [Radar](radar.md).

## 3D Gaussian Splatting 行业应用案例 { #gaussian-splatting }

**发布日期: 2026-10-06 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/3d-gaussian-splatting-in-practice-industry-use-cases/) `[3]`**

介绍用开源 Splat Toolbox（[AWS Solutions Library 指导方案](https://github.com/aws-solutions-library-samples/guidance-for-open-source-3d-reconstruction-toolbox-for-gaussian-splats-on-aws)）处理 3DGS（由照片和视频生成写实 3D 场景）的五阶段流水线（输入→预处理→重建→训练→后处理），以及在媒体、机器人、建筑、制造、房地产中的应用。使用 Step Functions、Lambda、AWS Batch/ECS 与 EC2 Spot。

**阅读范围**: 行业应用概述。机器人部分（合成训练数据、缩小 sim-to-real 差距、路径规划）是应用方向说明，没有策略性能实测。目前产出为静态 3D，4D（时间轴）资产在路线图上。"最高节省 50%"是 Spot 与按需计算价格的比较。

**后续行动**: P3 数字孪生与场景重建 · P4 real-to-sim 候选 — [P3](pillar-3.md) · [P4](pillar-4.md).

## Isaac Lab on AWS — 从仿真到策略注册 { #isaac-lab-aws }

**发布日期: 2026-10-02 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/isaac-lab-on-aws-from-simulation-to-registered-policy/) `[3]`**

一个 AWS CDK 解决方案，一次性部署预装 Isaac Sim 5.1.0、Isaac Lab v2.3.2、NVIDIA 驱动和 Amazon DCV 的黄金 AMI，单用户 Instance 模式与多用户 Fleet 模式（Cognito MFA、自动扩展），以及 SageMaker 训练任务与托管 MLflow 模型注册表。在桌面上构建的项目无需重建镜像即可提交为训练任务，训练出的策略会自动注册到 MLflow。示例包括 SO-ARM101 RL、SO-ARM101 遥操作数据采集和 Unitree H1 行走三种。

**阅读范围**: 不是公开仓库 — 按文章所述**通过 AWS 客户团队提供**。注册表只记录和标注策略，不负责服务部署，部署对接需团队自行构建。如需公开实习，请使用单独的 Isaac Lab 工作坊。

**后续行动**: P3 仿真 · 公开工作坊 [Isaac Lab](workshops.md#isaac-lab) — [P3](pillar-3.md).

## NVIDIA Cosmos 3 on AWS { #cosmos-3 }

**发布日期: 2026-09-28 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/nvidia-cosmos-3-on-aws-omnimodal-world-models-for-physical-ai/) `[3]`**

Cosmos 3（2026-05 发布）把此前的 Predict、Transfer、Reason 三个模型合并为一个 Mixture-of-Transformers 模型，一次推理即可同时输出场景理解、未来视频（WFM[^wfm]）和机器人动作轨迹（WAM[^wam]）。规模为 Super 64B、Nano 16B、Edge 4B。AWS 方面给出了从数据整理（Batch）、HyperPod 后训练、EKS+NIM 或 SageMaker JumpStart 推理到经 Greengrass 部署至 Jetson 边缘的参考架构及实例建议。

**阅读范围**: "首个完全开放的全模态模型"是 NVIDIA 的说法。完整检查点按 BF16 测试，文章自身也要求在给出各实例性能结论前先验证运行时配置。动作输出不能作为实机任务成功的依据。

**后续行动**: P1 合成数据 · P2 模型训练 · P3 仿真 — [P1](pillar-1.md) · [P2](pillar-2.md) · [P3](pillar-3.md).

## 在 SageMaker HyperPod EKS 上微调 π0 { #pi0-hyperpod }

**发布日期: 2026-09-10 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/fine-tuning-%CF%800-pi-zero-for-robotic-manipulation-on-amazon-sagemaker-hyperpod-eks/) `[3]`**

介绍使用 DROID、LIBERO 的 π0 VLA 训练评估，连接 HyperPod EKS、FSx for Lustre 与训练任务配置。

**阅读范围**: 官方实现指南。报告的评估为 n=5 open-loop[^openloop]，不是实机任务成功率。正文中的代码链接返回 404——代码未合并，仍在[未合并 PR #1174](https://github.com/awslabs/awsome-distributed-ai/pull/1174)中（2026-10-14 确认），先阅读正文。

**后续行动**: P2 训练 · π0 阅读路径 — [P2](pillar-2.md) · [π0](workshops.md#pi0-guide).

## Telexistence 的 DreamZero 实验 { #telexistence-dreamzero }

**发布日期: 2026-09-09 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/bringing-a-frontier-world-model-to-the-convenience-store-inside-telexistences-dreamzero-experiment-on-aws/) `[3]`**

介绍零售机器人数据转换清洗、DreamZero 适配及仿真/实机评估，是使用 EC2、S3 的客户合作实验。

**阅读范围**: 客户实验/PoC。区分既有零售机器人运营实绩与 DreamZero 实验结果。

**后续行动**: P1 数据 · P2 训练 · P4 评估 — [P1](pillar-1.md) · [P2](pillar-2.md) · [P4](pillar-4.md).

## Luminous Robotics：太阳能板安装 AI { #luminous }

**发布日期: 2026-08-12 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/teaching-robots-to-see-how-luminous-robotics-is-accelerating-energy-infrastructure-construction-with-vision-action-ai/) `[3]`**

探索减少太阳能板放置时人工确认的视觉策略，采用 Isaac Sim 数据及 EC2、S3 学习流程。

**阅读范围**: 客户技术案例。区分仿真/离线评估与现场部署范围。

**后续行动**: P3 仿真 · P4 Sim-to-Real — [P3](pillar-3.md) · [P4](pillar-4.md).

## WIRobotics：人形机器人工具使用学习 { #wirobotics }

**发布日期: 2026-08-10 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/how-wirobotics-is-teaching-humanoid-robots-to-use-human-tools-with-aws-and-nvidia/) `[3]`**

韩国机器人企业的电钻操作学习项目，介绍如何在 AWS、NVIDIA 合作中连接数据质量、训练配置和实机评估。

**阅读范围**: 客户合作案例。特定工具任务的观察结果不代表通用人形机器人能力。

**后续行动**: P2 训练 · P4 实机评估 — [P2](pillar-2.md) · [P4](pillar-4.md).

## OpenUSD 与 SDMA 工业数字孪生实现 { #openusd }

**发布日期: 2026-07-31 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/build-l1-4-industrial-digital-twins-with-openusd-and-sdma-on-aws/) `[3]`**

从静态 3D 场景扩展至传感器信息、预测、再校准的分阶段实现，连接 OpenUSD 与 S3、Kinesis、Lambda、Batch。

**阅读范围**: 参考实现。区分合成传感器输入与实际设备集成，从需要的层级开始。

**后续行动**: P3 数字孪生 · OpenUSD 资料 — [P3](pillar-3.md) · [OpenUSD](workshops.md#spatial).

## Edge Impulse 与 AWS — 结合边缘推理与云端智能 { #edge-impulse-aws }

**发布日期: 2026-07-17 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/edge-impulse-and-aws-combining-edge-inference-with-cloud-intelligence-for-physical-ai/) `[4]` · ⏳ 待原文核对 (自动扫描 2026-10-16)**

Edge Impulse（Qualcomm 旗下公司）与 AWS 联合撰写的文章，以仓库设备位置追踪为例介绍混合边缘-云架构。摄像头边缘设备先用 Edge Impulse YOLO Pro 目标检测和 Qwen2-VL 8B 视觉-语言模型做初判，只有确认的检测结果才上传云端，由 Amazon Bedrock AgentCore（Nova Lite）回答"叉车在哪里"之类的自然语言查询。AWS IoT Core 负责设备连接与 MQTT 消息，Greengrass 负责边缘模型部署与管理，S3 存储用于再训练的图像。

**阅读范围**: AWS×Edge Impulse 联合伙伴介绍文章。原文未明确说明代码示例的位置，是公开仓库还是客户团队路径尚需进一步确认。"降低延迟与带宽"描述的是边缘优先设计的优点，不是量化基准测试——需将厂商说法与实测区分开。

**后续行动**: P4 边缘推理部署 · P5 智能体编排（Bedrock AgentCore） — [P4](pillar-4.md) · [P5](pillar-5.md).

## Config：机器人训练数据增强 { #config }

**发布日期: 2026-07-15 · [AWS Physical AI](https://aws.amazon.com/blogs/physical-ai/how-config-scales-robot-training-data-without-scaling-data-collection/) `[3]`**

利用 S3、Bedrock 描述生成、Cosmos 变换及 HyperPod/EC2，增加已有机器人演示的视觉多样性。

**阅读范围**: 客户联合技术文章。可用于分别评估增强视频质量与实际策略改善。

**后续行动**: P1 数据采集处理 — [P1](pillar-1.md).

## re:Invent 2026 — Physical AI 相关场次 { #reinvent-2026 }

**活动：2026-11-30 至 12-04 · [re:Invent 2026 活动目录](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog) `[3]` · 目录确认日：2026-11-02**

获取目录中全部 2,415 个场次（含重复场），按标题与摘要中的 Physical AI、机器人、世界模型、仿真、数字孪生、模型训练（HyperPod、Trainium）、训练数据、边缘、AgentCore 关键词初筛，再保留与支柱直接相关的 45 个。仅标题含 AgentCore 的场次就超过 60 个，因此以生产运维模式和制造/现场案例为主保留。点击场次代码会打开目录搜索结果。时间为当地时间（PT），同一场次的其他场次标为"重复"。形式：Workshop 120 分钟动手 · Builders' session 60 分钟小组动手 · Chalk talk 60 分钟白板讨论 · Code talk 60 分钟现场编码 · Lightning talk 20 分钟。

**主题演讲与座谈**

| 时间 (PT) | 场次 | 形式 | 关注点 |
|---|---|---|---|
| 12/1(周二) 08:30 | [KEY002](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=KEY002) CEO Keynote | Keynote | AI 基础设施、推理、智能体平台的新发布 —— 用于确认是否有 Physical AI 相关发布 |
| 12/2(周三) 08:30 | [KEY003](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=KEY003) Data & AI Keynote | Keynote | 智能体如何触达数据、衡量价值、设定边界 —— P1 数据与 P5 智能体视角 |
| 12/2(周三) 14:00 | [SUP201](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=SUP201) Training and simulation turn robot capabilities into useful products | Breakout session | NEURA Robotics、1X、Highlanders 座谈 —— 把训练、仿真、数据管线变成产品 |
| 12/3(周四) 08:30 | [KEY005](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=KEY005) Technical Innovations Keynote | Keynote | Graviton、Trainium、网络、存储的内部结构 —— 训练基础设施选型的背景 |
| 12/3(周四) 10:00 | [AIM2215](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM2215) World Models & Physical AI: The next frontier in intelligent systems | Breakout session | 世界模型座谈 —— 研究者与客户的生产部署经验与技术难题 |
| 12/3(周四) 13:30 | [AIM2213](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM2213) How leading AI builders push the frontier with AWS Trainium | Breakout session | 四家客户使用 Trainium 的座谈，涵盖世界模型与 Physical AI |

**Physical AI 管线 — P1·P2·P3·P5**

| 时间 (PT) | 场次 | 形式 | 关注点 |
|---|---|---|---|
| 11/30(周一) 10:00 | [IND3338-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND3338-R) Accelerate Physical AI development with NVIDIA on AWS | Chalk talk | 用 AWS Physical AI Toolchain 走完合成数据→训练→sim-to-real→硬件在环验证全周期 |
| 11/30(周一) 12:00 | [AIM449](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM449) One agent, any robot: building physical AI with Strands Robots | Chalk talk | Strands Robots SDK —— 一个参数切换 MuJoCo 仿真与实机；GR00T、Cosmos 3、LeRobot 策略；IoT 桥接机队 |
| 11/30(周一) 15:00 | [IND389](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND389) Physical AI for MedTech: From Intelligent Devices to Business Impact | Chalk talk | 医疗器械 Physical AI 栈 —— SageMaker 训练、Greengrass 边缘推理、合规 OTA |
| 12/1(周二) 13:30<br>重复 12/1(周二) 15:00 | [IND322-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND322-R) Physical AI in Telecom: A Framework for Workload Placement | Chalk talk | Physical AI 工作负载部署框架 —— Region、Local Zones、Outposts 或基站侧 |
| 12/1(周二) 16:30 | [AIM413](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM413) Build a Physical AI Model Factory on SageMaker HyperPod | Chalk talk | 在 HyperPod EKS 异构 GPU 池上运行合成场景→后训练→评估的数据飞轮 |
| 12/2(周三) 08:30<br>重复 12/3(周四) 14:30 | [CMP407-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=CMP407-R) Orchestrating Physical AI workloads on AWS: Compute and pipeline patterns | Chalk talk | Batch（并行仿真）、EKS+Karpenter（训练）、HyperPod 对比；Capacity Blocks 与 Spot 成本策略 |
| 12/2(周三) 12:30 | [AIM458-S](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM458-S) The Physical AI Blueprint: A Full-Stack Solution with AWS and NVIDIA (sponsored by NVIDIA) | Workshop | 动手：Isaac Sim 合成数据、GR00T/Cosmos 训练、Omniverse 孪生、Greengrass 部署、AgentCore 多机器人编排 |

**仿真与数字孪生 — P3**

| 时间 (PT) | 场次 | 形式 | 关注点 |
|---|---|---|---|
| 11/30(周一) 13:30 | [CMP408](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=CMP408) The cloud holodeck: Stream NVIDIA Omniverse, scale headless sim on AWS | Chalk talk | 通过 DCV 流式传输 Omniverse/Isaac Sim 工作站 + Batch 无头批量渲染，由 VAMS 管理 |
| 12/1(周二) 15:00 | [IND102-S](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND102-S) Accelerating with NVIDIA Omniverse: VW’s Battery Manufacturing Digital Twin (sponsored by NVIDIA) | Breakout session | 大众电池工厂 OpenUSD 数字孪生 —— 虚拟调试与合成检测数据 |
| 12/1(周二) 16:00<br>重复 12/2(周三) 09:00 | [IND401-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND401-R) Build, simulate, and validate physical AI-driven robotic systems | Builders' session | 动手：用虚拟 PLC、现场总线、Omniverse 物理仿真构建多机器人单元数字孪生 |
| 12/2(周三) 16:30 | [CON409](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=CON409) ML, automotive, and robotics simulations at scale on AWS Batch | Breakout session | 用 Batch 编排汽车/机器人仿真→数据湖→GPU 训练闭环 |
| 12/3(周四) 16:30 | [IND3355](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND3355) Building Worlds for Machines: VAMS and 3DGS for Autonomy | Lightning talk | 现场传感器采集→3DGS 重建→可用于仿真的环境（20 分钟闪电演讲） |

**世界模型与机器人学习研究 — P2**

| 时间 (PT) | 场次 | 形式 | 关注点 |
|---|---|---|---|
| 11/30(周一) 13:00<br>重复 12/2(周三) 12:00 | [AIM305-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM305-R) Hands-on training world models and deploying agents for Physical AI | Builders' session | 动手：在 Trainium/Neuron 上微调 Transformer 世界模型（PEFT）并部署智能体 |
| 11/30(周一) 16:00 | [AIM323](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM323) Serving world models on AWS Trainium with native PyTorch | Code talk | 用 torch.compile 与自定义内核在 Trainium 上提供世界模型推理 |
| 11/30(周一) 16:30 | [INV531](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=INV531) Visual reasoning will be bigger than language reasoning | Chalk talk | 华盛顿大学 Ranjay Krishna —— 用点、轨迹、深度等视觉表示推理的机器人基础模型 |
| 12/1(周二) 11:30<br>重复 12/3(周四) 13:30 | [AIM304-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM304-R) Deploy and optimize world models with agentic AI workflows | Builders' session | 动手：在 Trainium 上部署实时视频世界模型，用 Neuron 智能体技能优化内核 |
| 12/2(周三) 10:30 | [INV527](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=INV527) World models for indoor robots: what breaks and why | Chalk talk | Diligent Robotics 医院机器人的激光雷达世界模型 —— Transformer 几何推理在哪里失效 |
| 12/2(周三) 13:30 | [INV537](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=INV537) No torque sensors, no problem: learning safe physical interaction for humanoids | Chalk talk | Fauna Robotics —— 无力矩传感器人形机器人的柔顺控制学习 |

**模型训练与数据基础设施 — P1·P2**

| 时间 (PT) | 场次 | 形式 | 关注点 |
|---|---|---|---|
| 11/30(周一) 08:30 | [AIM406](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM406) End-to-end foundation model pipelines on SageMaker HyperPod with EKS | Workshop | 动手：在 HyperPod EKS 上完成数据准备→分布式微调→同集群推理 |
| 11/30(周一) 15:00 | [AIM318](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM318) Resilient VLM Training at Scale on Amazon SageMaker HyperPod | Workshop | 动手：在 VLM 训练中注入节点故障，并通过自动修复与检查点继续训练 |
| 11/30(周一) 15:00 | [AIM433](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM433) Maximize GPU utilization across training and inference on HyperPod | Chalk talk | 把 HyperPod 用作数据处理、训练、推理共享 GPU 池 —— 跨团队调度 |
| 12/1(周二) 12:00<br>重复 12/3(周四) 08:00 | [AIM334-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM334-R) Hands-on distributed training with AWS Trainium and PyTorch | Workshop | 动手：用 TorchTitan 在 Trainium 上分布式训练 —— 并行策略与性能调优 |
| 12/1(周二) 14:30 | [AIM362](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM362) Which customization compute? A decision approach for model fine-tuning | Chalk talk | 微调计算选型 —— 无服务器定制、训练作业或 HyperPod |
| 12/2(周三) 15:00 | [AIM3308](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM3308) What's new: SageMaker HyperPod, with learnings from Multiverse | Breakout session | SageMaker HyperPod 新功能（EKS 与 Slurm）—— 包括世界模型在内的大规模训练与服务 |
| 12/2(周三) 15:30<br>重复 12/3(周四) 08:00 | [AIM434-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM434-R) From raw data to custom model: Dataset prep with Amazon SageMaker AI | Workshop | 动手：通过数据画像、自动标注、人工审核与合成数据准备训练数据 |

**现场运营与边缘 — P4**

| 时间 (PT) | 场次 | 形式 | 关注点 |
|---|---|---|---|
| 11/30(周一) 10:00 | [DVT210-S](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=DVT210-S) When Telemetry Steers the Robot: Observability for Physical AI (sponsored by groundcover) | Breakout session | Path Robotics 焊接机器人与四足机器人的可观测性案例（赞助场次） |
| 11/30(周一) 15:00<br>重复 12/1(周二) 12:30 | [IND402-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND402-R) Agentic AI for manufacturing: Build a cross-domain digital thread | Workshop | 动手：用 Neptune、AgentCore、IoT SiteWise 打通 OT 与 IT 数据的制造数字主线 |
| 12/1(周二) 12:30<br>重复 12/3(周四) 08:30 | [HMC403-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=HMC403-R) Self-managed agentic AI at the hybrid edge | Workshop | 动手：在 Local Zones 与 Outposts 上运行自管智能体 AI（数据驻留、低延迟） |
| 12/2(周三) 16:30 | [IND378](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND378) How Mercedes-Benz accelerates engineering and production with AI | Breakout session | 梅赛德斯-奔驰 —— AgentCore 工程智能体与云原生 MES、数字孪生 |
| 12/3(周四) 08:30 | [HMC406](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=HMC406) How Amazon Robotics runs AWS Outposts across hundreds of fulfillment centers | Code talk | Amazon Robotics 如何在数百个仓储中心运行 Outposts —— 隔离与故障切换 |
| 12/3(周四) 09:00 | [IND384](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND384) Inside T-Mobile's Kinetic Edge: Real-Time Physical AI at Scale | Breakout session | T-Mobile Kinetic Edge —— 用 Outposts、SageMaker、AgentCore 在网络边缘做实时 Physical AI |
| 12/4(周五) 08:30 | [IND345](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=IND345) Human+AI Collaboration: How Amazon Deploys Autonomous Operations on AWS | Breakout session | Amazon 仓储现场 —— 人形、四足、AMR、无人机混合机队编排架构 |

**AgentCore — P5**

| 时间 (PT) | 场次 | 形式 | 关注点 |
|---|---|---|---|
| 11/30(周一) 08:30<br>重复 12/2(周三) 08:00 | [AIM439-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM439-R) Getting Started with AgentCore: ship an agent to production in 2 hours | Workshop | 2 小时动手：用 AgentCore CLI 逐步加入运行时、记忆、网关、身份、策略、可观测性、评估 |
| 11/30(周一) 10:00<br>重复 12/2(周三) 15:00 | [AIM436-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM436-R) Scale production agents reliably with AgentCore | Chalk talk | 从 10 个到 1 万个会话的扩展模式 —— microVM 隔离、工具调用失败与超时处理 |
| 11/30(周一) 14:00<br>重复 12/3(周四) 08:00 | [TNC331-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=TNC331-R) Ship AI Agents Faster with AgentCore Harness | Lab | 实验：AgentCore Harness —— 用配置声明智能体循环，添加工具与技能，发布版本化端点 |
| 11/30(周一) 14:30 | [AIM370](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM370) Trusting agents in production: end-to-end security with AgentCore | Breakout session | AgentCore 端到端安全 —— microVM 隔离、身份传递、Gateway 策略、Cedar 最小权限 |
| 12/2(周三) 11:30 | [AIM450-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM450-R) Context engineering for production agents on AgentCore | Chalk talk | 上下文工程 —— 系统提示、技能、工具定义与记忆的分配 |
| 12/2(周三) 15:00 | [AIM212](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM212) Best practices for production agents on AgentCore, with Nasdaq | Breakout session | AgentCore 生产最佳实践 + Nasdaq 的多账户隔离与智能体身份运维 |
| 12/3(周四) 14:30 | [AIM452](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM452) Build long-running agents that persist for days on AgentCore | Chalk talk | 持续数天的智能体 —— Runtime 持久执行、Memory、人工审批暂停/恢复 |

**阅读时确认范围**：这些是场次摘要（预告），不是演讲内容本身。日程与会场可能变更，请在活动 App 中再次确认。"35 周→3.5 周"（IND378）、"数周→数小时"（IND401）等数字为演讲方说法。AIM305、AIM304 预告在 Trainium 上训练与服务世界模型的动手内容 —— [P2](pillar-2.md) 中"没有用 Trainium 训练 VLA 的公开案例"的判断，将在场次资料公开并确认可复现后重新评估。

**下一步**：按负责的支柱挑选场次 —— [P1](pillar-1.md) · [P2](pillar-2.md) · [P3](pillar-3.md) · [P4](pillar-4.md) · [P5](pillar-5.md)。活动结束后，录像与讲义公开时把对应行替换为原文链接，新服务与新功能走 [Radar](radar.md) 流程。

## 持续关注

关注官方 [Physical AI 博客](https://aws.amazon.com/blogs/physical-ai/)及 [RSS](https://aws.amazon.com/blogs/physical-ai/feed/)。共同更新日期、原文、范围、支柱链接。每日自动扫描会先以 `[4]` · ⏳ 待原文核对 标记添加本页缺少的文章，负责人核对原文后改为 `[3]`；技术晋升遵循现有[维护规则](maintenance.md)。

<!-- 용어 각주 -->

[^ros]: **ROS 2（Robot Operating System 2）** — 机器人软件事实上的标准开源中间件。传感器·控制节点通过话题（topic）通信的分布式架构，是工业·研究机器人技术栈的公共基础。
[^vla]: **VLA（Vision-Language-Action）** — 将视觉观测和语言指令转换为机器人动作的模型。
[^openloop]: **Open-loop 评估** — 对记录的观测动作计算预测误差，不同于策略与环境交互的任务成功评估。
[^3dgs]: **3D Gaussian Splatting（3DGS）** — 用大量 3D 高斯（椭球形点）拟合多张照片或视频，实时渲染写实场景的 3D 重建技术。用于 real-to-sim，即把真实现场搬进仿真作为背景。
[^wfm]: **世界基础模型（WFM, World Foundation Model）** — 为预测·生成物理世界的下一场景而训练的大型模型。通过文本·视频提示生成物理上合理的视频·场景，用于增强机器人学习数据。🎥 [NVIDIA Cosmos 介绍](https://www.youtube.com/watch?v=9Uch931cDx8)
[^wam]: **世界-动作模型（WAM, World Action Model）** — 在一个模型中同时进行未来场景预测与机器人动作生成。与只生成视频的世界模型不同，它输出关节角度、夹爪指令等可执行动作。
[^dtwin]: **数字孪生（digital twin）** — 对真实工厂·仓库·机器人进行物理上忠实复刻的虚拟副本。无需触碰真实环境即可进行策略训练·验证·场景实验。
[^p2r]: **pose-to-render 延迟** — 从用户转动头部到对应画面显示在头显上的时间。延迟变长时，眼睛所见与身体感知不一致会引起晕动症，因此是 XR 流式传输质量的核心指标。
[^vlm]: **VLM（Vision-Language Model）** — 同时理解图像·视频与文本并以文本作答的模型。在机器人中用于场景感知与任务规划。
