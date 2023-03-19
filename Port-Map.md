The [Z80 retro computer board](https://oshwlab.com/peterw8102/simple-z80) has the following I/O ports:

## Memory page management

The hardware supports a logical address space of 4MB comprising 256x16K memory pages. The 16bit/64K address space is split into 4x16K blocks. Any of the 256 pages can be mapped into any of the 4 physical address blocks. The base CPU card comprises 512K of flash and 512K of static RAM, 32 pages each. After power-on/reset the hardware page select is disabled and (usually*) the first four pages of Flash memory are mapped into the Z80 address space.

**NOTE** * There is a jumper on the card to select whether Flash or SRAM is mapped to the Z80 after a reset. I previously used the SRAM first and used a Raspberry Pi to take control of the bus and write code directly into the RAM. I don't use this now that I've enough software and a Flash programmer!

**NOTE** after a reset memory paging is disabled. This usually means the first 64K of Flash memory is mapped into the Z80 memory map. The ZLoader code copies itself to RAM, enables memory paging and maps RAM into the Z80 address space.

**NOTE** these registers are write only. There's no mechanism to read the currently configured memory pages.

|Port|Description|
|--|-----------------------------------------------------|
|60|Page to map to the first 16K block of Z80 physical memory (block 0)|
|61|Page to map to the second 16K block of Z80 physical memory (block 1)|
|62|Page to map to the third 16K block of Z80 physical memory (block 2)|
|63|Page to map to the fourth 16K block of Z80 physical memory (block 3)|

## General H/W Control Registers

### Port 64/65 (output)

|Bit|Description|
|--|-----------------------------------------------------|
|0|controls whether page mapping is enabled. It is **not** after a reset. Writing 1 to this port enables block mapping into memory pages|
|1|i2c data output|
|2|SDCard 1 select (SPI_S1) and LED1 (SDCard 1)|
|3|SDCard 2 select (SPI_S2) and LED2 (SDCard 2) |
|4|SPI_S3/LED3 - uncommitted SPI device select|
|5|SPI_S4/LED4 - uncommitted SPI device select|
|6|SPI_S5/LED5 - uncommitted SPI device select|

**NOTE:** The i2c **clock** is wired to A0. To write out a single bit to the i2c interface first write to bit 1 on port 64h *and then* write the same value to port 65h. This will transition the i2c clock and stroke a single bit.

### Port 64 (input)

|Bit|Name|Description|
|--|-----|------------------------------------------------|
|0|MISO| Input data bit for the SPI interface |
|1|i2cDA| Input data bit for the i2c interface |
|2|i2cCL| Input value of the i2c clock |
|3|CARD1| High if SDCard 1 contains an SDCard (see below) |
|4|CARD2| High if SDCard 2 contains an SDCard (see below) |
|5|DIP0 | DIP Switch bit 0 |
|6|DIP1 | DIP Switch bit 1 |
|7|DIP2 | DIP Switch bit 2 |

**NOTE:** If the SDCard adaptor is NOT present then the CARDx signals will also be high. There's no way to distinguish between adaptor missing or adaptor present and card installed. Generally there should *always* be an adaptor inserted into the SDCard 0 slot.

### Port 68/69 (SPI Output)

Both port 68 and 69 reference the same output port and controls the SPI output. Writing to port 68 sets the data line with the SPI_CLK line **low**. Writing to port 69 sets the data line with the clock **high**. To strobe data out write to port 68 then the same data to port 69. This will set the data and toggle the clock line.

|Bit|Description|
|--|-----------------------------------------------------|
|0|SPI data line|

## Z80 CTC - Counter Timer Chip

For details on programming this device reference the [Z80 Peripheral User Manual](http://www.z80.info/zip/um0081.pdf).

|Port|Description|
|--|-----------------------------------------------------|
|40|CTC Channel 0|
|41|CTC Channel 1|
|42|CTC Channel 2|
|43|CTC Channel 3|

## Z80 SIO - Serial I/O (UART)

The SIO contains two serial controllers named port A and port B. Each has a control and a data register. [See the SIO data sheet for details](https://www.mouser.co.uk/datasheet/2/450/ps0183-36189.pdf) or the [Z80 Peripheral User Manual](http://www.z80.info/zip/um0081.pdf) for programming details.

|Port|Description|
|--|-----------------------------------------------------|
|80|SIO port B data register|
|81|SIO port A data register|
|82|SIO port B control register|
|83|SIO port A control register|



