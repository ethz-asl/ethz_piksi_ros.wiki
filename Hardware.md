Choose the appropriate section, based on which system you are setting up:
* [Rover (mobile receiver)](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Hardware#rover)
* [Base Station](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Hardware#base-station)
* [Xbee Configuration](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Hardware#xbee-configuration)
* [Piksi Multi FTDI Cable](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Hardware#piksi-multi-ftdi-cable)
# Rover
## Hardware (with Piksi Multi)
* Piksi receiver Multi with [FTDI calbe](https://cloud.githubusercontent.com/assets/5328930/24745681/c939fc5a-1ab6-11e7-803c-3ca9757c8375.png).
* Antenna "Tallysman TW3870E ".
* Xbee Pro S2C, with RP-SMA connector (allows broadcasting -> we can have one base station and multiple rovers with RTK)
* SparkFun XBee Explorer Regulated (Used to connect Xbee Pro to Piksi)

## System Configuration (pictures taken with Piksi v2.3)
* **GPS antenna & Ground Plane**: place them as high as possible and far away from any other electronic device
* **Piksi receiver**: put it anywhere you like but try to place it as far as possible from the GPS antenna
* **Xbee**: put it anywhere you like but try to place it as far as possible from the GPS antenna. See [Xbee Configuration](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Hardware#xbee-configuration) to configure it

![HardwareSetup](https://cloud.githubusercontent.com/assets/5328930/24745681/c939fc5a-1ab6-11e7-803c-3ca9757c8375.png)

## Hardware (OLD version with Piksi V2.3 - Prefer Piksi Multi!)
(Prefer Piksi Multi!)

* ~~Piksi receiver v2.3.1 (**Swift Navigation will continue to offer customer support for Piksi v2.3.1 untill May 1, 2017**)~~.
* ~~GPS Antenna "ANT-GPS-SH-MX", received with Piksi evaluation kit~~
* ~~Xbee Pro S2C, with RP-SMA connector (allows broadcasting -> we can have one base station and multiple rovers with RTK).~~
* ~~SparkFun XBee Explorer Regulated (Used to connect Xbee Pro to Piksi).~~

(Prefer Piksi Multi!)

## Connections
 * Prefer UART connection over USB, especially on the robots with moving parts. This could easily solve a "Piksi disconnected" problem that occurs often if USB port is used to connect Piksi and the on-board PC. Look for Piksi Datasheet in the main [Wiki Page](http://docs.swiftnav.com/wiki/Main_Page).


## Known Issues
### Interference
GPS antenna is quite sensible to interference, especially to the one "close" to 1.5 GHz frequency (which is the GPS carrier frequency).

**Behavior**:
 * low number of satellites (less than 4 or 5)
 * low Carrier to Noise Density Ratio (C/No), which is the signal strength of the satellite (less than 30 dB-Hz)

**Possible Solutions**: 
 * Place the GPS antenna as far as possible from any other device, such as on-board computer, cameras, Piksi receiver, etc. This is probably the best thing you can do. Increasing the distance of the antenna from everything else really helps you a lot! See even [Antenna Placement Guidelines](http://docs.swiftnav.com/wiki/Piksi_User_Getting_Started_Guide#Antenna_Placement_Guidelines).
 * Avoid using USB 3.0 if possible. See [USB 3.0 Radio Frequency Interference](http://www.intel.com/content/www/us/en/io/universal-serial-bus/usb3-frequency-interference-paper.html). When it is not possible, the Placement of the GPS antenna should also be carefully considered on the platform and be located as far away as possible from a USB 3.0 connector and/or device. 
* Copper tape can help to block noise. You can place it below the cover of your rover.

<p align="center">
  <img src="https://cloud.githubusercontent.com/assets/5328930/24748214/4cdca622-1abf-11e7-9085-c2be2a5ebda2.png"/>
</p>

### Piksi Disconnected
**Behavior**: ROS driver outputs "Piksi disconnected".

**Possible Solutions**: See "Connections" section in this page.

# Base Station
## Hardware (with Piksi Multi)
* Piksi receiver Multi with [FTDI calbe](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Hardware#piksi-multi-ftdi-cable).
* Antenna " L1/L2 GPS/GLN/DBS mini-survey antenna" (bought from Piksi store).
* Xbee Pro S2C, with RP-SMA connector (allows broadcasting -> we can have one base station and multiple rovers with RTK).
* SparkFun XBee Explorer Regulated (Used to connect Xbee Pro to Piksi).
* Upboard.

## Hardware (OLD version with Piksi V2.3 - Prefer Piksi Multi!)
(Prefer Piksi Multi!)

* ~~Piksi receiver v2.3.1 (**Swift Navigation will continue to offer customer support for Piksi v2.3.1 untill May 1, 2017**)~~
* ~~GPS Antenna "TW3100 Permanent Mount GPS L1 Antenna"~~
* ~~Xbee Pro S2C, with RP-SMA connector (allows broadcasting -> we can have one base station and multiple rovers with RTK)~~
* ~~SparkFun XBee Explorer Regulated (Used to connect Xbee Pro to Piksi)~~
* ~~Upboard.~~

(Prefer Piksi Multi!)

## System Configuration
* **GPS antenna**: place it as high as possible and far away from any other electronic device
* **Piksi receiver**: put it inside the blue box
* **Xbee**: put it on top of the blue box. See [Xbee Configuration](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Hardware#xbee-configuration) to configure it
* **Upboard**: put it as far as possible from the GPS antenna (if you're using a buck converter to power the Upboard, place it as far as possible from the blue box)

<p align="center">
  <img src="https://cloud.githubusercontent.com/assets/5328930/24749637/1bc22df0-1ac4-11e7-8aa6-1b1671d6cea3.png"/>
</p>

## Connections
 * The base station is not subject to fast movements and shakes as a robot. Therefore you can use a USB cable to connect Piksi to the Upboard

## Known Issues
### Low Number Of Satellites
**Possible Solutions**:
* Make sure the GPS antenna and Piksi are far away from possible noisy sources (i.e. Upbaord, buck converter, etc)
* Check how many satellites should be visible in your zone: [calsky](http://www.calsky.com/cs.cgi?&lang=en)

# Xbee Configuration
Get familiar with Xbee configuration by reading the (short) wiki page in [Xbee page](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Xbee).
You can use an evaluation XBee board to program your devices . It looks like [this](https://github.com/ethz-asl/ethz_piksi_ros/files/1518439/xbibudev_referenceguide.pdf) (do not plug P8 with a jumper!).

Ready for use configurations, tested successfully in MBZIRC 2017 and ERL 2017, are available in [xbee folder](https://github.com/ethz-asl/ethz_piksi_ros/tree/master/utils/xbee).
Use [XCTU](https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu) to connect to your Xbee and load these configurations.

# Piksi Multi FTDI Cable
![](https://user-images.githubusercontent.com/5328930/29364649-81fdac56-8294-11e7-8753-931140b9cb3e.png)

**Requirements**
 - 20-pin ribbon cable (Connector: TLE-110-01-G-DV-A-TR);
 - FTDI cable operating at 3.3V (example [TTL-232R-3V3-WE](https://www.digikey.ch/products/en?keywords=TTL-232R-3V3-WE) );
 - [Xbee Explorer Board](https://www.sparkfun.com/products/11373)

**Cabling Pinout**

| Piksi Multi 20-pin Connector Pin | FTDI Cable        | Purpose                                             |
| ---------------------------------| ------------------|-----------------------------------------------------|
| 1 (Vin)                          | Red Wire          | Power Piksi using 5V provided by FTDI cable         |
| 14 (UART1 TX)                    | Orange Wire (TXD) | Data output from Piksi Multi to PC (navigation)     |
| 15 (UART1 RX)                    | Yellow Wire (RXD) | Data input from PC to Piksi Multi (corrections)     |
| 16 (GND)                         | Black Wire        | Ground provided by FTDI cable                       |

| Piksi Multi 20-pin Connector Pin | Explorer Board | Purpose                                             |
| ---------------------------------| ---------------|-----------------------------------------------------|
| 1 (Vin)                          | 5V             | Power Xbee board using 5V provided by FTDI cable    |
| 11 (UART0 TX)                    | DIN            | Data output from Piksi Multi (base station) to Xbee (correction)    |
| 12 (UART0 RX)                    | DOUT           | Data input from Xbee to Piksi Multi (rover) (correction)    |
| 13 (GND)                         | GND            | Ground provided by Piksi Multi                      |