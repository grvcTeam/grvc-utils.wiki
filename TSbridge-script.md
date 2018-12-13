To configure the script you only need to edit the following vars

```
IP_TS_SERVER = <string>
PORT_TS_SERVER = <int>
```

By default the pose will be published in the topic `/uav_1/mavros/vision_pose/pose`. If you need to change it edit [this line](https://github.com/grvcTeam/grvc-utils/blob/master/vicon_bridge/scripts/tsbridge.py#L112)

Run this script once the [TotalStation server](https://github.com/grvcTeam/laserSystemUSE) is running.




> If you need access to the code of the server send a message to [@manuoso](https://github.com/manuoso)