During boot ZLoader copies itself to the first SRAM block (20h) so applications should avoid using this space.

Zloader optionally provides a set of core hardware services that *can* be used by applications. They don't need to! if you're writing a new application then decide early on whether you want to make use of these core services. If you do then:

A small amount of space in the first 80h bytes will be used by the loader (I need to document exactly which).

The benefit to applications that want to use hardware via the services can save a significant amount of memory - the implementation resides in the ZLoader page. This is particularly true of access to SDCards.

**`RST 30h` is reserved for accessing the services.**. The `C` register identifies the service required:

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