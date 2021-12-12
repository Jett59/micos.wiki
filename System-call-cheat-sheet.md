## Calling conventions
These are the Micos system call calling conventions for all supported architectures.
### AMD64
- System call number in rdi.
- Subsequent arguments in rsi, rdx, r10, r8 and r9.
- Return value in rax.

## List of Micos system calls
<table>
<caption>Micos system calls</caption>
<tr>
<th>Number (rdi)</th>
<th>Mnemonic</th>
<th>Return value (rax)</th>
<th>Arg 0 (rsi)</th>
<th>Arg 1 (rdx)</th>
<th>Arg 2 (r10)</th>
<th>Arg 3 (r8)</th>
<th>Arg 4 (r9)</th>
</tr>
<tr>
<td>0</td>
<td><a href="Micos-message-passing#message_post">MESSAGE_POST</a></td>
<td>Delivery status (message_delivery_status)</td>
<td>Message header (message_header_t)</td>
<td>Message payload (message_payload_t)</td>
<td>-</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>1</td>
<td><a href="Micos-message-passing#message_pending">MESSAGE_PENDING</a></td>
<td>Pending messages (u16_t)</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>2</td>
<td><a href="Micos-message-passing#message_get">MESSAGE_GET</a></td>
<td>-</td>
<td>Message (message_t*)</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>-</td>
</tr>
</table>
