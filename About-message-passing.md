## Introduction
Message passing is a method of interprocess communication (IPC) commonly used in micro kernels.  
The basic concept is fairly straight forward. One thread or process sends a message to another thread or process, and the other thread or process handles the message.
## Design desisions
- Fixed length or variable length messages. Fixed length messages are faster, but they also are less flexible. Variable length messages are slower, but allow transfering more data in a single message.
- Synchronous or asynchronous messages. Asynchronous messages can make better use of CPU time, as the sender can do something else while waiting for a response. Synchronous messages can be more efficient if the sender is performing a synchronous operation.

### Fixed length messages
#### Pro
The process for copying a fixed length message is very simple. The message can be passed to the kernel, which can put it into a pre-allocated buffer. To retrieve the message, the receiver could allocate space for the message on the stack, and then the kernel could copy the message into the stack variable.
#### Con
As an example, imagine that process A wants to upload a large file to process B. Using fixed length messages, this could be a little bit difficult: process A can't fit its file into a single message. There are a couple of solutions to this:
1. Split the file into several messages. This would work best if the messages were relatively large, so there would not be too much overhead.
2. Store the file somewhere accessible to process B and send a pointer to it in a message. This requires the use of another IPC mechanism (such as shared memory), but has a lower overhead with smaller message sizes.

### Variable length messages
#### Pro
The problem with fixed length messages does not exist with variable length messages. Process A could simply send a large message to process B.
#### Con
Variable length messages are slower to send and receive, as the size of the message has to be determined before copying the message. In the above example, the kernel would have to check the size of the message, allocate that amount of memory, and finally copy the message into it. When process B tries to get the message from the kernel, it will have to get the size of the message, allocate that amount of memory, read the message into it, and finally process the data.

### Asynchronous messages
#### Pro
Imagine process A wants to upload a file to process B. This is what asynchronous messages are good for. Process A does not need to wait for process B, so it can go on with its next task. This would be a very efficient use of resources.
#### Con
Imagine process A wants to download a large file from process B. This is what asynchronous messages are not good for: process A has nothing to do while process B is sending the file. Process A would just have to sleep while process B was working on the file. This is an inefficient use of resources.

### Synchronous messages
#### Pro
Imagine process A wants to download a file from process B. This is what synchronous messages are good for. Process A can send the message to process B, which can be immediately run during process A's CPU time. Process A does not have to sleep, as process B is using its CPU time to send the file.
#### Con
Imagine process A wants to tell process B to update a status indicator. Process A does not want to wait for process B to finish updating the progress indicator before doing anything else.  
The solution to this problem is to have process B return immediately, and signal another of its threads to update the progress indicator. This is still not a very efficient use of resources.

## Message passing in Micos
In Micos, messages are fixed length (16 bytes) and asynchronous. This allows for fast communication of small pieces of data, without unnecessary memory allocations.

A Micos message consists of a header and a payload.
The header consists of a to and a from thread id (16 bits each), and a 32 bit opcode. The payload consists of 8 bytes of more-or-less anything you like. 
See [message.h](https://github.com/Jett59/micos/tree/master/kernel/include/message.h).
