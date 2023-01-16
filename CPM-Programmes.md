Once you've managed to get `download.com` onto one of your CP/M disks you'll need to start adding applications. There are a number of resources on the net that provide archives of CP/M applications. I've also added a couple of tools specific to this system.

## MOUNT.COM

ZIOS supports 1023 virtual 4MB disks on an SDCard. By default the first 4 virtual disks are mapped to the first 4 logical drives. If you boot CP/M via the `bos` ZLoader command the system will automatically mount the load disk to the first logical drive and will appear as `a:` within CP/M.

Once in CP/M, `MOUNT.COM` provides a means of mounting any of the 1023 virtual drives into one of the 4 logical drives my CP/M BIOS supports (drives A-B).

## Third party sources

The following resources are useful sources of CP/M native applications:

+ [RetroBrew Computers](https://retrobrewcomputers.org/n8vem-pbwiki-archive/0/38274845/4200862/index.htm) - list of all the basic applications to get you going.
+ [RomWBW also includes the core commands](https://github.com/wwarthen/RomWBW/tree/master/Source/Images/d_cpm22/u0) along with what I think is an IDE

## CP/M CCP replacements

Noting these here as bookmarks for me to take a later look at.

+ [ZCPR](https://github.com/davidgiven/cpmish/tree/master/third_party/zcpr1)
+ [Z80CCP](http://8bitstack.co.uk/z80ccp)
+ [XCCP replacement command processor](https://techtinkering.com/articles/xccp-a-shell-extension-for-cpm/)
+ [EPEX Environment Extension](https://techtinkering.com/articles/epex-an-environment-extension-for-cpm/) - alternative to XCCP that provides batch processing, aliases, psuedo directories and search paths.
+ [CP/Mish](https://github.com/davidgiven/cpmish) - replaces CPP and BDOS. Originally envisioned as an open source equivalent to CP/M before the status of CP/M was clear.


