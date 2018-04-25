# Exploring the code

## Basic start

If you are interested in looking at the code the main entry point is [kernel_main](https://github.com/tristanred/micros/blob/master/kernel.c#L61). This is when the kernel starts doing the initialization. kernel_main is usually in a pretty bad state of disrepair. I commit the test code that is triggered at the start of kernel execution so this method usually does not go very far before stopping or crashing. There will be a more standard way of booting up eventually.

## Going deeper

The real start is in [boot.asm](https://github.com/tristanred/micros/blob/master/boot.asm), the file declares some information needed bu GRUB's multiboot launcher. It declares some utility methods to hang up the cpu and then calls kernel_main. The boot.asm file pushes the multiboot header on the stack so kernel_main gets the address of the multiboot structure.

## Boot Sequence

TODO, mostly.