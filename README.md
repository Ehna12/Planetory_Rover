# Planetary Rover Simulation

## Overview

This project presents a **MATLAB/Simulink-based simulation of a planetary rover** designed to demonstrate autonomous motion, speed control, and coordinated subsystem operation under planetary-terrain conditions.

The simulation is developed as a modular system, where individual control and drive subsystems can be integrated to model the rover's overall behaviour.

## Objectives

* Model the basic dynamics of a planetary rover.
* Simulate rover wheel/drive control.
* Implement speed and motion control using MATLAB/Simulink.
* Study the response of individual subsystems and their integration.
* Provide a foundation for autonomous planetary exploration.

## System Architecture

The rover is divided into functional subsystems such as:

* **Command/Input Subsystem** – provides the desired rover commands.
* **Speed Control** – regulates rover/wheel speed according to the reference input.
* **Motor/Drive Subsystem** – models the actuator and drive mechanism.
* **Feedback Subsystem** – provides measured speed/position information for closed-loop control.
* **Rover Dynamics** – represents the mechanical response of the rover.
* **Integration Layer** – combines the individual subsystems into the complete rover model.

## Tools & Technologies

* MATLAB
* Simulink
* Control System Toolbox
* Simscape/Simscape Electrical (where applicable)
* Git & GitHub for version control

## Simulation Workflow

1. Define the desired rover speed/motion.
2. Pass the reference command to the relevant control subsystem.
3. Generate the required actuator/motor command.
4. Simulate rover dynamics.
5. Obtain the actual rover response.
6. Feed the response back through the feedback subsystem.
7. Compare the actual and desired responses.
8. Evaluate system performance using simulation outputs.

## Expected Outcome

The final integrated model should allow the rover to track the commanded motion with stable and controlled behaviour. The closed-loop system should minimise the difference between the reference and actual rover response.

## Project Structure

```text
Planetary-Rover/
│
├── MATLAB/
│   └── MATLAB scripts and parameters
│
├── Simulink/
│   └── Rover simulation models (.slx)
│
├── Documentation/
│   └── Project documentation and results
│
└── README.md
```

## Future Scope

* Autonomous navigation and path planning
* Terrain modelling and disturbance analysis
* Obstacle detection and avoidance
* Traction/slip modelling
* Energy management
* Sensor fusion
* Advanced control algorithms
* Hardware-in-the-loop implementation

## Contributors

**Team:** The Civic Coders

This project is developed as a simulation-based planetary rover control and modelling project.
