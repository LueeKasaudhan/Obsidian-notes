
### Instruction Encodings

```
[Opcode] + [REX prefix (if needed)] + [ModR/M byte] + [SIB byte (optional)] + [Displacement (optional)]

this is how the assembly instructions are encoded --> most general representation
```
assembly instructions --> converted into binary ( machine code )

the conversion is --> instruction encoding

- **instruction encoding = opcode + operands + extra info (e.g. displacement and scaling )**
- e.g. ` mov eax ebx ` --> machine code encoding ` 89 D8 `
	- 89 --> opcode for **mov r/m32, r32** 
	- D8 --> tells cpu destination is **eax**, source is **ebx** --> D8 is the **==ModR/M byte==**
		- **ModR/Mbyte** :-
			- Encodes the register envolved
			- tells cpu what kind of the operand it is working with
			- Three parts calculation :-
				- 
					

Note :- **mov** opcode clarification :- 89 is not always the case value changes dependending upon the 
1. register types used, --> ah, al, eax, ebx, rax etc.
2. wether the transfer is happening from register to register/memory or register/memory to register
3. use of control register
4. use of segment register
5. zero sign extend move --> later [[Programming Languages/x86-64 assembly/Mystery Listery|Mystery Listery]]
6. use of immediates of different sizes
7. use of float data (aligned-packed, and unalign-packed) -->[[Programming Languages/x86-64 assembly/Mystery Listery|Mystery Listery]]
8. mov opcode for some types :-
	1. reg -> mem : 0x89
	2. mem -> reg : 0x8B
	3. imm -> mem : C7
	4. imm -> reg : B8 - BF different for all registers

Note :- sometimes you'll see instruction `movabs` --> not an actual opcode, just an interpretation NASM use to represent 64-bit operand use here.


---

| Bits |     | Purpose                                         |
| ---- | --- | ----------------------------------------------- |
| 7-6  | mod | addressing mode (register or memory)            |
| 5-3  | reg | source/ destination register(opcode dependence) |
| 2-0  | r/m | another register or memory operand in use       |

---
# ModR/M + SIB values for opcode 0x89 and 0x8b

#### ModR/M byte calculation only (no SIB)

- **mod** ( addressing modes )
	- 7th and 6th bit :-
		- 11 --> both operand register
			direct register to register e.g. :-
			 `mov rax, rbx`
		- 00 --> register encoded for memory address
			e.g. :- `mov eax, [ebx]` etc
		- 01 --> memory address with 8 bit displacement
			register encoded along with the 8-bit displacement for memory address
			e.g.  :- `mov eax, [ebx+0x10]`
		- 10 --> memory address with 32 bit displacement
			e.g. :- `mov eax, [rax + 0x12345678] `
- **reg** (registers)
	- 5th, 4th, and 3rd bit :-
		- *Always maps to a register* --> no memory or immediates
		- role of the register depends upon the instruction opcode
		- reg is destination/source --> depends upon the opcode
		- memory addressing --> handled by the mod and r/m field bits not reg field bits
		- Note :- In some cases reg field is also used as opcode extensions --> [[Programming Languages/x86-64 assembly/Mystery Listery|Mystery Listery]]
		- reg bits
			- 000   EAX(32-bits)   RAX(64-bits)
			- 001   ECX                     RCX
			- 010   EDX                     RDX
			- 011   EBX                     RBX
			- 100   ESP                     RSP
			- 101   EBP                     RBP
			- 110   ESI                       RSI
			- 111   EDI                      RDI
- **r/m** 
	- 2nd, 1st, and 0th bit :-
	- is r/m register, memory, or immediate ?
		- depends upon the mod field bits 7th and 6th bit
			- 11 --> registers only
			- 00 --> register encoded for memory address ( no displacement )
			- 10 --> memory address with 32 bit displacement
			- 01 --> memory address with 8 bit displacement
	- r/m encodings when --> mod != 11
		- 000     [RAX] OR [EAX]
		- 001     [RCX] OR [ECX]
		- 010     [RDX] OR [EDX]
		- 011     [RBX] OR [EBX]
		- 100     use of SIB bytes for scaled Index addessing
		- 101     if mod=00 then absolute addressing [disp32]
		  [disp32]--> an absolute memory address
		  e.g. mod:00 r/m:101
				  ` mov eax, [0x12345678] ` 
				  loads from an absolute address, and into the EAX
		  else [RBP] OR [EBP]
		- 110     [RSI] OR [ESI]
		- 111     [RDI] OR [EDI]
	- r/m encodings when --> mod = 11
		- 000    EAX    RAX
		- 001    ECX    RCX
		- 010    EDX    RDX
		- 011    EBX     RBX
		- 100    ESP     RSP
		- 101    EBP    RBP
		- 110    ESI      RSI
		- 111    EDI     RDI
	- r/m encodings when --> mod = 01 and 10
		- the bits denoting the register will be similar.
		- all of the things will be like in case of mod = 00
		  the only thing different will be the bits displacement. e.g. :-
			- mov ecx, [edx+0x10] --> when 8 bit displacement : mod = 01
			- mov eax, [ebx+0x12345678] --> 32 bit displacement : mod = 10

#### ModR/M byte calculation along with SIB                      (Scale Index Base)

**Only present when ==mod != 11== and ==r/m = 100==**

used for complex memory addressing :-
[(base + (index * scale)) + displacement]

- mod : 00, r/m : 100 --> SIB byte
	- e.g. `mov eax, [rax + rax*2] ` --> uses only SIB byte **base + index * scale**`
- mod : 00, r/m : 101 --> disp32(absolute addressing)
	- e.g. `mov eax, [0x12345678] `  --> absolute address used
`

- mod : 10 , r/m : 100 --> SIB with 32-bit displacement
	- e.g. `mov eax, [rax + rbx*2 + 0x1234abcd] ` --> SIB +32-bit displacement
- mod : 10 , r/m : 101 --> rbp+32-bit displacement
	- e.g. `mov eax, [rbp + 0x12345678] ` --> only rbp is used in this case as base register

- mod : 01, r/m : 100 --> SIB with 8-bit displacement
	- e.g. `mov eax, [rax + rbx*2 + 0x8] ` --> SIB + 8-bit displacement
- mod : 10, r/m : 101 --> rbp+8-bit displacement
	- e.g. ` mov eax, [rbp + 0x10] ` --> only rbp is used in this case as base register


###### SIB byte structure

8-bit long structure :-

- **Scale**
	- 7th and 6th bit
		- 00       x1
		- 01       x2
		- 10       x4
		- 11       x8
- **Index**
	- 5th, 4th, and 3rd bit
	- How much to scale from a register's content or value inside register
		- 000     RAX
		- 001     RCX
		- 010     RDX
		- 011     RBX
		- 100     no value is used and no index is set and  scaled directly with base
		- 101     RBP
		- 110     RSI
		- 111     RDI
- **Base**
	- 2nd, 1st, and 0th bit
	- base register decision
		- 000        RAX
		- 001        RCX
		- 010        RDX
		- 011        RBX
		- 100        RSP 
		- 101        RBP if mod != 00
		- 110        RSI
		- 111        RDI

*Special Case*
- mod : 00, reg : any, r/m : 100, 
	- SIB.scale : any, SIB.index : any, SIB.base : 101
		- **absulute addressing disp32 is used instead of RBP**
		- e.g. [disp32 +  (index * scale)]

## ModR/M+SIB values for 0xC7

1. the *reg*  value in the ModR/M becomes subopcode and always remains 000
2. the *reg* value is completely ignored
3.  format of the instruction --> C7 + ModR/M + SIB + Immediate32
4. mod != 11 --> never, rest is the same

## ModR/M+SIB values for 0xB8 - 0xBF

- B8     mov eax, imm32
- B9     mov ecx, imm32
- BA     mov edx, imm32
- BB     mov ebx, imm32
- BC     mov esp, imm32
- BD     mov ebp, imm32
- BE     mov esi, imm32
- BF     mov edi, imm32

e.g. `mov eax, 0x12345678` --> B8 78 56 34 12 --> no such thing as ModR/M here

can also used 0xC7 with mod 11 to transfer immediate to registers

###### Note :- all of the opcode bytes and modr/m byte and sib byte along with the addresses or anything will be written seperately

**Till now whatever instruction we entered, were all doing 32-bit operations and using the general purpose registers**



### REX Prefixes (values : 40 - 4F)

what is **REX** prefix :- 1. not an specific assembly instruction
				   2. enables the use of extended registers R8-R15 adding 8 more registers
				   3. enables 64 bit operand size [later on this]
				   4. 1 byte prefix comes before opcode
				   5. byte format --> 0100WRXB

- 7th, 6th, 5th, and 4th bit --> fixed --> 0100 *Enables 64 bit operations*
- 3rd bit --> W 
	- represent width
	- W = 0 ---> even though the mode is changed from 32-bit to 64-bit the instruction uses 32 bit opreands
		- e.g. mov rax, rbx -->w = 0 --> 32-bit move
	- W = 1 ---> uses 64-bit operands
		- e.g. mov rax, rbx --> w = 1 --> 64-bit move
- 2nd bit --> R
	- reg field register extension in ModR/M
	- R = 1 --> use of r8 - r15 in the reg field.
	- R = 0 --> don't use the extended registers in the reg field
- 1st bit --> X
	- Index register extension in the SIB byte
	- use of r8 - r15 in the index section of the SIB byte
	- if SIB byte not used REX.X --> is ignored
	- X = 1 --> enable use of r8 - r15 in the SIB byte's index section
	- X = 0 --> don't use the extended registers in the SIB byte's index section
- 0th bit --> B
	- extends the *base field in SIB-byte* or *the r/m field in the ModR/M*

