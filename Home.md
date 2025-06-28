Welcome to the [RoboCup Logistics League (RCLL)](https://ll.robocup.org/).

# Overview
The RCLL is a production logistics competition, where teams compete against eachother, each using a fleet of 3 robots to operate a set of 7 static production machines.
A central game controller, the [refbox](https://github.com/robocup-logistics/rcll-refbox) is used in order to generate game instances, distribute information to the teams and to bridge commands from the robots to the production machines.
It relies on **UDP broadcasts** to send and receive information, serialized via **protobuf**.

This project provides the means to run the refbox along with supporting infrastructure and tools, including:
- a mongodb instance to persistently store information about played games
- a web-frontend to setup the refbox
- (optional) a mongodb backend to relay information from the database to the web-frontend
- (optional) an [mqtt bridge](https://github.com/robocup-logistics/rcll-mqtt-bridge) for teams that prefer to interface via protobuf
- (optional) a configured mqtt message broker to be used along with the mqtt bridge
- (optional) a [task-level simulator](https://github.com/robocup-logistics/rcll-simulator)
- (optional) a protobuf re-broadcaster in case multiple applications on a machine need to listen to the same broadcast peer

**Note:** This is a community-driven project. It may evolve over time, and support is best-effort only. The technical committee tries to ensure smooth operation, but some of the optional projects may not have an active maintainer. Please use it at your own risk.

## General information
Most of the software used in the RCLL can be found in the [github organization](https://github.com/robocup-logistics). 
The docker images for the RCLL get published to the [quay](https://quay.io/organization/robocup-logistics).
## Rules for the RCLL
The rulebook for the RCLL can be found [here](https://github.com/robocup-logistics/rcll-rulebook).
## Other Useful Software
There are various libraries to make communication with the refbox easy, at the moment there is one for [Java](https://github.com/robocup-logistics/rcll-java) and one for [C++](https://github.com/fawkesrobotics/protobuf_comm). Here you can find an [example](https://github.com/lef98/rcll_refbox_comm_example) that is using the C++ lib.

Also, there is a [ROS 2 driver](https://github.com/robocup-logistics/ros2-robotino) for the Festo Robotino platform (the former standard mobile platform of the league).

All protobuf interfaces are stored in [rcll-protobuf-msgs](https://github.com/robocup-logistics/rcll-protobuf-msgs). You can find a detailed documentation on them [here](https://pkohout.github.io/rcll-protobuf-msgs/). In the refbox repository is a wiki entry giving a good overview of the communication, see this [link](https://github.com/robocup-logistics/rcll-refbox/wiki/Communication-Protocol#messages-sent-from-the-refbox)
