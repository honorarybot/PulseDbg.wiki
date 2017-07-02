### Copy-paste section
Since Windows doesn't support rich interaction with USB devices natively without third-party drivers, windows USB kernel-mode debugger driver is used for communicating with pulse debugger. So, in order to use this one, you are going to need Windows Driver Kit with at least Debugging Tools for Windows installed.

You can install the driver manually, it is located at <WDK_DIR>\Debuggers<Platfrom>\usb. Or you can simply run WinDBG as administrator and choose USB for kernel debugging, this will install the needed driver automatically.

### Setting up
First of all, USB is a host-client architecture, which means that you cannot just plug two computers with a plain USB M-M cable. In order to communicate via USB, you are going to need a special debugging device. It should conform debugging device specification and have USB_FEATURE_DEBUG_MODE (0x06) feature along with USB_DESC_DEBUG (0x0A) descriptor. The only type of cable device I know (and which I test on) is Ajays USB 2.0 debug cable. I guess it is a tough quest to find and buy one now since Ajays Technologies doesn't exist anymore afaik. At least those debug cables are long time out of stock now. But if you're happy to have one, let's move on.

![Ajays USB 2.0 debug cable](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/ajays.jpg)

Second thing you have to check is that USB controller on a target computer is EHCI (opposed to XHCI for USB 3.0). Any other controller won't work since USB debug port is a EHCI feature. However, this feature might not be present on a controller or might be wired to a USB port that doesn't physically exist. That's why you have to check out a possibility to use EHCI debug port using UsbView.exe from WDK. There's a catch again - the debug port number on the latest generations of EHCI controllers is found as shown on the picture. Don't be confused, it just happened for historical reasons.

![USBView info](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/usb2view.png)

And that's basically it. Although you might going to need a next segment for troubleshooting.

### Issues
Current implementation doesn't support Mode 1 operation with USB debug port, i.e. it won't work until EHCI controller is not configured by the OS. The reason for it is I'm not ready yet to multiplex this transport without crashing the OS all the time. So, it's Mode 2 operation, works until configured with the target OS.

![Device can't be used by the OS](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/devbusy.png)

Microsoft USB debug driver also causes some troubles. I experienced a loss of connectivity due to the debug messages from the target OS. When MS driver detected a traffic from the target system, it assumed that it is a new windows kernel debugging session and started to swallow the traffic and send KD specific traffic back. So I basically try not to use USB for logging, since it dies under the KD debug traffic.

![Traffic nobody ever asked for](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/usbkd.png)

And the cable itself is not too bulletproof. If something breaks down on a USB transaction level, port reset won't work. The only solution to restore normal operation is to unplug the cable from the both sides (to power it off) and start the debugging session from the very start (it is about pulsedbg.exe too).

![I'll change status codes anyway](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/badcable.png)

There are some random connection losses of an unknown nature that can't be reproduced, but it's the rare case. I just wanted to warn you.

