```gml
function CozyCompiler(env) constructor
```

*CozyCompiler* is a class that is used for compiling [CozyNodes](CozyNode) that were made from a [CozyParser](CozyParser). The CozyCompiler uses the [CozyBytecode](CozyBytecode) struct for streamlined array manipulation.

# Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | [Struct.CozyEnvironment](CozyEnvironment) | The environment that owns this compiler. |

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `env` | Struct.CozyEnvironment | The environment that owns this compiler. |
| `bodyInfoStack` | Array\<[Struct.CozyBodyInfo](CozyBodyInfo)\> | A stack of CozyBodyInfos to keep track of thestate of the current body. |
| `directiveNodes` | Array\<[Struct.CozyDirective](CozyDirective)\> | Unused as of now. |

# Methods

> *Note: There are more methods to CozyCompiler that are for compiling specific statements and expressions, but there are too much to put here for now.*

## `currentBodyInfo`

*Returns:* CozyBodyInfo OR Undefined

Returns the current body's CozyBodyInfo struct.

## `pushBodyInfo`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `inheritPrevious` | Boolean | Whether or not to inherit the previous body info, defaults to `true`. |

*Returns:* Undefined

Returns the current body's CozyBodyInfo struct.

## `popBodyInfo`

*Returns:* CozyBodyInfo

Pops a CozyBodyInfo from the end of the `bodyInfoStack` array.

<!-- Need to add all the compile* methods, not doing that right now LOL -->

## `compile`

| Name | Type | Description |
| ---- | ---- | ----------- |
| `rootNode` | Struct.CozyNode | The root CozyNode of an abstract syntax tree, must be of type [`COZY_NODE.ROOT`](COZY_NODE) or this will throw an error. |

*Returns:* Array\<Any\>

Compiles an abstract syntax tree's root node provided from the parser into a bytecode array.

# See also
- [CozyParser](CozyParser)
- [CozyBytecode](CozyBytecode)