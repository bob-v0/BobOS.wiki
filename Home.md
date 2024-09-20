# Welcome to the BobOS wiki!
BobOS is a 64bit hobby OS

Here is my list of topics of interest

## Bootstrap
* BIOS
* [[UEFI|UEFI]]


## Resource Management

### Memory Management
* higher or lower half loader
* physical memory management
* virtual memory management
* kmalloc


### Process Management
* User mode execution
* System calls

#### Scheduling
* Basic scheduler
* Improved scheduler with userspace

#### File formats
* A raw (.cmd) binary support, ala .com, but that runs in long mode?
* BOS EF - a simple executable format

### Device management
* HW interface & abstraction
* PCI
* ACPI
* PCI
* IDE / SATA / SCSI
* DMA
* Timer
* Realtime clock
* Ps2
* Speaker
* USB

#### Filesystem
* FAT12/16
* FAT32
* BOS-FS


## System Services

### Interrupt handling
* Interrupts / Exceptions. Setup Interrupt Descriptor Table (IDT) contains entries to Interrupt Service Routines (ISRs).
* GDT (still required in long mode)

### Shell
* Commandline parsing
* Basic commands, like meminfo
* Filesystem commands (ls, mkdir, CD, etc)

### Networking
* Networking stack, including TCP/IP and UDP v4
* ICMP
* DHCP
* DNS (simple queries)


## Tooling
* BOS libc, a subset of the Standard C library
* Bob's editor (simple text editor)

### Build system (cross compiling an existing tool chain if possible)
* Compiler
* Linker
* Assembler


## Graphics
* Display service (graphic subsystem)



