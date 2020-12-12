# Set Up
For autopilot we are running [Ardupilot flight stack](https://ardupilot.org/) on Pixhawk 2.
We are using [Mission Planner](https://ardupilot.org/planner/) for Ground Control Station.
> There is another option for ground control station, [QGroundControl](http://qgroundcontrol.com/).

# Quick Start Guide
> It is highly recommended to read the documentations for Ardupilot and be familiar with it. 
> 
> Remember to ALWAYS remove your props during setup!

The following procedure is a general guide for any types of vehicle. 
1. Flash a firmware according to your vehicle type
2. Confirm motors and servos are connected in the correct order and are moving in the right directions
3. Calibrate ESC and servo end points
4. Calibrate compass
5. Calibrate accelerometer
6. Set appropriate flight modes
> You may reverse servo direction from `Config --> Servo Outputs`

Your vehicle should be able to achieve decent position estimate without any error.

# Mission Planner Interface
![Main Page](https://raw.githubusercontent.com/PS9888-2020-Sensors/Documentation/main/Images/Screenshot%202020-12-04%20212110.png)

The main page of Mission Planner is divided into the flight status on the left and the mission status on the right. The left displays all important indicators such as flight mode, GPS accuracy, EKF status, altitude, battery status etc. The right panel shows details such as current position, heading and flight plans.

You may reorganize the quick readout on the bottom left by double clicking it. I personally like to have altitude, ground speed, climb rate, distance to home and GPS HDOP (GPS accuracy) in my quick readout.

On the top left panel, is the HUD (heads up display). It shows the vehicle's heading, roll angle, altitude, climb rate, air speed and ground speed over-layed on top of an artificial horizon. 