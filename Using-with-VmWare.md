Thanks to the brilliant work of VmWare crew, Pulse hypervisor can be launched under VmWare. The whole thing is about supporting nested virtualization. From my experience it's a very tough task, so kudos again to the VmWare inc.

But as you might guess, certain tweaks have to be done in order to run Pulse under VmWare.
- Make sure you're using the latest version of VmWare
- The virtual machine firmware type has to be EFI

![EFI settings](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/vmwefi.png)
- Only 1 total core supported at the moment, otherwise OS won't boot.
- Set CPU mode to Intel VT-x/EPT
- Set Virtualize Intel VT-x/EPT

![CPU settings](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/vmwcpu.png)

You can currently use virtual Serial port as a transport. Some tips on configuring it:
- Add it via 'Add hardware wizard'
- If you don't have a spare physical serial port, you should output it to a named pipe
- If using a named pipe, set 'Other end is an application'

![Serial settings](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/vmwser.png)
- Watch out for the resource it uses. There is a little mess with predefined serial ports, so in most cases it should be 0x2f8. Check out Windows Device Manager for example to ensure you're using the correct IO port for the serial.

You can boot by setting up PXE (Custom DHCP + TFTP server) or by connecting a USB stick to the virtual machine.

![Boot settings](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/vmwboot.png)

### # Why is only one core allowed?
VmWare guys are not yet crazy enough to support all of the VMX features virtualization, so there are some missing at the moment. While it's technically possible to launch multiple cores in a nested hypervisor, this possibility didn't fit into my architecture, which was designed for bare metal mostly.