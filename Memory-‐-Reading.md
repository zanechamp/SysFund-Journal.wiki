Two main types of memory: RAM and ROM
ROM is used for non-volatile memory, meaning long term storage.
RAM can be broken into two parts:
  dynamic RAM(DRAM) - less expensive but slower. The bits need to be refreshed, because the data periodically leaks out. The refreshing is what causes it to be slower.

  static RAM(SRAM) - Also known as cache memory. Used for frequently asked data, since it's a lot quicker than DRAM. 

There's multiple memory module types:
  Synchronous DRAM(SDRAM)- performs fast burst memory access
  Double data rate (DDR)- Can send twice as much data as older SDRAM
  DDR2 - Uses 240-pin DIMMs
  DDR3 - Uses 240-pin DIMMs and supports multi-core processor-based systems
  DDR3L - DDR3 that runs on lower voltage
  DDR4 - Uses 288-pin DIMMs. Allows for storage of up to 512GB on a single module
  DDR4L - Lower voltage DDR4
  Rambus DRAM(RDRAM) - Packaged in 184-pin RIMMS. When RIMMs are used, you need to be using every memory slot available because the memory banks are all tied together. You can put a C-RIMM (continuity RIMM) in to fill the spot.

Memory Features -
  parity - A method for checking data integrity
  non-parity - Chips that don't check data integrity.
  error correcting code(ECC) - Alternative to parity, it uses algorithms to detect memory errors.
  unbuffered memory - Faster than registered or fully buffered memory, used in low-medium power computers.
  buffered memory - Delay all data transfers by one tick to ensure accuracy.
  serial presence detect(SPD) - Has an extra EEPROM that holds firmware info. The BIOS reads this data to maximize efficiency.
  single-sided memory - Has one 'bank' of memory with 64 bits being transferred out to the CPU.
  double-sided memory - A single memory module can actually support two memory banks in one container.
  dual-voltage memory - Memory module that can operate at low-voltage and high-voltage
  extreme memory profile (XMP) - Type of memory module that allows BIOS to config voltage in order to overclock memory.

Virtual memory - a way of using hard drive space to store idle RAM processes to free up memory.
With virtual memory, a swap file is used as storage. You always want the file on your fastest hard drive.

32-bit Windows uses 32-bit demand-paged virtual memory.
Each process gets 4GB of address space divided into 2GB sections. 
One section is shared with the rest of the system, whereas the other section is reserved for an active application

Physical Address Extension (PAE) - allows up to 64/128 GB of physical memory to be used, depending on the OS.

Total Physical Memory - amount of installed RAM
Cached Physical Memory - memory pages that could be written and available
Available Physical Memory - amnt of memory for app use
Free Physical Memory - amt of available physical RAM
Page Kernel Memory - Memory that can be used by apps to be copied to the paging file(freeing RAM)
Nonpaged Kernel Memory - Memory available only to the OS
Handles - # of resources the OS is dealing with
Threads - # of objects contained within current processes
Processes - A running exec program
Up Time - how long sys has been on
Commit - snapshot of virtual memory requests

Flash Memory - nonvolatile, solid-state memory that holds data even when the power is off. PCs use as replacement for the BIOS chip.

