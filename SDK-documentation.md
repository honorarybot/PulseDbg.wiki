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

Too tired for today, so just...

* PsPing
* PsGo
* PsBreakIn
* PsStep
* PsSwitchCpu
* PsReboot
* PsReadVirtualMemory
* PsWriteVirtualMemory
* PsReadLinearMemory
* PsWriteLinearMemory
* PsReadPhysicalMemory
* PsWritePhysicalMemory
* PsGetContext
* PsSetContext
* PsGetExtendedContext
* PsSetExtendedContext
* PsReadIo
* PsWriteIo
* PsGetStateInfo
* PsGetCpuInfo
* PsCpuId
* PsReadMsr
* PsWriteMsr
* PsSearchVirtualMemory
* PsSearchLinearMemory
* PsSearchPhysicalMemory
* PsWalkPageVirtual
* PsWalkPageLinear
* PsVirtualToPhysical
* PsLinearToPhysical