# EXPERIMENT 7: Blood Pressure Regulation Models
# AIM:
To simulate simplified negative-feedback regulation of blood pressure and study disturbance rejection. 
# INPUT:
No external dataset is required. Inputs are reference BP, initial BP, controller gain, time constant and disturbance.
# THEORY / PRINCIPLE:
A feedback controller compares measured pressure with a desired reference. The controller produces a compensatory signal. A temporary disturbance demonstrates how the closed loop responds and returns toward the reference. 
# PROCESSING FLOWCHART:

<img width="660" height="157" alt="image" src="https://github.com/user-attachments/assets/8a998b70-2614-4202-8ab1-4361daaddff8" />


Figure 7. Processing flow for Blood Pressure Regulation Models.

# PROCEDURE:
1. Set reference and initial pressure.
2. Create a temporary disturbance.
3. Calculate pressure error.
4. Generate a proportional control signal.
5. Simulate the physiological plant.
6. Plot reference and controlled pressure.
7. Compare several controller gains.
