
If you're just getting started looking through the code base, here are some good places to start:

# Demos

## mini rover
https://github.com/viamrobotics/core/tree/main/samples/minirover

This is a very simple 4 wheeled rover with some experiments in auto docking to a wireless charging system


## boat2 
https://github.com/viamrobotics/core/tree/main/samples/boat2

This is a robot boat that we're working towards building an automated docking assistant for recreational boats. right now you can drive via a remote control, or you can give it GPS waypoints (that's built into, look at config file)

## boat1
https://github.com/viamrobotics/core/tree/main/samples/boat1

similar to boat2, but an interesting thing here is the depth sensor.  We're using an off the shelf depth sensor that only comes with a python API. If you look in the config you'll see "remotes" and the actual server for that is here: https://github.com/erh/robot-py/blob/main/depth_server.py

# Fake Robot
To see the UI, run
`go run web/cmd/server/main.go robots/configs/fake.json`
