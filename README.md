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

I benchmarked **13 robot manipulation models** in RoboTwin and tested how well a humanoid dance policy handles disturbances in **Isaac Lab and MuJoCo**.

## 机器人项目 · Robotics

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

### [RoboTwin · 双臂策略评测](https://chengshu228.github.io/projects/robotwin/)

我独立搭建覆盖 **50 项操作任务**的评测环境，实测 **13 个 VLA 和 WAM 模型**，比较任务表现与 GPU 需求。完整评测为 1,000 回合，每项任务在标准与随机化场景各运行 10 次。部分模型只公开了少数任务的权重，我按实际覆盖范围单独统计。

### [机械臂仿真 · 开盖与取放](https://chengshu228.github.io/projects/arm/)

我在 MuJoCo 中搭建了开盖和物品取放两个场景，验证物体接触和双相机渲染，接入控制器与 π0.5 策略，整理可重复运行的场景配置。

### [迎宾机器人 · 什么时候该打招呼？](https://chengshu228.github.io/projects/vision/)

人群短暂遮挡后，机器人可能把两位访客的停留时间加在一起。我用相机标定结果估计距离，跟踪出现歧义时重新计时。联调时，我逐项比对视觉测试台、ROS 2 消息与下游接收端的同一条观测，区分识别误差和传输问题。

### [客房巡检 · 花洒归位判定](https://chengshu228.github.io/projects/inspect/)

我把手柄与支架的相对位置拆成三项几何检查，用 **31 个支架样本**离线回放。只有未标注照片时，服务返回“未知”。

## 从传感器到模型 · Applied research

- [**香港科技大学 · 高层住宅供水管网**](https://chengshu228.github.io/projects/pipes/)　我主导香港 ITF 项目的算法研究，用水力仿真数据预训练 1D-CNN，再用少量现场数据微调。现场泄漏检测 **F1 达到 0.94**。在独立的关阀实验中，单压力信号的 F1 为 0.9851，融合流量后为 0.9924，可据此衡量增设传感器的收益。
- [**复旦大学 · 病理视觉**](https://chengshu228.github.io/projects/wsi/)　我用迁移学习按中性粒细胞密度对 **5 万余个病理图像块**进行三级分类，图像块分类准确率为 **96%**。
- [**南方科技大学 · 招聘文本研究**](https://chengshu228.github.io/projects/esg/)　我参与清洗约 **3 TB** 非结构化招聘文本，结合大语言模型标注与人工复核，微调 FinBERT 区分环境、社会和非 ESG 文本。

[研究成果与论文](https://chengshu228.github.io/#papers) &nbsp; · &nbsp; [泄漏检测综述附表](https://github.com/chengshu228/Challenges-in-Leak-Detection) &nbsp; · &nbsp; [博士论文源码](https://github.com/chengshu228/phd-thesis)

<details>
<summary><strong>工作与项目经历 · Experience</strong></summary>

- **2026.09 至今**　上海中露科技集团有限公司 · 算法工程师，负责机器人视觉、策略评测、仿真与 ROS 2 联调。
- **2025.12 – 2026.08**　HYELE Limited · 兼职数据科学家，研究供水管网异常检测和工业故障诊断。
- **2024.09 – 2025.12**　香港科技大学 · 多模态算法博士后，主导香港 ITF 智能管道项目的算法研究与合作对接。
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

- [太阳活动](https://github.com/chengshu228/Sunspot_ANN)　分析 300 多年的观测，并用 13 个纬度分区重建太阳黑子蝴蝶图。
- [泉流量预测](https://github.com/chengshu228/Spring_LSTM)　基于 32 年降水与流量数据，比较多层感知机、LSTM 和支持向量回归。
- [地震目录](https://github.com/chengshu228/Earthquake_LSTM)　对历史地震序列开展回溯检验。
- [二维渗流](https://github.com/chengshu228/Percolation_Model_ML)　比较四种 CNN 架构，用变分自编码器生成扰动样本，研究临界状态识别。

2025 年，我在新加坡和巴西的 IAHR 会议展示管网研究。2026 年，第一作者泄漏检测综述获 *Journal of Pipeline Systems Engineering and Practice* 录用。我还参与了住宅楼供水管网泄漏检测的发明专利申请。

</details>

<details>
<summary><strong>Research &amp; engineering in English</strong></summary>

I build perception systems for service robots and evaluate manipulation policies. I set up a RoboTwin benchmark covering 50 tasks and compared 13 vision-language-action and world-action models, reporting partial task coverage separately. For Unitree G1, I tested the same dance policy in Isaac Lab and MuJoCo. Full-body results are from simulation. My work on the physical robot is limited to the arms.

At HKUST, I led algorithm development for an ITF-funded smart-pipes project. A model pretrained on hydraulic simulations reached an F1 score of 0.94 in field tests. At Fudan, I worked on three-way classification of more than 50,000 pathology image patches, achieving 96% patch-level accuracy.

I hold a PhD in solid Earth geophysics from the University of Chinese Academy of Sciences. My earlier work connects time-series prediction, scientific machine learning and transfer learning.

</details>

---

<p align="center">
  <a href="mailto:cheng.shu228@mail.com">Email</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/shu-cheng-b7a490224/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.researchgate.net/profile/Shu-Cheng-18">ResearchGate</a>
</p>
