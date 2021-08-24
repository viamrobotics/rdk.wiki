# Force Sensor

The force sensor is developed to run on a RPI. So, you need to add a board and specify the analog channels your sensor is working with. Below are two examples of how you'd use the force sensor.

### Without Mux
_TODO:_ Add drawing/diagram of how this example is wired up

```json
{
  "boards": [
    {
      "analogs": [
        {
          "name": "a1",
          "pin": "1"
        },
        {
          "name": "a2",
          "pin": "2"
        },
        {
          "name": "a3",
          "pin": "3"
        },
        {
          "name": "a4",
          "pin": "4"
        },
        {
          "name": "a5",
          "pin": "5"
        },
        {
          "name": "a6",
          "pin": "6"
        }
      ],
      "model": "pi",
      "name": "board1"
    }
  ],
  "components": [
    {
      "model": "forcesensormatrix_v1",
      "name": "fm_name",
      "type": "sensor",
      "subtype": "forcematrix",
      "attributes": {
        "board": "board1",
        "column_gpio_pins": [
          "io26",
          "io16",
          "io13"
        ],
        "row_analog_channels": [
          "a3",
          "a4",
          "a2"
        ]
      }
    },
    {
      "model": "forcemuxsensormatrix_v1",
      "name": "fm_mux_name",
      "type": "sensor",
      "subtype": "forcemuxmatrix",
      "attributes": {
        "board": "board1",
        "column_gpio_pins": [
          "io12",
          "io20",
          "io21"
        ],
        "mux_gpio_pins": [
          "io24",
          "io23",
          "io25"
        ],
        "io_pins": [
          7,
          6,
          5
        ],
        "analog_channel": "a6"
      }
    },
    {
      "model": "fake",
      "name": "compass1",
      "type": "sensor",
      "subtype": "compass"
    }
  ]
}
```

### With Mux
_TODO:_ Add drawing/diagram of how this example is wired up

```json
{
  "boards": [
    {
      "analogs": [
        {
          "name": "a1",
          "pin": "1"
        },
        {
          "name": "a2",
          "pin": "2"
        },
        {
          "name": "a3",
          "pin": "3"
        },
        {
          "name": "a4",
          "pin": "4"
        },
        {
          "name": "a5",
          "pin": "5"
        },
        {
          "name": "a6",
          "pin": "6"
        }
      ],
      "model": "pi",
      "name": "board1"
    }
  ],
  "components": [
    {
      "model": "forcesensormatrix_v1",
      "name": "fm_name",
      "type": "sensor",
      "subtype": "forcematrix",
      "attributes": {
        "board": "board1",
        "column_gpio_pins": [
          "io26",
          "io16",
          "io13"
        ],
        "row_analog_channels": [
          "a3",
          "a4",
          "a2"
        ]
      }
    },
    {
      "model": "forcemuxsensormatrix_v1",
      "name": "fm_mux_name",
      "type": "sensor",
      "subtype": "forcemuxmatrix",
      "attributes": {
        "board": "board1",
        "column_gpio_pins": [
          "io12",
          "io20",
          "io21"
        ],
        "mux_gpio_pins": [
          "io24",
          "io23",
          "io25"
        ],
        "io_pins": [
          7,
          6,
          5
        ],
        "analog_channel": "a6"
      }
    },
    {
      "model": "fake",
      "name": "compass1",
      "type": "sensor",
      "subtype": "compass"
    }
  ]
}
```