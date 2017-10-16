# (for Real Time Systems Lab participants)

You might have noticed that the **pses_ucbridge** package is already installed on your assigned robot by default, if that isn't the case please follow the provided instructions in the [readme ](https://github.com/tud-pses/pses_ucbridge/blob/master/README.md).

In order to start the communication, just start the ucbridge node via the provided launch file.

`roslaunch pses_ucbridge ucbridge`

This will launch the ucbridge node and initiate a serial connetion to the microcontroller.
If you haven't changed the launch file, it will use the standard predefined communication protocol,
register all necessary sensor groups, activate the motor and steering controller, activate the kinect, the ultra sonic range sensors and the data aquisiton unit.

Once the node is started and the communication is running you can check if your sensor data is transmitted properly by entering the follwing command in a new command line.

`rostopic list`

You should see a list of topics with the "/uc_bridge/" namespace, e.g. "uc_bridge/imu" on which the data of your inertial measurement unit (hence the name IMU) is published. If you want to take a look at the data by typing:

`rostopic echo -c /uc_bridge/imu`

This command will display every sensor message published by the ucbridge node, exit by pressing ctr+c.

The communication node can be shut down by pressing ctr+c or closing the command line. On shutdown the communication will be terminated and the controller will receive a reset signal and return to the default state.
