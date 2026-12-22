<p align="center">
<a href="https://chengshu228.github.io/">
  <picture>
    <source media="(max-width: 600px)" srcset="./profile-mobile.svg">
    <img width="100%" src="./profile.svg" alt="程术 Shu Cheng · 具身智能算法工程师 · 中国科学院大学博士">
  </picture>
</a>
</p>

<p align="center">
  <a href="https://chengshu228.github.io/"><strong>个人主页</strong></a> &nbsp; · &nbsp; <a href="https://chengshu228.github.io/#projects">工程项目</a> &nbsp; · &nbsp; <a href="https://chengshu228.github.io/#experience">个人经历</a><br>
  <a href="https://chengshu228.github.io/#papers">学术研究</a> &nbsp; · &nbsp; <a href="https://chengshu228.github.io/#articles">技术文章</a> &nbsp; · &nbsp; <a href="https://chengshu228.github.io/#about">关于我</a>
</p>

我在上海研发服务机器人，博士后经历覆盖香港科技大学、复旦大学等高校。从博士阶段至今，我积累了 8 年以上机器学习研究与工程实践经验。

现在专注具身智能，主要方向是 VLA、WAM 和世界模型。我独立搭建了一套覆盖 50 项操作任务的 [RoboTwin 2.0](https://chengshu228.github.io/projects/robotwin/) 评测环境，部署并比较了 19 个模型的任务成功率、跨场景泛化能力和 GPU 需求。仿真方面，我用 MuJoCo 和 Isaac Lab 验证机械臂操作与人形机器人运动控制策略。落地方面，通过 ROS 2 把视觉算法部署到商用机器人上。

此前在香港科技大学，我主导了香港创新及科技基金（ITF）资助的[智能管网项目](https://chengshu228.github.io/projects/pipes/)的算法研究，并对接政府部门和合作企业。核心思路是用水力仿真数据预训练、少量现场数据微调，在高层住宅现场测试中泄漏检测 F1 达到 0.94。这套仿真到真实的迁移思路，与机器人领域的 Sim-to-Real 是相通的。

我还做过时间序列分析、病理图像块分类、非结构化文本处理和大语言模型微调等项目。

<details>
<summary><strong>Research &amp; engineering in English</strong></summary>

I develop service robots in Shanghai. My postdoctoral research included work at the Hong Kong University of Science and Technology (HKUST) and Fudan University. Since starting my PhD, I’ve gained over eight years of experience in machine learning research and engineering.

I focus on embodied AI, especially vision-language-action (VLA) models, world action models (WAMs) and world models. I independently set up a [RoboTwin 2.0](https://chengshu228.github.io/projects/robotwin/) benchmark covering 50 manipulation tasks. I deployed 19 models and compared their task success rates, generalization across scenes and GPU requirements. I use MuJoCo and Isaac Lab to test robotic arm manipulation and humanoid motion control policies, and ROS 2 to deploy computer vision algorithms on commercial robots.

At HKUST, I led algorithm research for a [smart water network project](https://chengshu228.github.io/projects/pipes/) funded by Hong Kong’s Innovation and Technology Fund (ITF) and worked with government agencies and industry partners. I pretrained a leak detection model on hydraulic simulation data and fine-tuned it with a small amount of field data. It achieved an F1 score of 0.94 in field tests at a high-rise residential building. The same principle underlies sim-to-real transfer in robotics.

My other projects include analyzing time series, classifying pathology image patches, processing unstructured text and fine-tuning large language models.

</details>

## [核心技术 · Core technologies](https://chengshu228.github.io/#expertise)

| 技术方向 · Focus area | 关键技术 · Technologies |
| :--- | :--- |
| **具身智能基础模型**<br>Foundation models for embodied AI | `VLA` `WAM` `World Model` `VLM` |
| **机器人学习**<br>Robot learning | `Reinforcement Learning` `Imitation Learning` `Motion Tracking` |
| **模型评测与选型**<br>Model evaluation &amp; selection | `RoboTwin 2.0` `Policy Evaluation` `Generalization` `GPU Profiling` |
| **运动控制**<br>Motion control | `Motion Retargeting` `Whole-Body Control` `Sim-to-Sim` |
| **机器人视觉感知**<br>Robot vision | `Object Detection` `Instance Segmentation` `Pose Estimation` `YOLO` |
| **多模态感知与理解**<br>Multimodal perception &amp; understanding | `Qwen3-VL` `SAM 2.1` `Sensor Fusion` |
| **物理仿真与迁移学习**<br>Physics simulation &amp; transfer learning | `Isaac Lab` `MuJoCo` `Sim-to-Real` `Transfer Learning` |
| **机器人系统与部署**<br>Robotic systems &amp; deployment | `ROS 2` `DDS` `ONNX` `Linux` |

## 机器人项目 · Robotics

### [RoboTwin 2.0 · 双臂操作策略评测](https://chengshu228.github.io/projects/robotwin/)

评测的 **19 个 VLA/WAM 模型**包括 π0.5、VLAct、OpenWAM、SmolVLA、FastWAM、Efficient-WAM 和 Zero-WAM。我将任务成功率、跨场景表现和 GPU 需求整理成选型报告。

一轮完整评测包含 **1,000 回合**。50 项操作任务分别在标准场景和随机化场景中各运行 10 次。部分模型只公开了少数任务的权重，因此我把完整评测、部分任务实测和论文报告的结果分开统计，并注明实际覆盖的任务数和回合数。

### [宇树 G1 · 从单目视频到全身动作](https://chengshu228.github.io/projects/g1/)

我把 Whip 舞段映射到 G1 的 **29 个关节**。为解决起步和收尾时容易失衡的问题，我根据支撑脚设计过渡动作，并在训练时随机改变质量、摩擦和关节参数。

[▶ 23 秒仿真对比](https://chengshu228.github.io/assets/whip.mp4) &nbsp; · &nbsp; [实验与判定标准](https://chengshu228.github.io/projects/g1/)

我分别测试轻微起步扰动和两种强度的中途扰动。每组 **64 次仿真**，下表记录原策略 → 优化后策略的稳定收尾次数。

| 扰动 | Isaac Lab | MuJoCo |
| :--- | ---: | ---: |
| 起步 | 8→**64** | 2→**64** |
| 中途 | 7→**64** | 0→**64** |
| 中途 3× | 9→**62** | 4→**56** |

三倍中途扰动下，优化后的策略在 MuJoCo 中仍有 8 次未能稳定收尾。以上是 Whip 舞段的全身仿真结果。真机适配仅涉及双臂，站立由原运控系统负责。

[**G1 真机 · 远程挥手实测**](https://chengshu228.github.io/articles/g1-wave/)　服务器跨网段下发任务，由板载程序执行。调整动作后，G1 在一轮测试中连续挥手 **50 次**。三轮测试中，从服务器发令到检测到右肘起动的平均延迟约为 **0.56 秒**，完整抬手动作耗时 3.5 秒。

### [机械臂仿真 · 开盖与取放](https://chengshu228.github.io/projects/arm/)

我在 MuJoCo 中搭建了开盖和物品取放两个场景，验证物体接触和双相机渲染，接入控制器与 π0.5 策略，整理可重复运行的场景配置。

### [迎宾机器人 · 什么时候该打招呼？](https://chengshu228.github.io/projects/vision/)

我结合相机标定、人体朝向和停留时间，区分路过的行人和等候的访客。远场判定要求访客在 **1.5–2.5 米**范围内连续停留**超过 3 秒**。遇到漏检、跟踪歧义或时间戳异常时，系统重新计时，避免把两个人的停留时间相加。

我还使用 Qwen3-VL 和 SAM 2.1 在图像和视频中定位目标、分割物体并逐帧提取轮廓。联调时，我在视觉测试台、ROS 2 消息和下游接收端逐项核对同一条观测，区分识别误差和传输问题。

### [客房巡检 · 花洒归位判定](https://chengshu228.github.io/projects/inspect/)

我把手柄与支架的相对位置拆成三项几何检查，分别判断夹角、交点位置和交点到手柄的距离。判定逻辑封装为 ROS 2 服务，用 **31 个支架样本**离线回放。缺少有效标注时，服务返回“未知”。

## 从传感器到模型 · Applied research

- [**香港科技大学 · 高层住宅供水管网**](https://chengshu228.github.io/projects/pipes/)　针对故障样本稀缺的问题，我用水力仿真数据预训练 1D-CNN，再用少量现场标注数据微调。现场泄漏检测 **F1 达到 0.94**。在独立的关阀实验中，单压力信号的 F1 为 0.9851，融合流量后为 0.9924，可据此衡量增设传感器的收益。
- [**复旦大学 · 病理视觉**](https://chengshu228.github.io/projects/wsi/)　我用迁移学习按中性粒细胞密度对 **5 万余个病理图像块**进行三级分类，图像块分类准确率为 **96%**。
- [**南方科技大学 · 招聘文本研究**](https://chengshu228.github.io/projects/esg/)　我参与清洗约 **3 TB** 非结构化招聘文本，结合大语言模型标注与人工复核，微调 FinBERT 区分环境、社会和非 ESG 文本。
- [**断层反演与地震序列建模**](https://chengshu228.github.io/projects/fault/)　我用卷积神经网络研究测站位移与断层参数的关系，并用 LSTM 分析南加州、日本和川滇地区的地震序列。

[研究成果与论文](https://chengshu228.github.io/#papers) &nbsp; · &nbsp; [泄漏检测综述附表](https://github.com/chengshu228/Challenges-in-Leak-Detection) &nbsp; · &nbsp; [博士论文源码](https://github.com/chengshu228/phd-thesis)

<details>
<summary><strong>工作与项目经历 · Experience</strong></summary>

- **2026.09 至今**　上海中露科技集团有限公司 · 算法工程师，负责商用机器人视觉、操作策略评测、运动仿真与 ROS 2 真机联调。
- **2025.12 – 2026.08**　HYELE Limited · 兼职数据科学家，研究供水管网异常检测和工业故障诊断。
- **2024.09 – 2025.12**　香港科技大学 · 多模态算法博士后，主导香港 ITF 智能管网项目的算法研究，对接政府部门和合作企业。
- **2024.04 – 2024.08**　南方科技大学 · 参与招聘文本 ESG 分类研究。
- **2023.05 – 2024.03**　香港理工大学 · NLP 助理研究员，结合房地产新闻主题与金融时间序列建立 LSTM 多因子模型。
- **2022.03 – 2023.04**　复旦大学 · 计算机视觉博士后，研究全视野病理切片图像分类。
- **2022.04 – 2022.08**　中国科学院大学、复旦大学 · 兼职讲师，面向 80 余名硕博生讲授 Python、数据分析与机器学习。
- **2017.11 – 2018.01**　中国科学院 · 数据分析实习，整合多座城市十年的气象观测，研究降雨及气温趋势。

[查看个人经历](https://chengshu228.github.io/#experience)

</details>

<details>
<summary><strong>教育与学术研究 · Education &amp; research</strong></summary>

- **2018.09 – 2022.01**　中国科学院大学 · 固体地球物理学博士，师从石耀霖院士。研究多尺度时间序列，参与两项国家自然科学基金联合项目。
- **2015.09 – 2018.07**　云南大学 · 劳动经济学硕士，学习计量经济学与多因素分析。
- **2011.09 – 2015.07**　青岛理工大学 · 计算机科学（网络工程）本科。

我的博士论文探讨预测太阳活动、泉流量和地震序列分别需要多长的观测历史。

- [太阳活动](https://github.com/chengshu228/Sunspot_ANN)　分析 300 多年的观测，并用 13 个纬度带重建太阳黑子蝴蝶图。
- [泉流量预测](https://github.com/chengshu228/Spring_LSTM)　基于 32 年降水与流量数据，比较多层感知机、LSTM 和支持向量回归。
- [地震目录](https://github.com/chengshu228/Earthquake_LSTM)　对历史地震序列开展回溯检验。
- [二维渗流](https://github.com/chengshu228/Percolation_Model_ML)　比较四种 CNN 架构，用变分自编码器生成扰动样本，研究临界状态识别。

2025 年，我在新加坡和巴西的 IAHR 会议展示管网研究。2026 年，第一作者泄漏检测综述获 *Journal of Pipeline Systems Engineering and Practice* 录用。我还参与了住宅楼供水管网泄漏检测的发明专利申请。

</details>

---

<p align="center">
  <a href="mailto:cheng.shu228@mail.com">Email</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/shu-cheng-06986b335/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.researchgate.net/profile/Shu-Cheng-18">ResearchGate</a>
</p>
