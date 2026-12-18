### Hi, I'm Bedriye Dilmen

I am a software developer learning and building open-source systems in **C++17, CUDA, and Python**, focusing on low-latency concurrency, 3D tracking, and optical sensor calibration.

#### About
- **Focus Areas:** Exploring deterministic C++17 design, lock-free inter-thread communication, 3D state estimation, and physics-based image processing.
- **Engineering Approach:** I prioritize reproducible benchmarks, automated testing (`pytest`, ThreadSanitizer), and clean, dependency-light implementations over black-box abstractions.
- **Coursework:** Completed Harvard CS50x (Introduction to Computer Science).

#### Tools & Languages
- **Languages:** `C++17`, `CUDA`, `C`, `Python`, `SQL`
- **Systems:** Lock-free ring buffers (`std::atomic`), cache-line alignment, C ABI wrappers, CMake, ThreadSanitizer (TSan)
- **Vision & Math:** LiDAR-camera projection, Kalman / Joseph-form filtering, SE(3) kinematics, 16-bit RAW processing, CIEDE2000 colorimetry, OpenCV

#### Open-Source Projects & Prototypes
- **[HoloCockpit-3D](https://github.com)** — Experimental C++17 hand-tracking and spatial interaction engine with a C ABI. Reduced local SPSC queue median latency from 1,750 ns to 125 ns by fixing cache-line false sharing, verified with ThreadSanitizer.
- **[AetherSafe-3D](https://github.com)** — Static-memory (zero-heap) C++17/CUDA tracking and collision-risk prototype using a fixed 23,568-byte buffer, SE(3) motion compensation, and Joseph-form covariance updates (~1.42 µs per object cycle on Apple Silicon).
- **[OptoCalib-Lab](https://github.com)** — Open-source Python/C++17 package ([PyPI v0.9.3](https://pypi.org)) for ArUco perspective alignment, 16-bit linear RAW processing, low-light Anscombe stabilization (+3.15 dB PSNR on synthetic benchmarks), and CIEDE2000 colorimetry.
- **[LuxFusion-3D](https://github.com)** — C++17 and CUDA prototype exploring real-time LiDAR-camera projection and 3D multi-object tracking.

#### Links
- **LinkedIn:** [linkedin.com/in/bedriye-dilmen-6a791a453](https://linkedin.com)
- **PyPI:** [pypi.org/project/optocalib-lab](https://pypi.org)
