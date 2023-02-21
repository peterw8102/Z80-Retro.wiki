During boot ZLoader copies itself and ZIOS into the first two SRAM pages (20h and 21h) so applications should avoid using this space.

ZIOS optionally provides a set of core hardware services that *can* be used by applications. They don't need to! If you're writing a new application then decide early on whether you want to make use of these core services. If you do then:

A small amount of space in the first 80h bytes will be used by the loader (I need to document exactly which).

The benefit to applications that want to use hardware via the services can save a significant amount of memory - the implementation resides in the ZIOS reserved pages. This is particularly true of access to SDCards which can be complicated to re-create (but feel free to hack my code in `zlib` to create your own).

**`RST 30h` is reserved for accessing the services.**. Alternatively, if your application wants to make use of the 30h RST address then you can alternatively `CALL $FE00`. 

All of the documentation in this Wiki assumes you're using the RST 30h entry point to ZIOS.

Services are identified by a command code passed in the `C` register. The authoritative list of services can be found in `zios/api.asm` and applications should include that file for the most recent service list. Current commands:

0. Return to the ZLoader UI
1. Select RAM page
2. Print a character to the current console device
3. Wait for a character from the current console device
4. Check for received characters
5. Map logical disk address (10 bits)
6. Set disk DMA address
7. SD Card Read from virtual drive
8. SD Card Raw Read from absolute sector address
9. SD Card Write to virtual drive
10. SD Card Raw Write to absolute sector address
11. Hardware inventory (SDCard presense, video card, PIO cards etc)

Example: My CPM BIOS makes use of the service API for character I/O and SDCard access.

**More detail to follow**. In the meantime, more detailed information on the services and the registers used is available in [zloader/services.asm](https://github.com/peterw8102/Z80-Retro/blob/master/zloader/services.asm)

You can write applications that don't use these services in which case when those applications are loaded and run they take on responsibility for managing the hardware.