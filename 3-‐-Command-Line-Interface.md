## Command List ##

| Command | Alias | Parameters | Description |
| --- | --- | --- | --- |
| BAUD | &nbsp; | 9600, 19200, 38400, 57600, 76800, 230400, 403200, 460800 | Sets the Serial Port to the specified baud rate. This speed must match the FDC+ baud rate. |
| CLEAR | &nbsp; | &nbsp; | Clear FDC+ statistics |
| COPY | CP | _src_ _dst_ | Copy file on microSD card from _src_ to _dst_ |
| DELETE | ERA, RM | _filename_  Delete _filename_ from microSD card |
| DIR | LS | &nbsp; | List files on microSD card |
| DUMP | &nbsp; | &nbsp; | Dump FDC+ track buffer |
| EXEC | &nbsp; | _filename_ | Execute _filename_ batch file |
| LOOPBACK | &nbsp; | &nbsp; | Serial port loopback test |
| MOUNT | &nbsp; | 0-3 _filename_ | No parameters: list mounted drives<br /><br />Mount _filename_ on drive 0-3 |
| PASS | &nbsp; | _password_ | Set WiFi password |
| REBOOT | &nbsp; | &nbsp; | Reboot ESP32-FDC-SDS device |
| RENAME | REN, MV | _old_ _new_ | Rename _old_ filename to _new_ filename |
| SAVE | &nbsp; | &nbsp; | Save configuration to NVRAM |
| SSID | &nbsp; | _ssid_ | Set WiFi SSID |
| STATS | &nbsp; | &nbsp; | Display FDC+ statistics |
| TYPE | CAT | _filename_ | Display _filename_ |
| UNMOUNT | UMOUNT | 0-3 | Unmount drive 0-3 | 
| UPDATE | &nbsp; | &nbsp; | Update firmware with `update.bin` |
| VERSION | &nbsp; | &nbsp; | Dispay firmware version |
| WIPE | &nbsp; | &nbsp; | Wipe NVRAM configuration |
| WIFI | &nbsp; | ON or OFF | No parameters: display WiFi status<br /><br />Turn WiFi ON of OFF |

## Batch Files ##

If a command is entered that is not one of the intrinsic commands listed above, the system will search for a filename matching the entered command with a `.BAT` extension. For example, if `BASIC5` was entered, the system would look for a file named `BASIC5.BAT` and execute the file if found. If a file named `AUTOEXEC.BAT` is on the microSD card, that file will be executed automatically when the device is booted.

```
ESP32 FDC+>mount
Drive 0: cpm22b23-56k.dsk
Drive 1: games.dsk
Drive 2: [ NOT MOUNTED ]
Drive 3: [ NOT MOUNTED ]
* ESP32 FDC+>type basic5.bat
mount 0 "Disk BASIC 5.0.dsk"
mount 1 "Games on 300-5-F.dsk"
umount 2
umount 3
* ESP32 FDC+>basic5
Drive 0: unmounted
Drive 0: mounted as 'Disk BASIC 5.0.dsk'.
Drive 1: unmounted
Drive 1: mounted as 'Games on 300-5-F.dsk'.
```

```
ALTMON 1.3 
*BOOT 
MEMORY SIZE? 
LINEPRINTER? Q
HIGHEST DISK NUMBER? 1
HOW MANY FILES? 2
HOW MANY RANDOM FILES? 2

40259 BYTES FREE
ALTAIR BASIC 5.0 [14JUL78]
[DISK EXTENDED VERSION]
COPYRIGHT 1978 BY MITS INC.
OK
MOUNT 0
OK
FILES
PIP       BOMBER    3DTTT     
OK
```