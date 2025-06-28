Disclaimer: This entry is currently under development and features that are currently not in main branches of respective repositories.
Please check out the brranch https://github.com/robocup-logistics/rcll-get-started/tree/tviehmann/improvements-from-labcegor2025 in the rcll-get-started repository when utilizing the simulator.

# Task-Level Simulator

The simulator lets users control a virtual set of robots using protobuf messages of type [AgentTask](https://github.com/robocup-logistics/rcll-protobuf-msgs/blob/main/AgentTask.proto).
The simulator can be configured with a single yaml file that can be found under [config/simulator](https://github.com/robocup-logistics/rcll-get-started/blob/master/config/simulator/config.yaml) per default.

## Requirements
THe simulator requires an mqtt broker to run. Additionally, the peer connection configuration and team setup found in the simulator needs to match the one used to start the refbox. The refbox also needs to connect to the machines from simulation using the proper [mqtt configuration](https://github.com/robocup-logistics/rcll-get-started/blob/master/config/refbox/mps/mqtt_new_mps.yaml).

## Example local_setup.sh

```bash
export RC_MAGENTA=Carologistics
export RC_MQTT_BROKER_START=true
export RC_SIMULATOR_START=true
export REFBOX_TAG=tviehmann_confirm-ensure-team-consistency
export SIMULATOR_TAG=twendt_fixes
export SIMULATOR_FRONTEND_TAG=twendt_fixes
export REFBOX_COMPOSE_COMMAND=podman-compose
export REFBOX_ARGS=" --no-default-cfg --cfg-mps mps/mqtt_new_mps.yaml --cfg-mongodb mongodb/enable_mongodb.yaml --cfg-comm comm/localhost_comm.yaml --cfg-team team/default_team.yaml --cfg-game game/default_game.yaml --cfg-main main/default_main.yaml"
```
**Note:** Currently, the sinmulator tag `twendt_fixes` is required as well as the refbox tag `tviehmann_confirm-ensure-team-consistency`.

## General Usage
Similar to the communication with the refbox, the simulator has configurable send and receive ports for each robot. Send AgentTask messages to the simulator to trigger robot actions and listen to the incoming AgentTask messages that will indicate the outcome of the message.
Note that for the sake of redundancy, the simulator sends feedback of both the current and the last action periodically.

The simulator also takes care about beacon messages that each robots need to send to the refbox.

Also, AgentTask messages contain a task_id field, make sure that the combination of task_id and robot_id is always unique and instructions for each robots contain task_ids in ascending order.