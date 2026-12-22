# 4th-Order Control System: Ball & Beam Balancer

A nested closed-loop PID control system built in C++ on Arduino to balance and position a ball along a beam with **±2 cm positioning accuracy**. Developed for Advanced Mechatronics at Santa Clara University.

## Demonstration Videos

- 🎥 **[Watch Closed-Loop Position Tracking Run](media/beam_balancer_run.mp4)** — Demonstrates the ball settling onto target setpoints along the beam using the nested PID controller.
- 🎥 **[Watch External Disturbance Rejection Response](media/system_response_disterbance.mp4)** — Shows the system recovering and re-stabilizing the ball after manual physical disturbances.


---

## System Overview & Control Architecture
Controlling a ball on a beam is an inherently unstable, 4th-order electromechanical system (ball acceleration $\ddot{x}$ depends on beam angle $\theta$, while $\ddot{\theta}$ depends on servo torque). To stabilize the ball at arbitrary setpoints, we implemented a **cascaded (nested) PID architecture**:

- **Outer Loop (Position Control):** Reads ball distance along the beam via a **Time-of-Flight (ToF) sensor** and computes the target beam angle required to eliminate position error.
- **Inner Loop (Beam Angle Control):** Drives a **micro servo actuator** to track the target beam angle rapidly and reject mechanical disturbances.

---

## Hardware & Fabrication
- **Microcontroller:** Arduino (C++ real-time control loop)
- **Sensors:** Time-of-Flight (ToF) distance sensor
- **Actuators:** Micro servo motor
- **Mechanical Structure:** Custom laser-cut linkages and structural beam paired with a 3D-printed counterweight/coin bucket (files located in `hardware/`).

---

## Repository Structure

- **`firmware/`** — Arduino C++ sketches for inner-loop angle tuning and full nested position control.
- **`hardware/`** — Laser-cutting vector files (`.svg`) and 3D-printable parts (`.3mf`).
- **`docs/`** — Final project presentation and system analysis covering transfer function modeling, controller tuning, and validation results.
- **`media/`** — Benchtop testing and disturbance-rejection demonstration videos.

---

## Authors
- **Meshi Shachaf** — [LinkedIn](https://www.linkedin.com/in/meshi-shachaf-mechanical-engineer/) | [GitHub](https://github.com/MeshiShachaf)
- **Daniel E. Licht** (`lichtphyz@gmail.com`)
