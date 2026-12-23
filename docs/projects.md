[← GitHub 主页 · Profile](https://github.com/chengshu228) · [中文主页](https://chengshu228.github.io/) · [English portfolio](https://chengshu228.github.io/en/)

# 代表项目 · Selected projects

<a href="https://chengshu228.github.io/projects/g1/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/g1-six-cover.webp" alt="G1 六段连跳仿真 · G1 dance simulation"></a>

### [迎宾机器人｜舞蹈与平衡控制](https://chengshu228.github.io/projects/g1/)

`宇树 G1` `动作重定向` `PPO 强化学习` `全身动作跟踪` `重心转移`

用一套策略控制 G1 的 29 个关节，在 MuJoCo 中完成 **41.2 秒六段连跳**，在 **1,152 次主测试**中均保持全程跟踪。

> [**Reception robot · Dance and balance**](https://chengshu228.github.io/projects/g1/)<br>
> `Unitree G1` `Motion retargeting` `PPO training` `Whole-body tracking` `Weight transfer`<br>
> In MuJoCo, one policy controlled all 29 G1 joints through a **41.2-second, six-part dance** and maintained tracking throughout **all 1,152 main trials**.

[仿真视频 · Demo](https://chengshu228.github.io/assets/g1-six.mp4) &nbsp; · &nbsp; [跟踪误差与测试范围 · Tracking metrics](https://chengshu228.github.io/en/projects/g1/)

<details>
<summary>舞段测试与独立真机实验 · Dance trials and hardware waving test</summary>

`中露科技`　·　**研发时期 · 2026.12 – 至今**　·　[项目详情](https://chengshu228.github.io/projects/g1/)<br>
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

**Zhonglu** · *Development · Dec 2026 – Present*<br>
**Algorithm Engineer · Motion retargeting and whole-body control**

I’m choreographing dances for our reception robot. I use the Unitree G1 to study balance at the start, between steps and at the end of a routine. In one MuJoCo experiment, a single policy controlled all 29 joints through a [41.2-second six-part dance](https://chengshu228.github.io/assets/g1-six.mp4). This routine has only been tested in simulation. In the [Whip evaluation](https://chengshu228.github.io/assets/whip.mp4) with threefold mid-motion perturbations, the motion ended stably in 62 of 64 trials in Isaac Lab and 56 of 64 in MuJoCo. In a separate [hardware test](https://chengshu228.github.io/en/articles/g1-wave/), G1 completed 50 consecutive waves using arm control alone. Its built-in controller maintained balance.

</details>

<a href="https://chengshu228.github.io/projects/arm/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/arm-preview.svg" alt="机械臂拾取示意图 · Single-arm pickup illustration"></a>

### [查房机器人｜垃圾识别与定位、单臂拾取与投放](https://chengshu228.github.io/projects/arm/)

`垃圾识别与定位` `VLA/WAM 评测` `单臂抓取` `夹爪接触建模` `双相机验证`

我在 RoboTwin 2.0 试测了 19 个 VLA/WAM 候选模型，其中 12 个完成了同条件下的全部 50 项任务。我据此提出选型和 GPU 配置建议。随后在 MuJoCo 中接入 **π0.5 和 GR00T**，用两路相机核对单臂抓取、移动和投放垃圾的过程。

> [**Room inspection robot · Litter detection and localization, single-arm pickup and disposal**](https://chengshu228.github.io/projects/arm/)<br>
> `Litter detection and localization` `VLA/WAM evaluation` `Single-arm grasping` `Gripper contact modeling` `Dual-camera validation`<br>
> I screened 19 VLA/WAM candidates in RoboTwin 2.0. I used the 12 comparable full runs across 50 tasks to inform policy selection and GPU sizing. I then integrated **π0.5 and GR00T** in MuJoCo and checked each grasp, transfer and release from two camera views.

[模型评测 · Benchmark](https://chengshu228.github.io/articles/robotwin/) &nbsp; · &nbsp; [缺失回合的影响 · Coverage](https://chengshu228.github.io/articles/robotwin-coverage/)

<details>
<summary>选型与仿真验证 · Policy selection and simulation</summary>

`中露科技`　·　**研发时期 · 2026.10 – 至今**<br>
**算法工程师 · 垃圾识别与定位、模型选型及单臂抓取**

我负责查房机器人的**垃圾识别与定位**，研究如何结合客房图像中的目标位置和清理指令生成单臂抓取动作。

我在覆盖 50 项通用操作任务的 RoboTwin 2.0 环境中，按各模型支持的任务试测了 19 个 VLA/WAM 候选模型。我对比了[同等条件下完成整轮评测的 12 个模型](https://chengshu228.github.io/articles/robotwin/)，把部分任务的结果单列，整理出选型报告和 GPU 配置建议。

为了验证单臂能否夹稳垃圾并送到指定位置，我在 MuJoCo 的同一场景中接入 **π0.5 和 GR00T**，对照两路相机画面与物体运动，逐步检查抓取、移动和投放。我交付了仿真代码、场景配置和操作文档。真实客房中的垃圾识别、定位与抓取仍在联调，尚未统计真机拾取成功率。

**Zhonglu** · *Development · Oct 2026 – Present*<br>
**Algorithm Engineer · Litter detection, localization, policy selection and single-arm grasping**

I work on identifying and locating litter in guest-room images and using cleanup instructions to guide a single-arm grasp. I tested 19 VLA and WAM models on the RoboTwin tasks each supported. I [compared the 12 models with complete runs](https://chengshu228.github.io/articles/robotwin/) under identical conditions and recommended policies and GPU configurations.

To check the actual pickup sequence, I integrated **π0.5 and GR00T** into the same MuJoCo scene. I compared two camera views with simulated object motion during each grasp, transfer and release. I delivered the code, scene settings and instructions. Testing in real rooms is ongoing, and hardware pickup success rates have yet to be measured.

</details>

<a href="https://chengshu228.github.io/projects/pipes/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/scene-5.webp" alt="供水管网泄漏示意图 · Water pipe leak illustration"></a>

### [香港 ITF 智能管道项目｜多模态感知与泄漏诊断](https://chengshu228.github.io/projects/pipes/)

`水力仿真` `多传感器融合` `Sim-to-Real 迁移` `1D-CNN 检漏` `多任务漏点定位`

我用水力仿真数据预训练 1D-CNN，再用少量现场数据微调。模型在高层住宅现场测试中的泄漏检测 **F1 达到 0.94**。

> [**Hong Kong ITF Smart Pipes · Multimodal sensing and leak diagnosis**](https://chengshu228.github.io/projects/pipes/)<br>
> `Hydraulic simulation` `Sensor fusion` `Sim-to-real transfer` `1D-CNN leak detection` `Multitask leak localization`<br>
> I pretrained a 1D CNN on hydraulic simulations and fine-tuned it with a small field dataset. It detected leaks in a high-rise residential building with an **F1 score of 0.94**.

[迁移学习 · Transfer learning](https://chengshu228.github.io/papers/transfer/) &nbsp; · &nbsp; [多传感器融合 · Sensor fusion](https://chengshu228.github.io/papers/fusion/)

<a href="https://chengshu228.github.io/projects/vision/index.html"><img align="right" width="25%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/scene-1.webp" alt="访客跟踪示意图 · Visitor tracking illustration"></a>

### [迎宾机器人｜视觉感知与意图判断](https://chengshu228.github.io/projects/vision/)

`访客属性识别` `相机标定` `地面投影测距` `朝向与停留时间` `等候意图判断`

我为迎宾机器人开发了**访客属性识别**模块，用于估计访客年龄、识别儿童，并分析面部表情和着装。机器人结合距离、身体朝向和停留时间，判断访客是路过还是在等候服务。

> [**Reception robot · Vision and visitor intent**](https://chengshu228.github.io/projects/vision/)<br>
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

### [查房机器人｜物品检测](https://chengshu228.github.io/projects/inspect/)

`花洒归位` `洗护用品清点` `几何判定` `ROS 2 服务` `离线回放`

将花洒归位规则封装为 ROS 2 服务，离线回放**人工标注的支架样本**，验证集 **16/16、测试集 15/15** 均判定正确。

> [**Room inspection robot · Object detection**](https://chengshu228.github.io/projects/inspect/)<br>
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

[阅读全部中文文章](https://chengshu228.github.io/articles/) · [Browse all articles in English](https://chengshu228.github.io/en/articles/)

| 中文 | English |
| --- | --- |
| [重大决策前，先让 AI 唱反调](https://chengshu228.github.io/articles/decision-prompts/) | [Before a big decision, ask AI to argue against you](https://chengshu228.github.io/en/articles/decision-prompts/) |
| [论文汇报与代码库解读｜三组可直接复制的提示词](https://chengshu228.github.io/articles/research-prompts/) | [Three prompts for paper presentations and codebase walkthroughs](https://chengshu228.github.io/en/articles/research-prompts/) |
| [物品识别与分割｜篮子没动，为什么权重也是 255？](https://chengshu228.github.io/articles/object-segmentation/) | [Object recognition and segmentation · Why does a stationary basket get 255?](https://chengshu228.github.io/en/articles/object-segmentation/) |
| [如何用 RoboTwin 为单臂垃圾拾取筛选策略？](https://chengshu228.github.io/articles/robotwin/) | [Using RoboTwin to shortlist policies for single-arm litter pickup](https://chengshu228.github.io/en/articles/robotwin/) |
| [同一篇论文有两个准确率，大模型该怎么查表？](https://chengshu228.github.io/articles/review-retrieval/) | [How should an LLM look up two accuracies from the same paper?](https://chengshu228.github.io/en/articles/review-retrieval/) |
| [在 MuJoCo 里，VLA 的一段动作该跑多久？](https://chengshu228.github.io/articles/action-clock/) | [How long should a VLA action chunk run in MuJoCo?](https://chengshu228.github.io/en/articles/action-clock/) |
| [怎样用大语言模型给招聘文本标注 ESG 议题](https://chengshu228.github.io/articles/esg-labeling/) | [Using an LLM to label ESG topics in job postings](https://chengshu228.github.io/en/articles/esg-labeling/) |
| [RoboTwin 评测中，83.3% 的成功率一定比 70% 好吗？](https://chengshu228.github.io/articles/robotwin-coverage/) | [Does 83.3% beat 70% in a RoboTwin evaluation?](https://chengshu228.github.io/en/articles/robotwin-coverage/) |
| [迎宾 Agent 如何避免向同一位访客反复问好？](https://chengshu228.github.io/articles/greeting-agent/) | [How can a reception agent avoid greeting the same visitor twice?](https://chengshu228.github.io/en/articles/greeting-agent/) |
| [Agent 如何做决策？从视觉模型评测到机器人抓取](https://chengshu228.github.io/articles/agent-loop/) | [How agents make decisions in vision testing and robot grasping](https://chengshu228.github.io/en/articles/agent-loop/) |
| [机器人代码库的两种更新方式](https://chengshu228.github.io/articles/robot-updates/) | [Two ways to update robot software](https://chengshu228.github.io/en/articles/robot-updates/) |
| [用 GPU 服务器远程控制宇树 G1 挥手](https://chengshu228.github.io/articles/g1-wave/) | [How to make a Unitree G1 wave from a remote GPU server](https://chengshu228.github.io/en/articles/g1-wave/) |

<details>
<summary>RoboTwin 评测方法与样本范围 · Benchmark design and coverage</summary>

`RoboTwin 2.0` `单臂垃圾拾取 / Single-arm litter pickup` `VLA/WAM` `策略筛选 / Policy selection` `场景随机化 / Scene randomization`

`VLA/WAM`　·　2026.10 至今 / Oct 2026 – Present　·　[评测方案 · Protocol](https://chengshu228.github.io/en/articles/robotwin/)

为查房机器人的单臂垃圾拾取任务筛选策略，我在 RoboTwin 通用基准上对比了 19 个 VLA/WAM 模型的任务成功率、跨场景表现和 GPU 需求，整理成选型报告。候选模型包括 π0.5、VLAct、OpenWAM、SmolVLA、FastWAM、Efficient-WAM 和 Zero-WAM。

一轮完整评测包含 **1,000 回合**，即 50 项任务 × 2 种场景（标准、随机化）× 各 10 回合。部分模型只公开了少数任务的权重。我将完整评测、部分任务实测和论文报告的结果分开统计，并注明各自覆盖的任务数和回合数。

文章对比了其中 12 个模型在相同任务、场景和回合数下的实测结果。[覆盖率示例](https://chengshu228.github.io/articles/robotwin-coverage/)说明缺失回合怎样改变成功率排名。

To shortlist policies for single-arm litter pickup, I compared 19 VLA/WAM models on the tasks each supported in the 50-task RoboTwin suite. I assessed success rates, generalization and GPU requirements. The article reports results for the 12 models that completed the same set of trials. Each complete run covers 1,000 episodes across standard and randomized scenes. I report partial runs and results from papers separately. See [how missing episodes can change rankings](https://chengshu228.github.io/en/articles/robotwin-coverage/).

</details>
