A few tools that I use day-to-day to develop hardware and software.

## Hardware

+ [EasyEDA](https://easyeda.com) - schematic capture and board layout (and then ordering from JLCPCB). Brilliant free tool that I'm still astounded by.

## Software

### Development

I use the following cross assembler/linker on my Mac almost exclusively. It does everything I want and seems to avoid most of the restrictions other options seem to impose. It's also got an active developer in George Phillips who has always been very responsive to requests and with the odd problem I've had.

|Programme|Version|Link|
|---------|-------|----|
|zmac|18oct2022|http://48k.ca/zmac.html|
|ld80|0.7|http://48k.ca/ld80.html|

The version I'm using has a couple of bug fixes that George did for me but that never seemed to make it into the release version. For this reason I've got [a copy of the modified version here](https://github.com/peterw8102/zmac). **If you use the standard releases you'll get invalid code generated**.

### Host software

I use hardware flow control and ANSI terminal control sequences. At the moment I use [picocom](https://github.com/npat-efault/picocom) which was recommended by someone else when I was having problems getting hardware flow control to work on other termianl emulators. Hardware flow control is ridiculously useful when downloading code at 230400 baud. The Z80 makes a valiant effort to keep up but as soon as it needs to do something with a chunk of data (like write to an SDCard) there's a backlog and you've lost it.
