The board design is open source and is available on [Open Source Hardware Lab](https://oshwlab.com/peterw8102/simple-z80).

There's a lot of details on the hardware on that link, this repo primarily deals with the software. As an overview of what the system provides:

+ 512K SRAM + 512K Flash memory in 16K pages and 4M address range
+ SIO/0 dual UART (can use SIO/2)
+ Z80 CTC
+ SD Card interface. Pins suitable for the breakout board I have.
+ Second SD Card interface (not currently supported in the softare). Allows two cards but more importantly easy copying between them for cloning. The second connector could also be used for any SPI peripheral with suitable software.
+ Exported SPI interface. Includes two spare device select lines, also exported, allowing connection to external SPI devices
+ DS1704+ real time clock with battery backup
+ i2c interface (used for the clock and available on headers to connect external devices)
+ A 60 pin expansion connector with exports the 22bit extended address bus (4MB address space)

[Separate VGA video interface card](https://oshwlab.com/peterw8102/8bit-video-card) an [PIO, Keyboard and Sound Card](https://oshwlab.com/peterw8102/z80-pio-keyboard-sound) boards are also available.
