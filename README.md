# Oleksii Kharkov

Senior C++ / Robotics & Autonomous Systems Engineer. PhD in Computer Science.

I build robots from the ground up: the mechanics, the electronics, the STM32 firmware, the control code, the physics engine that simulates them and the reinforcement learning that trains them. Most of it is written from scratch.

Open to relocation or remote work · [LinkedIn](https://www.linkedin.com/in/oleksii-kharkov)

## The robot dog

A 22 kg quadruped I designed and built myself: 12 actuated joints (GIM6010-8 actuators for hips and knees, my own 3D-printed planetary reducers for abduction) and an STM32H743 running a 500 Hz control loop over two CAN buses. In progress: vision and voice dialogue on a Jetson Orin NX.

[![The robot walking](https://img.youtube.com/vi/NN0olZ12tKU/hqdefault.jpg)](https://www.youtube.com/watch?v=NN0olZ12tKU) [![The robot walking](https://img.youtube.com/vi/jNnypOkw2S4/hqdefault.jpg)](https://www.youtube.com/watch?v=jNnypOkw2S4)

In simulation — walking, and PPO training on many robots in parallel:

[![Walking in the simulator](https://img.youtube.com/vi/04PafrVuNVA/hqdefault.jpg)](https://www.youtube.com/watch?v=04PafrVuNVA) [![PPO training](https://img.youtube.com/vi/YWU7nsmcQC0/hqdefault.jpg)](https://www.youtube.com/watch?v=YWU7nsmcQC0)

## Projects

| Repository | What it is |
|---|---|
| [RoboDog_Stm32](https://github.com/ValkaVales/RoboDog_Stm32) | Firmware of the robot dog: leg kinematics, gait generator, calibrations, safety guards, CAN drivers for 12 motors |
| [RoboDog_Sim](https://github.com/ValkaVales/RoboDog_Sim) | PC simulator of the same robot, running the same controller code as the firmware |
| [TestRobotPPO](https://github.com/ValkaVales/TestRobotPPO) | PPO training of a residual policy on top of the gait, on many simulated robots in parallel |
| [ZygoCore](https://github.com/ValkaVales/ZygoCore) | My C++20 core library: math, a physics engine for articulated robots, neural networks, PPO |
| [ZygoGL](https://github.com/ValkaVales/ZygoGL) | Graphics library for the simulations (GLUT) |
| [Stm32_MyLib](https://github.com/ValkaVales/Stm32_MyLib) | My STM32 library: peripherals, displays, sensors, motor drivers |

## Background

- A long career in software development: team lead and server architect at a game studio, then project manager of a 40–70 person game team.
- Control and embedded: PID and Kalman filtering in practice, my own quadcopter flight controller, PCB design.
- Tools I use: C++, Python, STM32 (HAL, FDCAN, DMA), Visual Studio, STM32CubeIDE, Fusion 360, MuJoCo, NVIDIA Isaac, PyTorch.
