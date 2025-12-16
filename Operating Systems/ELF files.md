**ELF Executable Linkable Format** ---> uses ---> executable file , shared libraries, object files, core dumps etc.

**ELF file** ---> divided in two parts ---> segments and sections



![[Pasted image 20250221171419.png]]
# The pre-processor part
to convert the .c file into .i file or the preprocessed code generated do this --> 

`gcc -E ./hello.c > ./hello.i`
	**OR**
	**to exclude the standred libraries do this**
`gcc -E -nostdinc ./hello.c > hello.i 2>&1`

# The Compiler part

convert the pre-processed .i file into .s file

`gcc -S ./main.i`

this generates the assembly code of the corresponding C code.
# The Assembler part

convert the generated .s file into .o file or object file

`gcc -c ./main.s`

to look at the .o file do the hexdump or xxd

`hexdump -C ./main.o`
OR
`xxd ./main.o`

# The Linker part

convert the .o file into an executable file .exe or .out etc.

`gcc ./main.o`

|Feature|Object File (`.o`)|Executable (e.g., ELF binary)|
|---|---|---|
|✅ **Machine code**|✅ Present|✅ Present|
|❌ **Final memory addresses**|❌ Missing|✅ Present|
|❌ **Linked external symbols**|❌ Unresolved|✅ Resolved|
|❌ **Entry point** (main start addr)|❌ Missing|✅ Present|
|❌ **Executable headers** (like ELF/PE with program segments)|❌ Missing|✅ Present|
|❌ **Library linkage** (e.g., libc, math)|❌ Not done|✅ Linked (or dynamically referenced)|
|🛠️ Debug info (optional)|✅ Optional|✅ Optional|

# The loader part

**Process memory map**

![[Pasted image 20250221175111.png]]

Note :- every process has the kernel mapped to it.
	Reason :- To make it easier for the process to make system calls.

# Address Translation Node

![[Pasted image 20250224180207.png]]

- The Virtual Addresses are logically contiguous
- The addresses mapped in RAM (physical memory) does not need to be contiguous.

# ELF files

- **Stripped ELF ---> can be debugged
- **Non Stripped ELF ---> can't be debugged**

	# **ELF file structures**
	- File (ELF) header
	- Section header
	- Segment(Program) header
	- Sections
	- Segments
	![[Pasted image 20250224182105.png]]
	To determine wether the file is an ELF file we check the "magic numbers"
	every elf file will start from these magic numbers.

	**ELF file Magic numbers** :-  0x7f    0x45    0x4c    0x46   ( 0x7f ELF)

# Elf file header

![[Pasted image 20250224183400.png]]
to look at the file header of a binary elf file do this :-

`readelf -h /path/to/binary`

# Section header

![[Pasted image 20250224183437.png]]

to look at the section headers of a binary elf file do this :-

`readelf -S /path/to/binary`

The actual content of the program are stored inside section headers of the binary.

- To take a look at the particular part of the section header of the elf file do this :-

`readelf -x ".rodata" /path/to/binary`

The section headers contain multiple sections such as :-
	.rodata
	.text
	.init
	.fini
	.eh_frame_hdr
	.eh_frame
	.data
	.bss
	.dynamic
	.comment
	.gnu_debuglink
etc.
**List of all of the common section headers present inside an elf binary [[Section headers]]**


# Segment (Program) header

Segments are collections of logically similar sections.

`e_phoff` variable in the elf file header data structure is the program header offset

to see the program header of a binary file do this :- 

`readelf -l /path/to/binary`

![[Pasted image 20250224190759.png]]

# Views of an ELF file

**Two views of the same ELF file depending upon handler which is handeling the file :- 
1. The Linking View --> when handled by the linker
2. The Execution View --> when handled by the loader

**The Linking View**




# File Inspection

**Commands to use for any file inspection :-**
1. file --> to describe the type of file.
2. size --> size of each section of the binary file.
3. objdump --> to dissassemble the binary and look at its op code and assembly.
4. readelf --> to disect an elf binary and look at its section and segment.
5. ldd --> to look all the shared objects and dependencies used by the binary.
6. strace --> to trace the system calls.
7. ltrace --> to run and trace the library used by the binary
8. hexdump/xxd --> hexdump of the binary.
9. gdb --> a dbugger.
10. strings --> prints all of the strings present inside the binary.
11. nm --> list all the symbols from object files.

# File Manipulation

1. strip
2. vim/nano
3. dd
4. chmod/chown/chgrp

# Statically and Dynamically linked binaries

**Statically linked** --> all the functions which are called recursively by the binary are all                                               all stored inside the binary at the compile time.

- Large size of binary file.
- All the library fuctions are stored inside the binary so does'nt depend on any other dependencies.
- Can't break when the library changes.

**To compile a statically linked binary do this :-**
`gcc -static main.c`

**Dynamically Linked** --> all the library function which the program depend upon are                                                          called at the runtime and those functions are not stored                                                                inside the binary.
- Very small binary file.
- If the dependent library breaks then the binary also stops working.

--> Normal Compilation is Dynamically linked
