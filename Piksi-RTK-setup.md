# Piksi RTK example setup
An overview of an example Piksi GPS RTK setup for the rover and base station is presented.
Thereby it is organized the following way:
* [Rover](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-RTK-setup#rover)
  * [Graphical overview](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-RTK-setup#graphical-overview): a schematic overview of the different components and how they are connected.
  * [Components](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-RTK-setup#components): A table containing detailed information about the individual components such as datasheets or reseller info.
* [Base Station](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-RTK-setup#base-station)
  * [Graphical overview](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-RTK-setup#graphical-overview-1): a schematic overview of the different components and how they are connected.
  * [Components](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-RTK-setup#components-1): A table containing detailed information about the individual components such as datasheets or reseller info.
###
## Rover
### Graphical overview
![rtk_setup_rover](https://user-images.githubusercontent.com/15651057/36844765-49714748-1d54-11e8-86ed-5bb6b3fa747f.png)
### Components
|   | RTK Module | GPS Antenna | Custom PCB |
| --- | --- | --- | --- |
| *Image* | ![rtk_module](https://user-images.githubusercontent.com/15651057/36846827-767b498e-1d5c-11e8-8f74-fcf5efcc8777.png) | ![gps_antenna](https://user-images.githubusercontent.com/15651057/36846823-72def28a-1d5c-11e8-9e64-91227c074e1c.png) | ![custom_pcb](https://user-images.githubusercontent.com/15651057/36846865-a869ea40-1d5c-11e8-99cd-f51ceddcf6fd.png) |
| *Name* | Piksi Multi | Tallysman patch antenna | Custom PCB |
| *Product* | Piksi Multi GNSS Module  | TW3870E | - |
| *Datasheet* | [Datasheet](https://docs.google.com/spreadsheets/d/15BuRP-qEbETppCMlUB7-F0srkmGi4xG1pQqEFO9HACA/edit#gid=0)  | [Datasheet](http://www.tallysman.com/wp-content/uploads/TW3870E-TW3872E_Datasheet_rev1_5.pdf) | - |
| *Reseller* | [SwiftNav](https://www.swiftnav.com/store/gnss-sensor-volume-orders/piksi-multi-gnss-module) (Single Module) <br> [SwiftNav](https://www.swiftnav.com/store/accessories-and-receiver-packs/piksi-multi-gnss-receiver-pack) (Receiver pack) | [Tallysman](http://www.tallysman.com/index.php/gnss/distributors/europe/#Switzerland) | - |
| *Notes* | - | Cable length and plug can be specified upon ordering | Plugged to Piksi Multi's 20-pin connector <br> Offers the following interfaces: 2x UART, 1x USB 2.0, Power <br>
**NOTE** if you do not want to build a custom PCB, you could use [this](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-Multi-FTDI-Cable) solution |

|   | RF Module | RF Adapter Board | Dipole Antenna |
| --- | --- | --- | --- |
| *Image* | ![rf_module](https://user-images.githubusercontent.com/15651057/36846837-802aba32-1d5c-11e8-8f29-5a45dbefba0a.png) | ![rf_adapter_board](https://user-images.githubusercontent.com/15651057/36846832-7a3b6af4-1d5c-11e8-9e25-f961797d8a29.png) | ![dipole_antenna](https://user-images.githubusercontent.com/15651057/36846891-c1bbb582-1d5c-11e8-8661-f582e0760537.png) |
| *Name* | XBee | SparkFun | 2.4GHz 2.3dBi hinged dipole antenna |
| *Product* | XBee Pro S2C | SparkFun XBee Explorer Regulated | GW.11.A153 |
| *Datasheet* | [Datasheet](https://www.digi.com/pdf/ds_xbee-s2c-802-15-4.pdf) | [Datasheet](https://cdn.sparkfun.com/datasheets/Wireless/Zigbee/XBee-Regulated-v14.pdf) | [Datasheet](http://www.taoglas.com/wp-content/uploads/2015/08/GW.11.A153.pdf) |
| *Reseller* | [Digikey](https://www.digikey.ch/product-detail/de/digi-international/XBP24CASIT-001/602-1898-ND/6010107) (CHF 26.97) <br> [Mouser](https://www.mouser.ch/ProductDetail/Digi-International/XBP24CASIT-001/?qs=sGAEpiMZZMtJacPDJcUJY3kjkyeRx8RENotsRUENR7hKEERjGvwR3A%3D%3D) (CHF 27.10) | [SparkFun](https://www.sparkfun.com/products/11373) ($ 9.95) <br> [Mouser](https://www.mouser.ch/ProductDetail/SparkFun/WRL-11373?qs=sGAEpiMZZMuC4zZxLL0ZTS7YmDoMVLycoAdFe1iLyD%2fA1jcJhk96SQ%3d%3d) (CHF 9.38) | [DigiKey](https://www.digikey.ch/product-detail/de/taoglas-limited/GW.11.A153/931-1061-ND/2332688) (CHF 8.80) <br> [Mouser](https://www.mouser.ch/ProductDetail/Taoglas/GW11A153?qs=sGAEpiMZZMuBTKBKvsBmlKeUqF0pln9ZjOevKIFMvO0%3d) (CHF 8.41) |
| *Notes* | RF Module to send GPS RTK corrections <br> (e.g., for correction receiving/sending redundancy | RF Adapter board to provide an UART interface for the XBee RF Module | Can be any 2.4GHz dipole antenna with an *RP-SMA Male* Plug ([SMA connectors overview](https://img.banggood.com/thumb/water/upload/2014/04/SMA-and-TNC-Connector1.jpg))|
###
## Base Station
### Graphical overview
![rtk_setup_base_station](https://user-images.githubusercontent.com/15651057/36844735-2f50f534-1d54-11e8-904a-52762bc7dc28.png)
### Components
|   | RTK Module | GPS Antenna | Custom PCB | Processing Unit |
| --- | --- | --- | --- | --- |
| *Image* | ![rtk_module](https://user-images.githubusercontent.com/15651057/36846827-767b498e-1d5c-11e8-8f74-fcf5efcc8777.png) | ![gps_survey_antenna](https://user-images.githubusercontent.com/15651057/36846815-6fb907a8-1d5c-11e8-882f-d8f827bf5318.png) | ![custom_pcb](https://user-images.githubusercontent.com/15651057/36846865-a869ea40-1d5c-11e8-99cd-f51ceddcf6fd.png) | ![processing_unit](https://user-images.githubusercontent.com/15651057/36846833-7c71e7ee-1d5c-11e8-967e-456d2e4ea4a1.png) |
| *Name* | Piksi Multi | GPS Survey Antenna | Custom PCB | Maker board |
| *Product* | Piksi Multi GNSS Module  | Mini Survey Antenna GPS500 | - | UP-CHT01-A10-0464 |
| *Datasheet* | [Datasheet](https://docs.google.com/spreadsheets/d/15BuRP-qEbETppCMlUB7-F0srkmGi4xG1pQqEFO9HACA/edit#gid=0)  | [Datasheet](http://downloads.swiftnav.com/documents/antennas/SwiftNav%20Mini%20Survey%20Antenna%20GPS500%20Specifications%20v1.0.1.pdf) | - | [Datasheet](https://www.mouser.com/ds/2/826/UP-CHT01%20manual%202nd%20Ed-1100434.pdf) |
| *Reseller* | [SwiftNav](https://www.swiftnav.com/store/gnss-sensor-volume-orders/piksi-multi-gnss-module) (Single Module) <br> [SwiftNav](https://www.swiftnav.com/store/accessories-and-receiver-packs/piksi-multi-gnss-receiver-pack) (Receiver pack) | [SwiftNav](https://www.swiftnav.com/store/accessories-and-receiver-packs/gnss-antenna-pack) (Antenna pack) | - | [UpShop](https://up-shop.org/up-boards/43-up-board-4b-32-gb-emmc-memory.html) ($ 129.00) <br> [Mouser](https://www.mouser.de/ProductDetail/AAEON-UP/UP-CHT01-A10-0464?qs=sGAEpiMZZMspCjQQiuQ1fGdkAG55gAhW5vrCHVVPKvngUCTAIh8gmA==) (CHF 156.92) |
| *Notes* | - | - | Plugged to Piksi Multi's 20-pin connector <br> Offers the following interfaces: 2x UART, 1x USB 2.0, Power  <br>
**NOTE** if you do not want to build a custom PCB, you could use [this](https://github.com/ethz-asl/ethz_piksi_ros/wiki/Piksi-Multi-FTDI-Cable) solution | Computer to run the [ethz_piksi_ros](https://github.com/ethz-asl/ethz_piksi_ros) driver |

|   | RF Module | RF Adapter Board | Dipole Antenna |
| --- | --- | --- | --- |
| *Image* | ![rf_module](https://user-images.githubusercontent.com/15651057/36846837-802aba32-1d5c-11e8-8f29-5a45dbefba0a.png) | ![rf_adapter_board](https://user-images.githubusercontent.com/15651057/36846832-7a3b6af4-1d5c-11e8-9e25-f961797d8a29.png) | ![dipole_antenna](https://user-images.githubusercontent.com/15651057/36846891-c1bbb582-1d5c-11e8-8661-f582e0760537.png) |
| *Name* | XBee | SparkFun | 2.4GHz 2.3dBi hinged dipole antenna |
| *Product* | XBee Pro S2C | SparkFun XBee Explorer Regulated | GW.11.A153 |
| *Datasheet* | [Datasheet](https://www.digi.com/pdf/ds_xbee-s2c-802-15-4.pdf) | [Datasheet](https://cdn.sparkfun.com/datasheets/Wireless/Zigbee/XBee-Regulated-v14.pdf) | [Datasheet](http://www.taoglas.com/wp-content/uploads/2015/08/GW.11.A153.pdf) |
| *Reseller* | [Digikey](https://www.digikey.ch/product-detail/de/digi-international/XBP24CASIT-001/602-1898-ND/6010107) (CHF 26.97) <br> [Mouser](https://www.mouser.ch/ProductDetail/Digi-International/XBP24CASIT-001/?qs=sGAEpiMZZMtJacPDJcUJY3kjkyeRx8RENotsRUENR7hKEERjGvwR3A%3D%3D) (CHF 27.10) | [SparkFun](https://www.sparkfun.com/products/11373) ($ 9.95) <br> [Mouser](https://www.mouser.ch/ProductDetail/SparkFun/WRL-11373?qs=sGAEpiMZZMuC4zZxLL0ZTS7YmDoMVLycoAdFe1iLyD%2fA1jcJhk96SQ%3d%3d) (CHF 9.38) | [DigiKey](https://www.digikey.ch/product-detail/de/taoglas-limited/GW.11.A153/931-1061-ND/2332688) (CHF 8.80) <br> [Mouser](https://www.mouser.ch/ProductDetail/Taoglas/GW11A153?qs=sGAEpiMZZMuBTKBKvsBmlKeUqF0pln9ZjOevKIFMvO0%3d) (CHF 8.41) |
| *Notes* | RF Module to send GPS RTK corrections <br> (e.g., for correction receiving/sending redundancy | RF Adapter board to provide an UART interface for the XBee RF Module | Can be any 2.4GHz dipole antenna with an *RP-SMA Male* Plug ([SMA connectors overview](https://img.banggood.com/thumb/water/upload/2014/04/SMA-and-TNC-Connector1.jpg))|

Prices: 2018/03/01