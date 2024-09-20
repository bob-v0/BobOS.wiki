# Welcome to the BobOS wiki!
BobOS is a 64bit hobby OS

Here is my list of topics of interest

## Bootstrap
* BIOS
* UEFI

## Kernel
* Interrupts / Exceptions. Setup Interrupt Descriptor Table (IDT) contains entries to Interrupt Service Routines (ISRs).
* GDT (still required in long mode)
* Basic scheduler
* Memory
* Clock
* PCI
* ACPI

## Memory
* higher or lower half loader
* physical memory management
* virtual memory management
* kmalloc

## Filesystem drivers
* FAT12/16
* FAT32
* BOS-FS

## Execution format
* RAW (.cmd) that runs in long mode
* BOS EF - a KIS executable format

## Lib C
* BOS libc, a subset of the Standard C library

## Shell
* Commandline parsing
* Basic commands, like meminfo
* Filesystem commands (ls, mkdir, CD, etc)

## Userspace
* User mode execution
* Systemcalls

## Scheduler
* Basic
* Improved with userspace

## Networking
* Networking stack, including IP, UDP and TCP
* DHCP
* DNS (simple queries)

## Sound
* A Sound system

## Graphics
* Display service (graphic subsystem)

## Build system (cross compiling an existing tool chain if possible)
* Compiler
* Linker
* Assembler

## Tools
* Bob's editor (simple text editor)

