```gml
function CozyFunction(name,bytecode,argNames,hasParams,target) constructor
```

*CozyFunction* is a class that defines a function in Cozy. A CozyFunction can be bound to a [CozyObject](CozyObject) similar to [methods](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Variable_Functions/method.htm) in GameMaker by using its `target` member.

A value can be checked if it is a CozyFunction by using [is_cozyfunc](is_cozyfunc).

See [Functions](Functions) for more information.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of this function. |
| `bytecode` | Array\<Any\> OR Function | The bytecode of this function to be ran.<br/>See [cozylang_execute](cozylang_execute) for more information on what this function should return. |
| `argNames` | Array\<String\> | The names of the function arguments. |
| `hasParams` | Boolean | Whether or not this function has the `params` keyword. |
| `target` | Struct.CozyObject | The object this function targets. |
| `owner` | [Struct.CozyState](CozyState) | The CozyState that created this object. Defaults to undefined. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | String | The name of this function. |
| `bytecode` | Array\<Any\> OR Function | The bytecode of this function to be ran.<br/>See [cozylang_execute](cozylang_execute) for more information on what this function should return. |
| `argNames` | Array\<String\> | The names of the function arguments. |
| `hasParams` | Boolean | Whether or not this function has the `params` keyword. |
| `target` | Struct.CozyObject | The object this function targets. |
| `owner` | [Struct.CozyState](CozyState) | The CozyState that created this object. |

# Methods

> To run a CozyFunction, see [cozylang_execute](cozylang_execute) and [CozyState.`runFunction`](CozyState#runFunction).

## `toString`

*Returns:* String

Returns the CozyFunction as a string.

# See also

- [CozyState](CozyState)
- [Functions](Functions)
- [cozylang_execute](cozylang_execute)
- [is_cozyfunc](is_cozyfunc)