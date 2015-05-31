# OpenGuidance
Open Guidances expectations are intended to be an agricultural guidance software, cross-platform and open source.

## Gui
It must be simple and probably based in Kivy to allow cross-platform.

## GPS
First approach it's only take simulated data, them we can try with sockets and rtklib or just use serial port gps input.

GPS coordinates must be changed from latitude altitude to UTM (cartesian projected coordinates), to do this we can use [utm library](https://pypi.python.org/pypi/utm). 

## Guidance 
It's going to be in a PID controller to follow the desired route, controlling a motor that mecanically control the steering.
A kalman filter to improve track of gps signal.

## Slicing???
Probably we will need a module to create a desired route, with multiple posibilites: straight route, with obstacles, circular, etc...

## Configuration
A module need to set configuration parameters.

## Log
A log to catch all events.