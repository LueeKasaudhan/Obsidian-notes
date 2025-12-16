```
Dump of assembler code for function _start:

=> 0x00007ffff7fe35c0 <+0>:	mov    rdi,rsp
   0x00007ffff7fe35c3 <+3>:	call   0x7ffff7fe41d0 <_dl_start>

.........................................................XXXXXXXX................................................

Dump of assembler code for function _dl_start:

Address range 0x7ffff7fe41d0 to 0x7ffff7fe4871:
=> 0x00007ffff7fe41d0 <+0>:	endbr64
   0x00007ffff7fe41d4 <+4>:	push   rbp
   0x00007ffff7fe41d5 <+5>:	mov    rbp,rsp
   0x00007ffff7fe41d8 <+8>:	push   r15
   0x00007ffff7fe41da <+10>:	push   r14
   0x00007ffff7fe41dc <+12>:	push   r13
   0x00007ffff7fe41de <+14>:	push   r12
   0x00007ffff7fe41e0 <+16>:	push   rbx
........................ a lots and lots of disassembly code...............................


Dump of assembler code for function _dl_start_user:

=> 0x00007ffff7fe35c8 <+0>:	mov    r12,rax
   0x00007ffff7fe35cb <+3>:	mov    r13,rsp
   0x00007ffff7fe35ce <+6>:	mov    edx,DWORD PTR [rip+0x1a4dc]        # 0x7ffff7ffdab0 <_rtld_global+2736>
   0x00007ffff7fe35d4 <+12>:	test   edx,0x2
   0x00007ffff7fe35da <+18>:	je     0x7ffff7fe35ed <_dl_start_user+37>
   0x00007ffff7fe35dc <+20>:	mov    esi,0x1
   0x00007ffff7fe35e1 <+25>:	mov    edi,0x5001
   0x00007ffff7fe35e6 <+30>:	mov    eax,0x9e
   0x00007ffff7fe35eb <+35>:	syscall
............................................xxxxxxxx........................................................

Dump of assembler code for function _init_first:

   0x00007ffff7dc9420 <+0>:	endbr64
   0x00007ffff7dc9424 <+4>:	push   rbp
   0x00007ffff7dc9425 <+5>:	mov    eax,edi
   0x00007ffff7dc9427 <+7>:	mov    rbp,rsp
   0x00007ffff7dc942a <+10>:	sub    rsp,0x20
   0x00007ffff7dc942e <+14>:	cmp    BYTE PTR [rip+0x1c881b],0x0        # 0x7ffff7f91c50 <__libc_initial>
...................................................XXXXXXX....................................................

Dump of assembler code for function __init_misc:

=> 0x00007ffff7ebae60 <+0>:	endbr64
   0x00007ffff7ebae64 <+4>:	test   rsi,rsi
   0x00007ffff7ebae67 <+7>:	je     0x7ffff7ebaec0 <__init_misc+96>
   0x00007ffff7ebae69 <+9>:	mov    rcx,QWORD PTR [rsi]
   0x00007ffff7ebae6c <+12>:	test   rcx,rcx
   0x00007ffff7ebae6f <+15>:	je     0x7ffff7ebaec0 <__init_misc+96>
   0x00007ffff7ebae71 <+17>:	push   rbp
   0x00007ffff7ebae72 <+18>:	mov    rdi,rcx
   0x00007ffff7ebae75 <+21>:	mov    rbp,rsp
   0x00007ffff7ebae78 <+24>:	sub    rsp,0x10
   0x00007ffff7ebae7c <+28>:	mov    QWORD PTR [rbp-0x10],rsi
...............................................XXXXXXX....................................................
Dump of assembler code for function call_init:

Address range 0x7ffff7fcb220 to 0x7ffff7fcb34c:
   0x00007ffff7fcb220 <+0>:	cmp    QWORD PTR [rdi+0x28],rdi
   0x00007ffff7fcb224 <+4>:	je     0x7ffff7fcb230 <call_init+16>
   0x00007ffff7fcb226 <+6>:	ret
.....................................XXXXXXX........................................................

_dl_init
_dl_start_user
___libc_start_main_impl




```