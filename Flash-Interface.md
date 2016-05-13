To get started, I am working with Micron's MT29F32G08CBACAWP:C and MT29F32G08CBADAWP:D.  These are 32Gbit MLC nand flash chips with 8 bit asynchronous interfaces.  I chose them because they were relatively cheep and available in small quantities at the time.  Interfacing with the asynchronous interfaces on these devices should also be easier (but slower) than working with a synchronous interface. 

## Flash Interface Module Description
###This module should should:
- set the appropriate controls signals on the flash depending on the current mode of the flash.
- set appropriate signals so the CPU module will know when to latch input or output data

### This module dose not:
- generate commands such as 'read status' or 'program page'
- this module will probably not be responsible for latching the DQ bus.  This will be done by a CPU module of some sort to eliminate latency.
 
### FSM Description
Most of this module consists of a Finite State Machine.  A state exists for each 'mode' of the flash:
- Standby
- Bus Idle
- Command Input
- Address Input
- Data Input
- Data Output
- Write Protect

Some modes have more than one state e.g. COMMAND_INPUT_0 and COMMAND_INPUT_1.  For most of the stats this is because data is latched on the rising or falling edge of a control signal.  For a command input, the 0 state sets the WE# signal low and the 1 state sets WE# high.