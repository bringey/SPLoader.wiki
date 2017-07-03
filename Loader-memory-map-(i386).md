
# Memory Map (i386)

The following tables describes available and used memory ranges for each stage
of the loader program. Note that the sizes in bytes are rounded down to the
nearest tenth.

## BIOS

### Stage 0a (bootstrap.bin, real mode)

| Start   | End     | Segment:Offset range  | Size    | Description                    |
|---------|---------|-----------------------|---------|--------------------------------|
| 0x0     | 0x4FF   | 0000:0000 - 0000:04FF | 1.28 KB | Unusable                       |
| 0x500   | 0x3FFF  | 0000:0500 - 0000:3FFF | 15.1 KB | Stack                          |
| 0x4000  | 0x7BFF  | 0000:4000 - 0000:7BFF | 15.3 KB | Available                      |
| 0x7C00  | 0x7DBD  | 07C0:0000 - 07C0:01BD | 446 B   | bootstrap text                 |
| 0x7DBE  | 0x7DCD  | 07C0:01BE - 07C0:01CD | 16 B    | MBR Partition 1                |
| 0x7DCE  | 0x7DDD  | 07C0:01CE - 07C0:01DD | 16 B    | MBR Partition 2                |
| 0x7DDE  | 0x7DED  | 07C0:01DE - 07C0:01ED | 16 B    | MBR Partition 3                |
| 0x7DEE  | 0x7DFD  | 07C0:01EE - 07C0:01FD | 16 B    | MBR Partition 4                |
| 0x7DFE  | 0x7DFF  | 07C0:01FE - 07C0:01FF | 2 B     | MBR Signature 0xAA55           |
| 0x7E00  | 0xFDFF  | 07C0:0200 - 07C0:7FFF | 32.7 KB | loader16.bin load range        |
| 0xFE00  | 0xFFFF  | 07C0:8000 - 07C0:81FF | 512 B   | stage 0a reserved              |
| 0x10000 | 0x1FFFF | 1000:0000 - 1000:FFFF | 65.5 KB | transfer buffer                |

### Stage 0b (loader16.bin, real mode)

| Start   | End     | Segment:Offset range  | Size    | Description                    |
|---------|---------|-----------------------|---------|--------------------------------|
| 0x0     | 0x4FF   | 0000:0000 - 0000:04FF | 1.28 KB | Unusable                       |
| 0x500   | 0x3FFF  | 0000:0500 - 0000:3FFF | 15.1 KB | Stack                          |
| 0x4000  | 0x7BFF  | 0000:4000 - 0000:7BFF | 15.3 KB | Available                      |
| 0x7C00  | 0x7DBD  | 07C0:0000 - 07C0:01BD | 446 B   | bootstrap text                 |
| 0x7DBE  | 0x7DCD  | 07C0:01BE - 07C0:01CD | 16 B    | MBR Partition 1                |
| 0x7DCE  | 0x7DDD  | 07C0:01CE - 07C0:01DD | 16 B    | MBR Partition 2                |
| 0x7DDE  | 0x7DED  | 07C0:01DE - 07C0:01ED | 16 B    | MBR Partition 3                |
| 0x7DEE  | 0x7DFD  | 07C0:01EE - 07C0:01FD | 16 B    | MBR Partition 4                |
| 0x7DFE  | 0x7DFF  | 07C0:01FE - 07C0:01FF | 2 B     | MBR Signature 0xAA55           |
| 0x7E00  | 0xFDFF  | 07C0:0200 - 07C0:7FFF | 32.7 KB | loader16.bin text              |
| 0xFE00  | 0xFFFF  | 07C0:8000 - 07C0:81FF | 512 B   | Available                      |
| 0x10000 | 0x1FFFF | 1000:0000 - 1000:FFFF | 65.5 KB | loader.bin text                |

### Stage 1 (loader.bin, protected mode)

| Start   | End     |  Size   | Description                    |
|---------|---------|---------|--------------------------------|
| 0x0     | 0x4FF   | 1.28 KB | Unusable                       |
| 0x500   | 0xCFF   | 2 KB    | IDT                            |
| 0xD00   | 0xD27   | 40 B    | GDT                            |
| 0xD28   | 0x3FFF  | 13 KB   | Stack                          |
| 0x4000  | 0x4003  | 4 B     | Memory Map length              |
| 0x4004  | 0x4007  | 4 B     | Memory Map entry length        |
| 0x4008  | 0x43FF  | 1 KB    | Memory Map table               |
| 0x4400  | 0x7DBD  | 14.7 KB | Available                      |
| 0x7DBE  | 0x7DCD  | 16 B    | MBR Partition 1                |
| 0x7DCE  | 0x7DDD  | 16 B    | MBR Partition 2                |
| 0x7DDE  | 0x7DED  | 16 B    | MBR Partition 3                |
| 0x7DEE  | 0x7DFD  | 16 B    | MBR Partition 4                |
| 0x7DFE  | 0x7DFF  | 2 B     | MBR Signature 0xAA55           |
| 0x7E00  | 0xFFFF  | 32.7 KB | Available                      |
| 0x10000 | 0x1FFFF | 65.5 KB | loader.bin text                |


### Notes
 * The stack starts at 0x4000 and grows downward. This stack is used by all stages of the loader
 * The Stage 0a binary is exactly 512 bytes
 * The Stage 0b binary is limited to 32,768 bytes or 64 sectors
 * The Stage 1 binary is limited to 65,536 bytes, or 128 sectors
 * The sum of the stage 1 and stage 0b binaries must be <= 65,536 bytes or 127 sectors
   (whichever is lesser).

## UEFI

TBD
