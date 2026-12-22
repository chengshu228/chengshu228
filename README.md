<a href="https://chengshu228.github.io/"><img width="100%" src="./profile.svg" alt="程术 Shu Cheng · 具身智能算法工程师 · 地球物理学博士 · Robotics and Embodied AI"></a>

<p align="center">
  <a href="https://chengshu228.github.io/"><strong>个人主页 · Portfolio</strong></a> &nbsp; · &nbsp; <a href="https://chengshu228.github.io/#projects">项目 · Projects</a> &nbsp; · &nbsp; <a href="https://chengshu228.github.io/#papers">论文 · Papers</a> &nbsp; · &nbsp; <a href="https://chengshu228.github.io/#about">关于我 · About</a>
</p>

I’m Shu Cheng, a robotics engineer with a PhD in geophysics. My research began with time series in Earth and solar science. Today I build vision systems for robots and train humanoids to learn motion from video.

## 机器人项目 · Robotics

### 宇树 G1 · 从单目视频到全身动作

我把 Whip 舞段映射到 G1 的 29 个关节，根据支撑脚设计起步和收尾动作，再用两套物理引擎独立验证同一策略。

下表记录了轻微起步扰动下的稳定收尾次数。每组运行 64 次，结果仅限 Whip 舞段的仿真测试。

| 仿真环境 | 原策略 | 优化后 |
| :--- | ---: | ---: |
| Isaac Lab · PyTorch | 8 / 64 | **64 / 64** |
| MuJoCo · ONNX | 2 / 64 | **64 / 64** |

[观看双仿真对比 · 23 秒](https://chengshu228.github.io/assets/whip.mp4) &nbsp; · &nbsp; [更多机器人项目](https://chengshu228.github.io/#projects)

### 迎宾机器人 · 端侧感知

机器人应该在什么时候打招呼？我用 ROS 2 和 OpenCV 估计访客距离与停留时间。遇到遮挡或跟踪歧义时，系统会重新计时。原始画面留在设备上，节点只发布结构化观测。

### RoboTwin · 双臂操作评测

我参与了 RoboTwin 2.0 的策略评测。每轮完整测试覆盖 **50 项任务**，每项在标准和随机化场景各运行 10 次，共 **1,000 回合**。部分任务的结果单独记录，便于按相同条件比较模型。

## 地球物理与机器学习 · Research

需要多长的观测历史，才能预测接下来的变化？我的博士论文比较了不同时间窗口对太阳黑子、泉流量和地震序列预测的影响。

[太阳黑子预测](https://github.com/chengshu228/Sunspot_ANN) &nbsp; · &nbsp; [泉流量预测](https://github.com/chengshu228/Spring_LSTM) &nbsp; · &nbsp; [地震序列建模](https://github.com/chengshu228/Earthquake_LSTM) &nbsp; · &nbsp; [博士论文源码](https://github.com/chengshu228/phd-thesis)

<details>
<summary><strong>教育经历 · Education</strong></summary>

- **2022.01**　中国科学院大学 · 地球物理学博士
- **2018.07**　云南大学 · 劳动经济学硕士
- **2015.07**　青岛理工大学 · 计算机科学学士

</details>

---

<p align="center">
  <a href="mailto:cheng.shu228@mail.com">Email</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/shu-cheng-b7a490224/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.researchgate.net/profile/Shu-Cheng-18">ResearchGate</a>
</p>
