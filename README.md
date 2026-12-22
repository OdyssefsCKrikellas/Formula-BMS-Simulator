# Formula Accumulator: BMS Simulator

This project was built to explore the fundamental physics and software logic behind a Battery Management System (BMS). Written entirely in bare-metal C using the programming foundations I developed during my first semester studying Computer Engineering, the software is designed to mimic a 1Hz real-time control loop for a high-voltage electric race car. 

It serves as a Software-in-the-Loop (SIL) simulation bridging the gap between basic C programming and real-world electric vehicle telemetry.

## Core Features

* **Real-Time Telemetry Simulation:** Generates dynamic data for a 100-cell accumulator, incorporating stochastic sensor noise to mimic real-world hardware inaccuracies.
* **Dynamic Finite State Machine (FSM):** Implements automated state transitions (`STARTUP`, `IDLE`, `ACTIVE`, `FAULT`) based on insftantaneous current draw and driver load.
* **Realistic EV Physics Engine:** Simulates highly accurate accumulator physics, including voltage sag driven by internal resistance and a 250-Amp total current swing (-200A discharge to +50A regenerative braking).
* **State of Charge (SoC) Tracking:** Utilizes a Coulomb Counting algorithm to calculate battery depletion and charging over time.
* **Hardware Safety Interlocks:** Features a dynamic Regen Limiter to prevent over-voltage spikes when the battery is full, alongside strict fault-trigger limits for Over/Under Voltage, Temperature, and SoC.

## The Physics Engine

Rather than relying on purely random integers, this simulator is built on a realistic physics model that mirrors the behavior of a physical Formula accumulator. 

### 1. The Load Profile
The simulated `pack_current` represents the dynamic demands of a race track. Using a stochastic generator, the current swings between **-200.0A** (representing peak discharge during heavy acceleration) and **+50.0A** (representing regenerative braking). 

[Image of equivalent circuit model for lithium-ion battery]

### 2. Voltage Sag & Internal Resistance Model
Lithium-ion cells experience a temporary voltage drop under heavy load due to their internal resistance. The simulator models this using the following formula:

$$V_{cell} = V_{resting} + (I_{pack} \times R_{internal}) + V_{noise}$$

* **$V_{resting}$**: Calculated dynamically based on the current State of Charge (SoC), ranging from 3.0V (0%) to 4.2V (100%).
* **$I_{pack}$**: The instantaneous current (negative during discharge, which mathematically creates the voltage drop).
* **$R_{internal}$**: Assumed to be $0.002\Omega$

### 3. Coulomb Counting (State of Charge)
The battery's capacity is tracked over time using a Coulomb Counting algorithm. The SoC is continuously updated by integrating the pack current over the elapsed time of each control loop:

$$SoC_{new} = SoC_{old} + \left( \frac{I_{pack} \times \Delta t}{C_{total}} \right) \times 100$$

### 4. The Regen Limiter
To prevent instantaneous voltage spikes from breaching the strict 4.20V safety ceiling, a software interlock is implemented. If the battery is above **90% SoC**, the system automatically rejects regenerative braking current ($+50\text{A}$), forcing the vehicle to coast rather than overcharging the cells.

## System Architecture & Safety Logic

The core logic is governed by a Finite State Machine (FSM) that continuously monitors the simulated telemetry against strict safety envelopes.



### Finite State Machine (FSM)
The BMS operates in one of four distinct states, transitioning dynamically based on current draw and system health:
* **STARTUP:** Initial state. The system boots, initializes the SoC to 90.0% (to allow headroom for initial regenerative braking), and runs preliminary sensor checks.
* **IDLE:** The car is on, but pulling minimal current (>-10.0A). Represents a stationary vehicle powering low-voltage electronics.
* **ACTIVE:** The driver is demanding power or generating regen braking current (<-10.0A or >0.0A).
* **FAULT:** The safety interlock state. If any sensor breaches the safety envelope, the main contactors open, the system halts, and a specific fault code is broadcasted.

### Safety Envelopes
If the real-time simulation breaches any of the following parameters, the FSM instantly snaps to `FAULT` to simulate preventing catastrophic hardware failure:

| Parameter | Safe Operating Range | Fault Trigger | Fault Code |
| :--- | :--- | :--- | :--- |
| **Cell Voltage** | 3.00V - 4.20V | Over-Voltage (>4.20V) | `1` |
| **Cell Voltage** | 3.00V - 4.20V | Under-Voltage (<3.00V) | `2` |
| **Pack Temperature** | 0.0°C - 60.0°C | Over-Temperature (>60.0°C) | `3` |
| **Pack Temperature** | 0.0°C - 60.0°C | Under-Temperature (<0.0°C) | `4` |
| **State of Charge (SoC)** | 5.0% - 100.0% | Dead Battery (<5.0%) | `5` |

## Quick Start & Build Instructions

This project was built with zero external dependencies and can be compiled using any standard C compiler (GCC/Clang). 

### 1. Compile the Simulator
Open your terminal, navigate to the project directory, and run the following command to link and compile the source files:
```bash
gcc main.c bms.c -o bms_sim

./bms_sim.exe
```
