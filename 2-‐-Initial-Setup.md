## Install the microSD card ##

Disk images and other files are stored on a microSD card. Before powering on the ESP32-FDC-SDS, install a FAT-16 formatted microSD card in the slot located under the ESP32 USB connector.

## Accessing the Command Line ##

Attach the USB cable to your computer and the ESP32. Using a terminal emulation program such as `TeraTerm` on Windows or `Serial` on Mac, connect to the serial port at 115.2K. Pressing ENTER on your keyboard should present you with the `ESP FDC+>` command prompt. Enter `?` to see a list of commands.

## Connecting to WiFi (Optional) ##

The ESP32-FDC-SDS may be connected to your WiFi network. Connecting the ESP32-FDC-SDS to your WiFi network allows you to access the command line through Telnet and manage files on the microSD card with an FTP client. Once connected to your WiFi network, the ESP32-FDC-SDS only needs power and no longer needs to be connected to your host computer. Connecting the ESP32-FDC-SDS to your WiFi network is done by entering the `ssid` and `pass` commands:

```
ESP32 FDC+> ssid <enter the SSID for your wifi network>
* ESP32 FDC+> pass <enter the password for your WiFi network>
```

Note: the `*` in front of the `ESP32 FDC+>` prompt indicates that your configuration has changed.

WiFi diagnostic information should display on your screen. The IP address of your ESP32-FDC-SDS should be displayed on the screen after successfully connecting to your WiFi network.

The status of your WiFi connection can be displayed at any time with the `wifi` command:

```
ESP32 FDC+>wifi
WiFi Enabled

WiFi SSID: ALPHA
WiFi PASS: ******

WiFi Status: Connected
WiFi IP Address: 192.168.94.213
```

## Connecting to the FDC+ ##

Connect the ESP32-FDC-SDS (DTE) serial port to your FDC+ (DCE) serial port using a straight 25-pin male to 9-pin female RS-232 cable. Verify that your FDC+ is configured to use the Serial Drive Server.

The ESP32-FDC-SDS baud rate must be set to match that of the FDC+ using the `baud` command:

`* ESP32 FDC+>baud 403200`

Power on your S100 system. The ESP32 blue LED should start flashing which indicates valid data is being received from the FDC+. If the blue LED does not flash, verify you have the correct baud rate and correct cable. You may also use the `status` command to display FDC+ communication diagnostic information.

## Save the Configuration ##

Save your configuration using the `save` command:

```
* ESP32 FDC+>save
Configuration saved.
ESP32 FDC+>
```

Note: the `*` in front of the `FDC+>` prompt is no longer there indicating that your current configuration has been saved.

Your ESP32-FDC-SDS is now ready for use!
