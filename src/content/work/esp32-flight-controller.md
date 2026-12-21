## Where it came from

On the ISRO challenge drone, our own controller and the Pixhawk's internal loops ended up fighting
each other. This board is the next step: a flight stack built from the PCB up, so every loop on it
is one I wrote.

## What it is

A custom flight-controller PCB built around an **ESP32**, with:

- an **MPU6050** IMU for attitude,
- a **magnetometer** for heading,
- an **optical flow sensor** to measure drift over the ground.

An **extended Kalman filter** fuses the three into one state estimate. Optical flow is what makes
holding position possible without GPS: it sees the ground sliding past, and the filter corrects
for it.

## Result

A **25-minute stable hover in GPS-denied conditions**.

Built during my research internship at the **STARC Lab, IIT Indore** (May–August 2025), under
Prof. Abhirup Datta.

## Presented at NSSS 2026

This controller is part of the work I presented at the **National Space Science Symposium
(NSSS 2026)** as an abstract, a poster and an oral talk: *"Distance-Based Localization using
UWB and Vision-Guided Landing for Autonomous Planetary Rotorcraft"* (A. Chavan, S. Kharwandikar,
H. A. Tanti, A. Datta; STARC Lab, IIT Indore).

It is a UAV for GPS-denied, Mars-like terrain. It works out its position from its distances to
base stations on the ground, which stand in for satellites, with the EKF on this flight controller
estimating position in real time. A Raspberry Pi running OpenCV assesses the terrain and selects the
landing point, and four 1D LiDARs check the surface below.

I was one of 40 students selected nationally to present.
[Poster and abstract](https://drive.google.com/file/d/1LADvWgLKWje0z0jmep-NYoymNqzEFBT2/view?usp=sharing)
