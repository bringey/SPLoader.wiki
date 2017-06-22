
# Memory Map (i386)

The following table describes available and used memory ranges for all
stages of the loader program.

## Map

| Start   | End     | Segment:Offset range  | Description                    |
|---------|---------|-----------------------|--------------------------------|
| 0x0     | 0x4FF   | 0000:0000 - 0000:04FF | Unusable                       |
| 0x500   | 0x3FFF  | 0000:0500 - 0000:3FFF | Stack                          |
| 0x4000  | 0x7BFF  | 0000:4000 - 0000:7BFF | Available                      |
| 0x7C00  | 0x7DFF  | 07C0:0000 - 07C0:01FF | Stage 0a text (bootstrap.bin)  |
| 0x7E00  | 0xFFFF  | 07C0:0200 - 07C0:81FF | Stage 0b text (loader16.bin)   |
| 0x10000 | 0x1FFFF | 1000:0000 - 1000:FFFF | Stage 1 text (loader.bin)      |

## Notes
 * Once the loader enters stage 1, 0x7C00 to 0xFFFF is available for use
 * The stack starts at 0x4000 and grows downward. This stack is used by all stages of the loader