```gml
function CozyState(env) constructor
```

*CozyState* is a class that defines a state of a [CozyEnvironment](CozyEnvironment) class. States can only run bytecode by using [`cozylang_execute`](cozylang_execute).

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | [Struct.CozyEnvironment](CozyEnvironment) | The environment that owns this state. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | [Struct.CozyEnvironment](CozyEnvironment) | The environment that owns this state. |
| `stack` | Array\<Any\> | The stack. |
| `globals` | Struct | The global variables in the state. |
| `consts` | Struct | The constant variables in the state. |
| `dynamicConsts` | Struct | The dynamic constant variables in the state. |
| `locals` | Struct | The local variables in the state. |
| `localConsts` | Struct | The local constant variables in the state. |
| `timeoutStart` | Real OR Undefined | This variable is set to [`current_time`](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Maths_And_Numbers/Date_And_Time/current_time.htm) whenever this state starts running a function, and set to undefined when the function ends. |
| `stdout` | String | The standard output.<br/>See [Input Output](Environment#Input-Output) for more information. |
| `stderr` | String | The standard error.<br/>See [Input Output](Environment#Input-Output) for more information. |
| `callStack` | String | The call stack, this is checked to not exceed [`COZY_CALLSTACK_LIMIT`](COZY_CALLSTACK_LIMIT). |

# Methods

## `flushStdout`

*Returns:* Undefined

Calls the `env`'s `stdoutFlush` function and resets `stdout`.

## `flushStderr`

*Returns:* Undefined

Calls the `env`'s `stderrFlush` function and resets `stderr`.

## `reset`

*Returns:* Undefined

Clears the stack, call stack, resets `timeoutStart` to undefined, resets `stdout` and `stderr`, and removes all variables from the state.

## `popStack`

*Returns:* Any

Pops a value from the stack.

Throws an error if the stack was empty.

## `pushStack`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `value` | Any | The value to push. |

*Returns:* Undefined

Pushes a value into the stack.

## `topStack`

*Returns:* Any

Gets the value at the top of the stack without popping.

## `printStack`

*Returns:* Undefined

Prints the stack to GameMaker's output.

## `set`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the variable. |
| `value` | Any | The value. |

*Returns:* Undefined

Sets a variable in the state.

Throws an error if the given `name` is a constant of any type.

## `get`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the variable. |

*Returns:* Any

Gets a variable in the state.

## `setProperty`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `object` | Any | The object. |
| `name` | Any | The name or index of the variable. |
| `value` | Any | The value. |

*Returns:* Undefined

Sets the given `object`'s variable or index with the given `name` to `value`.

Throws an error if the given `object` can't be modified by Cozy or if `name` is invalid.

## `getProperty`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `object` | Any | The object. |
| `name` | Any | The name or index of the variable. |

*Returns:* Any

Gets the given `object`'s variable or index with the given `name`.

Throws an error if the given `object` can't be accessed by Cozy or if `name` is invalid.

## `setGlobal`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the global variable. |
| `value` | Any | The value. |

*Returns:* Undefined

Sets a global variable with the given `name` to `value`, removes it if `value` is undefined.

## `getGlobal`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the global variable. |

*Returns:* Any

Gets a global variable with the given `name`.

## `setLocal`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the local variable. |
| `value` | Any | The value. |

*Returns:* Undefined

Sets a local variable with the given `name` to `value`.

## `getLocal`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the local variable. |

*Returns:* Any

Gets a local variable with the given `name`.

## `getConst`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the constant variable. |

*Returns:* Any

Gets a constant variable with the given `name`.

## `getDynamicConst`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the dynamic constant variable. |

*Returns:* Any

Gets a dynamic constant variable with the given `name`.

## `getLocalConst`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | Any | The name of the local constant variable. |

*Returns:* Any

Gets a local constant variable with the given `name`.

## `removeAllLocals`

*Returns:* Struct

Removes all local variables and returns a struct with `locals` and `localConsts` keys whose values were the removed locals.

## `restoreAllLocals`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `prevLocals` | Struct | The locals to restore. |

*Returns:* Undefined

Restores local variables given a struct with `locals` and `localConsts` keys whose values are structs.

## `handleInfixOperatorOverload`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `operator` | String | The infix operator. |
| `object` | [Struct.CozyObject](CozyObject) | The object. |
| `rhs` | Any | The right hand side of the operator. |

*Returns:* Boolean

Handles a CozyObjects overloaded infix operator and pushes the return value to the stack if it exists.
Returns true if the operator was handled successfully.

## `handlePrefixOperatorOverload`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `operator` | String | The prefix operator. |
| `object` | [Struct.CozyObject](CozyObject) | The object. |

*Returns:* Boolean

Handles a CozyObjects overloaded prefix operator and pushes the return value to the stack if it exists.
Returns true if the operator was handled successfully.

## `handlePostfixOperatorOverload`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `operator` | String | The postfix operator. |
| `object` | [Struct.CozyObject](CozyObject) | The object. |

*Returns:* Boolean

Handles a CozyObjects overloaded postfix operator and pushes the return value to the stack if it exists.
Returns true if the operator was handled successfully.

## `runFunction`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `cozyFunc` | [Struct.CozyFunction](CozyFunction) | The function. |
| `givenLocals` | Struct | The locals or arguments that were given to this function. |

*Returns:* Real

Runs a the `cozyFunc`'s bytecode array and returns how much return values were returned. Any runtime error can occur here.

# See also

- [CozyEnvironment](CozyEnvironment)
- [CozyCompiler](CozyCompiler)
- [cozylang_execute](cozylang_execute)