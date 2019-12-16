## Windows
### First time:

1. Start the computer
2. Download and install the Opentrons app from [here](https://opentrons.com/ot-app/)
3. Start the robot and wait for a mechanical noise (the pipetts homing)
4. Connect the computer to the robot via USB
5. Restart the computer with the robot turned on and connected
6. Start the app and select the robot from the list

### Every other time:

It is important that the robot is already turned on and connected before starting the computer
1. Start the robot and wait for a mechanical noise
2. The robot should be connected to the PC via USB
3. Start the computer
4. Start the app and select the robot from the list

## Linux
### First time:

1. Start the computer
2. Download the appImage from [here](https://opentrons.com/ot-app/)
3. Start the robot and wait for a mechanical noise
4. Connect the robot with the computer via USB
5. Open Settings -> Network -> USB Ethernet and change the IPv4 and IPv6 settings to Link-Local Only
6. Start the app and select the robot from the list

### Every other time:

1. Start the computer
2. Start the robot and wait for a mechanical noise
3. Start the app and select the robot from the list

## Troubleshooting

If the robot does not pop up in the list there are a couple of things that helped:
- Restart the computer with the robot turned on and connected
- Restart the robot with the computer turned on and connected 
- Update the app
- Check the settings again for your USB Ethernet connection
- Make the robot accessible with `sudo chmod a+rw /dev/ttyACM0`
- Create a file called `/etc/udev/rules.d/90-smoothie.rules` and add the following
`SUBSYSTEM=="usb", ATTRS{idVendor}=="1d50", ATTRS{idProduct}=="6015", MODE="0666"`
`SUBSYSTEM=="tty", ATTRS{idVendor}=="1d50", ATTRS{idProduct}=="6015", SYMLINK+="usbserial%n"`
And then restart the system
- Install a smoothie Driver found [here](http://smoothieware.org/windows-drivers)

