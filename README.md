### Hi there, I'm Bedriye Dilmen 👋

**Systems & Computer Vision Engineer** specializing in deterministic C++17 engines, low-latency concurrency, LiDAR-camera sensor fusion, and optical calibration.

#### 🚀 About Me
- **Core Engineering Focus:** Zero-dependency C++17/CUDA systems, lock-free inter-thread messaging (SPSC), cache-line optimization, 3D multi-object tracking, and physics-based ISP/colorimetry.
- **Verification & Tooling:** Deterministic static-memory kernels (C ABI), ThreadSanitizer (TSan) concurrency verification, automated `pytest` suites, and reproducible quantitative benchmarks.
- **Credentials:** Harvard CS50x Certificate in Computer Science.

#### 🛠️ Tech Stack & Tools
- **Languages:** `C++17`, `CUDA`, `C`, `Python`, `SQL`
- **Systems & Concurrency:** Lock-Free Ring Buffers (`std::atomic`), Cache-Line Alignment (`alignas(128)`), Pure C ABI, CMake, ThreadSanitizer (TSan), GitHub Actions CI
- **Vision & Sensor Algorithms:** LiDAR-Camera Sensor Fusion, 3D Multi-Object Tracking (MOT), Kalman / Joseph-Form Filtering, SE(3) Kinematics, Inverse-ISP & CIEDE2000 Colorimetry, OpenCV

#### 📌 Featured Engineering Projects
- **[HoloCockpit-3D](https://github.com)** — Zero-dependency C++17 volumetric hand-tracking and spatial engine with a pure C ABI; resolved 128-byte Apple Silicon cache-line false sharing (**1750 ns → 125 ns** median latency) and verified across 1M+ messages with ThreadSanitizer.
- **[AetherSafe-3D](https://github.com)** — Static-memory (zero-heap) C++17 & CUDA 3D tracking and collision risk kernel (`23,568-byte` fixed buffer) featuring SE(3) ego-motion compensation, Joseph-form covariance filtering, and **~1.42 µs** cycle latency.
- **[OptoCalib-Lab](https://github.com)** — Physics-based optical sensor calibration, 16-bit linear RAW processing, photon-starved (`<1 mLux`) Anscombe recovery (**+3.15 dB PSNR**), and CIEDE2000 colorimetry library published on PyPI (`v0.9.3`).
- **[LuxFusion-3D](https://github.com)** — Zero-dependency C++17 & CUDA real-time LiDAR-Camera spatial projection and 3D Multi-Object Tracking (MOT) prototype.

#### 🤝 Connect with Me
- **LinkedIn:** [linkedin.com/in/bedriye-dilmen-6a791a453](https://linkedin.com)
- **PyPI:** [pypi.org/project/optocalib-lab](https://pypi.org)
