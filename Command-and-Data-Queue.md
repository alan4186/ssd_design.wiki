These modules are not designed just yet but here are some assumptions I have made based on the requirements of the [Flash Interface](https://github.com/alan4186/ssd_design/wiki/Flash-Interface) module.

## Initial Requirements - Could Change
- separate queues for flash modes and for data input
- mode queue will be a fifo
- data queue will be a fifo, if the fifo is not empty a read request will be made ASAP so that the byte is available in the first state of a data/address/command input.  
- Logic is needed to make the first read request independent of the current flash mode so if the data queue is empty when more data is added that data becomes available.
