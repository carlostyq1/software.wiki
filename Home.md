[Kconfig](https://github.com/carlostyq1/SW/wiki/Kconfig)

[Flash & RAM](https://github.com/carlostyq1/software/wiki/RAM)

[Boot-Flow](https://github.com/carlostyq1/SW/wiki/Boot-Flow)

[Bootloader](https://github.com/carlostyq1/Senscomm/wiki/Bootloader)

[Pinmux](https://github.com/carlostyq1/Senscomm/wiki/pinmux)

[ADC](https://github.com/carlostyq1/Senscomm/wiki/ADC)

[TX Flow](https://github.com/carlostyq1/software/wiki/WiFi-Tx-Flow)

[Docker]

[测试设备学习：LA/射频]

[Won/Jon/Luke的对话]

[TLS/CA]

[IPC](https://github.com/carlostyq1/software/wiki/IPC)

[Driver/devfs](https://github.com/carlostyq1/software/wiki/Devfs)

[Low Power]
```
AON LDO 里面实际有2个LDO， 一个是iLR， 另外一个是qLR， iLR的输出比较stable， qLR的静态耗电低
 
最初的设计是iLR负责active mode， qLR负责low power mode
[RTC]

```

[BLE]

[DCDC, AON LDO, capless LDO, 32k rtc,  rtc与PIT的关系](https://github.com/carlostyq1/software/wiki/%5BDCDC,-AON-LDO,-capless-LDO,-32k-rtc,-rtc%E4%B8%8EPIT%E7%9A%84%E5%85%B3%E7%B3%BB%5D)

进hibernation 或者deep sleep 1后PIT的counter就掉了，而32K的counter一直在
 

![image](https://github.com/user-attachments/assets/c3eb9891-e0a8-4ad5-8446-b69f1770f145)

![image](https://github.com/user-attachments/assets/378bd038-c39e-408a-a64a-cb97540264c4)


