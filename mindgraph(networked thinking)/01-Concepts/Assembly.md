**Assembly** language is the **first** language was invented for human to help understanding binary bits.
In other words, it is the way we, **human**, can *talk* to **computers**.
This example is **Hello World** program,

	section .data
	    msg db 'Hello, World!', 0xA  ; string with newline
	    len equ $ - msg              ; length of string
	
	section .text
	    global _start
	
	_start:
	    ; write(1, msg, len)
	    mov eax, 4      ; syscall number for write
	    mov ebx, 1      ; file descriptor 1 = stdout
	    mov ecx, msg    ; pointer to string
	    mov edx, len    ; length of string
	    int 0x80        ; make syscall
	
	    ; exit(0)
	    mov eax, 1      ; syscall number for exit
	    mov ebx, 0      ; exit code 0
	    int 0x80        ; make syscall