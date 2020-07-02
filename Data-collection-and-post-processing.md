## Logging on USB Thumbdrive
* Connect to evaluation board using the Serial connection (USB)
* Enable `Standalone Logging` if not already enabled and choose file length.
* `Save to Device`
* Plug in a USB thumbdrive to the USB port of the evaluation board.

## Logging with connected device
* Open console `/opt/swift_console_v2.0.1_linux/console`
* Choose `Serial Device: /dev/ttyACM0`
* Click on `CSV log` and `JSON log`
## Get correction data
[swipos](https://shop.swipos.ch/) -> RINEX-Shop -> Start new order -> CORS -> Choose closest basestation -> Choose time (take GPS time = UTC + 18s = CET - 2h + 18s) 
(see https://confluence.qps.nl/qinsy/en/utc-to-gps-time-correction-32245263.html).


## Install RTKLib
```shell
git clone git@github.com:swift-nav/RTKLIB.git
cd lib/iers/gcc
make
cd ../../../app
sudo make
```
## Post-process data
### Convert SBP to RINEX 2.1
```
RTKLIB_DIR/app/convbin/gcc/sbp2rinex FILENAME.sbp
```
### Post process data
```shell
cd RTKLIB_DIR/app/rnx2rtkp/gcc
./rnx2rtkp rover_file.obs rover_file.nav rover_file.sbs base_file.18o -k kinematic.conf -o outfile.pos
```
### Convenience script
A convenience script to calculate different solutions and compare them on OpenStreetMap is provided in 
```
./utils/piksi_rtklib_postp/plot_gps.m
```
## Example output
The following map shows an example result using the above described method. Red shows an online solution of the Piksi Multi, Cyan refers to the kinematic post-processed solution and blue is the solution from an iPhone X.
![Example output from inside a train.](https://raw.githubusercontent.com/ethz-asl/ethz_piksi_ros/master/utils/piksi_rtklib_postp/2018-10-29-144317_1930x1033_scrot.png)