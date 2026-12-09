The 'WB' (Write to Boot table) command updates the [boot table](SDCard-Structure). It's used to either add a new entry to the bootable image table or to delete an entry from that table.

**Adding a new image to the boot table**

`WI id {spec}`

The _spec_ tells ZLoader what data to write to the boot table. The format has a number of fields, all of which are required.

| Parameter       | Description |
| --------------- | ------------|
| SD Address      | Either a logical address in the form _offset:drv_ (eg 0:A) or an absolute block number of the SDCard as a 32 bit hex number |
| Load address    | Hex 16 bit number. The address in the Z80 application space where the image is to be loaded |
| Image length    | Hex 16 bit number. The number of octets to load into application memory |
| Execute address | Hex 16 bit number. Once loaded, jump to this address |
| Mode            | 
| Name            | The first 8 characters are used as the name of the image and displayed with the BOS? command |
