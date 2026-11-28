<div align="center">

## 🌊 WaveLander： A Generalizable Hierarchical Control Framework for UAV Landing on Wave-Disturbed Platforms via Reinforcement Learning

</div>

<p align="center">
  <a href="https://arxiv.org/abs/2607.01281"><img src="https://img.shields.io/badge/arXiv-2607.01281-b31b1b.svg" alt="arXiv:2607.01281"></a>
  <img src="https://img.shields.io/badge/ICARCV%202026-Oral%20Presentation-blue.svg" alt="ICARCV 2026 Oral Presentation">
  <img src="https://img.shields.io/badge/Journal-Work%20in%20Progress-blue.svg" alt="Journal Work in Progress">
  <img src="https://img.shields.io/badge/Code-Future%20Release-orange.svg" alt="Code Future Release">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT">
</p>

<p align="center">
  <strong>Chun-Kit Li</strong>,
  <strong>Iok Long Sit</strong>,
  <strong>Ming Fung Siu</strong>,
  <strong>Ka Yu Kui</strong>,
  <strong>Hin Wang Lin</strong>,
  <strong>Pengyu Wang</strong>,
  <strong>Ling Shi</strong>
</p>

<p align="center">
  Cheng Kar-Shun Robotics Institute<br>
  The Hong Kong University of Science and Technology

</p>

<p align="center">
  <img src="assets/images/overview.png" alt="WaveLander overview" width="100%">
</p>

---

> To the best of our knowledge, <strong>WaveLander</strong> is one of the first learning-based methods for autonomous UAV landing on marine USV platform under wave disturbances.
> The learned policy uses relative height, relative vertical velocity, deck tilt, and tilt rate to set a vertical velocity reference. A conventional flight controller tracks that reference and handles lateral tracking and attitude stabilization.

## Status

🚧 **Journal work in progress; code release to follow.**

We are currently preparing an extended journal version of this work. The code will be open-sourced at a later stage as the journal work progresses.

## Overview

WaveLander is a hierarchical learning-based control framework for UAV landing on wave-disturbed marine platforms. Instead of learning low-level motor commands, WaveLander uses reinforcement learning for high-level vertical landing decisions, while a conventional flight controller handles attitude stabilization, lateral tracking, and velocity tracking.

The learned policy takes a compact platform-relative observation, including relative height, vertical velocity, platform tilt, and tilt-rate information, and outputs a scalar vertical velocity reference. This formulation reduces dynamic platform landing to a low-dimensional timing-aware control problem, where the UAV learns when to descend, hold, or retreat under time-varying platform motion.

WaveLander is evaluated through randomized MuJoCo simulation, Isaac Sim software-in-the-loop transfer, and a representative real-world deployment test. The results show that the learned vertical policy improves touchdown timing compared with fixed-descent behavior and provides a compact interface for deployment-oriented UAV landing on moving marine platforms.

## Paper

WaveLander was accepted for **oral presentation at ICARCV 2026**.

The preprint is available on arXiv: **[arXiv:2607.01281](https://arxiv.org/abs/2607.01281)**.  
An extended journal version is currently in preparation.

## Video

Supplementary experiment videos will be added soon.

## Citation

If you find this work useful, please cite the arXiv preprint:

```bibtex
@misc{li2026wavelander,
  title  = {{WaveLander}: A Generalizable Hierarchical Control Framework for {UAV} Landing on Wave-Disturbed Platforms via Reinforcement Learning},
  author = {Li, Chun-Kit and Sit, Iok Long and Siu, Ming Fung and Kui, Ka Yu and Lin, Hin Wang and Wang, Pengyu and Shi, Ling},
  year   = {2026},
  eprint = {2607.01281},
  archivePrefix = {arXiv},
  primaryClass = {cs.RO},
  url    = {https://arxiv.org/abs/2607.01281}
}
```

## Acknowledgements

We thank **Prof. Ling Shi** for his guidance and support throughout this research project. We also thank **HKUST** and the **Cheng Kar-Shun Robotics Institute** for their support. We are grateful to our colleagues and close collaborators at the **3121B Multi-Agent Systems Laboratory**, including **Fan Zhang**, **Yim Ying Hing**, **Shan Wen**, and **Xiawei Du**, as well as **Shiliang Zhao** from **Zhengzhou University**, for their helpful support during the preparation of this work.


## License

The code will be released under the MIT License upon public release.


