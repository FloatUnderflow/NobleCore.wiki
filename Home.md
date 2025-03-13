# Noble
## Introduction
Noble is a virtual machine (VM) and programming suite for the widely available Arduino platforms. This is a virtual chip designed to run games on processors designed for embedded platforms, and to provide tools for writing games on this virtual chip. 
### Why is this necessary?
In general sense it's just for fun, but specifically because a virtual machine allows us to (in effect) change the operating behaviour of these chips without having to re-flash the ROM every time we want that change to occur. This is particularly suited for something like a low-power handheld console because it allows us to swap in new instructions in a similar manner to changing out game cartridges on conventional devices.
### How does this happen?
Essentially in 3 parts - The VM, Noble General-Purpose Language (NGPL), and Noble Assembly Language (NAL). The VM provides a consistent environment for interpreting NAL sequences, which are in turn produced by the NGPL compiler from user code. VM implementations will vary based on the underlying hardware but will support the same standard set of assembly instructions for interpretation so as to make NGPL code portable between targets.