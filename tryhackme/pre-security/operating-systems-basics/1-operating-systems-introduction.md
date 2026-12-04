# Operation Systems: Introduction

An operating system (OS) is the core software coordinating what happens on a computer. It is inbetween the user, applications, and the system's physical hardware as a manager. Without an OS, each application would need direct control over pieces of hardware. This would quickly cause conflicts, so the OS handles this by acting as a organizer.

#### System Privilege Layers

Kernel space: 

The privileged, locked down core of the OS. This is where the kernel, part of the operating system that directly manages hardware and system resources, runs. It has unrestricted access to the CPU, memory, storage, and all hardware components.

User space:

Where all standara applications run. Applications are deliberately prevented from accessing hardware directly. They must make a request on the kernels behalf.


