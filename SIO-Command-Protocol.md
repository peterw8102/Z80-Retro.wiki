In my own development I make good use of cross assemblers on a host computer (generally ZMAC at the moment). The automate the process of downloading code during frequent edit/test cycles I make use of a simple data transfer protocol using port B on the Z80 SIO. In my case this connects to a Raspberry Pi. The Z80 system operates as a master in this configuration and sends commands to the Pi for data. Data can be read and written using this protocol. Before I'd added SDCard support I used the Pi as a mass storage device and could emulate a disk.

The protocol is not particularly sophisticated and the two sides can very occassionally get out of sync and need reset of the Z80. This happens infrequently enough that I've not looked into improving it.

The SIO is configured to operate at 460,800bps (assuming a 14.74MHz crystal) so data transfer is very fast.

The Z80 side library blocks and polls for data from the Pi rather than use interrupts. In this mode I've not had to add any hardware flow control.

# Protocol

## Command from the Z80

Each transfer from the Z80 to the slave starts with a five byte header. The first two bytes are an introductory 0x55, 0xAA. The slave ignores all data until this sequence is seen.

The next byte is the command code - what the Z80 wants to do.

The final two bytes are the number of bytes in the payload (i.e. excluding the four bytes in the header). The payload length can be zero.

If the payload length in the header is non-zero then the header is followed by the number of bytes specified in the header. Finally a checksum byte is sent after the payload (if there is no payload then there is no checksum byte - the checksum only applies to the content of the body).

The checksum is very simply the sum of all the bytes in the payload, modulo 256.

<table>
<thead>
<tr>
<th colspan="5">Header</td>
<th colspan="2">Body</td>
</tr>
</thead>
<tbody>
<tr>
<td>0x55</td>
<td>0xAA</td>
<td>CMD</td>
<td>Length LSB</td>
<td>Length MSB</td>
<td>...Data...</td>
<td>Checksum</td>
</tr>
</tbody>
</table>

**Note: ** Even though the length is allowed to be 16 bits in the protocol, the commands currently implemented never transfer a payload of more than 128 bytes.

## Response to Z80

The response expected by the Z80 is similar in structure to the request.

The header in this case comprises 6 bytes. In this case the first two 'sync' characters are 0x55, 0xCC.

The sync characters are followed by the command code. This *must* match the command code in the request. If it isn't then the Z80 will ignore the response and keep looking for another sync sequence.

The next byte is the response code to the request. Acceptable response codes are determined by the command requested.

The response is followed by the payload length, which is again two bytes, LSB first.

The payload structure is the same as in the request - a number of bytes as determined by the payload length followed by a checksum.

<table>
<thead>
<tr>
<th colspan="6">Header</td>
<th colspan="2">Body</td>
</tr>
</thead>
<tbody>
<tr>
<td>0x55</td>
<td>0xCC</td>
<td>CMD</td>
<td>Response code</td>
<td>Length LSB</td>
<td>Length MSB</td>
<td>...Payload...</td>
<td>Checksum</td>
</tr>
</tbody>
</table>

**Note: ** Even though the length is allowed to be 16 bits in the protocol, the commands currently implemented never transfer a payload of more than 128 bytes.

# Commands

The following commands are currently defined.

<table>
<thead>
<tr>
<th>Command</td>
<th>Name</td>
<th>Description</td>
</tr>
</thead>
<tbody>

<tr>
<td>0x10</td>
<td>Open&nbsp;File</td>
<td>The payload is the name of the file to open. No data is transferred in this request.</td>
</tr>

<tr>
<td>0x11</td>
<td>Read&nbsp;Block</td>
<td>Read the next block from the open file. Each block is a maximum of 128 bytes.</td>
</tr>

<tr>
<td>0x81</td>
<td>Read&nbsp;Sector</td>
<td rowspan="3">Together these commands provide all the functionality required to implement a block device on the attached device. This has been used to implement a drive suitable for installing and running CP/M. Implementing a block device suitable for 
running CP/M on the Z80 was the initial target of this protocol.</td>
</tr>

<tr>
<td>0x82</td>
<td>Set&nbsp;Write&nbsp;Sector</td>
</tr>

<tr>
<td>0x83</td>
<td>Write&nbsp;Sector</td>
</tr>

</tbody>
</table>

## Reading file data

### Open File (0x10)

The payload is the name of the file to open. It is up to the slave to determine where this file resides. Generally I Use a specific directory on the slave device to store downloadable files. The slave code implement paths and other enhancements, although I dont do this in my Raspberry Pi implementation.

<table>
<thead>
<tr>
<th colspan="5">Header</td>
<th colspan="9">Body</td>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Sync</td>
<td>CMD</td>
<td>Length LSB</td>
<td>Length MSB</td>
<td colspan="8">File name (not null terminated)</td>
<td>Checksum</td>
</tr>
<tr>
<td>0x55</td>
<td>0xAA</td>
<td>0x10</td>
<td>0x08</td>
<td>0x00</td>
<td>t</td>
<td>e</td>
<td>s</td>
<td>t</td>
<td>.</td>
<td>h</td>
<td>e</td>
<td>x</td>
<td>XX</td>
</tr>
</tbody>
</table>

The slave attempts to open the named file. Only one file is ever open at a time and files are closed when either the last block is transferred or another file open request is received.

The file is transferred "as-is" - i.e. as a binary file. No modifications to the file are made.

The response to this request is a success/failure code with no payload.

<table>
<thead>
<tr>
<th colspan="6">Header</td>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Sync</td>
<td>CMD</td>
<td>Result</td>
<td>Length LSB</td>
<td>Length MSB</td>
</tr>
<tr>
<td>0x55</td>
<td>0xCC</td>
<td>0x10</td>
<td>zero (0) success, !0 can't open</td>
<td>0x00</td>
<td>0x00</td>
</tr>
</tbody>
</table>

### Read Block (0x11)

Having opened a file the Z80 will read data a block at a time until the file is exhausted. Each block is 128 bytes except the last block.

<table>
<thead>
<tr>
<th colspan="6">Header</td>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Sync</td>
<td>CMD</td>
<td>0x00</td>
<td>0x00</td>
</tr>
<tr>
<td>0x55</td>
<td>0xAA</td>
<td>0x11</td>
<td>0x00</td>
<td>0x00</td>
</tr>
</tbody>
</table>

The response to this request contains the next block from the currently open file or an error if there is no open file.

<table>
<thead>
<tr>
<th colspan="6">Header</td>
<th colspan="2">Body</td>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Sync</td>
<td>CMD</td>
<td>Response</td>
<td>Length LSB</td>
<td>Length MSB</td>
<td>Data from the file</td>
<td>Checksum</td>
</tr>
<tr>
<td>0x55</td>
<td>0xCC</td>
<td>0x11</td>
<td>0=OK, !0=EOF</td>
<td>LL</td>
<td>HH</td>
<td>0-128 bytes of data</td>
<td>XX</td>
</tr>
</tbody>
</table>

## File system emulation

The three command, 0x81-0x82, allow the slave system to provide access to a block level storage suitable for emulating a Z80 local 'disk'. This was the original inspiration and use of this protocol before I added SDCard support. I'm not currently making use of these commands anywhere in the ZLoader system although the libraries still support this mode of operation. It's something I'll likely add back at some point in the future.

Where/how the data is stored on the slave system is entirely up to the implementation on that slave. In my Raspberry Pi implementation I use a file called "cpmdisk.img" for the storage.

## Read Block (0x81)

