File .ddas is a binary data format. It consist of header and followed data blocks:

[HEADER][DATA0][DATA1][DATA2]...[DATAn]

The [HEADER] block occupied first 1024 bytes.
The [DATA] block's have 512 bytes length each.


[HEADER] block structure.
1. offset    length    value
2. 0x0000    4         "DDAS" mark
3. 0x0004    4         format version, coded as BCD
4. 0x0008    ...       reserved

[DATA] block structure.
