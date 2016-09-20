File .ddas is a binary data format. It consist of header and followed data blocks:

#### [HEADER] [DATA0] [DATA1] [DATA2] ... [DATAn]

The [HEADER] block occupied first 1024 bytes.
The [DATA] block's have 512 bytes length each.

#### [HEADER] block structure.
* 0x0000, 4 bytes, "DDAS" mark
* 0x0004, 4 bytes, format version, coded as BCD
* 0x0008, 504 bytes, reserved


#### [DATA] block structure.
* 0x0000, 8 bytes, timestamp
* 0x0008, 4 bytes, reserved
* 0x000C, 500 bytes, data samples
