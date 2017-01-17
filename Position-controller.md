
## Modules

### position_controller
1. Subscribed topics
    * [vision_position_estimate](https://github.com/larics/px4-firmware/blob/morus_master/msg/vision_position_estimate.msg)
    * [vehicle_attitude](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_attitude.msg) (from [[estimator | Attitude and position estimator]])
    * [vehicle_local_position_setpoint](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_local_position_setpoint.msg) (from [[UAVCAN Node | PX4 UAVCAN Node]])
    * ll_mission_status (from [[controller_sm | Controller state machine]])
    * [parameter_update](https://github.com/larics/px4-firmware/blob/morus_master/msg/parameter_update.msg)


2. Published topics
    * [vehicle_attitude_setpoint](https://github.com/larics/px4-firmware/blob/morus_master/msg/vehicle_attitude_setpoint.msg) 
    * gm_setpoint

3. Parameters
    * The list of parameters can be found [here](https://github.com/larics/morus_position_control/blob/master/position_control_params.c)