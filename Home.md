# Getting Started
Welcome to the ADCSsimulator wiki!
## Setup Panel
Setup panel lets you configure the parameters of your simulation. It allows you to:
* Define the pointing mode
* Toggle torque free environment 
* Tune controller
* Change initial conditions
* Change orbit elements
* Set simulation runtime
* Change S/C bus parameters
* Toggle true states and filtering (using MEKF)

Press "Load Simulink Model" to load in the model. It should open the Simulink file as a new window. Once the model is up, press "Run Simulation" to run the simulation. 


<img src="https://github.com/user-attachments/assets/614a805d-b029-4bb9-812c-20e630b2c8ab" />

Running the simulation takes a _**few minutes**_, grab a beverage of your choice and _please be patient._ 

<img src="https://github.com/user-attachments/assets/a76db970-4ebd-4724-bd94-a0382a516230" />

## Animation Playback
This panel allows you to view the attitude motion of the spacecraft. The vertical scrubber lets you increase/decrease the playback speed. The 'animation time' scrubber lets you scrub through the animation time. The provided plots show:
1. Angular momentum stored in reaction wheels.
2. Roll-Pitch-Yaw (RPY) pointing error angles.
3. Angular velocity of the spacecraft body.
4. Spacecraft attitude in RPY angles.
5. Command magnetic moment for torque rods.

<img src="https://github.com/user-attachments/assets/dcd138a6-205a-47ee-aa18-2e75454aecc8" />



