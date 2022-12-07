The [Z80 retro computer board](https://oshwlab.com/peterw8102/simple-z80) has the following I/O ports:

## Memory page management

**NOTE** after a reset memory paging is disabled. This usually means the first 64K of Flash memory is mapped into the Z80 memory map. The ZLoader code copies itself to RAM, enables memory paging and maps RAM into the Z80.

**NOTE** these registers are write only. There's no mechanism to read the currently configured memory pages.

|Port|Description|
|--|-----------------------------------------------------|
|60|Block to map to the first 16K of Z80 physical memory (page 0)|
|61|Block to map to the second 16K of Z80 physical memory (page 1)|
|62|Block to map to the third 16K of Z80 physical memory (page 2)|
|63|Block to map to the fourth 16K of Z80 physical memory (page 3)|

## General H/W Control Registers

### Port 64 (output)

|Bit|Description|
|--|-----------------------------------------------------|
|0|controls whether page mapping is enabled. It is **not** after a reset. Writing 1 to this port enables block mapping into memory pages|
|1|i2c data output|
|2|SDCard 1 select (SPI_S1) and LED1 (SDCard 1)|
|3|I2C Clock|
|4|SDCard 2 select (SPI_S2) and LED2 (SDCard 2) |
|5|SPI_S3/LED3 - uncommitted SPI device select|
|6|SPI_S4/LED4 - uncommitted SPI device select|
|7|SPI_S5/LED5 - uncommitted SPI device select|

### Port 64 (input)

|Bit|Name|Description|
|--|-----|------------------------------------------------|
|0|MISO| Input data bit for the SPI interface |
|1|i2cDA| Input data bit for the i2c interface |
|2|i2cCL| Input value of the i2c clock |
|3|CARD1| Low if SDCard 1 contains an SDCard |
|4|CARD2| Low if SDCard 2 contains an SDCard |
|5|DIP0 | DIP Switch bit 0 |
|6|DIP1 | DIP Switch bit 1 |
|7|DIP2 | DIP Switch bit 2 |


### Port 68/69 (SPI Output)

Both port 68 and 69 reference the same output port and controls the SPI output. Writing to port 68 sets the data line with the SPI_CLK line **low**. Writing to port 69 sets the data line with the clock **high**. To strobe data out write to port 68 then the same data to port 69. This will set the data and toggle the clock line.

|Bit|Description|
|--|-----------------------------------------------------|
|0|SPI data line|

## General H/W Control Register 2

|Port|Bit|Description|
|----|---|-----------------------------------------------------|
|64|0|controls whether page mapping is enabled. It is **not** after a reset. Writing 1 to this port enables block mapping into memory pages|
|64|1|i2c data output|
|64|2|SDCard 1 select (SPI_S1) and LED1 (SDCard 1)|
|64|3|I2C Clock|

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
|83|SIO port A data register|



