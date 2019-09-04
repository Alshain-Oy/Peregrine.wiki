# Peregrine Motion Controller manual

## Main functions

## Parameters

**PARAM_ENCODER_OUTPUT**
* Access: Read-Only
* Value: int32
* Latest reading from the encoder, it is updated in all operating modes

**PARAM_OPERATING_MODE**
* Access: Read/Write
* Value: _MODE_OPENLOOP_, _MODE_CLOSEDLOOP_
* Operating mode for motion control, either open loop (no encoder feedback) or closed loop (with feedback).

**PARAM_PLANNING_MODE**
* Access: Read/Write
* Value: _MODE_PLAN_NONE_, _MODE_PLAN_PATH_
* Path planning mode, if set to NONE then no acceleration control is provided for the movement. In plan mode, open loop control uses a trapezoidal velocity curve and in closed loop a S-type curve is applied.

**PARAM_ENCODER_MODE**
* Access: Read/Write
* Value: _ENC_INCREMENTAL_, _ENC_ABSOLUTE_, _ENC_ABSOLUTE_MULTI_
* Encoder type used, INCREMENTAL uses standard AB-quadrature input, ABSOLUTE uses SSC bus to read the absolute value from the encoder (orientation within one full rotation) and ABSOLUTE_MULTI is same as ABSOLUTE, but it keeps track on zero crossings so encoder is treated as multiturn encoder.

**PARAM_DRIVER_CONFIG**

**PARAM_LIMIT_SW_CONFIG**

**PARAM_CONTROL_MODE**

**PARAM_POWER_MODE**

**PARAM_SERVO_DEADZONE**

**PARAM_POS_TARGET_GAIN**

**PARAM_POS_TARGET_P**

**PARAM_POS_TARGET_D**

**PARAM_V_TARGET_P**

**PARAM_V_TARGET_D**

**PARAM_FREQ_SLEW**

**PARAM_MOTOR_DIRECTION**

**PARAM_ERROR_GAIN**

**PARAM_LQR_K0**

**PARAM_LQR_K1**

**PARAM_LQR_B1**

**PARAM_ENCODER_DIV**

**PARAM_FDIR_STEPRATE**

**PARAM_PROBE_POSITION**

**PARAM_FIRMWARE_VER**

**PARAM_UPTIME**

