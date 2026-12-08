raw boot storage -> FlashFX logical disks -> filesystems

```
Main NAND
├── Raw/FML boot area
│   └── L2 bootloader
├── FlashFX disk 1: boot/firmware regions—not a filesystem
│   ├── Boot metadata and configuration
│   ├── L3 bootloader
│   ├── Linux kernel
│   ├── Rootfs archive
│   └── ARM + DSP application archive
└── FlashFX disk 2: partitioned filesystem storage
    ├── p1: Utilities       — Reliance Nitro
    ├── p2: Tuning          — Reliance Nitro
    ├── p3: Codeplug        — Reliance Nitro
    └── p4: General data    — Reliance Nitro
```

## Boot and firmware regions
These are reserved capacities, not the sizes of the installed payloads:

Region                  Reserved space  Contents
Raw L2 boot area        1 MiB	        Early bootloader
Metadata/configuration	128 KiB	        Global marker, PSDT, configuration, PRSC region
L3 bootloader	        2 MiB	        FlashZap
Kernel	                6 MiB	        Wrapped/compressed Linux kernel
Rootfs	                8 MiB	        Wrapped/compressed cpio
Applications	        34 MiB	        Wrapped/compressed cpio containing ARM/DSP programs

The rootfs region is not a mounted flash filesystem. Its archive becomes the RAM-based Linux root filesystem. Likewise, the application archive supplies files under /opt/pcr/rel/bin.

## Persistent Nitro filesystems
These mounts are explicitly confirmed by the startup script:

Linux device	Partition capacity	Mount point
/dev/ffx02p1	16 MiB	            /opt/pcr/rel/utils
/dev/ffx02p2	2 MiB	            /opt/pcr/rel/data/tuning
/dev/ffx02p3	12 MiB	            /opt/pcr/rel/data/codeplug
/dev/ffx02p4	≈148.75 MiB	        /opt/pcr/rel/data

The tuning and codeplug mounts overlay subdirectories of the general-data filesystem.

The Color and Numeric data images are alternative contents for the same general-data volume, not two additional partitions.

Important limitations
These are logical addresses and capacities, not established physical NAND offsets.
FlashFX manages the underlying allocation/bad-block handling.
Update XML ranges describe the blocks being written; they can be smaller than the reserved region.
The general-data Nitro image is 2 KiB smaller than its partition; that discrepancy remains unexplained.

