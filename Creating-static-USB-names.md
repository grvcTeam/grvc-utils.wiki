When you plug a USB device on Linux it can be accessed in the `/dev` folder. If you only plug one device, its name probably will be `/dev/ttyUSB0`. This name is assigned automatically by the operating system. If you plug more than one device it may supposse a worry, because you don't know which is which. i.e. if you have a FCU, a RPLIDAR and a SF11 altimeter all connected via USB you will find all of them in `/dev/ttyUSB0`, `/dev/ttyUSB1` and `/dev/ttyUSB2`. This is solved creating static symlink names using udev rules.

In most cases, only two things will be necessary: the Vendor ID (idVendor) and the Product ID (idProduct).
First of all you need to localize the idVendor and the idProduct of the USB device you want to set a static name. You can write the following in the terminal:

```bash
sudo lsusb
```

The output will look like:

```bash
Bus 001 Device 003: ID 06cb:00bd Synaptics, Inc. 
Bus 001 Device 002: ID 04f2:b67c Chicony Electronics Co., Ltd 
Bus 001 Device 046: ID 10c4:ea60 Cygnal Integrated Products, Inc. CP210x UART Bridge / myAVR mySmartUSB light
Bus 001 Device 005: ID 8087:0029 Intel Corp. 
Bus 001 Device 004: ID 058f:9540 Alcor Micro Corp. AU9540 Smartcard Reader
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

The device we will set a static name is the number 46 on the Bus 1: "_Cygnal Integrated Products, Inc. CP210x UART Bridge / myAVR mySmartUSB light_". The VID and PID are separated by a colon like idVendor:idProduct, in our case idVendor=10c4 and idProduct=ea60.

## Creating udev rule
You will create a file in `/etc/udev/rules.d` using
```bash
sudo nano /etc/udev/rules.d/<some_name>.rules
```
In the file you will write the following

```yaml
# set the udev rule , make the device_port be fixed
#
KERNEL=="ttyUSB*", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", MODE:="0777", SYMLINK+="<some_name>"
```

Remember to change the `ATTRS{idVendor}` and `ATTRS{idProduct}` values, as well as the name that you want to assign to the USB device by writing it in the `SYMLINK` parameter. After that, save and exit nano pressing Ctrl+X.

Now you need to reload and restart the udev service in order to take effect:
```bash
sudo service udev reload
sudo service udev restart
```