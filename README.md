# 4th-Order Control System: Ball & Beam Balancer

A nested closed-loop PID control system built in C++ across two Arduino microcontrollers to balance and position a ball along a beam with **±2 cm positioning accuracy**. Developed for Advanced Mechatronics at Santa Clara University.

## Demonstration Videos

- 🎥 **[Watch Closed-Loop Position Tracking Run](media/beam_balancer_run.mp4)** — Demonstrates the ball settling onto target setpoints along the beam using the nested PID controller.
- 🎥 **[Watch External Disturbance Rejection Response](media/system_response_disterbance.mp4)** — Shows the system recovering and re-stabilizing the ball after manual physical disturbances.


---

## System Overview & Control Architecture
Controlling a ball on a beam is an inherently unstable, 4th-order electromechanical system (ball acceleration $\ddot{x}$ depends on beam angle $\theta$, while $\ddot{\theta}$ is driven by shifting a sliding counterweight beneath the beam). To stabilize the ball at arbitrary setpoints, we implemented a **cascaded (nested) PID architecture** across two microcontrollers communicating over serial::

- **Outer Loop — Ball Position Control (Arduino Mega 2560):** Reads ball distance from two **VL53L1X Time-of-Flight (ToF) sensors** mounted at opposite ends of the beam and computes the target beam angle ($\theta_{\text{set}}$) needed to eliminate position error.
- **Inner Loop — Beam Angle Control (Arduino Uno R4 Wi-Fi):** Measures beam tilt via a third upward-facing **VL53L1X ToF sensor** and drives an **SG90 micro servo** coupled to a **rack-and-pinion counterweight** to track the target beam angle and reject mechanical disturbances.

--- 

## Hardware & Fabrication
- **Microcontrollers:** Arduino Mega 2560 (outer position PID loop) + Arduino Uno R4 Wi-Fi (inner angle PID loop)
- **Sensors:** 3× VL53L1X IR Time-of-Flight distance sensors (2× for ball tracking, 1× for beam angle)
- **Actuators:** 1× SG90 micro servo motor (rack-and-pinion counterweight drive) + 2× ERM coin vibration motors (mounted on the beam to reduce static friction/stiction)
- **Mechanical Structure:** Custom laser-cut parallel beam and support arches paired with a 3D-printed rack-and-pinion counterweight assembly (files located in `hardware/`).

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
