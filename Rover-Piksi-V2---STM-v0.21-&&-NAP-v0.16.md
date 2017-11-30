The following configuration assumes you are using **UART B** to plug Piksi to the on-board PC and an Xbee is attached to **UART A** of Piksi. 

Remember to adjust baudrate settings in ROS driver!

Each parameter "XXX.YYY" is located in the "Settings" tab of Swiftnav console, in section "XXX" and is called "YYY".

The following tables shows only the parameters that are **different** form the default ones, i.e. the ones you need to change!

| Parameter (Section Name)                       | Value       | Description                              |
|----------------------------------------------- |-------------|------------------------------------------|
|`uart_uarta.sbp message mask`                   | 0           |do not send anything over Xbee.           |
|`uart_uarta.configure telemetry radio on boot`  | False       |do not configure radio on uart A.         |
|`uart_uarta.baudrate`                           | 115200      |baudrate Xbee.                            |
|`uart_uartb.sbp message mask`                   | 65535       |send every message to the on-board PC.    |
|`uart_uartb.configure telemetry radio on boot`  | False       |do not configure radio on uart B.         |
|`uart_uartb.baudrate `                          | 460800      |baudrate connection with on-board PC.     |

**Once you change `uart1.baudrate` then you will have to close and open the console again and used the new badrate: 460800.**