# Virtualization

1. **Process** --> Operating system abstraction for a running program
2. **Time Shraring**
3. **Context Switching**
4. **Policies** -->algorithms used in an operating system e.g. scheduling policy
5. **Machine State** --> read, write data the program can read while running. Execution parts of the machine.
6. **Address Space** --> Memory that process addresses.
7. **Program Counter/ Instruction Pointer Registers** --> Points to next executable instruction.
8. **Stack pointer & Function Pointer** --> Manage stack for function parameters, local variables and return addresses etc.

**Process API**
1. Create
2. Destroy
3. Wait
4. Status
5. Miscellaneous Control e.g. process suspension etc

**Program Loading Process**
1. Eagerly --> program loaded into memory all at once.
2. Lazily --> loading the pieces of code as they are needed.

**Process States**
1. Running State --> process running on process
2. Ready --> ready to run but OS did'nt run it
3. Blocked --> 