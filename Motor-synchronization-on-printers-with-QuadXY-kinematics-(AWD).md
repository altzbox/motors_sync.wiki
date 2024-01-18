The script adjusts the position of the shaft on the X1/Y1 motor and uses an accelerometer to measure "impacts" when X/Y motor activated.

1. Installing the script on a host with Klipper:  
Create a directory:  
`mkdir scripts`  
Copy the script files [motors_sync.py](https://github.com/altzbox/motors_sync/blob/main/motors_sync.py) and [motors_sync.sh](https://github.com/altzbox/motors_sync/blob/main/motors_sync.sh) into this directory.  
In the motors_sync.py file in line 8 `return np.sqrt(accel_x**2 + accel_y**2 + accel_z**2)` it is necessary to exclude the accelerometer axis perpendicular to the ground in order to reduce the accelerometer noise level. For example, if the Z axis of the accelerometer is perpendicular to the ground, then the line should look like this `return np.sqrt(accel_x**2 + accel_y**2)`.   
Go to the scripts directory:    
`cd scripts`  
Grant execution permissions:  
`chmod +x motors_sync.py`  
`chmod +x motors_sync.sh`  
Install the necessary libraries:  
`pip install subprocess os pandas numpy time`

2. Install the macro in Klipper.  
To run the script from Klipper, you need the G-Code Shell Command Extension, which is installed through KIAUH in the Advanced section.  
Copy the file [motors_sync.cfg](https://github.com/altzbox/motors_sync/blob/main/motors_sync.cfg) to the directory with printer.cfg.  
Add the following line to printer.cfg:  
`[include motors_sync.cfg]`

3. Connect the accelerometer to the print head.  

4. Motor synchronization:  
Run the MOTORS_SYNC macro and wait for the process to complete.

Notes:  

* Synchronization accuracy - 1/16 step.  
* The more desynchronized the motors are, the longer the synchronization takes. In the worst case I spent 4 minutes.
* To reduce the time, it is possible to specify HOLD_CURRENT, increase the timeout, in the print end macro, do not disable all motors with the M84 command, but disable only the Z motors `SET_STEPPER_ENABLE STEPPER=stepper_z ENABLE=0` and the extruder `SET_STEPPER_ENABLE STEPPER=extruder ENABLE=0`, so that at the idle time, the position of the shafts don't change. In this case, re-sync will not be necessary when you start the next print.
* Before turning off the printer, it is recommended to park the print head in the center of the bed. For this, there is a macro MOVE_TO_CENTER.