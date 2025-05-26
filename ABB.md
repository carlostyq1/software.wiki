```
idf.py -p COM5 -b 921600 app-flash
Remove-Item Env:IDF_TARGET
wifi-set HUAWEI-R&D 54397977
wifi-set HUAWEI-B311-3E8C 54397977

wifi-set yyyyyy asdfghjk

wifi-set HUAWEI_B311_AB5B 12345678

修改ipc_lock\examples\signalling_only\factory_blob.csv   
python ../../../ipc_eps_idf/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py generate factory_blob.csv factory.bin 0x3000


25031760009112980487


python -m esptool --chip esp32c6 -p COM5 -b 921600 --before default_reset --after hard_reset write_flash --flash_mode dio --flash_size 4MB --flash_freq 80m 0x0 build\bootloader\bootloader.bin 0x8000 build/partition_table/partition-table.bin 0x20000 build\webrtc_signalling.bin 0x220000 build/storage.bin 0x10000 factory.bin




 C:\0_Working\0_Code\ipc_eps_idf\tools\tools\riscv32-esp-elf\esp-13.2.0_20240530\riscv32-esp-elf\bin\riscv32-esp-elf-addr2line.exe -pfiaC -e build/webrtc_signalling.elf 

 C:\0_Working\0_Code\ipc_eps_idf\tools\tools\riscv32-esp-elf\esp-13.2.0_20240530\riscv32-esp-elf\bin\riscv32-esp-elf-addr2line.exe -pfiaC -e build/streaming_only.elf
```