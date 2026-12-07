
---
layout: project
title: What's Sub? — Autonomous Underwater Vehicle Dynamics and Control
fontsize: 10.5 pt
geometry: margin=0.7 in
papersize: letter
pagestyle: empty
image: /assets/images/spaceship-design.jpg
---


**Cornell University | MAE 3260 – System Dynamics and Control | Fall 2026**

**Team:** Ei Thiri Kyaw, Badia Syed, Suri Skomra, Nayana Zachariah, and Catherine Seo

## Project Overview

Our team investigated the yaw dynamics of a six-degree-of-freedom autonomous underwater vehicle (AUV) using experimental data from the Cornell University Autonomous Underwater Vehicle Project Team. We developed a mathematical model, estimated physical parameters, analyzed open-loop behavior, and evaluated feedback controllers for heading control.

![Six-degree-of-freedom AUV studied in this project.](images/01-auv.png)

*Figure 1. Six-degree-of-freedom AUV studied in this project.*

## My Contributions

I derived the equations of motion for yaw, identified the relevant forces and moments, established modeling assumptions, and developed a closed-loop MATLAB/Simulink simulation. I compared the simulated heading response with experimental measurements under a sinusoidal reference input.

## Physical System and Modeling Assumptions

The AUV has three translational degrees of freedom (surge, sway, and heave) and three rotational degrees of freedom (roll, pitch, and yaw). We isolated yaw to study heading control.

![AUV prepared for deployment.](images/02-deployment.png)

*Figure 2. AUV prepared for deployment.*

- Thrusters generate torque about the yaw axis.
- Hydrodynamic damping opposes angular velocity and is modeled as linear.
- Effective rotational inertia and damping are constant.
- Weight and buoyancy produce no yaw restoring moment under the assumed conditions.
- External disturbances and coupling with other degrees of freedom are neglected in the baseline model.

## Equations of Motion

Applying a rotational moment balance gives:

$$
\sum M_z = I\ddot{\theta} = \tau(t)-b\dot{\theta}
$$

$$
I\ddot{\theta}+b\dot{\theta}=\tau(t)
$$

| Symbol | Description | Units |
|---|---|---|
| $I$ | Effective rotational inertia | kg·m² |
| $b$ | Hydrodynamic damping coefficient | N·m·s/rad |
| $\theta$ | Heading angle | rad |
| $\dot{\theta}$ | Yaw rate | rad/s |
| $\tau$ | Applied yaw torque | N·m |

Taking the Laplace transform with zero initial conditions yields:

$$
G(s)=\frac{\Theta(s)}{T(s)}=\frac{1}{Is^2+bs}=\frac{1}{13.32s^2+13.92s}
$$

![Conceptual closed-loop yaw control diagram.](images/03-conceptual-control.png)

*Figure 3. Conceptual closed-loop yaw control diagram.*

## Simulink Model and Experimental Comparison

I developed a closed-loop model incorporating proportional-derivative feedback, feedforward torque, actuator gain, rotational inertia, and hydrodynamic damping. The model integrates angular acceleration to obtain yaw rate and heading. The experimental heading is included for comparison.

![Closed-loop Simulink model of AUV yaw dynamics.](images/04-simulink-model.png)

*Figure 4. Closed-loop Simulink model of AUV yaw dynamics.*

![Commanded (yellow), simulated (blue), and measured (orange) heading at 0.5 Hz.](images/05-yaw-comparison.png)

*Figure 5. Commanded (yellow), simulated (blue), and measured (orange) heading at 0.5 Hz.*

Experimental data were collected at 0.100, 0.150, 0.200, 0.300, 0.500, 0.650, and 0.900 Hz. The estimated parameters were:

| Parameter | Value |
|---|---:|
| Effective rotational inertia | 13.32 kg·m² |
| Hydrodynamic damping | 13.92 N·m·s/rad |
| Open-loop time constant | 0.957 s |

## Open-Loop Analysis

The plant has poles at zero and approximately -1.045 per second. Under constant unit torque, yaw rate approaches 0.07184 rad/s while unwrapped heading continues increasing. After torque is removed, damping brings yaw rate to zero, but the vehicle does not return to its original heading.

![Open-loop heading and angular velocity response to a unit step torque.](images/06-open-loop-step.png)

*Figure 6. Open-loop heading and angular velocity response to a unit step torque.*

![Open-loop heading response to a unit torque impulse.](images/07-impulse-response.png)

*Figure 7. Open-loop heading response to a unit torque impulse.*

The open-loop Bode plots show decreasing magnitude and increasing phase lag as frequency increases.

![Open-loop plant magnitude response.](images/08-bode-magnitude.png)

*Figure 8. Open-loop plant magnitude response.*

![Open-loop plant phase response.](images/09-bode-phase.png)

*Figure 9. Open-loop plant phase response.*

## State-Space Model

With states $x_1=\theta$ and $x_2=\dot{\theta}$, the model is:

$$
\dot{x}=\begin{bmatrix}0&1\\0&-b/I\end{bmatrix}x+\begin{bmatrix}0\\1/I\end{bmatrix}\tau
$$

$$
y=\begin{bmatrix}1&0\end{bmatrix}x
$$

## Feedback Controller Design

Our team evaluated proportional and proportional-derivative controllers for a 1-rad heading step. These simplified controllers were studied separately from the experimental tracking simulation.

### Proportional Controller

$$
u=K_p(r-\theta),\qquad G_{CL}(s)=\frac{K_p}{Is^2+bs+K_p}
$$

![Proportional controller with unity negative feedback.](images/10-p-block.png)

*Figure 10. Proportional controller with unity negative feedback.*

![Heading response and control effort with proportional gain 42.](images/11-p-response.png)

*Figure 11. Heading response and control effort with proportional gain 42.*

### Proportional-Derivative Controller

$$
u=K_p(r-\theta)-K_d\dot{\theta}
$$

$$
G_{CL}(s)=\frac{K_p}{Is^2+(b+K_d)s+K_p}
$$

![PD controller with derivative feedback on yaw rate.](images/12-pd-block.png)

*Figure 12. PD controller with derivative feedback on yaw rate.*

![PD heading response and control effort with proportional gain 47 and derivative gain 16.](images/13-pd-response.png)

*Figure 13. PD heading response and control effort with proportional gain 47 and derivative gain 16.*

![PD heading response with proportional gain 42 and derivative gain 31.](images/14-pd-zero-overshoot.png)

*Figure 14. PD heading response with proportional gain 42 and derivative gain 31.*

## Results

| Metric | P | PD | PD (zero overshoot) |
|---|---:|---:|---:|
| Proportional gain | 42 | 47 | 42 |
| Derivative gain | 0 | 16 | 31 |
| Rise time (s) | 0.741 | 0.985 | 1.753 |
| Settling time (s) | 7.572 | 3.162 | 2.960 |
| Overshoot (%) | 38.01 | 9.60 | 0 |
| Steady-state error (rad) | 0 | 0 | 0 |

The PD configuration with gains 47 and 16 reduced overshoot by approximately 74.7% and settling time by 58.2% relative to the P controller, while meeting the team's targets of rise time at most 1 s and overshoot at most 10%. The zero-overshoot configuration had a slower rise time.

*The PD gains in this table follow the plotted simulation results in Figure 13; the report's discussion lists a derivative gain of 17 instead of 16.*

## Key Takeaways

Through this project, I learned how to simplify a complex physical system into a mathematical model using reasonable engineering assumptions. I gained experience deriving equations of motion, implementing dynamic simulations, and comparing model predictions with experimental data. Our analysis demonstrated the importance of feedback control for heading restoration and the trade-off between response speed and overshoot. Future work could incorporate disturbance modeling, actuator constraints, and PID control.

**Tools and skills:** MATLAB, Simulink, system dynamics, rotational mechanics, transfer functions, state-space modeling, parameter estimation, frequency response, and feedback control.

## Full Report

[Read the complete group report (PDF)](final-report.pdf)
