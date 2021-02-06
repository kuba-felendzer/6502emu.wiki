# 6502emu Wiki Page

A simple 6502 emulator in C++

## Current Abilities
- Can load a value into the A, X, or Y registers with `LDA`, `LDX`, or `LDY`, respectively
- Clear the C, D, V, or I registers with `CLC`, `CLD`, `CLV`, or `CLI`, respectively (note: takes 2 cycles)
- Increment the values of the X and Y registers with `INX` or `INY`

## Semi-Functional Things
- Can change the value of the X register to whatever the stack pointer is with `TSX`. 
This works, but I've had some issues outputting with `printreg()`. I don't know if this is a `printf()` problem or a hexidecimal number problem, but please do submit an issue/pr if you can help me out.
- Do nothing for 2 cycles with `NOP`. Despite how simply this should be, for whatever reason this command is really buggy and has a tendency to just not like people.

## Planned Abilities
- Use an entire instruction set
- Read and execute `.asm` files

Small Note: if your program has a bug in it, the whole thing will just stop at the buggy instruction. I'm not going to bother with trying to implement error messages right now, I might when I implement reading `.asm` files.