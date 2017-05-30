OK, for now if you use an internal serial port, just block built-in serial driver for the OS.
For windows it is done via
	Administrator Command Prompt -> sc config serial start= disabled
	(Watch out for the wierd syntax of "start= disabled")

By the way, to check the status of a serial port driver use
	Command Prompt -> sc query serial

Notice that manual startup or stopping the service won't suffice. We need serial.sys not to be loaded at all.
And here's why.

Let's assume we're using an internal COM port with a preconfigured resource of IO port base equal to 0x3f8.

All of the modern PC's are ACPI-based. Since our serial port is internal, it is a platform device, which is
described in ACPI tables. Physically it is an LPC bus device, but in terms of Windows it is an ACPI device.
Windows doesn't really care what the physical bus is while it is fully described by the ACPI.

![COM port bus and resources](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/comres.png)

So, we have an initialization code in serial.sys that starts serial ports enumerated with serenum.sys which in
turn recieves info from the ACPI. Serial.sys tests serial port presence (ref code). And if the test fails, Windows
goes like "Yeah, fine, whatever. Hey, the bus, turn the lights out for this one!" And ACPI executes _DIS method
for out UARX platfrom device.

```
Device (UAR1)
{
    Method (_DIS, 0, NotSerialized)  // _DIS: Disable Device
    {
        ^^SIO1.DCNT (Zero, Zero)
    }
}

Method (DCNT, 2, NotSerialized)
{
    ENFG (CGLD (Arg0))
    If (((DMCH < 0x04) && ((Local1 = (DMCH & 0x03)) != Zero)))
    {
        RDMA (Arg0, Arg1, Local1++)
    }

    ACTR = Arg1
    Local1 = (IOAH << 0x08)
    Local1 |= IOAL
    RRIO (Arg0, Arg1, Local1, 0x08)
    EXFG ()
}
```
What it does is it reprograms LPC brigde to stop mapping COM port resources to the IO space. This is where
our port stops working.

I've certainly implemented IO port range protection for COM port, but since it fails Windows startup tests,
Windows asks ACPI to disable it. This wouldn't happen if a serial.sys wouldn't have started at all.

Of course, I could also protect that "turn-off switch" in the LPC bridge. But here goes the dilemma about being
way too low-level and chipset specific. The right solution would be implementing an ACPI driver, yeah. That 
would also solve the problem with COM port auto enumeration.

But you know what? Isn't that too much for a 70-loc driver for the COM port? ;)
