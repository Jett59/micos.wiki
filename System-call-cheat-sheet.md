## Calling conventions
These are the Micos system call calling conventions for all supported architectures.
### AMD64
- System call number in rdi.
- Subsequent arguments in rsi, rdx, r10, r8 and r9.

## List of Micos system calls
<table>
<caption>Micos system calls</caption>
<tr>
<th>Number</th>
<th>Mnemonic</th>
<th>Arg 0 (rsi)</th>
<th>Arg 1 (rdx)</th>
<th>Arg 2 (r10)</th>
<th>Arg 3 (r8)</th>
<th>Arg 4 (r9)</th>
</tr>
<tr>
<td>0</td>
<td>MESSAGE_POST</td>
<td>Message header</td>
<td>Message payload</td>
<td>-</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>1</td>
<td>MESSAGE_PENDING</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>2</td>
<td>MESSAGE_GET</td>
<td>Message (pointer)</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>-</td>
</tr>
</table>
