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

## About This Edition / 关于本版

This book is a self-contained, practical introduction to MuJoCo, the physics engine that has become the workhorse of modern robotics research. It was written to be read on an e-ink reader: the page is six by nine inches, the type is a generous serif, code blocks wrap instead of running off the page, and nothing depends on colour. Long code listings are deliberately short so they never straddle a screen boundary.

本书是一份自成体系、面向实践的 MuJoCo 入门读物。MuJoCo 是如今现代机器人研究中挑大梁的物理引擎。本书是按照电子墨水阅读器的阅读体验来写的：页面为 6 × 9 英寸，字体是宽松的衬线体，代码块会换行而不是溢出到页面之外，并且不依赖颜色。长代码清单被刻意写得很短，因此永远不会跨越屏幕边界。

The structure moves from the outside in. You will first get a working simulation, then learn the model format that describes a robot, then look underneath at how MuJoCo actually resolves contact, and finally put everything together in a complete example and a reinforcement-learning loop. If you only want to run something, read Chapters 1–4 and 13. If you want to understand why the simulation behaves the way it does, read Part III.

全书的结构由外而内。你先会得到一个能跑起来的仿真，然后学习用来描述机器人的模型格式，接着向下探究 MuJoCo 究竟如何求解接触，最后把所有内容汇总到一个完整示例和一个强化学习循环里。如果你只想跑点东西，读第 1–4 章和第 13 章。如果你想弄懂仿真为什么会有这样的行为，读第三部分。

The theoretical chapters (Part III) are inspired by a technical essay, “A Journey to MuJoCo Simulations”, which develops MuJoCo’s contact model from Lagrangian mechanics, Gauss’s principle of least constraint, and conic optimisation. That framing — contact as a convex optimisation problem, softened so that it is always well posed — is the single most useful idea for interpreting the odd things simulators do. References to the underlying texts are collected in Appendix D.

理论章节（第三部分）的灵感来自一篇技术长文《A Journey to MuJoCo Simulations》，该文从 Lagrange 力学、Gauss 最小约束原理和锥优化出发，推导出 MuJoCo 的接触模型。这个框架——把接触看作一个凸优化问题，并对其做软化以使它始终适定——是解读仿真器各种古怪行为时最有用的一个观念。相关原始文献的引用都收集在附录 D 中。

> **A note on versions**
>
> The code targets MuJoCo 3.x with the Python bindings installed from PyPI (pip install mujoco). Element names and defaults are stable across 3.x, but the default constraint solver and the rendering back-end differ from older 2.x releases. If a snippet does not run, check the version first: mujoco.__version__.
>
> **关于版本**
>
> 书中的代码面向 MuJoCo 3.x，Python 绑定从 PyPI 安装（pip install mujoco）。元素名称和默认值在 3.x 系列中是稳定的，但默认约束求解器和渲染后端与较早的 2.x 版本不同。如果某段代码跑不起来，先检查版本：mujoco.__version__。

All SI units are used throughout. Lengths are metres, masses kilograms, angles radians inside the simulation (the model compiler accepts degrees in XML), forces newtons, torques newton-metres, and time seconds. This is not a stylistic choice; MuJoCo’s numerical behaviour is only interpretable when you know what a “1.0” means.

全书统一使用 SI 单位。长度用米，质量用千克，角度在仿真内部用弧度（模型编译器在 XML 中接受度），力用牛顿，力矩用牛顿·米，时间用秒。这不是风格选择；只有当你清楚一个“1.0”到底意味着什么时，MuJoCo 的数值行为才是可解读的。

## How to read this book / 如何阅读本书

Three reading paths cover most needs. Choose the one that matches why you picked up the book.

三条阅读路线可以覆盖大多数需求。挑一条与你拿起这本书的动机相符的路线。

- If you want to run something today: read Chapters 1–4, then jump to Chapter 13. You will have a working model and a simulation loop within an hour.
- If you are building a robot: read Part II in order, then keep Appendix A beside you as a lookup table while writing MJCF.
- If you are tuning contact or training policies: read Part III before Part IV. The behaviour of contacts is the single largest source of surprises in reinforcement learning.

- 如果你想今天就跑起点什么：读第 1–4 章，然后跳到第 13 章。一小时内你就会有可用的模型和仿真循环。
- 如果你正在搭建机器人：按顺序读第二部分，写 MJCF 时把附录 A 放在手边当查询表。
- 如果你在调接触参数或训练策略：先读第三部分，再读第四部分。接触的行为是强化学习中意外情况的最大单一来源。

## Part I · Getting Started / 入门

### 1 · What MuJoCo Is / 什么是 MuJoCo

MuJoCo stands for Multi-Joint dynamics with Contact. It is a rigid-body physics engine with a very specific design philosophy: it is built for model-based control and reinforcement learning, so it prioritises speed, differentiability-friendly smoothness, and numerical robustness over strict adherence to the mathematics of rigid, perfectly hard contact.

MuJoCo 代表 Multi-Joint dynamics with Contact。它是一个刚体物理引擎，设计哲学非常明确：它面向基于模型的控制和强化学习，因此优先考虑速度、对可微性友好的平滑性以及数值鲁棒性，而不是严格遵循理想刚性硬接触的数学。

It began as a commercial product from Emo Todorov’s lab, was acquired by DeepMind in 2021, and was released as free software under the Apache 2.0 licence in 2022. That release is why the ecosystem exploded: the same engine now powers everything from legged-robot locomotion papers to dexterous manipulation benchmarks such as MetaWorld and the DeepMind Control Suite.

它最初是 Emo Todorov 实验室的商业产品，2021 年被 DeepMind 收购，2022 年以 Apache 2.0 许可作为自由软件发布。正是这次发布让生态爆发：如今同一个引擎支撑着从足式机器人运动论文到 MetaWorld、DeepMind Control Suite 等灵巧操作基准的一切。

#### 1.1 · The one idea that explains everything / 一个解释一切的观念

Classical rigid-body simulators treat contact as an infinitely stiff constraint: bodies either overlap (forbidden) or they do not, and a contact force appears only when they touch. Making that assumption consistent with Coulomb friction turns out to be surprisingly hard. There are configurations with no unique solution, and even the famous Painlevé paradox, where a plausible friction model predicts a physically absurd acceleration.

经典的刚体仿真器把接触当作无穷刚硬的约束：物体要么互相重叠（不允许），要么不重叠，只有接触时才出现接触力。要让这个假设与 Coulomb 摩擦保持一致，结果出人意料地困难。存在没有唯一解的状态，甚至会出现著名的 Painlevé 悖论——一个看似合理的摩擦模型预测出物理上荒谬的加速度。

MuJoCo takes the opposite route. It allows a small, controlled amount of penetration and treats contact as a soft constraint whose stiffness you can tune. Mathematically, this turns an intractable complementarity problem into a smooth, convex optimisation problem that always has a solution. The price is that contact is a little “spongy”, and that surfaces can creep under sustained sideways load. The benefit is a simulator that almost never blows up and whose gradients are well behaved — exactly what a learning algorithm wants.

MuJoCo 走的是相反的路线。它允许少量、可控的穿透，并把接触当作刚度可调的软约束。在数学上，这把一个难以处理的互补性问题变成了一个永远有解的光滑凸优化问题。代价是接触有点“海绵感”，而且表面在持续的侧向载荷下会发生蠕移。收益是仿真器几乎不会崩掉，梯度也表现良好——这正是学习算法想要的东西。

> **Why this matters in practice**
>
> Once you internalise “contact is a spring-damper with an optimisation-based force law”, most puzzling simulator behaviour stops being mysterious. Objects sink slightly into the floor? That is penetration. A grasped block slowly slips? That is the frictional drift described in Chapter 11. Boxes jitter? That is a stiffness/damping mismatch, not a bug.
>
> **为什么这在实践中重要**
>
> 一旦你把“接触就是一套弹簧-阻尼器，配上基于优化的力律”内化于心，仿真器里大多数令人困惑的行为就不再神秘。物体略微陷进地面？那是穿透。抓着的方块慢慢滑落？那是第 11 章讲的摩擦漂移。箱子抖动？那是刚度与阻尼不匹配，不是 bug。

#### 1.2 · What MuJoCo is good at, and what it is not / MuJoCo 擅长什么，不擅长什么

| Good at | Less suited to |
| --- | --- |
| Contact-rich manipulation, locomotion, RL | High-fidelity rigid impact with sharp impulses |
| Fast forward simulation, thousands of steps | Very soft or highly deformable bodies |
| Analytic derivatives for control | Large-scale fluid or granular media |
| Clean, single-file model format (MJCF) | Scenes with thousands of dynamic objects |
| Deterministic, reproducible runs | Photoreal rendering (it is a physics tool) |

| 擅长 | 不太适合 |
| --- | --- |
| 接触密集的操作、运动、强化学习 | 带尖锐脉冲的高保真刚性碰撞 |
| 快速前向仿真，成千上万步 | 非常软或高度可变形的物体 |
| 用于控制的分析导数 | 大规模流体或颗粒介质 |
| 干净的单文件模型格式（MJCF） | 包含数千个动态物体的场景 |
| 确定性、可复现的运行 | 照片级渲染（它是物理工具） |

### 2 · Installing and Running Your First Simulation / 安装并运行你的第一个仿真

MuJoCo ships as a Python package with a bundled native library, so installation is a single command. A virtual environment keeps things tidy.

MuJoCo 以 Python 包的形式发布，并自带原生库，所以安装只需一条命令。使用虚拟环境可以让环境保持整洁。

```shell
python -m venv .venv
source .venv/bin/activate
pip install mujoco
```

Verify the install and look at the bundled example models:

验证安装并查看随包附带的示例模型：

```python
import mujoco
print(mujoco.__version__)
print(mujoco.MjModel.from_xml_string("<mujoco/>").nq)
```

The version number and a trivial model confirm that the native library loaded correctly. The minimal program below builds a falling box, steps it one thousand times, and prints the simulator time.

版本号和一个极简模型足以确认原生库已正确加载。下面这个小程序构造一个下落的箱子，步进一千次，然后打印仿真时间。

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

这就是整个核心循环。本书其余内容都在展开其中涉及的三个对象：model，它是常量，描述机器人；data，它是可变的，保存状态；以及把时间推进一个时间步的步进函数。

#### 2.1 · Seeing something move / 让东西动起来

Numbers are unsatisfying, so open the interactive viewer. The passive viewer is the modern API: it runs the physics in your loop and renders from a separate thread.

只看数字不够过瘾，所以打开交互式查看器。被动查看器（passive viewer）是现代 API：物理在你的循环里运行，渲染在独立线程中进行。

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
>
> **无头机器**
>
> 在没有显示器的服务器上，查看器无法打开窗口。在导入 mujoco 之前设置环境变量 MUJOCO_GL=egl（或 osmesa），并改用 mujoco.Renderer 做离屏渲染。第 14 章会详细讨论这一点。

On the command line, MuJoCo also ships a tiny utility that opens any MJCF file directly: python -m mujoco.viewer --mjcf=scene.xml. It reads the file from disk, so it is the fastest way to eyeball a model you are editing.

在命令行上，MuJoCo 还附带一个小工具，可以直接打开任意 MJCF 文件：python -m mujoco.viewer --mjcf=scene.xml。它从磁盘读取文件，所以是快速目视检查你正在编辑的模型的最快方式。

### 3 · The State Vector and the Step Loop / 状态向量与步进循环

MuJoCo separates what changes from what does not. The MjModel is immutable after compilation: it holds sizes, masses, inertias, joint axes, actuator gains, and so on. The MjData holds the live state and all the scratch space the solver needs. You can simulate many independent copies of one model by creating several MjData objects — a trick that vectorised RL environments rely on.

MuJoCo 把会变的东西和不变的东西分开。MjModel 在编译后不可变：它保存尺寸、质量、惯量、关节轴、执行器增益等等。MjData 保存实时状态以及求解器需要的全部临时空间。你可以为一个模型创建多个 MjData 对象来仿真许多独立的副本——向量化强化学习环境依赖的正是这个技巧。

#### 3.1 · qpos, qvel, ctrl / qpos、qvel、ctrl

Three arrays dominate your everyday work. The generalised position qpos has length model.nq; the generalised velocity qvel has length model.nv; and the control vector ctrl has length model.nu.

日常工作中起支配作用的是三个数组。广义坐标 qpos 的长度是 model.nq；广义速度 qvel 的长度是 model.nv；控制向量 ctrl 的长度是 model.nu。

| Array | Length | Meaning |
| --- | --- | --- |
| `qpos` | `nq` | Joint positions; a free body contributes 7 numbers (3 position + 4 quaternion) |
| `qvel` | `nv` | Joint velocities; a free body contributes 6 (3 linear + 3 angular) |
| `ctrl` | `nu` | Actuator commands, interpreted according to each actuator's type |
| `qacc` | `nv` | Joint accelerations computed by the solver |

| 数组 | 长度 | 含义 |
| --- | --- | --- |
| `qpos` | `nq` | 关节位置；一个 free 物体贡献 7 个数（3 个位置 + 4 个四元数） |
| `qvel` | `nv` | 关节速度；一个 free 物体贡献 6 个（3 个线速度 + 3 个角速度） |
| `ctrl` | `nu` | 执行器指令，按每个执行器的类型来解释 |
| `qacc` | `nv` | 由求解器计算出的关节加速度 |

The fact that nq and nv differ is the first trap for newcomers. A free joint stores its orientation as a unit quaternion of four numbers, so it adds seven to nq but six to nv. Never assume nq equals nv.

nq 与 nv 不相等，这是新手遇到的第一个陷阱。free 关节用四个数组成的单位四元数保存姿态，所以它给 nq 增加七，却只给 nv 增加六。永远不要假设 nq 等于 nv。

#### 3.2 · What mj_step actually does / mj_step 究竟做了什么

A single call to mj_step performs a great deal of work. In order: it computes forward kinematics, runs collision detection, assembles the constraint Jacobian and the mass matrix, solves for constraint forces and accelerations, and finally integrates the state forward by one timestep. The companion function mj_forward performs everything except the final integration. Use mj_forward when you have teleported the robot with mj_resetData or by writing qpos directly and you need the derived quantities — contact forces, sensor readings, Jacobians — to be consistent before you read them.

一次 mj_step 调用要完成大量工作。按顺序：计算正运动学，运行碰撞检测，组装约束 Jacobian 和质量矩阵，求解约束力与加速度，最后把状态向前积分一个时间步。配套函数 mj_forward 执行除最后积分之外的所有步骤。当你用 mj_resetData 或直接写 qpos 把机器人“瞬移”之后，需要让接触力、传感器读数、Jacobian 等派生量在读取之前保持一致，此时就用 mj_forward。

> **Rule of thumb**
>
> After you write qpos or qvel yourself, call mj_forward before reading any derived quantity. After that, mj_step keeps everything consistent automatically.
>
> **经验法则**
>
> 在你亲自写入 qpos 或 qvel 之后，读取任何派生量之前先调用 mj_forward。此后 mj_step 会自动保持一切一致。

#### 3.3 · Choosing a timestep / 选择时间步

The default timestep is 0.002 seconds, i.e. 2 milliseconds, giving 500 steps per simulated second. Smaller steps are more accurate and more stable, at proportional CPU cost. A useful heuristic is to halve the timestep whenever you see energy growing without input, or contacts vibrating at rest. Many RL setups also add “frame skip”: several physics steps per control decision, so the agent acts at 50 Hz while the physics runs at 500 Hz.

默认时间步是 0.002 秒，即 2 毫秒，相当于每个仿真秒 500 步。更小的时间步更精确、更稳定，CPU 开销按比例增加。一个有用的经验法则是：只要看到能量在没有输入的情况下增长，或者接触在静止时振动，就把时间步减半。许多强化学习设置还会加上“跳帧”：每个控制决策执行多个物理步，于是智能体以 50 Hz 动作，而物理以 500 Hz 运行。

```xml
<option timestep="0.002" integrator="implicitfast" gravity="0 0 -9.81"/>
```

### 4 · Modeling with MJCF / 用 MJCF 建模

MuJoCo’s native format is MJCF, an XML dialect. It is more expressive than URDF and far more compact than hand-written code. A model is a tree of bodies, each carrying joints and geoms, plus optional assets, actuators, sensors, and constraints.

MuJoCo 的原生格式是 MJCF，一种 XML 方言。它比 URDF 表达力更强，也比手写代码紧凑得多。一个模型就是一棵 body 树，每个 body 携带 joint 和 geom，此外还可以有可选的 asset、actuator、sensor 和约束。

#### 4.1 · The skeleton of every file / 每个文件的骨架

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

compiler 元素用来告诉 MuJoCo 你的角度用什么单位。对 euler、axisangle 这类 XML 属性，默认是度，但仿真在 qpos 中始终以弧度保存。把两者搞混是第二个经典的初学者 bug。

#### 4.2 · A minimal but complete robot / 一个最小但完整的机器人

The following model is a single pendulum with a motor. It is short enough to read in one screen, yet it contains every ingredient: a body, a hinge joint, a geom, an actuator, and a sensor.

下面这个模型是一个带电机的单摆。它短到一屏就能读完，却包含了所有要素：一个 body、一个 hinge 关节、一个 geom、一个执行器和一个传感器。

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

加载它，施加一个力矩指令，然后看摆臂摆动。因为既没有阻尼也没有控制器，这个单摆会永远振荡下去——这是一个有用的健全性检查，说明你的积分没有泄漏能量。

#### 4.3 · Compiling and inspecting / 编译与检查

When a model fails to load, the exception is usually precise: it names the element and the problem. Beyond that, three small habits save hours. Print the sizes to confirm your mental model; print the names to catch typos; and dump the model to text when you cannot remember an attribute.

模型加载失败时，异常通常很精确：它会指出是哪个元素、出了什么问题。除此之外，三个小习惯能省下好几个小时。打印尺寸以确认你心里的模型；打印名称以捕捉拼写错误；记不清某个属性时，把模型导出成文本看看。

```python
print(model.nq, model.nv, model.nu, model.nbody, model.ngeom)
print(mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_JOINT, 0))
print(model.opt.timestep, model.opt.integrator)
```

## Part II · Building Models / 构建模型

### 5 · Bodies, Joints, and Geoms / body、joint 与 geom

A MuJoCo model is a kinematic tree. The worldbody is the root; every body has exactly one parent and is positioned relative to it. Joints attach a body to its parent and define the degrees of freedom. Geoms are the collision and visual shapes attached to bodies. Inertia can be given explicitly with an inertial element or, far more commonly, inferred by the compiler from the geoms’ shapes and densities.

一个 MuJoCo 模型是一棵运动学树。worldbody 是根；每个 body 都恰好有一个父节点，并且相对于父节点定位。joint 把 body 连到它的父节点上并定义自由度。geom 是附着在 body 上的碰撞形状和可视形状。惯量可以用 inertial 元素显式给出，或者——更常见得多——由编译器根据 geom 的形状和密度推断。

#### 5.1 · The four joint types / 四种关节类型

| Type | DOF (nv) | Description |
| --- | --- | --- |
| `hinge` | 1 | Rotation about a single axis; the workhorse of robot arms |
| `slide` | 1 | Translation along an axis; prismatic joints and pistons |
| `ball` | 3 | Rotation with three degrees of freedom, stored as a quaternion |
| `free` | 6 | Unconstrained rigid body in space; used for the floating base of a robot |

| 类型 | 自由度（nv） | 说明 |
| --- | --- | --- |
| `hinge` | 1 | 绕单一轴旋转；机械臂的主力 |
| `slide` | 1 | 沿某个轴平移；移动关节与活塞 |
| `ball` | 3 | 具有三个转动自由度的旋转，以四元数保存 |
| `free` | 6 | 空间中不受约束的刚体；用于机器人的浮动基座 |

A body with no joint is welded to its parent: it moves rigidly with it. This is how you build a multi-link arm — one body per link, one hinge per joint, each positioned relative to its parent.

没有 joint 的 body 会焊接到父节点上：它随父节点一起刚性运动。搭建多连杆机械臂就是这样做的——每个连杆一个 body，每个关节一个 hinge，每一级都相对于父节点定位。

#### 5.2 · Geoms and collision filtering / geom 与碰撞过滤

Geoms do double duty: they are drawn and they collide. Their type determines both. Primitives (plane, sphere, capsule, cylinder, box, ellipsoid) are cheap and analytically exact; meshes are exact only up to their tessellation and are best reserved for visual fidelity or complex shapes.

geom 身兼两职：既被绘制，又参与碰撞。它的类型同时决定这两件事。基本体（plane、sphere、capsule、cylinder、box、ellipsoid）开销低且解析上精确；mesh 只在网格剖分意义下精确，最好留给视觉保真或复杂形状使用。

Collision is controlled by two integer bitmasks, contype and conaffinity. Two geoms are tested only if the contype of one overlaps the conaffinity of the other. This is how you stop the fingers of a gripper from colliding with the palm, or a wheel from colliding with the chassis it is bolted to.

碰撞由两个整数位掩码控制：contype 和 conaffinity。只有当其中一个 geom 的 contype 与另一个的 conaffinity 有交集时，这对 geom 才会被检测。借助这一点，你可以让夹爪的手指不与手掌碰撞，或让轮子不与固定它的底盘碰撞。

> **The classic self-collision fix**
>
> If your robot explodes at t = 0, neighbouring geoms are often interpenetrating by design. Either give them non-overlapping contype/conaffinity masks, or use an pair to switch off a specific pair explicitly.
>
> **经典的自碰撞修复**
>
> 如果你的机器人在 t = 0 就炸开，通常是因为相邻的 geom 在设计上就互相穿插。要么给它们互不重叠的 contype/conaffinity 掩码，要么用 pair 显式关闭某一对。

#### 5.3 · Inertia, mass, and the compiler / 惯量、质量与编译器

Left alone, the compiler computes each body’s mass and inertia by summing its geoms, using a default density. That is convenient but can produce surprising inertias if a visual geom is much larger than the physical one. For serious models, set mass and inertia explicitly, or add an inertial element, and check the total mass of the robot against the real hardware.

如果不管它，编译器会用默认密度对各 geom 求和，算出每个 body 的质量和惯量。这很方便，但如果某个可视 geom 比物理 geom 大得多，就会产生出人意料的惯量。对认真的模型，应显式设置质量和惯量，或者加上 inertial 元素，并把机器人总质量与真实硬件对照检查。

```xml
<inertial pos="0 0 0.1" mass="2.0" diaginertia="0.02 0.02 0.005"/>
<geom type="capsule" fromto="0 0 0 0 0 0.4" size="0.03" mass="0" density="0"/>
```

### 6 · Actuators and Control Inputs / 执行器与控制输入

Actuators map entries of ctrl to forces or torques on the joints. MuJoCo offers a spectrum from raw torque to built-in servos. Choosing the right one is mostly about how much of your controller you want to write yourself.

执行器把 ctrl 的各个分量映射成作用在关节上的力或力矩。MuJoCo 提供从纯力矩到内置伺服的一整个谱系。选哪一种，主要取决于你想自己写多少控制器逻辑。

| Actuator | What `ctrl` means | Typical use |
| --- | --- | --- |
| `motor` | Direct force/torque (times gear) | When you implement your own controller |
| `position` | Target position; internal gain `kp` | Quick stable joints, simple demos |
| `velocity` | Target velocity | Wheels and spooling mechanisms |
| `general` | Custom gain/bias polynomials | Research controllers, muscles |
| `damper` | Pure viscous damping | Passive compliance, stabilisation |

| 执行器 | `ctrl` 的含义 | 典型用途 |
| --- | --- | --- |
| `motor` | 直接的力/力矩（乘以 gear） | 你自己实现控制器时 |
| `position` | 目标位置；内部增益 `kp` | 快速稳定的关节、简单演示 |
| `velocity` | 目标速度 | 轮子与卷绕机构 |
| `general` | 自定义增益/偏置多项式 | 研究型控制器、肌肉模型 |
| `damper` | 纯粘性阻尼 | 被动柔顺、稳定化 |

#### 6.1 · A worked position servo / 一个位置伺服实例

```xml
<actuator>
  <position joint="shoulder" kp="80" ctrlrange="-1.57 1.57" forcerange="-40 40"/>
  <position joint="elbow" kp="40" ctrlrange="0 2.09" forcerange="-20 20"/>
</actuator>
```

With a position actuator, writing ctrl[0] = 0.8 commands the shoulder to hold 0.8 radians. The internal gain kp produces a restoring force proportional to the error. Add joint damping (the damping attribute on the joint) to tame oscillation; a position servo with little damping is an under-damped spring.

使用 position 执行器时，写 ctrl[0] = 0.8 就是命令肩关节保持在 0.8 弧度。内部增益 kp 产生与误差成正比的回复力。加上关节阻尼（joint 上的 damping 属性）可以压制振荡；阻尼很小的位置伺服就是一个欠阻尼弹簧。

#### 6.2 · Writing your own PD controller / 自己写 PD 控制器

For research, many people prefer a plain motor actuator and a PD law in Python, because it gives exact control over gains and lets you log the torque. The pattern is to compute the commanded torque from the position error and velocity, clip it to the actuator’s range, and write it to ctrl.

在研究工作中，很多人更喜欢用单纯的 motor 执行器配合 Python 里的 PD 律，因为这样可以精确控制增益，也便于记录力矩。套路是：由位置误差和速度算出指令力矩，按执行器范围做截断，然后写进 ctrl。

```python
kp, kd = 120.0, 8.0
target = 0.5
err = target - data.qpos[0]
torque = kp * err - kd * data.qvel[0]
data.ctrl[0] = max(-40.0, min(40.0, torque))
```

Notice that this reads qpos and qvel before stepping, and writes ctrl for the next step. That ordering — sense, compute, actuate, step — is the skeleton of every controller in this book.

注意，这段代码在步进之前读取 qpos 和 qvel，并为下一步写入 ctrl。这个顺序——感知、计算、执行、步进——就是本书中每个控制器的骨架。

### 7 · Sensors and Observations / 传感器与观测

Sensors turn simulator state into numbers you would actually measure on hardware. This matters because a policy trained on perfect qpos and qvel will not transfer to a real robot that only has encoders, an IMU, and a camera. Declaring sensors in the model and reading them from data.sensordata is the clean way to keep the interface honest.

传感器把仿真器状态变成你在硬件上真正会测到的数字。这很重要，因为在完美的 qpos 和 qvel 上训练出来的策略无法迁移到只有编码器、IMU 和相机的真实机器人上。在模型里声明 sensor、再从 data.sensordata 读取，是让接口保持诚实的干净做法。

#### 7.1 · Declaring and reading sensors / 声明与读取传感器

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

每个传感器都在已知地址处贡献固定数量的标量。为了让接口整洁，应在启动时遍历传感器名称及其地址，一次性建好一个 dict，而不是硬编码偏移——只要你新增一个传感器，那些偏移就会变。

### 8 · Reuse: Defaults and Includes / 复用：default 与 include

Real models have dozens of similar geoms and joints. Repeating attributes for each one is error-prone and makes global changes painful. MJCF’s default classes solve this: you define a class once, then attach it to any element, and individual attributes override the class where needed.

真实的模型里有几十个相似的 geom 和 joint。为每一个都重复写属性容易出错，而且让全局修改变得痛苦。MJCF 的 default 类正好解决这个问题：定义一次类，然后把它挂到任意元素上，个别属性在需要时覆盖类中的值。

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

把项目拆到多个文件里可以让每个文件都保持可读。include 指令会把另一个文件原地拼接进来，于是你可以在不同场景之间共享一个公共世界、一套公共材质，或者一个子机器人。

```xml
<include file="common/world.xml"/>
<include file="robots/arm.xml"/>
```

> **Keep the tree shallow**
>
> Deeply nested bodies are legal but slow the compiler and make poses hard to reason about. Prefer flat chains with explicit positions over deep nests of empty bodies.
>
> **让树保持浅层**
>
> 深度嵌套的 body 是合法的，但会拖慢编译器，也让姿态难以推理。相比层层嵌套的空 body，更推荐用显式位置写出的扁平链。

## Part III · Simulation and Contact Physics / 仿真与接触物理

### 9 · The Simulation Pipeline / 仿真流水线

Understanding the order of operations is what separates a user from a debugger. Each step of MuJoCo moves through a fixed pipeline, and each stage can misbehave in its own characteristic way.

理解运算顺序，是“使用者”与“调试者”的分水岭。MuJoCo 的每一步都要走一条固定的流水线，而每个阶段都有各自典型的出错方式。

1. Forward kinematics: place every body in world space from qpos.
2. Collision detection: find pairs of geoms within the contact margin.
3. Constraint assembly: build the Jacobian of each contact and the mass matrix M(q).
4. Solver: find accelerations and constraint forces that satisfy the soft-contact optimum.
5. Integration: advance qpos and qvel using the chosen integrator.

1. 正运动学：由 qpos 把每个 body 放到世界坐标系中。
2. 碰撞检测：找出距离在接触裕度之内的 geom 对。
3. 约束组装：构造每个接触的 Jacobian 以及质量矩阵 M(q)。
4. 求解器：求出满足软接触最优条件的加速度与约束力。
5. 积分：用选定的积分器推进 qpos 和 qvel。

Two integrators deserve a word. Euler is the historical default: simple, cheap, and fine for small timesteps. implicitfast is the modern recommendation for contact-rich models with stiff actuators, because it treats the damping implicitly and stays stable at larger timesteps. RK4 is more accurate for smooth, contact-light trajectories but does not help with stiff contacts.

有两个积分器值得单独说一句。Euler 是历史上的默认选项：简单、便宜，在小时间步下足够好。对带刚性执行器的接触密集模型，如今的推荐是 implicitfast，因为它隐式处理阻尼项，在较大时间步下仍保持稳定。RK4 对光滑、接触较少的轨迹更精确，但对刚性接触没有帮助。

```xml
<option integrator="implicitfast" timestep="0.004"/>
```

Speed and stability trade off against fidelity. A quadruped trained at 4 ms may behave differently at 2 ms; always fix the timestep before comparing two runs.

速度与稳定性要和保真度权衡。在 4 ms 下训练出的四足机器人，在 2 ms 下可能表现不同；比较两次运行之前，永远先固定时间步。

### 10 · Contact as Optimisation / 作为优化的接触

This chapter and the next are the conceptual heart of the book. They explain, at the level of ideas rather than proofs, why MuJoCo’s contact behaves as it does. The argument follows the essay that inspired this guide.

本章与下一章是全书的概念核心。它们在观念层面而非证明层面解释 MuJoCo 的接触为何如此表现。这里的论证沿用了启发本书的那篇长文的思路。

#### 10.1 · Why hard contact is hard / 为什么硬接触很难

Write the dynamics of a rigid chain with generalised coordinates q, velocity v, and acceleration a. The equation of motion is M(q) a + c(q, v) = S<sup>T</sup> τ + J<sup>T</sup> f, where M is the mass matrix, c collects Coriolis, centrifugal, and gravitational terms, τ is actuation, and f is the vector of contact forces. The Jacobian J maps contact-space forces back to joint space through the transpose, a statement of D’Alembert’s principle.

用广义坐标 q、速度 v 和加速度 a 写出刚性链的动力学。运动方程为 M(q) a + c(q, v) = S<sup>T</sup> τ + J<sup>T</sup> f，其中 M 是质量矩阵，c 汇集了 Coriolis 项、离心项和重力项，τ 是驱动力，f 是接触力向量。Jacobian J 通过转置把接触空间的力映射回关节空间，这正是 D’Alembert 原理的表述。

The difficulty is that f is not an input; it is a reaction. For hard contacts you additionally require that bodies do not interpenetrate and that forces are compressive only. That yields a complementarity condition: the normal acceleration and the normal force cannot both be positive. The resulting linear complementarity problem (LCP) has no general solution, and its feasible set is not even convex. Add Coulomb friction and you inherit classic pathologies, including the Painlevé paradox, where a simple friction model predicts an impossible acceleration.

困难在于 f 不是输入，而是反作用力。对硬接触，你还要额外要求物体不互相穿透，且力只能是压缩性的。这就产生一个互补性条件：法向加速度与法向力不能同时为正。由此得到的线性互补性问题（LCP）没有一般解，其可行集甚至不是凸的。再加上 Coulomb 摩擦，你就继承了一系列经典病态现象，包括 Painlevé 悖论——一个简单的摩擦模型预测出不可能的加速度。

#### 10.2 · Gauss’s principle of least constraint / Gauss 最小约束原理

Gauss offers a different lens. Among all accelerations, nature realises the one that is closest to the unconstrained (free) acceleration, measured in the inertia-weighted norm. Formally, minimise ½ (a − a<sub>free</sub>)<sup>T</sup> M (a − a<sub>free</sub>) subject to the constraints. The constraint forces appear as Lagrange multipliers, and the whole thing becomes an optimisation problem.

Gauss 提供了另一个视角。在所有可能的加速度中，自然界实现的是那个在惯量加权范数下最接近无约束（自由）加速度的加速度。形式化地说：在约束条件下最小化 ½ (a − a<sub>free</sub>)<sup>T</sup> M (a − a<sub>free</sub>)。约束力以 Lagrange 乘子的形式出现，整个问题就变成了一个优化问题。

That reframing is powerful because optimisation problems have extensions. Replace the simple half-space constraints with a cone, and friction becomes a second-order cone constraint ‖f<sub>t</sub>‖ ≤ μ f<sub>n</sub>. The problem stays convex, and its dual variables are exactly the contact forces. MuJoCo is, in essence, a highly tuned solver of such a problem.

这种重新表述很有力，因为优化问题可以扩展。把简单的半空间约束换成锥，摩擦就变成一个二阶锥约束 ‖f<sub>t</sub>‖ ≤ μ f<sub>n</sub>。问题仍然是凸的，而它的对偶变量恰好就是接触力。从本质上说，MuJoCo 就是这样一个问题的高度调优的求解器。

### 11 · How MuJoCo Relaxes Contact / MuJoCo 如何松弛接触

MuJoCo modifies the least-constraint problem in two ways that together remove the pathologies of hard contact while keeping the physics believable.

MuJoCo 对最小约束问题做了两处修改，两者合起来消除了硬接触的病态现象，同时保持物理上可信。

#### 11.1 · Softening with impedance / 用阻抗做软化

First, MuJoCo does not insist on exact complementarity. It introduces a relaxation variable and a penalty that trades strict constraint satisfaction against the size of that relaxation. An impedance parameter controls where on the spectrum between “perfectly hard” and “perfectly soft” the contact sits. At one extreme the constraint is effectively rigid; at the other it is barely enforced.

第一，MuJoCo 不坚持精确的互补性。它引入一个松弛变量和一个惩罚项，在严格满足约束与松弛量大小之间做权衡。阻抗参数控制接触落在“完全刚硬”与“完全柔软”这一谱系上的位置。一端是约束实际上表现为刚性，另一端是约束几乎不被强制。

The practical face of this parameter in the XML is the pair solref and solimp. solref sets the reference acceleration — a time constant and a damping ratio, or, if negative, an explicit stiffness and damping. solimp shapes the impedance curve between its minimum and maximum values.

这个参数在 XML 中的实际面目是 solref 与 solimp 这一对。solref 设定参考加速度——一个时间常数和一个阻尼比，若取负值则是显式的刚度与阻尼。solimp 则描述阻抗曲线在其最小值与最大值之间的形状。

```xml
<geom type="box" size="0.1 0.1 0.1" solref="0.02 1" solimp="0.9 0.95 0.001 0.5 2"/>
```

#### 11.2 · Reference acceleration as a spring-damper / 把参考加速度看作弹簧-阻尼器

The relaxed problem has an illuminating physical reading. The solved contact force behaves as if a virtual spring-damper pair were attached to each contact. In the normal direction the pair is a spring plus a damper, so penetration produces a restoring force. In the tangential (frictional) directions there is only a damper, proportional to sliding speed. This asymmetry is the origin of both the model’s robustness and its most annoying artefact, which we meet next.

松弛后的问题有一个很有启发性的物理解读。求出的接触力表现得就像每个接触上都连着一对虚拟的弹簧-阻尼器。在法向上，这一对是弹簧加阻尼器，所以穿透会产生回复力。在切向（摩擦）方向上只有阻尼器，且与滑动速度成正比。这种不对称既是该模型鲁棒性的来源，也是它最恼人的副作用的来源——下一节就会遇到。

#### 11.3 · Frictional drift / 摩擦漂移

Because tangential resistance is a damper rather than a spring, a constant sideways force can always be balanced only by some sliding speed. In other words, a grasped object creeps, no matter how large the friction coefficient or the normal force. The drift is slower with greater impedance, but it never enters. This is why pick-and-place tasks in MuJoCo are harder than they look, and why the engine ships a post-processing “noslip” solver that adds a corrective pass to remove residual tangential velocity.

由于切向阻力是阻尼器而非弹簧，恒定的侧向力只能靠某个滑动速度来平衡。换句话说，被抓取的物体会蠕移，无论摩擦系数或法向力多大。阻抗越大漂移越慢，但它永远不会消失。这就是为什么在 MuJoCo 里做抓取放置任务比看起来更难，也是为什么引擎附带一个后处理的 noslip 求解器——它增加一遍修正，去掉残余的切向速度。

```xml
<option noslip_iterations="5" noslip_tolerance="1e-6"/>
```

> **When to trust the noslip solver**
>
> It is a correction, not a physical model. Use it for grasping demonstrations where drift would be distracting, but do not rely on it to make an ill-tuned contact model behave.
>
> **什么时候可以信任 noslip 求解器**
>
> 它是一种修正，不是物理模型。可以用在漂移会分散注意力的抓取演示里，但不要指望靠它让一个调得糟糕的接触模型变正常。

#### 11.4 · Force before touching / 接触之前的力

A subtler consequence: because the normal direction already carries a damper, a fast-approaching body can experience a repulsive force slightly before it penetrates, when its velocity term outweighs the spring term. Zero-crossing detection of the surface is therefore unnecessary, which avoids switch-like discontinuities — but it means “contact force” and “touching” are not exactly the same event.

还有一个更微妙的结果：由于法向已经带了阻尼器，快速接近的物体在真正穿透之前就可能感受到排斥力——此时它的速度项压过了弹簧项。因此不需要对角面做零穿越检测，从而避免了开关式的间断——但这也意味着“接触力”与“发生接触”并不是完全同一件事。

### 12 · Solver Settings and Contact Tuning / 求解器设置与接触调参

This chapter is a practical checklist. When a simulation looks wrong, the fault is usually in one of four places: stiffness, friction geometry, timestep, or the solver budget.

本章是一份实用检查清单。当仿真看起来不对时，问题通常出在四个地方之一：刚度、摩擦几何、时间步，或者求解器预算。

#### 12.1 · Friction geometry: condim and cone / 摩擦几何：condim 与 cone

condim decides how many force components a contact carries. cone decides how friction is approximated. Together they are the single biggest lever on contact realism and cost.

condim 决定一个接触携带多少个力的分量。cone 决定摩擦如何被近似。两者合起来是影响接触真实感与开销的最大单一杠杆。

| Setting | Meaning | Use |
| --- | --- | --- |
| `condim = 1` | Normal only, no friction | Idealised pushers, cheap contacts |
| `condim = 3` | Normal + two sliding frictions | Default; most robots |
| `condim = 4` | Adds torsional friction | Objects that resist spinning in place |
| `condim = 6` | Adds rolling friction | Balls, wheels that should roll to rest |
| `cone = pyramidal` | Approximates the cone by a pyramid | Faster, default |
| `cone = elliptic` | True second-order cone | More isotropic friction |

| 设置 | 含义 | 用途 |
| --- | --- | --- |
| `condim = 1` | 仅法向，无摩擦 | 理想化的推动器、低开销接触 |
| `condim = 3` | 法向 + 两个滑动摩擦 | 默认值；大多数机器人 |
| `condim = 4` | 增加扭转摩擦 | 需要抵抗原地自转的物体 |
| `condim = 6` | 增加滚动摩擦 | 球、应当滚到静止的轮子 |
| `cone = pyramidal` | 用棱锥近似摩擦锥 | 更快，默认值 |
| `cone = elliptic` | 真正的二阶锥 | 更各向同性的摩擦 |

The essay makes the subtle point that the two cone models differ not only in shape but in the stiffness they induce. A pyramidal cone is a sum of half-space penalties, so its force can point in directions the true cone would forbid. An elliptic cone preserves the correct radial structure. If friction directionality matters, prefer elliptic.

那篇长文提出了一个微妙之处：两种锥模型的差别不仅在于形状，还在于它们所诱导的刚度。棱锥是若干半空间惩罚项之和，因此它的力可能指向真实摩擦锥所禁止的方向。椭锥则保持了正确的径向结构。如果摩擦的方向性很重要，优先选 elliptic。

```xml
<option cone="elliptic"/>
<geom type="sphere" size="0.05" condim="6" friction="1.0 0.02 0.001"/>
```

#### 12.2 · Contact stiffness and damping / 接触刚度与阻尼

Stiff contacts are accurate but can chatter; soft contacts are stable but spongy. The time constant in solref is the analogue of a spring’s period: smaller means stiffer. A sane starting point is a time constant near the timestep times a few, and a damping ratio near one for critically damped contact.

刚硬的接触精确但可能颤振；柔软的接触稳定但有海绵感。solref 中的时间常数相当于弹簧的周期：越小越刚硬。一个合理的起点是让时间常数取时间步的几倍，并让阻尼比接近 1，以获得临界阻尼的接触。

| Symptom | Likely cause | First remedy |
| --- | --- | --- |
| Objects sink visibly | Contact too soft | Lower `solref` time constant |
| Jitter at rest | Under-damped contact | Raise damping ratio / lower timestep |
| Explosive separation | Over-stiff with large step | Halve timestep, or soften |
| Endless sliding | Tangential damper drift | Raise `solimp`, enable noslip |
| Tunnelling through walls | Fast body, big timestep | Smaller timestep, thicker geom |

| 症状 | 可能原因 | 首要对策 |
| --- | --- | --- |
| 物体明显下陷 | 接触太软 | 调小 `solref` 时间常数 |
| 静止时抖动 | 接触欠阻尼 | 提高阻尼比／减小时间步 |
| 分离时爆开 | 刚度过高且时间步过大 | 把时间步减半，或软化 |
| 无休止地滑动 | 切向阻尼器导致的漂移 | 提高 `solimp`，启用 noslip |
| 穿过墙壁 | 物体很快、时间步很大 | 减小时间步，加厚 geom |

#### 12.3 · The solver budget / 求解器预算

MuJoCo’s default solver in 3.x is Newton, a fast and accurate choice for most scenes. The older projected Gauss-Seidel (PGS) and conjugate-gradient (CG) solvers remain available. Solver iterations and tolerance bound how well the optimum is reached; too few iterations shows up as persistent penetration or a soft feel under load.

MuJoCo 3.x 的默认求解器是 Newton，对大多数场景而言既快又准。较早的投影 Gauss-Seidel（PGS）和共轭梯度（CG）求解器仍然可用。求解器迭代次数和容差决定最优解被逼近的程度；迭代太少会表现为持续的穿透，或加载时的手感偏软。

```xml
<option solver="Newton" iterations="100" tolerance="1e-10"/>
```

Measure before you tune. data.ncon tells you how many contacts are active; data.solver_niter tells you how many iterations the last solve took. A sudden jump in either is the first clue that a model has become needlessly stiff or self-colliding.

先测量再调参。data.ncon 告诉你当前有多少个激活的接触；data.solver_niter 告诉你上一次求解用了多少次迭代。两者中任何一个突然跳升，都是模型变得不必要地刚硬或发生自碰撞的第一线索。

## Part IV · Programming MuJoCo / MuJoCo 编程

### 13 · The Python API / Python API

The Python bindings are thin, typed wrappers over the C API. Learn six objects and you can do almost anything: MjModel, MjData, MjOption, the free functions mj_step, mj_forward and mj_inverse, the Renderer, and the viewer.

Python 绑定是 C API 之上的薄薄一层、带类型的封装。掌握六个对象，几乎什么都能做：MjModel、MjData、MjOption，自由函数 mj_step、mj_forward 和 mj_inverse，以及 Renderer 和 viewer。

#### 13.1 · Loading, resetting, and keyframes / 加载、重置与关键帧

A model can be loaded from a file or a string. A data object is then created against it. Resetting restores the default pose; keyframes are named states you can jump to, which is invaluable for reproducible experiments and for hand-tuned starting poses.

模型可以从文件或字符串加载。然后就基于它创建 data 对象。重置会恢复默认姿态；keyframe 是你可以跳转到的具名状态，对可复现的实验和手工调好的初始姿态都非常宝贵。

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

#### 13.2 · A clean simulation skeleton / 一个干净的仿真骨架

Most scripts share one shape: build, reset, then loop with a fixed control rate and a frame skip. Keeping control and physics rates separate makes the code portable to real hardware, where the controller runs far slower than the physics can.

大多数脚本都有同一个形状：构建、重置，然后以固定的控制频率和跳帧来循环。把控制频率与物理频率分开，能让代码便于移植到真实硬件——在硬件上，控制器运行得远比物理可能的速度要慢。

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

#### 13.3 · Reading and writing the state safely / 安全地读写状态

Direct writes to qpos and qvel are allowed but must be followed by mj_forward if you want derived quantities. A common mistake is to set qpos, read a sensor immediately, and get stale data. The fix is one extra call.

允许直接写 qpos 和 qvel，但如果你需要派生量，就必须随后调用 mj_forward。常见错误是设好 qpos 后立刻读传感器，得到的是过期数据。修法只需多一次调用。

```python
data.qpos[0] = 0.3
data.qvel[:] = 0.0
mujoco.mj_forward(model, data)         # now sensors are valid
```

### 14 · Rendering and Visualisation / 渲染与可视化

There are two rendering paths: the interactive viewer for exploration, and the offscreen Renderer for data. Both share the same scene description, so what you see in the window is what you can save to an image.

有两条渲染路径：用于探索的交互式查看器，以及用于生成数据的离屏 Renderer。两者共享同一份场景描述，所以你在窗口里看到的，就是你能存成图像的东西。

#### 14.1 · The passive viewer / 被动查看器

launch_passive returns a handle that you must call sync() on after each physics update. It is safe to run the physics loop in the main thread; the viewer renders in its own. If you need a tighter loop, launch the viewer with a separate thread and drive physics yourself, or use launch() which blocks.

launch_passive 返回一个句柄，每次物理更新后你必须对它调用 sync()。把物理循环放在主线程是安全的；查看器在它自己的线程里渲染。如果你需要更紧凑的循环，可以用独立线程启动查看器并自己驱动物理，或者使用会阻塞的 launch()。

```python
with mujoco.viewer.launch_passive(model, data) as v:
    while v.is_running():
        mujoco.mj_step(model, data)
        v.sync()
```

#### 14.2 · Offscreen rendering / 离屏渲染

For datasets and videos, create a Renderer, point it at the data, and pull pixels. Set MUJOCO_GL to egl on headless Linux so OpenGL works without a display.

要生成数据集和视频时，创建一个 Renderer，让它指向 data，然后取出像素。在无头 Linux 上把 MUJOCO_GL 设为 egl，这样 OpenGL 在没有显示器的情况下也能工作。

```python
import mujoco, os
os.environ.setdefault("MUJOCO_GL", "egl")

renderer = mujoco.Renderer(model, height=480, width=640)
renderer.update_scene(data, camera="track")
img = renderer.render()            # HxWx3 uint8 numpy array
```

Named cameras are declared in the model with a camera element. Tracking a body is a matter of aiming the camera at it, or of attaching the camera to a site on that body.

具名相机在模型里用 camera 元素声明。想跟踪某个 body，只需把相机对准它，或者把相机挂到该 body 上的某个 site 上。

### 15 · Inverse Dynamics and Control / 逆动力学与控制

Forward dynamics asks “given torques, what accelerates?”. Inverse dynamics asks the reverse: “to realise this trajectory, what torques are needed?”. MuJoCo computes it with mj_inverse, filling data.qfrc_inverse.

正动力学问的是“给定力矩，会产生什么加速度？”。逆动力学问的是反过来的问题：“要实现这条轨迹，需要什么力矩？”。MuJoCo 用 mj_inverse 计算它，结果填入 data.qfrc_inverse。

```python
mujoco.mj_inverse(model, data)
tau = data.qfrc_inverse        # required joint torques
```

This is the engine behind computed-torque control, trajectory optimisation, and system identification. The soft-contact model is what makes it pleasant: because contact is differentiable, the inverse problem is well posed even when the robot is touching something, which is not true for hard-contact solvers.

它是计算力矩控制、轨迹优化和系统辨识背后的引擎。让这件事变得愉快的是软接触模型：因为接触可微，即使机器人正在接触某物，逆问题也是适定的，而这对硬接触求解器并不成立。

#### 15.1 · Computed torque in one page / 一页讲完计算力矩控制

Given a desired acceleration, cancel the nonlinear terms and add a PD correction. In simulation you can read the bias forces directly, then command the resulting joint torques through motor actuators.

给定期望加速度，先抵消非线性项，再加上 PD 修正。在仿真中你可以直接读取偏置力，然后通过 motor 执行器把算出的关节力矩下发出去。

```python
data.qacc[:] = qacc_des + kp * (q_des - data.qpos) - kd * data.qvel
mujoco.mj_inverse(model, data)
data.ctrl[:] = data.qfrc_inverse
```

### 16 · Reinforcement Learning / 强化学习

MuJoCo is the substrate under most modern continuous-control benchmarks. Wrapping it in the Gymnasium interface is straightforward and worth doing once, carefully, because subtle choices here — observation scaling, control frequency, termination — dominate learning curves.

MuJoCo 是大多数现代连续控制基准的底座。把它包成 Gymnasium 接口很直接，而且值得认真地做一次，因为这里的一些微妙选择——观测缩放、控制频率、终止条件——会主导学习曲线。

#### 16.1 · A minimal environment / 一个最小环境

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

#### 16.2 · Choices that decide success / 决定成败的几项选择

- Control frequency: act at 20–50 Hz, simulate at 200–1000 Hz. Too fast an action rate wastes samples.
- Action bounds: always clip to the actuator’s ctrlrange; unclipped actions cause saturation surprises.
- Observation scaling: normalise to roughly unit variance; raw radians and metres rarely play well together.
- Termination: end episodes on task success and on unrecoverable states, not only on a time limit.
- Domain randomisation: jitter masses, frictions and gains so the policy is not brittle.

- 控制频率：以 20–50 Hz 动作，以 200–1000 Hz 仿真。动作频率过快会浪费样本。
- 动作边界：始终按执行器的 ctrlrange 做截断；不截断的动作会带来饱和式的意外。
- 观测缩放：归一化到大致单位方差；原始的弧度和米很少能和谐共处。
- 终止条件：在任务成功时和进入不可恢复状态时结束回合，而不只是在时间上限时结束。
- 域随机化：对质量、摩擦和增益做扰动，这样策略才不会脆弱。

Because MjData is cheap to allocate, a vectorised environment can hold many data objects against one model and step them independently, which is precisely how GPU-free parallel rollouts are done in pure Python.

由于 MjData 分配开销很低，一个向量化环境可以针对一个模型持有许多 data 对象并独立步进它们——纯 Python 中不用 GPU 的并行 rollout 正是这么做的。

## Part V · Putting It Together / 综合实战

### 17 · Worked Example: A Two-Joint Planar Arm / 完整实例：两关节平面机械臂

This chapter assembles everything into one runnable model that also demonstrates the drift phenomenon from Chapter 11. The robot is a two-link arm confined to a horizontal plane, so gravity does nothing; its base is fixed at the origin; and a plane sits at y = −1.6 so the tip can press against it. Each joint has a PD controller, the first sweeping while the second holds.

本章把前面的一切组装成一个可运行的模型，它同时也演示了第 11 章中的漂移现象。这个机器人是一个被限制在水平平面内的两连杆臂，因此重力不起作用；基座固定在原点；在 y = −1.6 处放着一个平面，好让末端能压在上面。每个关节都有一个 PD 控制器，第一个来回扫动，第二个保持不动。

#### 17.1 · The model / 模型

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

#### 17.2 · Driving it with PD control / 用 PD 控制驱动它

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

先用摩擦 0.5、默认阻抗跑一次，再改用摩擦 1.0 或更高的 solimp 最大值跑一次。末端应该会压在平面上，并在恒定的侧向指令下沿着平面蠕移。把摩擦系数加倍会让蠕移变慢，但永远不会让它停止——这直接证明切向接触是阻尼器而不是弹簧。启用 noslip（第 11.3 节）会消除残余速度，蠕移随之消失，代价是接触的物理性变差。

> **What to observe**
>
> Turn on the contact-force visualisation in the viewer. You will see the normal force appear before the tip visually touches, because the damping term leads the spring term on approach. That is Chapter 11.4 in front of your eyes.
>
> **该观察什么**
>
> 在查看器里打开接触力可视化。你会看到法向力在末端视觉上接触之前就出现了，因为接近时阻尼项先于弹簧项起作用。那就是活生生摆在你眼前的第 11.4 节。

### 18 · Debugging and Performance / 调试与性能

A short, ordered checklist handles the overwhelming majority of problems.

一份简短、有顺序的检查清单能解决绝大多数问题。

#### 18.1 · If it explodes at t = 0 / 如果它在 t = 0 就炸开

- Interpenetrating geoms at the initial pose: offset the bodies or fix contype/conaffinity.
- A gigantic default inertia from a mis-scaled visual mesh: set mass and inertia explicitly.
- Too large a timestep for very stiff actuators: halve it and switch to implicitfast.
- Degenerate mass matrix from a body with no mass: give every dynamic body inertia.

- 初始姿态下 geom 互相穿插：把 body 挪开，或者修好 contype/conaffinity。
- 缩放错误的可视 mesh 产生了巨大的默认惯量：显式设置质量和惯量。
- 对非常刚硬的执行器来说时间步太大：把它减半，并切换到 implicitfast。
- 没有质量的 body 导致质量矩阵退化：给每个动态 body 都配上惯量。

#### 18.2 · If it is slow / 如果它很慢

- Reduce solver iterations only after checking accuracy; usually the timestep is the bigger lever.
- Replace mesh collisions with primitives wherever possible.
- Cull contacts with contype/conaffinity instead of letting the solver discard them.
- Batch parallel rollouts by reusing one model and many data objects.

- 只有在检查过精度之后才减少求解器迭代次数；通常时间步是更大的杠杆。
- 尽可能用基本体替换 mesh 碰撞。
- 用 contype/conaffinity 提前剔除接触，而不是让求解器去丢弃它们。
- 通过复用一个模型和多个 data 对象来批量并行 rollout。

#### 18.3 · If it is wrong / 如果它是错的

When numbers do not match intuition, step once with mj_step and inspect the state stage by stage. Check that qpos has the units you think it has, that the actuator actually drives the joint you mean, and that the sensor address you read belongs to the sensor you named. Nine times out of ten the bug is a unit, a name, or an index.

当数字与直觉不符时，用 mj_step 走一步，然后逐个阶段检查状态。确认 qpos 的单位是你以为的单位，确认执行器驱动的确实是你想驱动的那个关节，确认你读取的传感器地址属于你命名的那个传感器。十次里有九次，bug 出在单位、名称或索引上。

```python
mujoco.mj_forward(m, d)
print("ncon", d.ncon, "niter", d.solver_niter)
print("qpos", d.qpos)
print("ctrl", d.ctrl)
```

## Appendices / 附录

### Appendix A · MJCF Quick Reference / 附录 A · MJCF 速查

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

| 元素 | 用途 |
| --- | --- |
| `mujoco` | 根元素；包含 compiler、option、asset、worldbody、actuator、sensor |
| `compiler` | 单位（angle、coordinate）、mesh 设置、惯量规则 |
| `option` | timestep、gravity、integrator、solver、cone、noslip |
| `worldbody` | body 的运动学树 |
| `body` | 刚体；pos、quat 及子元素 |
| `joint` | hinge、slide、ball、free；axis、range、damping、armature |
| `geom` | 碰撞/可视形状；type、size、mass、friction、condim、contype |
| `site` | 无质量的坐标系，用于传感器、相机和焊接 |
| `inertial` | 显式的质量和对角惯量 |
| `actuator` | motor、position、velocity、general、damper |
| `sensor` | jointpos、framepos、touch、gyro、accelerometer、rangefinder |
| `equality` | weld、connect、joint、tendon 约束 |
| `contact` | exclude 与 pair 的覆盖设置 |
| `keyframe` | 用于重置的具名 qpos/ctrl 状态 |
| `default` | 用于复用的属性类 |
| `include` | 拼接另一个 XML 文件 |

#### A.1 · Common attributes at a glance / 常用属性一览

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

| 属性 | 所在元素 | 含义 |
| --- | --- | --- |
| `pos` | body, geom, site | 相对于父坐标系的位置 |
| `quat` | body | 用单位四元数表示姿态（w x y z） |
| `euler` | body | 用欧拉角表示姿态；单位由 compiler 决定 |
| `axis` | joint | body 坐标系中的 hinge/slide 轴 |
| `range` | joint | 下限与上限 |
| `damping` | joint | 关节粘性阻尼 |
| `friction` | geom | 滑动、扭转、滚动摩擦系数 |
| `condim` | geom | 接触维度（1、3、4、6） |
| `solref` | geom | 接触参考加速度 |
| `solimp` | geom | 接触阻抗曲线 |

### Appendix B · Python API Cheat Sheet / 附录 B · Python API 速查表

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

| 调用 | 作用 |
| --- | --- |
| `MjModel.from_xml_path` / `_string` | 编译模型 |
| `MjData(model)` | 分配状态和临时空间 |
| `mj_step(m, d)` | 推进一个时间步 |
| `mj_forward(m, d)` | 只重新计算派生量 |
| `mj_inverse(m, d)` | 逆动力学，结果写入 `qfrc_inverse` |
| `mj_resetData` / `mj_resetDataKeyframe` | 重置到默认状态或某个关键帧 |
| `mj_id2name(m, obj, id)` | 解析对象名称 |
| `Renderer(m, h, w)` | 离屏渲染器 |
| `viewer.launch_passive(m, d)` | 交互式查看器句柄 |
| `data.ncon` / `data.solver_niter` | 接触与求解器的诊断信息 |

Objects are indexed in the order they appear in the XML. When you need a handle repeatedly, resolve the id once at startup rather than searching by name inside the loop.

对象的索引顺序与它们在 XML 中出现的顺序一致。如果某个句柄要反复使用，就在启动时解析一次 id，而不是在循环内部按名称搜索。

### Appendix C · Glossary / 附录 C · 术语表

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

| 术语 | 含义 |
| --- | --- |
| `nq` / `nv` / `nu` | 位置、速度与控制的维度 |
| free joint | 六自由度浮动基座，以 7 个位置 + 6 个速度保存 |
| LCP | 线性互补性问题；硬接触的表述形式 |
| Gauss principle | 动力学的“最小约束”刻画 |
| cone projection | 把向量映射到摩擦锥上 |
| impedance | 软约束被强制的刚硬程度 |
| `solref` / `solimp` | 塑造接触软硬程度的 XML 参数 |
| noslip | 消除切向漂移的后处理求解器 |
| `condim` | 一个接触处力分量的个数 |
| mocap | 由外部输入驱动的动捕 body |

### Appendix D · Further Reading / 附录 D · 延伸阅读

- E. Todorov, T. Erez, Y. Tassa, “MuJoCo: A Physics Engine for Model-Based Control”, IROS 2012.
- MuJoCo Documentation, Modelling and Computation chapters (official reference).

- E. Todorov, T. Erez, Y. Tassa, “MuJoCo: A Physics Engine for Model-Based Control”, IROS 2012.
- MuJoCo 官方文档的 Modelling 与 Computation 章节（官方参考）。

- K. Lynch and F. Park, Modern Robotics, Cambridge University Press, 2017.
- S. Boyd and L. Vandenberghe, Convex Optimization, Cambridge University Press, 2004.
- R. Cottle, J.-S. Pang, R. Stone, The Linear Complementarity Problem, SIAM, 2009.
- “A Journey to MuJoCo Simulations”, the essay that inspired Parts I and III of this guide.

- K. Lynch and F. Park, Modern Robotics, Cambridge University Press, 2017.
- S. Boyd and L. Vandenberghe, Convex Optimization, Cambridge University Press, 2004.
- R. Cottle, J.-S. Pang, R. Stone, The Linear Complementarity Problem, SIAM, 2009.
- “A Journey to MuJoCo Simulations”，即启发本书第一部分和第三部分的那篇长文。

Where the official documentation and this guide disagree, trust the documentation for exact attribute semantics and trust this guide for intuition and workflow. The two are meant to be read together: this book tells you why, the documentation tells you exactly what.

当官方文档与本书不一致时，精确的属性语义以文档为准，直觉与工作流以本书为准。两者本就应当一起读：本书告诉你为什么，文档告诉你究竟是什么。
