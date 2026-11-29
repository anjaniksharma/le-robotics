# Chapter 10 — A Virtual Copy of Your Desk 🧪

An interactive HTML lesson on **simulation and real-to-sim**: building a virtual SO-101,
on a virtual copy of your own desk, with a wrist camera and a front camera, to generate
training data for ACT.

## How to use it
Open **`index.html`** in any browser. Self-contained, no internet needed.
Scroll or use **↓ / ↑**; the dots on the right jump between sections.

## What it teaches
1. **Why simulate** — cheap, safe, controllable demos; the **reality gap** (a policy
   trained on real images won't work in sim as-is: record and train in the sim).
2. **★ Meet MuJoCo** — what a physics engine does, an MJCF snippet, the Menagerie
   `robotstudio_so101` model, `mjpython` on macOS. A **mini physics stepper** drops and
   flicks a cube with adjustable friction and time-step; large steps go unstable.
3. **What already exists** — survey table of SO-101 simulators (Juxi `so101-mujoco`,
   LeIsaac, video2sim-so101, aviadarn/so101-lerobot, gym-hil) with Mac compatibility.
4. **Generate vs rebuild** — generative images vs 3D reconstruction (Gaussian
   splatting); why two cameras (one moving) need a 3D-consistent world.
5. **★ Physics layer + visual layer** — toggle the layers and a "misaligned" mode to see
   why both layers must share one coordinate system (ArUco marker for scale).
6. **★ Building your desk's twin** — 5-step plan (AI scene extraction → MJCF → camera
   fitting → look → replay check). A **camera-fitting** demo: nudge a virtual camera
   until the virtual arm overlays the real arm at the same joint angles.
7. **★ Multiplying demos** — MimicGen-style reuse of demos in new layouts + domain
   randomization (`randomize.yaml`). A **demo multiplier** samples worlds and keeps
   only successful runs.
8. **Research & Mac notes** — SplatSim, GSWorld, RoboGSim, Real2Render2Real, DreamGen;
   what runs on a Mac.
9. **Recap, quiz, homework.**

## Accuracy notes
- Simulator survey and research numbers as found in November 2026: SplatSim ≈86% real
  success from sim-only training (vs 97.5% trained on real data; arXiv 2409.10161);
  Real2Render2Real: one demo ≈ 150 teleop demos (arXiv 2505.09601); DreamGen tested on
  SO-100; LeIsaac requires an NVIDIA GPU (see `lerobot/docs/source/envhub_leisaac.mdx`).
- MuJoCo: created by Emo Todorov (University of Washington), acquired by DeepMind in 2021,
  open-sourced in 2022. The default MuJoCo time-step is 2 ms.
- All four widgets are **simplified illustrations**, not MuJoCo: the physics stepper uses
  semi-implicit Euler with a spring contact (stable at 2–20 ms, unstable at 40 ms); the
  camera fit is a pinhole projection of a simplified SO-101 arm; the demo multiplier's
  success rule is a made-up heuristic.
