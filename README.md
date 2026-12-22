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

现在专注具身智能，主要方向是 VLA、WAM 和世界模型。我独立搭建了一套覆盖 50 项操作任务的 [RoboTwin 2.0](https://github.com/chengshu228/robotwin-eval-kit) 评测环境，部署并比较了 19 个模型的任务成功率、跨场景泛化能力和 GPU 需求。仿真方面，我用 MuJoCo 和 Isaac Lab 验证机械臂操作与人形机器人运动控制策略。落地方面，通过 ROS 2 把视觉算法部署到商用机器人上。

<details>
<summary><strong>更多研究经历 · 香港科技大学与跨领域项目</strong></summary>

此前在香港科技大学，我主导了香港创新及科技基金（ITF）资助的[智能管网项目](https://chengshu228.github.io/projects/pipes/)的算法研究，并对接政府部门和合作企业。核心思路是用水力仿真数据预训练、少量现场数据微调，在高层住宅现场测试中泄漏检测 F1 达到 0.94。这套仿真到真实的迁移思路，与机器人领域的 Sim-to-Real 是相通的。

我还做过时间序列分析、病理图像块分类、非结构化文本处理和大语言模型微调等项目。

</details>

<details>
<summary><strong>Research &amp; engineering in English</strong></summary>

I develop service robots in Shanghai. My postdoctoral research included work at the Hong Kong University of Science and Technology (HKUST) and Fudan University. Since starting my PhD, I’ve gained over eight years of experience in machine learning research and engineering.

I focus on embodied AI, especially vision-language-action (VLA) models, world action models (WAMs) and world models. I independently set up a [RoboTwin 2.0](https://github.com/chengshu228/robotwin-eval-kit) benchmark covering 50 manipulation tasks. I deployed 19 models and compared their task success rates, generalization across scenes and GPU requirements. I use MuJoCo and Isaac Lab to test robotic arm manipulation and humanoid motion control policies, and ROS 2 to deploy computer vision algorithms on commercial robots.

At HKUST, I led algorithm research for a [smart water network project](https://chengshu228.github.io/projects/pipes/) funded by Hong Kong’s Innovation and Technology Fund (ITF) and worked with government agencies and industry partners. I pretrained a leak detection model on hydraulic simulation data and fine-tuned it with a small amount of field data. It achieved an F1 score of 0.94 in field tests at a high-rise residential building. The same principle underlies sim-to-real transfer in robotics.

My other projects include analyzing time series, classifying pathology image patches, processing unstructured text and fine-tuning large language models.

</details>

[**RoboTwin 评测方法**](https://github.com/chengshu228/robotwin-eval-kit)　·　[**G1 机器人舞蹈**](https://github.com/chengshu228/g1-motion-lab)　·　[**真机挥手实测**](https://chengshu228.github.io/articles/g1-wave/)

## [核心技术 · Core technologies](https://chengshu228.github.io/#expertise)

| 技术方向 · Focus area | 关键技术 · Technologies |
| :--- | :--- |
| **具身智能基础模型**<br>Foundation models for embodied AI | `VLA` `WAM` `World Model` `VLM` |
| **机器人学习**<br>Robot learning | `Reinforcement Learning` `Imitation Learning` `Motion Tracking` |
| **模型评测与选型**<br>Model evaluation &amp; selection | `RoboTwin 2.0` `Policy Evaluation` `Generalization` `GPU Profiling` |
| **运动控制**<br>Motion control | `Motion Retargeting` `Whole-Body Control` `Sim-to-Sim` |
| **机器人视觉感知**<br>Robot vision | `Object Detection` `YOLO` `Instance Segmentation` `Pose Estimation` |
| **多模态感知与理解**<br>Multimodal perception &amp; understanding | `Qwen3-VL` `SAM 2.1` `Sensor Fusion` |
| **物理仿真与迁移学习**<br>Physics simulation &amp; transfer learning | `Isaac Lab` `MuJoCo` `Sim-to-Real` `Transfer Learning` |
| **机器人系统与部署**<br>Robotic systems &amp; deployment | `ROS 2` `DDS` `ONNX` `Linux` |

## [代表项目 · Selected projects](https://chengshu228.github.io/#projects)

<details>
<summary><strong>Six projects in English</strong></summary>

- [**RoboTwin 2.0**](https://github.com/chengshu228/robotwin-eval-kit) · *Development · Oct 2026 – Present* · [Project details](https://chengshu228.github.io/projects/robotwin/index.html)<br>
  I compared 19 VLA/WAM models across a 50-task suite. A full run covers 1,000 episodes. I reported partial runs and published results separately.<br>
  [GitHub · robotwin-eval-kit](https://github.com/chengshu228/robotwin-eval-kit) uses synthetic episodes to show how missing runs affect success-rate comparisons.
- [**Unitree G1 robot dance and whole-body control**](https://github.com/chengshu228/g1-motion-lab) · *Development · Dec 2026 – Present* · [Project details](https://chengshu228.github.io/projects/g1/index.html)<br>
  I’m developing dance routines for hotel receptions, with a focus on balance as G1 starts, changes steps and stops. One milestone is a [41.2-second six-part dance](https://chengshu228.github.io/assets/g1-six.mp4) in MuJoCo. A single policy controlled all 29 joints. This routine has only been tested in simulation. In the [Whip evaluation](https://chengshu228.github.io/assets/whip.mp4) with threefold mid-motion perturbations, the motion ended stably in 62 of 64 trials in Isaac Lab and 56 of 64 in MuJoCo. In a separate [hardware test](https://chengshu228.github.io/articles/g1-wave/), G1 completed 50 consecutive waves using arm control alone. Its built-in controller maintained balance.<br>
  [GitHub · g1-motion-lab](https://github.com/chengshu228/g1-motion-lab) uses synthetic traces to compare tracking error and end-of-motion fluctuations offline.
- [**Robot arm manipulation**](https://chengshu228.github.io/projects/arm/) · *Development · Oct 2026 – Present*<br>
  I tested a controller and the π0.5 policy in two MuJoCo scenes for opening lids and picking up and placing objects.
- [**Reception robot**](https://chengshu228.github.io/projects/vision/) · *Development · Nov 2026 – Present*<br>
  I used camera calibration, body orientation and dwell time to distinguish visitors waiting for help from people walking past.
- [**Smart water networks**](https://chengshu228.github.io/projects/pipes/) · *Development · Sep 2024 – Dec 2025*<br>
  A leak detector pretrained on hydraulic simulations and fine-tuned on field data achieved an F1 score of 0.94 in a high-rise residential building.
- [**Fault inversion**](https://github.com/chengshu228/Fault_Inverse_CNN) and [**seismic catalogs**](https://github.com/chengshu228/Earthquake_LSTM) · *Code updates · Jul 2022 – Oct 2022* · [Project details](https://chengshu228.github.io/projects/fault/index.html)<br>
  I used CNNs to infer fault parameters from station displacements and LSTMs to model historical earthquake sequences.

</details>

### [RoboTwin 2.0 · 双臂操作策略评测](https://github.com/chengshu228/robotwin-eval-kit)

**研发时期 · 2026.10 – 至今**　·　[项目详情](https://chengshu228.github.io/projects/robotwin/index.html)

我对比了 **19 个 VLA/WAM 模型**的任务成功率、跨场景表现和 GPU 需求，整理成选型报告。候选模型包括 π0.5、VLAct、OpenWAM、SmolVLA、FastWAM、Efficient-WAM 和 Zero-WAM。

一轮完整评测包含 **1,000 回合**，即 50 项任务 × 2 种场景（标准、随机化）× 各 10 回合。部分模型只公开了少数任务的权重。我将完整评测、部分任务实测和论文报告的结果分开统计，并注明各自覆盖的任务数和回合数。

[**GitHub · robotwin-eval-kit**](https://github.com/chengshu228/robotwin-eval-kit)　用合成数据演示缺失回合如何影响成功率比较。

### [宇树 G1 机器人舞蹈与全身运动控制](https://github.com/chengshu228/g1-motion-lab)

**研发时期 · 2026.12 – 至今**　·　[项目详情](https://chengshu228.github.io/projects/g1/index.html)

我正在为酒店迎宾表演开发 G1 的舞蹈动作。我把单目视频中的人体动作映射到机器人的 **29 个关节**，用强化学习训练跟踪策略，重点解决起舞、转身换步和收势时的平衡问题。

**阶段性成果 · [六段连跳仿真](https://chengshu228.github.io/assets/g1-six.mp4)**　同一套策略让 G1 从站立起步，连续完成六段舞步并回到站姿，全程 **41.2 秒**。这段舞蹈目前只在 MuJoCo 中验证。[查看九种工况下的测试结果](https://chengshu228.github.io/projects/g1/)

**阶段性成果 · [Whip 舞段跨仿真验证](https://chengshu228.github.io/assets/whip.mp4)**　我根据支撑脚设计过渡动作，在训练时随机改变质量、摩擦和关节参数，改善起步和收尾的稳定性。

我分别测试轻微起步扰动和两种强度的中途扰动。每组 **64 次仿真**，下表记录原策略 → 优化后策略的稳定收尾次数。

| 扰动 | Isaac Lab | MuJoCo |
| :--- | ---: | ---: |
| 起步 | 8→**64** | 2→**64** |
| 中途 | 7→**64** | 0→**64** |
| 中途 3× | 9→**62** | 4→**56** |

表中数据仅对应 Whip 舞段。三倍中途扰动下，优化后的策略在 MuJoCo 中仍有 8 次未能稳定收尾。

[**独立真机测试 · 远程挥手**](https://chengshu228.github.io/articles/g1-wave/)　服务器跨网段下发任务，板载程序控制双臂，原运控系统维持站立。调整动作后，G1 在一轮测试中连续挥手 **50 次**。三轮测试中，从服务器发令到检测到右肘起动的平均延迟约为 **0.56 秒**，完整抬手动作耗时 3.5 秒。

[**GitHub · g1-motion-lab**](https://github.com/chengshu228/g1-motion-lab)　用合成轨迹离线比较全程跟踪误差与动作收尾时的波动。

### [机械臂仿真 · 开盖与取放](https://chengshu228.github.io/projects/arm/)

**研发时期 · 2026.10 – 至今**

我在 MuJoCo 中搭建了开盖和物品取放两个场景，验证物体接触和双相机渲染，接入控制器与 π0.5 策略，整理可重复运行的场景配置。

### [迎宾机器人 · 什么时候该打招呼？](https://chengshu228.github.io/projects/vision/)

**研发时期 · 2026.11 – 至今**

我结合相机标定、人体朝向和停留时间，区分路过的行人和等候的访客。远场判定要求访客在 **1.5–2.5 米**范围内连续停留**超过 3 秒**。遇到漏检、跟踪歧义或时间戳异常时，系统重新计时，避免把两个人的停留时间相加。

我还使用 Qwen3-VL 和 SAM 2.1 在图像和视频中定位目标、分割物体并逐帧提取轮廓。联调时，我在视觉测试台、ROS 2 消息和下游接收端逐项核对同一条观测，区分识别误差和传输问题。

### [香港科技大学 · 高层住宅供水管网泄漏检测](https://chengshu228.github.io/projects/pipes/)

**研发时期 · 2024.09 – 2025.12**

我用水力仿真数据预训练 1D-CNN，再用少量现场标注数据微调。高层住宅现场测试中，泄漏检测 **F1 达到 0.94**。在另一组[关阀实验](https://chengshu228.github.io/papers/fusion/)中，仅用压力信号的 F1 为 0.9851，加入流量信号后升至 0.9924。这个差值可以帮助判断增设流量传感器是否值得。

### [断层反演](https://github.com/chengshu228/Fault_Inverse_CNN)与[地震序列建模](https://github.com/chengshu228/Earthquake_LSTM)

**代码更新 · 2022.07 – 2022.10**　·　[项目详情](https://chengshu228.github.io/projects/fault/index.html)

我用[卷积神经网络](https://github.com/chengshu228/Fault_Inverse_CNN)研究测站位移与断层参数之间的关系，并用 [LSTM](https://github.com/chengshu228/Earthquake_LSTM) 分析南加州、日本和川滇地区的历史地震序列。

## 其他项目 · More projects

- [**客房巡检 · 花洒归位判定**](https://chengshu228.github.io/projects/inspect/) · **研发时期 · 2026.10 – 至今**<br>
  我把手柄与支架的相对位置拆成三项几何检查，分别判断夹角、交点位置和交点到手柄的距离。判定逻辑封装为 ROS 2 服务，用 **31 个支架样本**离线回放。缺少有效标注时，服务返回“未知”。<br>
  *Guest-room inspection · Shower-head placement · Development · Oct 2026 – Present*<br>
  I checked the angle, intersection and distance between a shower handle and its holder. I replayed 31 samples offline and returned “unknown” when annotations were missing.
- [**复旦大学 · 病理视觉**](https://chengshu228.github.io/projects/wsi/) · **研发时期 · 2022.03 – 2023.04**<br>
  我用迁移学习按中性粒细胞密度对 **5 万余个病理图像块**进行三级分类，图像块分类准确率为 **96%**。<br>
  *Fudan University · Pathology images · Development · Mar 2022 – Apr 2023*<br>
  I classified over 50,000 image patches into three neutrophil-density grades with 96% patch-level accuracy.
- [**南方科技大学 · 招聘文本研究**](https://chengshu228.github.io/projects/esg/) · **研发时期 · 2024.04 – 2024.08**<br>
  我参与清洗约 **3 TB** 非结构化招聘文本，结合大语言模型标注与人工复核，微调 FinBERT 区分环境、社会和非 ESG 文本。<br>
  *SUSTech · Job posting analysis · Development · Apr 2024 – Aug 2024*<br>
  I helped clean around 3 TB of job postings and fine-tuned FinBERT to distinguish environmental, social and non-ESG text.

### [更多工程项目与研发记录 · Project timeline](https://chengshu228.github.io/#projects)

| 项目 · Project | 研发时期 / 阶段 · Period / milestone |
| :--- | :--- |
| [**遥操作引导臂设计**](https://chengshu228.github.io/projects/guide/) <br>Designing a teleoperation arm | **方案设计 · 2026.09**<br>*Concept design · Sep 2026* |
| [**管网泄漏检测方法综述 · 附表**<br>Leak detection review · Supplementary tables](https://github.com/chengshu228/Challenges-in-Leak-Detection)<br>[项目详情 · Project details](https://chengshu228.github.io/projects/leak/index.html) | **综述附表公开 · 2026.06**<br>*Review tables published · Jun 2026* |
| [**建立个人学术主页**<br>Building my academic home on GitHub](https://github.com/chengshu228/chengshu228.github.io)<br>[项目详情 · Project details](https://chengshu228.github.io/projects/page/index.html) | **研发时期 · 2024.02 – 至今**<br>*Development · Feb 2024 – Present* |
| [**公开博士论文的 LaTeX 源码**<br>Publishing the source of my dissertation](https://github.com/chengshu228/phd-thesis)<br>[项目详情 · Project details](https://chengshu228.github.io/projects/thesis/index.html) | **源码公开 · 2023.06**<br>*Source released · Jun 2023* |
| [**房地产新闻主题与股价波动**](https://chengshu228.github.io/projects/finance/) <br>Real estate news and stock price movements | **研发时期 · 2023.05 – 2024.03**<br>*Development · May 2023 – Mar 2024* |
| [**从质谱推断分子结构**<br>From mass spectra to molecular structures](https://github.com/chengshu228/MassSpectra)<br>[项目详情 · Project details](https://chengshu228.github.io/projects/spectra/index.html)<br>[Transformer](https://github.com/chengshu228/MassSpectra/tree/transformer) · [Seq2Seq](https://github.com/chengshu228/MassSpectra/tree/seq2seq) | **模型开发 · 2022.07**<br>*Model development · Jul 2022* |
| [**龙子祠泉流量预测**<br>Forecasting Longzici Spring discharge](https://github.com/chengshu228/Spring_LSTM)<br>[项目详情 · Project details](https://chengshu228.github.io/projects/spring/index.html) | **代码归档 · 2022.07**<br>*Code archived · Jul 2022* |
| [**用自然语言处理分析公众评论**<br>Studying public comments with NLP](https://github.com/chengshu228/Computational_Communication_NLP)<br>[项目详情 · Project details](https://chengshu228.github.io/projects/nlp/index.html) | **代码公开 · 2022.07**<br>*Code released · Jul 2022* |
| [**二维渗流模型与临界状态识别**<br>Phase transitions in 2D percolation](https://github.com/chengshu228/Percolation_Model_ML)<br>[项目详情 · Project details](https://chengshu228.github.io/projects/lattice/index.html) | **研发时期 · 2020.01 – 2020.12**<br>*Development · Jan 2020 – Dec 2020* |

[研究成果与论文 · Publications](https://chengshu228.github.io/#papers) &nbsp; · &nbsp; [泄漏检测综述附表](https://github.com/chengshu228/Challenges-in-Leak-Detection) &nbsp; · &nbsp; [博士论文源码](https://github.com/chengshu228/phd-thesis)

## [工作与合作 · Work &amp; research](https://chengshu228.github.io/#experience/job)

<table>
  <tr>
    <td valign="top" width="76%">
      <strong>2026.09 – 至今 / Present</strong>　上海市杨浦区 / Yangpu District, Shanghai<br>
      <a href="https://chengshu228.github.io/#experience/job/zhonglu"><strong>上海中露科技集团有限公司</strong> · Shanghai Zhonglu Technology Group</a><br>
      算法工程师 · 具身智能与机器人视觉<br>
      Algorithm Engineer · Embodied AI &amp; robot vision
    </td>
    <td align="right" valign="top">
      <code>任职</code><br>
      <code>Employment</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      为酒店服务机器人评测操作策略，搭建机械臂仿真场景，通过 ROS 2 将视觉算法部署到真机。<br>
      I evaluate manipulation policies, simulate robot arms and deploy vision algorithms on hotel service robots using ROS 2.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025.12 – 2026.08</strong>　香港沙田区 / Sha Tin District, Hong Kong<br>
      <a href="https://chengshu228.github.io/#experience/job/hyele"><strong>HYELE Limited</strong></a><br>
      数据科学家（兼职）<br>
      Data Scientist (part-time)
    </td>
    <td align="right" valign="top">
      <code>兼职</code><br>
      <code>Part-time</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      负责工业故障诊断与异常检测算法研究，分析供水管网运行数据，提取故障特征并评估机器学习方法。参与工业智能监测方案评审，优化异常数据分类算法，并就故障识别与智能监测提出技术建议。<br>
      I analyzed water network data, extracted fault signatures and evaluated machine learning methods for industrial fault diagnosis and anomaly detection. I also helped review industrial monitoring proposals, refined anomaly classification algorithms and advised on fault detection and monitoring.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2024.09 – 2025.12</strong>　香港西贡区 / Sai Kung District, Hong Kong<br>
      <a href="https://chengshu228.github.io/#experience/job/hkust"><strong>香港科技大学</strong> · The Hong Kong University of Science and Technology</a><br>
      博士后 · 多模态算法<br>
      Postdoctoral Researcher · Multimodal learning
    </td>
    <td align="right" valign="top">
      <code>任职</code><br>
      <code>Employment</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      主导香港 ITF 智能管网项目的算法研究，协调政府、企业与高校的实验需求。<br>
      I led algorithm research for an ITF-funded smart water network project and coordinated experiments with government, industry and university partners.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2024.04 – 2024.08</strong>　深圳市南山区 / Nanshan District, Shenzhen<br>
      <a href="https://chengshu228.github.io/#experience/job/sustech"><strong>南方科技大学</strong> · Southern University of Science and Technology</a><br>
      研究参与人 · 招聘文本 ESG 分类<br>
      Research Collaborator · ESG text classification
    </td>
    <td align="right" valign="top">
      <code>研究合作</code><br>
      <code>Research collaboration</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      参与清洗和标注约 3 TB 的招聘文本，微调 FinBERT 进行 ESG 分类。<br>
      I helped clean and label about 3 TB of job postings and fine-tuned FinBERT for ESG classification.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2023.05 – 2024.03</strong>　香港油尖旺区 / Yau Tsim Mong District, Hong Kong<br>
      <a href="https://chengshu228.github.io/#experience/job/polyu"><strong>香港理工大学</strong> · The Hong Kong Polytechnic University</a><br>
      助理研究员 · 自然语言处理<br>
      Research Assistant · Natural language processing
    </td>
    <td align="right" valign="top">
      <code>任职</code><br>
      <code>Employment</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      结合房地产新闻主题与金融时间序列，构建 LSTM 多因子模型，研究股价波动。<br>
      I built a multifactor LSTM model using real estate news topics and financial time series to study stock price movements.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.04 – 2022.08</strong>　上海市杨浦区 / Yangpu District, Shanghai<br>
      <a href="https://chengshu228.github.io/#experience/job/teaching"><strong>中国科学院大学、复旦大学</strong> · University of Chinese Academy of Sciences &amp; Fudan University</a><br>
      兼职讲师 · Python 与机器学习<br>
      Part-time Lecturer · Python &amp; machine learning
    </td>
    <td align="right" valign="top">
      <code>兼职</code><br>
      <code>Part-time</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      面向 80 余名硕博研究生讲授 Python 编程、数据分析和机器学习。<br>
      I taught Python, data analysis and machine learning to over 80 graduate students.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.03 – 2023.04</strong>　上海市杨浦区 / Yangpu District, Shanghai<br>
      <a href="https://chengshu228.github.io/#experience/job/fudan"><strong>复旦大学</strong> · Fudan University</a><br>
      博士后 · 计算机视觉<br>
      Postdoctoral Researcher · Computer vision
    </td>
    <td align="right" valign="top">
      <code>任职</code><br>
      <code>Employment</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      开发全视野病理切片分析系统，按中性粒细胞密度对 5 万余个图像块进行三级分类。<br>
      I developed a whole-slide imaging system that classified over 50,000 pathology image patches into three grades by neutrophil density.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2017.11 – 2018.01</strong>　北京市朝阳区 / Chaoyang District, Beijing<br>
      <a href="https://chengshu228.github.io/#experience/job/cas"><strong>中国科学院</strong> · Chinese Academy of Sciences</a><br>
      数据分析实习生 · 气象时间序列<br>
      Data Analyst Intern · Weather time series
    </td>
    <td align="right" valign="top">
      <code>实习</code><br>
      <code>Internship</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      整合多个城市十年的气象记录，分析降雨和气温的变化趋势。<br>
      I combined ten years of weather data from several cities to study rainfall and temperature trends.
    </td>
  </tr>
</table>

## [教育经历 · Education](https://chengshu228.github.io/#experience/education)

<table>
  <tr>
    <td valign="top" width="63%">
      <strong>2018.09 – 2022.01</strong>　北京市石景山区 / Shijingshan District, Beijing<br>
      <a href="https://chengshu228.github.io/#experience/education/phd"><strong>中国科学院大学</strong> · University of Chinese Academy of Sciences</a><br>
      博士 · 自然科学（固体地球物理学）<br>
      PhD · Natural Sciences (Solid Earth Geophysics)
    </td>
    <td align="right" valign="top">
      <code>双一流</code><br>
      <code>Double First-Class</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="63%">
      <strong>2015.09 – 2018.07</strong>　昆明市五华区 / Wuhua District, Kunming<br>
      <a href="https://chengshu228.github.io/#experience/education/masters"><strong>云南大学</strong> · Yunnan University</a><br>
      硕士 · 劳动经济学<br>
      Master’s degree · Labor Economics
    </td>
    <td align="right" valign="top">
      <code>211 工程</code><br>
      <code>Project 211</code><br>
      <code>双一流</code><br>
      <code>Double First-Class</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="63%">
      <strong>2011.09 – 2015.07</strong>　青岛市黄岛区 / Huangdao District, Qingdao<br>
      <a href="https://chengshu228.github.io/#experience/education/bachelors"><strong>青岛理工大学</strong> · Qingdao University of Technology</a><br>
      本科 · 计算机科学（网络工程）<br>
      Bachelor’s degree · Computer Science (Network Engineering)
    </td>
    <td align="right" valign="top">
      <code>省重点</code><br>
      <code>Provincial Key University</code>
    </td>
  </tr>
</table>

## [学术研究 · Research](https://chengshu228.github.io/#papers)

我在云南大学学习计量经济学与多因素分析。博士期间，我师从石耀霖院士，研究多尺度时间序列，参与了两项国家自然科学基金联合项目。后来，我把机器学习方法用于高层建筑供水管网的泄漏检测。

At Yunnan University, I studied econometrics and multivariable analysis. During my PhD, I studied multiscale time series under Prof. Yaolin Shi and contributed to two joint projects funded by the National Natural Science Foundation of China. I later applied machine learning to detect leaks in high-rise water systems.

<table>
  <tr>
    <td valign="top" width="76%">
      <strong>2026</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/review/"><strong>供水管网智能泄漏检测的挑战与研究方向</strong><br>AI-Based Leak Detection in Water Distribution Systems: A Review of Challenges and Future Directions</a><br>
      Shu Cheng &amp; Moez Louati<br>
      <em>Journal of Pipeline Systems Engineering and Practice</em><br>
      DOI <code>10.1061/JPSEA2/PSENG-2298</code><br>
      综述纳入 179 篇研究，分析现场数据稀缺、噪声和多源不确定性如何影响管网泄漏检测。<br>
      We reviewed 179 studies to examine how scarce field data, noise and multiple sources of uncertainty affect leak detection.<br>
      <a href="https://github.com/chengshu228/Challenges-in-Leak-Detection">8 张文献附表 / 8 supplementary tables</a> · <a href="https://scholar.google.com/scholar?q=%22AI-Based%20Leak%20Detection%20in%20Water%20Distribution%20Systems%3A%20A%20Review%20of%20Challenges%20and%20Future%20Directions%22">Google Scholar</a> · <a href="https://search.crossref.org/search/works?q=10.1061%2FJPSEA2%2FPSENG-2298">Crossref</a>
      <details><summary>引用格式 · Cite this paper</summary>
        <p>Cheng, S., &amp; Louati, M. (in press). AI-based leak detection in water distribution systems: A review of challenges and future directions. <em>Journal of Pipeline Systems Engineering and Practice</em>. https://doi.org/10.1061/JPSEA2/PSENG-2298</p>
        <a href="https://chengshu228.github.io/papers/review/">复制 APA、BibTeX 或 DOI · Copy APA, BibTeX or DOI</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>已录用</code><br>
      <code>Accepted</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2026</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/transfer/"><strong>从水力仿真到高层建筑现场的泄漏检测</strong><br>Transferring leak detectors from simulation to high-rise buildings</a><br>
      迁移学习 / Transfer learning
    </td>
    <td align="right" valign="top">
      <code>在审</code><br>
      <code>Under review</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2026</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/fusion/"><strong>压力信号能否独立完成高层建筑泄漏检测？</strong><br>How far can pressure alone go in leak detection?</a><br>
      多模态感知 / Multimodal sensing
    </td>
    <td align="right" valign="top">
      <code>在审</code><br>
      <code>Under review</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2026</strong> · 参与研发 / Research contributor<br>
      <a href="https://chengshu228.github.io/papers/patent/"><strong>用于检测住宅楼供水管网泄漏的系统及方法</strong><br>System and method for detecting leaks in residential water networks</a><br>
      发明专利申请号 / Application no. 202610610104.7
    </td>
    <td align="right" valign="top">
      <code>专利申请</code><br>
      <code>Patent application</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2026</strong> · 共同第一作者 / Co-first author<br>
      <a href="https://chengshu228.github.io/papers/percolation/"><strong>二维渗流模型与临界状态识别</strong><br>Machine Learning Percolation Model</a><br>
      <a href="https://arxiv.org/abs/2101.08928"><strong>预印本 / Preprint (2021)</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Percolation_Model_ML"><strong>GitHub</strong></a>
    </td>
    <td align="right" valign="top">
      <code>在审</code><br>
      <code>Under review</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025.03</strong> · 合作作者 / Co-author<br>
      <a href="https://chengshu228.github.io/papers/california/"><strong>基于 LSTM 神经网络的南加州中期地震预测</strong><br>Medium-term prediction of earthquakes in Southern California using LSTM neural network</a><br>
      <a href="https://html.rhhz.net/ZGKXYDXXB/1689212769576-766955186.htm"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Earthquake_LSTM/tree/main/California_V2"><strong>GitHub · 相关代码 / Related code</strong></a><br>
      <em>中国科学院大学学报 / Journal of University of Chinese Academy of Sciences</em> 42(2), 199–208
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/iahr-sg/"><strong>基于机器学习的建筑供水管道泄漏检测</strong><br>Machine Learning for Building Water Pipeline Leak Detection</a><br>
      第 41 届 IAHR 世界大会 · 新加坡<br>41st IAHR World Congress · Singapore
    </td>
    <td align="right" valign="top">
      <code>会议</code><br>
      <code>Conference</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/iahr-br/"><strong>高层建筑供水系统的物理约束混合学习与泄漏诊断</strong><br>Physics-Informed Hybrid Learning for Predictive Leak Diagnostics in High-Rise Water Systems</a><br>
      IAHR 瞬变流国际会议 · 巴西<br>International IAHR Meeting on Transient Flows · Brazil
    </td>
    <td align="right" valign="top">
      <code>会议</code><br>
      <code>Conference</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.09</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/sun/"><strong>基于神经网络预测太阳黑子变化</strong><br>Predicting sunspot variations through neural network</a><br>
      <a href="https://html.rhhz.net/ZGKXYDXXB/1635324143468-546264003.htm"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Sunspot_ANN"><strong>GitHub</strong></a><br>
      <em>中国科学院大学学报 / Journal of University of Chinese Academy of Sciences</em> 39(5), 615–626
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.01</strong> · 合作作者 / Co-author<br>
      <a href="https://chengshu228.github.io/papers/sichuan/"><strong>长短时记忆神经网络在中期地震预报中的探索——以川滇地区为例</strong><br>Exploring intermediate-term earthquake forecasting in Sichuan and Yunnan with LSTMs</a><br>
      <a href="https://www.researchgate.net/publication/359106562_2022_zhangduanshijiyishenjingwangluozaizhongqidezhenyubaozhongdetansuo--yichuandiandequweili"><strong>论文原文（作者版） / Author copy</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Earthquake_LSTM/tree/main/chuandian"><strong>GitHub · 相关代码 / Related code</strong></a><br>
      <em>地球物理学报 / Chinese Journal of Geophysics</em> 65(1), 12–25
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.01</strong> · 合作作者 / Co-author<br>
      <a href="https://chengshu228.github.io/papers/wenchuan/"><strong>运用 LSTM 神经网络对川滇地区的地震中期预报——回溯性预测 2008 年汶川 Ms 8.0 地震的探索</strong><br>A retrospective LSTM study of the 2008 Wenchuan earthquake</a><br>
      <a href="https://html.rhhz.net/ZGKXYDXXB/1634086078925-441599902.htm"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Earthquake_LSTM/tree/main/chuandian"><strong>GitHub · 相关代码 / Related code</strong></a><br>
      <em>中国科学院大学学报 / Journal of University of Chinese Academy of Sciences</em> 39(1)
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2021</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/karst/"><strong>华北岩溶泉流量波动的机器学习预测</strong><br>Machine Learning for Predicting Discharge Fluctuation of a Karst Spring in North China</a><br>
      <a href="https://link.springer.com/article/10.1007/s11600-020-00522-0"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Spring_LSTM"><strong>GitHub</strong></a><br>
      <em>Acta Geophysica 69, 257–270</em>
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
</table>

### 博士论文 · Doctoral dissertation

[《基于机器学习的时间序列分析：以太阳黑子、泉流量和地震预报为例》](https://github.com/chengshu228/phd-thesis)<br>
[*Time series analysis based on machine learning: The cases of sunspot, spring discharge and earthquake prediction*](https://github.com/chengshu228/phd-thesis)

预测太阳活动、泉流量和地震活动，分别需要多长的观测历史？我在博士论文中比较了不同观测窗口和预测时长下的模型表现。

How much historical data do we need to forecast solar activity, spring discharge and seismic activity? I compared model performance across different observation windows and forecast horizons.

[博士论文 LaTeX 源码 · Dissertation source](https://github.com/chengshu228/phd-thesis)　·　[论文详情 · Dissertation details](https://chengshu228.github.io/projects/thesis/index.html)

### 研究代码 · Research code

- [**太阳活动 · Solar activity**](https://github.com/chengshu228/Sunspot_ANN) · [论文详情 · Paper details](https://chengshu228.github.io/papers/sun/)<br>
  分析 300 多年的太阳黑子观测数据，按 13 个纬度带重建蝴蝶图。<br>
  I used over 300 years of sunspot observations to reconstruct the solar butterfly diagram across 13 latitude bands.
- [**泉流量预测 · Spring discharge forecasting**](https://github.com/chengshu228/Spring_LSTM) · [项目详情 · Project details](https://chengshu228.github.io/projects/spring/index.html)<br>
  利用 32 年降水和泉流量记录，比较多层感知机、LSTM 和支持向量回归。<br>
  I used 32 years of rainfall and discharge records to compare a multilayer perceptron, an LSTM and support vector regression.
- [**地震目录 · Earthquake catalogs**](https://github.com/chengshu228/Earthquake_LSTM) · [项目详情 · Project details](https://chengshu228.github.io/projects/fault/index.html)<br>
  基于历史地震目录回溯检验 LSTM 的预测表现。<br>
  I tested an LSTM retrospectively using historical earthquake catalogs.
- [**二维渗流 · 2D percolation**](https://github.com/chengshu228/Percolation_Model_ML) · [项目详情 · Project details](https://chengshu228.github.io/projects/lattice/index.html)<br>
  比较四种卷积网络，并用变分自编码器生成扰动样本，研究渗流临界状态的识别。<br>
  I compared four CNN architectures and used a variational autoencoder to generate perturbed samples for identifying the percolation threshold.

---

<p align="center">
  <a href="https://github.com/chengshu228/chengshu228.github.io">网站源码 · Website source</a> &nbsp; · &nbsp; <a href="mailto:cheng.shu228@mail.com">Email</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/shu-cheng-06986b335/">LinkedIn</a>
</p>
