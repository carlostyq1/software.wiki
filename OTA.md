mcuboot itself has no direct with OTA. 
We implemented simple http application(mcuboot_agent) to get FW from server, and we write FW to flash to fit the mcuboot format.
 
mcuboot folder is original code,
loader, swap_test and update_agent are what we added for OTA sample or test command.
Kconfig is to build mcuboot according to the wise system.

<image widtth=600 src="https://github.com/user-attachments/assets/5c263c16-65e1-4808-8ba3-c1361f08d620">

mcuboot/boot/wise folder is wise porting directory (flash access, partition, boot main ....)

<image widtth=600 src="https://github.com/user-attachments/assets/391046ad-a8c5-4ccd-9f45-0fb2eae158ce">

And we added some code to display firmware update(swapping) progress.

<image widtth=600 src="https://github.com/user-attachments/assets/296df22c-2075-4423-8f9c-bedbc2c362f7">
