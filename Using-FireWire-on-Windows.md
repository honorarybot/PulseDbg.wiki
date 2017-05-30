Since Windows doesn't support any kind of usermode interaction with 1394 devices natively without third-party drivers, windows 1394 kernel-mode debugger driver is used for communicating with pulse debugger. So, in order to use this one, you are going to need Windows Driver Kit with at least Debugging Tools for Windows installed.

You can install the driver manually, it is located at <WDK_DIR>\Debuggers\\<Platfrom>\1394. Or you can simply run WinDBG as administrator and choose 1394 for kernel debugging, this will install the needed driver automatically.
