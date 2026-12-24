<p align="center"><a href="https://github.com/chengshu228/chengshu228/blob/main/README.md">简体中文</a> · <strong><a href="https://github.com/chengshu228/chengshu228/blob/main/README.en.md">English</a></strong></p>

<p align="center">
<a href="https://chengshu228.github.io/en/">
  <picture>
    <source media="(max-width: 600px)" srcset="./profile-mobile-en.svg">
    <img width="100%" src="./profile.svg" alt="Shu Cheng · Embodied AI engineer · PhD, University of Chinese Academy of Sciences">
  </picture>
</a>
</p>

<p align="center">
  <a href="https://chengshu228.github.io/en/projects/"><strong>Robotics &amp; Engineering</strong></a> ·
  <a href="https://chengshu228.github.io/en/papers/"><strong>Research &amp; Publications</strong></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shu-cheng-06986b335/">LinkedIn</a> ·
  <a href="mailto:cheng.shu228@mail.com">Email</a>
</p>

<p align="center">
  <a href="#selected-work">Work</a> &middot; <a href="#research-code">Code</a> &middot; <a href="#selected-writing">Writing</a> &middot; <a href="#background">Bio</a>
</p>

I build perception and motion control systems for service robots in Shanghai. My work spans vision-language-action models (VLAs), world models and world action models (WAMs). I compare manipulation policies in simulation and test visitor recognition and waiting-intent detection on physical robots.

`Isaac Lab` `MuJoCo` `RoboTwin 2.0` `ROS 2` `PyTorch` `ONNX`

## Selected work

**[Dance and balance control on the Unitree G1](https://chengshu228.github.io/en/projects/g1/)**<br>
<a href="https://chengshu228.github.io/assets/g1-six.mp4"><img align="right" width="31%" src="https://raw.githubusercontent.com/chengshu228/chengshu228.github.io/main/assets/g1-six-cover.webp" alt="Watch the G1 dance in MuJoCo"></a>
A single policy controlled 29 joints through a 41.2-second, six-part dance sequence in MuJoCo. The robot tracked the full routine in all 1,152 main simulation trials.  
[Watch the simulation](https://chengshu228.github.io/assets/g1-six.mp4) · [Waving on hardware](https://chengshu228.github.io/en/articles/g1-wave/)

**[Single-arm waste pickup and placement](https://chengshu228.github.io/en/projects/arm/)**  
I built a RoboTwin 2.0 evaluation environment and screened 19 VLA and WAM candidates. Twelve completed all 50 tasks under the same conditions. I then compared π0.5 and GR00T on pick-and-place tasks in MuJoCo.  
[Benchmark design](https://chengshu228.github.io/en/articles/robotwin/)

**[Perception for a reception robot](https://chengshu228.github.io/en/projects/vision/)**  
I used distance, orientation and dwell time to identify visitors waiting for assistance. For room inspection, I combined object detection and instance segmentation experiments with geometric checks in ROS 2 to determine whether a showerhead was back in its holder.  
[Room inspection](https://chengshu228.github.io/en/projects/inspect/)

**[HKUST Smart Pipes · Innovation and Technology Fund](https://chengshu228.github.io/en/projects/pipes/)**  
A leak detector pretrained on hydraulic simulations and fine-tuned with a small field dataset achieved an F1 score of 0.94 in a high-rise residential building.  
[Review tables](https://github.com/chengshu228/Challenges-in-Leak-Detection/blob/main/README.en.md)

[Experiment notes](https://github.com/chengshu228/chengshu228/blob/main/docs/projects.md) · [All projects](https://chengshu228.github.io/en/projects/)

## Research code

- **Time series**  [Seismicity](https://github.com/chengshu228/Earthquake_LSTM/blob/main/README.en.md) · [Sunspots](https://github.com/chengshu228/Sunspot_ANN/blob/main/README.en.md) · [Spring discharge](https://github.com/chengshu228/Spring_LSTM/blob/main/README.en.md)
- **Physics**  [Fault inversion](https://github.com/chengshu228/Fault_Inverse_CNN/blob/main/README.en.md) · [Percolation](https://github.com/chengshu228/Percolation_Model_ML/blob/main/README.en.md)
- **Sequences and text**  [Mass spectra](https://github.com/chengshu228/MassSpectra/blob/main/README.en.md) · [Chinese NLP](https://github.com/chengshu228/Computational_Communication_NLP/blob/main/README.en.md)

## Selected writing

- [An Embodied AI Roadmap for ACT, VLA, WAM and Robot Evaluation](https://chengshu228.github.io/en/articles/embodied-ai-roadmap/)
- [How to read robotics papers in English: Three passes and the Feynman technique](https://chengshu228.github.io/en/articles/robotics-paper-reading/)
- [Collecting data for embodied AI at scale](https://chengshu228.github.io/en/articles/embodied-data/)
- [Comparing policies with unequal task coverage](https://chengshu228.github.io/en/articles/robotwin-coverage/)
- [Interpreting segmentation weights](https://chengshu228.github.io/en/articles/object-segmentation/)
- [Remote control of a physical G1](https://chengshu228.github.io/en/articles/g1-wave/)

<details>
<summary>All 36 articles</summary>

1. [From Dance Video to an Autonomous Humanoid Performance in Eight Steps](https://chengshu228.github.io/en/articles/robot-dance-workflow/)
2. [DoorMan | Learning to open doors in simulation](https://chengshu228.github.io/en/articles/paper-doorman/)
3. [πRL | Online reinforcement learning for flow-based VLAs](https://chengshu228.github.io/en/articles/paper-pi-rl/)
4. [SmolVLA | Compact VLA training and asynchronous inference](https://chengshu228.github.io/en/articles/paper-smolvla/)
5. [TinyVLA | A compact multimodal backbone for manipulation](https://chengshu228.github.io/en/articles/paper-tinyvla/)
6. [VIRAL | From simulated vision to whole-body manipulation on G1](https://chengshu228.github.io/en/articles/paper-viral/)
7. [HALO | Connecting language reasoning, visual subgoals and action](https://chengshu228.github.io/en/articles/paper-halo/)
8. [RDT2 | Studying cross-embodiment transfer with UMI](https://chengshu228.github.io/en/articles/paper-rdt2/)
9. [VLAct | Improving visual-action representations with continued pretraining](https://chengshu228.github.io/en/articles/paper-vlact/)
10. [π₀.₆* | Learning from real robot experience](https://chengshu228.github.io/en/articles/paper-pi06/)
11. [Qwen-RobotManip | Aligning manipulation data across sources](https://chengshu228.github.io/en/articles/paper-qwen-robotmanip/)
12. [RoboTwin 2.0 | Data generation and evaluation for bimanual manipulation](https://chengshu228.github.io/en/articles/paper-robotwin-2/)
13. [UniWAM | Learning where to stop for mobile manipulation](https://chengshu228.github.io/en/articles/paper-uniwam/)
14. [π₀.₅ | Transferring manipulation to unfamiliar environments](https://chengshu228.github.io/en/articles/paper-pi05/)
15. [π₀ | Generating continuous robot actions with flow matching](https://chengshu228.github.io/en/articles/paper-pi0/)
16. [VLA and WAM Compute Requirements on Six A100-80GB GPUs](https://chengshu228.github.io/en/articles/vla-wam-compute/)
17. [Robot Paper List](https://chengshu228.github.io/en/articles/robot-paper-list/)
18. [Teleoperation Data Collection with PICO 4 Ultra and Unitree G1](https://chengshu228.github.io/en/articles/pico-g1-teleoperation/)
19. [An Embodied AI Roadmap for ACT, VLA, WAM and Robot Evaluation](https://chengshu228.github.io/en/articles/embodied-ai-roadmap/)
20. [How to read robotics papers in English: Three passes and the Feynman technique](https://chengshu228.github.io/en/articles/robotics-paper-reading/)
21. [A Review of Simulators for Robot Reinforcement Learning](https://chengshu228.github.io/en/articles/robot-rl-simulators/)
22. [Collecting data for embodied AI at scale](https://chengshu228.github.io/en/articles/embodied-data/)
23. [Robot hardware basics for a 0.5 kg lift](https://chengshu228.github.io/en/articles/robot-hardware/)
24. [AI-assisted annotation with X-AnyLabeling and YOLO model training](https://chengshu228.github.io/en/articles/room-annotation/)
25. [Before a big decision, ask AI to argue against you](https://chengshu228.github.io/en/articles/decision-prompts/)
26. [Three prompts for paper presentations and codebase walkthroughs](https://chengshu228.github.io/en/articles/research-prompts/)
27. [Object recognition and segmentation · Why does a stationary basket get 255?](https://chengshu228.github.io/en/articles/object-segmentation/)
28. [Using RoboTwin to shortlist policies for single-arm litter pickup](https://chengshu228.github.io/en/articles/robotwin/)
29. [How should an LLM look up two accuracies from the same paper?](https://chengshu228.github.io/en/articles/review-retrieval/)
30. [How long should a VLA action chunk run in MuJoCo?](https://chengshu228.github.io/en/articles/action-clock/)
31. [Using an LLM to label ESG topics in job postings](https://chengshu228.github.io/en/articles/esg-labeling/)
32. [Does 83.3% beat 70% in a RoboTwin evaluation?](https://chengshu228.github.io/en/articles/robotwin-coverage/)
33. [How can a reception agent avoid greeting the same visitor twice?](https://chengshu228.github.io/en/articles/greeting-agent/)
34. [How agents make decisions in vision testing and robot grasping](https://chengshu228.github.io/en/articles/agent-loop/)
35. [Two ways to update robot software](https://chengshu228.github.io/en/articles/robot-updates/)
36. [How to make a Unitree G1 wave from a remote GPU server](https://chengshu228.github.io/en/articles/g1-wave/)

</details>

[Browse by topic](https://chengshu228.github.io/en/articles/)

[Frontier Science Research](https://chengshu228.github.io/en/articles/#articles/field/frontier-science)

## Background

I earned my PhD at the University of Chinese Academy of Sciences. My 8+ years in machine learning include doctoral research, postdoctoral work at Fudan University and HKUST, and a Research Associate role at The Hong Kong Polytechnic University.

[Research and citations](https://github.com/chengshu228/chengshu228/blob/main/docs/research.md) · [Dissertation](https://github.com/chengshu228/phd-thesis/blob/main/README.en.md) · [About me](https://chengshu228.github.io/en/about/)

*Make it work, make it right, make it fast.*
