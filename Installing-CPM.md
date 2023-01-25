The CP/M system comprises a custom CP/M BIOS and the BDOS (Basic Disk Operating System) and command line processor, CPP (Console Command Processor).

The [Open Source status of CP/M has fairly recently been clarified](http://www.cpm.z80.de/license.html) so I feel safe including the Digital Research portions of the system in this Git repository.

## BIOS

CP/M is a layered system with, effectivly, a hardware abstraction layer called the BIOS (Basic Input/Output System). This is the only component that needs to be modified to port CP/M to a new system. I've written a BIOS for my system that utilises the ZLoader/ZIOS core functions to provide I/O. In this way the BIOS itself is kept fairly small, maximising the Transient Programme Area (TPA) and reducing the development overhead.

Main features:

+ Utilises the ZIOS core functions for I/O
+ Understands the ZIOS virtual disk model, allowing access to any of the potential 1023 virtual 4MB 'disks' per SDCard.
+ Leaves console I/O to the underlying system

## Installing CP/M

The BIOS along with the CP/M code resides in the apps/cpm22 directory. A precomiled CP/M system is provided in the `images` top-level directory. You need to follow these steps to get a working CP/M system:

1. Format a virtual disk to host your CP/M system
2. Copy the compiled CPM system to the prepared virtual disk
3. Add an entry to the Zloader boot system
4. Install `download.com` to facilitate bulk loading of applications
5. Install common CP/M applications

## Format a CP/M disk

You don't need to understand the disk format CP/M uses, all you need to know is how to create a suitable 'empty' structure. Luckily all this requires is for the start of the disk to contain the byte `0xE5` repeated a number of times. You can do this from ZLoader as follows, assuming CP/M is to be installed on virtual drive A:

```
> f 0 0 e5
> wi 80:A 8000 8000
```

The first line fills all memory with the byte E5. The second line writes that data to drive A starting from sector 128 (0x80), which is right after the first 64K bytes. Once you've done this the disk is ready for CP/M.

Note that in this implementation the first 64K of any disk used for CP/M is reserved for the system.

## Install CP/M

CP/M is going to reside in the first logical track of the virtual disk. It only needs a fraction of that space! The steps to get the CP/M system onto the track are as follows:

1. Obtain an Intel Hex file containing the CP/M you want to run (eg `images/cpm22.hex`). You can build your own version, or make your own changes [using these build instructions](Building-CPM)
2. Load the Intel Hex CP/M file into application space RAM
3. Write the image to the start of the target virtual disk

This can be achieved via Zloader as follows:

```
> F 0 0 0
> L
paste Intel Hex format version of CP/M here
> WI 0:A DB00 FE00
```
The `F` command clears all application memory to zero. `L` allows you to transfer an Intel hex format file into application memory. Finally `WI` writes data to one of the virtual disks on one of the SDCards. In this case `DB00` and `FE00` are the range of application space memory to write. `0:A` is where to write it (start of the virtual disk  mounted on A). **NOTE:** the range may be different for your version of CP/M.

## Updating the Zloader boot memory

TBA