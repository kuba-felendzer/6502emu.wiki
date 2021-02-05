# 6502emu Wiki Page

A simple 6502 emulator in C++

## Current Abilities
- Can load a value into the A, X, or Y registers with `LDA`, `LDX`, or `LDY`, respectively
- Clear the C, D, or I registers with `CLC`, `CLD`, or `CLI`, respectively (note: takes 2 cycles)

## Semi-Functional Things
- Can change the value of the X register to whatever the stack pointer is with `TSX`. 
This works, but I've had some issues outputting with `printreg()`. I don't know if this is a `printf()` problem or a hexidecimal number problem, but please do submit an issue/pr if you can help me out.

## Planned Abilities
- Use an entire instruction set
- Read and execute `.asm` files
