SDCards are physically addressed as an array of 512 byte blocks. Depending on the type of card the hardware interface either uses a byte address (original SDSC cards) into the card or a block number (SDHC/SDXC) [note 1]. ZIOS can access either device type and presents an API that uses the block number for either card type.

**Header/Boot Table**

The first block on the SDCard is used by ZIOS to store an image directory. This is a fixed sized structure containing 16 entries (ENTRIES), each entry is 23 bytes in size (ENTSIZE). The structure and sizes are defined in [zloader/cmdsdboot.asm](https://github.com/peterw8102/Z80-Retro/blob/master/zloader/cmdsdboot.asm).

The structure is flexible and allows an image to be booted from any location on the SDCard. This structure and the boot process is completely independent of the 4MB logical disk structures discussed elsewhere in ZIOS. For example, it's perfectly possible to load an OS from somewhere on an SDCard and have that OS take over management of the entire SDCard.

Each record in the boot table has the following structure:

|Offset  |Name       |Size|Description|
|------- |-----------|----|-----------|
|  00h   | TYPE      | 1  | 0: unused, 1: used, 2: ZIOS partition |
|  01h   | ID        | 1  | Unique numeric ID for this boot entry |
|  02h   | NAME      | 8  | Friendly name for this image |
|  0Ah   | DEVICE    | 1  | The SDCard number. 0 or 1 |
|  0Bh   | SD_ADDR   | 4  | The SDCard block number at which this image starts |
|  0Fh   | LOAD_ADD  | 2  | The base address in Z80 application memory into which this image should be loaded |
|  11h   | LENGTH    | 2  | Number of bytes to load. Note that the ma |
|  13h   | EXEC_ADDR | 2  | Once loaded jump to this address to start the image |
|  15h   | FLAGS     | 1  | Bit 0: If set then initialise ZIOS support (RST 30h, interrupts) before running the application* |
|  16h   | UNUSED    | 1  | Not currently used |

The application loaded can either take complete control of the hardware (for example something like Fuzix) or can build on top of the ZIOS hardware library and RST 30h API. An example of the latter would be this projects CP/M BIOS which doesn't include any hardware support and instead makes use of the ZIOS API.

**Notes**

[1] Support for SDHC cards and block addressing has been kindly contributed by [joliverosh](https://github.com/joliverosh)