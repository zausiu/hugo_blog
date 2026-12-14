---
title: MuJoCo 物理仿真实践指南
author: kamus
date: 2026-12-14T11:00:00+08:00
categories:
  - Tech Articles
tags:
  - MuJoCo
  - 物理仿真
  - 机器人
  - 强化学习
summary: 从最小可运行仿真、MJCF 建模、接触物理，到 Python 控制与强化学习，共 18 章的一本 MuJoCo 实用指南（原书为英文 A Practical Guide to Physics-Based Simulation）。
---

## About This Edition

This book is a self-contained, practical introduction to MuJoCo, the physics engine that has become the workhorse of modern robotics research. It was written to be read on an e-ink reader: the page is six by nine inches, the type is a generous serif, code blocks wrap instead of running off the page, and nothing depends on colour. Long code listings are deliberately short so they never straddle a screen boundary.

The structure moves from the outside in. You will first get a working simulation, then learn the model format that describes a robot, then look underneath at how MuJoCo actually resolves contact, and finally put everything together in a complete example and a reinforcement-learning loop. If you only want to run something, read Chapters 1–4 and 13. If you want to understand why the simulation behaves the way it does, read Part III.

The theoretical chapters (Part III) are inspired by a technical essay, “A Journey to MuJoCo Simulations”, which develops MuJoCo’s contact model from Lagrangian mechanics, Gauss’s principle of least constraint, and conic optimisation. That framing — contact as a convex optimisation problem, softened so that it is always well posed — is the single most useful idea for interpreting the odd things simulators do. References to the underlying texts are collected in Appendix D.

> **A note on versions**
>
> The code targets MuJoCo 3.x with the Python bindings installed from PyPI (pip install mujoco). Element names and defaults are stable across 3.x, but the default constraint solver and the rendering back-end differ from older 2.x releases. If a snippet does not run, check the version first: mujoco.__version__.

All SI units are used throughout. Lengths are metres, masses kilograms, angles radians inside the simulation (the model compiler accepts degrees in XML), forces newtons, torques newton-metres, and time seconds. This is not a stylistic choice; MuJoCo’s numerical behaviour is only interpretable when you know what a “1.0” means.

## How to read this book

Three reading paths cover most needs. Choose the one that matches why you picked up the book.

- If you want to run something today: read Chapters 1–4, then jump to Chapter 13. You will have a working model and a simulation loop within an hour.
- If you are building a robot: read Part II in order, then keep Appendix A beside you as a lookup table while writing MJCF.
- If you are tuning contact or training policies: read Part III before Part IV. The behaviour of contacts is the single largest source of surprises in reinforcement learning.

## Part I · Getting Started

### 1 · What MuJoCo Is

MuJoCo stands for Multi-Joint dynamics with Contact. It is a rigid-body physics engine with a very specific design philosophy: it is built for model-based control and reinforcement learning, so it prioritises speed, differentiability-friendly smoothness, and numerical robustness over strict adherence to the mathematics of rigid, perfectly hard contact.

It began as a commercial product from Emo Todorov’s lab, was acquired by DeepMind in 2021, and was released as free software under the Apache 2.0 licence in 2022. That release is why the ecosystem exploded: the same engine now powers everything from legged-robot locomotion papers to dexterous manipulation benchmarks such as MetaWorld and the DeepMind Control Suite.

#### 1.1 · The one idea that explains everything

Classical rigid-body simulators treat contact as an infinitely stiff constraint: bodies either overlap (forbidden) or they do not, and a contact force appears only when they touch. Making that assumption consistent with Coulomb friction turns out to be surprisingly hard. There are configurations with no unique solution, and even the famous Painlevé paradox, where a plausible friction model predicts a physically absurd acceleration.

MuJoCo takes the opposite route. It allows a small, controlled amount of penetration and treats contact as a soft constraint whose stiffness you can tune. Mathematically, this turns an intractable complementarity problem into a smooth, convex optimisation problem that always has a solution. The price is that contact is a little “spongy”, and that surfaces can creep under sustained sideways load. The benefit is a simulator that almost never blows up and whose gradients are well behaved — exactly what a learning algorithm wants.

> **Why this matters in practice**
>
> Once you internalise “contact is a spring-damper with an optimisation-based force law”, most puzzling simulator behaviour stops being mysterious. Objects sink slightly into the floor? That is penetration. A grasped block slowly slips? That is the frictional drift described in Chapter 11. Boxes jitter? That is a stiffness/damping mismatch, not a bug.

#### 1.2 · What MuJoCo is good at, and what it is not

| Good at | Less suited to |
| --- | --- |
| Contact-rich manipulation, locomotion, RL | High-fidelity rigid impact with sharp impulses |
| Fast forward simulation, thousands of steps | Very soft or highly deformable bodies |
| Analytic derivatives for control | Large-scale fluid or granular media |
| Clean, single-file model format (MJCF) | Scenes with thousands of dynamic objects |
| Deterministic, reproducible runs | Photoreal rendering (it is a physics tool) |

### 2 · Installing and Running Your First Simulation

MuJoCo ships as a Python package with a bundled native library, so installation is a single command. A virtual environment keeps things tidy.

```shell
python -m venv .venv
source .venv/bin/activate
pip install mujoco
```

Verify the install and look at the bundled example models:

```python
import mujoco
print(mujoco.__version__)
print(mujoco.MjModel.from_xml_string("<mujoco/>").nq)
```

The version number and a trivial model confirm that the native library loaded correctly. The minimal program below builds a falling box, steps it one thousand times, and prints the simulator time.

```python
import mujoco

model = mujoco.MjModel.from_xml_string("""
<mujoco>
  <worldbody>
     <light pos="0 0 3"/>
     <geom type="plane" size="5 5 0.1"/>
     <body pos="0 0 0.5">
       <joint type="free"/>
       <geom type="box" size="0.1 0.1 0.1" mass="1"/>
     </body>
  </worldbody>
</mujoco>
""")

data = mujoco.MjData(model)
for _ in range(1000):
    mujoco.mj_step(model, data)

print(data.time)              # 2.0 with the default 2 ms step
print(data.qpos[:3])          # the box has fallen onto the plane
```

That is the entire core loop. Everything else in this book elaborates on the three objects involved: the model, which is constant and describes the robot; the data, which is mutable and holds the state; and the step function that advances one time step.

#### 2.1 · Seeing something move

Numbers are unsatisfying, so open the interactive viewer. The passive viewer is the modern API: it runs the physics in your loop and renders from a separate thread.

```python
import mujoco, mujoco.viewer, time

model = mujoco.MjModel.from_xml_string(XML)
data = mujoco.MjData(model)

with mujoco.viewer.launch_passive(model, data) as viewer:
    while viewer.is_running():
        mujoco.mj_step(model, data)
        viewer.sync()
        time.sleep(model.opt.timestep)
```

> **Headless machines**
>
> On a server with no display, the viewer cannot open a window. Set the environment variable MUJOCO_GL=egl (or osmesa) before importing mujoco, and render offscreen with mujoco.Renderer instead. Chapter 14 covers this in detail.

On the command line, MuJoCo also ships a tiny utility that opens any MJCF file directly: python -m mujoco.viewer --mjcf=scene.xml. It reads the file from disk, so it is the fastest way to eyeball a model you are editing.

### 3 · The State Vector and the Step Loop

MuJoCo separates what changes from what does not. The MjModel is immutable after compilation: it holds sizes, masses, inertias, joint axes, actuator gains, and so on. The MjData holds the live state and all the scratch space the solver needs. You can simulate many independent copies of one model by creating several MjData objects — a trick that vectorised RL environments rely on.

#### 3.1 · qpos, qvel, ctrl

Three arrays dominate your everyday work. The generalised position qpos has length model.nq; the generalised velocity qvel has length model.nv; and the control vector ctrl has length model.nu.

| Array | Length | Meaning |
| --- | --- | --- |
| `qpos` | `nq` | Joint positions; a free body contributes 7 numbers (3 position + 4 quaternion) |
| `qvel` | `nv` | Joint velocities; a free body contributes 6 (3 linear + 3 angular) |
| `ctrl` | `nu` | Actuator commands, interpreted according to each actuator's type |
| `qacc` | `nv` | Joint accelerations computed by the solver |

The fact that nq and nv differ is the first trap for newcomers. A free joint stores its orientation as a unit quaternion of four numbers, so it adds seven to nq but six to nv. Never assume nq equals nv.

#### 3.2 · What mj_step actually does

A single call to mj_step performs a great deal of work. In order: it computes forward kinematics, runs collision detection, assembles the constraint Jacobian and the mass matrix, solves for constraint forces and accelerations, and finally integrates the state forward by one timestep. The companion function mj_forward performs everything except the final integration. Use mj_forward when you have teleported the robot with mj_resetData or by writing qpos directly and you need the derived quantities — contact forces, sensor readings, Jacobians — to be consistent before you read them.

> **Rule of thumb**
>
> After you write qpos or qvel yourself, call mj_forward before reading any derived quantity. After that, mj_step keeps everything consistent automatically.

#### 3.3 · Choosing a timestep

The default timestep is 0.002 seconds, i.e. 2 milliseconds, giving 500 steps per simulated second. Smaller steps are more accurate and more stable, at proportional CPU cost. A useful heuristic is to halve the timestep whenever you see energy growing without input, or contacts vibrating at rest. Many RL setups also add “frame skip”: several physics steps per control decision, so the agent acts at 50 Hz while the physics runs at 500 Hz.

```xml
<option timestep="0.002" integrator="implicitfast" gravity="0 0 -9.81"/>
```

### 4 · Modeling with MJCF

MuJoCo’s native format is MJCF, an XML dialect. It is more expressive than URDF and far more compact than hand-written code. A model is a tree of bodies, each carrying joints and geoms, plus optional assets, actuators, sensors, and constraints.

#### 4.1 · The skeleton of every file

```xml
<mujoco model="my-robot">
  <compiler angle="degree"/>
  <option timestep="0.002"/>

  <asset> ... </asset>
  <worldbody>
    <geom type="plane" size="5 5 0.1"/>
    <body name="torso" pos="0 0 1">
      <joint name="root" type="free"/>
      <geom type="box" size="0.1 0.1 0.2"/>
    </body>
  </worldbody>

  <actuator> ... </actuator>
  <sensor> ... </sensor>
</mujoco>
```

The compiler element is where you tell MuJoCo what units your angles are in. The default is degrees for the XML attributes such as euler and axisangle, but the simulation always stores radians in qpos. Mixing the two is the second classic beginner bug.

#### 4.2 · A minimal but complete robot

The following model is a single pendulum with a motor. It is short enough to read in one screen, yet it contains every ingredient: a body, a hinge joint, a geom, an actuator, and a sensor.

```xml
<mujoco>
  <option gravity="0 0 -9.81"/>
  <worldbody>
    <light pos="0 0 3" dir="0 0 -1"/>
    <body name="arm" pos="0 0 1">
      <joint name="hinge" type="hinge" axis="0 1 0"/>
      <geom type="capsule" fromto="0 0 0 0 0 -0.5" size="0.03"/>
      <geom name="tip" type="sphere" pos="0 0 -0.5" size="0.04" mass="0.3"/>
    </body>
  </worldbody>
  <actuator>
    <motor joint="hinge" gear="1" ctrlrange="-5 5"/>
  </actuator>
  <sensor>
    <jointpos joint="hinge"/>
  </sensor>
</mujoco>
```

Load it, command a torque, and watch the arm swing. Because there is no damping and no controller, the pendulum will oscillate forever — a useful sanity check that your integration is not leaking energy.

#### 4.3 · Compiling and inspecting

When a model fails to load, the exception is usually precise: it names the element and the problem. Beyond that, three small habits save hours. Print the sizes to confirm your mental model; print the names to catch typos; and dump the model to text when you cannot remember an attribute.

```python
print(model.nq, model.nv, model.nu, model.nbody, model.ngeom)
print(mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_JOINT, 0))
print(model.opt.timestep, model.opt.integrator)
```

## Part II · Building Models

### 5 · Bodies, Joints, and Geoms

A MuJoCo model is a kinematic tree. The worldbody is the root; every body has exactly one parent and is positioned relative to it. Joints attach a body to its parent and define the degrees of freedom. Geoms are the collision and visual shapes attached to bodies. Inertia can be given explicitly with an inertial element or, far more commonly, inferred by the compiler from the geoms’ shapes and densities.

#### 5.1 · The four joint types

| Type | DOF (nv) | Description |
| --- | --- | --- |
| `hinge` | 1 | Rotation about a single axis; the workhorse of robot arms |
| `slide` | 1 | Translation along an axis; prismatic joints and pistons |
| `ball` | 3 | Rotation with three degrees of freedom, stored as a quaternion |
| `free` | 6 | Unconstrained rigid body in space; used for the floating base of a robot |

A body with no joint is welded to its parent: it moves rigidly with it. This is how you build a multi-link arm — one body per link, one hinge per joint, each positioned relative to its parent.

#### 5.2 · Geoms and collision filtering

Geoms do double duty: they are drawn and they collide. Their type determines both. Primitives (plane, sphere, capsule, cylinder, box, ellipsoid) are cheap and analytically exact; meshes are exact only up to their tessellation and are best reserved for visual fidelity or complex shapes.

Collision is controlled by two integer bitmasks, contype and conaffinity. Two geoms are tested only if the contype of one overlaps the conaffinity of the other. This is how you stop the fingers of a gripper from colliding with the palm, or a wheel from colliding with the chassis it is bolted to.

> **The classic self-collision fix**
>
> If your robot explodes at t = 0, neighbouring geoms are often interpenetrating by design. Either give them non-overlapping contype/conaffinity masks, or use an pair to switch off a specific pair explicitly.

#### 5.3 · Inertia, mass, and the compiler

Left alone, the compiler computes each body’s mass and inertia by summing its geoms, using a default density. That is convenient but can produce surprising inertias if a visual geom is much larger than the physical one. For serious models, set mass and inertia explicitly, or add an inertial element, and check the total mass of the robot against the real hardware.

```xml
<inertial pos="0 0 0.1" mass="2.0" diaginertia="0.02 0.02 0.005"/>
<geom type="capsule" fromto="0 0 0 0 0 0.4" size="0.03" mass="0" density="0"/>
```

### 6 · Actuators and Control Inputs

Actuators map entries of ctrl to forces or torques on the joints. MuJoCo offers a spectrum from raw torque to built-in servos. Choosing the right one is mostly about how much of your controller you want to write yourself.

| Actuator | What `ctrl` means | Typical use |
| --- | --- | --- |
| `motor` | Direct force/torque (times gear) | When you implement your own controller |
| `position` | Target position; internal gain `kp` | Quick stable joints, simple demos |
| `velocity` | Target velocity | Wheels and spooling mechanisms |
| `general` | Custom gain/bias polynomials | Research controllers, muscles |
| `damper` | Pure viscous damping | Passive compliance, stabilisation |

#### 6.1 · A worked position servo

```xml
<actuator>
  <position joint="shoulder" kp="80" ctrlrange="-1.57 1.57" forcerange="-40 40"/>
  <position joint="elbow" kp="40" ctrlrange="0 2.09" forcerange="-20 20"/>
</actuator>
```

With a position actuator, writing ctrl[0] = 0.8 commands the shoulder to hold 0.8 radians. The internal gain kp produces a restoring force proportional to the error. Add joint damping (the damping attribute on the joint) to tame oscillation; a position servo with little damping is an under-damped spring.

#### 6.2 · Writing your own PD controller

For research, many people prefer a plain motor actuator and a PD law in Python, because it gives exact control over gains and lets you log the torque. The pattern is to compute the commanded torque from the position error and velocity, clip it to the actuator’s range, and write it to ctrl.

```python
kp, kd = 120.0, 8.0
target = 0.5
err = target - data.qpos[0]
torque = kp * err - kd * data.qvel[0]
data.ctrl[0] = max(-40.0, min(40.0, torque))
```

Notice that this reads qpos and qvel before stepping, and writes ctrl for the next step. That ordering — sense, compute, actuate, step — is the skeleton of every controller in this book.

### 7 · Sensors and Observations

Sensors turn simulator state into numbers you would actually measure on hardware. This matters because a policy trained on perfect qpos and qvel will not transfer to a real robot that only has encoders, an IMU, and a camera. Declaring sensors in the model and reading them from data.sensordata is the clean way to keep the interface honest.

#### 7.1 · Declaring and reading sensors

```xml
<sensor>
  <jointpos joint="shoulder"/>
  <jointvel joint="shoulder"/>
  <framepos objtype="site" objname="ee"/>
  <touch site="fingertip"/>
  <gyro site="imu"/>
  <accelerometer site="imu"/>
  <rangefinder site="lidar"/>
</sensor>
```

```python
n = model.nsensor
vals = data.sensordata         # flat array, length model.nsensordata
adr = model.sensor_adr[0]      # offset of the first sensor
print(vals[adr:adr + 3])       # e.g. the framepos xyz
```

Every sensor contributes a fixed number of scalars at a known address. For a tidy interface, build a dict once at startup by walking the sensor names and their addresses, rather than hard-coding offsets that shift whenever you add a sensor.

### 8 · Reuse: Defaults and Includes

Real models have dozens of similar geoms and joints. Repeating attributes for each one is error-prone and makes global changes painful. MJCF’s default classes solve this: you define a class once, then attach it to any element, and individual attributes override the class where needed.

```xml
<default>
  <default class="link">
    <geom type="capsule" size="0.03" rgba="0.6 0.6 0.7 1"/>
    <joint damping="0.1" armature="0.01"/>
  </default>
</default>

<body name="upper" childclass="link">
  <joint name="shoulder" type="hinge" axis="0 1 0"/>
</body>
```

Splitting a project across files keeps each one readable. The include directive splices another file in place, which lets you share a common world, a common set of materials, or a sub-robot between scenes.

```xml
<include file="common/world.xml"/>
<include file="robots/arm.xml"/>
```

> **Keep the tree shallow**
>
> Deeply nested bodies are legal but slow the compiler and make poses hard to reason about. Prefer flat chains with explicit positions over deep nests of empty bodies.

## Part III · Simulation and Contact Physics

### 9 · The Simulation Pipeline

Understanding the order of operations is what separates a user from a debugger. Each step of MuJoCo moves through a fixed pipeline, and each stage can misbehave in its own characteristic way.

1. Forward kinematics: place every body in world space from qpos.
2. Collision detection: find pairs of geoms within the contact margin.
3. Constraint assembly: build the Jacobian of each contact and the mass matrix M(q).
4. Solver: find accelerations and constraint forces that satisfy the soft-contact optimum.
5. Integration: advance qpos and qvel using the chosen integrator.

Two integrators deserve a word. Euler is the historical default: simple, cheap, and fine for small timesteps. implicitfast is the modern recommendation for contact-rich models with stiff actuators, because it treats the damping implicitly and stays stable at larger timesteps. RK4 is more accurate for smooth, contact-light trajectories but does not help with stiff contacts.

```xml
<option integrator="implicitfast" timestep="0.004"/>
```

Speed and stability trade off against fidelity. A quadruped trained at 4 ms may behave differently at 2 ms; always fix the timestep before comparing two runs.

### 10 · Contact as Optimisation

This chapter and the next are the conceptual heart of the book. They explain, at the level of ideas rather than proofs, why MuJoCo’s contact behaves as it does. The argument follows the essay that inspired this guide.

#### 10.1 · Why hard contact is hard

Write the dynamics of a rigid chain with generalised coordinates q, velocity v, and acceleration a. The equation of motion is M(q) a + c(q, v) = S<sup>T</sup> τ + J<sup>T</sup> f, where M is the mass matrix, c collects Coriolis, centrifugal, and gravitational terms, τ is actuation, and f is the vector of contact forces. The Jacobian J maps contact-space forces back to joint space through the transpose, a statement of D’Alembert’s principle.

The difficulty is that f is not an input; it is a reaction. For hard contacts you additionally require that bodies do not interpenetrate and that forces are compressive only. That yields a complementarity condition: the normal acceleration and the normal force cannot both be positive. The resulting linear complementarity problem (LCP) has no general solution, and its feasible set is not even convex. Add Coulomb friction and you inherit classic pathologies, including the Painlevé paradox, where a simple friction model predicts an impossible acceleration.

#### 10.2 · Gauss’s principle of least constraint

Gauss offers a different lens. Among all accelerations, nature realises the one that is closest to the unconstrained (free) acceleration, measured in the inertia-weighted norm. Formally, minimise ½ (a − a<sub>free</sub>)<sup>T</sup> M (a − a<sub>free</sub>) subject to the constraints. The constraint forces appear as Lagrange multipliers, and the whole thing becomes an optimisation problem.

That reframing is powerful because optimisation problems have extensions. Replace the simple half-space constraints with a cone, and friction becomes a second-order cone constraint ‖f<sub>t</sub>‖ ≤ μ f<sub>n</sub>. The problem stays convex, and its dual variables are exactly the contact forces. MuJoCo is, in essence, a highly tuned solver of such a problem.

### 11 · How MuJoCo Relaxes Contact

MuJoCo modifies the least-constraint problem in two ways that together remove the pathologies of hard contact while keeping the physics believable.

#### 11.1 · Softening with impedance

First, MuJoCo does not insist on exact complementarity. It introduces a relaxation variable and a penalty that trades strict constraint satisfaction against the size of that relaxation. An impedance parameter controls where on the spectrum between “perfectly hard” and “perfectly soft” the contact sits. At one extreme the constraint is effectively rigid; at the other it is barely enforced.

The practical face of this parameter in the XML is the pair solref and solimp. solref sets the reference acceleration — a time constant and a damping ratio, or, if negative, an explicit stiffness and damping. solimp shapes the impedance curve between its minimum and maximum values.

```xml
<geom type="box" size="0.1 0.1 0.1" solref="0.02 1" solimp="0.9 0.95 0.001 0.5 2"/>
```

#### 11.2 · Reference acceleration as a spring-damper

The relaxed problem has an illuminating physical reading. The solved contact force behaves as if a virtual spring-damper pair were attached to each contact. In the normal direction the pair is a spring plus a damper, so penetration produces a restoring force. In the tangential (frictional) directions there is only a damper, proportional to sliding speed. This asymmetry is the origin of both the model’s robustness and its most annoying artefact, which we meet next.

#### 11.3 · Frictional drift

Because tangential resistance is a damper rather than a spring, a constant sideways force can always be balanced only by some sliding speed. In other words, a grasped object creeps, no matter how large the friction coefficient or the normal force. The drift is slower with greater impedance, but it never enters. This is why pick-and-place tasks in MuJoCo are harder than they look, and why the engine ships a post-processing “noslip” solver that adds a corrective pass to remove residual tangential velocity.

```xml
<option noslip_iterations="5" noslip_tolerance="1e-6"/>
```

> **When to trust the noslip solver**
>
> It is a correction, not a physical model. Use it for grasping demonstrations where drift would be distracting, but do not rely on it to make an ill-tuned contact model behave.

#### 11.4 · Force before touching

A subtler consequence: because the normal direction already carries a damper, a fast-approaching body can experience a repulsive force slightly before it penetrates, when its velocity term outweighs the spring term. Zero-crossing detection of the surface is therefore unnecessary, which avoids switch-like discontinuities — but it means “contact force” and “touching” are not exactly the same event.

### 12 · Solver Settings and Contact Tuning

This chapter is a practical checklist. When a simulation looks wrong, the fault is usually in one of four places: stiffness, friction geometry, timestep, or the solver budget.

#### 12.1 · Friction geometry: condim and cone

condim decides how many force components a contact carries. cone decides how friction is approximated. Together they are the single biggest lever on contact realism and cost.

| Setting | Meaning | Use |
| --- | --- | --- |
| `condim = 1` | Normal only, no friction | Idealised pushers, cheap contacts |
| `condim = 3` | Normal + two sliding frictions | Default; most robots |
| `condim = 4` | Adds torsional friction | Objects that resist spinning in place |
| `condim = 6` | Adds rolling friction | Balls, wheels that should roll to rest |
| `cone = pyramidal` | Approximates the cone by a pyramid | Faster, default |
| `cone = elliptic` | True second-order cone | More isotropic friction |

The essay makes the subtle point that the two cone models differ not only in shape but in the stiffness they induce. A pyramidal cone is a sum of half-space penalties, so its force can point in directions the true cone would forbid. An elliptic cone preserves the correct radial structure. If friction directionality matters, prefer elliptic.

```xml
<option cone="elliptic"/>
<geom type="sphere" size="0.05" condim="6" friction="1.0 0.02 0.001"/>
```

#### 12.2 · Contact stiffness and damping

Stiff contacts are accurate but can chatter; soft contacts are stable but spongy. The time constant in solref is the analogue of a spring’s period: smaller means stiffer. A sane starting point is a time constant near the timestep times a few, and a damping ratio near one for critically damped contact.

| Symptom | Likely cause | First remedy |
| --- | --- | --- |
| Objects sink visibly | Contact too soft | Lower `solref` time constant |
| Jitter at rest | Under-damped contact | Raise damping ratio / lower timestep |
| Explosive separation | Over-stiff with large step | Halve timestep, or soften |
| Endless sliding | Tangential damper drift | Raise `solimp`, enable noslip |
| Tunnelling through walls | Fast body, big timestep | Smaller timestep, thicker geom |

#### 12.3 · The solver budget

MuJoCo’s default solver in 3.x is Newton, a fast and accurate choice for most scenes. The older projected Gauss-Seidel (PGS) and conjugate-gradient (CG) solvers remain available. Solver iterations and tolerance bound how well the optimum is reached; too few iterations shows up as persistent penetration or a soft feel under load.

```xml
<option solver="Newton" iterations="100" tolerance="1e-10"/>
```

Measure before you tune. data.ncon tells you how many contacts are active; data.solver_niter tells you how many iterations the last solve took. A sudden jump in either is the first clue that a model has become needlessly stiff or self-colliding.

## Part IV · Programming MuJoCo

### 13 · The Python API

The Python bindings are thin, typed wrappers over the C API. Learn six objects and you can do almost anything: MjModel, MjData, MjOption, the free functions mj_step, mj_forward and mj_inverse, the Renderer, and the viewer.

#### 13.1 · Loading, resetting, and keyframes

A model can be loaded from a file or a string. A data object is then created against it. Resetting restores the default pose; keyframes are named states you can jump to, which is invaluable for reproducible experiments and for hand-tuned starting poses.

```python
model = mujoco.MjModel.from_xml_path("robot.xml")
data = mujoco.MjData(model)
mujoco.mj_resetData(model, data)
mujoco.mj_resetDataKeyframe(model, data, 0)   # first keyframe
mujoco.mj_forward(model, data)
```

```xml
<keyframe>
  <key name="home" qpos="0 0 1.2 0 0 0 0 0 0"/>
</keyframe>
```

#### 13.2 · A clean simulation skeleton

Most scripts share one shape: build, reset, then loop with a fixed control rate and a frame skip. Keeping control and physics rates separate makes the code portable to real hardware, where the controller runs far slower than the physics can.

```python
import mujoco

model = mujoco.MjModel.from_xml_path("robot.xml")
data = mujoco.MjData(model)
```

```python
mujoco.mj_resetDataKeyframe(model, data, 0)

DT_CTRL      = 1.0 / 50.0          # 50 Hz control
SUBSTEPS     = int(round(DT_CTRL / model.opt.timestep))

while data.time < 10.0:
    u = controller(data)        # your policy or PD law
    data.ctrl[:] = u
    for _ in range(SUBSTEPS):
        mujoco.mj_step(model, data)
    # log data.time, data.qpos, data.sensordata here
```

#### 13.3 · Reading and writing the state safely

Direct writes to qpos and qvel are allowed but must be followed by mj_forward if you want derived quantities. A common mistake is to set qpos, read a sensor immediately, and get stale data. The fix is one extra call.

```python
data.qpos[0] = 0.3
data.qvel[:] = 0.0
mujoco.mj_forward(model, data)         # now sensors are valid
```

### 14 · Rendering and Visualisation

There are two rendering paths: the interactive viewer for exploration, and the offscreen Renderer for data. Both share the same scene description, so what you see in the window is what you can save to an image.

#### 14.1 · The passive viewer

launch_passive returns a handle that you must call sync() on after each physics update. It is safe to run the physics loop in the main thread; the viewer renders in its own. If you need a tighter loop, launch the viewer with a separate thread and drive physics yourself, or use launch() which blocks.

```python
with mujoco.viewer.launch_passive(model, data) as v:
    while v.is_running():
        mujoco.mj_step(model, data)
        v.sync()
```

#### 14.2 · Offscreen rendering

For datasets and videos, create a Renderer, point it at the data, and pull pixels. Set MUJOCO_GL to egl on headless Linux so OpenGL works without a display.

```python
import mujoco, os
os.environ.setdefault("MUJOCO_GL", "egl")

renderer = mujoco.Renderer(model, height=480, width=640)
renderer.update_scene(data, camera="track")
img = renderer.render()            # HxWx3 uint8 numpy array
```

Named cameras are declared in the model with a camera element. Tracking a body is a matter of aiming the camera at it, or of attaching the camera to a site on that body.

### 15 · Inverse Dynamics and Control

Forward dynamics asks “given torques, what accelerates?”. Inverse dynamics asks the reverse: “to realise this trajectory, what torques are needed?”. MuJoCo computes it with mj_inverse, filling data.qfrc_inverse.

```python
mujoco.mj_inverse(model, data)
tau = data.qfrc_inverse        # required joint torques
```

This is the engine behind computed-torque control, trajectory optimisation, and system identification. The soft-contact model is what makes it pleasant: because contact is differentiable, the inverse problem is well posed even when the robot is touching something, which is not true for hard-contact solvers.

#### 15.1 · Computed torque in one page

Given a desired acceleration, cancel the nonlinear terms and add a PD correction. In simulation you can read the bias forces directly, then command the resulting joint torques through motor actuators.

```python
data.qacc[:] = qacc_des + kp * (q_des - data.qpos) - kd * data.qvel
mujoco.mj_inverse(model, data)
data.ctrl[:] = data.qfrc_inverse
```

### 16 · Reinforcement Learning

MuJoCo is the substrate under most modern continuous-control benchmarks. Wrapping it in the Gymnasium interface is straightforward and worth doing once, carefully, because subtle choices here — observation scaling, control frequency, termination — dominate learning curves.

#### 16.1 · A minimal environment

```python
import gymnasium as gym, numpy as np, mujoco
from gymnasium import spaces

class ArmEnv(gym.Env):
    def __init__(self, xml):
        self.model = mujoco.MjModel.from_xml_string(xml)
        self.data = mujoco.MjData(self.model)
        self.action_space = spaces.Box(-1, 1, (self.model.nu,), np.float32)
        self.observation_space = spaces.Box(-np.inf, np.inf,
                                            (self.model.nq + self.model.nv,),
                                            np.float32)

    def _obs(self):
        return np.concatenate([self.data.qpos, self.data.qvel]).astype(np.float32)

    def reset(self, *, seed=None, options=None):
        super().reset(seed=seed)
        mujoco.mj_resetData(self.model, self.data)
        return self._obs(), {}

    def step(self, action):
        self.data.ctrl[:] = action
        for _ in range(4):                  # frame skip
            mujoco.mj_step(self.model, self.data)
        obs = self._obs()
        reward = self._reward()             # define per task
        done = self.data.time > 10.0
        return obs, reward, done, False, {}
```

#### 16.2 · Choices that decide success

- Control frequency: act at 20–50 Hz, simulate at 200–1000 Hz. Too fast an action rate wastes samples.
- Action bounds: always clip to the actuator’s ctrlrange; unclipped actions cause saturation surprises.
- Observation scaling: normalise to roughly unit variance; raw radians and metres rarely play well together.
- Termination: end episodes on task success and on unrecoverable states, not only on a time limit.
- Domain randomisation: jitter masses, frictions and gains so the policy is not brittle.

Because MjData is cheap to allocate, a vectorised environment can hold many data objects against one model and step them independently, which is precisely how GPU-free parallel rollouts are done in pure Python.

## Part V · Putting It Together

### 17 · Worked Example: A Two-Joint Planar Arm

This chapter assembles everything into one runnable model that also demonstrates the drift phenomenon from Chapter 11. The robot is a two-link arm confined to a horizontal plane, so gravity does nothing; its base is fixed at the origin; and a plane sits at y = −1.6 so the tip can press against it. Each joint has a PD controller, the first sweeping while the second holds.

#### 17.1 · The model

```xml
<mujoco model="planar-arm">
  <compiler angle="radian"/>
  <option timestep="0.002" gravity="0 0 0" integrator="implicitfast"/>

  <worldbody>
    <geom name="floor" type="plane" size="5 5 0.1" xyaxes="1 0 0 0 0 1" pos="0 -1.6 0" friction="0.5 0.005 0.0001"/>

    <body name="link1" pos="0 0 0">
      <joint name="j1" type="hinge" axis="0 0 1" damping="0.2"/>
      <geom type="capsule" fromto="0 0 0 1 0 0" size="0.03" mass="1"/>

      <body name="link2" pos="1 0 0">
        <joint name="j2" type="hinge" axis="0 0 1" damping="0.2"/>
        <geom type="capsule" fromto="0 0 0 1 0 0" size="0.03" mass="1"/>
        <site name="tip" pos="1 0 0"/>
      </body>
    </body>
  </worldbody>

  <actuator>
    <motor joint="j1" gear="1" ctrlrange="-20 20"/>
    <motor joint="j2" gear="1" ctrlrange="-20 20"/>
  </actuator>

  <sensor>
    <jointpos joint="j1"/>
    <jointpos joint="j2"/>
    <framepos objtype="site" objname="tip"/>
  </sensor>
</mujoco>
```

#### 17.2 · Driving it with PD control

```python
import mujoco, numpy as np

m = mujoco.MjModel.from_xml_path("planar-arm.xml")
d = mujoco.MjData(m)

kp = np.array([10.0, 1.0])
kd = np.array([1.0, 1.0])

for step in range(6000):
    t = d.time
    q_des = np.array([0.6 * np.sin(2 * np.pi * 0.25 * t), 0.0])
    tau = kp * (q_des - d.qpos[:2]) - kd * d.qvel[:2]
    d.ctrl[:] = np.clip(tau, -20, 20)
    mujoco.mj_step(m, d)
```

Run it once with friction 0.5 and default impedance, then again with friction 1.0 or a higher solimp maximum. The tip should press on the plane and, under a constant sideways command, creep along it. Doubling the friction coefficient slows the creep but never stops it — a direct demonstration that the tangential contact is a damper, not a spring. Enabling noslip (Chapter 11.3) removes the residual velocity and the creep vanishes, at the cost of a less physical contact.

> **What to observe**
>
> Turn on the contact-force visualisation in the viewer. You will see the normal force appear before the tip visually touches, because the damping term leads the spring term on approach. That is Chapter 11.4 in front of your eyes.

### 18 · Debugging and Performance

A short, ordered checklist handles the overwhelming majority of problems.

#### 18.1 · If it explodes at t = 0

- Interpenetrating geoms at the initial pose: offset the bodies or fix contype/conaffinity.
- A gigantic default inertia from a mis-scaled visual mesh: set mass and inertia explicitly.
- Too large a timestep for very stiff actuators: halve it and switch to implicitfast.
- Degenerate mass matrix from a body with no mass: give every dynamic body inertia.

#### 18.2 · If it is slow

- Reduce solver iterations only after checking accuracy; usually the timestep is the bigger lever.
- Replace mesh collisions with primitives wherever possible.
- Cull contacts with contype/conaffinity instead of letting the solver discard them.
- Batch parallel rollouts by reusing one model and many data objects.

#### 18.3 · If it is wrong

When numbers do not match intuition, step once with mj_step and inspect the state stage by stage. Check that qpos has the units you think it has, that the actuator actually drives the joint you mean, and that the sensor address you read belongs to the sensor you named. Nine times out of ten the bug is a unit, a name, or an index.

```python
mujoco.mj_forward(m, d)
print("ncon", d.ncon, "niter", d.solver_niter)
print("qpos", d.qpos)
print("ctrl", d.ctrl)
```

## Appendices

### Appendix A · MJCF Quick Reference

| Element | Purpose |
| --- | --- |
| `mujoco` | Root; holds compiler, option, assets, worldbody, actuators, sensors |
| `compiler` | Units (angle, coordinate), mesh settings, inertia rules |
| `option` | timestep, gravity, integrator, solver, cone, noslip |
| `worldbody` | Kinematic tree of bodies |
| `body` | Rigid body; pos, quat, and children |
| `joint` | hinge, slide, ball, free; axis, range, damping, armature |
| `geom` | Collision/visual shape; type, size, mass, friction, condim, contype |
| `site` | Massless frame for sensors, cameras, and welding |
| `inertial` | Explicit mass and diagonal inertia |
| `actuator` | motor, position, velocity, general, damper |
| `sensor` | jointpos, framepos, touch, gyro, accelerometer, rangefinder |
| `equality` | weld, connect, joint, tendon constraints |
| `contact` | exclude and pair overrides |
| `keyframe` | Named qpos/ctrl states for reset |
| `default` | Attribute classes for reuse |
| `include` | Splice another XML file |

#### A.1 · Common attributes at a glance

| Attribute | Lives on | Meaning |
| --- | --- | --- |
| `pos` | body, geom, site | Position relative to parent frame |
| `quat` | body | Orientation as a unit quaternion (w x y z) |
| `euler` | body | Orientation as angles; units from compiler |
| `axis` | joint | Hinge/slide axis in the body frame |
| `range` | joint | Lower and upper limits |
| `damping` | joint | Viscous joint damping |
| `friction` | geom | Sliding, torsional, rolling coefficients |
| `condim` | geom | Contact dimensionality (1, 3, 4, 6) |
| `solref` | geom | Contact reference acceleration |
| `solimp` | geom | Contact impedance curve |

### Appendix B · Python API Cheat Sheet

| Call | Effect |
| --- | --- |
| `MjModel.from_xml_path` / `_string` | Compile a model |
| `MjData(model)` | Allocate state and scratch space |
| `mj_step(m, d)` | Advance one timestep |
| `mj_forward(m, d)` | Recompute derived quantities only |
| `mj_inverse(m, d)` | Inverse dynamics into `qfrc_inverse` |
| `mj_resetData` / `mj_resetDataKeyframe` | Reset to default or a keyframe |
| `mj_id2name(m, obj, id)` | Resolve an object name |
| `Renderer(m, h, w)` | Offscreen renderer |
| `viewer.launch_passive(m, d)` | Interactive viewer handle |
| `data.ncon` / `data.solver_niter` | Diagnostics for contacts and solver |

Objects are indexed in the order they appear in the XML. When you need a handle repeatedly, resolve the id once at startup rather than searching by name inside the loop.

### Appendix C · Glossary

| Term | Meaning |
| --- | --- |
| `nq` / `nv` / `nu` | Position, velocity, and control dimensions |
| free joint | Six-DOF floating base, stored as 7 positions + 6 velocities |
| LCP | Linear complementarity problem; the hard-contact formulation |
| Gauss principle | Least-constraint characterisation of dynamics |
| cone projection | Mapping a vector onto the friction cone |
| impedance | How stiffly a soft constraint is enforced |
| `solref` / `solimp` | XML parameters shaping contact softness |
| noslip | Post-processing solver that removes tangential drift |
| `condim` | Number of force components at a contact |
| mocap | Motion-capture body driven by external input |

### Appendix D · Further Reading

- E. Todorov, T. Erez, Y. Tassa, “MuJoCo: A Physics Engine for Model-Based Control”, IROS 2012.
- MuJoCo Documentation, Modelling and Computation chapters (official reference).

- K. Lynch and F. Park, Modern Robotics, Cambridge University Press, 2017.
- S. Boyd and L. Vandenberghe, Convex Optimization, Cambridge University Press, 2004.
- R. Cottle, J.-S. Pang, R. Stone, The Linear Complementarity Problem, SIAM, 2009.
- “A Journey to MuJoCo Simulations”, the essay that inspired Parts I and III of this guide.

Where the official documentation and this guide disagree, trust the documentation for exact attribute semantics and trust this guide for intuition and workflow. The two are meant to be read together: this book tells you why, the documentation tells you exactly what.
