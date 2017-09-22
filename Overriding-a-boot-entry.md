The default behavior of a Pulse loader is to call BootServices->Exit() function, which should lead to the next loader execution by UEFI spec. However, sometimes the firmware doesn't want to do that for some reason. Also, you might want to choose a boot entry other than the default one, right?

![Boot override settings](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/bootxxxx.png)

In this case you can use an "Override boot entry" option of a pulse loader, which can be set via PulseConfig utility. This option mean that Pulse loader is going to launch a boot entry specified in a BootXXXX (XXXX - hexadecimal) firmware variable manually. This option also modifies the loader output for you to be able to see all of the available boot options of your firmware.

![Boot entries](https://github.com/honorarybot/PulseDbg/blob/master/WikiPic/bootvars.png)

Huge thanks to Nikolaj Schlej (https://github.com/NikolajSchlej) for helping out with understanding how UEFI device paths are constructed!