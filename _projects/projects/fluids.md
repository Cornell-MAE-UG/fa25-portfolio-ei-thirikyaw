---
layout: project
title: What's Sub? Autonomous Underwater Vehcle Dynamics and Control
fontsize: 10.5 pt
geometry: margin=0.7 in
papersize: letter
pagestyle: empty
image: /assets/images/spaceship-design.jpg
---

# What's Sub? — Autonomous Underwater Vehicle Dynamics and Control

**Course:** MAE 3260 – System Dynamics and Control  
**Institution:** Cornell University  
**Team Members:** Ei Thiri Kyaw, Badia Syed, Suri Skomra, 
Nayana Zachariah, and Catherine Seo

## Project Overview

This project investigates the dynamics and control of a 
six-degree-of-freedom autonomous underwater vehicle (AUV), 
with a particular focus on its yaw motion. Using experimental 
data obtained from the Cornell Autonomous Underwater Vehicle 
Project Team, we developed a mathematical model to characterize 
the vehicle's rotational dynamics and evaluate its heading 
control performance.

![Autonomous Underwater Vehicle](images/auv.jpg)

## Project Objectives

- Develop a mathematical model of the AUV's yaw dynamics.
- Estimate rotational inertia and hydrodynamic damping 
  using experimental data.
- Analyze open-loop stability and frequency response.
- Develop a closed-loop simulation using MATLAB and Simulink.
- Evaluate proportional (P) and proportional-derivative (PD) 
  feedback controllers.
- Compare simulated and experimentally measured yaw responses.

## My Contributions

My primary responsibility was developing the equations of 
motion and creating the Simulink model of the AUV's yaw 
dynamics. I identified the relevant forces and moments acting 
on the vehicle, established modeling assumptions, and applied 
a rotational moment balance to derive the governing 
differential equation.

I also developed a closed-loop simulation incorporating 
rotational inertia, hydrodynamic damping, PD feedback control, 
and feedforward torque. The simulated heading response was 
compared with experimental data to evaluate the mathematical 
model.

## Mathematical Modeling

The six-degree-of-freedom system was simplified by isolating 
its rotation about the vertical axis.

The governing equation of motion is:

$$
I\ddot{\theta}+b\dot{\theta}=\tau(t)
$$

Where:

- $I$ = Effective rotational inertia
- $b$ = Hydrodynamic damping coefficient
- $\theta$ = Yaw angle
- $\dot{\theta}$ = Angular velocity
- $\ddot{\theta}$ = Angular acceleration
- $\tau(t)$ = Applied torque

### Modeling Assumptions

- Yaw motion is decoupled from the other five degrees of freedom.
- Hydrodynamic damping is linearly proportional to angular velocity.
- Rotational inertia and damping coefficients are constant.
- There is no passive hydrostatic restoring torque about the yaw axis.
- External disturbances are neglected in the baseline model.

### Transfer Function

Applying the Laplace transform with zero initial conditions 
gives the open-loop transfer function:

$$
G(s)=\frac{\Theta(s)}{T(s)}
=\frac{1}{Is^2+bs}
$$

Using parameters estimated from experimental data:

$$
G(s)=\frac{1}{13.32s^2+13.92s}
$$

## MATLAB and Simulink Simulation

A closed-loop Simulink model was developed to simulate the 
vehicle's heading response under sinusoidal reference inputs.

![Simulink Model](images/simulink_model.png)

*Figure 1. Closed-loop Simulink model incorporating PD feedback 
control, feedforward torque, rotational inertia, and 
hydrodynamic damping.*

![Experimental Comparison](images/yaw_response.png)

*Figure 2. Comparison of commanded, simulated, and experimentally 
measured yaw angles under a 0.5 Hz sinusoidal heading input.*

## Experimental Data

Experimental yaw data were collected at seven input frequencies:

- 0.100 Hz
- 0.150 Hz
- 0.200 Hz
- 0.300 Hz
- 0.500 Hz
- 0.650 Hz
- 0.900 Hz

These measurements were used to characterize the system's 
frequency response and estimate its physical parameters.

## Results

| Parameter | Estimated Value |
|---|---:|
| Effective rotational inertia | 13.32 kg·m² |
| Hydrodynamic damping coefficient | 13.92 N·m·s/rad |
| Open-loop time constant | 0.957 s |
| Steady-state yaw rate under unit torque | 0.07184 rad/s |
| First open-loop pole | 0 |
| Second open-loop pole | -1.045 |

The open-loop analysis demonstrated that the vehicle lacks 
inherent heading restoration. Although hydrodynamic damping 
reduces angular velocity after the applied torque is removed, 
the vehicle does not return to its original heading.

The PD controller provided a better balance between rise time, 
overshoot, and settling time than the proportional controller.

## Skills and Tools

- MATLAB
- Simulink
- System Dynamics
- Mathematical Modeling
- Ordinary Differential Equations
- Transfer Functions
- State-Space Modeling
- Parameter Estimation
- Frequency Response Analysis
- Feedback Control
- Experimental Data Analysis

## Key Takeaways

Through this project, I learned how a complex physical system 
can be simplified into a mathematical model using reasonable 
engineering assumptions. I gained practical experience in 
deriving equations of motion, developing dynamic simulations, 
and comparing theoretical predictions with experimental data.

This project also strengthened my understanding of how 
physical system parameters influence stability and how 
feedback control can improve the dynamic performance of 
an autonomous vehicle.