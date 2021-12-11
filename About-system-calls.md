## Introduction
System calls are the way applications communicate with the operating system kernel. The application fires a system call, passing a system call number and a list of arguments. The kernel receives these arguments and calls one of its functions according to the system call number.

For example, in Micos the system call number 0 is named MESSAGE_POST. It takes 2 arguments: the header and the payload. The kernel receives the system call number (0) and the arguments (header and payload). It looks up system call 0, and calls the function message_post with the necessary arguments (in this case, header and payload). 
## Under the hood
The actual method of making a system call depends on the particular CPU architecture (X86, ARM, etc.).

These are the methods used on all architectures currently supported by Micos:
### AMD64 (X64, X86-64)
- Load the system call number and arguments into the registers designated by the kernel.
- Execute the 'syscall' instruction.

Example (AT&T syntax):
```as
/*Send a message with opcode=72 to thread 1*/
movq $0, %rdi /*System call number*/
/*Header*/
movq $72, %rsi /*Opcode*/
shlq $16, %rsi
orq $1, %rsi /*Target thread*/
shlq $16, %rsi
movq $0, %rdx /*Payload*/
syscall /*Initiate system call*/
```
## System calls in Micos
For a list of Micos system calls and an overview of the Micos system call calling conventions, please consult the [system call cheat sheet](https://github.com/Jett59/micos/wiki/System-call-cheat-sheet).
