1. run the compiler with -g flag to enable gdb support.
2. gdb file ./a.out
3. gdb run
4. gdb break ./recursion.c:7 #breakpoint at line 7
5. gdb break myfunc #To put break at a function
6. gdb step
7. gdb next
8. gdb print my_var #for printing value of variable
9. gdb print/x my_var #same thing above but with hexadecimal value
10. gdb watch my_var #whenever the variable value changes or modified program stops
11. gdb info breakpoints #Lists all of the break points you have set
12. gdb info args #list arguments values of current stack frame
13. gdb info registers #list registers values
14. gdb info frame #list information about current stack frame
15. gdb info locals #list local variable values of current stack frame
16. gdb delete no. #deletes the desired breakpoint
17. gdb finish #runs until the current function is finished
18. gdb backtrace #produces a stack trace leading to the segfault after running (gdb run) --> list of function calls.
19. gdb where #same as backtrace
20. gdb help [command] #gives info. about the gdb command

**Conditional Breakpoints :-**

gdb break ./recursion.c:7 if i >= ARRAYSIZE

**GDB with pointers:-**
`struct entry *e1 = {//do something}`

`gdb print e1` #print the address of the pointer.
`gdb print *e1` #print the entire content of the structure pointer references
`gdb print e1->key`
`gdb print e1->variable1`
`gdb print e->next->next->key`

# Extra gdb commands
`gdb tbreak main` --> temporay break at main
`gdb start` --> under the hood previous command works
`info address main` --> address of the main section
`info registers rsp` --> register address and data inside that address
`info proc mappings`  --> info of all of the dynamically linked libraries
	`0x00007ffff7fc4000 0x00007ffff7fc6000 0x2000             0x0                r-xp  [vdso]`

		fc4000 --> base address
		fc6000 --> ending address 
		r-xp --> memory permissions --> read, execute, private
		vdso --> the shared libraries
		0x2000 --> size of the memory region

`set disassembly-flavor intel`
`disassemble main`
`set disable-randomization off`


**Reverse Debugging**
first run the program, by putting all the breakpoints
then do
`target  record-full`
there are 3 options :-
1. record-full
2. record-core
3. record-btrace
		after doing that :-
		1. reverse-setp --> go back one line in the C code
		2. reverse-stepi --> go back one instruction.
		3. reverse-search

**Stack Frame**
`info frame` --> show the current stack frame.
`info locals` --> prints all of the local variables of the current function
	you'll only see these if the compiler did'nt optimised the variables, and only used frame pointers ?? later.

`x` --> for examining memory
e.g. :-
```
x/32x $rsp --> examine 32 words from stack pointer.
x/32x $rbp --> examine 32 words from base pointer.
x/16gx $rbp --> examine 16 quadwords from base pointer
```

`layout asm` --> see the disassembly in GDB TUI mode
`layout regs` --> shows the registers
`layout split` --> to see all source, assembly and stack at once.


 