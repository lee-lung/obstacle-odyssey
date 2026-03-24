# ObstacleOdyssey
> Interactive self-driving car simulation on FPGA — Bug 2 pathfinding, real-time obstacle avoidance, 320×240 VGA display.

**Platform:** DE1-SoC (Intel Cyclone V FPGA) &nbsp;|&nbsp; **Language:** Verilog &nbsp;|&nbsp; **Tools:** Quartus Prime, ModelSim

🎥 **[Watch Demo](https://www.youtube.com/watch?v=9vhl6w_qnwg)**

---

## Overview

ObstacleOdyssey is a hardware-implemented autonomous vehicle simulation running entirely on the DE1-SoC FPGA. Users place obstacles interactively using the board's switches and keys, and the car navigates itself from a start point to a goal in real time, detecting and avoiding obstacles using a Bug 2-style pathfinding algorithm.

The simulation is rendered as a bird's-eye 2D view on a monitor via VGA, showing the vehicle's live path and decision-making as it happens.

---

## How It Works

The system is built around several cooperating hardware modules driven by a central FSM:

```
┌──────────────────────────────────────────────────────┐
│                    Top-Level FSM                      │
│   IDLE → M_LINE → WALL_FOLLOW → GOAL_REACHED        │
└──────────────┬───────────────────────────────────────┘
               │
   ┌───────────┼───────────┐
   ▼           ▼           ▼
Sensory     Decision    Movement
System       Logic      Executor
```

**FSM State Transition Logic** — defines the car's behaviour across four states: moving along the M-line, wall-following on obstacle contact, checking for M-line re-intercept, and halting at goal.

**Decision Logic** — evaluates the car's current situation each clock cycle to determine which state to transition into.

**Sensory System** — checks for obstacles in all 4 cardinal directions around the car's current cell, feeding live data into the decision logic.

**Movement** — executes position updates by writing new coordinates into the position grid each tick.

---

## Algorithm — Bug 2

```
1. Compute M-line from Start → Goal
2. Move along M-line toward Goal
3. On obstacle contact:
   a. Record hit point H
   b. Wall-follow (right-hand rule)
   c. When M-line re-intercepted closer to Goal than H → resume M-line
4. If H encountered again → no valid path
```

---

## Hardware Architecture

| Module | Function |
|---|---|
| `top.v` | Top-level instantiation, clock/reset, I/O mapping |
| `timing_control.v` | Derives enable signals from CLOCK_50 to control car speed |
| `position_grid.v` | Tracks real-time positions of car, start, goal, and obstacles |
| `fsm.v` | Bug 2 state transition logic |
| `decision_logic.v` | Situation classification feeding into FSM |
| `sensory.v` | 4-directional obstacle proximity detection |
| `movement.v` | Executes car position updates in the grid |
| `vga_controller.v` | 320×240 VGA sync and pixel rendering |

---

## VGA Display

```
■ = Obstacle      · = Free space
S = Start         G = Goal
▶ = Car           ~ = Visited path
```

Rendered at 320×240 resolution. Car position and path history are updated every navigation tick, derived from the 50MHz system clock via timing control logic.

---

## Interactive Controls

| Input | Action |
|---|---|
| Switches | Place / remove obstacles on the grid |
| Keys | Set start and goal positions |
| Reset key | Clear grid and restart simulation |

---

## Results

- Successfully navigates around convex and concave obstacle configurations
- Real-time 320×240 VGA output with stable sync
- Fully synthesized and verified on physical DE1-SoC hardware
- Interactive obstacle placement with no recompilation required

---

## Build & Run

**Requirements:**
- Intel Quartus Prime (Lite or Standard) 18.1+
- DE1-SoC development board
- VGA monitor

**Steps:**
```bash
# 1. Clone the repo
git clone https://github.com/lee-lung/obstacle-odyssey.git
cd obstacle-odyssey

# 2. Open project in Quartus
#    File → Open Project → obstacle_odyssey.qpf

# 3. Compile
#    Processing → Start Compilation

# 4. Program the FPGA
#    Tools → Programmer → Auto Detect → Program/Configure
```

---

## Skills Demonstrated

`Verilog RTL Design` `Finite State Machines` `Bug 2 Pathfinding` `VGA Controller` `FPGA Synthesis` `Hardware Debugging` `Quartus Prime` `ModelSim`

---

## About

Built as a 3-week final project for **ECE241 — Digital Logic Design** at the University of Toronto (Fall 2024). Navigation FSM and pathfinding algorithm implemented independently; VGA rendering pipeline developed in collaboration with a lab partner.

**Author:** Daniel (Lung Shing) Lee · [linkedin.com/in/lee-lung](https://linkedin.com/in/lee-lung) · [daniellee.lovable.app](https://daniellee.lovable.app)
