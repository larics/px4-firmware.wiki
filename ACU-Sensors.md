1. Temperature sensor

    
    * bit 7 - Responding Error - In case that dynamixel doesn't respond within 0.25 seconds, it is set as 1
    * bit 6 - Instruction Error - In case of sending an undefined instruction or delivering the action command without the reg_write command, it is set as 1.
    * bit 5 - Overload Error - When the current load cannot be controlled by the set Torque, it is set as 1
    * bit 4 - Checksum Error - When the Checksum of the transmitted Instruction Packet is incorrect, it is set as 1. 
    * bit 3 - Range Error -	When a command is out of range for use, it is set as 1
    * bit 2 - Overheating Error - When internal temperature of Dynamixel is out of range of operating temperature set in the Control table, it is set as 1
    * bit 1 - Angle Limit Error - When Goal Position is written out of range from CW Angle Limit to CCW Angle Limit, it is set as 1
    * bit 0 - Input Voltage Error - When the applied voltage is out of range of operating voltage set in the control table, it is set as 1
