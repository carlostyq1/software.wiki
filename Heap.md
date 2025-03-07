
![image](https://github.com/user-attachments/assets/a5c72e18-1073-43a4-8bd2-0aaae94323bb)


- N22 ILM (sky blue): used for functions that require fast execution
- N22 DLM (green) : used as variables (some of the are for the ROM)
                 the leftover area = used as heap
- D25 ILM (yellow) : fully used as heap extention
- D25 DLM (orange) : fully used as heap extention
- RAM (purple) : used for the WLAN buffer, and used for the watcher instruction&data. (in the Retention RAM)

- The total size of heap is 96K (N22 DLM) + 32K (D25 ILM) + 192K (D25 DLM) ~= 320K