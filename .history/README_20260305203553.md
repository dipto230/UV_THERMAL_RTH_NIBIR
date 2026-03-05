# Thermal-Aware Return-to-Home (RTH) System for UAVs

## Project Overview

This project implements a **Thermal-Aware Return-to-Home (RTH) decision system for Unmanned Aerial Vehicles (UAVs)** using C++.
The system monitors battery parameters such as **voltage, current, and temperature**, estimates usable energy under thermal effects, and determines whether the UAV should:

* Continue normal flight
* Return safely to the home location
* Perform an emergency landing

The project also includes a **console-based simulation environment** that demonstrates the UAV mission behavior and decision-making logic in real time.

This type of system is important in real UAV operations because **battery temperature significantly affects usable energy and flight safety**.

---

## Key Features

* Thermal-aware battery energy estimation
* Intelligent Return-to-Home decision logic
* Emergency landing safety mechanism
* Real-time UAV mission simulation
* Modular C++ architecture
* Clean separation of system components

---

## System Architecture

The project is divided into multiple logical components:

### Battery Module

Handles battery parameters including:

* Voltage
* Temperature
* Energy availability

### Energy Model

Implements a **temperature correction model** that adjusts usable battery energy based on thermal conditions.

### UAV Model

Represents UAV state including:

* Current position
* Home position
* Movement logic

### RTH Decision Engine

Determines whether the UAV should:

* Continue normal flight
* Trigger Return-to-Home
* Initiate emergency landing

### Simulation Visualizer

Runs the mission simulation and displays system status in the terminal.

---

## Project Structure

```
thermal_rth_uav
│
├── include/
│   ├── Battery.h
│   ├── EnergyModel.h
│   ├── RTHDecision.h
│   └── UAV.h
│
├── src/
│   ├── Battery.cpp
│   ├── EnergyModel.cpp
│   ├── RTHDecision.cpp
│   ├── UAV.cpp
│   └── main.cpp
│
├── simulation/
│   └── Visualizer.cpp
│
└── README.md
```

---

## Algorithm Workflow

1. UAV starts normal flight.
2. Battery sensors continuously provide:

   * Voltage
   * Temperature
3. The energy model estimates **usable energy considering thermal effects**.
4. The system calculates **energy required to return home**.
5. Decision logic evaluates:

   * Battery safety
   * Energy feasibility
6. Based on the result:

   * Continue flight
   * Trigger Return-To-Home
   * Execute emergency landing

---

## Requirements

* C++17 compatible compiler
* g++ (MinGW / GCC recommended)
* Windows, Linux, or macOS

---

## Compilation

Use the following command to compile the project:

```
g++ -std=c++17 -Iinclude src/*.cpp simulation/Visualizer.cpp -o uav_sim.exe
```

---

## Running the Simulation

After successful compilation, run the simulator using:

```
.\uav_sim.exe
```

The terminal will display real-time UAV mission updates including:

* UAV position
* Usable battery energy
* Flight mode
* Return-to-home trigger
* Emergency landing conditions

---

## Example Output

```
UAV Position: 100,100
Usable Energy: 82
Normal Flight

UAV Position: 101,101
Usable Energy: 79
Normal Flight

RTH TRIGGERED
Returning Home...
```

---

## Applications

This system can be applied to:

* Autonomous UAV navigation systems
* Battery-aware drone mission planning
* Safety-critical drone operations
* UAV research and simulation platforms

---

## Future Improvements

Possible extensions of this project include:

* Graphical UAV simulator
* Wind-aware flight model
* Battery degradation modeling
* Integration with real UAV flight controllers
* Simulink or ROS integration

---

## Author

Developed as an **Aeronautical Engineering UAV Systems Project** demonstrating intelligent energy-aware flight decision algorithms for autonomous drones.

---
