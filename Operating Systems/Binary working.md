- binary loaded into the RAM by loader from disk (ld.so)
- ld.so loads multiple section of the binary into the ram
	- With ASLR address space layout randomisation:
	 1. ALSR on/off checking :-
		 1. cat /proc/sys/kernel/randomize_va_space
		 2. sysctl kernel.randomize_va_space
		 3. dmesg | grep -i "randomize" --> doesn't work always, depend upon the kernel configuration set during the kernel compilation.
	2. Output values:-
		1. 0 --> ASLR disabled
		2. 1 --> ASLR enabled (conservative randomization)
		3. 2 --> ASLR enabled (agressive randomization)/full randomization
	3. Note :- GDB automatiacally disables the aslr feature to disable this
	   (gdb) set disable-randomization off
	4. To temporarily disable aslr :-
	   `setarch $(uname -m) -R ./hello ` --> hello binary to run with aslr disabled
	5. 