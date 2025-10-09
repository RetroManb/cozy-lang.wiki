```gml
function CozyEnvironment() constructor
```

*CozyEnvironment* is a class that an [environment](Environment) for Cozy, it holds general information about operators, and [feature flags](Environment#Environment-flags).

See [Environment](Environment) for more information.

# Members

| Name | Type | Description |
| ---- | ---- | ----------- |
| `flags` | [Struct.CozyEnvironmentFlags](CozyEnvironmentFlags) | The environment's flags. |
| `directives` | Struct | A struct of [CozyDirectives](CozyDirective) as values. |
| `stdoutFlush` | Function | Called when `stdout.Flush`, `stdout.WriteLine` or `print` is called in Cozy, or if the environment's respective `stdoutWriteLine` method is called.<br/>See [Input Output](Environment#Input-Output) for more information. |
| `stderrFlush` | Function | Called when `stderr.Flush`, `stderr.WriteLine` or `print` is called in Cozy, or if the environment's respective `stderrWriteLine` method is called.<br/>See [Input Output](Environment#Input-Output) for more information. |
| `fileExists` | Function | Called when the environment needs to find a file, [`include` directives](include-directive) and the environment's [`assertFileExists`](CozyEnvironment#assertFileExists) method utilize this function. By default, if `allowedDirectives` has a length more than 0, and doesn't find `fname`, the function will return `false`.<br/>See [Input Output](Environment#Input-Output) for more information.<br/><br/>**Parameters**<br/>`fname` - `String`<br/><br/>*Returns:* Boolean |
| `bannedNames` | Array\<String\> | An array of banned names that `lexer` cannot find as an identifier during tokenization. |
| `allowedDirectories` | Array\<String\> | An array of directories the environment is allowed to access. |
| `validOperators` | Array\<String\> | An array of valid infix operators. |
| `validPrefixOperators` | Array\<String\> | An array of valid prefix operators. |
| `validPostfixOperators` | Array\<String\> | An array of valid postfix operators. |
| `overloadableOperators` | Array\<String\> | An array of infix operators that can be overloaded with operator overloading. |
| `overloadablePrefixOperators` | Array\<String\> | An array of prefix operators that can be overloaded with operator overloading. |
| `overloadablePostfixOperators` | Array\<String\> | An array of postfix operators that can be overloaded with operator overloading. |
| `infixOpBindingPower` | Struct | A struct of arrays with length 2 as values being an infix operators binding power. The arrays' values should be numbers. |
| `prefixOpBindingPower` | Struct | A struct of numbers as values being an prefix operators binding power. |
| `postfixOpBindingPower` | Struct | A struct of numbers as values being a postfix operators binding power. |
| `infixOpCompilers` | Struct | A struct of functions as values that are called on compilation for an operator. |
| `prefixOpCompilers` | Struct | A struct of functions as values that are called on compilation for an operator. |
| `postfixOpCompilers` | Struct | A struct of functions as values that are called on compilation for an operator. |
| `lexer` | [Struct.CozyLexer](CozyLexer) | The environment's lexer. |
| `parser` | [Struct.CozyLexer](CozyParser) | The environment's parser. |
| `compiler` | [Struct.CozyLexer](CozyCompiler) | The environment's compiler. |
| `state` | [Struct.CozyLexer](CozyState) | The environment's state. |
| `libraries` | Struct | A struct of [CozyLibraries](CozyLibrary) as values. |

# Methods

## `compileString`

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String | The name of [CozyFunction](CozyFunction) this method will create. |
| codeString | String | The Cozy code as a string. |

*Returns:* Struct.CozyFunction

Compiles `codeString` into a CozyFunction.

## `compileFile`

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String | The name of [CozyFunction](CozyFunction) this method will create. |
| path | String | The path to the file to compile. |

*Returns:* Struct.CozyFunction

Compiles the file at `path` into a CozyFunction.

## `compileBytecode`

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String | The name of [CozyFunction](CozyFunction) this method will create. |
| codeString | String | The Cozy code as a string. |

*Returns:* Array\<Any\>

Compiles `codeString` into a bytecode array.

## `parseString`

| Name | Type | Description |
| ---- | ---- | ----------- |
| codeString | String | The Cozy code as a string. |

*Returns:* [Struct.CozyNode](CozyNode)

Compiles `codeString` into a [COZY_NODE.ROOT](COZY_NODE) CozyNode.

## `parseFile`

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | String | The path to the file to parse. |

*Returns:* [Struct.CozyNode](CozyNode)

Compiles the file at `path` into a [COZY_NODE.ROOT](COZY_NODE) CozyNode.

## `isValidDirective`

| Name | Type | Description |
| ---- | ---- | ----------- |
| directive | String | The name of the directive to check. |

*Returns:* Boolean

Checks if `directive` exists in the `directives` struct.

## `stdoutWriteLine`

| Name | Type | Description |
| ---- | ---- | ----------- |
| text | String | The text to flush into the standard output. |

*Returns:* Undefined

Calls `stdoutFlush` with `text` as it's argument if it is a function.

## `stderrWriteLine`

| Name | Type | Description |
| ---- | ---- | ----------- |
| text | String | The text to flush into the standard error. |

*Returns:* Undefined

Calls `stderrFlush` with `text` as it's argument if it is a function.

## `assertFileExists`

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | String | The path of the file to assert. |
| exception | String | The exception to throw.<br/>This is optional. |

*Returns:* Undefined

Throws `exception` if `fileExists` returns false with `path`.

## `getPath`

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | String | The path to get. |
| current | String | The current path.<br/>This is optional. |

*Returns:* String

Gets a path with support for relative paths.

## `isNameBanned`

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String | The name to check. |

*Returns:* Boolean

Checks if `name` is in `bannedNames`.

## `isValidOperator`

| Name | Type | Description |
| ---- | ---- | ----------- |
| op | String | The operator to check. |

*Returns:* Boolean

Checks if `op` is a valid infix operator.

## `isValidPrefixOperator`

| Name | Type | Description |
| ---- | ---- | ----------- |
| op | String | The operator to check. |

*Returns:* Boolean

Checks if `op` is a valid prefix operator.

## `isValidPostfixOperator`

| Name | Type | Description |
| ---- | ---- | ----------- |
| op | String | The operator to check. |

*Returns:* Boolean

Checks if `op` is a valid postfix operator.

## `getInfixOpBindingPower`

| Name | Type | Description |
| ---- | ---- | ----------- |
| op | String | The operator to get. |

*Returns:* Array\<Real\>

Gets the infix operator `op`'s binding power.

## `getPrefixOpBindingPower`

| Name | Type | Description |
| ---- | ---- | ----------- |
| op | String | The operator to get. |

*Returns:* Real

Gets the prefix operator `op`'s binding power.

## `getPostfixOpBindingPower`

| Name | Type | Description |
| ---- | ---- | ----------- |
| op | String | The operator to get. |

*Returns:* Real

Gets the postfix operator `op`'s binding power.

## `resetState`

*Returns:* Undefined

Calls `reset` on the environment's `state`.

## `addLibrary`

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String | The name of the library to add. |
| library | Struct.CozyLibrary | The library to add. |

*Returns:* Undefined

Adds `library` into `libraries` with the key of `name`. If `name` already exists, this will show a warning into the GameMaker output that a library was overwritten.

## `getLibrary`

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String | The full path of the library to get. |

*Returns:* Struct.CozyLibrary

Gets a CozyLibrary based on it's full path. This will throw an error if the library doesn't exist.

## `removeLibrary`

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | String | The name of the library to remove. |

*Returns:* Undefined

Removes a CozyLibrary from the `libraries` struct.

## `newLibraryFromDirectory`

| Name | Type | Description |
| ---- | ---- | ----------- |
| dname | String | The path to the directory WITHOUT the final `/`. |
| namePrefix | String | The prefix for the CozyLibrary struct's name. |

*Returns:* Struct.CozyLibrary

Creates a new CozyLibrary struct from a directory. See [Libraries](Libraries) for more information on library directory structure.

## `newLibrariesInDirectory`

| Name | Type | Description |
| ---- | ---- | ----------- |
| dname | String | The path to the directory WITHOUT the final `/`. |

*Returns:* Array\<Struct.CozyLibrary\>

Gets all libraries in a directory and returns an array of them.

# See also

- [CozyParser](CozyParser)
- [CozyLexer](CozyLexer)
- [CozyState](CozyState)
- [Environment](Environment)
- [Environment flags](Environment#Environment-flags)
- [Operators](Operators)
- [Libraries](Libraries)

