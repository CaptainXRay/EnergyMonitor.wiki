# Welcome to the EnergyMonitor wiki!

## EnergyMonitor is a BananaPi M5 (Amlogic S905X3 quad core Cortex-A55) based monitoring solution that stores and visualizes data from heating,- and electrical systems.

First Idea was to use Prometheus and write some custome Exporters to feed the data to the Instance, but it turned out to be timeconsuming to write exporters for every piece of hardware, that is added to the system. 

The Key Components of the EnergyMonitor are:
 - a series of scheduled jobs, that poll data from different sources (API/MODBUS/MQTT/...)
 - a time series database, that stores the data
 - visualization

## Home Assistant

lets try out HA as it promises to have ready to go plugins for most of our requirements.

# Setting up Bananna Pi
https://wiki.banana-pi.org/Getting_Started_with_M5/M2Pro

===Install Image to EMMC===
:1. Prepare a [https://wiki.banana-pi.org/Getting_Started_with_BPI-M5/M2Pro#Install_Image_to_SDcard SDcard with Linux image] flashed and bootup board with this SDcard.

:2. Copy Linux image to udisk, plug the udisk to board and mount it.

:3. Install with dd command, umount mmcblk0p1 and mmcblk0p2 partition if mounted automatically. Actually bpi-copy is the same as this dd command.
  $ sudo apt-get install pv unzip
  $ sudo unzip -p xxx-bpi-m5-xxx.img.zip | pv | dd of=/dev/mmcblk0 bs=10M status=noxfer

:4. Install the linux image in udisk with bpi-tools command
  $ sudo apt-get install pv unzip
  $ sudo bpi-copy xxx-bpi-m5-xxx.img.zip /dev/mmcblk0

:5. After download complete, power off safely and eject the SDcard.

1. Get the Linux bsp source code
 $  git clone https://github.com/BPI-SINOVOIP/BPI-M5-bsp
2. Build the bsp source code
Please read the source code [README.md](https://github.com/BPI-SINOVOIP/BPI-M5-bsp/blob/master/README.md)

$ git clone https://github.com/BPI-SINOVOIP/BPI-M5-bsp
$ git submodule update --init --recursive
./build.sh 1
Install

Get the image from [bpi](http://wiki.banana-pi.org/Banana_Pi_BPI-M5#Image_Release) and download it to the SD card. After finish, insert the SD card to PC

./build.sh 6

# HA + Docker installatino

As HA need to be installed directly on the maschine (they dont allow any addons if you run it inside a container), we have to install it like this:





