```
org 0x7c00
bits 16
.start
	mov ah, 0eh,
	mov al, 'A'
	mov bx, 0
	int 0x10

	jmp $

times 510-($-$$) db 0
dw 0xAA55

```
org --> origin --> assembler loads the instruction after this code from address 0x7c00

0x7c00 -->  bios's first boot sector is 0x7c00 and we are telling the assembler to load the binary at address 0x7c00

bits 16 --> tells assembler to produce 16 bit binaries

 --> 16 bit binaries --> this binary runs in real mode
 --> real mode --> mode in which cpu starts when powered on --> can only load 16 bit code.

.start --> label to mark the beginning of the code 

labels in assembly --> used to jump to or reference the code section.

mov ah, 0eh, --> assembler tells that move the 0x0e value into the ah register.

ah register --> upper half of the ax register --> 8bit
al register --> lower half of the ax register --> 8bit
ax register --> 16 bit accumulator register

0x0e --> bios interrupt function no. --> for teletype output

mov al, 'A' --> writes the character A into the al register --> what character to write to the tty output

mov bx, 0 -->  laters gaters

int 0x10 --> bios interrupt for bios video teletype interrupt

jmp $ --> jmp --> jump instruction --> $ --> represents current address
this tells the cpu to jump to its own current address. running an infinite loop.

here ends the .start section.

`times 510-($-$$) db 0` --> times instruction the loop 510-x no.of times here
$ --> represents current address
$$ --> represents origin address

db --> define byte instruction --> db 0 define byte with value 0

times x db 0 --> runs the loop x times and fills the memory with 0

dw 0xAA55 --> tells the assembler to allocate 2 bytes of memory and store the specified value in that location.

0xAA55 --> an 16 bit hexadecimal no.--> marker value to define the end of the boot sector --> it is the value by which bios recognizes that the sector is **bootable**

dw --> uses --> 1.boot signature--> defines the end of the boot sector
				2.data storage --> used as a variable to store data
				3.instruction


the infinite loop inside the start section assembled during the assembly phase.
and runs infinitely during execution phase.

the section after that is assembled during the assembly phase to determine the size of the file and the end of the boot sector.



