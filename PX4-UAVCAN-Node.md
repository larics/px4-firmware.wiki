1. Subscribed topics
    * sensors_range_flag (from [[sensors_sm | Sensors check state machine]])  
    * sensors_timeout_flag (from [[sensors_sm | Sensors check state machine]])

    * [vehicle_attitude](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_attitude.msg) (from [[ekf2 | Attitude and position estimator]])
    * [vehicle_local_position](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_local_position.msg) (from [[ekf2 | Attitude and position estimator]])
    * [vehicle_global_position](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_global_position.msg) (from [[ekf2 | Attitude and position estimator]])
    * [estimator_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/estimator_status.msg) (from [[ekf2 | Attitude and position estimator]])

    * mm_reference (from [[attitude_controller | Attitude controller]])
    * [mc_att_ctrl_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/mc_att_ctrl_status.msg) (from [[attitude_controller | Attitude controller]])

    * ll_mission_status (from [[controller_sm | Controller state machine]])


2. Published topics
    * [left_gas_motor_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/gas_motor_status.msg)
    * [right_gas_motor_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/gas_motor_status.msg)
    * [back_gas_motor_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/gas_motor_status.msg)
    * [front_gas_motor_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/gas_motor_status.msg)
    * [left_moving_mass_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/moving_mass_status.msg)
    * [right_moving_mass_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/moving_mass_status.msg)
    * [back_moving_mass_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/moving_mass_status.msg)
    * [front_moving_mass_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/moving_mass_status.msg)
    * [left_arm_control_unit_power_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/arm_control_unit_power_status.msg)
    * [right_arm_control_unit_power_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/arm_control_unit_power_status.msg)
    * [back_arm_control_unit_power_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/arm_control_unit_power_status.msg)
    * [front_arm_control_unit_power_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/morus/arm_control_unit_power_status.msg)
    * mission_status

3. Parameters
    
Dynamixel error code:
    * bit 7 - Responding Error - In case that dynamixel doesn't respond within 0.25 seconds, it is set as 1
    * bit 6 - Instruction Error - In case of sending an undefined instruction or delivering the action command without the reg_write command, it is set as 1.
    * bit 5 - Overload Error - When the current load cannot be controlled by the set Torque, it is set as 1
    * bit 4 - Checksum Error - When the Checksum of the transmitted Instruction Packet is incorrect, it is set as 1. 
    * bit 3 - Range Error -	When a command is out of range for use, it is set as 1
    * bit 2 - Overheating Error - When internal temperature of Dynamixel is out of range of operating temperature set in the Control table, it is set as 1
    * bit 1 - Angle Limit Error - When Goal Position is written out of range from CW Angle Limit to CCW Angle Limit, it is set as 1
    * bit 0 - Input Voltage Error - When the applied voltage is out of range of operating voltage set in the control table, it is set as 1
