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
* Value: _PLANNING_NONE_, _PLANNING_PATH_
* Path planning mode, if set to NONE then no acceleration control is provided for the movement. In plan mode, open loop control uses a trapezoidal velocity curve and in closed loop a S-type curve is applied.

**PARAM_ENCODER_MODE**
* Access: Read/Write
* Value: _ENCODER_INCREMENTAL_, _ENCODER_ABSOLUTE_, _ENCODER_ABSOLUTE_MULTITURN_
* Encoder type used, INCREMENTAL uses standard AB-quadrature input, ABSOLUTE uses SSC bus to read the absolute value from the encoder (orientation within one full rotation) and ABSOLUTE_MULTITURN is same as ABSOLUTE, but it keeps track on zero crossings so encoder is treated as multiturn encoder.

**PARAM_DRIVER_CONFIG**
* Access: Read/Write
* Value: _DRIVER_2_STEP_, _DRIVER_4_STEP_, _DRIVER_8_STEP_, _DRIVER_16_STEP_
* Microstepping mode for the stepper driver (1/2, 1/4, 1/8, 1/16). This is overridden if hires mode is turned on.

**PARAM_LIMIT_SW_CONFIG**
* Access: Read/Write
* Value: _LIMIT_SWITCH_ENABLED_, _LIMIT_SWITCH_DISABLED_, _LIMIT_SWITCH_INVERTED_
* How limit switches are handled, INVERTED = enabled + polarity is changed 

**PARAM_CONTROL_MODE**
* Access: Read/Write
* Value: _MODE_PID_, _MODE_LQR_
* Control algorithm used in closed loop control. PID is classical 2nd order loop (outer for position and inner for velocity control), LQR is used to velocity as a function of positional error.


**PARAM_POWER_MODE**
* Access: Read/Write
* Value: _POWER_SAVE_, _POWER_ALWAYS_ON_
* How motor power is handled, POWER_SAVE mode reduces motor current when target position is reached. POWER_ALWAYS_ON keeps full braking current on motor coils when motor is still.

**PARAM_SERVO_DEADZONE**
* Access: Read/Write
* Value: unsigned int32
* Servo loop deadzone i.e. how close to the target the servo loop will try to position the motor (if set to too small, there can be unwanted oscillations when trying to reach the target).

**PARAM_POS_TARGET_GAIN**
* Access: Read/Write
* Value: int32, scaled with 10^4
* Overall gain for position loop in PID control mode.

**PARAM_POS_TARGET_P**
* Access: Read/Write
* Value: int32, scaled with 10^4
* P coefficient for position loop in PID control mode.

**PARAM_POS_TARGET_D**
* Access: Read/Write
* Value: int32, scaled with 10^4
* D coefficient for position loop in PID control mode.

**PARAM_V_TARGET_P**
* Access: Read/Write
* Value: int32, scaled with 10^4
* P coefficient for velocity loop in PID control mode.

**PARAM_V_TARGET_D**
* Access: Read/Write
* Value: int32, scaled with 10^4
* D coefficient for position loop in PID control mode.

**PARAM_FREQ_SLEW**
* Access: Read/Write
* Value: int32
* Maximum frequency slew rate for stepper driver.

**PARAM_MOTOR_DIRECTION**
* Access: Read/Write
* Value: -1, 1
* Motor direction compared to the encoder.

**PARAM_ERROR_GAIN**
* Access: Read/Write
* Value: int32, scaled with 10^4
* Position error is scaled with this value before fed into the control loop (same for both PID and LQR).


**PARAM_LQR_K0**
* Access: Read/Write
* Value: int32, scaled with 10^4
* K0 coefficient for the LQR control mode.

**PARAM_LQR_K1**
* Access: Read/Write
* Value: int32, scaled with 10^4
* K1 coefficient for the LQR control mode.

**PARAM_LQR_B1**
* Access: Read/Write
* Value: int32, scaled with 10^4
* B1 coefficient for the LQR control mode.

**PARAM_ENCODER_DIV**
* Access: Read/Write
* Value: int32, scaled with 10^4
* Encoder value is divided with this value before fed to the control loop. Used to match motor resolution with encoder resolution.

**PARAM_FDIR_STEPRATE**
* Access: Read/Write
* Value: int32
* What is the maximum step rate that the motor is allowed to be stationary (discrepancy between driver step rate and velocity determined from the encoder). Used to detect stalls and collisions, if the limit is tripped then FDIR routine is activated.

**PARAM_PROBE_POSITION**
* Access: Read/Write
* Value: int32
* What was the encoder value when limit switch was last time triggered (on rising edge). Limit switch input can be re-purposed as a touch probe input.

**PARAM_FIRMWARE_VER**
* Access: Read
* Value: unsigned int32
* BCD encoded firmware version.


**PARAM_UPTIME**
* Access: Read
* Value: int32
* Milliseconds since last boot.

