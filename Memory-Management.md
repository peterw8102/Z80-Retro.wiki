The hardware supports an extended 4MB address space split into 16K blocks. Any 16K block within this 4MB range can be mapped into one of the 4 physical 16K pages that make up the Z80 native address space. There are four page [control registers](Port-Map) controlling which block maps to each of the four pages.

ZLoader runs from SRAM, occupying RAM blocks 20h and 21h. It uses SRAM blocks 22h-25h as a default 64K 'application space'. It is into these blocks that ZLoader will 'load' applications. When asked to 'run', ZLoader first maps the application space into page registers, suspends itself and runs the application.

The ZLoader debugger understands this block mapping so blocks are mapped in and out of memory pages as required while the loader itself continues to reside in blocks 20h and 21h.

Applications can write to the page registers to access additional memory blocks although it's recommended that applications make use of the [block management services exported by ZIOS](Services).
