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

## Fork

Using the `fork()` system call, the shell clones itself into another process, with copies of its heap and stack states, as well as the runtime position.
Saving the return value of `fork() - [0:child process|!0:Parent process]` we can obtain information about which process we're in. inside the parent, we can use the wait() to halt its running state until its child process terminates. Once this happens, the parent can take over and resume its next iteration inside the infinite loop.
_**Sockets are the same for both processes**_