The total RAM capacity of the xiaohu chip is 576KB, distributed as follows:
- D25_ILM: 32KB
- D25_DLM: 192KB
- N22_ILM: 32KB
- N22_DLM: 192KB
- SRAM: 128KB

After executing the heap command, I found that the total heap capacity is 325KB. So, where did the remaining 251KB (576KB - 325KB) go? My understanding is that a part of it is occupied by the `__ilm__` function (after startup, it is moved from XIP flash to N22 ILM).

```shell
$ heap
Current:               28432 B
Maximum:               31344 B
Free:                 297216 B
Total:                325648 B
```

N22 ILM (sky blue): used for functions that require fast execution
N22 DLM (green) : used as variables (some of the are for the ROM)
                 the leftover area = used as heap
D25 ILM (yellow) : fully used as heap extention
D25 DLM (orange) : fully used as heap extention
RAM (purple) : used for the WLAN buffer, and used for the watcher instruction&data. (in the Retention RAM)

The total size of heap is 96K (N22 DLM) + 32K (D25 ILM) + 192K (D25 DLM) ~= 320K

<image width=600 src="https://github.com/user-attachments/assets/71d64944-eaf2-405a-9cbf-a61052933554">
<image width=600 src="https://github.com/user-attachments/assets/8c902d9c-95ef-4d06-aee6-4a3ffe64caec">


# Flash Layout
<image width=600 src="https://github.com/user-attachments/assets/4330e1ed-b3a1-49fc-b944-fea6fe7d2e1c">

