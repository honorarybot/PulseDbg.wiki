## Disclaimer
Everything I document here is what it **should** work like. My code is not perfect, so if you're stuck with something, feel free to ping me.

## Intro

I completely understand that PulseDbg client is not too comfortable to use, so I decided to publish a Software Development Kit for PulseDbg hypervisor. Using the SDK you can implement a debugger, introspection tool, IDA shim - whatever you like. The basic idea is the same - you have a target system running under the hypervisor, and a hypervisor client - this time it is your app.

## Overview

The main header for the SDK is "ps.h"

It consists of the following function groups:
* Transport* - transport-related functions
* Eng* - engine related functions
* Ps* - the actual debugging / introspection functionality

The main return type for SDK is PULSE_STATUS, which you can find in "ps_status.h" header file. It is somewhat like NTSTATUS and it also has a PULSE_SUCCESS macro to check if a status is considered to be successful. If you get a status which is not in this headers file, please ping me.

Let's take a closer look on function groups...

## Transport functions

**TransportCreate** - creates a transport instance, the TransportType parameter is a PS_TRANSPORT_TYPE enumeration type. Currently available transports are:
* pttInvalid - Invalid transport, for testing purposes. Don't bother it will fail
* pttSerial - for serial ports
* pttPipe - Windows specific, used primarily for VmWare having a serial port bound to a pipe
* pttLocal - used for local debugging (see Wiki)

**TransportGetInterfaceCount** - when you create a transport instance, certain types of transports (like serial ports) enumerate available interfaces in the system. So this function gives you a number of interfaces which it could enumerate. For some transport types though (like pipes) it is impossible to enumerate suitable interfaces, so it is not always correct to consider 0 as a bad result.

**TransportGetInterfaceName** - gives you a name of an enumerated transport interface, if there is any.

**TransportSetInterfaceName** - sets a current transport by a given name and actually tries to initialize a transport. The lpcInterfaceName parameter can be obtained with TransportGetInterfaceName function or your own input (like "\\.\pipe\com_1").

**TransportSetInterfaceIndex** - sets a current transport by an enumerated index and also tries to initialize a transport.

**TransportSetRawDataCallback** - sets a lpfnRawDataCallback function for receiving a custom log data from the hypervisor. Note that this option works only for some transports (serial, pipe, USB, FireWire). You might need this one if a hypervisor crashes - this leads to a raw debug data output.

**TransportResetConnection** - sorry, currently a dummy.

**TransportDestroy** - destructor for a transport instance. It **might** be safe to call it whenever you want.

## Transport usage

The life cycle of a transport is:
* Create a transport instance choosing a transport type.
* If you don't know the interface, you can use **TransportGetInterfaceCount** and **TransportGetInterfaceName** functions.
* To initialize a transport interface you can use **TransportSetInterfaceName** **OR** **TransportSetInterfaceIndex**.
* By this time your transport instance is ready to be passed to the engine instance.
* **TransportSetRawDataCallback** is an option for you, don't bother to assign any if you don't need it.
* Kill the instance when it's not used anymore with **TransportDestroy**. It is better to shut down the engine instance first (and then the transport).

## Engine functions

**EngCreateEngine** - creates an engine instance.

**EngAssignTransport** - assigns an **initialized** transport to the engine instance. Note that it is possible to assign a new transport for the engine, in this case an old transport will be automatically destroyed. However, in order to replace an existing transport, you should really stop the engine first.

**EngSetRequestTimeout** - sets a request timeout. We will describe this one later in a separate section.

**EngStart** - starts the engine, i.e. starts the receiver thread.

**EngStop** - stops the receiver thread. This is kind of a pause for the engine.

**EngDestroyEngine** - kills the engine instance.

## Engine usage

* As a prerequisite, create a transport instance. The engine will have nothing to work with without a transport, because it will have no means of communication with a target machine.
* Create an engine instance with **EngCreateEngine**.
* Assign an initialized transport to the engine instance with **EngAssignTransport**.
* Optionally you can override a value of request timeout for this engine instance using **EngSetRequestTimeout**.
* Start the engine with **EngStart**
* From now you can use Ps* functions and actually code something useful.
* If you need to change a transport or something, you can stop the engine execution with **EngStop**. You can also restart execution with **EngStart**
* Use **EngDestroyEngine** when you no longer need an engine instance. It is better to shut down the engine instance first (and then the transport).

## Engine requests

The way the debugging session works is there is a communication between a debugger and a debuggee via some transport. Transports have different properties (like maximum transfer unit or latency), which leads to inevitable delays when performing any debugging action. It is also true that transports can be somewhat unstable, so there is a built-in logic inside the engine about how to handle packet losses. The request timeout that you can set via **EngSetRequestTimeout** is a total timeout for your request. Still, if an engine thinks that there was a packet drop, it will issue several retransmission attempts. The retransmission will happen shortly, i.e. request timeout value divided by a number of maximum retransmission count. So, there is a balance between the wait length and a retransmission opportunity: if you set this timeout to a small value, it might happen that retransmission will never have a chance to receive a valid reply. Therefore, if you want to adjust this value, please play with it first and see how it behaves.

## Useful functions

First of all, when the target is running, it has a certain polling rate (configurable with PulseConfig utility). So keep in mind that there will be a longer delay (or even timeout fails) when calling Ps* functions with a running target. It is not prohibited to call target command functions on a running target, but several calls (like settings a breakpoint) are not SMP-safe. Freezing the target execution guarantees SMP-safety and also gives you the shortest possible delay of a function call.
Second, the hypervisor natively works with physical addresses, so you'll have to get used a little to this fact. I'd recommend reviewing x86 architecture basics.
All of those functions take an engine handle as an input, so I will omit it in function parameters description.

### Target state manipulation functions

**PsPing** - dummy procedure, can be used to check if there is a connection between the client and the hypervisor.

**PsGo** - let the target go, resume target execution from the frozen state.

**PsBreakIn** - break into the debugger, freeze target execution.

**PsStep** - perform a single-step. Has an boolean parameter which controls if an interrupt suppression is needed. By default, when single-stepping a target, if there is an interrupt pending on a current processor core, you will step into the interrupt handler. To avoid this, use "SuppressInterrupts" set to 1.

**PsSwitchCpu** - for an SMP system allows you to switch current processor core. "TargetCpuIndex" is self-documenting I guess.

**PsReboot** - reboots the target.

### Target command functions

**PsReadVirtualMemory** - reads the target virtual memory. Has the following parameters:
* PageTableAddress - the address of a page table used to translate guest virtual address to a physical one. As a reminder, current page table address resides in the CR3 register.
* SelectorValue - the segment selector value.
* Offset - offset within a segment set by a SelectorValue.
* pBuffer - read operation target buffer.
* cbToRead - how many bytes you want to read.
* pcbRead - optional variable, how many bytes were actually read.

**PsWriteVirtualMemory** - writes the target virtual memory. Has the following parameters:
* PageTableAddress - the address of a page table used to translate guest virtual address to a physical one. As a reminder, current page table address resides in the CR3 register.
* SelectorValue - the segment selector value.
* Offset - offset within a segment set by a SelectorValue.
* pBuffer - write operation source buffer.
* cbToRead - how many bytes you want to write.
* pcbRead - optional variable, how many bytes were actually written.

**PsReadLinearMemory** - reads the target linear memory. Same parameters as in **PsReadVirtualMemory**, but uses linear address to read instead of segment selector + offset.

**PsWriteLinearMemory** - writes the target linear memory. Same parameters as in **PsWriteVirtualMemory**, but uses linear address to read instead of segment selector + offset.

**PsReadPhysicalMemory** - reads the target physical memory. Same parameters as in **PsReadVirtualMemory**, but uses physical address to read instead of segment selector + offset.

**PsWritePhysicalMemory** - writes the target physical memory. Same parameters as in **PsWriteVirtualMemory**, but uses physical address to read instead of segment selector + offset.

**PsGetContext** - reads the current CPU registers. The "RegMask" parameter is used to choose what registers are retrieved.

**PsSetContext** - sets the current CPU registers. The "RegMask" parameter is used to choose what registers are set.

**PsGetExtendedContext** - reads the current CPU extended (FPU and so) registers. The "RegMask" parameter is used to choose what registers are retrieved.

**PsSetExtendedContext** - sets the current CPU extended (FPU and so) registers. The "RegMask" parameter is used to choose what registers are set.

**PsReadIo** - performs I/O port read operation. Has the following parameters:
* Port - I/O port address.
* AccessSize - I/O port access size. Valid values are 1, 2, 4.
* pBuffer - target buffer.
* cbToRead - how many bytes you want to read.
* pcbRead - optional variable, how many bytes were actually read.

**PsWriteIo** - performs I/O port write operation. The parameters are similar to **PsReadIo** function.

**PsGetStateInfo** - gets the current state info into PPS_STATE_INFO structure. The "EventCode" is not meaningful for now, ignore it.

**PsGetCpuInfo** - gets the CPU information, i.e. current CPU index and CPU count. Both parameters are optional.

**PsCpuId** - performs CPIUD instruction on a current CPU core. Parameters are identical to CPIUD instruction documentation at Intel's Software Developer's Manual.

**PsReadMsr** - reads a Model-Specific Register value.

**PsWriteMsr** - writes a Model-Specific Register value.

**PsSearchVirtualMemory** - performs a pattern lookup in the target's virtual memory. Has the following parameters:
* PageTableAddress - the address of a page table used to translate guest virtual address to a physical one. As a reminder, current page table address resides in the CR3 register.
* Selector - the segment selector value.
* StartOffset - offset within a segment set by a SelectorValue. Denotes the starting point for pattern searching.
* EndOffset - offset within a segment set by a SelectorValue. Denotes the ending point for pattern searching.
* pPattern - a buffer with a pattern to be searched in the target's virtual memory.
* PatternSize - size of a pattern.
* SearchStep - a value used for incrementing (or decrementing, if EndOffset < StartOffset) the address used to "memcmp" with the pattern.
* IgnoreGaps - boolean variable. If set to 0, the search process stops when an unmapped memory is reached.
* pResult - result address of a pattern, if found.

**PsSearchLinearMemory** - performs a pattern lookup in the target's linear memory. Has parameters similar to **PsSearchVirtualMemory**.

**PsSearchPhysicalMemory** - performs a pattern lookup in the target's physical memory. Has parameters similar to **PsSearchVirtualMemory**.

**PsWalkPageVirtual** - stores page table entries for a virtual address. The address to walk is set similar to **PsSearchVirtualMemory**. The resulting structure is "PS_PAGE_WALK_INFO" has the following fields:
* NumEntries - resolved entry count.
* MaxEntries - maximum entries possible for the current paging mode.
* PageWalkMode - current paging mode.
* LastValidEntry - last valid entry.
* ValidTranslation - if the whole translation is valid, set to 1.
* Entry - page table entries array.

**PsWalkPageLinear** - stores page table entries for a linear address. Has parameters similar to **PsWalkPageVirtual**.

**PsVirtualToPhysical** - converts the virtual address to the physical one.

**PsLinearToPhysical** - converts the linear address to the physical one.

**PsSetBreakPoint** - sets a breakpoint on a physical address. The "pBreakPointId" parameter is optional, but used for the other breakpoint operations.

**PsRemoveBreakPoint** - removes a breakpoint by ID.

**PsClearBreakPoints** - removes all breakpoints.

**PsAddBreakPointFilter** - adds a filter to the breakpoint by ID. There might be several filters for a single breakpoint. Has the following parameters:
* PageTable - a page table that is used to decide whether the breakpoint is suppressed or leads to the debugger break-in. Used primarily to bind a breakpoint to a certain process in the operating system.
* Address - a RIP register value that is used to decide whether to stop the target execution.
* ThreadBase - a GS base value that is used to decide whether to stop the target execution. Used to bind a breakpoint to a certain application thread.
* Selector - CS value that is used to decide whether to stop the target execution.

**PsRemoveBreakPointFilter** - removes a previously set filter from a breakpoint.
