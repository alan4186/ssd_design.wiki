To get started, I am working with Micron's MT29F32G08CBACAWP:C and MT29F32G08CBADAWP:D.  These are 32Gbit MLC nand flash chips with 8 bit asynchronous interfaces.  I chose them because they were relatively cheep and available in small quantities at the time.  Interfacing with the asynchronous interfaces on these devices should also be easier than working with a synchronous interface. 

## Flash Interface Module Description
This module should should:
- accept read/write/status commands from an external module for a single chip or channel.
- execute given commands without the need for any other module