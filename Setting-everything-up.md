1. Launching hypervisor part

First of all you need to prepare a boot media. I guess the most relevant are network boot via PXE and booting via USB stick.

There are a plenty of PXE servers for any OS, my personal recomendations are:
- Serva (https://www.vercot.com/~serva/)
- Tftpd64 (https://tftpd64.codeplex.com/)

Everything is pretty straightforward:
- Start DHCP server. If you already have dhcp server configured, find a way to configure PXE on it.
- Start TFTP server. This is how the boot file (typically "kernel") will be retrieved. You can split DHCP and TFTP servers between different machines.

If you want to boot from USB you'll have to prepare USB drive:
- Make it GPT, format it as FAT32. Or just use Rufus instead (https://rufus.akeo.ie/), "GPT partition scheme for UEFI".
- Place bootx64.efi to \EFI\BOOT

When booting PC, press whatever key your firmware uses to display boot menu or setup. Pick needed boot entry, but make sure
you're choosing UEFI boot (opposed to legacy).

2. Launching client part

Double-click executable file and follow the instructions.

**Hint!**
You may also check out a video made by ApertureSecurity, which is a visual example of setting the debugger up with VmWare:
https://www.youtube.com/watch?v=RU09zWsfIa0