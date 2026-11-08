## Install the microSD card ##

Disk images and other files are stored on a microSD card. Before powering on the ESP32-FDC-SDS, install a FAT formatted microSD card in the slot located under the ESP32 USB connector.

## Accessing the Command Line ##

Attach the USB cable to your computer and the ESP32. Using a terminal emulation program such as `TeraTerm` on Windows or `Serial` on Mac, connect to the serial port at 115.2K. Pressing ENTER on your keyboard should present you with the `ESP FDC+>` command prompt. Enter `?` to see a list of commands.

## Connecting to WiFi (Optional) ##

The ESP32-FDC-SDS may be connected to your WiFi network. Connecting the ESP32-FDC-SDS to your WiFi network allows you to access the command line through Telnet and manage files on the microSD card with an FTP client. Once connected to your WiFi network, the ESP32-FDC-SDS only needs power and no longer needs to be connected to your host computer. Connecting the ESP32-FDC-SDS to your WiFi network is done by entering the `ssid` and `pass` commands:

```
ESP32 FDC+> ssid <enter the SSID for your wifi network>
* ESP32 FDC+> pass <enter the password for your WiFi network>
* ESP32 FDC+> wifi on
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

Connect the ESP32-FDC-SDS (DTE) serial port to your FDC+ (DCE) serial port using a straight 25-pin male to 9-pin female RS-232 cable. You should not need a null-modem cable or adapter. Verify that your FDC+ is configured to use the Serial Drive Server and note the baud rate.

The ESP32-FDC-SDS baud rate must be set to match that of the FDC+ using the `baud` command:

`* ESP32 FDC+>baud 403200`

Power on your S100 system. The ESP32 blue LED should start flashing which indicates valid data is being received from the FDC+. If the blue LED does not flash, verify you have the correct baud rate and correct cable. You may also use the `stats` command to display FDC+ communication diagnostic information:

```
ESP32 FDC+>stats
FDC+ Connection Status: Connected

FDC+ Baud Rate: 460800 (460929)

STAT: 00000182
READ: 00000000
WRIT: 00000000
ERRS: 00000000
TOUT: 00000000
Last STAT : FF 00 0F 00
Last READ : 
Last WRIT : 
Last Error: 
```

## Save the Configuration ##

Save your configuration using the `save` command:

```
* ESP32 FDC+>save
Configuration saved.
ESP32 FDC+>
```

Note: the `*` in front of the `ESP32 FDC+>` prompt is no longer there indicating that your current configuration has been saved.

## Copy Disk Images to microSD Card ##

Copy disk images to the microSD card by connecting the microSD card to your host computer or by using FTP. Sample disk images can be found in `SDCARD` directory of the repository.

## FTP Username and Password

FTP Username: `fdc`  
FTP Password: `fdc`  
FTP Hostname: `ESP32-FDC-SDS`

Note: The FTP server on the ESP32 will only accept one FTP connection at a time. If your software defaults to using multiple connections, it will most likely fail to work. Example of the multiple connection setting in FileZilla:

![FileZilla](https://github.com/user-attachments/assets/2e388638-6615-4345-ad98-63d48d15a4ef)

WinSCP maximal number of transfers and use multiple connections:

![WinSCP](https://github.com/user-attachments/assets/843f301d-dc3c-4b86-88b0-ce2aed504605)

## Mount Disk Image ##

Mount disk images to virtual drives 0 through 3:

```
* ESP32 FDC+>mount 0 cpm22b23-56k.dsk
Drive 0: mounted as 'cpm22b23-56k.dsk's.
* ESP32 FDC+>mount 1 games.dsk
Drive 1: mounted as 'games.dsk's.
* ESP32 FDC+>mount
Drive 0: cpm22b23-56k.dsk
Drive 1: games.dsk
Drive 2: [ NOT MOUNTED ]
Drive 3: [ NOT MOUNTED ]
```

Note: Use the `save` command to automatically mount the currently mounted drives at next boot.

Your ESP32-FDC-SDS is now ready for use!

```
ALTMON 1.3 
*BOOT 

56K CP/M 2.2b v2.3
For Altair 8" Floppy

A>ls
Name    Ext Bytes   Name    Ext Bytes   Name    Ext Bytes   Name    Ext Bytes
ACOPY   COM    4K | LADDER  COM   40K | NSWP    COM   12K | SURVEY  COM    2K
AFORMAT COM    4K | LADDER  DAT    2K | OTHELLO COM   12K | SYSGEN  COM    2K
ASM     COM    8K | LOAD    COM    2K | PCGET   COM    2K | TICTAK  BAS    4K
CRC     COM    4K | LS      COM    4K | PCPUT   COM    2K | VIEW    COM    2K
DDT     COM    6K | LUNAR   BAS    4K | PIP     COM    8K | WM      COM   12K
DUMP    COM    2K | M80     COM   20K | STARINS BAS    8K | WM      HLP    4K
ED      COM    6K | MAC     COM   12K | STARTRK BAS   20K | XSUB    COM    2K
IOBYTE  TXT    2K | MBASIC  COM   24K | STAT    COM    6K
L80     COM   12K | MOVCPM8 COM   12K | SUBMIT  COM    4K
34 File(s), occupying 270K of 296K total capacity
25 directory entries and 26K bytes remain on A:
A>ls b:
Name    Ext Bytes   Name    Ext Bytes   Name    Ext Bytes   Name    Ext Bytes
CATCHUM COM   30K | LADDER  DAT    2K | PCGET   COM    2K | SYSGEN  COM    2K
CATCHUM DAT    2K | LS      COM    4K | PCPUT   COM    2K | TICTAK  BAS    4K
CATCONF COM   22K | LUNAR   BAS    4K | PIP     COM    8K | VIEW    COM    2K
CHASE   BAS    4K | MBASIC  COM   24K | STARINS BAS    8K | WM      COM   12K
DUMP    COM    2K | MOVCPM  COM   12K | STARTRK BAS   20K | WM      HLP    4K
LADCONF COM   22K | NSWP    COM   12K | STAT    COM    6K
LADDER  COM   40K | OTHELLO COM   12K | SURVEY  COM    2K
26 File(s), occupying 264K of 296K total capacity
31 directory entries and 32K bytes remain on B:
A>
```


