<h1><span>JoltSim</span></h1><p><strong><span>High-performance physics simulation for robotics, reinforcement learning, and GPU-accelerated workflows.</span></strong></p><p><span>JoltSim is a Python-friendly simulation framework built on top of </span><a href="https://github.com/jrouwe/JoltPhysics"><span>Jolt Physics</span></a><span>, combining a high-performance C++17 core with Python bindings powered by nanobind.</span></p><p><span>It provides physics simulation, robotics functionality, vectorized environments, and tools for building and evaluating simulation-based applications.</span></p><div><hr></div><h2><span>Features</span></h2><ul><li><p><strong><span>High-performance physics:</span></strong><span> Rigid-body simulation powered by Jolt Physics.</span></p></li><li><p><strong><span>Python API:</span></strong><span> A convenient Python interface backed by native C++ implementations.</span></p></li><li><p><strong><span>Vectorized simulation:</span></strong><span> Run multiple independent simulation environments through </span><code><span>VecWorld</span></code><span>.</span></p></li><li><p><strong><span>Robotics:</span></strong><span> Articulations, URDF/MJCF loading, inverse kinematics, and dynamics utilities.</span></p></li><li><p><strong><span>Soft-body simulation:</span></strong><span> Support for deformable-body simulation.</span></p></li><li><p><strong><span>Sensors:</span></strong><span> Raycasting, contact information, cameras, IMU, and other simulation sensors.</span></p></li><li><p><strong><span>Reinforcement learning:</span></strong><span> Integration with Gymnasium and PyTorch workflows.</span></p></li><li><p><strong><span>Visualization:</span></strong><span> JoltSim Studio for inspecting and debugging simulations.</span></p></li><li><p><strong><span>Zero-copy data access:</span></strong><span> Efficient data exchange between native simulation buffers and Python/NumPy.</span></p></li></ul><h2><span>Getting Started</span></h2><p><span>New to JoltSim? Start here:</span></p><ol start="1"><li><p><strong><span>Installation</span></strong><span> – Install JoltSim and its optional dependencies.</span></p></li><li><p><strong><span>Quickstart</span></strong><span> – Create your first physics world and simulate objects.</span></p></li><li><p><strong><span>Examples</span></strong><span> – Explore robotics, vectorized simulation, and reinforcement learning.</span></p></li></ol><h2><span>Documentation</span></h2><p><span>Explore the different parts of JoltSim:</span></p>
Section | Description
-- | --
Getting Started | Installation and initial setup
Physics & Worlds | Rigid-body physics and simulation worlds
Robotics | Articulations, joints, motors, and inverse kinematics
Soft Bodies | Deformable-body simulation
Sensors | Cameras, raycasts, contacts, and IMU
Vectorized Simulation | Parallel simulation with VecWorld
Reinforcement Learning | Gymnasium and PyTorch integration
JoltSim Studio | Visualization and debugging
Python API | Python classes, functions, and descriptors
C++ API | Native C++ interfaces and implementation

<h2><span>Architecture</span></h2><p><span>JoltSim uses a hybrid architecture:</span></p><ul><li><p><strong><span>C++17:</span></strong><span> Native physics and simulation implementation.</span></p></li><li><p><strong><span>Jolt Physics:</span></strong><span> Underlying physics engine.</span></p></li><li><p><strong><span>nanobind:</span></strong><span> Python/C++ interoperability.</span></p></li><li><p><strong><span>Python:</span></strong><span> High-level simulation and robotics interface.</span></p></li><li><p><strong><span>CMake:</span></strong><span> Native build system.</span></p></li></ul><p><span>Performance-sensitive operations are implemented in native code, while Python provides an accessible interface for simulation workflows.</span></p><h2><span>Project</span></h2><ul><li><p><span>GitHub: </span><a href="https://github.com/parsany/JoltSim"><span>https://github.com/parsany/JoltSim</span></a></p></li><li><p><span>Documentation: </span><a href="https://joltsim.pages.dev"><span>https://joltsim.pages.dev</span></a></p></li><li><p><span>License: See the repository for licensing information.</span></p></li></ul><div><hr></div><p><strong><span>JoltSim — Physics simulation built for robotics and intelligent systems.</span></strong></p># JoltSim

**High-performance physics simulation for robotics, reinforcement learning, and GPU-accelerated workflows.**

JoltSim is a Python-friendly simulation framework built on top of [[Jolt Physics](https://github.com/jrouwe/JoltPhysics)](https://github.com/jrouwe/JoltPhysics), combining a high-performance C++17 core with Python bindings powered by nanobind.

It provides physics simulation, robotics functionality, vectorized environments, and tools for building and evaluating simulation-based applications.

---

## Features

- **High-performance physics:** Rigid-body simulation powered by Jolt Physics.
- **Python API:** A convenient Python interface backed by native C++ implementations.
- **Vectorized simulation:** Run multiple independent simulation environments through `VecWorld`.
- **Robotics:** Articulations, URDF/MJCF loading, inverse kinematics, and dynamics utilities.
- **Soft-body simulation:** Support for deformable-body simulation.
- **Sensors:** Raycasting, contact information, cameras, IMU, and other simulation sensors.
- **Reinforcement learning:** Integration with Gymnasium and PyTorch workflows.
- **Visualization:** JoltSim Studio for inspecting and debugging simulations.
- **Zero-copy data access:** Efficient data exchange between native simulation buffers and Python/NumPy.

## Getting Started

New to JoltSim? Start here:

1. **Installation** – Install JoltSim and its optional dependencies.
2. **Quickstart** – Create your first physics world and simulate objects.
3. **Examples** – Explore robotics, vectorized simulation, and reinforcement learning.

## Documentation

Explore the different parts of JoltSim:

| Section | Description |
|---|---|
| Getting Started | Installation and initial setup |
| Physics & Worlds | Rigid-body physics and simulation worlds |
| Robotics | Articulations, joints, motors, and inverse kinematics |
| Soft Bodies | Deformable-body simulation |
| Sensors | Cameras, raycasts, contacts, and IMU |
| Vectorized Simulation | Parallel simulation with `VecWorld` |
| Reinforcement Learning | Gymnasium and PyTorch integration |
| JoltSim Studio | Visualization and debugging |
| Python API | Python classes, functions, and descriptors |
| C++ API | Native C++ interfaces and implementation |

## Architecture

JoltSim uses a hybrid architecture:

- **C++17:** Native physics and simulation implementation.
- **Jolt Physics:** Underlying physics engine.
- **nanobind:** Python/C++ interoperability.
- **Python:** High-level simulation and robotics interface.
- **CMake:** Native build system.

Performance-sensitive operations are implemented in native code, while Python provides an accessible interface for simulation workflows.

## Project

- GitHub: https://github.com/parsany/JoltSim
- Documentation: https://joltsim.pages.dev/
- License: See the repository for licensing information.

---

**JoltSim — Physics simulation built for robotics and intelligent systems.**