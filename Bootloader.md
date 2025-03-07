bootloader理解成流程，而不是具体的某个函数。
- 在ROM阶段，是负责硬件初始化。
- 在MCUboot阶段，则是负责固件校验和更新。

1. 当ROM阶段完成后(), 则:
- 执行app/rom/main.c main()
- case XIP: 跳转到entry = (void (*)(void))uswap_32(h.vma);
    (*entry)();  对应的地址是CONFIG_FLASH_BASE_OFFSET=0x8000_0000



2. MCUBoot阶段，则：
- 执行 app/mcuboot/main.c  main()   --> lib/scm_mcuboot/mcuboot/boot/wise/main.c  mcuboot_main()
- entry = (void *)(flash_area->fa_off + rsp->br_hdr->ih_hdr_size);
  (*entry)();
- 跳转到应用程序入口(对应的地址是CONFIG_FLASH_IMAGE_OFFSET=0x8008_0000)

3.
- Config file scm1612s_bl_defconfig编译出来的wise.scmboot.bin,烧录进的是CONFIG_FLASH_BASE_OFFSET=0x8000_0000
- Config file scm1612s_defconfig编译出来的wise.mcuboot.bin，烧录进的是CONFIG_FLASH_IMAGE_OFFSET=0x8008_0000

Question 1: 当reboot DUT后，console进行倒数计时，这是run的是wise.scmboot.bin吗？

Answer: Yes.

Question 2：如果press any key打断，进入console，此时run的还是wise.scmboot.bin吗？只是进入了命令行。

Answer: Yes.