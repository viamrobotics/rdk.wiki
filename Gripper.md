# Gripper

## Viam Gripper V1
This is an older version of the Viam gripper that depends on a single-cell force sensor. 

## Viam Gripper V2
This gripper depends on these components:
* [Encoded Motor](https://github.com/viamrobotics/core/wiki/Motors#encodedmotor)
* Board
* [ForceMatrix](https://github.com/viamrobotics/core/wiki/ForceMatrix-Sensor)

### Example usage

#### The ForceMatrix
In the following scenario, the ForceMatrix is connected to an RPI named `"forcematrix-RPI"`, which is running a server that reads out the matrix values. You can view the [ForceMatrix page](https://github.com/viamrobotics/core/wiki/ForceMatrix-Sensor) for instructions on how to set this up. The ForceMatrix does not have to run on a separate RPI; this is just one way of doing this.

The name given to the ForceMatrix run by `forcematrix-RPI` is `"forcematrix-on-remote-board"`, which we refer to in our `gripper.json` file below.

#### The Gripper

The attributes for the gripper are as following:
* `"board"`: This is the name of the board that the gripper is attached to.
* `"motor"`: This is the name of the motor of the gripper.
* `"current"`: This is the name of the AnalogReader where we read the current out.
* `"pressureLimit"`: The `pressureLimit` is used to distinguish between the open & closed position of the gripper. Adjust this value as needed; it's a design parameter that depends on the gripper design.
* `"calibrationNoiseThreshold"`: The `calibrationNoiseThreshold` is a value that makes sure there is a sufficiently large difference between the pressure at the open and closed position. If the pressure in the open position is below the `pressureLimit`, and the pressure in the closed position is above the `pressureLimit`, then there has to be at least a difference of `calibrationNoiseThreshold` between those two measured pressures in order for the calibration to be successful. Adjust this value as needed; it's a design parameter that depends on the gripper design.
* `"forcematrix"`: This is the name of the [ForceMatrix](https://github.com/viamrobotics/core/wiki/ForceMatrix-Sensor) that is attached to the gripper.

This is an example configuration file for the gripper, based on the above described setup:
```json
{
    "remotes": [
        {
            "name": "gripper-force-sensor",
            "address": "forcematrix-RPI:8080"
        }
    ],
    "components": [
      {
        "name": "gripper-board",
        "type": "board",
        "model": "pi",
        "attributes": {
          "analogs": [
            {
              "chip_select": "24",
              "name": "current",
              "pin": "1",
              "spi_bus": "main"
            }
          ],
          "config": {
            "analogs": [
              {
                "chip_select": "24",
                "name": "current",
                "pin": "1",
                "spi_bus": "main"
              }
            ],
            "digitalInterrupts": [
              {
                "name": "encoder",
                "pin": "15"
              },
              {
                "name": "encoder-b",
                "pin": "16"
              }
            ],
            "spis": [
              {
                "bus_select": "0",
                "name": "main"
              }
            ]
          },
          "digitalInterrupts": [
            {
              "name": "encoder",
              "pin": "15"
            },
            {
              "name": "encoder-b",
              "pin": "16"
            }
          ],
          "spis": [
            {
              "bus_select": "0",
              "name": "main"
            }
          ]
        }
      },
      {
        "name": "gripper-motor",
        "type": "motor",
        "model": "pi",
        "attributes": {
          "board": "gripper-board",
          "config": {
            "board": "gripper-board",
            "encoder": "encoder",
            "encoderB": "encoder-b",
            "max_power_pct": 0.8,
            "pins": {
              "a": "13",
              "b": "11",
              "pwm": "18"
            },
            "pwmFreq": 8000,
            "ticksPerRotation": 1960
          },
          "encoder": "encoder",
          "encoderB": "encoder-b",
          "max_power_pct": 0.8,
          "pins": {
            "a": "13",
            "b": "11",
            "pwm": "18"
          },
          "pwmFreq": 8000,
          "ticksPerRotation": 1960
        },
        "depends_on": [
          "gripper-board"
        ]
      },
      {
        "name": "viam-gripper-v2",
        "type": "gripper",
        "model": "viam-v2",
        "parent": "",
        "attributes": {
          "board": "gripper-board",
          "motor": "gripper-motor",
          "current": "current",
          "pressureLimit": 15,
          "calibrationNoiseThreshold": 7,
          "forcematrix": "forcematrix-on-remote-board"
        },
        "depends_on": [
          "gripper-board",
          "gripper-motor"
        ]
      }
    ]
  }
```

There are a few constant parameters for the gripper that are hard-coded:
```golang
// Parameters for calibration & operating the gripper.
const (
	targetRPM               = 200
	maxCurrent              = 300
	currentBadReadingCounts = 50
	openPosOffset           = 0.4  // Reduce maximum opening width, keeps out of mechanical binding region
	numMeasurementsCalib    = 10   // Number of measurements at each end position taken when calibrating the gripper
	positionTolerance       = 1    // Tolerance for motor position when reaching the open or closed position
	openTimeout             = 5000 // in ms
	grabTimeout             = 5000 // in ms
)
```

Feel free to extract those into the config file if you want to change them more frequently; or open an issue to request this to be done.