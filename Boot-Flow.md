# SCM2010芯片从上电到应用程序main()函数的完整流程

根据当前工程代码，我将详细解析SCM2010芯片从上电到应用程序main()函数的完整执行流程。

## 1. 硬件复位阶段

当SCM2010芯片上电或复位时，硬件会将PC指针设置到预定义的复位向量地址，开始执行第一条指令。
当SCM2010芯片上电或复位时，硬件会将PC指针设置到复位向量地址，然后开始执行<mcfile name="start.S" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\hal\arch\ndsv5\start.S"></mcfile>文件中的`reset_vector`标签处的代码。

执行流程如下：

1. 首先进入`reset_vector`标签
2. 然后跳转到`_start`标签，执行以下初始化操作：
   - 初始化全局指针(gp)
   - 初始化栈指针(sp)
   - 如果配置了EXEC.IT表，则初始化EXEC.IT表
   - 如果支持FPU，则启用FPU并初始化FCSR寄存器
   - 禁用所有中断
   - 设置机器陷阱向量基址(mtvec)
   - 根据配置启用I-Cache和D-Cache
   - 调用`__platform_init`进行平台低级初始化
   - 最后调用`reset_handler`函数

`reset_handler`函数是在<mcfile name="reset.c" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\hal\soc\scm2010\reset.c"></mcfile>中实现的，它是C语言环境的第一个函数，负责进一步的系统初始化。

所以，硬件复位阶段的执行顺序是：
1. 硬件将PC设置到复位向量
2. 执行<mcfile name="start.S" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\hal\arch\ndsv5\start.S"></mcfile>中的汇编代码
3. 汇编代码完成基本初始化后，调用C语言的`reset_handler`函数
4. `reset_handler`函数继续执行更高级别的初始化

这是RISC-V架构处理器的典型启动流程，先执行汇编代码设置基本的运行环境，然后跳转到C语言代码继续执行更复杂的初始化任务。

## 2. 复位向量和Reset Handler

处理器从复位向量开始执行，随后跳转到<mcfile name="reset.c" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\hal\soc\scm2010\reset.c"></mcfile>中的`reset_handler()`函数：

```c
void reset_handler(void)
{
    extern void start_kernel(void);

    // 对于bootloader模式，设置核心1的复位向量并重置核心1
    #if defined(CONFIG_MCUBOOT_BL) || defined(CONFIG_UART_BOOT)
    extern void _start(void);
    if (__nds__mfsr(NDS_MHARTID) == 0) {
        writel((uint32_t)_start, SMU(RESET_VECTOR(1)));
        writel(0x10, SYS(CORE_RESET_CTRL));
        while (1) {
            __asm("wfi");
        }
    }
    #endif

    // 初始化CPU到复位后状态
    cpu_init();

    // 初始化LMA/VMA段，将需要从LMA复制到VMA的段进行重定位
    c_startup();

    #ifdef CONFIG_LINK_TO_ROM
    // 验证ROM版本并应用补丁
    if (verify_rom_version()) {
        while (1) {
        }
    }
    patch();
    provide();
    #endif

    // 平台特定的硬件初始化
    hardware_init();

    // 启动内核
    start_kernel();

    // 永不返回
    while(1);
}
```

## 3. 内核启动阶段

`reset_handler()`完成基本初始化后，调用<mcfile name="init.c" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\hal\core\init.c"></mcfile>中的`start_kernel()`函数：

```c
void start_kernel(void)
{
#ifdef CONFIG_CMSIS_FREERTOS
    // 创建初始化任务的属性
    osThreadAttr_t attr = {
        .name       = "init",
        .stack_size = 1024 * 4,
        .priority   = osPriorityNormal,
    };

    // 架构相关初始化
    hal_init(arch);
    hal_init(early);

    // 初始化FreeRTOS内核
    osKernelInitialize();

    // 创建init任务
    if (!osThreadNew(init, NULL, &attr))
        printk("%s: failed to create init task\n", __func__);

    // 启动内核调度
    osKernelStart();
#else
    // 非RTOS模式直接调用init
    init(NULL);
#endif
}
```

## 4. 系统初始化阶段

在同一文件中，`init()`函数负责系统的主要初始化工作：

```c
static void init(void *param)
{
    printk("%s %s\n", WISE_VERSION, CC_VERSION_STRING);

#ifdef CONFIG_SUPPORT_GCOV
    gcov_init();
#endif

    // 初始化板级设备
    board_init();
    hal_timer_init();
    hal_init(subsystem);
    driver_init();
    soc_init();
    hal_init(filesystem);

#ifdef CONFIG_FS
    // 准备标准输入输出
    os_open(SERIAL_CONSOLE, O_RDWR, 0);
    os_dup(0);
    os_dup(0);

    stdin = os_fdopen(0, "r");
    stdout = os_fdopen(1, "w");
    stderr = os_fdopen(2, "w");
#endif

    sync_ipc();

    printf("\x1b[2J\x1b[1;1H%s\n", version_string);

    // 调用应用程序的main()函数
    main();

#ifdef CONFIG_CMDLINE
    // 如果main()返回，启动命令行界面
    do {
        extern void cli_loop(void);
        cli_loop();
    } while (0);
#else
    while (1) osDelay(pdMS_TO_TICKS(100));
#endif
    assert(0); // 不应该到达这里
}
```

## 5. Bootloader流程 (MCUboot或ROM Bootloader)

SCM2010支持两种bootloader方式：

### 5.1 ROM Bootloader

在<mcfile name="main.c" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\app\rom\main.c"></mcfile>中，ROM bootloader的主要流程：

```c
int main(void)
{
    unsigned long flags;
    void (*entry)(void);
    boot_hdr_t h = {0,};

    // 检查启动模式
    switch (boot_mode()) {
    case UART:
        // UART下载模式
        g_uart_boot_ret = download_by_ymodem(&h);
        // ...
        break;
    case XIP:
        // 从Flash直接执行模式
        // ...
        break;
    // 其他启动模式...
    }

    // 验证镜像
    // ...

    // 关闭驱动和定时器
    driver_deinit();
    stop_mtimer();

    // 禁用中断
    local_irq_save(flags);

    // 跳转到应用程序入口点
    entry = (void (*)(void))uswap_32(h.vma);
    (*entry)();

    // 永远不会到达这里
    local_irq_restore(flags);
    return 0;
}
```

### 5.2 MCUboot Bootloader

MCUboot的启动流程在<mcfile name="main.c" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\lib\scm_mcuboot\mcuboot\boot\zephyr\main.c"></mcfile>中：

```c
static void do_boot(struct boot_rsp *rsp)
{
    struct arm_vector_table *vt;
    uintptr_t flash_base;
    int rc;

    // 获取镜像在Flash中的基地址
    rc = flash_device_base(rsp->br_flash_dev_id, &flash_base);
    assert(rc == 0);

    // 计算向量表地址
    vt = (struct arm_vector_table *)(flash_base +
                                     rsp->br_image_off +
                                     rsp->br_hdr->ih_hdr_size);

    // 禁用时钟和外设
    #ifdef CONFIG_SYS_CLOCK_EXISTS
        sys_clock_disable();
    #endif
    // ...

    // 清理NVIC和缓存
    #if CONFIG_MCUBOOT_CLEANUP_ARM_CORE
        cleanup_arm_nvic();
        // ...
    #endif

    // 跳转到应用程序
    irq_lock();
    
    // 设置栈指针并跳转到复位向量
    __set_MSP(vt->msp);
    ((void (*)(void))vt->reset)();

    // 永远不会到达这里
}
```

## 6. 应用程序启动流程

当bootloader跳转到应用程序入口点后，应用程序的启动流程如下：

1. **应用程序复位向量**：
   - 处理器从应用程序的复位向量开始执行
   - 这通常是应用程序的`reset_handler()`函数

2. **应用程序初始化**：
   - 应用程序的`reset_handler()`执行基本初始化
   - 调用`start_kernel()`启动内核

3. **应用程序main()函数**：
   - 内核初始化完成后，调用应用程序的`main()`函数
   - 这是应用程序的实际入口点

## 7. 跳转机制详解

在整个启动流程中，有两种主要的跳转机制：

### 7.1 函数调用跳转

通过直接函数调用实现，如`start_kernel()`和`init()`：

```c
// 在reset_handler()中
start_kernel();

// 在start_kernel()中
init(NULL);

// 在init()中
main();
```

### 7.2 函数指针跳转

通过函数指针实现，主要用于bootloader跳转到应用程序：

```c
// ROM bootloader中
entry = (void (*)(void))uswap_32(h.vma);
(*entry)();

// MCUboot中
__set_MSP(vt->msp);
((void (*)(void))vt->reset)();
```

## 8. SCM2010-EVB-QFN40板级特定流程

对于SCM2010-EVB-QFN40板，启动流程有以下特点：

- 使用FreeRTOS内核，版本10.2.1
- 支持多种启动模式：UART、XIP等
- 可配置为使用MCUboot或ROM bootloader
- 支持DMA和I2C等外设的初始化

## 总结

SCM2010芯片从上电到应用程序main()函数的完整流程可以概括为：

1. **硬件复位**：处理器从复位向量开始执行

2. **Reset Handler**：
   - 初始化CPU和内存
   - 执行硬件初始化
   - 调用`start_kernel()`

3. **Bootloader**（如果配置）：
   - 加载和验证应用程序镜像
   - 通过函数指针跳转到应用程序入口点

4. **应用程序Reset Handler**：
   - 再次执行基本初始化
   - 调用应用程序的`start_kernel()`

5. **内核初始化**：
   - 初始化FreeRTOS内核
   - 创建初始化任务
   - 启动内核调度

6. **系统初始化**：
   - 初始化板级设备和驱动
   - 设置标准输入输出
   - 调用应用程序的`main()`函数

这个流程确保了系统从硬件复位到应用程序运行的平稳过渡，同时提供了必要的初始化和配置。

----------------------

# LMA/VMA段初始化与重定位的原因

在SCM2010芯片的启动过程中，`c_startup()`函数负责初始化LMA/VMA段并进行重定位。这是嵌入式系统中一个非常重要的步骤，我来解释一下为什么需要这样做：

## LMA与VMA的概念

- **LMA (Load Memory Address)**: 加载内存地址，指代码或数据在存储介质（如Flash）中的物理存储位置
- **VMA (Virtual Memory Address)**: 虚拟内存地址，指代码或数据在运行时实际使用的内存地址

## 为什么需要重定位

在SCM2010这样的嵌入式系统中，需要进行LMA到VMA的重定位主要有以下几个原因：

1. **存储器类型差异**：
   - 程序通常存储在非易失性存储器（如Flash）中
   - 但运行时需要在RAM中执行，因为RAM访问速度更快
   - 例如，代码可能存储在Flash（LMA）中，但需要复制到SRAM（VMA）中执行

2. **执行效率考虑**：
   - 从Flash直接执行代码（XIP模式）通常比从RAM执行慢
   - 将关键代码段复制到RAM可以提高执行速度

3. **可写数据的初始化**：
   - 初始化的数据段(.data)在存储时位于Flash中
   - 运行时需要复制到RAM中才能被修改

4. **未初始化数据的清零**：
   - 未初始化的数据段(.bss)需要在启动时清零
   - 这确保了全局和静态变量有确定的初始值

## 代码中的实现

在<mcfile name="reset.c" path="c:\Users\aiden.tu\OneDrive - Senscomm\文档\0_Work\1_Code\wise\hal\soc\scm2010\reset.c"></mcfile>中，`c_startup_common()`函数执行以下操作：

```c
static void c_startup_common(void)
{
    // 清零.bss段
    __memset(VMA(bss), 0, SSIZE(bss));
    
    // 复制.text段（代码）从Flash到RAM
    __memcpy(VMA(text), LMA(text), SSIZE(text));
    
    // 复制.rodata段（只读数据）从Flash到RAM
    __memcpy(VMA(rodata), LMA(rodata), SSIZE(rodata));
    
    // 复制.data段（已初始化数据）从Flash到RAM
    __memcpy(VMA(data), LMA(data), SSIZE(data));
    
    // 其他特定段的处理...
}
```

## 具体例子

假设我们有一个全局变量：
```c
int global_var = 42;  // 初始化的数据，存储在.data段
```

在编译和链接后：
1. `global_var`的初始值42存储在Flash中的.data段（LMA）
2. 系统启动时，`c_startup()`将这个值从Flash复制到RAM中的.data段（VMA）
3. 程序运行时，对`global_var`的访问和修改都发生在RAM中

如果没有这个重定位过程，程序可能会尝试修改Flash中的数据（这通常是不可能的），或者全局变量的初始值会丢失。

## 总结

LMA/VMA段的初始化和重定位是嵌入式系统启动过程中的关键步骤，它确保了：
1. 代码能够在更快的内存中执行
2. 可写数据被正确初始化并放置在可写内存中
3. 未初始化数据被清零
4. 系统能够正常运行并访问所有需要的代码和数据

这个过程是在C运行时环境完全建立之前执行的，为后续的C代码执行提供了必要的基础。

-----------------
# SCM2010 SoC 初始化代码分析

`soc_init()` 函数是 SCM2010 芯片的 SoC 级初始化函数，负责在系统启动过程中对芯片的核心功能进行配置。这个函数执行了以下关键操作：

## 1. 低功耗模式配置

```c
/* Clear enable CHIP SLEEP */
v = readl(SMU(LOWPOWER_CTRL));
v &= ~(1 << 14);
writel(v, SMU(LOWPOWER_CTRL));
```
这段代码禁用了芯片的睡眠模式，确保系统在初始化阶段保持完全唤醒状态。

## 2. 从休眠状态恢复

```c
/* Restore from Hibneration */
v = readl(SMU(TOP_CFG));
if (v & ( 1 << 5)) {
    /* DCDC backup to 1.2V */
    pmu_set_dcdc_volt(PMU_DCDC_1V2);

    /* disable capless LDO low power mode */
    v &= ~(1 << 5);
    writel(v, SMU(TOP_CFG));

    /* capless LDO backup to 0.8V */
    pmu_set_dldo_volt(PMU_DLDO_0V8);
}
```
这部分检测系统是否从休眠状态唤醒，如果是，则执行以下操作：
- 将 DCDC 电压恢复到正常工作电压 1.2V
- 禁用无电容 LDO 的低功耗模式
- 将数字 LDO 电压设置为 0.8V

这些步骤确保芯片从低功耗状态正确恢复到正常工作状态。

## 3. 中断系统配置

```c
/* Enable interrupts (MEIE, MSIE) */
set_csr(NDS_MIE, MIP_MEIP | MIP_MSIP);

/* MTIP will be turned on in vPortSetupTimerInterrupt */

/* Enable MIE in MSTATUS */
set_csr(NDS_MSTATUS, MSTATUS_MIE);
```
这部分代码配置 RISC-V 处理器的中断系统：
- 启用外部中断(MEIE)和软件中断(MSIE)
- 注释指出定时器中断(MTIP)将在 FreeRTOS 的 `vPortSetupTimerInterrupt` 函数中启用
- 在处理器状态寄存器(MSTATUS)中设置全局中断使能位(MIE)

## 4. 看门狗配置

```c
/* Enable system reset by WDT2 */
v = readl(SMU(TOP_CFG));
writel(v | (1 << 2), SMU(TOP_CFG));
```
这段代码启用了看门狗定时器2(WDT2)的系统复位功能，这是一种安全机制，当系统挂起时可以自动重启系统。

## 5. 外设初始化

根据不同的配置选项，初始化各种外设：

```c
#ifdef CONFIG_BLE_NIMBLE_CTRL
    extern void nimble_port_init(void);
    nimble_port_init();
#endif
```
如果启用了蓝牙低功耗(BLE)功能，初始化 NimBLE 蓝牙协议栈。

```c
#ifdef CONFIG_TINYUSB
#ifndef CONFIG_BOOTROM
    start_tusb();
#endif
#endif
```
如果启用了 TinyUSB 功能且不是在 bootrom 模式下，初始化 USB 子系统。

```c
#ifdef CONFIG_SDIO_NETIF
extern int sdio_netif_init(void);
    if (sdio_netif_init() < 0) {
        printk("sdio_netif_init: error!\n");
    }
#endif
```
如果启用了 SDIO 网络接口，初始化 SDIO 网络驱动。

## 6. 电源管理初始化

```c
pm_init();
```
初始化电源管理子系统，为后续的低功耗操作做准备。

## 7. Flash 访问同步

```c
#ifdef CONFIG_SYNC_FLASH_ACCESS
extern void scm2010_sync_init(void);
    scm2010_sync_init();
#endif
```
如果启用了 Flash 访问同步功能，初始化相关机制，这通常用于多核系统中协调对 Flash 的访问。

## 总结

`soc_init()` 函数是 SCM2010 芯片启动过程中的关键环节，它完成了以下任务：
1. 配置芯片的电源管理系统
2. 从低功耗状态恢复（如果适用）
3. 设置中断系统
4. 配置系统安全机制（看门狗）
5. 初始化关键外设（BLE、USB、SDIO等）
6. 设置电源管理和 Flash 访问机制

这些初始化步骤为后续的应用程序运行提供了必要的硬件环境和系统服务。