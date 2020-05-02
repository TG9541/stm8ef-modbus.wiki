# C0135 Original Firmware Properties

## General Observations

### Instable behavior under certain conditions

One device operated with the stock firmware replied with "random data" on any MODBUS node-ID used by the master when it was powered by a weak power supply. 

Such a behavior isn't good news for anyone who operates a bus system that needs to be somewhat dependable as it will inevitably jam communication with all devices connected to the same bus.

### MODBUS timing requirements violation

As documented [in STM8 eForth issue #238](https://github.com/TG9541/stm8ef/issues/238#issuecomment-451665398), the original firmware tested violates the MODBUS timing requirement "minimum 3.5 RS485 char times from request to response": 
![timing](https://user-images.githubusercontent.com/5466977/50725975-9a6fb980-1106-11e9-9fe5-037dfda24a91.png)

The answer comes immediately, which will may result in RS485 bus collisions.

### Generally unpredictable behavior

* Using FC06 to write 0 to holding registers 0 sometimes in "values written correctly", sometimes in "Error: invalid data" and sometimes results in activation of relay 1. In this case using FC01 for reading coil 1 returns "1"!
* Using FC06 to write 0 to holding registers 1 results in toggling between success and "Error: invalid data"
* Unsupported FCs result in a time out, not in the Exception Code specified by MODBUS

It's likely that the original firmware has more surprises to offer.

### FC15 not supported

Setting multiple coils with FC15 results in a time-out. There is a non standard way for switching on all relays (using FC05 to write 1 to coil 255) but there is no obvious way for switching them off.

## Available Examples

### Andrey Fedorov's demonstration

@anklimov [provided a useful demonstration](http://www.bizkit.ru/en/2018/12/13/7222/) of the original C0136 MODBUS RTU relay board features using QModMaster.

### Vendor Examples
Different vendors provide the following description for the set-up of the board:

``` 
Modbus RTU Command
Baud Rate: 9600 8 NONE 1
Send hex
Hexadecimal reception
Steps:
1. Software setting the baud rate
2. Set the address (device address used to communicate)
```

Since the device doesn't use the binary MODBUS protocol, the "send hex" and "Hexadecimal reception" are likely settings for the (unknown) software used for the following examples.  

The example continues with the following session log:
```
Set the address is: 01
00 06 40 00 00 01 5c 1b
Set the address is: 02
00 06 40 00 00 02 1c 1a
Read address
00 03 40 00 00 01 90 1b
```

The address for the node-id given is 4000hex (16384dec). For MODBUS this is a highly unusual address: it's in fact out-of-range for FC06 "Set Single (Holding) Register". A likely explanation is that the stock firmware uses the MODBUS address as a pointer into the device memory space (0x4000 is the start address of the STM8S EEPROM area).

No example is given for setting the communication properties, so we have to assume for now that there is no way to configure baud rate, start/stop bits or any delays.

``` 
Read the software version
00 03 00 04 00 01 c4 1a // [month] broadcast read (only by one device, for all addresses practical, easy to test)
0,003,000,800,010,419 [years] // broadcast read (only by one device, for all addresses practical, easy to test)
00 03 00 10 00 01 84 1e [hour, minute] // broadcast read (only by one device, for all addresses practical, easy to test)
Read the hardware version (PCB version)
0,003,002,000,018,411 // broadcast read (only by one device, for all addresses practical, easy to test)
```

The use of FC03 "Read Holding Registers" is also interesting. Based on the hypothesis that commas and blanks in the 2nd and 4th line are the result of manual editing it can be assumed that it's really `00 03 00 08 00 01 04 19` (years) and `00 03 00 20 00 01 84 11` (PCB version).

The example for FC05 "Write Single Coil" is a bit dubious since for switching on ("open") relais (or "coils" in MODBUS lingo) a non-zero data value is applied. The standard requires this to be FF00hex. 
``` 
[1 Address]
The 1st relay open
01 05 00 01 01 00 9d 9a
Relay 1 closed
01 05 00 01 00 00 9c 0a
The 2nd relay open
01 05 00 02 01 00 6d 9a
2 Relay Off
01 05 00 02 00 00 6c 0a
The 3rd relay open
01 05 00 03 01 00 3c 5a
3 Relay Off
01 05 00 03 00 00 3d ca
4 relay open
01 05 00 04 01 00 8d 9b
4 Relay Off
01 05 00 04 00 00 8c 0b
All off
01 05 00 ff 00 00 fd fa
All light
01 05 00 ff ff ff fc 4a
```

The last example uses a non-standard way of switching on or off all relays. 

More tests with the stock firmware are required to learn more about these "solutions" and if other FCs are supported (e.g. FC15 which should normally be used for switching multiple coils).
