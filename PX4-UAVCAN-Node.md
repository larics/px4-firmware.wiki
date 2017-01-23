
## Modules

### px4_uavcan_node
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
    