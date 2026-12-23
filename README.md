<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Darshan%20Mistari&fontSize=48&fontColor=ffffff&desc=Computer%20Vision%20%7C%20Robotics%20%7C%20ML%20Systems&descSize=20&descAlignY=65" width="100%" alt="Darshan Mistari, computer vision, robotics and ML systems" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=620&lines=INT8+quantization+and+calibration;ONNX+Runtime+profiling+in+C%2B%2B+and+Python;Measure+first%2C+then+claim" alt="INT8 quantization, ONNX Runtime profiling, measure first" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/darshanxdevs"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://eye-of-god-1405.vercel.app"><img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:darshanmistari14@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

## About

Robotics engineering student in Pune, graduating in 2027. I work on making deep learning models run well on limited hardware, and I check the numbers before believing them.

**Open to:** ML inference, edge AI and computer vision internships.

## What I work on

| Area | Experience and tools |
| --- | --- |
| **Computer vision** | MobileNetV2, YOLOv8, OpenCV, perception pipelines |
| **Machine learning** | PyTorch, ONNX Runtime, INT8 quantization, calibration, evaluation |
| **Robotics** | ROS 2, SLAM, LiDAR-camera-IMU fusion, Gazebo, Isaac Sim |
| **DevOps** | Docker, GitHub Actions CI, CMake, pytest, GoogleTest |
| **Backend** | Python, C++, SQL, REST APIs (next: an inference API for ONNX models) |

## Featured projects

### [ORTrace Bench](https://github.com/darshan-stack/ORTrace-bench)
`C++20` `Python` `CMake` `ONNX Runtime`

- Benchmarking CLI with pinned-thread p50/p95/p99 latency and a variance-aware diff tool
- Per-node SQNR, cosine and MSE diagnostics across 63 MobileNetV2 nodes
- 30 GoogleTest tests with GitHub Actions CI

> **Finding:** on a Celeron N4020, INT8 was **15.6% slower** than FP32 (median of 5 pinned runs). The result depends on hardware.

### [Quantization Calibration Audit](https://github.com/darshan-stack/Quantization-Calibration-Audit)
`Python` `PyTorch` `ONNX` `ONNX Runtime`

- Compares FP32 and INT8 on identical samples (MinMax, Entropy, Percentile)
- Wilson intervals, McNemar tests and accuracy/latency regression gates
- Validation-only quantization search to prevent test-set leakage

## How I audit a model

```mermaid
flowchart LR
    A[FP32 model] --> B[Export to ONNX]
    B --> C[Calibrate and quantize]
    C --> D{Same samples}
    D --> E[Accuracy and statistics]
    D --> F[p50 / p95 / p99 latency]
    E --> G{Passes gates?}
    F --> G
    G -- Yes --> H[Ship]
    G -- No --> I[Inspect layers] --> C
```

## Toolbox

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**ML and inference**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Systems and tools**<br>
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)

## GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=darshan-stack&theme=transparent&hide_border=true" alt="GitHub contribution streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=darshan-stack&theme=github-compact&hide_border=true" width="100%" alt="GitHub activity graph" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" width="100%" alt="" />
</p>
