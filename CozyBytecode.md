```gml
function CozyBytecode() constructor
```

*CozyBytecode* is a class that is used (usually) internally for array manipulation for a Cozy script's bytecode.
It can also be used to serialize compiled bytecode into a buffer, and save as a file.

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `bytecode` | Array\<Any\> | An array of bytecode, all of CozyBytecode's methods modify or access this variable. |

# Methods

## `push`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `value` | Any | The value to push onto the end of `bytecode`. |

*Returns:* Undefined

Pushes `value` into the end of `bytecode`.

## `pop`

*Returns:* Any

Pops a value from the end of `bytecode`.

## `get`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `index` | Real | The index in the `bytecode` array to get. |

*Returns:* Any

Gets a value from `bytecode`.

## `set`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `index` | Real | The index in the `bytecode` array to set. |
| `value` | Any | The value to put into `bytecode`. |

*Returns:* Undefined

Sets a value in `bytecode`.

## `length`

*Returns:* Real

Returns the length of the `bytecode` array.

## `last`

*Returns:* Any

Returns the value at the end of the `bytecode` array.<br/>
This will throw an error if the array is empty.

## `move`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `sourceIndex` | Real | The source position in the `bytecode` array to take from. |
| `count` | Real | The amount of indices to take. |
| `destIndex` | Real | The destination position in the `bytecode` array to put. |

*Returns:* Undefined

Moves a specific chunk of values in the `bytecode` array to another position.

## `intoBuffer`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `buffer` | Id.Buffer | The buffer to serialize into. |

*Returns:* Undefined

Serializes the `bytecode` array into the given `buffer`.

## `fromBuffer`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `buffer` | Id.Buffer | The buffer to de-serialize from. |

*Returns:* Undefined

De-serializes the given `buffer` into the `bytecode` array.

# See also

- [CozyCompiler](CozyCompiler)