1. Temperature (left and right cylinder)
    * range: [-55, 150]
    * unit: °C
    * type: float
    * frequency: 20 Hz
    * 95°C is ideal operating temp, 120°C is still ok, 145°C is dangerous
2. Choke position
    * range: [0, 1]
    * type: uint8
    * frequency: 20 Hz
    * if choke is open value is set to 1, otherwise is 0
3. Throttle position
    * range: [0, 1]
    * type: float
    * frequency: 20 Hz
4. Fuel level
    * range: [0, 1]
    * type: float32
    * frequency: 20 Hz
5. Throttle and Choke dynamixel error
    * type: uint8
    * frequency: 20 Hz
    * It displays the error status occurred during the operation of Dynamixel. The meaning of each bit is described in the below table.

| Bit        | Name           | Contents  |
| :-------------: |:-------------:| -----|
| 7      | Responding Error | In case that dynamixel doesn't respond within 0.25 seconds, it is set as 1. |
| 6      | Instruction Error      | In case of sending an undefined instruction or delivering the action command without the reg_write command, it is set as 1. |
| 5 | Overload Error      | When the current load cannot be controlled by the set Torque, it is set as 1. |
| 4 | Checksum Error      | When the Checksum of the transmitted Instruction Packet is incorrect, it is set as 1. |
| 3 | Range Error      | When a command is out of range for use, it is set as 1. |
| 2 | Overheating Error      | When internal temperature of Dynamixel is out of range of operating temperature set in the Control table, it is set as 1. |
| 1 | Angle Limit Error      | When Goal Position is written out of range from CW Angle Limit to CCW Angle Limit, it is set as 1. |
| 0 | Input Voltage Error      | When the applied voltage is out of range of operating voltage set in the control table, it is set as 1. |