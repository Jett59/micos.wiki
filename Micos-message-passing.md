## Overview
Micos passes fixed length (16 byte) messages. These messages are composed of a header and a payload.
### Message header
The message header is composed of a pair of thread ids (to and from) and a 32 bit opcode. The from field is filled out automatically, and the to field is used to choose where to put the message. The opcode is used to have multiple message types for a single target.

The structure is as follows:
```c
typedef struct {
  thread_t from, to;
  u32_t opcode;
} message_header_t;
```

### Message payload
The message payload is 8 bytes of miscellaneous data. The structure looks like this:
```c
typedef union {
  void* ptr;
  u64_t u64;
  u32_t u32;
  u16_t u16;
  u8_t u8;
  u32_t u32s[2];
  u16_t u16s[4];
  u8_t u8s[8];
} message_payload_t;
```
## Message passing functions
There are three functions used for message passing: message_post, message_pending and message_get.
### message_post
```c
message_delivery_status message_post(message_header_t header, message_payload_t payload);
```
This function posts the message composed of (header, payload) to the thread id in the to field of the header, and fills out the from field with the current thread id.

message_delivery_status is defined as follows:
```c
typedef enum {
  MESSAGE_DELIVERED,
  MESSAGE_TARGET_BUSY, // No message slots available on the target's message buffer
  MESSAGE_TARGET_NOT_FOUND
} message_delivery_status;
```
This could be used to resend a message if the target is busy, or to log an error message if the target does not exist.

### message_pending
```c
u16_t message_pending();
```
This function returns the number of pending messages in the current thread's message queue.

### message_get
```c
void message_get(message_t* message);
```
This function gets the next message on the current thread's message queue, and stores it in *message. If the message queue is empty, this function sleeps until a message arrives.

This function can be used to write a message loop like this:
```c
message_t message;
while (1) {
  message_get(&message);
  switch (message.header.opcode) {
    ....
  }
}
```
