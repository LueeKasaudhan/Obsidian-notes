#### Zero extension

- Used for Unsigned integers
- fill the upper-bits with 0
- used when the msb does'nt have to indicate signed value or an unsigned value is needed
- can also convert signed values to unsigned values.

**Assembly instruction to do that** :-

`movzx %al, %eax`

0xAB = 10101011
zero-extend → 00000000 00000000 00000000 10101011 = 0x000000AB
 
#### Signed extension

- used for Signed integers
- copies the signed  bits --> (MSB) to all of the upper bits.
- used to sign-extend the signed value to increase their size.
- if MSB is 1 --> it's negative in two's complement


**Assemblyl instruction to do that** :-

`movsx %al, %eax`

0xAB = 10101011 = -85 in 8-bit signed
sign-extend → 11111111 11111111 11111111 10101011 = 0xFFFFFFAB = -85 in 32-bit signed

*More assembly instruction for signed value operation*

```
movsx   %al, %eax   ; move byte to eax, sign-extend
movsbw  %al, %bx     ; AT&T: move byte to word, sign-extend
movswl  -0x2a(%rbp), %eax ; sign extend word to long

```

there are more combination's like this --> learn as you go.

- Note :- why we do this --> correct mathematical calculations.
  if we don't do this the mathematics goes boom.

`movsxd --> for sign extending 32-bit to 64-bit value`
`movzxd --> don't exist --> there is only movzx even for 32-bit values`
