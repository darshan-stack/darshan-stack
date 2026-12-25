<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="Darshan Mistari — Robotics, Edge AI and developer tooling" />
</p>

<p align="center">
  <strong>INT8 quantization and calibration · ONNX Runtime profiling · Measure first, then claim</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/darshanxdevs/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://portfolio-v3-ecru-seven.vercel.app"><img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:darshanmistari14@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

## About

Robotics engineering student in Pune, graduating in 2027. I work on making deep learning models run well on limited hardware, and I check the numbers before believing them.

<p align="center">
  <img src="./assets/engineering-focus.svg" width="100%" alt="Engineering focus: ROS 2 observability and edge AI model validation" />
</p>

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

<p align="center">
  <img src="./assets/qca-pipeline.svg" width="100%" alt="QCA pipeline: model intake, dataset audit, calibration, static quantization, paired evaluation, quality gates and reports" />
</p>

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

GitHub's native contribution calendar is the most reliable source for my activity history. View my [contribution graph](https://github.com/darshan-stack?tab=overview), [public repositories](https://github.com/darshan-stack?tab=repositories), and [recent commits](https://github.com/darshan-stack?tab=overview).

<p align="center">
  <sub>Build carefully. Measure honestly. Improve continuously.</sub>
</p>
