## Motor implementations

Currently, there are 5  "real" implementers of Motor (ignoring the various proxy/fake/test implementations) worth knowing about.

### GPIOMotor
The first is GPIOMotor, which represents JUST a brushed, DC motor controlled through a driver chip directly connected to the Pi GPIO pins. This type of motor can only be commanded to go a direction and at a given power percentage (which is governed by the duty cycle of a PWM output.) There are three I/O (pin) schemes supported. A/B, A/B+PWM, and PWM/DIR. The model name (for the config) is "gpio" (and "pi" for backwards compatibility on the pi.)

### EncodedMotor
EncodedMotor basically "wraps" a GPIOMotor and extends it with a quadrature encoder connected to digital interrupts. This allows position/speed information to be obtained, and these motors can be commanded to operate at a specific RPM and/or to move to relatively exact positions/distances. This is the motor used in the gripper. The model name is ALSO "gpio" and will fall back to the bare motor if no encoders (interrupts) are provided.

### Arduino motor
This implementation uses an Arduino (connected to a PC or pi via USB) to control a motor (via a driver chip.) It is (or should be) functionally identical to the EncodedMotor above. Effectively the Arduino handles the realtime things, and a simple serial protocol is used to send commands/data between the Arduino and the controlling Go code. The model name is "arduino".

### TMCStepperMotor
Stepper motors are an entirely different type of device from brushed DC motors, and are used where precise, rapid movement is required to be 100% repeatable. All the motors in a 3D printer are typically stepper motors. The TMC implementation relies on the TMC5072 controller chip, which interfaces with the Pi via SPI. The chip itself handles motion control, speed regulation, acceleration, etc. Because of this, the Go side code is relatively minimal, only need to send commands to/from the chip. Six of these motors are used in the Reset Box. The model name is "TMC5072".

### gpioStepper
This is another stepper motor implementation. It works with stepper driver chips that take a "step" input ping (one pulse per step) and a "dir" input for the direction to move (same as gpio motors with "dir" pins.) Unlike the TMC model above, all steps and speed control are run entirely in software. The model name is "gpiostepper".

## Configuration
A typical (Encoded) motor config looks like this:
```
{
  "components": [
    {
      "name": "local",
      "model": "pi",
      "type": "board",
      "attributes": {
        "digital_interrupts": [
          {
            "name": "interrupt1",
            "pin": "13"
          },
          {
            "name": "interrupt2",
            "pin": "15"
          }
        ]
      }
    },
    {
      "name": "myMotor1",
      "model": "gpio",
      "type": "motor",
      "attributes": {
        "board": "local",
        "pins": {
          "pwm": "7",
          "dir": "11"
        },
        "encoder": "interrupt1",
        "encoder_b": "interrupt2",
        "ticks_per_rotation": 9600
      }
    }
  ]
}
```


The "pwm" and "dir" pins can be replaced by "a" and "b", or "a", "b", and "pwm" if using driver chips with those inputs. You can also add an "enLow" (enable) pin if your driver has an (inverted, low for on) enable/shutdown pin, or "enHigh" if it's non-inverting.

Configuration options:

```
ticks_per_rotation  How many encoder ticks (or full steps for a stepper motor) represent a full rotation (used for accurate speed/positioning)
ramp_rate          How fast to ramp power to motor when using rpm control
max_power_pct     Max power percentage to allow for this motor (0.06 - 1.0) (only implemented for gpio/encoded motor)
max_rpm           Maximum RPM (only implemented for steppers so far)
max_acceleration  Given in RPM per second (only implemented for steppers so far)
pwm_freq           The PWM frequency used (ignored by steppers)       
attributes        This is an optional list of other config options that may be specific to an individual motor (mostly used by steppers to specify the SPI bus.)
```
The digitalInterrupts (and related encoder/encoderB lines) and ticksPerRotation can be removed for a basic GPIOMotor.


## Interface and Usage Examples

The Motor interface now lives in motor/motor.go. This defines the methods you can call such as Go(), GoTo(), Position(), etc. See the comments there for details on specific functions, but all functions generally take a context as the first argument, and return at least an error.

Example 1: Get a motor from the board (using the configuration example above)

`motor, ok := board.MotorByName("RightMotor")`

Example 2: Go forward at half speed.

`err := motor.Go(ctx, pb.DirectionRelative_DIRECTION_RELATIVE_FORWARD, 0.5)`

Example 3: Go backward at 50rpm for 100 revolutions.

`err := motor.GoFor(ctx, pb.DirectionRelative_DIRECTION_RELATIVE_BACKWARD, 50.0, 100.0)`

Example 4: Get the current position

`position, err := motor.Position(ctx)`
Position is measured in revolutions, so should be somewhere around -90 to -100.0 (depending on how long it ran forward at half speed for)

Example 5: Go from the current position to +10.0 revolutions at a lazy 20rpm (should run approximately 100 revolutions forward since we're somewhere around -90)

`err := motor.GoTo(ctx, 20.0, 10.0)`

Example 6: Set the zero (home) position to the current position

`err := motor.Zero(ctx, 0.0)`

Example 7: Set the zero position when we can't physically reach it, (but know our offset from it.) E.g. if we know/sense/measure we're half a revolution forward of where we want zero to be...

`err := motor.Zero(ctx, 0.5)`

Example 8: Go backward at 50 rpm until hitting a mechanical/physical stop (such as the end of a rail in a belt drive system.)

`err := motor.GoTillStop(ctx, pb.DirectionRelative_DIRECTION_RELATIVE_BACKWARD, 50.0, nil)`

Example 9: Go backward at 30 rpm until hitting a mechanical/physical stop OR our (fictional) "wallDetector" tells us we're no longer safe to move. (For a real/complex example of this function, see the gripper's init routine in robots/vgripper/v1.go)

`err := motor.GoTillStop(ctx, pb.DirectionRelative_DIRECTION_RELATIVE_BACKWARD, 50.0, func(ctx context.Context) bool { return !wallDetector.safeToMove()  }())`
