## EMMC layer
---

```
----------------------------------------------------------------
|   |     |   |        |     |       |    |        |           |
|   | SPL |   | U-BOOT | Env |  ~~~  | P1 |   P2   |    P3     |
|   |     |   |        |     |       |    |        |           |
----------------------------------------------------------------
===============================================================
SPL:    MLO,                   offset 128KB,  size: 128KB
U-BOOT: u-boot.img             offset 384KB,  size: 256KB
Env:    u-boot env. variables  offset 1MB,    size: 128KB+128KB
P1:     Reserved partition     offset 8MB,    size: 128MB
P2:     Root filesystem        offset 136MB,  size: 2GB
P3:     User Data              offset 2184MB, size: over 5GB
===============================================================

```
