## mov vs movl, and DWORD PTR

#### movl --> 32 bit operation #[At&t syntax]

	`movl     $0x2a,     -0x4(%rbp)`

here moving the 32 bit data --> 4bytes at the address bytes offset from rbp (base frame pointer)

**movl --> l --> long(double word)
movb --> b --> byte
movw --> w --> word
movq --> q --> quadword**

these are used specially for the intermediate values and memory operations.

#### DWORD PTR #[Intel syntax]--> both the dword and ptr are single entity not to be used seperately

DWORD --> double word --> 32 bits
PTR -->  pointer --> pointing to a memory locations

both together means that --> 

`mov DWORD PTR [rbp-ox4], 0x2a`

the moving is not happening between the registers and you are moving to a address

#### mov [both in the At&t and intel syntax]

###### mov (at&t)
it is only used when registers and memory operands are involved, and not when intermediates values are there

used when registers and memory and operands are to switch between each other

e.g.

```
 mov    %rsp,%rbp   {register to register copying}
 mov    -0x4(%rbp),%eax  {memory to register copying 
```

###### mov (intel)

used for all kind of moving, registers , intermediate values, memory locations etc

only when the moving is happening between the intermediate value  and the memory locations, you have to use **memory size specifies** :-

```
mov DWORD PTR [rbp-0x04], 0x2a    {intermediate value to memory moving} accessing 4 byte data
mov BYTE PTR [rbp-0x04], 0x2a    {intermediate value to memory moving} accessing 1 byte data
mov WORD PTR [rbp-0x04], 0x2a    {intermediate value to memory moving} accessing 2 byte data
mov QWORD PTR [rbp-0x04], 0x2a    {intermediate value to memory moving} accessing 8 byte data


mov rsp, rbp   {register to register moving}
mov eax, [rbp-0x4]  { memory to register moving}

```


* mov instruction only copies the data and does'nt alter the source operand.
* data copying bit by bit.
* mov doesn't transform or manipulate the data, just copies it bit by bit from source to destination
* **Note** --> To move data from memory to memory a register is needed as a temporary data storage [[x86-64  architectre and design limitation]]
	* memory to memory directly not possible
	* 1. transfer from memory to register
	* 2. then transfer from register to another memory address


`mov %fs:0x28, %rax`
- fs --> segment register in x86_64
- *fs* --> repurposed for accessing the **thread local storage**
- fs:0x28 --> offset into the **Thread Control Block**
	- meaning of the instruction :-
		- compiler security check inserted by the compiler.
		- go to the 0x28 offset from the Thread Control Block
		- fetch the value from there and put it inside the RAX register.
		- 0x28 offset --> in the **TCB** points to the *stack canary*
			- **Stack Canary :-** detect stack smashing attacks.
			- check for stack smashing and buffer overflow before returning.
			- More on this later.


###### movabs (both in the intel and at&t syntax)

movabs --> *move absolute*

- move 64-bit immediate constant into a 64-bit register
- 2 byte opcode + 8 byte immediate

#### movswl (at&t syntax)

`movswl source destination`
movs --> move with sign extension
w --> source is 16-bit
l --> destination is 32-bit

- move a 16-bit signed value sign-extend it to 32-bit and store it into destination.

[[Intermediate extension in the aassembly]]


#### movsxd (intel syntax)

sign extend 32-bit value to 64-bit and then move it to register or memory



