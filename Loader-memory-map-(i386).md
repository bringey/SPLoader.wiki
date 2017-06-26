
# Memory Map (i386)

The following table describes available and used memory ranges for all
stages of the loader program.

## Map

| Start   | End     | Segment:Offset range  | Size    | Description                    |
|---------|---------|-----------------------|---------|--------------------------------|
| 0x0     | 0x4FF   | 0000:0000 - 0000:04FF | 1.28 KB | Unusable                       |
| 0x500   | 0x3FFF  | 0000:0500 - 0000:3FFF | 15.1 KB | Stack                          |
| 0x4000  | 0x4003  | 0000:4000 - 0000:4003 | 4 B     | Memory Map length              |
| 0x4004  | 0x4007  | 0000:4004 - 0000:4007 | 4 B     | Memory entry length            |
| 0x4008  | 0x43FF  | 0000:4008 - 0000:43FF | 1.01 KB | Memory Map table               |
| 0x4400  | 0x7BFF  | 0000:4000 - 0000:7BFF | 14.3 KB | Available                      |
| 0x7C00  | 0x7DFF  | 07C0:0000 - 07C0:01FF | 512 B   | Stage 0a text (bootstrap.bin)  |
| 0x7E00  | 0xFFFF  | 07C0:0200 - 07C0:81FF | 33.2 KB | Stage 0b text (loader16.bin)   |
| 0x10000 | 0x1FFFF | 1000:0000 - 1000:FFFF | 65.5 KB | Stage 1 text (loader.bin)      |

## Notes
 * Once the loader enters stage 1, 0x7C00 to 0xFFFF is available for use
 * The stack starts at 0x4000 and grows downward. This stack is used by all stages of the loader
 * Stage 0b binary is limited to 33,280 bytes or 41 sectors
 * Stage 1 binary is limited to 65,536 bytes, or 80 sectors
