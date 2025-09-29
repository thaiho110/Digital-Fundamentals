# Digital Fundamentals Project: Traffic Light Control System Simulation

This repository contains the MATLAB Simulink models for the OENG1207 Digital Fundamentals group project. The project involves the design, simulation, and analysis of two types of traffic light control systems.

### Team Members
Phan Trong Nguyen	
Ho Quoc Thai	
Vo Hong Trien	

### Project Overview

This project is divided into two parts, demonstrating an evolution from a simple, fixed-cycle system to a more complex, interactive one.

Part I: Automatic Timed Traffic System: A fully automatic traffic light system that cycles through green, yellow, and red states for both vehicles and pedestrians based on a predefined timer.

Part II: Interactive Traffic System with Pedestrian Button: An enhanced system where the vehicle traffic light remains green by default. The cycle is initiated only when a pedestrian presses a button, allowing for more efficient traffic flow.

### Software Requirements

MATLAB (with the Simulink toolbox)

### Project Description

#### Part I: Automatic Timed Traffic System

##### Objective

To design and simulate a basic, self-contained traffic light system that operates on a fixed 16-second loop, managing both vehicle and pedestrian signals.

##### Design & Logic

The system's logic is built using fundamental digital design blocks in Simulink:

Counter Limited Block: Acts as the system's clock, generating a repeating sequence from 0 to 15 to control the timing of the entire cycle.

Relational Operators (<=, >): These blocks compare the counter's current value to predefined thresholds to determine which light should be active.

Vehicle Green: Active for counts 0-7.

Vehicle Yellow: Active for counts 8-10.

Vehicle Red: Active for counts 11-15.

Logical Operators (AND, OR): Used to combine conditions. An AND gate defines the yellow light's specific time window, while an OR gate ensures the pedestrian red light is active whenever the vehicle light is green or yellow.

#### Part II: Interactive Traffic System with Pedestrian Button

##### Objective

To upgrade the system to be more intelligent and efficient. The traffic light defaults to green for vehicles and only initiates a stop cycle when a pedestrian requests to cross by pressing a button.

##### Design & Logic

This part utilizes a more advanced approach with a state machine, implemented using a Stateflow Chart in Simulink. This is the core of the system.

Slider Switch: Simulates the pedestrian's push-button. Toggling it changes an input variable (buttonpushed) from 0 to 1, triggering the state machine.

Stateflow Chart: Manages the system's logic through three distinct states:

Go (Default State): vgreen (vehicle green) and pred (pedestrian red) are active. The system remains in this state indefinitely until the button is pressed (buttonpushed == 1).

Caution State: Transitions to this state when the button is pressed. vyellow is activated for 3 seconds. The transition is governed by the condition after(3, sec).

Stop State: After the caution period, the system moves here. vred and pgreen are activated for 6 seconds, allowing pedestrians to cross safely.

Automatic Return: After 6 seconds in the Stop state, the system automatically transitions back to the default Go state to allow traffic flow to resume.

