## Previous configuration

Tested with Arducopter 4.0.7

### Dependencies
Install pymavlink needed in [set_origin.py](https://github.com/grvcTeam/grvc-utils/blob/master/handy_tools/scripts/set_origin.py) script

```
pip install pymavlink
```


### Parameters required
Set the following parameters in ArduPilot to enable external navigation

#### Connection

Configure the serial comunication with the onboard flight computer using TELEM2 port:
- SERIAL2_PROTOCOL = 2 (MAVLink2)
- SERIAL2_BAUD = 921 (921600 bauds)

Enable data stream over the serial port:
- SR2_* = 10 (10 Hz)

#### Estimator

| Param name | Value |
| --- | ----------- |
| AHRS_EKF_TYPE | 2 |
| EK2_ENABLE | 1 |
| EK3_ENABLE | 0 |
| EK2_GPS_TYPE | 3 |
| EK2_POSNE_M_NSE | 1 |
| COMPASS_USE | 0 |
| COMPASS_USE2 | 0 |
| COMPASS_USE3 | 0 |
| GPS_TYPE | 0 |

## Running

The easiest way is using the all-included ROS launcher ([apm.launch](https://github.com/grvcTeam/grvc-utils/blob/master/mocap_bridge/launch/apm.launch)) with:

* [UAL](https://github.com/grvcTeam/grvc-ual)
* VRPN client - to get data from Optitrack Server (edit to match with your)
* [apm_bridge script](https://github.com/grvcTeam/grvc-utils/blob/master/mocap_bridge/scripts/apm_bridge.py) - to send position data using the ROS topic mavros/vision/pose . This transmition must be limited to 30Hz as max rate
* [set_origin script](https://github.com/grvcTeam/grvc-utils/blob/master/handy_tools/scripts/set_origin.py) - required to init the gps in a faked position

Before to run you need to check some data in the [apm.launch](https://github.com/grvcTeam/grvc-utils/blob/master/mocap_bridge/launch/apm.launch) file. First go to the [mocap_bridge](https://github.com/grvcTeam/grvc-utils/tree/master/mocap_bridge/launch) package and then edit the [apm.launch](https://github.com/grvcTeam/grvc-utils/blob/master/mocap_bridge/launch/apm.launch) file using nano for example:

```
roscd mocap_bridge
nano launch/apm.launch
```

Set the `robot_model` argument. This is the name of the model that is selected in the Motive application. `server_ip` argument is the IP address of the server running. You can see how to check it [here](https://github.com/grvcTeam/grvc-utils/wiki/Creating-Optitrack-model#data-streaming). Once you have modified the two parameters close nano saving the changes pressing Ctrl+X.

Finally, run [apm.launch](https://github.com/grvcTeam/grvc-utils/blob/master/mocap_bridge/launch/apm.launch) executing the following command:
```
roslaunch mocap_bridge apm.launch
```

