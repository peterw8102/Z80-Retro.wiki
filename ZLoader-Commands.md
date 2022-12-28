Summary of each of the (current) commands available in ZLoader 1.18.

**NOTE** the current command set is somewhat obscure comprising short character codes, eg `D` for dump memory `DM` for dump memory block, `DI` for disassemble. This worked when there were a limited number of functions however as it's grown the command set has become a bit of a pain to remember, also resulting in somewhat inefficient code. The (hopefully) next version will replace the command parser with a sensible word based system with an 'alias' mechanism so people can add their own short codes.

Table 1 shows commands available in the 'default' (on boot) mode, table 2 shows replacement/additional commands available in the debugger mode. To switch between the two modes use the `T` command.

| Command         | Description     |
|-----------------|-----------------|
| BO              | Boot from Raspberry Pi. Loads the default image configured on the Pi. Download is via the block protocol.|
| BO-             | As BO but don't execute the code |
| BOS?            | List executable images registered on the SDCard |
| BOS [n]         | Boot one of the SDCard images (default to the first image) |
| BOS- [n]        | As BOS but don't execute the loaded code |
| C               | Show configuration parameters stored in the RTC NVRAM |
| C n=i           | Set config parameter n to value i, which can be 0/1/YES/NO |
| DI [addr]       | Disassemble from `addr` or next block if ommitted |
| DM [addr]       | Display memory block |
| DN              | Display the NVRAM in the RTC chip |
| DT [datetime]   | Display (set) the date/time from the RTC. Date/time format: See below |
| D               | Dump the next memory block in the same mode as the last D command (DI/DM)
| F add len val   | Fill `len` bytes from address `add` with value `val` |
| H               | Clear screen |
| I p             | Input value from port `p` |
| L               | Load Intel Hex format code from the terminal. Not executed |
| LF              | Load a binary from from the Raspberry Pi connected to SIO port 2 |
| LH              | Load a Intel Hex formatted file from from the Raspberry Pi connected to SIO port 2 |
| M addr          | Modify memory from address |
| O port val      | Output `val` to `port`, both values 8 bit hex |
| P [blk=page]    | Display and optionally change application memory page mapping. `blk` is 0-3, `page` is 0-FF (hex) |
| SM              | Display the current logical drive mappings. Each drive is 4MB and mapped to one of the logical drives A-P |
| SM drv dsk      | Map logical `drv` to `dsk`. `drv` is a letter from A-P, `dsk` is the drive number (4MB drives starting from 0) |
| SD sect:drv     | Dump `sect` sector (512 bytes) from logical drive `drv` (A-P)
| SD sect         | Dump absolute sector `sect` (starting from zero, each sector is 512 bytes)
| T               | Toggle between command and debug modes |

Table 2: Debug commands. In debug the following commands override the commands above:

| Command         | Description     |
|-----------------|-----------------|
| B XXXX          | Set a breakpoint at address XXXX |
| G [addr]        | Run until breakpoint, with optional start address |
| N [n]           | Execute the next `n` instructions, stepping over subroutines |
| R RR=val        | Set the value of a register. Standard names apply. Can't currently set alternative register set. |
| S [n]           | Execute the next `n` instructions (default 1), stepping into subroutines |
