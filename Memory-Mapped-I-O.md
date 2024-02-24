Typically each system contains the on-chip peripherals refeered as I/O devies, each I/O device has few registers, such as control, starus, data input and data output registers.
In genral, there two methods to exchange data between CPU and I/O devices, including Port Mapped I/O and Memory mapped I/O.
## Port Mapped I/O
Port mapped I/O uses special CPU instructions which are designed for specifically for I/O operations.
## Memory Mapped I/O
Memory Mapped I/O does not need any special instructions,each register assined to a memory addressvin the normal memory address space of the CPU.Mmeory Mapped I/O is peformed by the the native load and store instructions of the processors.
Therefore, memory mapped I/O is more convenient way to interface I/O devices.

## Memory Mapping function
CPU can only access the virtual address and can't directly write the data to the register address,CPU much obtain the virtual address corresponding to the register physical address address, to convert between physical and virtual address, we need ioremap and iounmap functions.

## ioremap
ioremap function is used to obtain the virtual address coressponding to the specified physical address space.
## iounmap
iounmap function is used release the mapped memory by the ioremap function.