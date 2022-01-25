# Control Package
## Introduction
The control package implements feedback control on an endpoint (plant). Users can design a control loop that monitors a process variable (PV) and compares it with a set point (SP), the difference between SP-PV is called the error ans is used to generate a control action in order to reduce this error to zero.
Control loops are usually represented by a diagrammatic style knows as block diagram, in this representation the control loop is broken down into successive blocks or mathematical operations.

## Example
In the following example we define a control loop to control the speed of a motor. The motor has an encoder that reports the position of the motor, to get the speed we need to derive this position. Since measuring the position and deriving it to get the speed introduce some error we want apply a filter to remove that noise. We then calculate our error SP - PV (in this particaular case PV is the speed of the motor) and fee it into our PID. The PID controller does some mathematical magic gives us a value (for example PWM) that we can feed into our endpoint.
An important attribute of the control loop is the frequency at which it runs, basically the higher the frequency the better he control is. That is at each steps of the control loop the resulting error is relatively small hence does not translate into significatant correction.

``` asciidoc

+-------------+            +------------+              +----------+        +----------+
|             |            |            |              |          |        |          |
|   SetPoint  +----------->|   Sum      +------------->|  PID     +------->| Endpoint |
|             |            |            |              |          |        |          |
|             |            |            |              |          |        |          |
+-------------+            +------------+              +----------+        +-----+----+
                                 ^                                               |
                                 |                                               |
                           +-----+------+              +----------+              |
                           |            |              |          |              |
                           |  Filter    |<-------------+ Derive   |<-------------+
                           |            |              |          |
                           |            |              |          |
                           +------------+              +----------+
                           
```

``` json
"control_config": {
          "frequency": 100,
          "blocks": [
            {
              "name": "set_point",
              "type": "constant",
              ....
            },
            {
              "name": "endpoint",
              "type": "endpoint",
              ...
              "depends_on":["PID"]
            },
            {
              "name" : "Filter",
              "type": "filter",
              ...
              },
              "depends_on":["Derivative"]
            },
            {
              "name": "Derivative",
              "type": "derivative",
              ....
              "depends_on":["endpoint"]
            },
            {
              "name": "PID",
              "type": "PID",
              ...
              "depends_on":["Sum"]
            },
            {
              "name": "Sum",
              "type" : "sum",
              ...
              "depends_on":["set_point","Filter"]
            }
          ]
        }
```

## Blocks
Each blocks are configured similarly and have some common fields:
  * `name` name is unique and should be used for dependencies
  * `type` type of the block (see supported blocks)
  * `attributes` attributes of the block
  * `depends_on` list of blocks the block depends on

### Gain
Block gain multiply a signal by the set gain. S_out = S_in * Gain
``` json
{
    "name": "Gain",
    "type": "gain",
    "attributes":{
        "gain":0.00392156862
    },
    "depends_on":["PID"]
}
```

### Constant
Block constant output a constant signal. S_out = Cte
``` json
{
    "name": "SetPoint",
    "type": "constant",
    "attributes":{
        "constant_val": 0.0
    }
}
```
### Endpoint
Endpoint is a special type of block that is used to represent a plant. For now only DC motors with an encoder are supported as an endpoint. The motor\_name attribute is unsued for now and one should pass a Controllable interface when creating the loop.
``` json
{
    "name": "Endpoint",
    "type": "endpoint",
    "attributes":{
    "motor_name":"m-j1"
    },
    "depends_on":[""]
}
```
### PID
PID (or Proportional Derivative Integral) is a widly used method to control a process variable. The PID takes an error which is equal to SP - PV, and calculate a value that can be feed back into the endpoint. 
The mathematical form of a PID is  : u(t) = Kp\*e(t) + Ki\*int(e(t))\*dt + Kd\*(de(t)/dt) where Kp,Ki.Kd are the PID gains e(t) the error at time t and dt the time elsapsed between two succesive steps.
Finding the proper gains for a PID controller can be quite difficult, there are two main approaches that one can use :
1. Manual Tuning
In this case the user tries different gains values and using some visual feedback adjust them until a stable control can be achieve. In most cases this is not a suitable way to estimate gains.
2. System Identification
With System Identification we attempt the find the characteristics of plant and deduce the gains. Our current implementation record the step response of the plant and using the relay method estimate the ultimate gain Ku and osicllation period Tu of the plant.
Several methods to calculate Kp,Ki and Kd are implemented.

``` json
{
    "name": "PID",
    "type": "PID",
    "attributes":{
        "kP":0.0, # Set each gains to 0 to start the tuning process
        "kI":0.0,
        "kD":0.0,
        "limit_up":255.0, # Maximum value of the PID
        "limit_lo":-255.0,
        "tune_ssr_value": 2.0, # Value used to detect steady state  1.0 - 2.0 is a sensible range
        "tune_method":"ziegerNicholsSomeOvershoot", # mnethod to calculate the gains
        "tune_step_pct":0.35, # Size of the step
        "int_sat_lim_up":255.0, # Anti wind-up
        "int_sat_lim_lo":-255.0
    },
    "depends_on":[""]
}
```

### Encoder to RPM
Encoder to RPM converts encoder counts to rpm using ticks per rotation.
``` json
{
    "name": "Derivative",
    "type": "encoderToRpm",
    "attributes":{
    "PulsesPerRevolution" : 14
    },
    "depends_on":["Endpoint"]
}
```
### Sum
Sum blocks sums a number of Signals following a set sum\_string
``` json
{
    "name": "Sum",
    "type" : "sum",
    "attributes":{
        "sum_string":"+-"
    },
    "depends_on":["SetPoint","Filter"]
}
```
### Filters
