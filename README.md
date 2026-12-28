# Bellow 2.0.1 Documentation


Bellow is a typeless assembled programming language.


### Labels
Labels are used to mark locations in Bellow that can be jumped to with control flow instructions. They can be declared with the dot syntax:

- `.example_label`
- `._another_label`
- `.aSickLabel123`

When referencing labels in an instruction, the dot is omitted (ex. "jmp example_label").


### Argument Modes

Bellow has 3 argument modes, which can be attached to the beginning of a variable reference, constant, or literal:

| Opcode | Name | Prefix | Definition
|--|--|--|--
| `0x00` | Immediate | None | Returns a value as-is
| `0x01` | Dereference| `#` | Returns the value at a given address
| `0x02` | Double Dereference| `&` | Takes the value at a given address, treats that value as an address, and returns the value at that new address. Equivalent to "##" (Though that is syntactically illegal)

Note: immediate arguments are the default, and generally point to a location in memory or a literal value.


### Variables

Variables in Bellow are simply named addresses in Bellow's virtual memory, and are declared as such:

`var my_variable [initial value]`

Variables are always global and (as of version 2.0.0) can be initialized to a starting value. Variables are also resolved at compile time, and cannot be created at runtime. Variables are initialized to 0 by default, and can be set with the `mov` and arithemtic instructions.

### Arrays

Arrays in Bellow are contiguous blocks of memory.  An array of length 10 can be allocated as such:

`array my_array 10`

Arrays are always global, and all cells are initialized to 0. Cells of an array can be accessed with a positive offset from the array's initial location. Be careful not to go out of bounds of an array, as other memory may be unintentionally accessed or altered.

### Constants

Constants in Bellow are values that cannot be changed, and are declared as such:

`const my_const 10`

Constants must be initialized to a value.

Important: though constants are declared similarly to variables, they are not accessed the same. Constants store an immediate value in memory, while variables store a memory *address*. For example:

    var my_var
    const my_const 20
    
    out #my_var  //0
    out 10, 1        //newline
    out #my_const //0 ???

`#my_const` in the above example takes the value of the memory address 20, and dereferences it, the value of which is currently 0. The correct way to get the value of a constant is:

    const my_const 20
    
    out my_const //Outputs 20

### Instruction Set

**Basic Operations**

| Opcode| Mnemonic | Usage| Definition
|--|--|--|--|
| `0x00` | `mov` | `mov a, b` | Moves value [a] into cell [b]
| `0x08` | `inc` | `inc a` | Increments value [a] by 1
| `0x09` | `dec` | `dec a` | Decrements value [a] by 1


**Arithmetic Operations**

The result of these instructions are stored in the immediate cell referenced in [a]. If an optional third argument is supplied, the result of the instruction is stored at the value of that cell instead.
| Opcode| Mnemonic | Usage| Definition
|--|--|--|--|
| `0x01` | `add` | `add a, b` | Adds value [b] to value [a]
| `0x02` | `sub` | `sub a, b` | Subtracts value [b] from value [a]
| `0x03` | `div` | `div a, b` | Divides value [a] by value [b]
| `0x04` | `mul` | `mul a, b` | Multiplies value [a] by value [b]
| `0x05` | `mod` | `mod a, b` | Returns value [a] mod value [b]
| `0x06` | `shr` | `shr a, b` | Shifts value [a] right [b] times
| `0x07` | `shl` | `shl a, b` | Shifts value [a] left [b] times


**Control Flow**
| Opcode| Mnemonic | Usage| Definition
|--|--|--|--|
| `0x0A` | `jmp` | `jmp pc` | Unconditionally sets program counter to value [pc]
| `0x0B` | `jnz` | `jnz pc, a` | Sets program counter to value [pc] if value [a] is not equal to 0
| `0x0C` | `jsr` | `jsr pc` | Sets program counter to value [pc] and saves return location
| `0x0D` | `jz`  | `jz pc, a` | Sets program counter to value [pc] if value [a] is equal to 0
| `0x0E` | `je`  | `je pc, a, b` | Sets program counter to value [pc] if value [a] is equal to value [b]
| `0x0F` | `jne` | `jne pc, a, b` | Sets program counter to value [pc] if value [a] is not equal to value [b]
| `0x10` | `jle` | `jle pc, a, b` | Sets program counter to value [pc] if value [a] is less than value [b]
| `0x11` | `jgr` | `jgr pc, a, b` | Sets program counter to value [pc] if value [a] is greater than value [b]
| `0x14` | `ret` | `ret` | Return program counter to location of the last call to jsr

**I/O**
| Opcode| Mnemonic | Usage| Definition
|--|--|--|--|
| `0x12` | `out` | `out a, b` `out a`| Prints value [a]. If value [b] is equal to 0 or omitted, print value [a] as a number, otherwise print value [a] as an ASCII character
| `0x13` | `input` | `input a` | Halts program execution to get user input and stores it in value [a]

**Declarations**
| Mnemonic | Usage| Definition
|--|--|--|
| `var` | `var [identifier]` | Declare global variable
| `const` | `const [identifier] [value]` | Declare constant value identifier with a value of [value]
| `array` | `array [identifier] [length]` | Declare array identifier with a length of [length]
