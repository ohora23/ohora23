<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Jeong-Ki Yoo, Ph.D. — Robotics executive and researcher: SLAM, navigation, edge AI, Physical AI" width="100%">
</picture>

<p align="center">
  <a href="https://ohora23.github.io"><img src="https://img.shields.io/badge/Portfolio-ohora23.github.io-2563eb?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/dr-jeongki-yoo-bearrobotics/"><img src="https://img.shields.io/badge/LinkedIn-Jeong--Ki_Yoo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/KAIST-Ph.D._EE_(Robotics)-1e3a8a?style=for-the-badge" alt="KAIST Ph.D.">
</p>

I lead the engineers who make service and logistics robots **see, localize and move reliably**, and I stay close enough to the code to validate results on real robots. Director of Robotics Engineering at [Bear Robotics](https://www.bearrobotics.ai/) since 2024, based in Seoul; previously an assistant professor at Daejeon University and a senior engineer at Samsung Electronics.

<table>
  <tr>
    <td align="center" width="25%"><h3>6,000+</h3><sub>robots built under my leadership</sub></td>
    <td align="center" width="25%"><h3>5</h3><sub>robots taken to mass production</sub></td>
    <td align="center" width="25%"><h3>25×</h3><sub>fewer localization failures with visual SLAM</sub></td>
    <td align="center" width="25%"><h3>6 · 14</h3><sub>journal papers · US/KR patents</sub></td>
  </tr>
</table>

## 🛠️ Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ohora23/physicalai-sim2real-camera"><img src="assets/sim2real.jpg" alt="PhysicalAI Sim2Real Camera" width="100%"></a>
<h3><a href="https://github.com/ohora23/physicalai-sim2real-camera">PhysicalAI Sim2Real Camera</a></h3>
<p>Makes MuJoCo and Genesis cameras behave like the robot's real one: distortion, noise, motion blur, rolling shutter, depth artefacts, latency and drops, fitted from real captures. ~0.3 ms per frame on the GPU path.</p>
<p><sub>Python · Apache-2.0</sub> · <a href="https://ohora23.github.io/physicalai-sim2real-camera/">project page →</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ohora23/risk-aware-g1-walking"><img src="assets/risk-aware-walking.jpg" alt="Risk-Aware G1 Walking" width="100%"></a>
<h3><a href="https://github.com/ohora23/risk-aware-g1-walking">Risk-Aware G1 Walking</a></h3>
<p>A planning layer for a pretrained Unitree G1 walking policy in MuJoCo: 3D risk maps, MPPI with a spatio-temporal person cost (contacts <b>18/30 → 3/30</b>) and side-stepping through gaps narrower than the robot.</p>
<p><sub>Python · Apache-2.0</sub> · <a href="https://ohora23.github.io/risk-aware-g1-walking/">project page →</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ohora23/Axon_SDK_for_PhysicalAI"><img src="assets/axon.jpg" alt="axon" width="100%"></a>
<h3><a href="https://github.com/ohora23/Axon_SDK_for_PhysicalAI">axon</a></h3>
<p>Zero-copy data transport for Physical AI along the sensor → accelerator → real-time control path. <b>7–19×</b> lower cross-process GPU latency than ROS 2.</p>
<p><sub>C++ · Apache-2.0</sub> · <a href="https://ohora23.github.io/Axon_SDK_for_PhysicalAI/">project page →</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ohora23/edge-pointdit-regression-distillation"><img src="assets/edge-pointdit.jpg" alt="Edge-PointDiT" width="100%"></a>
<h3><a href="https://github.com/ohora23/edge-pointdit-regression-distillation">Edge-PointDiT</a></h3>
<p>Transparent-object depth on a 2-TOPS RK3588 NPU: PointDiT reproduction retargeted from diffusion to regression, fp16 bit-exact with PyTorch.</p>
<p><sub>Python · Apache-2.0</sub> · <a href="https://ohora23.github.io/edge-pointdit-regression-distillation/">project page →</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ohora23/memgarden"><img src="assets/memgarden.jpg" alt="MemGarden" width="100%"></a>
<h3><a href="https://github.com/ohora23/memgarden">MemGarden</a></h3>
<p>Long-term memory for AI coding agents: local-LLM fact extraction and hybrid recall in one Rust binary on one SQLite file.</p>
<p><sub>Rust · MIT</sub> · <a href="https://ohora23.github.io/memgarden/">project page →</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ohora23/local-llm-toolkit"><img src="assets/local-llm.jpg" alt="Local LLM Toolkit" width="100%"></a>
<h3><a href="https://github.com/ohora23/local-llm-toolkit">Local LLM Toolkit</a></h3>
<p>Several local LLMs on one 16 GB GPU: one CLI and a native GUI, serving profiles, benchmarks and coding-eval harnesses.</p>
<p><sub>Shell · Rust · MIT</sub> · <a href="https://ohora23.github.io/local-llm-toolkit/">project page →</a></p>
</td>
</tr>
</table>

Also: [**Leap Motion Linux Revival Kit**](https://github.com/ohora23/leap-motion-linux-revival) — the original Leap Motion Controller back on modern Linux after Ultraleap shut down ([page](https://ohora23.github.io/leap-motion-linux-revival/)).

## 🔭 Focus

<p>
  <img src="https://img.shields.io/badge/SLAM_&_Localization-0f172a?style=flat-square" alt="">
  <img src="https://img.shields.io/badge/Navigation-0f172a?style=flat-square" alt="">
  <img src="https://img.shields.io/badge/Sensor_Fusion_&_Calibration-0f172a?style=flat-square" alt="">
  <img src="https://img.shields.io/badge/Edge_AI_(ARM_+_NPU)-0f172a?style=flat-square" alt="">
  <img src="https://img.shields.io/badge/Sim--to--Real-0f172a?style=flat-square" alt="">
  <img src="https://img.shields.io/badge/AI--assisted_Engineering-0f172a?style=flat-square" alt="">
</p>
<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/ROS_1%2F2-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/Linux_%2F_PREEMPT__RT-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/MuJoCo-1f6feb?style=flat-square" alt="MuJoCo">
</p>

<sub>Company figures are relative or counts only. More on the <a href="https://ohora23.github.io">portfolio site</a>.</sub>
