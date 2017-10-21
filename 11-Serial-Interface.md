Serial interface is the low level API that enables, establishes and configures serial communication via serial connection (e.g. rs 232). The Serial interface can be configured by changing the parameters in the serial_interface_config.yml file in your config folder.

## Serial Interface Parameters

- baudrate (uint32)
   -> transmission bandwidth
 
- device_tag (String)
   -> is the identifier a serial communication device (e.g. the ID shared by every pses board)

- serial_timeout (uint32) 
   -> max. time (ms) to wait for activity on the serial (rx) connection

- max_line_length (uint32)
   -> maximum number of symbols that can be retrieved from the input buffer

- serial_devices_folder (String)
   -> linux folder that contains your devices e.g. usb, serial, etc..

## Redefining serial interface parametes
In principle you are free to redefine any parameter to suit your needs, but be careful not to use timout that is too small, this might lead to undesireable effects (spamming of empty lines).