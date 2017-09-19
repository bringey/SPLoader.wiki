# Boot Block

The boot block is a grouping of sectors on the boot drive that store the loader16.bin and loader.bin binaries. The location of this block depends on the partition table used on the device. For MBR-partitioned disks, the boot block is located at LBA 1 or immediately after the MBR. For GPT-partitioned disks, the boot block is located in a special GPT-partition.

## Structure

| LBA offset | Size   | Item         |
|------------|--------|--------------|
|     0      |  512   | Boot Header  |
|     1      |  512   | loader16.bin |
|     2      | varies | loader.bin   |

## Boot Header

The Boot Header occupies the first sector of the boot block.

| offset | size | description                    | 
|--------|------|--------------------------------|
|    0x0 |    8 | Signature (must be "SPLOADER") |
|    0x8 |    4 | Flags                          |
|    0xC |    4 | loader.bin size (in bytes)     |
|   0x10 |  496 | Reserved for future use        |
