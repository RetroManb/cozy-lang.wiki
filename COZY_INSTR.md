```gml
enum COZY_INSTR
```

*COZY_INSTR* is an enum that defines the types of bytecode instructions in Cozy.

| Name | Arguments | Value | Description |
| ---- | --------- | ----- | ----------- |
| `PUSH_CONST` | 1 | `0` | Pushes a constant value onto the stack. |
| `MAKE_CONST` | 1 | `1` | Makes a constant variable. |
| `WRAP_FUNCTION` | 1 | `2` | Creates a function from values on the stack and uses the name given in the argument. |
| `POP_DISCARD` | 0 | `3` | Pops a value from the stack and discards it. |
| `ADD` | 0 | `4` | Adds two values from the stack and pushes the result. |
| `SUB` | 0 | `5` | Subtracts two values from the stack and pushes the result. |
| `MUL` | 0 | `6` | Multiplies two values from the stack and pushes the result. |
| `DIV` | 0 | `7` | Divides two values from the stack and pushes the result. |
| `MOD` | 0 | `8` | Modulos two values from the stack and pushes the result. |
| `NULLISH` | 0 | `9` | Nullish coalesce operator. |
| `LSHIFT` | 0 | `10` | Left bit-shift operator. |
| `RSHIFT` | 0 | `11` | Right bit-shift operator. |
| `POSITIVE` | 0 | `12` | Unary positive operator. |
| `NEGATE` | 0 | `13` | Negation operator. |
| `POWER` | 0 | `14` | Exponentiates two values from the stack and pushes the result. |
| `IDIV` | 0 | `15` | Divides two values from the stack as integers and pushes the result. |
| `JUMP` | 1 | `16` | Moves the program counter to the provided argument. |
| `JUMP_IF_FALSE` | 1 | `17` | Moves the program counter to the provided argument if the popped value on the stack is falsy. |
| `JUMP_IF_TRUE` | 1 | `18` | Moves the program counter to the provided argument if the popped value on the stack is truthy. |
| `IS` | 0 | `19` | Checks if two values on the stack are exactly equal and pushes the result. |
| `EQUALS` | 0 | `20` | Logic equals operator. |
| `LESS_THAN` | 0 | `21` | Less than operator. |
| `GREATER_THAN` | 0 | `22` | Greater than operator. |
| `MAKE_LOCAL_CONST` | 1 | `23` | Makes a local constant variable. |
| `IMPORT` | 1 | `24` | Pops the amount of identifiers off the stack, then pops that amount of identifiers to get the full library name to import. |
| `LESS_OR_EQUALS` | 0 | `25` | Lesser or equal to operator. |
| `GREATER_OR_EQUALS` | 0 | `26` | Greater or equal to operator. |
| `IMPORTONLY` | 0 | `27` | Same as `IMPORT` but doesn't include sub-libraries. |
| `RETURN` | 1 | `28` | Sets the return count to the argument and ends execution. |
| `HALT` | 0 | `29` | Ends execution. |
| `UNUSED_1E` | 0 | `30` | Unused as of now. |
| `UNUSED_1F` | 0 | `31` | Unused as of now. |
| `SET_VAR` | 1 | `32` | Sets a variable. |
| `GET_VAR` | 1 | `33` | Gets a variable. |
| `PUSH_STACK_TOP` | 0 | `34` | Duplicates the value on top of the stack. |
| `SWAP_STACK_TOP` | 0 | `35` | Swaps the top two values on the stack. |
| `SET_LOCAL` | 1 | `36` | Sets a local variable's value. |
| `UNUSED_25` | 0 | `37` | Unused as of now. |
| `REMOVE_LOCAL` | 1 | `38` | Removes a local variable. |
| `UNUSED_27` | 0 | `39` | Unused as of now. |
| `CALL` | 1 | `40` | Calls a function and pushes only the amount of return values from the function call provided by the argument. |
| `UNUSED_29` | 0 | `41` | Unused as of now. |
| `UNUSED_2A` | 0 | `42` | Unused as of now. |
| `UNUSED_2B` | 0 | `43` | Unused as of now. |
| `BAND` | 0 | `44` | Binary and operator. |
| `BOR` | 0 | `45` | Binary or operator. |
| `BXOR` | 0 | `46` | Binary xor operator. |
| `BNOT` | 0 | `47` | Binary not operator. |
| `AND` | 0 | `48` | Logic and operator. |
| `OR` | 0 | `49` | Logic or operator. |
| `XOR` | 0 | `50` | Logic xor operator. |
| `NOT` | 0 | `51` | Logic not operator. |
| `GET_PROPERTY` | 0 | `52` | Pops the property name, and object off the stack and pushes the properties value. |
| `SET_PROPERTY` | 0 | `53` | Pops the value, property name, and object off the stack and sets the value. |
| `INSTANCEOF` | 0 | `54` | Gets if a value on the stack is an instance of a class on the stack and pushes the result. |
| `CLASSOF` | 0 | `55` | Gets the class of a value on the stack and pushes it. |
| `WRAP_STRUCT` | 0 | `56` | Creates a struct based on values in the stack and pushes it. |
| `WRAP_ARRAY` | 0 | `57` | Creates an array based on values in the stack and pushes it. |
| `NEW_OBJECT` | 1 | `58` | Creates a new object and pushes it if the argument is true. |
| `DELETE_OBJECT` | 0 | `59` | Deletes the object at the top of the stack. |
| `BOOL_COERCE` | 0 | `60` | Coerces a value on the stack into a boolean and pushes it. |
| `WRAP_CLASS` | 0 | `61` | Creates a class based on values in the stack and pushes it. |
| `PUSH_STACKFLAG` | 0 | `62` | Pushes a [stack flag](CozyStackFlag) onto the stack. |
| `CLASS_INIT_STATIC` | 0 | `63` | Initializes a class after declaration. |
| `__SIZE__` | N/A | `64` | The amount of instructions. |

# See also

- [CozyCompiler](CozyCompiler)
- [CozyStackFlag](CozyStackFlag)
- [CozyState](CozyState)