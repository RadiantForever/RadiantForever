<!--
双语版：英文在前，中文在后，逐行对照，不重复区块结构。
仓库：https://github.com/RadiantForever/RadiantForever
-->

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=2F81F7&center=true&vCenter=true&width=760&lines=Robotics+%C2%B7+Motion+Control+%C2%B7+Reinforcement+Learning;Legged+%26+wheel-legged+locomotion+%C2%B7+ROS+2;Train+in+simulation%2C+deploy+on+hardware" alt="typing" />

# Haihong Qiu · 邱海宏

[![Bilibili](https://img.shields.io/badge/Bilibili-475529500-00A1D6?style=flat-square&logo=bilibili&logoColor=white)](https://space.bilibili.com/475529500)
[![Xiaohongshu](https://img.shields.io/badge/Xiaohongshu-FF2442?style=flat-square&logo=xiaohongshu&logoColor=white)](https://www.xiaohongshu.com/user/profile/62dbd953000000001f015c1c)
[![Email](https://img.shields.io/badge/Email-radiant__heart@163.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:radiant_heart@163.com)
![Guangzhou](https://img.shields.io/badge/Guangzhou-China-6E7781?style=flat-square&logo=googlemaps&logoColor=white)
![Profile views](https://komarev.com/ghpvc/?username=RadiantForever&style=flat-square&color=6E7781&label=views)

</div>

## 🚀 About · 关于

- 🎓 Junior, Guangdong University of Technology · 广东工业大学 大三本科生
- 📚 Currently learning robot motion control and reinforcement learning · 正在学：机器人运动控制、强化学习
- 📫 [radiant_heart@163.com](mailto:radiant_heart@163.com) · [Bilibili](https://space.bilibili.com/475529500)

## 🦿 Featured work · 项目

### [RapidWM_WheelLeg_RL](https://github.com/RadiantForever/RapidWM_WheelLeg_RL)

**A general wheel-legged world-model RL framework: zero-code adaptation to 9 heterogeneous robots, 1.2–2.0 min each on a single RTX 4090.**
**通用轮腿世界模型强化学习框架：零改代码适配 9 款异构轮腿，单卡 RTX 4090 每款 1.2–2.0 分钟训完。**

- 🌍 **World model · 世界模型**：semi-implicit world model + 16-step imagined-rollout BPTT, 512 parallel MuJoCo-Warp envs, ~3.6 GB VRAM · 半隐式世界模型 + 16 步想象轨迹 BPTT，512 并行环境，约 3.6 GB 显存
- 🤖 **Zero-code · 零改代码**：9 heterogeneous wheel-legged robots, 1.68–34.91 kg; new robot = one TOML + DiffFK · 9 款异构轮腿，新增机型仅需一份 TOML
- ✅ **25 / 25**：all blind-locomotion evals passed (24° slope, stairs, 40 cm blind drop, double jump) in 1.20–2.01 min from scratch · 盲走评测全通，1.20–2.01 分钟从零训完

[![Code](https://img.shields.io/badge/Code-%E2%86%97-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/RadiantForever/RapidWM_WheelLeg_RL)
[![Web demo](https://img.shields.io/badge/Web%20demo-Online-2F81F7?style=flat-square&logo=googlechrome&logoColor=white)](https://radiantforever.github.io/RapidWM_WheelLeg_RL/)
![License](https://img.shields.io/badge/BSD--3--Clause-3DA639?style=flat-square)

### [supermimic_wheelbipe](https://github.com/RadiantForever/supermimic_wheelbipe)

**Porting SuperMimic to a wheel-legged robot, trained with a world model — no PPO.**
**把 SuperMimic 迁移到轮腿机器人，用世界模型训练，不用 PPO。**

- 🔁 **Porting · 迁移**：SuperMimic → wheel-legged (wheelbipe) · 把 SuperMimic 范式迁移到轮腿机器人
- 🌍 **World model · 世界模型**：differentiable multi-step world model + BPTT in imagined rollouts · 多步可微世界模型 + 想象 rollout 中 BPTT
- 📌 **PR to [awesome-supermimic](https://github.com/miao-org/awesome-supermimic)**：[#7 merged](https://github.com/miao-org/awesome-supermimic/pull/7) · 已向 awesome-supermimic 提交 PR #7（已合并）

One 6-D action policy holding forward velocity, in-place yaw and leg height at the same time.
一个 6 维动作的单策略，同时控住前进速度、原地偏航和腿高。

| | |
|---|---|
| **1.40 m/s** | Forward velocity · 前进速度 |
| **10.21 rad/s** | In-place yaw · 原地偏航 |
| **8 cm** | Leg height, 0.20 – 0.28 m · 腿高 |
| **0 / 16** | Falls · 摔倒数 |
| **4096 envs** | RTX 4090 · 单卡训练 |

[![Code](https://img.shields.io/badge/Code-%E2%86%97-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/RadiantForever/supermimic_wheelbipe)
[![Video](https://img.shields.io/badge/2s%20demo-Bilibili-00A1D6?style=flat-square&logo=bilibili&logoColor=white)](https://www.bilibili.com/video/BV1haxM6CEGm/)
[![Checkpoint](https://img.shields.io/badge/Checkpoint-27.7%20MB%20policy-2F81F7?style=flat-square&logo=github&logoColor=white)](https://github.com/RadiantForever/supermimic_wheelbipe/releases/tag/ckpt-v1)
[![awesome-supermimic](https://img.shields.io/badge/awesome--supermimic-PR%20%237%20merged-3DA639?style=flat-square&logo=github&logoColor=white)](https://github.com/miao-org/awesome-supermimic/pull/7)
![License](https://img.shields.io/badge/MIT-3DA639?style=flat-square)

## 🛠 Tech stack · 技术栈

> **Robotics & learning · 机器人与学习**
>
> ![ROS 1](https://img.shields.io/badge/ROS%201-22314E?style=flat-square&logo=ros&logoColor=white)
> ![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)
> ![Isaac Lab](https://img.shields.io/badge/Isaac%20Lab-76B900?style=flat-square&logo=nvidia&logoColor=white)
> ![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat-square&logo=nvidia&logoColor=white)
> ![MuJoCo](https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat-square)
> ![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square)
> ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)

> **Languages · 语言**
>
> ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
> ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
> ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
> ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

> **Tooling · 工具**
>
> ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
> ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
> ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
> ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

## 📊 This GitHub · 数据

<div align="center">

![Stars](https://img.shields.io/github/stars/RadiantForever?style=flat-square&logo=github&label=stars&color=6E7781)
![Followers](https://img.shields.io/github/followers/RadiantForever?style=flat-square&logo=github&label=followers&color=6E7781)

</div>

## 🌏 Elsewhere · 其他

- 📺 Bilibili · B 站：[space.bilibili.com/475529500](https://space.bilibili.com/475529500)
- 📕 Xiaohongshu · 小红书：[62dbd953000000001f015c1c](https://www.xiaohongshu.com/user/profile/62dbd953000000001f015c1c)
- 📬 Email · 邮箱：[radiant_heart@163.com](mailto:radiant_heart@163.com)

<div align="center">
<sub>Last updated: 2026-11</sub>
</div>
