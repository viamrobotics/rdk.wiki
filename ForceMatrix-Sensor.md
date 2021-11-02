# ForceMatrix Sensor

The ForceMatrix sensor is developed to run on a Raspberry Pi (RPI). Therefore, you need to add a board and specify the analog channels your sensor requires to work with. Below are two examples of how you'd use the available force sensor versions.

[Drawing](https://drive.google.com/file/d/1Ocff2a1e_CXGhNokeRMBAI77l1BVcdv9/view?usp=sharing) of the ForceMatrix sensor.

## Without Mux

### Required arguments
Required arguments to operate a force sensor without mux:
* A `board`, and the required analog channels to operate the force sensor.
* GPIO pins that control/activate the columns of the force sensor.
* Analog channels that read out the rows from the force sensor.

**Note:** The order matters when specifying the GPIO pins and analog channels. 

### Example
Below you can see an example that would power a 3x3 force sensor matrix without a mux:
* Columns are controlled by GPIO pins {#26, #16, #13}.
* Rows are read out through analog channels {3, 4, 2}.
* The analog channels that are in use must be specified in the `board`.

```json
{
  "components": [
    {
      "model": "pi",
      "name": "board_1",
      "type": "board",
      "attributes":
      {
        "analogs":
        [
          {
            "name": "a2",
            "pin": "2",
            "spi_bus": "main",
            "chip_select": "ce0"
          },
          {
            "name": "a3",
            "pin": "3",
            "spi_bus": "main",
            "chip_select": "ce0"
          },
          {
            "name": "a4",
            "pin": "4",
            "spi_bus": "main",
            "chip_select": "ce0"
          }
        ],
        "spis": [
          {
            "name": "main",
            "bus_select": "0"
          }
        ]
      }
    },
    {
      "model": "forcesensormatrix_v1",
      "name": "force_sensor_matrix",
      "type": "sensor",
      "subtype": "forcematrix",
      "attributes": {
        "board": "board_1",
        "column_gpio_pins_left_to_right": [
          "io26",
          "io16",
          "io13"
        ],
        "row_analog_channels_top_to_bottom": [
          "a3",
          "a4",
          "a2"
        ]
      }
    }
  ]
}
```

## With Mux

### Required arguments
Required arguments to operate a force sensor without mux:
* A `board`, and the required analog channels to operate the force sensor.
* GPIO pins that control/activate the columns of the force sensor.
* GPIO pins that control the mux select pins S2, S1, S0 - in that order, respectively.
* IO Pins that read out the rows of the force sensor.
* The analog channel that the mux is connected to.

**Note:** The order matters when specifying the column GPIO pins, mux GPIO pins, and IO Pins. 

### Example
Below you can see an example that would power a 3x3 force sensor matrix a [mux](https://docs.google.com/document/d/17vGzoEdO3qcE4WTCndYr0Uq_gFRL2WprTgVH_Exd-KI/edit):
* Columns are controlled by GPIO pins {#12, #20, #21}.
* The mux select pins are controlled by GPIO pins {#24, #23, #25}, which operate S2, S1, and S0, respectively, in that order.
* Rows are read on the IO pins {7, 6, 5}, through the analog channel {6}.
* The analog channels that are in use must be specified in the `board`.

```json
{
  "components": [
    {
      "model": "pi",
      "name": "leo-cam",
      "type": "board",
      "attributes":
      {
        "analogs":
        [
          {
            "name": "a1",
            "pin": "1",
            "spi_bus": "main",
            "chip_select": "ce0"
          },
          {
            "name": "a2",
            "pin": "2",
            "spi_bus": "main",
            "chip_select": "ce0"
          },
          {
            "name": "a3",
            "pin": "3",
            "spi_bus": "main",
            "chip_select": "ce0"
          },
          {
            "name": "a4",
            "pin": "4",
            "spi_bus": "main",
            "chip_select": "ce0"
          },
          {
            "name": "a5",
            "pin": "5",
            "spi_bus": "main",
            "chip_select": "ce0"
          },
          {
            "name": "a6",
            "pin": "6",
            "spi_bus": "main",
            "chip_select": "ce0"
          }
        ],
        "spis": [
          {
            "name": "main",
            "bus_select": "0"
          }
        ]
      }
    },
    {
      "model": "forcematrixtraditional_v1",
      "name": "forcematrixTraditional",
      "type": "sensor",
      "subtype": "forcematrix",
      "attributes": {
        "board": "leo-cam",
        "column_gpio_pins_left_to_right": [
          "io26",
          "io16",
          "io13"
        ],
        "row_analog_channels_top_to_bottom": [
          "a4",
          "a3",
          "a2"
        ]
      }
    },
    {
      "model": "forcematrixwithmux_v1",
      "name": "forcematrixWithMux",
      "type": "sensor",
      "subtype": "forcematrix",
      "attributes": {
        "board": "leo-cam",
        "column_gpio_pins_left_to_right": [
          "io12",
          "io20",
          "io21"
        ],
        "mux_gpio_pins_s2_to_s0": [
          "io24",
          "io25",
          "io23"
        ],
        "io_pins_top_to_bottom": [
          7,
          6,
          5
        ],
        "analog_channel": "a6"
      }
    }
  ]
}
```

```json
{
  "boards": [
    {
      "analogs": [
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
    }
  ]
}
```