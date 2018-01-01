### atoi (Decimal)
Convert a number in `A` to a decimal representation string starting at `X`
Can be simply converted to an arbitrary base by replacing `div 10` with `div B` where
B is the desired base, or `B` the register for a truly arbitrary function. However this is
limited to bases <= 10 Since digits are converted by simply adding '0'
```
;-----------------------------------------------------------------------
; Convert a number in A to a string starting at X
; X must be at least 6 words long Max output "65535" + null
; Preserves all registers
atoi:
	push A
	push X
	push Y          ; Preserve Y

	push 0          ; Push null terminator
atoi_loop:
	mov  Y, 0       ; Clear upper word
	div  10	        ; 10 is the base
	add  Y, 0x30	; Adjust remainder to decimal ('0')
	push Y          ; Push digit
	test A, A       ; Go till no digits remaining
	jnz  atoi_loop
	
	; Now copy number off stack and into [X]
atoi_copy:
	pop  Y
	mov  [X], Y
	add  X, 1       ; Next index
	test Y, Y
	jnz  atoi_copy
	
	pop  Y
	pop  X
	pop  A
	ret
```