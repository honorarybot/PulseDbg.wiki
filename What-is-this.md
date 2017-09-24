What is this:
- Hypervisor-based debugger

What does it consist of:
- Hypervisor part: loaded on a debuggee site
- Client part: client for the debugger
- Transport: maintains communication between debuggee and debugger (which are different machines)

Supported environment:
- Intel Core I* processor
- UEFI capable firmware
- UEFI capable OS: by this I mean it was installed in UEFI mode on GPT partition
- CSM capable firmware: i.e. UEFI that supports Compatibility Support Module for launching legacy bootloaders

Supported transports:
- Internal COM port
- FireWire 1394 controller
- USB 2 Debug Port (with USB 2.0 Debug Cable)
- Intel Network Cards

This is a first super early alpha release. So, there are some limitations in current implementation:
- Read-only mode: no memory writes, no context setting
- Visible breakpoints: breakpoint patches are visible to the debuggee
- Unprotected transport: transport controller is visible from the guest (protection will only apply for the external cards)
- Not too optimized: it's about architecture, the compiler optimizations are on (Maximize speed) and verified for correctness
