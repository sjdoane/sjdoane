# Sam Doane

I build tools for robot learning and the software around it. I'm a robotics researcher at USC's Dynamic Robotics and Control Laboratory, studying mechanical engineering and pursuing an M.S. in Artificial Intelligence and Machine Learning.

My work spans reinforcement learning, MuJoCo simulation, motion retargeting, and the tools needed to inspect experiments and evaluate what a policy actually learned.

[Portfolio](https://www.samueldoaneportfolio.com) · [LinkedIn](https://www.linkedin.com/in/samdoane/)

## Selected work

| Project | What to explore |
| --- | --- |
| [RL-Sculptor](https://github.com/sjdoane/RL-Sculptor) | A Python/FastAPI/React platform for generating and revising RL rewards from simulation rollouts, with research retrieval and checks on generated metrics. [Demo](https://www.loom.com/share/f13cda84b42b406ca48c8ceea2c36e17). |
| [CV Fruit Ninja](https://github.com/sjdoane/CVFruitNinja) | A webcam game that tracks both hands with MediaPipe. It checks the path between fingertip positions so a fast swipe can slice several pieces of fruit in one frame. |
| [PIT Backtest](https://github.com/sjdoane/pit-backtest) | A point-in-time equity research framework with leakage checks, explicit cost assumptions, and reproducible figures. |
| [Pendulum Drag Extraction](https://github.com/sjdoane/pendulum-drag-extraction) | A team experiment estimating drag from pendulum decay, with MATLAB analysis, apparatus details, figures, and the report. |

## Open source

Merged upstream contributions:

| Project | Change |
| --- | --- |
| [PyRoboPlan](https://github.com/sea-bass/pyroboplan) | I added [corner blending](https://github.com/sea-bass/pyroboplan/pull/133) to the Cartesian planner. In the [Panda example](https://github.com/sea-bass/pyroboplan/blob/1.4.0/examples/cartesian_blending.py), a 2 cm blend cuts the planned motion from 7.14 s to 4.39 s under the same speed and acceleration limits. [Version 1.4.0](https://github.com/sea-bass/pyroboplan/releases/tag/1.4.0) also includes my [fix for an IK solver that could overwrite its own target](https://github.com/sea-bass/pyroboplan/pull/129). |
| [LocoMuJoCo](https://github.com/robfiras/loco-mujoco) | Imitation-learning benchmark metrics [now measure the bodies and sites named in the configuration](https://github.com/robfiras/loco-mujoco/pull/104). The metrics code had applied that selection to the wrong axis. The fix shipped in [v1.2.1](https://github.com/robfiras/loco-mujoco/releases/tag/v1.2.1), and the maintainer recomputed the site-tracking errors on the documented benchmark. |
| [Minari](https://github.com/Farama-Foundation/Minari) (Farama Foundation) | Offline-RL dataset integrity, both shipped in [v0.6.0](https://github.com/Farama-Foundation/Minari/releases/tag/v0.6.0): combining datasets now [rejects incompatible observation and action spaces](https://github.com/Farama-Foundation/Minari/pull/373) instead of saving the wrong space metadata, and splitting [rejects negative sizes](https://github.com/Farama-Foundation/Minari/pull/374) that put one episode in two partitions. |
| [trimesh](https://github.com/mikedh/trimesh) | Plane slicing [reuses vertices that lie on the cutting plane](https://github.com/mikedh/trimesh/pull/2661), so capped slices of watertight meshes stay closed (released in 5.2.2). Camera copies [keep their clipping planes and intrinsics](https://github.com/mikedh/trimesh/pull/2643) (released in 5.2.1). |
| [pytransform3d](https://github.com/dfki-ric/pytransform3d) | URDF loading [now finds `package://` meshes](https://github.com/dfki-ric/pytransform3d/pull/425) when the package directory is given without a trailing separator. Before the fix, `/tmp/packages` and `package://robot/meshes/cone.stl` resolved to `/tmp/packagesrobot/meshes/cone.stl`. The fix shipped in [4.0.0](https://github.com/dfki-ric/pytransform3d/releases/tag/4.0.0). |
| [Viser](https://github.com/viser-project/viser) | [Fix and browser regression test](https://github.com/viser-project/viser/pull/791) for a skinned-mesh cleanup crash; the maintainer extended it into a broader ref-lifecycle fix before merging. |

I also reported a [state-mutation bug in pymoo's KKTPM indicator](https://github.com/the-dual-space/pymoo/issues/814), which the maintainer reproduced and fixed.

**Tools I work with:** Python, C++, TypeScript, PyTorch, MuJoCo/MJX, JAX, React, FastAPI, MATLAB, and CAD.

I'm interested in robot learning, simulation, and practical tools that make experiments easier to reproduce and understand.
