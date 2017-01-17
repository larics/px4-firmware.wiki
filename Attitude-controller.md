
## Modules

### attitude_controller
1. Subscribed topics
    * [vehicle_attitude](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_attitude.msg) (from [[estimator | Attitude and position estimator]])
    * [vehicle_attitude_setpoint](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_attitude_setpoint.msg) (from [[position controller | Position controller]] or [[UAVCAN Node | PX4 UAVCAN Node]])
    * ll_mission_status (from [[controller_sm | Controller state machine]])
    * [parameter_update](https://github.com/larics/px4-firmware/blob/morus_master/msg/parameter_update.msg)


2. Published topics
    * mm_reference
    * [mc_att_ctrl_status](https://github.com/larics/px4-firmware/blob/morus_master/msg/mc_att_ctrl_status.msg)

3. Parameters
    * The list of parameters for position and velocity control can be found [here](https://github.com/larics/morus_attitude_control/blob/master/attitude_control_params.c)