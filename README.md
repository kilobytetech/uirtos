# UIRTOS v0.2
**User Intuitive Real-Time Operating System**

A small, readable 32-bit hobby operating system written in C and assembly.

### Features
- Multiboot kernel (boots from GRUB / ISO)
- VGA text-mode console
- PS/2 keyboard with full US layout + Shift support
- Interactive shell
- Real disk installation via ATA PIO (`Install disk0` / `Install disk1`)
- Text-mode calculator and file manager
- BSD 2-Clause license

### Goal
Keep the code simple enough that anyone can open it, understand it, and start modifying it the same day.

### Build
```bash
make          # kernel.elf
make iso      # bootable ISO
