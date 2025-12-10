# Experimental Identification of Human Hand Impedance Using a 3-DOF Delta Robot

This repository documents the complete workflow for experimentally identifying human hand impedance using a 3-DOF Delta parallel robot equipped with a six-axis force/torque sensor. The perturbation protocol, data acquisition pipeline, and least-squares estimation framework closely follow the methodology presented in the accompanying conference paper.

## Overview

The goal of this project is to quantify the apparent mechanical impedance of the human hand—effective mass, damping, and stiffness—during direct physical human–robot interaction. A Delta robot generates small sinusoidal perturbations while a participant maintains a firm grasp on the end-effector handle. Interaction forces and robot kinematics are processed to estimate hand dynamic parameters along the x, y, and z Cartesian axes.

## Experimental Setup

<img width="757" height="569" alt="image" src="https://github.com/user-attachments/assets/fff78cf3-5b6c-4458-8357-192aec9ef81d" />

The system consists of:
- A 3-DOF Delta parallel robot with low moving inertia and high rigidity  
- A custom six-axis force/torque sensor installed at the end-effector  
- A 3D-printed handle that ensures consistent grasp geometry  
- Position-based PID control generating bounded sinusoidal motions

The robot executes sub-millimeter perturbations at frequencies between 0.6 and 1.0 Hz. Interaction wrenches are sampled at 20 Hz and synchronized with Cartesian kinematics derived from encoder-based forward kinematics.

## Signal Processing

Force/torque signals undergo:
- Linear calibration and tare compensation  
- Low-pass IIR filtering  
- Reconstruction of equivalent forces at the grasp point using measured moments and the known handle offset  

Robot motion signals (position, velocity, acceleration) are numerically differentiated and time-aligned with wrench data.

## Impedance Identification
<img width="870" height="624" alt="image" src="https://github.com/user-attachments/assets/dd6c40c0-9d2a-4ef0-b9b0-d3d6dfc53b4d" />


Impedance is modeled independently along each axis using a linear mass–damper–spring relationship:

F = M a + B v + K x

A least-squares estimator is applied, incorporating:
- Lag correction to compensate timing mismatch  
- Moment stacking to improve observability in x and y axes  
- Standard error analysis of each identified parameter  

Five repeated trials are conducted, and impedance parameters are averaged across repetitions.

## Results
<img width="897" height="332" alt="image" src="https://github.com/user-attachments/assets/70b7647a-eab6-4bb1-b4b2-f8369f86a10a" />


The identified parameters exhibit clear anisotropic characteristics:

- **Stiffness** is highest along the vertical (z) axis, with values near 986 N/m, and significantly lower in the lateral directions (< 200 N/m).  
- **Damping** also peaks along z, around 32 N·s/m, reflecting posture and preload effects.  
- **Apparent inertia** ranges from approximately 0.1–0.5 kg in-plane to nearly 2 kg along z.  

These magnitudes align with expected biomechanical behavior during small perturbations of a firmly grasped handle.

## Interpretation

The experimental framework provides stable and physically meaningful impedance estimates suitable for informing adaptive admittance control. Although real-time adaptation is not implemented here, the estimated stiffness and damping trends form a reliable foundation for future human-aware robot control strategies.

## Paper

The full conference paper is included in this repository.  
Title: *Experimental Identification of Human Hand Impedance Using a 3-DOF Delta Parallel Robot Equipped with a Six-Axis Force/Torque Sensor*  
Authors: Amirhossein Ehsani et al.  
Conference: ICRoM 2025 (accepted)  


## Summary

This repository presents an end-to-end experimental pipeline for identifying human hand impedance using a Delta-type robot and multi-axis force sensing. It covers robot perturbation control, sensor processing, kinematic derivation, data alignment, least-squares identification, and parameter interpretation, offering a reproducible approach to studying hand dynamics for physical human–robot interaction.

> **Additional Materials**  
> Researchers who require access to source code, experimental datasets, calibration files, or other supplementary materials associated with this study may contact **Amirhossein Ehsani** at **amirhosseinehsani80@gmail.com**. Relevant resources can be provided upon reasonable request for scholarly and research purposes.
