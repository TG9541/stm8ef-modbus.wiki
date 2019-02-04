# Installation
1. Download [firmware with SWIMCOM](https://github.com/TG9541/stm8ef/releases/tag/2.2.23.pre2)
2. Flash firmware to supported device [STM8S103F3P6 Breakout Board](https://github.com/TG9541/stm8ef/wiki/Breakout-Boards#stm8s103f3p6-breakout-board)
```bash 
stm8flash -c stlinkv2 -p stm8s103f3 -w bin/out/SWIMCOM/SWIMCOM.ihx
```
Reset to factory defaults should be applied if needed.
```bash 
stm8flash -c stlinkv2 -p stm8s103f3 -w bin/tools/stm8s103FactoryDefaults.bin
```
For working with SWIMCOM firmware [the setup for "Other Boards"](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#other-target-boards) is suggested.

3. Upload the code from this repository to the device