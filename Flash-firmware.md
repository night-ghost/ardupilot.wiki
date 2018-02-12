The firmware file to flash is in latest.zip on https://github.com/night-ghost/ardupilot

# Flash via dfu-util

OPBL is not supported because of different address of binary, so to flash you have to put the Revo in DFU mode (short the BL pin on board while you plug the USB) and then use dfu-util command:

At first enter the board to DFU mode.

Then:
for Revo/RevoMini boards:
```
dfu-util -a 0 --dfuse-address 0x08000000 -D /path/to/revomini_Revolution.bin
```
for AirbotF4 boards:
```
dfu-util -a 0 --dfuse-address 0x08000000 -D /path/to/revomini_Airbot.bin
```
for AirbotV2 boards:
```
dfu-util -a 0 --dfuse-address 0x08000000 -D /path/to/revomini_AirbotV2.bin
```