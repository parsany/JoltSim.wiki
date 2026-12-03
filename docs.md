# JoltSim

**CPU-first physics simulation for robotics, reinforcement learning, and CUDA PyTorch workflows.**

JoltSim is a lightweight, `pip install`-able simulation framework built on top of [Jolt Physics](https://github.com/jrouwe/JoltPhysics) (v5.7.0), combining a multi-threaded C++17 core with Python bindings powered by [nanobind](https://github.com/wjakob/nanobind).

It provides rigid- and soft-body physics, robotics kinematics/dynamics, vectorized parallel rollouts, offscreen camera + optical flow sensors, and a browser-based 3D inspector (**JoltSim Studio**).

---

## Features

- **CPU-First Multi-Threaded Physics:** Rigid-body simulation powered by Jolt Physics.
- **Vectorized Rollouts:** Step many isolated environments in parallel via `VecWorld` with the Python GIL released.
- **Zero-Copy Data Access:** 64-byte aligned contiguous NumPy views (`qpos`, `qvel`, `ctrl`, `body_pos`, `contacts`, `raycast_batch`) + optional CUDA tensor transfers via `to_torch`.
- **Robotics:** Articulations, `URDF` / `MJCF` / `SDF` importers, damped least-squares IK, Jacobians, mass matrices, and full RNEA inverse dynamics.
- **Soft-Body Simulation:** Deformable cloth and pneumatic soft bodies with per-vertex pinning and world-space vertex views.
- **Sensors & Camera:** Batched raycasting / LiDAR, contacts, joint FT sensors, IMU, world-space AABBs, and RGB / depth / segmentation / 2D optical flow cameras.
- **Reinforcement Learning:** Built-in `gymnasium.vector.VectorEnv` tasks (`PandaReach-v0`, `A1Walk-v0`, `ClutteredGrasp-v0`) and PyTorch CUDA integration.
- **Visualization:** Interactive Three.js **JoltSim Studio** (`joltsim studio` / `joltsim.viewer`) with debug lines and 3D force perturbation.

---

## Getting Started

New to JoltSim? Start here:

- [Installation & CLI](https://joltsim.pages.dev/getting_started/installation.html) — Install `joltsim` from PyPI (`[rl]`, `[ui]`, `[docs]`) or from source, and use `joltsim info` / `joltsim studio`.
- [Quickstart](https://joltsim.pages.dev/getting_started/quickstart.html) — Create your first `World` and parallel `VecWorld` simulation.
- [Examples](https://github.com/parsany/JoltSim/tree/main/examples) — Explore `verify_install.py`, `viewer_demo.py`, `train_ppo.py`, and `colab_quickstart.ipynb`.

---

## Documentation

| Section | Description |
| --- | --- |
| [Getting Started](https://joltsim.pages.dev/getting_started/installation.html) | PyPI/source installation, CLI (`info`, `studio`), and quickstart |
| [Worlds & Physics](https://joltsim.pages.dev/guides/worlds_and_physics.html) | `World`, `VecWorld`, `SolverConfig`, keyframes, mocap, contact overrides |
| [Robotics & Dynamics](https://joltsim.pages.dev/guides/articulations.html) | `URDF`/`MJCF`/`SDF` loaders, motors, constraints, IK, Jacobians, RNEA |
| [Soft Bodies](https://joltsim.pages.dev/guides/soft_bodies.html) | Deformable meshes, cloth, pressure, and vertex pinning |
| [Sensors & Camera](https://joltsim.pages.dev/guides/sensors_and_camera.html) | Contacts, `raycast_batch`, `get_aabb`, FT sensor, IMU, camera + optical flow |
| [Reinforcement Learning](https://joltsim.pages.dev/guides/rl_and_torch.html) | `JoltVectorEnv`, built-in Gym tasks, and `to_torch()` CUDA bridge |
| [JoltSim Studio](https://joltsim.pages.dev/guides/studio.html) | Browser 3D UI, `launch()`, `ViewerServer`, and `add_debug_line()` |
| [Python API Reference](https://joltsim.pages.dev/api/python.html) | Complete Python API (`World`, `VecWorld`, loaders, modules, `autodoc`) |
| [Descriptors & Enums](https://joltsim.pages.dev/api/descriptors_enums.html) | `BodyDesc`, `JointDesc`, `ShapeDesc`, `MotorConfig`, `CONTACT_DTYPE`, `RAY_HIT_DTYPE` |
| [Memory Model](https://joltsim.pages.dev/architecture/memory_model.html) | `AlignedBuffer`, NumPy view lifetimes/invalidation, and `pin_memory()` |
| [Threading & GIL](https://joltsim.pages.dev/architecture/threading.html) | `VecWorld` worker pool, per-worker `TempAllocator`, and GIL release |
| [C++17 Headers](https://joltsim.pages.dev/architecture/cpp_api.html) | Native C++17 interfaces in `include/joltsim/*.hpp` |
| [Benchmarks & Validation](https://joltsim.pages.dev/benchmarks.html) | MuJoCo 4.0.1 CPU & PyBullet benchmarks and 3-engine RNEA validation |
| [Changelog](https://joltsim.pages.dev/changelog.html) | Release notes (`v0.1.0`, `v0.2.0`) |

---

## Architecture

- **C++17 (`include/joltsim/`, `src/`):** Native physics, `AlignedBuffer`, IK/RNEA, sensors, and `VecWorld` thread pool.
- **Jolt Physics (v5.7.0):** Underlying rigid- and soft-body physics engine.
- **nanobind (`src/python/module.cpp`):** Zero-copy Python/C++ bindings + `.pyi` stubs.
- **Python (`python/joltsim/`):** Model importers, Gymnasium environments, camera/optical flow, PyTorch CUDA bridge, and JoltSim Studio.
- **CMake + Ninja + scikit-build-core:** Cross-platform build system (Linux, macOS, Windows).

---

## Project

- **GitHub:** https://github.com/parsany/JoltSim
- **PyPI:** https://pypi.org/project/joltsim/
- **Documentation:** https://joltsim.pages.dev
- **License:** [Apache-2.0](https://github.com/parsany/JoltSim/blob/main/LICENSE)