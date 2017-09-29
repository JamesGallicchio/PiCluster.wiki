# Serial Protocol

I need a protocol to communicate across the serial connection provided by the USBs, so I am designing one based on a number of different existing protocols, especially PPP.

## Data Transfer
Bytes | Value | Meaning
----- | ----- | -----
1 | `0xDD` | Data packet starting byte
1 | any | ID of transfer, incremented and rolls over
1 | 