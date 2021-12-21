## [UNIX System Calls](http://www.di.uevora.pt/~lmr/syscalls.html)
> UNIX system calls are used to manage the file system, control processes,
     and to provide interprocess communication.  The UNIX system interface
     consists of about 80 system calls (as UNIX evolves this number will
     increase).
1. A system call is just a request for the operating system to do something on behalf of the user's program. 
2. The system calls are functions used in the [kernel](https://pt.wikipedia.org/wiki/N%C3%BAcleo_(sistema_operacional)) itself.
3. The system call appears as a normal C function call. However since a system call executes code in the kernel, there must be a mechanism to change the mode of a process from user mode to kernel mode.
4. The instruction that causes the mode change is often referred to as an ["operating system trap"](https://pediaa.com/difference-between-trap-and-interrupt/) which is a software-generated interrupt. 
5. The kernel looks up the system call number in a table to find the address of the appropriate kernel routine that is the entry point for the system call and to find the number of parameters the system call expects. 
## 