Code execution in this emulator starts at `0x1000`. If you are inlining your code, you should have it start at `0x1000`.

Let's say you want to write an inline program to write `0x42` to the A register. You would do so like this:

*main.cpp*:
```cpp
#include "6502.h"

int main() {
	Mem mem; // create the memory
	CPU cpu; // create the cpu
        cpu.printreg(); // print the registers
	cpu.reset(mem); // reset the memory and cpu
	mem[0x1000] = CPU::LDA; // add the instruction "LDA" to memory at 0x1000
	mem[0x1001] = 0x42; // add "0x42" right after the LDA instruction
	cpu.exec(2, mem); // execute 2 clock cycles of data
        // quick note: cycles (first arg of cpu.exec()) should be the number of things you are passing. 
        // LDA 0x42 is 2 things, because it's 2 numbers
	cpu.printreg(); // print the registers
	return 0;
}
```
Running `g++ main.cpp -o main && ./main` outputs this:
```cpp
Reg A: 0x0
...
Reg A: 0x42
```
You can see that register A has been updated to store `0x42`. This is how code is written inline. I am planning on adding support for reading from `.asm` files, but that is not quite there yet.