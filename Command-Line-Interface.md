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

