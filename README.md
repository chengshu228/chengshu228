<p align="center">
<a href="https://chengshu228.github.io/">
  <picture>
    <source media="(max-width: 600px)" srcset="./profile-mobile.svg">
    <img width="100%" src="./profile.svg" alt="程术 Shu Cheng · 具身智能算法工程师 · 中国科学院大学博士">
  </picture>
</a>
</p>

<p align="center">
  <a href="https://chengshu228.github.io/">中文主页</a> ·
  <a href="https://chengshu228.github.io/en/">Portfolio</a> ·
  <a href="https://chengshu228.github.io/en/papers/">Papers</a> ·
  <a href="https://www.linkedin.com/in/shu-cheng-06986b335/">LinkedIn</a> ·
  <a href="mailto:cheng.shu228@mail.com">Email</a>
</p>

我在上海研发服务机器人的视觉感知与运动控制算法，关注视觉语言动作模型（VLA）、世界模型与世界动作模型（WAM）。我用仿真比较抓取策略，也在真机上验证访客识别与等候意图判断。

I build perception and motion control systems for service robots in Shanghai. My work spans robot learning, world models and vision, from comparing manipulation policies in simulation to testing how a robot responds to visitors.

`Isaac Lab` `MuJoCo` `RoboTwin 2.0` `ROS 2` `PyTorch` `ONNX`

## 代表项目 · Selected work

<a href="https://chengshu228.github.io/assets/g1-six.mp4"><img align="right" width="31%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/g1-six-cover.webp" alt="宇树 G1 六段连跳仿真视频 · Watch the G1 dance in MuJoCo"></a>

**[宇树 G1 舞蹈与平衡控制](https://chengshu228.github.io/projects/g1/) · [Humanoid motion control](https://chengshu228.github.io/en/projects/g1/)**  
一套策略控制 29 个关节，在 MuJoCo 中完成 41.2 秒六段连跳。1,152 次主测试均完成全程跟踪。  
One policy controlled 29 joints through a 41.2-second routine in all 1,152 main simulation trials.  
[播放仿真视频 · Watch simulation](https://chengshu228.github.io/assets/g1-six.mp4) · [真机挥手 · Hardware test](https://chengshu228.github.io/articles/g1-wave/)

**[单臂垃圾拾取与投放](https://chengshu228.github.io/projects/arm/) · [Robot manipulation](https://chengshu228.github.io/en/projects/arm/)**  
我独立搭建 RoboTwin 2.0 评测环境，试测了 19 个 VLA/WAM 候选模型，其中 12 个在相同条件下完成全部 50 项任务。随后在 MuJoCo 中对比 π0.5 与 GR00T 的抓取与投放表现。  
I screened 19 VLA/WAM models in RoboTwin, compared 12 on the same 50 tasks and tested π0.5 and GR00T in MuJoCo. [评测方法 · Benchmark design](https://chengshu228.github.io/en/articles/robotwin/)

**[迎宾机器人视觉感知](https://chengshu228.github.io/projects/vision/) · [Robot vision](https://chengshu228.github.io/en/projects/vision/)**  
我用距离、朝向和停留时间判断访客是否在等候，也研究客房物品检测与实例分割，用几何规则判断花洒是否归位。  
I used orientation and dwell time to identify waiting visitors. My room inspection work combines object detection, segmentation experiments and ROS 2 placement checks. [客房巡检 · Room inspection](https://chengshu228.github.io/projects/inspect/)

**[香港科大 ITF 智能管网](https://chengshu228.github.io/projects/pipes/) · [HKUST Smart Pipes](https://chengshu228.github.io/en/projects/pipes/)**  
用水力仿真数据预训练模型，再用少量实测数据微调，高层住宅现场泄漏检测 F1 达到 0.94。  
A leak detector trained on hydraulic simulations and fine-tuned on field data achieved an F1 of 0.94 in a high-rise building. [综述附表 · Review tables](https://github.com/chengshu228/Challenges-in-Leak-Detection)

[实验记录 · Experiments](https://github.com/chengshu228/chengshu228/blob/main/docs/projects.md) · [全部项目 · Projects](https://chengshu228.github.io/en/projects/)

## 开源研究 · Research code

- **地学时间序列 · Time series**　[地震目录 · Seismicity](https://github.com/chengshu228/Earthquake_LSTM) · [太阳黑子 · Sunspots](https://github.com/chengshu228/Sunspot_ANN) · [泉流量 · Spring discharge](https://github.com/chengshu228/Spring_LSTM)
- **物理建模 · Physics**　[断层反演 · Fault inversion](https://github.com/chengshu228/Fault_Inverse_CNN) · [渗流相变 · Percolation](https://github.com/chengshu228/Percolation_Model_ML)
- **序列与文本 · Sequences and text**　[质谱转 SMILES · Mass spectra](https://github.com/chengshu228/MassSpectra) · [中文主题与情感 · Chinese NLP](https://github.com/chengshu228/Computational_Communication_NLP)

## 技术文章 · Selected writing

- [具身智能数据采集｜路线、方法与规模化思考](https://chengshu228.github.io/articles/embodied-data/) · [Collecting data for embodied AI at scale](https://chengshu228.github.io/en/articles/embodied-data/)
- [83.3% 的成功率一定比 70% 好吗？](https://chengshu228.github.io/articles/robotwin-coverage/) · [Comparing policies with unequal task coverage](https://chengshu228.github.io/en/articles/robotwin-coverage/)
- [如何判断物品分割结果中的高权重区域？](https://chengshu228.github.io/articles/object-segmentation/) · [Interpreting segmentation weights](https://chengshu228.github.io/en/articles/object-segmentation/)
- [从 GPU 服务器向 G1 下发挥手任务](https://chengshu228.github.io/articles/g1-wave/) · [Remote control of a physical G1](https://chengshu228.github.io/en/articles/g1-wave/)

[全部文章](https://chengshu228.github.io/articles/) · [All articles](https://chengshu228.github.io/en/articles/)

[前沿科学研究](https://chengshu228.github.io/articles/#articles/field/frontier-science) · [Frontier Science Research](https://chengshu228.github.io/en/articles/#articles/field/frontier-science)

## 研究经历 · Background

中国科学院大学博士，拥有 8 年以上机器学习研究与应用经验（含博士阶段）。曾在复旦大学和香港科技大学从事博士后研究，在香港理工大学担任助理研究员。

I earned my PhD at the University of Chinese Academy of Sciences. My 8+ years in machine learning include doctoral research, postdoctoral work at Fudan University and HKUST, and a Research Associate role at The Hong Kong Polytechnic University.

[经历与论文引用 · Research and citations](https://github.com/chengshu228/chengshu228/blob/main/docs/research.md) · [博士论文 · Dissertation](https://github.com/chengshu228/phd-thesis) · [关于我 · About](https://chengshu228.github.io/en/about/)

*Make it work, make it right, make it fast.*
