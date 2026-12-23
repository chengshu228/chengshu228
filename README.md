<p align="center"><strong><a href="https://github.com/chengshu228/chengshu228/blob/main/README.md">简体中文</a></strong> · <a href="https://github.com/chengshu228/chengshu228/blob/main/README.en.md">English</a></p>

<p align="center">
<a href="https://chengshu228.github.io/">
  <picture>
    <source media="(max-width: 600px)" srcset="./profile-mobile.svg">
    <img width="100%" src="./profile.svg" alt="程术 Shu Cheng · 具身智能算法工程师 · 中国科学院大学博士">
  </picture>
</a>
</p>

<p align="center">
  <a href="https://chengshu228.github.io/">个人主页</a> ·
  <a href="https://chengshu228.github.io/papers/">学术研究</a> ·
  <a href="https://www.linkedin.com/in/shu-cheng-06986b335/">LinkedIn</a> ·
  <a href="mailto:cheng.shu228@mail.com">邮箱</a>
</p>

<p align="center">
  <a href="#代表项目">代表项目</a>&ensp;<a href="#开源研究">开源研究</a>&ensp;<a href="#技术文章">技术文章</a>&ensp;<a href="#研究经历">研究经历</a>
</p>

我在上海研发服务机器人的视觉感知与运动控制算法，关注视觉语言动作模型（VLA）、世界模型与世界动作模型（WAM）。我用仿真比较抓取策略，也在真机上验证访客识别与等候意图判断。

`Isaac Lab` `MuJoCo` `RoboTwin 2.0` `ROS 2` `PyTorch` `ONNX`

## 代表项目

**[宇树 G1 舞蹈与平衡控制](https://chengshu228.github.io/projects/g1/)**<br>
<a href="https://chengshu228.github.io/assets/g1-six.mp4"><img align="right" width="31%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/g1-six-cover.webp" alt="宇树 G1 六段连跳仿真视频"></a>
一套策略控制 29 个关节，在 MuJoCo 中完成 41.2 秒六段连跳。1,152 次主测试均完成全程跟踪。  
[播放仿真视频](https://chengshu228.github.io/assets/g1-six.mp4) · [真机挥手](https://chengshu228.github.io/articles/g1-wave/)

**[单臂垃圾拾取与投放](https://chengshu228.github.io/projects/arm/)**  
我独立搭建 RoboTwin 2.0 评测环境，试测了 19 个 VLA/WAM 候选模型，其中 12 个在相同条件下完成全部 50 项任务。随后在 MuJoCo 中对比 π0.5 与 GR00T 的抓取与投放表现。  
[评测方法](https://chengshu228.github.io/articles/robotwin/)

**[迎宾机器人视觉感知](https://chengshu228.github.io/projects/vision/)**  
我用距离、朝向和停留时间判断访客是否在等候。在客房巡检中，我研究物品检测与实例分割，并通过 ROS 2 接入几何规则，判断花洒是否归位。  
[客房巡检](https://chengshu228.github.io/projects/inspect/)

**[香港科大 ITF 智能管网](https://chengshu228.github.io/projects/pipes/)**  
用水力仿真数据预训练模型，再用少量实测数据微调，高层住宅现场泄漏检测 F1 达到 0.94。  
[综述附表](https://github.com/chengshu228/Challenges-in-Leak-Detection)

[实验记录](https://github.com/chengshu228/chengshu228/blob/main/docs/projects.md) · [全部项目](https://chengshu228.github.io/projects/)

## 开源研究

- **地学时间序列**　[地震目录](https://github.com/chengshu228/Earthquake_LSTM) · [太阳黑子](https://github.com/chengshu228/Sunspot_ANN) · [泉流量](https://github.com/chengshu228/Spring_LSTM)
- **物理建模**　[断层反演](https://github.com/chengshu228/Fault_Inverse_CNN) · [渗流相变](https://github.com/chengshu228/Percolation_Model_ML)
- **序列与文本**　[质谱转 SMILES](https://github.com/chengshu228/MassSpectra) · [中文主题与情感](https://github.com/chengshu228/Computational_Communication_NLP)

## 技术文章

- [具身智能学习路线｜ACT、VLA、WAM 与机器人评测](https://chengshu228.github.io/articles/embodied-ai-roadmap/)
- [机器人英文论文精读｜三遍阅读、费曼讲解与学术英语](https://chengshu228.github.io/articles/robotics-paper-reading/)
- [具身智能数据采集｜路线、方法与规模化思考](https://chengshu228.github.io/articles/embodied-data/)
- [83.3% 的成功率一定比 70% 好吗？](https://chengshu228.github.io/articles/robotwin-coverage/)
- [如何判断物品分割结果中的高权重区域？](https://chengshu228.github.io/articles/object-segmentation/)
- [从 GPU 服务器向 G1 下发挥手任务](https://chengshu228.github.io/articles/g1-wave/)

<details>
<summary>全部 20 篇技术文章</summary>

1. [Robot Paper List](https://chengshu228.github.io/articles/robot-paper-list/)
2. [PICO 4 Ultra 与宇树 G1 遥操作数据采集](https://chengshu228.github.io/articles/pico-g1-teleoperation/)
3. [具身智能学习路线｜ACT、VLA、WAM 与机器人评测](https://chengshu228.github.io/articles/embodied-ai-roadmap/)
4. [机器人英文论文精读｜三遍阅读、费曼讲解与学术英语](https://chengshu228.github.io/articles/robotics-paper-reading/)
5. [机器人强化学习仿真平台综述](https://chengshu228.github.io/articles/robot-rl-simulators/)
6. [具身智能数据采集｜路线、方法与规模化思考](https://chengshu228.github.io/articles/embodied-data/)
7. [机器人硬件概览｜以机械臂抓取为例](https://chengshu228.github.io/articles/robot-hardware/)
8. [基于 X-AnyLabeling 的 AI 辅助标注与 YOLO模型训练](https://chengshu228.github.io/articles/room-annotation/)
9. [重大决策前，先让 AI 唱反调](https://chengshu228.github.io/articles/decision-prompts/)
10. [论文汇报与代码库解读｜三组可直接复制的提示词](https://chengshu228.github.io/articles/research-prompts/)
11. [物品识别与分割｜篮子没动，为什么权重也是 255？](https://chengshu228.github.io/articles/object-segmentation/)
12. [如何用 RoboTwin 为单臂垃圾拾取筛选策略？](https://chengshu228.github.io/articles/robotwin/)
13. [同一篇论文有两个准确率，大模型该怎么查表？](https://chengshu228.github.io/articles/review-retrieval/)
14. [在 MuJoCo 里，VLA 的一段动作该跑多久？](https://chengshu228.github.io/articles/action-clock/)
15. [怎样用大语言模型给招聘文本标注 ESG 议题](https://chengshu228.github.io/articles/esg-labeling/)
16. [RoboTwin 评测中，83.3% 的成功率一定比 70% 好吗？](https://chengshu228.github.io/articles/robotwin-coverage/)
17. [迎宾 Agent 如何避免向同一位访客反复问好？](https://chengshu228.github.io/articles/greeting-agent/)
18. [Agent 如何做决策？从视觉模型评测到机器人抓取](https://chengshu228.github.io/articles/agent-loop/)
19. [机器人代码库的两种更新方式](https://chengshu228.github.io/articles/robot-updates/)
20. [用 GPU 服务器远程控制宇树 G1 挥手](https://chengshu228.github.io/articles/g1-wave/)

</details>

[按主题浏览](https://chengshu228.github.io/articles/)

[前沿科学研究](https://chengshu228.github.io/articles/#articles/field/frontier-science)

## 研究经历

中国科学院大学博士，拥有 8 年以上机器学习研究与应用经验（含博士阶段）。曾在复旦大学和香港科技大学从事博士后研究，在香港理工大学担任助理研究员。

[经历与论文引用](https://github.com/chengshu228/chengshu228/blob/main/docs/research.md) · [博士论文](https://github.com/chengshu228/phd-thesis) · [关于我](https://chengshu228.github.io/about/)

*先让它运行，再把它做对，最后把它做快。*
