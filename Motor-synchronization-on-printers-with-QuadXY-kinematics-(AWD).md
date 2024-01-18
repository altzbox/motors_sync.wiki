The script adjusts the position of the shaft on the X1/Y1 motor and uses an accelerometer to measure "impacts" when X/Y motor activated.

1. Installing the script on a host with Klipper:  
Create a directory:  
`mkdir scripts`  
Copy the script files [motors_sync.py](https://github.com/altzbox/motors_sync/blob/main/motors_sync.py) and [motors_sync.sh](https://github.com/altzbox/motors_sync/blob/main/motors_sync.sh) into this directory.  
In the motors_sync.py file in line 8 `return np.sqrt(accel_x**2 + accel_y**2 + accel_z**2)` it is necessary to exclude the accelerometer axis perpendicular to the ground in order to reduce the accelerometer noise level. For example, if the Z axis of the accelerometer is perpendicular to the ground, then the line should look like this `return np.sqrt(accel_x**2 + accel_y**2)`.  
On line 10, enter the approximate magnitude with synchronized belts. This will speed up the process.  
 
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
* It is possible to run the macro at the beginning of printing while the bed is heating up. To do this you need to change the pause macro. Example:  
`[gcode_macro PAUSE]`  
`rename_existing: BASE_PAUSE`  
`gcode:`  
    `    {% set sync_motors = params.SYNC_MOTORS|default(0)|int %}`  
    `    {% if sync_motors == 1 %}`   
    `        BASE_PAUSE`  
    `        MOTORS_SYNC`  
    `    {% else %}   `  
    `        Your pause gcode  `  
    `        BASE_PAUSE  `  
    `    {% endif %}`   
And at the beginning of the print start macro, set:  
`M140 S[bed_temperature_initial_layer_single] ;set bed temp`  
`G28`  
`PAUSE SYNC_MOTORS=1`  
`G28`  
`M190 S[bed_temperature_initial_layer_single] ; wait for bed temp to stabilize`  
Do not turn on the hotend heating during synchronization. In my case, when the hotend heating was turned on, the accelerometer noise level increased.