architecture and ABI-specific protocol

1. how parameters are passed at low level and their mechanism
2. which registers or memory location hold the function's  return value
3. how stack frame constructed and deconstructed on function entry and exit
4. who is responsible for stack cleanup used for arguments. caller or callee
5. register preservation


--> Important for binary compatibility

e.g. 
1. x86 --> 32 bit --> use `cdecl` calling convention
	1. args pushed onto stack right to left order
	2. return value function stored in eax register
	3. register preservation --> myster listery ??
	4. caller cleans up the stack ??
2. x86 --> 32 bit --> using `stdcall` calling convention
	1. same as `cdecl` but callee cleans up the stack
	2. use --> win api
3. x86-64 systemV AMD64 ABI  (linux/unix based)
	1. integer/pointer args are passed in registers :-
		1. RDI
		2. RSI
		3. RDX
		4. RCX
		5. R8
		6. R9       in the order from top to bottom
	2. floating point -->
		1. XMM0
		2. XMM1
		3. XMM2
		4. XMM3
		5. XMM4
		6. XMM5
		7. XMM6
		8. XMM7     order is preserved top to bottom
	3. arguments more than 6 passed onto the stack.
	4. return value of function:-
		1. Integer --> stored on RAX
		2. floating points --> stored on XMM0
	5. Caller cleans up the arguments on the stack 
	6. register preservation --> saving register onto the stack --> Two types :
		1. Caller saved registers
		2. Callee saved registers
4. X64 calling conventions (windows) `__fastcall`
	1. first four args stored on the register
		1. RCX
		2. RDX
		3. R8
		4. R9  order is preserverd , top to bottom
	2. floating point args
		1. XMM0
		2. XMM1
		3. XMM2
		4. XMM3   order preserved.
	3. rest arguments/extra args stored onto the stack
	4. return value of function
		1. Integer --> stored in RAX
		2. Floating point --> XMM0
	5. caller cleans up the args on the stack
	6. register preservation --> same concept used, like in the system V ABI



Register preservation :- 

ABI which considers/specifies some registers volatile and some non-volatile.
1. Volatile registers --> can be destroyed or overwritten
		if the caller needs the value in the register after the function call it'll have to  save and restore them. otherwise there is no need to preserve them.
	- e.g. register used for storing the arguments of the function just before the function call -->arguments pushed onto the stack if needed later otherwise no need.
2. Non-Volatile registers --> they must be saved and restored by a function that uses them.
	- e.g.  base pointer register(RBP)of the main function, pushed onto the stack by the called function foo() after the instruction `call foo()` is executed. So that it can be restored again later to continue the execution of rest of the main section instructions.

Volatile --> called caller-saved
Non-Volatile --> called callee-saved

decides/specify which register value to
1. keep all the way till the function is executed.
2. can be discarded/overwritten  freely.


basically which registers must reatain their value across the function calls.

Types of register preservation:-
1. caller saved registers :-
	1.  RAX, RCX, RDX, RSI, RDI, R8, R9, R10, R11
	2. XMM0-XMM15 all SSE registers
2. callee saved registers
	1. RBX, RBP, R12, R13, R14, R15
	2. RSP is always preserved