# stm8ef-modbus

The Wiki documents properties and application of a lightweight MODBUS implementation in [STM8 eForth](https://github.com/TG9541/stm8ef/wiki).

Using STM8 Forth for MODBUS has many advantages: while the implementation is extraordinarily compact it gives applications access to many advanced architectural features like independent I/O-locic execution in the background, an on-line interpreter, compilation of logic the application, and more!

The MODBUS implementation covers basic FCs and implements a subset of [MODBUS V1.1b](http://www.modbus.org/docs/Modbus_Application_Protocol_V1_1b.pdf) which covers use cases of simple MODBUS servers (i.e. dependent end nodes). Right now there is no MODBUS master implementation but the code in this repository can be re-used to write one.

## Supported MODBUS Function Codes 

`MBSERVER` contains MODBUS function plug-ins with the following function codes (FC):  

FC | Description | Support
-|-|-
**1**| **Read Coils** | implemented
**2** | **Read Discrete Inputs** | implemented (limit to "8bit aligned")
**3** | **Read Holding Registers** | implemented (variables in RAM)
**4** | **Read Input Registers** | implemented
**5** | **Write Single Coil** | implemented
**6** | Write Single (Holding) Register | implemented
**15** | **Write Multiple Coils** | implemented
16 | **Write Multiple Registers** | partial

## Architecture

The architecture is "layered" and very simple: 

Layer|Source file|Description
-|-|-
5|`C0135/board.fs` or `main.fs`|configuration and application layer
4|`MBSERVER`|MODBUS FC plug-ins
3|`MBPROTO`|MODBUS protocol layer
2|`UARTISR`|buffered UART communication
1|`BUSCTRL`|bus access (i.e. RS485 direction control)
0|STM8 eForth|lightweight interactive multi-tasking OS with interpreter and compiler 
