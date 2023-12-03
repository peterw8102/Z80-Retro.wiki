In my own development I make good use of cross assemblers on a host computer (generally ZMAC at the moment). The automate the process of downloading code during frequent edit/test cycles I make use of a simple data transfer protocol using port B on the Z80 SIO. In my case this connects to a Raspberry Pi. The Z80 system operates as a master in this configuration and sends commands to the Pi for data. Data can be read and written using this protocol. Before I'd added SDCard support I used the Pi as a mass storage device and could emulate a disk.

The protocol is not particularly sophisticated and the two sides can very occassionally get out of sync and need reset of the Z80. This happens infrequently enough that I've not looked into improving it.

The SIO is configured to operate at 460,800bps (assuming a 14.74MHz crystal) so data transfer is very fast.

The Z80 side library blocks and polls for data from the Pi rather than use interrupts. In this mode I've not had to add any hardware flow control.

# Protocol

# Z80 to Slave

Each transfer from the Z80 to the slave starts with a five byte header. The first two bytes are an introductory 0x55, 0xAA. The slave ignores all data until this sequence is seen.

The next byte is the command code - what the Z80 wants to do.

The final two bytes are the number of bytes in the payload (i.e. excluding the four bytes in the header). The payload length can be zero.

If the payload length in the header is non-zero then the header is followed by the number of bytes specified in the header. Finally a checksum byte is sent after the payload (if there is no payload then there is no checksum byte - the checksum only applies to the content of the body).

The checksum is very simply the sum of all the bytes in the payload, modulo 256.

+-------+-------+-------+--------+------------+---------------+----------|
| 0x55  | 0xAA  | CMD   |Len LSB | Length MSB | ...Payload... | Checksum |
+-------+-------+-------+--------+------------+---------------+----------|
