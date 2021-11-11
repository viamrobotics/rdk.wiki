# API Documentation

Example of how to develop on the RPI:
1. Build web server: `go build -tags=pi web/cmd/server/main.go`
2. Run web server: `sudo ./main --debug robots/configs/YOUR_ROBOT.json`

_TODO: List tags for building the web server. Are there more than just `-tags=pi`?_

## Core Presentation
Check out [this presentation](https://www.youtube.com/playlist?list=PLNZyVK1Mt2SvL8jKMZOcPdCBLX9Qlp4Gv) by Eric to hear about how `core` is built.

A visual overview can be found [here](https://docs.google.com/drawings/d/1V0vUOjxZbiRxAcnN7zDvyXkTbVLM5OF4moixCTFBInk/edit?usp=sharing).

## Components

* Board
* [Gripper](https://github.com/viamrobotics/core/wiki/Gripper)
* [Motors](https://github.com/viamrobotics/core/wiki/Motors)
* [ForceMatrix Sensor](https://github.com/viamrobotics/core/wiki/ForceMatrix-Sensor)

_TODO: Add all components_

## Services

_TODO: Add all services_