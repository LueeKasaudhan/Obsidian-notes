1. `__fastcall` calling conventions
2. `__vectorcall` calling conventions
3. types of immediates in assembly
4. RISC execption handling model 
5. what's a tail call optimization and stack alignment support
6. what is thread local storage how is segment reigster fs and gs related to it.[[At&t vs intel]]
7. [x]  how does the caller or the callee cleans up the stack after the call[[Calling conventions]] [[Understanding stack & Register Preservation of Calling conventions.canvas|Understanding stack & Register Preservation of Calling conventions]]
8. [x] what does register preservation means[[Calling conventions]]
9. [x] how does the rip register automatically jumps to the called function's address[[3.Subroutines]]
10. difference between call and callq instruction
11. what is moveaps instruction
12. SSE/AVX instructions --> related to the floating point types
13. why doesn't the cpu instruction encoding allows operation on more than one memory operands ?
14. Errors caused due to register spill, register spill security vulneribility case study
15. register to register pipelining and register to memory pipelining
16. aslr on, and aslr off --> how these affect the binaries.
17. static data allocation of .rodata etc... contrast it with heap memory and stack allocation
18. how does the .main section of the .foo section access the data inside the different section like .rodata, and how are they mapped/connected with each other.
19. `_start`  section --> first entry point of a program --> what does this contain.
20. what is a near function call
21. How does ASLR work
22. what is assembly indirect call or the assembly direct relative call
23. [x] In which case the reg field bits are used as an opcode extensions.[[Cpu understanding Assembly]]
24. use of segment and control registers
25. what are the float types --> aligned, unaligned, packed, unpacked, aligned-packed, unaligned-packed etc,
26. [x] difference between mov and movl --> atnt flavour disassembly [[At&t vs intel]]
27. [x] does the movl and DWORD PTR means the same [[At&t vs intel]]
28. [x] Stack alignment   [[2.Stack]]
29. [x] what's a frame pointer --> done --> base address of a section or function  [[1.Intel register evolution]]  [[Understanding stack & Register Preservation of Calling conventions.canvas|Understanding stack & Register Preservation of Calling conventions]]
30. How CPU handles speculative executions, register spilling, side channel spilling.
31. what is side channel spilling like spectre.

New tasks to-do later
	1. write custom opcodes
	2. Do shellcoding
	3. writing test binaries and go deeper into instruction encoding
	4. encoding real instruction by hand
	5. write my own assembler

