<p align="center">
<a href="https://chengshu228.github.io/">
  <picture>
    <source media="(max-width: 600px)" srcset="./profile-mobile.svg">
    <img width="100%" src="./profile.svg" alt="程术 Shu Cheng · 具身智能算法工程师 · 中国科学院大学博士">
  </picture>
</a>
</p>

<p align="center">
  <a href="https://chengshu228.github.io/"><strong>主页&nbsp;Home</strong></a> &nbsp; <a href="https://chengshu228.github.io/#projects">项目&nbsp;Projects</a> &nbsp; <a href="https://chengshu228.github.io/#experience">经历&nbsp;CV</a> &nbsp; <a href="https://chengshu228.github.io/#papers">论文&nbsp;Papers</a> &nbsp; <a href="https://chengshu228.github.io/#articles">文章&nbsp;Blog</a>
</p>

我在上海研发服务机器人的视觉感知与运动控制算法。博士毕业于中国科学院大学，先后在复旦大学、香港理工大学和香港科技大学从事博士后研究。

我正在为**迎宾机器人**编排舞蹈，用 Isaac Lab 训练运动控制策略，让机器人在起舞、转身换步和收尾时保持平衡。宇树 G1 的[六段连跳](https://chengshu228.github.io/assets/g1-six.mp4)已在 MuJoCo 中完成仿真试验。我还通过 ROS 2 将人物属性识别、表情识别等视觉算法部署到商用机器人上，并完成了相机标定和接口联调。

在**查房机器人**项目中，我负责基于客房图像的垃圾识别、定位与单臂抓取。我在 MuJoCo 中接入 π0.5 和 GR00T，对比了两者在单臂抓取、移动和投放垃圾任务上的表现。

我研究视觉语言动作模型（VLA）、世界动作模型（WAM）和世界模型。我独立搭建了覆盖 **50 项通用操作任务**的 [RoboTwin 2.0](https://github.com/chengshu228/robotwin-eval-kit) 评测环境，按各模型支持的任务，比较了 **19 个模型**的成功率、跨场景表现和 GPU 需求。

<details>
<summary><strong>更多研究经历</strong></summary>

从博士阶段至今，我积累了 **8 年以上**的机器学习研究与工程实践经验。

在香港科技大学，我主导了香港创新及科技基金（ITF）资助的[智能管网项目](https://chengshu228.github.io/projects/pipes/)的算法研究，并对接政府部门和合作企业。我先用水力仿真数据预训练模型，再用少量现场数据微调。在高层住宅现场测试中，泄漏检测的 **F1 分数达到 0.94**。这套从仿真迁移到真实场景的方法，与机器人领域的 Sim-to-Real 相通。

此前，我在南方科技大学微调 FinBERT，识别[招聘文本](https://chengshu228.github.io/projects/esg/)中的环境与社会信息。在香港理工大学，我研究[房地产新闻主题与股价波动](https://chengshu228.github.io/projects/finance/)的关系。在复旦大学，我按中性粒细胞密度对[病理图像块](https://chengshu228.github.io/projects/wsi/)进行分级。博士期间，我用机器学习研究[太阳黑子、泉流量和地震序列](https://chengshu228.github.io/index.html#papers/study/thesis)。

</details>

<details>
<summary><strong>About me · English</strong></summary>

I develop visual perception and motion control algorithms for service robots in Shanghai. I earned my PhD at the University of Chinese Academy of Sciences and went on to conduct postdoctoral research at Fudan University, The Hong Kong Polytechnic University and the Hong Kong University of Science and Technology.

I choreograph dances for a **reception robot** and train motion control policies in Isaac Lab to keep it balanced as it starts, turns, changes steps and comes to a stop. I tested a [six-part dance routine](https://chengshu228.github.io/assets/g1-six.mp4) on a simulated Unitree G1 in MuJoCo. I also used ROS 2 to deploy vision algorithms for person attribute recognition and facial expression recognition on commercial robots, calibrated the cameras and tested the interfaces end to end.

For a **room inspection robot**, I work on detecting and locating litter in guest-room images and guiding a single arm to pick it up. I integrated π0.5 and GR00T into MuJoCo and compared how the two policies guided a single arm to grasp, move and release litter.

I study vision-language-action models (VLAs), world action models (WAMs) and world models. I independently set up a [RoboTwin 2.0](https://github.com/chengshu228/robotwin-eval-kit) benchmark covering **50 general manipulation tasks**. I evaluated **19 models** on the tasks each supported, comparing success rates, performance across scenes and GPU requirements.

**More research experience**

Including my doctoral work, I have **over eight years** of experience in machine learning research and engineering.

At the Hong Kong University of Science and Technology, I led algorithm research for a [smart water network project](https://chengshu228.github.io/projects/pipes/) funded by Hong Kong’s Innovation and Technology Fund (ITF) and worked with government agencies and industry partners. I pretrained a leak detection model on hydraulic simulations and fine-tuned it with a small amount of field data. The model achieved an **F1 score of 0.94** in field tests in a high-rise residential building. This approach to transferring a model from simulation to the real world parallels Sim-to-Real in robotics.

Earlier, at Southern University of Science and Technology, I fine-tuned FinBERT to identify environmental and social information in [job postings](https://chengshu228.github.io/projects/esg/). At The Hong Kong Polytechnic University, I studied the relationship between [real estate news topics and stock price movements](https://chengshu228.github.io/projects/finance/). At Fudan University, I graded [pathology image patches](https://chengshu228.github.io/projects/wsi/) by neutrophil density. During my PhD, I used machine learning to study [sunspot activity, spring discharge and earthquake sequences](https://chengshu228.github.io/index.html#papers/study/thesis).

</details>

<details>
<summary><strong>按研究问题查找代码 · Research code by topic</strong></summary>

| 想看什么 · Topic | 直接打开 · Start here |
| --- | --- |
| 管网泄漏检测 · Leak detection | [8 张文献补充表](https://github.com/chengshu228/Challenges-in-Leak-Detection) |
| 质谱与分子结构 · Molecular structures | [Seq2Seq](https://github.com/chengshu228/MassSpectra/tree/seq2seq) · [Transformer](https://github.com/chengshu228/MassSpectra/tree/transformer) |
| 时间序列 · Time series | [太阳黑子](https://github.com/chengshu228/Sunspot_ANN) · [龙子祠泉](https://github.com/chengshu228/Spring_LSTM) · [地震序列](https://github.com/chengshu228/Earthquake_LSTM) |
| 计算物理与反演 · Physics and inversion | [渗流相变](https://github.com/chengshu228/Percolation_Model_ML) · [断层反演](https://github.com/chengshu228/Fault_Inverse_CNN) |
| 中文文本分析 · Chinese NLP | [评论主题与情感分析](https://github.com/chengshu228/Computational_Communication_NLP) |
| 博士论文 · Dissertation | [论文 PDF 与 LaTeX 源码](https://github.com/chengshu228/phd-thesis) |

</details>

## 代表项目 · Selected projects

<a href="https://chengshu228.github.io/projects/g1/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/g1-six-cover.webp" alt="G1 六段连跳仿真 · G1 dance simulation"></a>

### [迎宾机器人｜舞蹈与平衡控制](https://chengshu228.github.io/projects/g1/index.html)

`宇树 G1` `动作重定向` `PPO 强化学习` `全身动作跟踪` `重心转移`

用一套策略控制 G1 的 29 个关节，在 MuJoCo 中完成 **41.2 秒六段连跳**，在 **1,152 次主测试**中均保持全程跟踪。

> [**Reception robot · Dance and balance**](https://chengshu228.github.io/projects/g1/index.html)<br>
> `Unitree G1` `Motion retargeting` `PPO training` `Whole-body tracking` `Weight transfer`<br>
> In MuJoCo, one policy controlled all 29 G1 joints through a **41.2-second, six-part dance** and maintained tracking throughout **all 1,152 main trials**.

[仿真视频 · Demo](https://chengshu228.github.io/assets/g1-six.mp4) &nbsp; · &nbsp; [跟踪分析示例 · Code](https://github.com/chengshu228/g1-motion-lab)

<details>
<summary>舞段测试与独立真机实验 · Dance trials and hardware waving test</summary>

`中露科技`　·　**研发时期 · 2026.12 – 至今**　·　[项目详情](https://chengshu228.github.io/projects/g1/index.html)<br>
**算法工程师 · 动作重定向与全身控制**

我正在为我们的迎宾机器人编排舞蹈，用宇树 G1 测试不同舞步之间的衔接。我把单目视频中的人体动作映射到机器人的 **29 个关节**，用强化学习训练跟踪策略，重点解决起舞、转身换步和收势时的平衡问题。

[**六段连跳**](https://chengshu228.github.io/assets/g1-six.mp4)是其中一项 MuJoCo 仿真试验。我用同一套策略让 G1 从站立起步，连续完成六段舞步并回到站姿，全程 **41.2 秒**。这段舞蹈尚未在真机上验证。[查看九种工况下的测试结果](https://chengshu228.github.io/projects/g1/)

在另一项 [**Whip 舞段跨仿真试验**](https://chengshu228.github.io/assets/whip.mp4)中，我根据支撑脚设计过渡动作，在训练时随机改变质量、摩擦和关节参数，改善起步和收尾的稳定性。

我分别测试轻微起步扰动和两种强度的中途扰动。每组 **64 次仿真**，下表记录原策略 → 优化后策略的稳定收尾次数。

| 扰动 | Isaac Lab | MuJoCo |
| :--- | ---: | ---: |
| 起步 | 8→**64** | 2→**64** |
| 中途 | 7→**64** | 0→**64** |
| 中途 3× | 9→**62** | 4→**56** |

表中数据仅对应 Whip 舞段。三倍中途扰动下，优化后的策略在 MuJoCo 中仍有 8 次未能稳定收尾。

[**独立真机测试 · 远程挥手**](https://chengshu228.github.io/articles/g1-wave/)　服务器跨网段下发任务，板载程序控制双臂，原运控系统维持站立。调整动作后，G1 在一轮测试中连续挥手 **50 次**。三轮测试中，从服务器发令到检测到右肘起动的平均延迟约为 **0.56 秒**，完整抬手动作耗时 3.5 秒。

[**GitHub · g1-motion-lab**](https://github.com/chengshu228/g1-motion-lab)　用合成轨迹离线比较全程跟踪误差与动作收尾时的波动。

**Zhonglu** · *Development · Dec 2026 – Present*<br>
**Algorithm Engineer · Motion retargeting and whole-body control**

I’m choreographing dances for our reception robot. I use the Unitree G1 to study balance at the start, between steps and at the end of a routine. In one MuJoCo experiment, a single policy controlled all 29 joints through a [41.2-second six-part dance](https://chengshu228.github.io/assets/g1-six.mp4). This routine has only been tested in simulation. In the [Whip evaluation](https://chengshu228.github.io/assets/whip.mp4) with threefold mid-motion perturbations, the motion ended stably in 62 of 64 trials in Isaac Lab and 56 of 64 in MuJoCo. In a separate [hardware test](https://chengshu228.github.io/articles/g1-wave/), G1 completed 50 consecutive waves using arm control alone. Its built-in controller maintained balance.

[GitHub · g1-motion-lab](https://github.com/chengshu228/g1-motion-lab) uses synthetic traces to compare tracking error and end-of-motion fluctuations offline.

</details>

<a href="https://chengshu228.github.io/projects/arm/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/arm-preview.svg" alt="机械臂拾取示意图 · Single-arm pickup illustration"></a>

### [查房机器人｜垃圾识别与定位、单臂拾取与投放](https://chengshu228.github.io/projects/arm/index.html)

`垃圾识别与定位` `VLA/WAM 评测` `单臂抓取` `夹爪接触建模` `双相机验证`

我用 RoboTwin 2.0 评测了 **19 个 VLA/WAM 模型**，提出选型和 GPU 配置建议。随后在 MuJoCo 中接入 **π0.5 和 GR00T**，用两路相机核对单臂抓取、移动和投放垃圾的过程。

> [**Room inspection robot · Litter detection and localization, single-arm pickup and disposal**](https://chengshu228.github.io/projects/arm/index.html)<br>
> `Litter detection and localization` `VLA/WAM evaluation` `Single-arm grasping` `Gripper contact modeling` `Dual-camera validation`<br>
> I evaluated **19 VLA and WAM models** in RoboTwin 2.0 and recommended policies and GPU configurations. I then integrated **π0.5 and GR00T** in MuJoCo and checked each grasp, transfer and release from two camera views.

[模型评测 · Benchmark](https://chengshu228.github.io/articles/robotwin/) &nbsp; · &nbsp; [评测示例 · Code](https://github.com/chengshu228/robotwin-eval-kit)

<details>
<summary>选型与仿真验证 · Policy selection and simulation</summary>

`中露科技`　·　**研发时期 · 2026.10 – 至今**<br>
**算法工程师 · 垃圾识别与定位、模型选型及单臂抓取**

我负责查房机器人的**垃圾识别与定位**，研究如何结合客房图像中的目标位置和清理指令生成单臂抓取动作。

我用覆盖 50 项通用操作任务的 RoboTwin 2.0 筛选策略，按各模型支持的任务实测了 **19 个 VLA/WAM 模型**。我对比了[同等条件下完成整轮评测的 12 个模型](https://chengshu228.github.io/articles/robotwin/)，把部分任务的结果单列，整理出选型报告和 GPU 配置建议。

为了验证单臂能否夹稳垃圾并送到指定位置，我在 MuJoCo 的同一场景中接入 **π0.5 和 GR00T**，对照两路相机画面与物体运动，逐步检查抓取、移动和投放。我交付了仿真代码、场景配置和操作文档。真实客房中的垃圾识别、定位与抓取仍在联调，尚未统计真机拾取成功率。

**Zhonglu** · *Development · Oct 2026 – Present*<br>
**Algorithm Engineer · Litter detection, localization, policy selection and single-arm grasping**

I work on identifying and locating litter in guest-room images and using cleanup instructions to guide a single-arm grasp. I tested **19 VLA and WAM models** on the RoboTwin tasks each supported. I [compared the 12 models with complete runs](https://chengshu228.github.io/articles/robotwin/) under identical conditions and recommended policies and GPU configurations.

To check the actual pickup sequence, I integrated **π0.5 and GR00T** into the same MuJoCo scene. I compared two camera views with simulated object motion during each grasp, transfer and release. I delivered the code, scene settings and instructions. Testing in real rooms is ongoing, and hardware pickup success rates have yet to be measured.

</details>

<a href="https://chengshu228.github.io/projects/pipes/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/scene-5.webp" alt="供水管网泄漏示意图 · Water pipe leak illustration"></a>

### [香港 ITF 智能管道项目｜多模态感知与泄漏诊断](https://chengshu228.github.io/projects/pipes/index.html)

`水力仿真` `多传感器融合` `Sim-to-Real 迁移` `1D-CNN 检漏` `多任务漏点定位`

我用水力仿真数据预训练 1D-CNN，再用少量现场数据微调。模型在高层住宅现场测试中的泄漏检测 **F1 达到 0.94**。

> [**Hong Kong ITF Smart Pipes · Multimodal sensing and leak diagnosis**](https://chengshu228.github.io/projects/pipes/index.html)<br>
> `Hydraulic simulation` `Sensor fusion` `Sim-to-real transfer` `1D-CNN leak detection` `Multitask leak localization`<br>
> I pretrained a 1D CNN on hydraulic simulations and fine-tuned it with a small field dataset. It detected leaks in a high-rise residential building with an **F1 score of 0.94**.

[迁移学习 · Transfer learning](https://chengshu228.github.io/papers/transfer/) &nbsp; · &nbsp; [多传感器融合 · Sensor fusion](https://chengshu228.github.io/papers/fusion/)

<a href="https://chengshu228.github.io/projects/vision/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/scene-1.webp" alt="访客跟踪示意图 · Visitor tracking illustration"></a>

### [迎宾机器人｜视觉感知与意图判断](https://chengshu228.github.io/projects/vision/index.html)

`访客属性识别` `相机标定` `地面投影测距` `朝向与停留时间` `等候意图判断`

我为迎宾机器人开发了**访客属性识别**模块，用于估计访客年龄、识别儿童，并分析面部表情和着装。机器人结合距离、身体朝向和停留时间，判断访客是路过还是在等候服务。

> [**Reception robot · Vision and visitor intent**](https://chengshu228.github.io/projects/vision/index.html)<br>
> `Visitor attributes` `Camera calibration` `Ground-plane ranging` `Orientation and dwell time` `Waiting vs. passing`<br>
> I built vision modules to **estimate visitors’ ages, detect children and recognize facial expressions and clothing**. The robot uses distance, body orientation and dwell time to distinguish passersby from visitors waiting for assistance.

[访客跟踪与问候 · Greeting logic](https://chengshu228.github.io/articles/greeting-agent/)

<details>
<summary>判定规则与联调 · Decision rules and integration</summary>

`中露科技`　·　**研发时期 · 2026.11 – 至今**<br>
**算法工程师 · 视觉感知与意图判断**

我结合相机标定、人体朝向和停留时间，区分路过的行人和等候的访客。远场判定要求访客在 **1.5–2.5 米**范围内连续停留**超过 3 秒**。遇到漏检、跟踪歧义或时间戳异常时，系统重新计时，避免把两个人的停留时间相加。

我还使用 Qwen3-VL 和 SAM 2.1 在图像和视频中定位目标、分割物体并逐帧提取轮廓。联调时，我在**视觉测试台、ROS 2 消息和下游接收端**逐项核对同一条观测，区分识别误差和传输问题。

**Zhonglu** · *Development · Nov 2026 – Present*<br>
**Algorithm Engineer · Vision and visitor intent**

I use calibrated cameras to distinguish guests waiting for help from passersby. The far-field rule checks whether the same person stays **1.5–2.5 meters** from the robot for **more than three seconds**. I also check body orientation and reset the timer when tracking is ambiguous.

During integration, I compared the same observation across the **vision test bench, ROS 2 messages and receiving service** to distinguish recognition errors from transmission problems.

</details>

<a href="https://chengshu228.github.io/projects/inspect/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/scene-2.webp" alt="花洒归位检测示意图 · Shower head inspection illustration"></a>

### [查房机器人｜物品检测](https://chengshu228.github.io/projects/inspect/index.html)

`花洒归位` `洗护用品清点` `几何判定` `ROS 2 服务` `离线回放`

将花洒归位规则封装为 ROS 2 服务，离线回放**人工标注的支架样本**，验证集 **16/16、测试集 15/15** 均判定正确。

> [**Room inspection robot · Object detection**](https://chengshu228.github.io/projects/inspect/index.html)<br>
> `Shower head placement` `Toiletry counts` `Geometric checks` `ROS 2 service` `Offline replay`<br>
> I built a ROS 2 service to check shower head placement and correctly classified **16/16 validation and 15/15 test cases** in offline replay using **manual annotations**.

<details>
<summary>样本与验证范围 · Samples and evaluation scope</summary>

`中露科技`　·　**研发时期 · 2026.10 – 至今**<br>
**算法工程师 · 客房物品识别与归位判断**

我负责识别客房物品，检查花洒是否归位，并按房型核对洗护用品的数量和摆放位置。

判断花洒是否归位时，我检查手柄与支架的夹角、交点位置和交点到手柄的距离。我把几何规则封装为 ROS 2 服务，用 **31 个手工标注的支架样本**做了离线验证。缺少有效标注时，服务返回“未知”。

我还核查了 **252 张图片中的 630 个洗护用品标注框**。按原始场景划分数据后，花洒归位规则在验证集上判对 **16/16**，在测试集上判对 **15/15**。这项结果仅适用于人工标注下的几何规则，从原始图像到归位判断的端到端准确率尚未验证。

**Zhonglu** · *Development · Oct 2026 – Present*<br>
**Algorithm Engineer · Object recognition and placement checks**

I check whether shower heads are back in their holders and whether toiletries are present and correctly placed. I tested the shower head placement rules offline on 31 manually annotated holder samples. The ROS 2 service returns “unknown” if required points are missing. I audited **630 bounding boxes for toiletries across 252 images**. With manually annotated geometry, the service classified **16/16 validation samples** and **15/15 test samples** correctly. This test covered the geometric rule alone. End-to-end performance on raw images remains unmeasured.

</details>

## 技术文章 · Technical writing

<table>
  <thead>
    <tr><th align="left">文章 · Article</th><th align="left">方向 · Topic</th></tr>
  </thead>
  <tbody>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/robotwin/"><strong>如何用 RoboTwin 为单臂垃圾拾取筛选策略？</strong><br>Using RoboTwin to shortlist policies for single-arm litter pickup</a></td>
      <td>VLA/WAM</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/review-retrieval/"><strong>同一篇论文有两个准确率，大模型该怎么查表？</strong><br>How should an LLM look up two accuracies from the same paper?</a></td>
      <td>大语言模型<br>Large Language Models</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/action-clock/"><strong>在 MuJoCo 里，VLA 的一段动作该跑多久？</strong><br>How long should a VLA action chunk run in MuJoCo?</a></td>
      <td>VLA/WAM</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/esg-labeling/"><strong>怎样用大语言模型给招聘文本标注 ESG 议题</strong><br>Using an LLM to label ESG topics in job postings</a></td>
      <td>大语言模型<br>Large Language Models</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/robotwin-coverage/"><strong>RoboTwin 评测中，83.3% 的成功率一定比 70% 好吗？</strong><br>Does 83.3% beat 70% in a RoboTwin evaluation?</a></td>
      <td>VLA/WAM</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/greeting-agent/"><strong>迎宾 Agent 如何避免向同一位访客反复问好？</strong><br>How can a reception agent avoid greeting the same visitor twice?</a></td>
      <td>Agent</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/agent-loop/"><strong>Agent 如何做决策？从视觉模型评测到机器人抓取</strong><br>How agents make decisions in vision testing and robot grasping</a></td>
      <td>Agent</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/robot-updates/"><strong>机器人代码库的两种更新方式</strong><br>Two ways to update robot software</a></td>
      <td>工程实践<br>Engineering Practice</td>
    </tr>
    <tr>
      <td width="78%"><a href="https://chengshu228.github.io/articles/g1-wave/"><strong>用 GPU 服务器远程控制宇树 G1 挥手</strong><br>How to make a Unitree G1 wave from a remote GPU server</a></td>
      <td>工程实践<br>Engineering Practice</td>
    </tr>
  </tbody>
</table>

<details>
<summary>RoboTwin 评测方法与样本范围 · Benchmark design and coverage</summary>

`RoboTwin 2.0` `单臂垃圾拾取 / Single-arm litter pickup` `VLA/WAM` `策略筛选 / Policy selection` `场景随机化 / Scene randomization`

`VLA/WAM`　·　2026.10 至今 / Oct 2026 – Present　·　[GitHub · robotwin-eval-kit](https://github.com/chengshu228/robotwin-eval-kit)

为查房机器人的单臂垃圾拾取任务筛选策略，我在 RoboTwin 通用基准上对比了 **19 个 VLA/WAM 模型**的任务成功率、跨场景表现和 GPU 需求，整理成选型报告。候选模型包括 π0.5、VLAct、OpenWAM、SmolVLA、FastWAM、Efficient-WAM 和 Zero-WAM。

一轮完整评测包含 **1,000 回合**，即 50 项任务 × 2 种场景（标准、随机化）× 各 10 回合。部分模型只公开了少数任务的权重。我将完整评测、部分任务实测和论文报告的结果分开统计，并注明各自覆盖的任务数和回合数。

文章对比了其中 **12 个模型**在相同任务、场景和回合数下的实测结果。配套 GitHub 示例使用合成数据，演示缺失回合如何影响成功率比较。

To shortlist policies for single-arm litter pickup, I compared **19 VLA/WAM models** on the tasks each supported in the 50-task RoboTwin suite. I assessed success rates, generalization and GPU requirements. The article reports results for the **12 models** that completed the same set of trials. Each complete run covers 1,000 episodes across standard and randomized scenes. I report partial runs and results from papers separately. The GitHub example uses synthetic data to show how missing episodes can affect comparisons.

</details>

## 个人经历与研究 · Experience and research

[完整介绍 · Full profile](https://chengshu228.github.io/#about)　·　[工程项目 · Engineering projects](https://chengshu228.github.io/#projects)

<details>
<summary><strong>核心技术 · Core technologies</strong></summary>

## [核心技术 · Core technologies](https://chengshu228.github.io/#expertise)

| 技术方向 · Focus area | 关键技术 · Technologies |
| :--- | :--- |
| **具身智能基础模型**<br>Foundation models for embodied AI | `VLA` `WAM` `World Model` `VLM` `π0.5` `GR00T` |
| **机器人学习**<br>Robot learning | `Reinforcement Learning` `Imitation Learning` `Motion Tracking` `PPO` |
| **模型评测与选型**<br>Model evaluation &amp; selection | `RoboTwin 2.0` `Policy Evaluation` `Generalization` `GPU Profiling` |
| **运动控制**<br>Motion control | `Motion Retargeting` `Whole-Body Control` `Sim-to-Sim` |
| **机械臂操作与抓取**<br>Robotic manipulation and grasping | `Robotic Manipulation` `Single-arm Grasping` `Contact Modeling` |
| **多模态感知与理解**<br>Multimodal perception &amp; understanding | `Qwen3-VL` `SAM 2.1` `Sensor Fusion` |
| **机器人视觉感知**<br>Robot vision | `OpenCV` `OpenCV DNN` `Object Detection` `YOLO` `Instance Segmentation` `Pose Estimation` `Camera Calibration` |
| **物理仿真与迁移学习**<br>Physics simulation &amp; transfer learning | `Isaac Lab` `Isaac Sim` `MuJoCo` `Sim-to-Real` `Transfer Learning` `Domain Randomization` |
| **机器人系统与部署**<br>Robotic systems &amp; deployment | `ROS 2` `ONNX` `ONNX Runtime` `CUDA` `TensorRT` `Jetson Orin` `Linux` `SSH` `Git` `CMake` `colcon` `Docker` |

</details>

<details>
<summary><strong>工作与合作 · Work and collaborations</strong></summary>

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
      <p>
        <code>VLA/WAM</code> <code>π0.5</code> <code>GR00T</code> <code>机器人视觉感知</code> <code>运动控制</code> <code>机械臂</code> <code>物理仿真</code> <code>系统与部署</code><br>
        <code>Robot visual perception</code> <code>Motion control</code> <code>Robotic arms</code> <code>Physics simulation</code> <code>Systems &amp; deployment</code>
      </p>
      <p>我为酒店<strong>迎宾机器人</strong>开发并部署了 ROS 2 视觉模块，用于估计访客年龄、识别儿童、分析面部表情和着装。机器人结合距离、朝向和停留时间，判断访客是否在等候服务。我还在 Isaac Lab 中训练迎宾舞蹈的控制策略，在 MuJoCo 中测试宇树 G1 转身换步时的平衡。</p>
      <p>在<strong>查房机器人</strong>项目中，我负责物品检测与归位判断，以及垃圾识别与定位。例如，我根据花洒手柄与支架卡口的相对位置和角度判断花洒是否放好。为筛选单臂拾取策略，我独立搭建了覆盖 50 项操作任务的 RoboTwin 2.0 评测环境，按 19 个 VLA/WAM 模型各自支持的任务比较成功率和 GPU 需求。随后，我在 MuJoCo 中对比了 π0.5 和 GR00T 控制机械臂抓取、移动和投放垃圾的表现。</p>
      <p>For our <strong>hotel reception robot</strong>, I developed and deployed ROS 2 vision modules to estimate visitors’ ages, detect children and recognize facial expressions and clothing. The robot uses distance, body orientation and dwell time to tell who is waiting for assistance. I also trained a dance policy in Isaac Lab and tested the Unitree G1’s balance during turns and step changes in MuJoCo.</p>
      <p>For our <strong>room inspection robot</strong>, I work on detecting items, checking their placement and locating litter. One check uses the angle and position of a shower head’s handle to tell whether it sits correctly in its holder. To select a single-arm pickup policy, I built a RoboTwin 2.0 benchmark covering 50 manipulation tasks and compared success rates and GPU requirements for 19 VLA/WAM models on the tasks each supported. In MuJoCo, I compared how π0.5 and GR00T controlled the arm as it grasped, moved and released litter.</p>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025.12 – 2026.08</strong>　香港沙田区 / Sha Tin District, Hong Kong<br>
      <a href="https://chengshu228.github.io/#experience/job/hyele"><strong>HYELE Limited</strong></a><br>
      数据科学家<br>
      Data Scientist
    </td>
    <td align="right" valign="top">
      <code>外部顾问（兼职）</code><br>
      <code>Part-time external consultant</code>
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
      博士后 · 多模态感知与智能诊断<br>
      Postdoc · Multimodal sensing and intelligent diagnostics
    </td>
    <td align="right" valign="top">
      <code>任职</code><br>
      <code>Employment</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <p>
        <code>1D-CNN</code> <code>LSTM</code> <code>Transformer</code> <code>多传感器融合</code> <code>迁移学习</code> <code>多任务学习</code><br>
        <code>Sensor fusion</code> <code>Transfer learning</code> <code>Multitask learning</code>
      </p>
      <p>作为香港 ITF 智能管网项目的<strong>子课题负责人</strong>，我主导高层住宅供水管网的泄漏检测与定位研究。为解决真实泄漏样本不足的问题，我用水力仿真数据预训练 1D-CNN，再用少量现场标注数据微调。模型在高层住宅现场测试中的泄漏检测 <strong>F1 达到 0.94</strong>。</p>
      <p>I <strong>led a subproject</strong> on detecting and locating leaks in high-rise residential buildings as part of Hong Kong’s ITF-funded Smart Pipes project. Because labeled examples were scarce, I pretrained a 1D-CNN on hydraulic simulations and fine-tuned it on a small set of labeled field measurements. In field testing, the model achieved <strong>an F1 score of 0.94</strong> for leak detection.</p>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2024.04 – 2024.08</strong>　深圳市南山区 / Nanshan District, Shenzhen<br>
      <a href="https://chengshu228.github.io/#experience/job/sustech"><strong>南方科技大学</strong> · Southern University of Science and Technology</a><br>
      研究参与人 · 自然语言处理与大语言模型<br>
      Research Collaborator · Natural language processing and large language models
    </td>
    <td align="right" valign="top">
      <code>研究合作（兼职）</code><br>
      <code>Part-time research collaboration</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      参与清洗约 3 TB 原始招聘文本，以大语言模型辅助标注训练样本，微调 FinBERT 进行 ESG 分类。<br>
      I helped clean about 3 TB of raw job postings, used an LLM to help label training examples and fine-tuned FinBERT for ESG classification.
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2023.05 – 2024.03</strong>　香港油尖旺区 / Yau Tsim Mong District, Hong Kong<br>
      <a href="https://chengshu228.github.io/#experience/job/polyu"><strong>香港理工大学</strong> · The Hong Kong Polytechnic University</a><br>
      助理研究员 · 自然语言处理与金融时间序列<br>
      Research Associate · NLP and financial time series
    </td>
    <td align="right" valign="top">
      <code>任职</code><br>
      <code>Employment</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <p>
        <code>房地产新闻</code> <code>主题建模</code> <code>语义特征提取</code> <code>时序对齐</code> <code>时间序列分析</code> <code>LSTM</code> <code>多因子建模</code> <code>股价波动分析</code><br>
        <code>Real estate news</code> <code>Topic modeling</code> <code>Semantic features</code> <code>Temporal alignment</code> <code>Time series analysis</code> <code>Multifactor modeling</code> <code>Stock price analysis</code>
      </p>
      <p>作为项目核心参与人，我用主题模型提取不同时期房地产新闻的报道重点。我将各主题的关注度与同期市场数据按时间对齐，<strong>训练并评估 LSTM 多因子预测模型</strong>。我逐段对照新闻主题和股价走势，分析报道重点发生转移时股价如何波动。</p>
      <p>As a core member of the research team, I used topic modeling to track shifts in real estate news coverage. I aligned the prominence of each topic with market data from the same period, then <strong>trained and evaluated a multifactor LSTM forecasting model</strong>. I compared the two time series to identify periods when shifts in coverage coincided with stock price fluctuations.</p>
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
      <p>
        <code>Python</code> <code>数据处理</code> <code>数据分析</code> <code>机器学习</code> <code>算法实现</code> <code>课程设计</code> <code>编程案例开发</code> <code>研究生教学</code><br>
        <code>Data preparation</code> <code>Data analysis</code> <code>Machine learning</code> <code>Algorithm implementation</code> <code>Curriculum design</code> <code>Coding exercises</code> <code>Graduate teaching</code>
      </p>
      <p>在复旦大学做博士后期间，我为中国科学院大学和复旦大学的 <strong>80 余名硕博研究生</strong>在线讲授 Python、数据分析与机器学习。我设计了课程和配套编程案例，把算法原理拆解为具体的编程步骤。学生从整理和分析原始数据入手，逐步用 Python 编写并运行机器学习算法。</p>
      <p>During my postdoctoral fellowship at Fudan University, I taught Python, data analysis and machine learning online to <strong>more than 80 master’s and doctoral students</strong> across Fudan and the University of Chinese Academy of Sciences. I designed the curriculum and wrote exercises that broke each algorithm down into programming steps. Students started with raw data, prepared and analyzed it, then implemented and ran the algorithms in Python.</p>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.03 – 2023.04</strong>　上海市杨浦区 / Yangpu District, Shanghai<br>
      <a href="https://chengshu228.github.io/#experience/job/fudan"><strong>复旦大学</strong> · Fudan University</a><br>
      博士后 · 计算机视觉、医学影像分析与质谱建模<br>
      Postdoc · Computer vision, medical imaging and mass spectral modeling
    </td>
    <td align="right" valign="top">
      <code>任职</code><br>
      <code>Employment</code>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <p>
        <code>全视野切片</code> <code>视觉特征提取</code> <code>迁移学习</code> <code>图像分类</code> <code>质谱建模</code> <code>Seq2Seq</code> <code>Transformer</code> <code>SMILES</code><br>
        <code>Whole-slide imaging</code> <code>Visual feature extraction</code> <code>Transfer learning</code> <code>Image classification</code> <code>Mass spectral modeling</code>
      </p>
      <p>在国家级医学影像研究项目中，我开发了全视野病理切片分析系统，按图像块分析同一张切片不同区域的中性粒细胞密度。我用迁移学习训练模型，按密度将 <strong>5 万余个图像块</strong>分为三级，<strong>图像块分类准确率达到 96%</strong>。我还将质谱峰序列与分子的 SMILES 字符串配对，用 Seq2Seq 和 Transformer 从质谱生成候选分子结构。</p>
      <p>For a national medical imaging project, I built a whole-slide image analysis system that analyzed individual patches to capture local differences in neutrophil density. Using transfer learning, I trained a model to assign <strong>over 50,000 image patches</strong> to three density grades, achieving <strong>96% patch-level accuracy</strong>. In a separate study, I paired mass spectra with SMILES strings and used Seq2Seq and Transformer models to generate candidate molecular structures from spectra.</p>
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
      <p>
        <code>气象数据整合</code> <code>时空数据分析</code> <code>跨城市比较</code> <code>Holt-Winters</code> <code>季节性建模</code> <code>机器学习</code> <code>降雨预测</code> <code>气温预测</code><br>
        <code>Weather data integration</code> <code>Spatiotemporal analysis</code> <code>Cross-city comparisons</code> <code>Seasonal modeling</code> <code>Machine learning</code> <code>Rainfall forecasting</code> <code>Temperature forecasting</code>
      </p>
      <p>我按城市和观测时间整理了国内多个城市 <strong>10 年的降雨和气温记录</strong>，统一了数据格式。这套数据集既能用于追踪单个城市的长期变化，也便于比较不同城市同期的降雨和气温。我用 Holt-Winters 指数平滑法刻画趋势和季节性，并结合机器学习方法预测降雨和气温走势。</p>
      <p>I combined <strong>10 years of rainfall and temperature records</strong> from several Chinese cities into a single dataset organized by city and observation time. This allowed me to track long-term changes within each city and compare cities over the same period. I used Holt-Winters exponential smoothing to model trends and seasonal patterns, alongside machine learning methods to forecast rainfall and temperature.</p>
    </td>
  </tr>
</table>

</details>

<details>
<summary><strong>教育经历 · Education</strong></summary>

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
    <td colspan="2">
      <p>
        <code>时空建模</code> <code>多尺度预测</code> <code>CNN</code> <code>LSTM</code> <code>支持向量回归</code> <code>非线性建模</code> <code>多源数据融合</code> <code>震级分类</code><br>
        <code>Spatiotemporal modeling</code> <code>Multiscale forecasting</code> <code>Support vector regression</code> <code>Nonlinear modeling</code> <code>Multi-source data fusion</code> <code>Earthquake magnitude classification</code>
      </p>
      <p>在<strong>石耀霖院士</strong>指导下，我比较了不同长度的观测记录对太阳黑子活动、泉流量和地震预测结果的影响。以龙子祠泉为例，我分析了 <strong>32 年的降水和流量记录</strong>，发现仅用前一个月的流量就能较好地预测次月流量。我以第一作者发表了多篇论文，并于 2023 年公开了博士论文的 LaTeX 源码。</p>
      <p>With my doctoral advisor <strong>Yaolin Shi</strong>, I studied how the length of the observation record affected forecasts of sunspot activity, spring discharge and earthquakes. Using <strong>32 years of rainfall and discharge records</strong> from Longzici Spring, I found that the previous month’s discharge alone was a good predictor of the next month’s flow. I published several first-author papers and released the LaTeX source for my dissertation in 2023.</p>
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
    <td colspan="2">
      <p>
        <code>计量经济学</code> <code>概率统计</code> <code>运筹学</code> <code>微观经济学</code> <code>宏观经济学</code> <code>统计建模</code> <code>多因素分析</code> <code>实证研究</code><br>
        <code>Econometrics</code> <code>Probability and statistics</code> <code>Operations research</code> <code>Microeconomics</code> <code>Macroeconomics</code> <code>Statistical modeling</code> <code>Multivariable analysis</code> <code>Empirical research</code>
      </p>
      <p>从计算机科学转入劳动经济学后，我系统学习了计量经济学、概率统计、运筹学以及微观和宏观经济学。在实证研究中，我把劳动经济学问题转化为可以用数据检验的假设。我用<strong>多因素统计模型</strong>考察各变量与经济指标的关系，再结合观测数据解释模型结果。</p>
      <p>After moving from computer science to labor economics, I studied econometrics, probability and statistics, operations research, microeconomics and macroeconomics. In empirical work, I translated labor economics questions into hypotheses I could test with data. I used <strong>multivariable statistical models</strong> to examine how several factors jointly related to economic outcomes and interpreted the results in light of the observations.</p>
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
  <tr>
    <td colspan="2">
      <p>
        <code>C / C++</code> <code>Java</code> <code>程序设计</code> <code>数据结构</code> <code>计算机网络</code> <code>数据库原理</code> <code>SQL / Oracle</code> <code>数字信号处理</code><br>
        <code>Programming</code> <code>Data structures</code> <code>Computer networks</code> <code>Database systems</code> <code>Digital signal processing</code>
      </p>
      <p>在网络工程专业，我学习了计算机网络、数据库原理和数字信号处理。在编程实践中，我用 C、C++ 和 Java 练习程序设计和数据结构，并<strong>用 SQL 管理和查询 Oracle 数据库</strong>。这些训练为我后来从事软件开发、数据建模和机器人系统联调打下了基础。</p>
      <p>My network engineering coursework covered computer networks, database systems and digital signal processing. I practiced programming and working with data structures in C, C++ and Java, and <strong>used SQL to manage and query Oracle databases</strong>. I later drew on this training in software development, data modeling and robot systems integration.</p>
    </td>
  </tr>
</table>

</details>

<details>
<summary><strong>科研经历 · Research projects</strong></summary>

我在云南大学学习计量经济学与多因素分析。博士期间，我师从<strong>石耀霖院士</strong>，研究多尺度时间序列，参与了两项国家自然科学基金联合项目。后来，我把机器学习方法用于高层建筑供水管网的泄漏检测。

At Yunnan University, I studied econometrics and multivariable analysis. During my PhD, I studied multiscale time series under Prof. <strong>Yaolin Shi</strong> and contributed to two joint projects funded by the National Natural Science Foundation of China. I later applied machine learning to detect leaks in high-rise water systems.

### [科研经历 · Research Projects](https://chengshu228.github.io/#papers)

#### 香港科技大学 · The Hong Kong University of Science and Technology

**2024.09 – 2025.12**　·　`博士后` / Postdoc　·　`子课题负责人` / Subproject lead　·　RTH项目 / RTH project

**AI for Science 与多模态融合的智能泄漏检测**<br>
*AI for Science and multimodal learning for leak detection*

`水力仿真 / Hydraulic simulation` `多传感器融合 / Sensor fusion` `Sim-to-Real 迁移 / Sim-to-real transfer` `1D-CNN 检漏 / 1D-CNN leak detection` `多任务漏点定位 / Multitask leak localization`

- **仿真到现场**　在香港创新及科技基金（ITF）资助的智能管网项目中，我主导算法研究，对接政府、高校和企业。我用水力仿真数据预训练一维卷积神经网络（1D-CNN），再用少量现场标注数据微调。高层住宅现场测试中，泄漏检测 **F1 达到 0.94**。
- **多模态融合**　我用多模态卷积神经网络（MCNN）比较压力、振动和流量信号的不同组合。在另一组关阀实验中，仅用压力信号时，分类准确率为 **97.53%**，F1 为 **0.9851**。加入流量信号后，F1 升至 **0.9924**。我结合检测效果与部署成本，评估是否需要加装流量传感器。
- **泄漏定位与物理约束**　在覆盖 **4 层、12 户**的住宅管网仿真中，多任务模型同时预测楼层、住户和泄漏点。无噪声测试中，三项全部判对的样本占 **95.33%**。我还评估了噪声对定位的影响，探索将水力学约束引入神经网络，用于异常检测、故障定位和泄漏量估计。

- **Sim-to-real transfer**　I led algorithm research for a smart water network project funded by Hong Kong’s Innovation and Technology Fund (ITF) and worked with government, university and industry partners. I pretrained a 1D convolutional neural network (1D-CNN) on hydraulic simulations and fine-tuned it with a small labeled field dataset. Leak detection reached **an F1 score of 0.94** in a high-rise residential field trial.
- **Sensor fusion**　I compared combinations of pressure, vibration and flow signals using a multimodal convolutional neural network (MCNN). In a separate closed-valve experiment, pressure alone achieved **97.53%** classification accuracy and an F1 score of **0.9851**. Adding flow raised F1 to **0.9924**. I considered both detection performance and deployment costs when assessing whether to add a flow sensor.
- **Leak localization and physics-informed learning**　In a simulated network serving **12 households on 4 floors**, a multitask model identified the floor, household and leak point together in **95.33%** of noise-free test cases. I also assessed how noise affected localization and explored adding hydraulic constraints to neural networks to detect anomalies, locate faults and estimate leak rates.

[研究详情 / Research details](https://chengshu228.github.io/projects/pipes/)　·　[迁移学习研究 / Transfer learning](https://chengshu228.github.io/papers/transfer/)　·　[多模态研究 / Multimodal sensing](https://chengshu228.github.io/papers/fusion/)　·　[新加坡 IAHR 会议海报 / IAHR poster (Singapore)](https://chengshu228.github.io/papers/iahr-sg/)　·　[物理约束研究 / Physics-informed modeling](https://chengshu228.github.io/papers/iahr-br/)　·　[中国发明专利（已授权） / Granted Chinese patent](https://chengshu228.github.io/papers/patent/)　·　[综述论文与引用 / Review paper and citation](https://chengshu228.github.io/papers/review/)　·　[综述附表 S1–S8 / Review tables S1–S8](https://github.com/chengshu228/Challenges-in-Leak-Detection)　·　[GitHub 仓库列表 / GitHub repositories](https://github.com/chengshu228?tab=repositories)（项目代码链接待核实 / Project code link unverified）

#### 南方科技大学 · Southern University of Science and Technology

**2024.04 – 2024.08**　·　`研究参与人` / Research Collaborator

**基于大语言模型与 FinBERT 的招聘文本 ESG 信息识别与分类**<br>
*Identifying and classifying ESG information in job postings with LLMs and FinBERT*

`招聘文本 / Job postings` `ESG 分类 / ESG classification` `大模型辅助标注 / LLM-assisted labeling` `FinBERT 微调 / FinBERT fine-tuning`

- **语料与标注**　我参与清洗了约 **3 TB** 的非结构化招聘文本，设计提示词，让大语言模型按研究定义初步标注文本，再对选作训练样本的标注进行人工复核。
- **文本分类**　我用复核后的样本微调金融领域预训练语言模型 FinBERT，批量识别环境、社会和非 ESG 三类文本。

- **Corpus and annotation**　I helped clean **about 3 TB** of raw, unstructured job postings. I designed prompts for large language models (LLMs) to assign initial labels using the study definitions. We manually reviewed the labels of the training examples.
- **Text classification**　I used the reviewed examples to fine-tune FinBERT, a language model pretrained on financial text. It classifies passages in batches as environmental, social or non-ESG.

[研究详情 / Research details](https://chengshu228.github.io/projects/esg/)　·　[标注流程示例 / Annotation example](https://chengshu228.github.io/articles/esg-labeling/)

#### 香港理工大学 · The Hong Kong Polytechnic University

**2023.05 – 2024.03**　·　`核心参与人` / Core contributor　·　项目类别 / Category　独立研究项目 / Independent research project

**基于自然语言处理与深度学习的金融文本分析及多因子预测**<br>
*Financial text analysis and multifactor forecasting with NLP and deep learning*

`房地产新闻 / Real estate news` `股价波动 / Stock price movements` `主题建模 / Topic modeling` `LSTM`

- **多源数据融合**　我用主题建模提取房地产新闻的语义特征，将新闻主题与结构化金融时间序列按日期对齐，再将两类数据共同输入模型。
- **多因子预测**　我构建、训练并评估基于长短期记忆网络（LSTM）的多因子预测模型。通过逐段对照新闻主题与同期股价走势，我分析了哪些时期报道重点的变化与股价波动同时出现。

- **Combining text and time series**　I used topic modeling to extract semantic features from real estate news. I aligned news topics with structured financial time series by date and fed both data sources into the same model.
- **Multifactor forecasting**　I built, trained and evaluated a multifactor forecasting model using a long short-term memory network (LSTM). I compared news topics and stock prices period by period to identify when shifts in coverage coincided with changes in prices.

[研究详情 / Research details](https://chengshu228.github.io/projects/finance/)

#### 复旦大学 · Fudan University

**2022.03 – 2023.04**　·　`博士后` / Postdoc

`参与人` / Contributor　·　项目类别 / Category　国家级项目 / National research project

**基于迁移学习的全视野病理切片（WSI）图像块分类**<br>
*Transfer learning for classifying patches from whole-slide pathology images*

`全视野病理切片 / Whole-slide images` `中性粒细胞密度 / Neutrophil density` `图像块分级 / Patch grading` `迁移学习 / Transfer learning`

- **视觉特征与迁移学习**　我开发了全视野病理切片自动分析系统，负责图像预处理、视觉特征提取、迁移学习模型训练与性能评估。
- **图像块自动分级**　为保留同一切片各区域的差异，我按中性粒细胞密度将 **5 万余个病理图像块**分为三个等级。模型在图像块三级分类任务上的准确率为 **96%**。评估范围限于图像块，未评估整张切片或患者层面的诊断准确率。

- **Visual features and transfer learning**　I developed an automated system for analyzing whole-slide images (WSIs). I preprocessed the images, extracted visual features, trained a classifier using transfer learning and evaluated its performance.
- **Patch-level grading**　To preserve regional differences within each slide, I graded **more than 50,000 pathology image patches** by neutrophil density. The model achieved **96% accuracy** on the three-class patch task. The evaluation covered individual patches only. It did not measure diagnostic accuracy for whole slides or patients.

[研究详情 / Research details](https://chengshu228.github.io/projects/wsi/)

**2022.07**　·　`模型开发` / Model development

**从质谱推断分子结构**<br>
*From mass spectra to molecular structures*

`质谱 / Mass spectrometry` `分子结构 / Molecular structure` `SMILES` `Seq2Seq` `Transformer`

- **从谱峰到分子结构**　我将每条质谱与对应分子的 **SMILES 字符串**配对，用这些样本训练 **Seq2Seq 和 Transformer**。两种模型都能根据谱峰序列逐个生成 SMILES 符号，给出候选分子结构。
- **研究成果**　我公开了两套模型的数据预处理、训练和推理代码，可分别查看谱峰如何编码、候选结构如何生成。分子鉴定准确率仍需实验验证。

- **From peaks to structures**　I paired each mass spectrum with the **SMILES string** for the corresponding molecule. I trained **Seq2Seq and Transformer** models to read the sequence of peaks and generate candidate structures one SMILES token at a time.
- **Research outputs**　I released preprocessing, training and inference code for both models so that others can examine how they encode peaks and generate candidate structures. Molecular identification accuracy still requires experimental validation.

[研究详情 / Research details](https://chengshu228.github.io/index.html#papers/study/spectra)　·　[研究代码 / Research code](https://github.com/chengshu228/MassSpectra)　·　[Transformer 分支 / Transformer branch](https://github.com/chengshu228/MassSpectra/tree/transformer)　·　[Seq2Seq 分支 / Seq2Seq branch](https://github.com/chengshu228/MassSpectra/tree/seq2seq)

#### 中国科学院大学 · University of Chinese Academy of Sciences

**2018.09 – 2022.01**　·　`博士研究生` / PhD student　·　固体地球物理学 / Solid Earth Geophysics

**博士论文 · 自然时间序列的机器学习建模**<br>
*Doctoral dissertation · Machine learning for natural time series*

`自然时间序列 / Natural time series` `太阳黑子 / Sunspots` `龙子祠泉 / Longzici Spring` `泉流量预测 / Spring discharge forecasting` `地震预报 / Earthquake prediction` `LSTM`

- **时间序列预测**　博士期间，我以**太阳黑子、泉流量和地震目录**为例，比较不同长度的观测记录对预测结果的影响。南加州地震目录的回溯检验则显示，部分模型在训练集上误差很小，在测试集上却出现明显偏差。
- [**龙子祠泉流量预测**](https://chengshu228.github.io/index.html#papers/study/thesis/spring)　我用龙子祠泉 **32 年的降水和流量记录**，比较不同长度的历史数据对次月流量预测的影响。仅用前一个月的流量就能较好地预测下一个月。在归一化数据上，多层感知机（MLP）、长短期记忆网络（LSTM）和支持向量回归（SVR）的均方根误差分别为 **0.0318、0.0329 和 0.1991**。
- **论文与源码**　博士论文题名页署期为 **2021 年 12 月**，我于 2022 年获博士学位。**2023 年 6 月**，我公开了论文的 LaTeX 源码，包含研究方法、实验分析与图表。

- **Time-series forecasting**　During my PhD, I studied how much historical data models needed to forecast **sunspot activity, spring discharge and earthquakes**. In retrospective tests on Southern California earthquake records, some models showed much larger errors on held-out data than on the training set.
- [**Forecasting discharge at Longzici Spring**](https://chengshu228.github.io/index.html#papers/study/thesis/spring)　I used **32 years of rainfall and discharge records** at Longzici Spring to test how much history was needed to forecast the next month’s discharge. The previous month’s discharge alone gave a good forecast. On normalized data, root mean squared error was **0.0318 for the MLP, 0.0329 for the LSTM and 0.1991 for support vector regression**.
- **Dissertation and source**　My dissertation is dated **December 2021**. I received my PhD in 2022 and released the **LaTeX source in June 2023**, including the methods, experimental analyses and figures.

[论文详情与引用 / Dissertation and citation](https://chengshu228.github.io/index.html#papers/study/thesis)　·　[博士论文 LaTeX 源码 / Dissertation LaTeX source](https://github.com/chengshu228/phd-thesis)　·　[泉流量预测代码 / Forecasting code](https://github.com/chengshu228/Spring_LSTM)

**断层反演与地震序列建模**<br>
*Fault inversion and earthquake sequence modeling*

`断层反演 / Fault inversion` `地震目录 / Earthquake catalogs` `CNN` `LSTM` `回溯检验 / Retrospective testing`

- **断层反演**　我用卷积神经网络（CNN）学习测站位移的空间分布与断层参数之间的关系，从地表形变观测中反演断层参数。
- **地震序列建模**　我整理了**南加州、日本和川滇**的历史地震目录，用 LSTM 分析地震活动的时间依赖性。在川滇合作研究中，我们用 80% 的数据训练、20% 的数据测试，对 2010 至 2019 年 6 级及以上地震进行回溯检验，R 评分为 **0.407**。

- **Fault inversion**　I trained a convolutional neural network (CNN) to infer fault parameters from the spatial pattern of ground displacement recorded at monitoring stations.
- **Earthquake sequence modeling**　I compiled earthquake catalogs for **Southern California, Japan and the Sichuan–Yunnan region** and used LSTMs to study how seismic activity depends on past events. In a collaborative study of Sichuan–Yunnan, we used an 80/20 training and test split. The retrospective test for earthquakes of magnitude 6 or greater in 2010–2019 yielded an R score of **0.407**.

**代码更新 / Code updates**　2022.07 – 2022.10

[研究详情 / Research details](https://chengshu228.github.io/index.html#papers/study/fault)　·　[断层反演代码 / Fault inversion code](https://github.com/chengshu228/Fault_Inverse_CNN)　·　[地震序列建模代码 / Earthquake sequence code](https://github.com/chengshu228/Earthquake_LSTM)

**用自然语言处理分析公众评论**<br>
*Analyzing public comments with natural language processing*

`自然语言处理 / Natural language processing` `主题建模 / Topic modeling` `情感分析 / Sentiment analysis` `Jieba` `LDA` `Gensim` `SnowNLP`

- **主题建模**　我用 Jieba 对中文评论分词，再用潜在狄利克雷分配（LDA）提取讨论主题。我用前 **80%** 的语料训练模型，在余下的 **20%** 上比较主题数从 **1 到 9** 时的困惑度。
- **情感分析与可视化**　我用 SnowNLP 为每条评论计算情感得分，比较全部评论和不同类别评论的情感分布，并公开了提取关键词、绘制词云和展示情感分布的代码。

- **Topic modeling**　I segmented Chinese comments with Jieba and used latent Dirichlet allocation (LDA) to identify discussion topics. I trained models with **one to nine topics** on the first **80%** of the comments and compared their perplexity on the remaining **20%**.
- **Sentiment analysis and visualization**　I scored each comment with SnowNLP and compared the overall sentiment distribution with those of individual categories. I released code for extracting keywords, generating word clouds and plotting sentiment distributions.

**代码公开 / Code released**　2022.07

[研究详情 / Research details](https://chengshu228.github.io/index.html#papers/study/nlp)　·　[评论分析代码 / Comment analysis code](https://github.com/chengshu228/Computational_Communication_NLP)

**2020.01 – 2020.12**　·　`核心参与人` / Core contributor

**基于生成式模型与深度学习的复杂物理系统研究**<br>
*Studying complex physical systems with generative models and deep learning*

`二维渗流 / 2D percolation` `蒙特卡洛模拟 / Monte Carlo simulation` `卷积神经网络 / CNN` `抗噪测试 / Noise robustness`

- **空间结构表征**　我参与蒙特卡洛模拟，构建二维渗流数据集，设计并比较 **4 种 CNN 架构**，提取空间特征并预测物理参数。通过阈值分类，卷积网络能够定位从局部连通到整体贯通的相变区间。
- **生成式模型与鲁棒性**　我构建变分自编码器（VAE）和卷积变分自编码器（cVAE），生成新的渗流结构和扰动样本，评估模型的抗噪性、泛化能力与外推性能。
- **无监督学习**　我用主成分分析（PCA）和 K-means 聚类研究无标签数据中的临界现象。第一主成分与渗流参数 p 呈显著线性相关，与两个序参量均未呈现显著线性相关性。论文《Machine Learning Percolation Model》于 2021 年在 arXiv 公开，代码于 2022 年发布。

- **Spatial representations**　I helped build a two-dimensional percolation dataset using Monte Carlo simulations. I designed and compared **four CNN architectures** for spatial feature extraction and physical parameter prediction. Threshold-based CNN classifiers identified the transition region where a cluster first spans the lattice.
- **Generative models and robustness**　I built a variational autoencoder (VAE) and a convolutional variational autoencoder (cVAE) to generate new percolation configurations and perturbed samples. I evaluated noise robustness, generalization and extrapolation.
- **Unsupervised learning**　I used principal component analysis (PCA) and K-means clustering to study the transition in unlabeled data. The first principal component showed a statistically significant linear correlation with the percolation parameter p, but no significant linear correlation with either order parameter. We posted “Machine Learning Percolation Model” on arXiv in 2021 and released the code in 2022.

[研究详情 / Research details](https://chengshu228.github.io/projects/lattice/)　·　[预印本 / Preprint](https://arxiv.org/abs/2101.08928)　·　[GitHub](https://github.com/chengshu228/Percolation_Model_ML)

</details>

<details>
<summary><strong>学术成果与引用 · Publications and citations</strong></summary>

### [学术成果 · Publications](https://chengshu228.github.io/#papers/publications)

<table>
  <tr>
    <td valign="top" width="76%">
      <strong>2026.05 申请 / Filed May 2026</strong> · 共同发明人 / Co-inventor<br>
      <a href="https://chengshu228.github.io/papers/patent/"><strong>用于检测住宅楼供水管网泄漏的系统及方法</strong><br>System and method for detecting leaks in the water supply network of a residential building</a><br>
      <code>住宅供水管网 / Residential water networks</code> <code>泄漏监测 / Leak monitoring</code> <code>仿真预训练 / Simulation pretraining</code> <code>现场微调 / Field fine-tuning</code><br>
      Moez Louati, Oussama Choura, <strong>程术</strong>（<strong>Shu Cheng</strong>） and Sen Li<br>
      <em>中国发明专利 · 申请号 / Chinese invention patent · Application No. 202610610104.7</em><br>
      用仿真样本训练检测模型，再以楼宇实测数据校准。香港科技大学于 2026 年 5 月 6 日提出申请。该专利现已获授权。<br>
      The system trains a detector on simulated leaks and calibrates it with building measurements. The Hong Kong University of Science and Technology filed the application on May 6, 2026. The patent has since been granted.<br>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>用物理仿真生成带标签的运行与泄漏样本，训练基础网络。部署到目标建筑前，再利用现场观测校准网络参数，随后对运行数据进行异常识别。</p>
        <p>这项中国发明专利已获授权，涵盖住宅楼供水管网泄漏检测系统及其使用方法。申请号为 202610610104.7。</p>
        <p>Physical simulations generate labelled operating and leak scenarios for pretraining. Measurements from the target building then adapt the network before it classifies anomalies in operational data.</p>
        <p>China granted an invention patent for the system and method for detecting leaks in residential water supply networks (application No. 202610610104.7).</p>
      </details>
      <details><summary>引用格式 · Cite this patent</summary>
        <p>Louati, M., Choura, O., <strong>Cheng, S.</strong>, &amp; Li, S. (2026). <em>System and method for detecting leaks in the water supply network of a residential building</em> (Granted Chinese invention patent, application No. 202610610104.7). The Hong Kong University of Science and Technology.</p>
        <details><summary>BibTeX</summary><pre>@misc{Louati2026Residential,&#10;  author = {Louati, Moez and Choura, Oussama and <strong>Cheng, Shu</strong> and Li, Sen},&#10;  title = {{System and method for detecting leaks in the water supply network of a residential building}},&#10;  year = {2026},&#10;  howpublished = {Granted Chinese invention patent, application No. 202610610104.7},&#10;  note = {Filed May 6, 2026 by The Hong Kong University of Science and Technology}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/patent/">复制 APA、BibTeX 或申请号 · Copy APA, BibTeX or application number</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>已授权</code><br>
      <code>Granted</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2026</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/review/"><strong>供水管网智能泄漏检测的挑战与研究方向</strong><br>AI-Based Leak Detection in Water Distribution Systems: A Review of Challenges and Future Directions</a><br>
      <code>供水管网泄漏 / Water network leaks</code> <code>PRISMA</code> <code>数据稀缺 / Data scarcity</code> <code>传感器噪声 / Sensor noise</code><br>
      <strong>程术</strong>（<strong>Shu Cheng</strong>） &amp; Moez Louati<br>
      <em>Journal of Pipeline Systems Engineering and Practice</em><br>
      DOI <code>10.1061/JPSEA2/PSENG-2298</code><br>
      综述纳入 179 篇研究，其中 138 篇来自数据库检索，41 篇来自引文追踪。我分析了现场数据稀缺、噪声和多源不确定性对管网泄漏检测的影响。<br>
      We reviewed 179 studies, including 138 identified through database searches and 41 through citation tracking. We examined how limited field data, noise and other sources of uncertainty affect leak detection.<br>
      <a href="https://github.com/chengshu228/Challenges-in-Leak-Detection">8 张文献附表 / 8 supplementary tables</a> · <a href="https://scholar.google.com/scholar?q=%22AI-Based%20Leak%20Detection%20in%20Water%20Distribution%20Systems%3A%20A%20Review%20of%20Challenges%20and%20Future%20Directions%22">Google Scholar</a> · <a href="https://search.crossref.org/search/works?q=10.1061%2FJPSEA2%2FPSENG-2298">Crossref</a>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, &amp; Louati, M. (in press). AI-based leak detection in water distribution systems: A review of challenges and future directions. <em>Journal of Pipeline Systems Engineering and Practice</em>. https://doi.org/10.1061/JPSEA2/PSENG-2298</p>
        <details><summary>BibTeX</summary><pre>@article{ChengLouatiLeakDetection,&#10;  author = {<strong>Cheng, Shu</strong> and Louati, Moez},&#10;  title = {{AI}-Based Leak Detection in Water Distribution Systems: A Review of Challenges and Future Directions},&#10;  journal = {Journal of Pipeline Systems Engineering and Practice},&#10;  year = {in press},&#10;  doi = {10.1061/JPSEA2/PSENG-2298}&#10;}</pre></details>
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
      <a href="https://chengshu228.github.io/papers/transfer/"><strong>从水力仿真到高层建筑现场的泄漏检测</strong><br>A Transfer Learning-Based Leak Detection Solution for Field Application in High-Rise Building Water Networks</a><br>
      <code>高层建筑泄漏检测 / High-rise leak detection</code> <code>水力仿真 / Hydraulic simulation</code> <code>1D-CNN</code> <code>迁移学习 / Transfer learning</code><br>
      <strong>程术</strong>（<strong>Shu Cheng</strong>）, Oussama Choura and Moez Louati<br>
      <em>迁移学习 / Transfer learning</em><br>
      尚无可核实的 DOI / No verified DOI<br>
      用水力仿真预训练一维卷积网络，再以少量现场样本微调。在受测高层建筑中，开阀和关阀两种工况的泄漏检测 F1 均超过 0.90。<br>
      We pretrained a 1D CNN on simulated hydraulic signals and adapted it with limited field data. Leak detection F1 exceeded 0.90 with the valve open and closed in the building tested.<br>
      <a href="https://scholar.google.com/scholar?q=%22A%20Transfer%20Learning-Based%20Leak%20Detection%20Solution%20for%20Field%20Application%20in%20High-Rise%20Building%20Water%20Networks%22">Google Scholar</a> · <a href="https://search.crossref.org/search/works?q=A%20Transfer%20Learning-Based%20Leak%20Detection%20Solution%20for%20Field%20Application%20in%20High-Rise%20Building%20Water%20Networks">Crossref 检索 / Search Crossref</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>先用水力仿真序列学习泄漏特征，再固定部分网络层，只用有限的现场标注调整其余参数。分别计算开阀和关阀时的 F1，检查模型能否同时控制误报与漏报。</p>
        <p>在受测高层建筑中，开阀和关阀两种工况的现场泄漏检测 F1 均超过 0.90。实验验证了少量现场样本可用于适配仿真模型，换到其他管网后仍需独立验证。</p>
        <p>I pretrained the network on hydraulic time series, froze selected layers and updated the remaining weights with limited field labels. I calculated F1 separately with the valve open and closed to assess the balance between precision and recall.</p>
        <p>Field F1 exceeded 0.90 with the valve open and with it closed in the high-rise building tested. The experiment showed that limited local labels could adapt the simulation-trained model at this site. Other networks require independent validation.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, Choura, O., &amp; Louati, M. (2026). <em>A transfer learning-based leak detection solution for field application in high-rise building water networks</em> [Manuscript submitted for publication].</p>
        <details><summary>BibTeX</summary><pre>@unpublished{Cheng2026Transfer,&#10;  author = {<strong>Cheng, Shu</strong> and Choura, Oussama and Louati, Moez},&#10;  title = {{A Transfer Learning-Based Leak Detection Solution for Field Application in High-Rise Building Water Networks}},&#10;  year = {2026},&#10;  note = {Manuscript submitted for publication, under review}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/transfer/">复制 APA 或 BibTeX · Copy APA or BibTeX</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>在审</code><br>
      <code>Under review</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2026</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/fusion/"><strong>压力信号能否独立完成高层建筑泄漏检测？</strong><br>Beyond Multimodal Fusion: The Cost-Effectiveness of Single Signals for Leak Detection in High-Rise Buildings</a><br>
      <code>泄漏检测 / Leak detection</code> <code>压力与流量 / Pressure and flow</code> <code>多模态卷积网络 / Multimodal CNN</code> <code>传感器成本效益 / Sensor cost-effectiveness</code><br>
      <strong>程术</strong>（<strong>Shu Cheng</strong>）, Oussama Choura and Moez Louati<br>
      <em>多模态感知 / Multimodal sensing</em><br>
      尚无可核实的 DOI / No verified DOI<br>
      比较压力、流量与振动的传感器组合。关阀时，单压力模型准确率为 97.53%，加入流量后 F1 从 0.9851 提高到 0.9924。<br>
      We compared pressure, flow and vibration signals. With the valve closed, pressure alone gave 97.53% accuracy. Adding flow raised F1 from 0.9851 to 0.9924.<br>
      <a href="https://scholar.google.com/scholar?q=%22Beyond%20Multimodal%20Fusion%3A%20The%20Cost-Effectiveness%20of%20Single%20Signals%20for%20Leak%20Detection%20in%20High-Rise%20Buildings%22">Google Scholar</a> · <a href="https://search.crossref.org/search/works?q=Beyond%20Multimodal%20Fusion%3A%20The%20Cost-Effectiveness%20of%20Single%20Signals%20for%20Leak%20Detection%20in%20High-Rise%20Buildings">Crossref 检索 / Search Crossref</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>在相同阀门状态下，以压力模型为基线，逐一对照其他传感器组合。用分类准确率衡量整体判对比例，用 F1 考察泄漏识别的精确率和召回率。</p>
        <p>关阀实验中，仅用压力信号时，分类准确率为 97.53%，F1 为 0.9851。加入流量信号后，F1 为 0.9924。</p>
        <p>I used pressure alone as the baseline and compared sensor combinations under the same valve condition. Accuracy measures overall correct classifications, while F1 combines precision and recall for leak detection.</p>
        <p>With the valve closed, pressure alone yielded 97.53% classification accuracy and an F1 score of 0.9851. With both pressure and flow signals, the F1 score was 0.9924.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, Choura, O., &amp; Louati, M. (2026). <em>Beyond multimodal fusion: The cost-effectiveness of single signals for leak detection in high-rise buildings</em> [Manuscript submitted for publication].</p>
        <details><summary>BibTeX</summary><pre>@unpublished{Cheng2026Signals,&#10;  author = {<strong>Cheng, Shu</strong> and Choura, Oussama and Louati, Moez},&#10;  title = {{Beyond Multimodal Fusion: The Cost-Effectiveness of Single Signals for Leak Detection in High-Rise Buildings}},&#10;  year = {2026},&#10;  note = {Manuscript submitted for publication, under review}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/fusion/">复制 APA 或 BibTeX · Copy APA or BibTeX</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>在审</code><br>
      <code>Under review</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2026 年在审稿 / 2026 manuscript under review</strong> · 共同第一作者 / Co-first author<br>
      <a href="https://chengshu228.github.io/papers/percolation/"><strong>二维渗流模型与临界状态识别</strong><br>Machine Learning Percolation Model</a><br>
      <code>渗流临界点 / Percolation threshold</code> <code>临界状态识别 / Critical state classification</code> <code>变分自编码器 / VAE</code> <code>主成分分析 / PCA</code><br>
      <a href="https://arxiv.org/abs/2101.08928"><strong>预印本 / Preprint (2021)</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Percolation_Model_ML"><strong>GitHub</strong></a>
      <strong>程术</strong>（<strong>Shu Cheng</strong>）, Fei He, Huai Zhang, Ka-Di Zhu and Yaolin Shi<br>
      <em>2021 年 arXiv 预印本 / 2021 arXiv preprint · 2101.08928</em><br>
      预印本 DOI / Preprint DOI <a href="https://doi.org/10.48550/arXiv.2101.08928"><code>10.48550/arXiv.2101.08928</code></a><br>
      用蒙特卡洛模拟生成二维格点，比较四种卷积网络与无监督方法。阈值分类可定位临界区间。第一主成分与渗流参数 p 呈显著线性相关，与两个序参量均未呈现显著线性相关性。<br>
      We generated 2D lattices by Monte Carlo simulation and compared four CNNs with unsupervised methods. Threshold classification located the transition region. The first principal component showed a statistically significant linear correlation with the percolation parameter p, but no significant linear correlation with either order parameter.<br>
      <a href="https://scholar.google.com/scholar?q=%22Machine%20Learning%20Percolation%20Model%22">Google Scholar</a> · <a href="https://commons.datacite.org/doi.org/10.48550/arxiv.2101.08928">DataCite record</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>用卷积网络回归物理量并进行阈值分类，用 VAE 和卷积 VAE 生成新构型以检验抗噪与外推能力。无标签实验则使用主成分分析（PCA）和 K-means 探索格点结构。</p>
        <p>前三种卷积网络能够估计论文考察的物理量，第四种网络通过阈值分类定位临界区间。第一主成分与渗流参数 p 呈显著线性相关，与两个序参量均未呈现显著线性相关性。预印本与代码分别于 2021 年和 2022 年公开。</p>
        <p>We used CNNs for regression and threshold classification. A VAE and a convolutional VAE generated new configurations for noise and extrapolation tests. We also explored unlabelled patterns using PCA and K-means.</p>
        <p>The first three CNNs estimated the physical quantities studied, while the fourth located the transition region through threshold classification. The first principal component showed a statistically significant linear correlation with the percolation parameter p, but no significant linear correlation with either order parameter. The preprint and code were released in 2021 and 2022, respectively.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, He, F., Zhang, H., Zhu, K.-D., &amp; Shi, Y. (2021). <em>Machine learning percolation model</em> [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2101.08928</p>
        <details><summary>BibTeX</summary><pre>@misc{Cheng2021Percolation,&#10;  author = {<strong>Cheng, Shu</strong> and He, Fei and Zhang, Huai and Zhu, Ka-Di and Shi, Yaolin},&#10;  title = {{Machine Learning Percolation Model}},&#10;  year = {2021},&#10;  eprint = {2101.08928},&#10;  archivePrefix = {arXiv},&#10;  doi = {10.48550/arXiv.2101.08928},&#10;  url = {https://arxiv.org/abs/2101.08928}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/percolation/">复制 APA、BibTeX 或 DOI · Copy APA, BibTeX or DOI</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>在审</code><br>
      <code>Under review</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025.11</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/iahr-br/"><strong>高层建筑供水系统的物理约束混合学习与泄漏诊断</strong><br>Physics-Informed Hybrid Learning for Predictive Leak Diagnostics in High-Rise Water Systems</a><br>
      <code>水力瞬变 / Hydraulic transients</code> <code>小波系数 / Wavelet coefficients</code> <code>物理约束学习 / Physics-informed learning</code> <code>泄漏量估计 / Leak rate estimation</code><br>
      <strong>程术</strong>（<strong>Shu Cheng</strong>）, Oussama Choura and Moez Louati<br>
      <em>IAHR 瞬变流国际会议论文 · 巴西 / Paper at the International IAHR Meeting on Transient Flows · Brazil</em><br>
      尚无可核实的 DOI / No verified DOI<br>
      将瞬变流方程约束引入卷积网络，融合压力与振动来估计泄漏概率、位置和泄漏量。论文发表时现场验证仍在进行。<br>
      We combined flow equations with pressure and vibration signals to estimate leak probability, location and size. Field validation was ongoing at publication.<br>
      <a href="https://files.abrhidro.org.br/Eventos/Trabalhos/277/IAHR0003-1-20260115-223118.pdf">会议论文 PDF / Conference paper (PDF)</a> · <a href="https://anais.abrhidro.org.br/job.php?Job=18789">会议记录 / Conference record</a> · <a href="https://www.iahr.org/library/infor?pid=41053">IAHR 会议数据库 / IAHR conference library</a> · <a href="https://scholar.google.com/scholar?q=%22Physics-Informed%20Hybrid%20Learning%20for%20Predictive%20Leak%20Diagnostics%20in%20High-Rise%20Water%20Systems%22">Google Scholar</a> · <a href="https://search.crossref.org/search/works?q=Physics-Informed%20Hybrid%20Learning%20for%20Predictive%20Leak%20Diagnostics%20in%20High-Rise%20Water%20Systems">Crossref 检索 / Search Crossref</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>方案用瞬变压力波的小波系数初始化卷积核，再融合以 1 kHz 采样的压力信号与振动信号。多任务输出层分别估计泄漏概率、楼层与住户位置以及泄漏量。</p>
        <p>论文提出用香港科技大学第 4 座的现场实测数据进行评估，计划用 30% 的数据做迁移适配，保留 70% 用于验证。论文发表时现场验证仍在进行，尚未报告最终的现场准确率。</p>
        <p>The design initializes convolutional filters with wavelet coefficients from pressure transients. It fuses pressure sampled at 1 kHz with vibration signals and predicts leak probability, floor and flat, and leak size.</p>
        <p>The paper proposed using 30% of the field measurements from Tower 4 at HKUST for model adaptation and reserving 70% for validation. Field validation was ongoing at publication, and the paper reported no final field accuracy.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, Choura, O., &amp; Louati, M. (2025). Physics-informed hybrid learning for predictive leak diagnostics in high-rise water systems. In <em>Proceedings of the 1st International Meeting on Transient Flows</em>. IAHR. https://anais.abrhidro.org.br/job.php?Job=18789</p>
        <details><summary>BibTeX</summary><pre>@inproceedings{Cheng2025Vitoria,&#10;  author = {<strong>Cheng, Shu</strong> and Choura, Oussama and Louati, Moez},&#10;  title = {{Physics-Informed Hybrid Learning for Predictive Leak Diagnostics in High-Rise Water Systems}},&#10;  booktitle = {Proceedings of the 1st International Meeting on Transient Flows},&#10;  year = {2025},&#10;  address = {Vitória, Brazil},&#10;  url = {https://anais.abrhidro.org.br/job.php?Job=18789}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/iahr-br/">复制 APA 或 BibTeX · Copy APA or BibTeX</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>会议</code><br>
      <code>Conference</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025.06</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/iahr-sg/"><strong>基于机器学习的建筑供水管道泄漏检测</strong><br>Machine Learning for Building Water Pipeline Leak Detection</a><br>
      <code>供水管网仿真 / Water network simulation</code> <code>漏点定位 / Leak localization</code> <code>多任务卷积网络 / Multitask CNN</code> <code>楼层与住户识别 / Floor and unit identification</code><br>
      <strong>程术</strong>（<strong>Shu Cheng</strong>）, Oussama Choura and Moez Louati<br>
      <em>第 41 届 IAHR 世界大会海报 · 新加坡 / Poster at the 41st IAHR World Congress · Singapore</em><br>
      尚无可核实的 DOI / No verified DOI<br>
      在 4 层、12 户的住宅仿真管网中，模型同时预测楼层、住户与漏点。无噪声时三项同时正确的比例为 95.33%。<br>
      In a simulated four-storey building with 12 flats, the model identified the floor, flat and leak point together in 95.33% of noise-free trials.<br>
      <a href="https://scholar.google.com/scholar?q=%22Machine%20Learning%20for%20Building%20Water%20Pipeline%20Leak%20Detection%22">Google Scholar</a> · <a href="https://search.crossref.org/search/works?q=Machine%20Learning%20for%20Building%20Water%20Pipeline%20Leak%20Detection">Crossref 检索 / Search Crossref</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>在 4 层、12 户的仿真管网中生成不同位置的泄漏样本。网络从同一组信号预测楼层、住户与漏点，将三项都正确的样本计为联合定位成功。</p>
        <p>在无噪声仿真中，楼层、住户和位置三项同时预测正确的比例为 95.33%。这一结果仅适用于该仿真条件。</p>
        <p>We simulated leaks at different points in a four-storey network serving 12 households. The network estimates the floor, flat and leak point from the same signals. A joint prediction counts as correct only when all three labels match.</p>
        <p>In the noise-free simulation, all three labels were correct in 95.33% of cases. This figure applies to that simulation setting only.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, Choura, O., &amp; Louati, M. (2025, June 22–27). <em>Machine learning for building water pipeline leak detection</em> [Poster presentation]. 41st IAHR World Congress, Singapore.</p>
        <details><summary>BibTeX</summary><pre>@misc{Cheng2025Singapore,&#10;  author = {<strong>Cheng, Shu</strong> and Choura, Oussama and Louati, Moez},&#10;  title = {{Machine Learning for Building Water Pipeline Leak Detection}},&#10;  howpublished = {Poster presented at the 41st {IAHR} World Congress, Singapore},&#10;  month = {June},&#10;  year = {2025}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/iahr-sg/">复制 APA 或 BibTeX · Copy APA or BibTeX</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>会议</code><br>
      <code>Conference</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2025.03</strong> · 合作作者 / Co-author<br>
      <a href="https://chengshu228.github.io/papers/california/"><strong>基于 LSTM 神经网络的南加州中期地震预测</strong><br>Medium-term prediction of earthquakes in Southern California using LSTM neural network</a><br>
      <code>南加州地震 / Southern California earthquakes</code> <code>时空特征 / Spatiotemporal features</code> <code>LSTM</code> <code>回溯检验 / Retrospective testing</code><br>
      <a href="https://html.rhhz.net/ZGKXYDXXB/1689212769576-766955186.htm"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Earthquake_LSTM/tree/main/California_V2"><strong>GitHub · 相关代码 / Related code</strong></a><br>
      Yixuan Wang, Huai Zhang, Yaolin Shi and <strong>程术</strong>（<strong>Shu Cheng</strong>）<br>
      <em>中国科学院大学学报 42(2), 199–208 / Journal of University of Chinese Academy of Sciences 42(2), 199–208</em><br>
      DOI <a href="https://doi.org/10.7523/j.ucas.2023.068"><code>10.7523/j.ucas.2023.068</code></a><br>
      从 1932–2021 年南加州地震目录提取 11 项指标。回溯检验中，使用 24 个月输入的模型 2 在震级 ≥ 6 的测试任务中取得 0.62 的 R 评分。<br>
      We derived 11 indicators from the 1932–2021 Southern California catalogue. In retrospective testing, model 2 used 24 months of history and scored R = 0.62 for events of magnitude 6 or greater.<br>
      <a href="https://scholar.google.com/scholar?q=%22%E5%9F%BA%E4%BA%8ELSTM%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E7%9A%84%E5%8D%97%E5%8A%A0%E5%B7%9E%E4%B8%AD%E6%9C%9F%E5%9C%B0%E9%9C%87%E9%A2%84%E6%B5%8B%22">Google Scholar</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>从历史目录构建 11 项地震活动指标，以随后一年的最大震级为目标。设置 3 种模型配置，对照 12 个月与 24 个月的输入窗口，并在扩大研究区后复测。</p>
        <p>在 2002 年 3 月至 2021 年 9 月的回溯测试中，模型 2 对 6 级及以上地震的 R 评分为 0.62。研究还分析了 2010 年 4 月的 7.2 级地震个例。该分数对应特定模型与历史区间，不能据此确认实时预报能力。</p>
        <p>We derived 11 seismicity indicators and targeted the largest magnitude over the following year. Three configurations compared 12- and 24-month input windows and tested an expanded study area.</p>
        <p>For events of magnitude 6 or higher, model 2 achieved a retrospective R score of 0.62 on the March 2002 to September 2021 test period. The study also examined the April 2010 magnitude 7.2 event. These historical results do not establish real-time forecasting skill.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p>Wang, Y., Zhang, H., Shi, Y., &amp; <strong>Cheng, S.</strong> (2025). Medium-term prediction of earthquakes in Southern California using LSTM neural network. <em>Journal of University of Chinese Academy of Sciences, 42</em>(2), 199–208. https://doi.org/10.7523/j.ucas.2023.068</p>
        <details><summary>BibTeX</summary><pre>@article{Wang2025California,&#10;  author = {Wang, Yixuan and Zhang, Huai and Shi, Yaolin and <strong>Cheng, Shu</strong>},&#10;  title = {{Medium-term prediction of earthquakes in Southern California using LSTM neural network}},&#10;  journal = {Journal of University of Chinese Academy of Sciences},&#10;  year = {2025},&#10;  volume = {42},&#10;  number = {2},&#10;  pages = {199--208},&#10;  doi = {10.7523/j.ucas.2023.068},&#10;  language = {Chinese}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/california/">复制 APA、BibTeX 或 DOI · Copy APA, BibTeX or DOI</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.09</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/sun/"><strong>基于神经网络预测太阳黑子变化</strong><br>Predicting sunspot variations through neural network</a><br>
      <code>太阳黑子周期 / Sunspot cycles</code> <code>LSTM</code> <code>1D-CNN</code> <code>蝴蝶图重建 / Butterfly diagram reconstruction</code><br>
      <a href="https://html.rhhz.net/ZGKXYDXXB/1635324143468-546264003.htm"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Sunspot_ANN"><strong>GitHub</strong></a><br>
      <strong>程术</strong>（<strong>Shu Cheng</strong>）, Yaolin Shi and Huai Zhang<br>
      <em>中国科学院大学学报 39(5), 615–626 / Journal of University of Chinese Academy of Sciences 39(5), 615–626</em><br>
      DOI <a href="https://doi.org/10.7523/j.ucas.2021.0068"><code>10.7523/j.ucas.2021.0068</code></a><br>
      结合 LSTM 和一维卷积，按 13 个纬度带重建太阳黑子蝴蝶图。论文对第 25 太阳周年均黑子数的峰值预测为 163.4。<br>
      We reconstructed the sunspot butterfly diagram across 13 latitude bands with LSTMs and 1D convolutions. The paper forecast a peak annual mean sunspot number of 163.4 for cycle 25.<br>
      <a href="https://scholar.google.com/scholar?q=%22%E5%9F%BA%E4%BA%8E%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E9%A2%84%E6%B5%8B%E5%A4%AA%E9%98%B3%E9%BB%91%E5%AD%90%E5%8F%98%E5%8C%96%22">Google Scholar</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>用 LSTM 和一维卷积网络分析不同时间分辨率的记录。数量序列用于估计周期峰值，面积记录按 13 个纬度带分别建模，再沿纬度排列各带的月度结果。</p>
        <p>重建了黑子面积随时间与纬度变化的蝴蝶图。论文对第 25 太阳周给出的年均黑子数峰值预测为 163.4（2025 年），月均峰值预测为 245.9（2024 年 10 月）。两项均为论文发表时的预测值，年均和月均采用不同的时间尺度。</p>
        <p>I used LSTMs and one-dimensional convolutional networks at different time resolutions. Count series supported peak forecasts. I modelled monthly areas in 13 latitude bands and arranged the results by latitude.</p>
        <p>The model reconstructed a butterfly diagram of sunspot area over time and latitude. For solar cycle 25, the paper forecast an annual mean peak of 163.4 in 2025 and a monthly mean peak of 245.9 in October 2024. Both figures are forecasts made at publication and refer to different averaging periods.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, Shi, Y., &amp; Zhang, H. (2022). Predicting sunspot variations through neural network. <em>Journal of University of Chinese Academy of Sciences, 39</em>(5), 615–626. https://doi.org/10.7523/j.ucas.2021.0068</p>
        <details><summary>BibTeX</summary><pre>@article{Cheng2022Sun,&#10;  author = {<strong>Cheng, Shu</strong> and Shi, Yaolin and Zhang, Huai},&#10;  title = {{Predicting sunspot variations through neural network}},&#10;  journal = {Journal of University of Chinese Academy of Sciences},&#10;  year = {2022},&#10;  volume = {39},&#10;  number = {5},&#10;  pages = {615--626},&#10;  doi = {10.7523/j.ucas.2021.0068},&#10;  language = {Chinese}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/sun/">复制 APA、BibTeX 或 DOI · Copy APA, BibTeX or DOI</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.01</strong> · 合作作者 / Co-author<br>
      <a href="https://chengshu228.github.io/papers/sichuan/"><strong>长短时记忆神经网络在中期地震预报中的探索——以川滇地区为例</strong><br>Exploration of long short-term memory neural network in intermediate earthquake forecast: A case study in Sichuan-Yunnan region</a><br>
      <code>川滇地震活动 / Sichuan–Yunnan seismicity</code> <code>滑动时空窗口 / Sliding space-time windows</code> <code>LSTM</code> <code>年最大震级 / Annual maximum magnitude</code><br>
      <a href="https://www.researchgate.net/publication/359106562_2022_zhangduanshijiyishenjingwangluozaizhongqidezhenyubaozhongdetansuo--yichuandiandequweili"><strong>论文原文（作者版） / Author copy</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Earthquake_LSTM/tree/main/chuandian"><strong>GitHub · 相关代码 / Related code</strong></a><br>
      Linfang Li, Yaolin Shi and <strong>程术</strong>（<strong>Shu Cheng</strong>）<br>
      <em>地球物理学报 65(1), 12–25 / Chinese Journal of Geophysics 65(1), 12–25</em><br>
      DOI <a href="https://doi.org/10.6038/cjg2022P0086"><code>10.6038/cjg2022P0086</code></a><br>
      以 16 项地震活动指标估计 9 个子区下一年的最大震级。在 8∶2 时间划分下，2010–2019 年震级 ≥ 6 的回溯检验 R 评分为 0.407。<br>
      We used 16 indicators to estimate the next year’s maximum magnitude in nine subregions. With an 80/20 time split, the 2010–2019 retrospective R score was 0.407 for magnitudes of 6 or greater.<br>
      <a href="https://people.ucas.edu.cn/~0002017">作者成果目录 / Author bibliography</a> · <a href="https://scholar.google.com/scholar?q=%22%E9%95%BF%E7%9F%AD%E6%97%B6%E8%AE%B0%E5%BF%86%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E5%9C%A8%E4%B8%AD%E6%9C%9F%E5%9C%B0%E9%9C%87%E9%A2%84%E6%8A%A5%E4%B8%AD%E7%9A%84%E6%8E%A2%E7%B4%A2%E2%80%94%E2%80%94%E4%BB%A5%E5%B7%9D%E6%BB%87%E5%9C%B0%E5%8C%BA%E4%B8%BA%E4%BE%8B%22">Google Scholar</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>用滑动时空窗口计算 16 项指标，估计 9 个子区域随后一年的最大震级。按时间顺序分别采用 7∶3 和 8∶2 的训练集与测试集划分，记录不同震级阈值下的表现。</p>
        <p>采用 80% 训练、20% 测试的划分时，2010 至 2019 年 6 级及以上地震回溯检验的 R 评分为 0.407。该评分对应特定时间段、阈值及样本划分。</p>
        <p>We calculated 16 indicators in sliding space–time windows to estimate the next year’s maximum magnitude in nine subregions. Chronological 70/30 and 80/20 splits allowed evaluation at different magnitude thresholds.</p>
        <p>With an 80/20 training and test split, the retrospective R score was 0.407 for magnitude 6 or larger earthquakes during 2010–2019. This score is specific to that period, threshold and split.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p>Li, L., Shi, Y., &amp; <strong>Cheng, S.</strong> (2022). Exploration of long short-term memory neural network in intermediate earthquake forecast: A case study in Sichuan-Yunnan region. <em>Chinese Journal of Geophysics, 65</em>(1), 12–25. https://doi.org/10.6038/cjg2022P0086</p>
        <details><summary>BibTeX</summary><pre>@article{Li2022Sichuan,&#10;  author = {Li, Linfang and Shi, Yaolin and <strong>Cheng, Shu</strong>},&#10;  title = {{Exploration of long short-term memory neural network in intermediate earthquake forecast: A case study in Sichuan-Yunnan region}},&#10;  journal = {Chinese Journal of Geophysics},&#10;  year = {2022},&#10;  volume = {65},&#10;  number = {1},&#10;  pages = {12--25},&#10;  doi = {10.6038/cjg2022P0086},&#10;  language = {Chinese}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/sichuan/">复制 APA、BibTeX 或 DOI · Copy APA, BibTeX or DOI</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2022.01</strong> · 合作作者 / Co-author<br>
      <a href="https://chengshu228.github.io/papers/wenchuan/"><strong>运用 LSTM 神经网络对川滇地区的地震中期预报——回溯性预测 2008 年汶川 Ms 8.0 地震的探索</strong><br>Application of LSTM neural network for intermediate-term earthquake prediction: Retrospective prediction of 2008 Wenchuan Mₛ8.0 earthquake</a><br>
      <code>汶川地震 / Wenchuan earthquake</code> <code>LSTM</code> <code>强震样本加权 / Large-event weighting</code> <code>震级误差 / Magnitude error</code><br>
      <a href="https://html.rhhz.net/ZGKXYDXXB/1634086078925-441599902.htm"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Earthquake_LSTM/tree/main/chuandian"><strong>GitHub · 相关代码 / Related code</strong></a><br>
      Yaolin Shi, Linfang Li and <strong>程术</strong>（<strong>Shu Cheng</strong>）<br>
      <em>中国科学院大学学报 39(1), 1–12 / Journal of University of Chinese Academy of Sciences 39(1), 1–12</em><br>
      DOI <a href="https://doi.org/10.7523/j.ucas.2021.0063"><code>10.7523/j.ucas.2021.0063</code></a><br>
      改变研究区和大震样本权重，检验汶川地震回溯结果。按时间以 7∶3 划分数据时，完整测试集中 70.2% 的震级估计误差在 ±0.5 级以内。<br>
      We varied the study area and weights for large earthquakes to test the Wenchuan case. With a chronological 70/30 split, 70.2% of all test estimates fell within ±0.5 magnitude units.<br>
      <a href="https://scholar.google.com/scholar?q=%22%E8%BF%90%E7%94%A8LSTM%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E5%AF%B9%E5%B7%9D%E6%BB%87%E5%9C%B0%E5%8C%BA%E7%9A%84%E5%9C%B0%E9%9C%87%E4%B8%AD%E6%9C%9F%E9%A2%84%E6%8A%A5%E2%80%94%E2%80%94%E5%9B%9E%E6%BA%AF%E6%80%A7%E9%A2%84%E6%B5%8B2008%E5%B9%B4%E6%B1%B6%E5%B7%9DMS8.0%E5%9C%B0%E9%9C%87%E7%9A%84%E6%8E%A2%E7%B4%A2%22">Google Scholar</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>把 1970 至 2019 年地震目录转成包含 16 项指标的时空序列，训练 LSTM 估计随后一年的最大震级。通过扩大区域、改变损失函数中大震样本的权重进行对照。</p>
        <p>按时间顺序用前 70% 的数据训练，后 30% 测试。测试集中，70.2% 的样本震级误差在 ±0.5 级以内，18.7% 的样本高估超过 0.5 级，11.1% 的样本低估超过 0.5 级。三项比例描述整个测试集，不能解释为 2008 年汶川地震的发生概率。</p>
        <p>We transformed the 1970–2019 catalogue into sequences of 16 indicators and trained an LSTM to estimate the following year’s maximum magnitude. We then expanded the region and varied the weights of large events in the loss function.</p>
        <p>The first 70% of the time series was used for training and the remaining 30% for testing. Of the test estimates, 70.2% were within ±0.5 magnitude units of the observed value, 18.7% were more than 0.5 units too high, and 11.1% were more than 0.5 units too low. These proportions describe the full test set and do not give the probability of the 2008 Wenchuan earthquake.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p>Shi, Y., Li, L., &amp; <strong>Cheng, S.</strong> (2022). Application of LSTM neural network for intermediate-term earthquake prediction: Retrospective prediction of 2008 Wenchuan Mₛ8.0 earthquake. <em>Journal of University of Chinese Academy of Sciences, 39</em>(1), 1–12. https://doi.org/10.7523/j.ucas.2021.0063</p>
        <details><summary>BibTeX</summary><pre>@article{Shi2022Wenchuan,&#10;  author = {Shi, Yaolin and Li, Linfang and <strong>Cheng, Shu</strong>},&#10;  title = {{Application of LSTM neural network for intermediate-term earthquake prediction: Retrospective prediction of 2008 Wenchuan $M_{S}$8.0 earthquake}},&#10;  journal = {Journal of University of Chinese Academy of Sciences},&#10;  year = {2022},&#10;  volume = {39},&#10;  number = {1},&#10;  pages = {1--12},&#10;  doi = {10.7523/j.ucas.2021.0063},&#10;  language = {Chinese}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/wenchuan/">复制 APA、BibTeX 或 DOI · Copy APA, BibTeX or DOI</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="76%">
      <strong>2021</strong> · 第一作者 / First author<br>
      <a href="https://chengshu228.github.io/papers/karst/"><strong>华北岩溶泉流量波动的机器学习预测</strong><br>Machine learning for predicting discharge fluctuation of a karst spring in North China</a><br>
      <code>龙子祠泉 / Longzici Spring</code> <code>泉流量预测 / Discharge forecasting</code> <code>MLP</code> <code>LSTM</code> <code>SVR</code><br>
      <a href="https://link.springer.com/article/10.1007/s11600-020-00522-0"><strong>论文原文 / Article</strong></a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/Spring_LSTM"><strong>GitHub</strong></a><br>
      <strong>程术</strong>（<strong>Shu Cheng</strong>）, Xiaojuan Qiao, Yaolin Shi and Dawei Wang<br>
      <em>Acta Geophysica 69(1), 257–270</em><br>
      DOI <a href="https://doi.org/10.1007/s11600-020-00522-0"><code>10.1007/s11600-020-00522-0</code></a><br>
      用龙子祠泉 32 年的降水与流量记录比较三种模型。多层感知机、LSTM 和支持向量回归的归一化 RMSE 分别为 0.0318、0.0329 和 0.1991。<br>
      We compared three models on 32 years of rainfall and discharge records at Longzici Spring. Normalized RMSE was 0.0318 for the MLP, 0.0329 for the LSTM and 0.1991 for support vector regression.<br>
      <a href="https://scholar.google.com/scholar?q=%22Machine%20learning%20for%20predicting%20discharge%20fluctuation%20of%20a%20karst%20spring%20in%20North%20China%22">Google Scholar</a> · <a href="https://search.crossref.org/search/works?q=10.1007%2Fs11600-020-00522-0">Crossref 检索 / Search Crossref</a>
      <details><summary>研究方法与结果 · Methods and findings</summary>
        <p>统一归一化降水和流量记录，比较多层感知机（MLP）、长短期记忆网络（LSTM）和支持向量回归（SVR）。分别计算均方误差、平均绝对误差和均方根误差（RMSE）。</p>
        <p>在归一化数据上，MLP、LSTM 和 SVR 的 RMSE 分别为 0.0318、0.0329 和 0.1991。两种神经网络的 RMSE 均低于 SVR，MLP 比 LSTM 低 0.0011。MLP 和 LSTM 的归一化平均绝对误差（MAE）分别为 0.0254 和 0.0272。该差异针对龙子祠泉的观测数据和本文设置。</p>
        <p>I normalized the precipitation and discharge series and compared a multilayer perceptron (MLP), an LSTM and support vector regression (SVR). The evaluation used mean squared error, mean absolute error and root mean squared error (RMSE).</p>
        <p>On the normalized scale, RMSE was 0.0318 for the MLP, 0.0329 for the LSTM and 0.1991 for SVR. Both neural networks had lower RMSE than SVR. On this dataset, the MLP’s RMSE was 0.0011 lower than the LSTM’s. Normalized mean absolute error (MAE) was 0.0254 for the MLP and 0.0272 for the LSTM.</p>
      </details>
      <details><summary>引用格式 · Cite this paper</summary>
        <p><strong>Cheng, S.</strong>, Qiao, X., Shi, Y., &amp; Wang, D. (2021). Machine learning for predicting discharge fluctuation of a karst spring in North China. <em>Acta Geophysica, 69</em>(1), 257–270. https://doi.org/10.1007/s11600-020-00522-0</p>
        <details><summary>BibTeX</summary><pre>@article{Cheng2021Karst,&#10;  author = {<strong>Cheng, Shu</strong> and Qiao, Xiaojuan and Shi, Yaolin and Wang, Dawei},&#10;  title = {{Machine learning for predicting discharge fluctuation of a karst spring in North China}},&#10;  journal = {Acta Geophysica},&#10;  year = {2021},&#10;  volume = {69},&#10;  number = {1},&#10;  pages = {257--270},&#10;  doi = {10.1007/s11600-020-00522-0}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/papers/karst/">复制 APA、BibTeX 或 DOI · Copy APA, BibTeX or DOI</a>
      </details>
    </td>
    <td align="right" valign="top">
      <code>已发表</code><br>
      <code>Published</code>
    </td>
  </tr>
</table>

</details>

<details>
<summary><strong>博士论文 · Doctoral dissertation</strong></summary>

[《基于机器学习的时间序列分析：以太阳黑子、泉流量和地震预报为例》](https://github.com/chengshu228/phd-thesis)<br>
[*Time series analysis based on machine learning: The cases of sunspot, spring discharge and earthquake prediction*](https://github.com/chengshu228/phd-thesis)

`自然时间序列 / Natural time series` `太阳黑子 / Sunspots` `龙子祠泉 / Longzici Spring` `泉流量预测 / Spring discharge forecasting` `地震预报 / Earthquake prediction` `LSTM`

太阳黑子实验中，LSTM 与一维卷积组合的预测表现略优于单一模型。龙子祠泉实验中，仅使用前一个月的流量就能较好地预测下一个月。南加州地震实验则暴露出过拟合，部分模型在训练集上误差很小，在测试集上误差却明显增大。

The combined LSTM and one-dimensional CNN performed slightly better than either model alone for sunspots. At Longzici Spring, one month of discharge history supported a one-month forecast. In Southern California, several models fit the training data closely but made much larger errors on held-out earthquake records.

引用按论文题名页署期（2021 年 12 月）。2022 年获博士学位，2023 年 6 月公开 LaTeX 源码。暂无可核实的 DOI。<br>
The citation follows the December 2021 title page. The degree was awarded in 2022 and the LaTeX source was released in June 2023. No DOI has been verified.

[博士论文 LaTeX 源码 · Dissertation source](https://github.com/chengshu228/phd-thesis) · [论文详情 · Dissertation details](https://chengshu228.github.io/index.html#papers/study/thesis) · <a href="https://scholar.google.com/scholar?q=%22%E5%9F%BA%E4%BA%8E%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0%E7%9A%84%E6%97%B6%E9%97%B4%E5%BA%8F%E5%88%97%E5%88%86%E6%9E%90%EF%BC%9A%E4%BB%A5%E5%A4%AA%E9%98%B3%E9%BB%91%E5%AD%90%E3%80%81%E6%B3%89%E6%B5%81%E9%87%8F%E5%92%8C%E5%9C%B0%E9%9C%87%E9%A2%84%E6%8A%A5%E4%B8%BA%E4%BE%8B%22">Google Scholar</a>

<details><summary>引用格式 · Cite this dissertation</summary>
        <p><strong>Cheng, S.</strong> (2021). <em>Time series analysis based on machine learning: The cases of sunspot, spring discharge and earthquake prediction</em> [Doctoral dissertation, University of Chinese Academy of Sciences]. GitHub. https://github.com/chengshu228/phd-thesis</p>
        <details><summary>BibTeX</summary><pre>@phdthesis{Cheng2021TimeSeries,&#10;  author = {<strong>Cheng, Shu</strong>},&#10;  title = {{Time series analysis based on machine learning: The cases of sunspot, spring discharge and earthquake prediction}},&#10;  school = {University of Chinese Academy of Sciences},&#10;  year = {2021},&#10;  month = {December},&#10;  language = {Chinese},&#10;  url = {https://github.com/chengshu228/phd-thesis}&#10;}</pre></details>
        <a href="https://chengshu228.github.io/index.html#papers/study/thesis">复制 APA 或 BibTeX · Copy APA or BibTeX</a>
      </details>

</details>

<details>
<summary><strong>研究代码 · Research code</strong></summary>

- [**质谱与分子结构 · Mass spectra and molecular structures**](https://github.com/chengshu228/MassSpectra) · [复旦博士后研究 · Postdoctoral research at Fudan](https://chengshu228.github.io/index.html#papers/at/spectra)<br>
  用 Seq2Seq 和 Transformer 从谱峰序列生成候选分子的 SMILES 字符串。<br>
  I used Seq2Seq and Transformer models to generate candidate SMILES strings from spectral peaks.
- [**太阳活动 · Solar activity**](https://github.com/chengshu228/Sunspot_ANN) · [论文详情 · Paper details](https://chengshu228.github.io/papers/sun/)<br>
  分析 300 多年的太阳黑子观测数据，按 13 个纬度带重建蝴蝶图。<br>
  I used over 300 years of sunspot observations to reconstruct the solar butterfly diagram across 13 latitude bands.
- [**泉流量预测 · Spring discharge forecasting**](https://github.com/chengshu228/Spring_LSTM) · [博士论文研究案例 · Dissertation case study](https://chengshu228.github.io/index.html#papers/study/thesis/spring)<br>
  国科大博士论文中的龙子祠泉流量预测案例，研究代码于 2022 年 7 月归档。<br>
  I archived the code for the Longzici Spring case study from my UCAS dissertation in July 2022.
- [**断层反演 · Fault inversion**](https://github.com/chengshu228/Fault_Inverse_CNN) · [博士研究 · Doctoral research](https://chengshu228.github.io/index.html#papers/at/fault)<br>
  从测站位移的空间分布反演断层参数。<br>
  I used a CNN to infer fault parameters from the spatial pattern of station displacements.
- [**地震目录 · Earthquake catalogs**](https://github.com/chengshu228/Earthquake_LSTM) · [博士研究 · Doctoral research](https://chengshu228.github.io/index.html#papers/at/fault)<br>
  基于历史地震目录回溯检验 LSTM 的预测表现。<br>
  I tested an LSTM retrospectively using historical earthquake catalogs.
- [**公众评论分析 · Public comment analysis**](https://github.com/chengshu228/Computational_Communication_NLP) · [国科大博士研究 · Doctoral research at UCAS](https://chengshu228.github.io/index.html#papers/at/nlp)<br>
  用 LDA 提取中文评论的讨论主题，用 SnowNLP 比较不同类别评论的情感分布。<br>
  I used LDA to identify topics in Chinese comments and SnowNLP to compare sentiment across categories.
- [**二维渗流 · 2D percolation**](https://github.com/chengshu228/Percolation_Model_ML) · [研究详情 · Research details](https://chengshu228.github.io/projects/lattice/index.html)<br>
  比较四种卷积网络，并用变分自编码器生成扰动样本，研究渗流临界状态的识别。<br>
  I compared four CNN architectures and used a variational autoencoder to generate perturbed samples for identifying the percolation threshold.

</details>

[工程项目 · Projects](https://chengshu228.github.io/index.html#projects) &nbsp; · &nbsp; [技术方向 · Expertise](https://chengshu228.github.io/#expertise) &nbsp; · &nbsp; [论文 · Publications](https://chengshu228.github.io/#papers/publications)

---

<p align="center">
  <a href="https://chengshu228.github.io/#about/site">关于本站 · About this site</a> &nbsp; · &nbsp; <a href="https://github.com/chengshu228/chengshu228.github.io">网站源码 · Website source</a> &nbsp; · &nbsp; <a href="mailto:cheng.shu228@mail.com">Email</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/shu-cheng-06986b335/">LinkedIn</a>
</p>
