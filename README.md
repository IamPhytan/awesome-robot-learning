<!--lint disable double-link-->
# Awesome Robot Learning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of hardware, software, benchmarks, and educational resources for robot learning.

Resources for collecting demonstrations, building robot learning systems, training policies in simulation, and evaluating learned behaviors in the real world.

## Contents

- [Data Collection](#data-collection)
- [Robot Hardware](#robot-hardware)
  - [Small Robot Arms](#small-robot-arms)
  - [Medium Robot Arms](#medium-robot-arms)
  - [Collaborative Robot Arms](#collaborative-robot-arms)
  - [Single-Arm Mobile Robots](#single-arm-mobile-robots)
  - [Dual-Arm Mobile Robots](#dual-arm-mobile-robots)
  - [Mobile Torso Robots](#mobile-torso-robots)
  - [Bipedal Robots](#bipedal-robots)
- [Robot Learning Frameworks](#robot-learning-frameworks)
- [Simulation](#simulation)
- [Benchmarks](#benchmarks)
  - [Simulation Benchmarks](#simulation-benchmarks)
  - [Simulation and Real-World Benchmarks](#simulation-and-real-world-benchmarks)
  - [Real-World Benchmarks](#real-world-benchmarks)
- [Learning Resources](#learning-resources)
  - [Courses and Lectures](#courses-and-lectures)
  - [Publications](#publications)

## Data Collection

Handheld and wearable interfaces for recording human manipulation demonstrations, including Universal Manipulation Interface (UMI) variants. List is sorted alphabetically.

- [FastUMI](https://www.fastumi.com/FastUMI) - Hardware-independent UMI system designed to simplify demonstration collection across different robot platforms.
- [Grabette](https://github.com/pollen-robotics/grabette) - Robotic data recording device developed by Pollen Robotics.
- [HandUMI](https://github.com/murobotics-ai/handumi-hw) - Open-source wearable UMI interface for collecting bimanual manipulation demonstrations without a robot.
- [Sunday Robotics Skill Capture Glove](https://www.sunday.ai/blog/no-robot-data) - Wearable interface for capturing human manipulation skills without collecting demonstrations on a robot.
- [Trossen Robotics TRumi](https://www.trossenrobotics.com/trumi) - Handheld system for recording manipulation demonstrations and preparing robot learning datasets.
- [UMI](https://umi-gripper.github.io) - Universal Manipulation Interface for transferring demonstrations recorded with handheld grippers to robot policies.
- [YUBI](https://yubi.airoa.io) - Finger-actuated gripper interface for collecting dexterous bimanual manipulation data.

## Robot Hardware

Physical platforms for teleoperation, imitation learning, reinforcement learning, and policy deployment.

### Small Robot Arms

- [SO-100](https://huggingface.co/docs/lerobot/en/so100) - 🤗 Low-cost, open-source leader-follower robot arm design developed by the LeRobot team. Now depreacted in favour of the SO-101.
- [SO-101](https://huggingface.co/docs/lerobot/en/so101) - 🤗 Low-cost, open-source leader-follower robot arm design supported by LeRobot.

### Medium Robot Arms

Grouped by mechanical design similarities and product families rather than alphabetical order.

- [Trossen ViperX 300S](https://www.trossenrobotics.com/viperx-300) - Robot arm for manipulation and robotics research.
- [Trossen ALOHA ViperX](https://www.trossenrobotics.com/viperx-aloha) - ViperX arm configured for ALOHA-style teleoperation and imitation learning.
- [AgileX PiPER](https://global.agilex.ai/products/piper) - Six-axis robot arm for manipulation research and teleoperation.


- [Trossen WidowX](https://www.trossenrobotics.com/widowx-ai) - Desktop robot arm platform for manipulation and robot learning.
- [The Robot Learning Company TRLC-DK1](https://github.com/robot-learning-co/trlc-dk1) - Developer kit for building and experimenting with robot learning systems.
- [AgileX PiPER-X](https://global.agilex.ai/products/piper-x) - PiPER-X robot arm for manipulation and robot learning applications.
- [Robo-1](https://www.robo.inc/#robo-1) - Robot arm platform from Robo.
- [ARX-R5](https://arx-x.com/?product/22.html) - Robot arm platform for manipulation and teleoperation.
- [ARX-X5](https://arx-x.com/?product/21.html) - Robot arm platform for manipulation research.
- [Seeed reBot-DevArm](https://github.com/Seeed-Projects/reBot-DevArm) - Open-source robot arm platform with B601-DM and B601-RS variants.
  - B601-DM
  - B601-RS
- [I2RT YAM](https://i2rt.com/products/yam-6-dof-arm) - Yet Another Manipulator (YAM): Six-degree-of-freedom robot arm for manipulation and robot learning.
  - [I2RT BIG YAM](https://i2rt.com/products/big-yam-6-dof-arm) - Larger variant of the YAM robot arm.
  - [I2RT YAM Pro](https://i2rt.com/products/yam-pro-6-dof-arm-copy) - Pro variant of the YAM robot arm.
  - [I2RT YAM Ultra](https://i2rt.com/products/yam-ultra-6-dof-arm) - Ultra variant of the YAM robot arm.
  - [I2RT YAM Leader](https://i2rt.com/products/yam-leader) - Leader arm for teleoperation of YAM robot platforms.

### Collaborative Robot Arms

- [Elephant Robotics myCobot](https://www.elephantrobotics.com/en/mycobot-en) - Compact collaborative robot arms for education and experimentation.
- [Fairino FR Series](https://www.frtech.fr/FRSeriesProducts) - Family of collaborative robot arms for industrial and research applications.
- [UFACTORY Lite 6](https://www.ufactory.us/product/lite-6) - Compact six-axis collaborative robot arm.
- [UFACTORY xArm](https://www.ufactory.us/xarm) - Family of collaborative robot arms for manipulation and automation.

### Single-Arm Mobile Robots

- [LeKiwi](https://github.com/SIGRobotics-UIUC/LeKiwi) - 🤗 Open-source mobile manipulation platform combining an omnidirectional base with a single arm. ([Documentation](https://huggingface.co/docs/lerobot/en/lekiwi))

### Dual-Arm Mobile Robots

Platforms with dual arms mounted on a mobile base in a top-facing configuration.

- [Mobile ALOHA](https://mobile-aloha.github.io) - Stanford research platform for whole-body teleoperation and bimanual mobile manipulation, combining Trossen ViperX arms with an AgileX Tracer base.
- [Trossen Mobile AI](https://www.trossenrobotics.com/mobile-ai) - Bimanual robot learning workstation succeeding the commercial [ALOHA Mobile](https://www.trossenrobotics.com/aloha-mobile) kit, with an optional powered mobile base.
- [AgileX COBOT Magic](https://global.agilex.ai/products/cobot-magic-bimanual-teleoperation-platform-mobile-aloha) - Mobile ALOHA-based bimanual teleoperation platform using AgileX PiPER arms and a Tracer mobile base.
- [ARX-LIFT](https://arx-x.com/?product/24.html) - Mobile dual-arm manipulation platform with a lifting mechanism.
- [Galaxea R1 Lite](https://galaxea-ai.com/en/product2.html) - Mobile bimanual manipulation platform with two top-mounted 6-DoF arms, a 3-DoF articulated torso, and an omnidirectional base.
- [XLeRobot](https://github.com/Vector-Wangel/XLeRobot) - Low-cost, open-source mobile bimanual robot built on LeRobot, SO-100/SO-101, LeKiwi, and Bambot.

### Mobile Torso Robots

Platforms with arms mounted on a torso in a side-facing configuration.

- [ARX-X7](https://arx-x.com/?product/23.html) - Mobile torso-style bimanual manipulation platform.
- [Galaxea R1 Pro](https://galaxea-ai.com/en/product2.html) - Wheeled humanoid robot with two shoulder-mounted 7-DoF arms, a 4-DoF articulated torso, and an omnidirectional base.
- [Unitree G1-D](https://www.unitree.com/mobile/G1-D/) - Humanoid manipulation platform with two 7-DoF arms, a 2-DoF waist, a vertical lifting column, and an optional powered mobile base.

### Bipedal Robots

- [Microduck](https://pollen-robotics.com/microduck) - Small open-source biped for reinforcement learning and sim-to-real locomotion experiments.

## Robot Learning Frameworks

Software and research frameworks for teleoperation, dataset collection, training, robot control, and policy deployment.

- [LeRobot](https://huggingface.co/lerobot) - Open-source framework developed by Hugging Face 🤗 for robot data collection, policy training, and deployment. [GitHub](https://github.com/huggingface/lerobot) / [Docs](https://huggingface.co/docs/lerobot).
- [Robot Control Stack (RCS)](https://robotcontrolstack.github.io) - ROS-free sim-to-real framework developed by the University of Technology Nuremberg in collaboration with TU Dresden, Siemens, and TUM.
- [Force-Aware Robotic Manipulation (FARM)](https://tactile-farm.github.io) - Imitation learning framework developed by the IAS Lab at TU Darmstadt for contact-rich manipulation using tactile-conditioned diffusion policies.
- [Isaac Teleop](https://nvidia.github.io/IsaacTeleop) - NVIDIA's framework for robot teleoperation, motion retargeting, and demonstration data collection across simulated and real-world robots.
- [VLA Foundry](https://tri-ml.github.io/vla_foundry) - Open-source framework developed by the Toyota Research Institute (TRI) for unified LLM, VLM, and VLA training. [GitHub](https://github.com/TRI-ML/vla_foundry) / [Docs](https://tri-ml.github.io/vla_foundry/docs).
- [Robot I/O (RIO)](https://robot-i-o.github.io) - Cross-embodiment robot learning framework developed by Carnegie Mellon University in collaboration with TU Delft, Bosch Center for AI, and Lavoro AI. [GitHub](https://github.com/robot-i-o/rio) / [Docs](https://robotio-docs.netlify.app).

## Simulation

Physics engines and simulation platforms for robot learning, policy evaluation, and sim-to-real transfer.

- [BotsTest AI Lab](https://ai.botstest.com/) - Zero-install browser robotics simulation workbench powered by MuJoCo 4.2.0 WASM and Rapier3D across 74 official MuJoCo Menagerie robots with 3-tier physics-verified tasks.
- [Genesis World](https://genesis-world.readthedocs.io) - Physics simulation platform for robotics and embodied AI research.
- [Isaac Sim](https://github.com/isaac-sim/IsaacSim) - NVIDIA robotics simulator for physics-based simulation, sensor modeling, and synthetic data generation.
- [MuJoCo](https://mujoco.org) - Physics engine for simulating articulated mechanical systems and contact dynamics.
- [Newton](https://github.com/newton-physics/newton) - Open-source physics simulation engine designed for GPU-accelerated robot learning.
  - [Kamino](https://disneyresearch.github.io/kamino-site) - Newton physics solver designed for parallel simulation of mechanisms with complex mechanical couplings.
  - [Steel](https://github.com/skild-ai/steel) - GPU-accelerated rigid-body solver within Newton designed for scalable manipulation simulation.

## Benchmarks

Environments and evaluation suites for measuring robot policy performance, generalization, and task completion.

### Simulation Benchmarks

- [BEHAVIOR-1K](https://github.com/StanfordVL/BEHAVIOR-1K) - Embodied AI benchmark for everyday activities in simulated household environments.
- [CALVIN](http://calvin.cs.uni-freiburg.de) - Benchmark for language-conditioned, long-horizon robot manipulation.
- [LADDER](https://ladderrobotics.ai) - Benchmark designed to isolate long-horizon manipulation challenges.
- [LBM Eval](https://github.com/ToyotaResearchInstitute/lbm_eval) - Simulation task suite for evaluating large behavior models. ([Paper](https://toyotaresearchinstitute.github.io/lbm1))
- [LIBERO](https://libero-project.github.io/main.html) - Benchmark for lifelong robot learning and knowledge transfer across manipulation tasks.
- [ManiSkill](https://maniskill.readthedocs.io) - Simulation environments and benchmarks for generalizable robot manipulation and reinforcement learning. ([GitHub](https://github.com/zhuoqun-chen/ManiSkill3))
- [Meta-World](https://meta-world.github.io) - Robot manipulation benchmark for multi-task and meta-reinforcement learning. ([GitHub](https://github.com/Farama-Foundation/Metaworld))
- [MolmoSpaces](https://molmospaces.allen.ai/environment) - Simulation environments and evaluation resources for embodied AI and robot manipulation.
- [OGBench](https://seohong.me/projects/ogbench) - Benchmark for offline goal-conditioned reinforcement learning.
- [RLBench](https://github.com/stepjam/RLBench) - Vision-based robot manipulation benchmark with task demonstrations for imitation learning.
- [RoboCasa](https://github.com/robocasa/robocasa) - Simulation framework for household manipulation tasks in diverse kitchen environments.
- [RoboLab](https://research.nvidia.com/labs/srl/projects/robolab) - Simulation benchmark for evaluating robot policies trained on real-world data. ([GitHub](https://github.com/NVLabs/RoboLab), [Paper](https://arxiv.org/abs/2604.09860))
- [robosuite](https://robosuite.ai) - MuJoCo-based robot manipulation simulation framework and benchmark environments. ([GitHub](https://github.com/ARISE-Initiative/robosuite))
- [RoboTwin 2.0](https://robotwin-platform.github.io) - Simulation benchmark and data generation framework for generalizable robot manipulation.

### Simulation and Real-World Benchmarks

- [RoboBuilder](https://ghadinehme.com/robobuilder.github.io) - Benchmark for agent-driven robot hardware and software co-design, with both simulated and physical tests.
- [RoboDojo](https://robodojo-benchmark.com) - Generalist manipulation benchmark spanning simulated and physical robots, with tasks testing multiple dimensions of policy capability.

### Real-World Benchmarks

- [Poke & Wiggle](https://pokeandwiggle.com) - Real-world robot policy evaluation platform and leaderboard for comparing manipulation performance.
- [RoboColosseum](https://robocolosseum.ai) - Evaluation platform and leaderboard for testing robot models on physical robots across real-world environments.

## Learning Resources

### Courses and Lectures

- [ETH Zurich - Robot Learning: From Fundamentals to Foundation Models (2026)](https://cvg.ethz.ch/lectures/Robot-Learning) - Oier Mees' course covering imitation learning, reinforcement learning, and modern vision-language-action models, with hands-on assignments and guest lectures.
  - [GitHub](https://github.com/mees-robot-learning-course/ethz-course-2026)
  - [Main Lectures](https://www.youtube.com/playlist?list=PLPU18BnWYUZJx3_d901-GD6BGpeWwE2vx)
  - [Guest Lectures](https://www.youtube.com/playlist?list=PLPU18BnWYUZIpmc2GuFlSXVGJxXZVeZ2B)
- [Carnegie Mellon University - Introduction to Robot Learning (16-831)](https://16-831-s24.github.io) - Guanya Shi's course on the foundations of robot decision-making, covering reinforcement learning, imitation learning, visual learning, and sim-to-real transfer.
- [Mila / Université de Montréal - Robot Learning (2025)](https://www.youtube.com/playlist?list=PLMe2pHxzxHp-UJ1jd-uuGSGK7P7Phtm-f) - Glen Berseth's graduate course focusing on foundation models, scaling deep reinforcement learning, and generalist robot policies.
- [TU Berlin - Marc Toussaint's AI Lectures](https://marctoussaint.github.io/AI-lectures/) - Lecture notes and slides covering the mathematical and algorithmic foundations of robotics, optimization, machine learning, and robot learning.
  - [GitHub](https://github.com/MarcToussaint/AI-lectures)
  - [TU Berlin website](https://www.user.tu-berlin.de/mtoussai/teaching)

### Publications

- [From World Models to World Action Models: A Concise Tutorial for Robotics](https://arxiv.org/abs/2607.00836) - Tutorial on world models and world action models for robotics.
- [Robot Learning](https://robotlearningbook.com) - Online book by Glen Berseth on robot learning.
- [Robot Learning: A Tutorial](https://arxiv.org/abs/2510.12403) - Introduction to robot learning methods, accompanied by interactive educational material, written by the LeRobot 🤗 team. ([Hugging Face Space](https://huggingface.co/spaces/lerobot/robot-learning-tutorial))
- [State of VLA Research at ICLR 2026](https://mbreuss.github.io/blog_post_iclr_26_vla.html) - State of VLA Research at the end of 2025, based on the submissions to the International Conference on Learning Representations (ICLR) 2026.
- [State of Robot VLA/WAM Research at ICLR 2027](https://research.nvidia.com/labs/srl/projects/vla-iclr-2027) - State of VLA/WAM Research at the end of 2026, based on the submissions to the International Conference on Learning Representations (ICLR) 2027.
- [World Model for Robot Learning: A Comprehensive Survey](https://arxiv.org/abs/2605.00080) - Survey of world models and their applications to robot learning.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

## Related Lists

- [Awesome Canadian Robotics](https://github.com/norlab-ulaval/awesome-canadian-robotics)
- [Awesome Robotics Libraries](http://jslee02.github.io/awesome-robotics-libraries)
- [Awesome Robotics](https://github.com/ahundt/awesome-robotics)
