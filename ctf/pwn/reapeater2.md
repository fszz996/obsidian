buf : 1024
输入大小 : 1025
write : 1088


\*8
跳转地址 8
save rbp 8
buf\[1024]

leave:
```asm
mov rsp, rbp
pop rbp
```